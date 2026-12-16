# Bootstrapping the Kubernetes Control Plane

*These steps follow [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. In this tree, [LICENSE](../LICENSE) is Apache 2.0, and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

The credentials and storage foundation is in place: etcd is listening locally, and the certificates, kubeconfigs, and encryption config have been staged on `server`. This lab connects that foundation to the control-plane processes. kube-apiserver authenticates API callers and stores API objects in etcd. Controllers watch those objects through the API and reconcile dependent state; the scheduler binds an unassigned Pod to a node. Worker kubelets later observe their assigned Pods and start them.

The operational chain is therefore: kubectl → API server → etcd for desired state; then controller and scheduler requests → API server; finally kubelet → CRI runtime on the selected worker. The API server also calls kubelets for logs, exec, and related operations, which is why this lab adds a narrowly targeted RBAC binding for that identity.

## Production practice (kubeadm)

kubeadm runs kube-apiserver, kube-controller-manager, and kube-scheduler as static pods. [kubeadm init](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/) writes their manifests, and a local etcd manifest when kubeadm installs etcd, to `/etc/kubernetes/manifests`, where the kubelet starts them. [Static Pods](https://kubernetes.io/docs/concepts/workloads/pods/static-pods/) describe that kubeadm practice: the kubelet supervises those control plane components. This lab supervises the three processes with systemd units. `systemctl` and `journalctl` are how you inspect them.

## Prerequisites

**Intention.** Copy the control-plane binaries, their systemd units, the scheduler config, and the kubelet RBAC manifest from the jumpbox onto `server`.

**What this does.** `scp` places `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and `kubectl` in root's home on `server`, together with `kube-apiserver.service`, `kube-controller-manager.service`, `kube-scheduler.service`, `kube-scheduler.yaml`, and `kube-apiserver-to-kubelet.yaml`.

**Why this way.** Each unit's `ExecStart` calls a binary under `/usr/local/bin/`, and the scheduler unit loads `/etc/kubernetes/config/kube-scheduler.yaml`. Staging the files in the home directory gives the later `mv` commands a known filename in the current directory. `kubectl` has to be on `server` because the checks in this lab use `admin.kubeconfig`, whose server field is `https://127.0.0.1:6443`.

**If this is wrong.** Run this `scp` on the jumpbox, in the directory that contains `downloads/`, `units/`, and `configs/`. A file omitted from the copy makes the matching `mv` on `server` fail before any process starts.

```bash
scp \
  downloads/controller/kube-apiserver \
  downloads/controller/kube-controller-manager \
  downloads/controller/kube-scheduler \
  downloads/client/kubectl \
  units/kube-apiserver.service \
  units/kube-controller-manager.service \
  units/kube-scheduler.service \
  configs/kube-scheduler.yaml \
  configs/kube-apiserver-to-kubelet.yaml \
  root@server:~/
```

**Intention.** Run the rest of this lab on `server`, the machine that will host the control plane.

**What this does.** `ssh root@server` opens a root shell in the home directory that now holds the files you copied, plus `admin.kubeconfig`, `kube-controller-manager.kubeconfig`, and `kube-scheduler.kubeconfig` from lab 05.

**Why this way.** etcd from lab 07 is already listening on `127.0.0.1:2379` on this host. kube-apiserver will be the client of that etcd, and the controller manager and the scheduler will be clients of kube-apiserver.

**If this is wrong.** A shell that is still on the jumpbox looks for unit files and kubeconfigs that now live on `server`. The prompt should be `server` before the next command.

```bash
ssh root@server
```

## Provision the Kubernetes Control Plane

**Intention.** Create the directory the scheduler unit's `--config` flag names.

**What this does.** `mkdir -p /etc/kubernetes/config` creates `/etc/kubernetes/config`. `units/kube-scheduler.service` passes `--config=/etc/kubernetes/config/kube-scheduler.yaml`.

**Why this way.** The `mv` of `kube-scheduler.yaml` needs that directory. The path in the unit and the path you create are the same path.

**If this is wrong.** The scheduler file lands in the wrong place, or the `mv` fails. After startup, `journalctl -u kube-scheduler` shows `--config` pointing at a path that is absent.

```bash
mkdir -p /etc/kubernetes/config
```

### Install the Kubernetes Controller Binaries

**Intention.** Put kube-apiserver, kube-controller-manager, kube-scheduler, and kubectl on the path the units and your shell use.

**What this does.** The command moves those four binaries to `/usr/local/bin/`. Each unit starts `/usr/local/bin/` plus the binary name.

**Why this way.** systemd will execute those paths, and the verification commands call `kubectl` on `server`. These are the copies you staged from `downloads/controller` and `downloads/client`.

**If this is wrong.** `systemctl status kube-apiserver` shows an `ExecStart` path that is absent, and the unit keeps restarting. The same check applies to `kube-controller-manager` and `kube-scheduler`.

```bash
{
  mv kube-apiserver \
    kube-controller-manager \
    kube-scheduler kubectl \
    /usr/local/bin/
}
```

### Configure the Kubernetes API Server

Install the files the API-server unit names. The move places the CA, API-server serving/client pair, service-account signing pair, and lab 06 encryption config under `/var/lib/kubernetes/`; the unit is then installed under `/etc/systemd/system/`.

When systemd starts that unit, `/usr/local/bin/kube-apiserver` runs with the flags in the unit. `--etcd-servers=http://127.0.0.1:2379` is the etcd client. The v1.32 reference defines `--etcd-servers` as the list of etcd servers, `scheme://ip:port`. That URL is the client listener from the etcd unit in lab 07, so kube-apiserver is the component that reads and writes etcd. The controller manager and the scheduler are clients of kube-apiserver.

TLS serving. `--tls-cert-file=/var/lib/kubernetes/kube-api-server.crt` and `--tls-private-key-file=/var/lib/kubernetes/kube-api-server.key` are the certificate and private key served on HTTPS. `--client-ca-file=/var/lib/kubernetes/ca.crt` authenticates a client certificate signed by that CA and uses the certificate CommonName as the username. `--bind-address=0.0.0.0` listens on every interface, so loopback on this host and the server's DNS name from the jumpbox both reach the process.

Service-account tokens. `--service-account-signing-key-file=/var/lib/kubernetes/service-accounts.key` is the private key the API server uses to sign service-account tokens. `--service-account-key-file=/var/lib/kubernetes/service-accounts.crt` is the PEM file used to verify those tokens. The v1.32 reference requires this file when the signing key is set. `--service-account-issuer=https://server.kubernetes.local:6443` is the identifier placed in the token `iss` claim. The reference asks for an `https` URL, and this value is the DNS name on the lab 04 API server certificate.

Encryption. `--encryption-provider-config=/var/lib/kubernetes/encryption-config.yaml` is the lab 06 file. The v1.32 flag text says that file configures the providers used when the API server stores secrets in etcd.

Authorization and admission. `--authorization-mode=Node,RBAC` is an ordered list of authorizers. RBAC (role-based access control) regulates which user may perform which action, using roles you store through the API. You create one of those roles later in this lab. The Node authorizer authorizes a kubelet that is in the group `system:nodes`, with username `system:node:<nodeName>`. That includes reads of nodes and pods, and writes to nodes and pods. Authorizers run in order. The first approve or deny is the decision. When every authorizer has no opinion, the API server rejects the call with HTTP 403.

`--enable-admission-plugins=NamespaceLifecycle,NodeRestriction,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota` enables those admission plugins on top of the v1.32 defaults. Admission runs after an allow and can reject or fill in the object before it is stored. `NodeRestriction` is the plugin this unit adds on top of that default list. It limits a kubelet in the group `system:nodes`, with username `system:node:<nodeName>`, to modifying its own Node and Pods bound to that node.

`NamespaceLifecycle` rejects objects in a namespace that is missing or terminating, and it protects the namespaces `default`, `kube-system`, and `kube-public`. `LimitRanger` enforces a LimitRange in the namespace. `ServiceAccount` automates ServiceAccount handling. `DefaultStorageClass` fills in a default storage class on a new PersistentVolumeClaim that omits one. `ResourceQuota` enforces a ResourceQuota in the namespace.

Calls from the API server to a kubelet. `--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt` is the CA bundle used to verify the kubelet serving certificate. `--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt` and `--kubelet-client-key=/var/lib/kubernetes/kube-api-server.key` are the client certificate and key the API server presents on that connection. The RBAC section is what allows that identity once the kubelet asks the API server for a decision.

ClusterIP allocation belongs to kube-apiserver, not this unit's controller-manager range. This API-server unit leaves `--service-cluster-ip-range` unset. In Kubernetes v1.32.3, the default is `10.0.0.0/24`, making the `kubernetes` Service IP `10.0.0.1`. The unit's NodePort range is `30000-32767`. Other consequential settings include privileged-container admission, all built-in API versions, and the audit log path and retention limits; the unit file is the source of the exact values.

`--event-ttl=1h` retains Event objects for one hour, the v1.32 default. After that hour the Event is gone, so the record of an older change is `journalctl` and the audit log. `--audit-log-path=/var/log/audit.log` logs API requests to that file. `--audit-log-maxsize=100` rotates it at 100 megabytes, `--audit-log-maxbackup=3` keeps three old files, and `--audit-log-maxage=30` drops old files after 30 days based on the timestamp in the filename. `--v=2` sets log verbosity to 2. Those lines are what `journalctl -u kube-apiserver` prints.

**Why this way.** The certificate paths in the unit are `/var/lib/kubernetes/` plus the filenames lab 04 and lab 06 copied to `server`. `ca.key` is in that directory for the controller manager's `--cluster-signing-key-file`. The etcd URL uses `http` and `127.0.0.1:2379` because that is how the etcd unit listens. `--bind-address=0.0.0.0` is what makes both the loopback kubectl check and the jumpbox curl hit this process. The issuer URL uses `server.kubernetes.local`, the DNS name on the serving certificate, so a token's issuer and the API name you curl are the same host.

**If this is wrong.** A file missing from `/var/lib/kubernetes/` makes kube-apiserver exit. The unit sets `Restart=on-failure` and `RestartSec=5`, so systemd starts it again five seconds later. `journalctl -u kube-apiserver` is the log of that exit. etcd that is stopped on `127.0.0.1:2379` fails the same way, because `--etcd-servers` has nowhere to write. A `ca.crt` from a different CA than the one that signed `kube-api-server.crt` makes the later jumpbox curl fail certificate verification.

```bash
{
  mkdir -p /var/lib/kubernetes/

  mv ca.crt ca.key \
    kube-api-server.key kube-api-server.crt \
    service-accounts.key service-accounts.crt \
    encryption-config.yaml \
    /var/lib/kubernetes/
}
```

```bash
mv kube-apiserver.service \
  /etc/systemd/system/kube-apiserver.service
```

### Configure the Kubernetes Controller Manager

**Intention.** Give kube-controller-manager a kubeconfig that matches its `--kubeconfig` flag, and install the unit that runs the reconciliation loops.

**What this does.** `mv kube-controller-manager.kubeconfig /var/lib/kubernetes/` puts the file at `/var/lib/kubernetes/kube-controller-manager.kubeconfig`. That string is the unit's `--kubeconfig` value. Lab 05 built the file for the user `system:kube-controller-manager` and set the API server to `https://server.kubernetes.local:6443`. The second command installs `/etc/systemd/system/kube-controller-manager.service`.

The unit leaves `--controllers` unset. The v1.32 default is `*`, which enables every controller that is on by default. The v1.32 page lists three controllers that stay disabled under `*`: `bootstrap-signer-controller`, `selinux-warning-controller`, and `token-cleaner-controller`. The same page gives the replication controller, the endpoints controller, the namespace controller, and the service accounts controller as examples of controllers that ship with Kubernetes. The default set also includes `certificatesigningrequest-signing-controller`. Each running controller watches objects through the API server and changes the cluster until live state matches the stored object. This process is a client of kube-apiserver.

`--cluster-cidr=10.200.0.0/16` is the Pod range on this unit. v1.32.3 registers `--allocate-node-cidrs` with default `false` in [`kubecloudshared.go`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/staging/src/k8s.io/cloud-provider/options/kubecloudshared.go). This unit leaves that flag unset, so node IPAM does not start. [`startNodeIpamController`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/cmd/kube-controller-manager/app/core.go) returns before it reads `--cluster-cidr`. The flag help says `--cluster-cidr` is used when `--allocate-node-cidrs=true`, and that the option is ignored when that flag is false. `--cluster-cidr` is not used to assign `Node.spec.podCIDR` in this lab. The machine database in lab 03 gives node-0 `10.200.0.0/24` and node-1 `10.200.1.0/24`, inside `10.200.0.0/16`. Lab 09 programs those prefixes on the bridge. Pod CIDRs in this tutorial come from that bridge config.

`--service-cluster-ip-range=10.32.0.0/24` on this unit is a node IPAM input. Its help text, in [`nodeipamcontroller.go`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/cmd/kube-controller-manager/app/options/nodeipamcontroller.go), says the option is used when `--allocate-node-cidrs=true` and ignored when that flag is false. `startNodeIpamController` is the reader in `core.go`, and it returns before it reads the value. The service-controller startup in that file returns immediately and does not read the flag.

A ClusterIP is the virtual IP assigned to a Service. kube-apiserver allocates each ClusterIP from the service range configured on the API server, and kube-proxy on each node redirects traffic for that address to an endpoint. This API server unit has no `--service-cluster-ip-range`. When that flag string is empty, [`getServiceIPAndRanges`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/cmd/kube-apiserver/app/options/completion.go) calls `ServiceIPRange` with an empty range. `ServiceIPRange` in [`pkg/controlplane/apiserver/options/options.go`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/pkg/controlplane/apiserver/options/options.go) then uses `DefaultServiceIPCIDR` from [`pkg/kubeapiserver/options/options.go`](https://github.com/kubernetes/kubernetes/blob/v1.32.3/pkg/kubeapiserver/options/options.go). That value is `10.0.0.0/24`: a `net.IPNet` for `10.0.0.0` with a 24-bit mask. The function logs that this default is deprecated and takes index 1 of the range as the API server Service IP. For `10.0.0.0/24` that address is `10.0.0.1`.

Lab 04's API server certificate lists `IP.1 = 10.32.0.1`. The comment above `[kube-api-server]` in `ca.conf` calls `10.32.0.1` the first address of `10.32.0.0/24`, reserved for internal cluster services. That address is the in-cluster `kubernetes` Service IP when the API server's own service range starts at `10.32.0.0`. With this unit, the range is `10.0.0.0/24` and the Service IP is `10.0.0.1`. A client that connects to `10.0.0.1` and verifies the serving certificate against that IP fails the check. The certificate's service-range IP is `10.32.0.1`.

`--cluster-signing-cert-file=/var/lib/kubernetes/ca.crt` and `--cluster-signing-key-file=/var/lib/kubernetes/ca.key` are the CA certificate and key used to sign cluster-scoped certificates. That is why `ca.key` from lab 04 sits on `server`. `--cluster-name=kubernetes` is the cluster instance prefix, and it matches the v1.32 default.

`--root-ca-file=/var/lib/kubernetes/ca.crt` is the PEM-encoded CA bundle the v1.32 flag text includes in the service account token secret. `--service-account-private-key-file=/var/lib/kubernetes/service-accounts.key` enables legacy secret-based service account tokens and signs them with that key. The API server signs issued ID tokens with `--service-account-signing-key-file`, and this lab points that flag at the same `service-accounts.key`. `--use-service-account-credentials=true` makes each controller use individual service account credentials. The [RBAC reference](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#controller-roles) says that with this flag, kube-controller-manager starts each controller using a separate service account. `--bind-address=0.0.0.0` listens on every interface for this process's HTTPS port. The v1.32 default for that port is 10257. `kubectl` reaches kube-apiserver on 6443. `--v=2` is log verbosity 2.

The kubeconfig path must match the file this lab moves into `/var/lib/kubernetes/`. The CIDR flags need careful reading: `--cluster-cidr=10.200.0.0/16` and `--service-cluster-ip-range=10.32.0.0/24` are inputs to node IPAM here, but the unit leaves `--allocate-node-cidrs` unset and v1.32.3 defaults it to false. Node IPAM therefore does not allocate `Node.spec.podCIDR`; lab 09 instead assigns worker Pod subnets from `machines.txt` column 4 through `10-bridge.conf`. The controller-manager's service range also does not configure kube-apiserver's Service range. That remains the API server's `10.0.0.0/24` default, so the in-cluster `kubernetes` Service is `10.0.0.1`, not the certificate's `10.32.0.1` SAN.

If the manager is restarting, first verify its kubeconfig path and API-server reachability in `journalctl -u kube-controller-manager`. If a Node has no `spec.podCIDR`, that is expected for this configuration; compare actual Pod addresses with the per-node bridge config instead.

```bash
mv kube-controller-manager.kubeconfig /var/lib/kubernetes/
```

```bash
mv kube-controller-manager.service /etc/systemd/system/
```

### Configure the Kubernetes Scheduler

**Intention.** Install the scheduler kubeconfig where `kube-scheduler.yaml` points, install that file where the unit's `--config` flag points, and install the unit.

**What this does.** `mv kube-scheduler.kubeconfig /var/lib/kubernetes/` creates `/var/lib/kubernetes/kube-scheduler.kubeconfig`. `mv kube-scheduler.yaml /etc/kubernetes/config/` creates `/etc/kubernetes/config/kube-scheduler.yaml`. `mv kube-scheduler.service /etc/systemd/system/` installs the unit. `ExecStart` is `/usr/local/bin/kube-scheduler --config=/etc/kubernetes/config/kube-scheduler.yaml --v=2`.

The yaml file is a `KubeSchedulerConfiguration` with `apiVersion: kubescheduler.config.k8s.io/v1`. `clientConnection.kubeconfig` is `/var/lib/kubernetes/kube-scheduler.kubeconfig`, the path the first `mv` creates. The v1.32 scheduler reference says its `--kubeconfig` flag is deprecated and ignored when `--config` is set, so the path inside this file is the path the process uses. Lab 05 built that kubeconfig for the user `system:kube-scheduler` and pointed it at `https://server.kubernetes.local:6443`. `leaderElection.leaderElect` is `true`, so the scheduler gains leadership before its main loop. The v1.32 reference describes that field as the setting for schedulers replicated for high availability. The scheduler watches for Pods that need a node, ranks the nodes that fit, and binds the Pod through the API server.

**Why this way.** The three paths agree: the unit's `--config`, the yaml's `clientConnection.kubeconfig`, and the two `mv` destinations. Leader election stays on in the file you install, so this scheduler takes a lease through the API server before it binds Pods. A scheduler that fails to reach the API server leaves Pods unbound.

**If this is wrong.** A kubeconfig path in the yaml that differs from `/var/lib/kubernetes/kube-scheduler.kubeconfig`, or an `apiVersion` or `kind` the binary rejects, makes kube-scheduler exit. `journalctl -u kube-scheduler` shows the config error. Pods then stay unbound.

```bash
mv kube-scheduler.kubeconfig /var/lib/kubernetes/
```

```bash
mv kube-scheduler.yaml /etc/kubernetes/config/
```

```bash
mv kube-scheduler.service /etc/systemd/system/
```

### Start the Controller Services

**Intention.** Load the three unit files and start kube-apiserver, kube-controller-manager, and kube-scheduler.

**What this does.** `systemctl daemon-reload` makes systemd read the units now in `/etc/systemd/system/`. `systemctl enable` links them to `multi-user.target`, which matches each file's `WantedBy`. `systemctl start` runs all three. Allow up to 10 seconds for the Kubernetes API Server to finish initializing.

**Why this way.** The controller manager and the scheduler are clients of the API server, so they need it listening. Each unit sets `Restart=on-failure` and `RestartSec=5`. A process that exits during those first seconds is started again five seconds later.

**If this is wrong.** Start with kube-apiserver. `systemctl status kube-apiserver` shows the restarts, and `journalctl -u kube-apiserver` shows why the process exited. The controller manager and the scheduler logs are the next read when the API server is active and those units are the ones restarting.

```bash
{
  systemctl daemon-reload

  systemctl enable kube-apiserver \
    kube-controller-manager kube-scheduler

  systemctl start kube-apiserver \
    kube-controller-manager kube-scheduler
}
```

**Intention.** See whether a control-plane unit is active, and learn the three commands you use when one of them keeps exiting.

**What this does.** `systemctl is-active kube-apiserver` prints the unit state. A unit that has finished starting prints `active`. `systemctl status kube-apiserver` adds the main process and the latest log lines. `journalctl -u kube-apiserver` prints that unit's log. Use the same three commands with `kube-controller-manager` or `kube-scheduler` when that unit is the one you are checking.

**Why this way.** `is-active`, `status`, and `journalctl -u` show the state and the exit reason while `Restart=on-failure` is bringing the process back. On a cluster where these processes are pods, you ask the same questions with `kubectl get pods -n kube-system` and the container log. In this lab you pass the unit name to systemd.

**If this is wrong.** After the 10 second wait, a healthy kube-apiserver prints `active`. When the command prints `activating`, `inactive`, or `failed`, read `status` and then `journalctl -u` for that unit before you change a flag. The log names the path or address in the error.

```bash
systemctl is-active kube-apiserver
```

```bash
systemctl status kube-apiserver
```

```bash
journalctl -u kube-apiserver
```

### Verification

**Intention.** Show that kubectl on `server`, using `admin.kubeconfig`, can reach the API server.

**What this does.** `kubectl cluster-info --kubeconfig admin.kubeconfig` prints the control-plane URL it just contacted. The line you want is `Kubernetes control plane is running at https://127.0.0.1:6443`.

**Why this way.** That URL is loopback because lab 05 wrote `admin.kubeconfig` with `--server=https://127.0.0.1:6443`, and you run kubectl on `server`. `--bind-address=0.0.0.0` accepts the connection on this machine. Port 6443 is the HTTPS port. The v1.32 kube-apiserver reference lists `--secure-port` with default 6443, and this unit leaves that flag unset. The lab 04 serving certificate includes `127.0.0.1`, so the CA embedded in `admin.kubeconfig` can verify the certificate for this URL. `admin.kubeconfig` stays in the working directory. The command passes it as a relative path.

**If this is wrong.** On the jumpbox, `127.0.0.1` is the jumpbox, so this command belongs on `server`. The curl at the end of the lab is the check from the jumpbox, and it uses `server.kubernetes.local`. A connection error here sends you to `journalctl -u kube-apiserver`.

```bash
kubectl cluster-info \
  --kubeconfig admin.kubeconfig
```

```text
Kubernetes control plane is running at https://127.0.0.1:6443
```

## RBAC for Kubelet Authorization

You are granting the API server permission to call the kubelet API on each worker. Metrics, container logs, and a command executed in a pod all arrive at kube-apiserver first. The API server then connects to the kubelet on the node that runs the pod. The [control-plane to node communication](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/) page lists that connection as the path for pod logs, for attaching to a running pod, and for port forwarding.

A SubjectAccessReview asks the API server whether a specific user may perform a verb on a resource. The [authorization docs](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access) describe it as the check the kubelet and extension API servers use for their own APIs.

Lab 09 installs `configs/kubelet-config.yaml` as `/var/lib/kubelet/kubelet-config.yaml`. That file sets `authorization.mode` to `Webhook`. `units/kubelet.service` starts the kubelet with `--config=/var/lib/kubelet/kubelet-config.yaml`, `--kubeconfig=/var/lib/kubelet/kubeconfig`, and `--v=2`. The mode for this tutorial is that config field. The [kubelet authentication and authorization docs](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) say that Webhook mode, with a kubeconfig, makes the kubelet send a SubjectAccessReview for every request to its HTTPS endpoint.

The kubelet maps the URL path to a node subresource. `/stats/*` is `nodes/stats`, `/metrics/*` is `nodes/metrics`, `/logs/*` is `nodes/log`, `/spec/*` is `nodes/spec`, and other paths are `nodes/proxy`. The docs warn that `nodes/proxy` grants access to the other kubelet APIs, including APIs that execute a command in any container on the node. That is the authorization check behind `kubectl exec`.

**Intention.** Create a cluster-wide role for those kubelet subresources and bind it to the user on the API server's kubelet client certificate.

**What this does.** These commands affect the whole cluster, and you run them once, on `server`. `kubectl apply` creates the ClusterRole and the ClusterRoleBinding in `kube-apiserver-to-kubelet.yaml`.

The ClusterRole `system:kube-apiserver-to-kubelet` is a set of permissions for the whole cluster. Its rules use the core API group (`apiGroups: ""`), the resources `nodes/proxy`, `nodes/stats`, `nodes/log`, `nodes/spec`, and `nodes/metrics`, and the verb `*`. The ClusterRoleBinding `system:kube-apiserver` sets `roleRef` to that ClusterRole and lists one subject, User `kubernetes`. Lab 04's kube-api-server certificate has CommonName `kubernetes`. kube-apiserver presents that certificate with `--kubelet-client-certificate` and `--kubelet-client-key`. The kubelet authenticates the caller from the certificate, then sends a SubjectAccessReview asking whether user `kubernetes` may call those resources. This binding is the allow.

**Why this way.** The resources and the verb in the manifest are the set the kubelet docs tell you to grant to the user identified by the API server's kubelet client certificate: verb `*` on `nodes/proxy`, `nodes/stats`, `nodes/log`, `nodes/spec`, and `nodes/metrics`. Logs need `nodes/log`, metrics need `nodes/metrics`, stats need `nodes/stats`, and exec needs `nodes/proxy`. The API server is the caller because kubectl talks to the API, and the API opens the kubelet connection.

**If this is wrong.** Before these objects exist, the SubjectAccessReview for user `kubernetes` comes back denied. `kubectl logs`, `kubectl exec`, and metrics then fail authorization. A successful `kubectl cluster-info` means the API server process is up, so you next check this binding and the kubelet webhook on the worker. Apply the file on `server`, where `admin.kubeconfig` points at loopback.

```bash
ssh root@server
```

```bash
kubectl apply -f kube-apiserver-to-kubelet.yaml \
  --kubeconfig admin.kubeconfig
```

### Verification

**Intention.** From the jumpbox, confirm that kube-apiserver answers on its DNS name and that the lab 04 CA trusts the serving certificate.

**What this does.** `curl --cacert ca.crt https://server.kubernetes.local:6443/version` requests the API server version over HTTPS. The JSON body includes `major`, `minor`, and `gitVersion`. The sample for this lab shows `gitVersion` `v1.32.3`.

**Why this way.** You run this on the jumpbox, in the directory where lab 04 wrote `ca.crt`. The URL host is `server.kubernetes.local`, which `ca.conf` lists as `DNS.5` on the API server certificate. `--bind-address=0.0.0.0` accepts that connection on `server`. Port 6443 is the `--secure-port` default in the v1.32 kube-apiserver reference, and this unit leaves the port unset. This is the off-box view of the same process `cluster-info` reached at `https://127.0.0.1:6443`.

**If this is wrong.** A certificate error means the jumpbox `ca.crt` and `/var/lib/kubernetes/kube-api-server.crt` come from different CAs, or the hostname differs from a name on that certificate. A connection error means kube-apiserver is stopped, or the jumpbox fails to connect to `server` on port 6443. On `server`, `journalctl -u kube-apiserver` is the log to read.

```bash
curl --cacert ca.crt \
  https://server.kubernetes.local:6443/version
```

```text
{
  "major": "1",
  "minor": "32",
  "gitVersion": "v1.32.3",
  "gitCommit": "32cc146f75aad04beaaa245a7157eb35063a9f99",
  "gitTreeState": "clean",
  "buildDate": "2025-03-11T19:52:21Z",
  "goVersion": "go1.23.6",
  "compiler": "gc",
  "platform": "linux/arm64"
}
```

Next: [Bootstrapping the Kubernetes Worker Nodes](09-bootstrapping-kubernetes-workers.md)
