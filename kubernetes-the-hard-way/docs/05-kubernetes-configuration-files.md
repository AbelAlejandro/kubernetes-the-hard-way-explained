# Generating Kubernetes Configuration Files for Authentication

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This repository's [LICENSE](../LICENSE) file is Apache License 2.0, and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

A kubeconfig joins three things a client needs: the API URL to dial, the CA that verifies the API server, and the client's own credential. A context selects one cluster entry and one user entry. Lab 04 created the certificates; this lab packages them for each caller, and later labs place each file at the path its process reads.

Five kubeconfigs (the two kubelets, kube-proxy, controller-manager, and scheduler) use `https://server.kubernetes.local:6443`. `admin.kubeconfig` is different: it uses `https://127.0.0.1:6443` because lab 08 runs that kubectl on `server`. Lab 10 separately creates `~/.kube/config` on the jumpbox, with the DNS URL for remote access. The CA verifies the server; the client certificate authenticates the caller. A connection failure, TLS-name/CA failure, and authorization denial are different boundaries—check the server URL and context first, then certificate identity, then API permissions.

## Client Authentication Configs

Each group writes one kubeconfig. Run them in the directory where lab 04 created `ca.crt` and the component certificate/key files; those are the input paths. `--kubeconfig=<file>` chooses the output file.

- [`set-cluster`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-cluster/) writes one cluster entry. `--server` is the API server URL. `--certificate-authority` is the CA file the client uses to verify the API server's serving certificate. `--embed-certs=true` stores that CA inside the cluster entry.
- [`set-credentials`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-credentials/) writes one user entry. The name you pass is the entry's key in this file. `--client-certificate` and `--client-key` point at the PEM files, and `--embed-certs=true` stores those bytes in the user entry. The API server takes the username from the certificate [CN](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#x509-client-certificates) and the groups from each O value.
- [`set-context`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-context/) writes one context. `--cluster` and `--user` name the cluster entry and the user entry. A context also has a namespace. These commands pass `--cluster` and `--user`, and the namespace field stays empty.
- [`use-context`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_use-context/) sets `current-context` to that context name. A process that loads the file takes its server, and the client certificate in the selected user entry, from that context. The controller-manager section explains how `--use-service-account-credentials=true` changes the credential each controller presents.

### The kubelet Kubernetes Configuration File

**Intention.** You give each worker's kubelet a kubeconfig that reaches this API server and presents that node's own client certificate, so the API server can recognize the kubelet as that node.

**What this does.** The loop writes `node-0.kubeconfig` and `node-1.kubeconfig`. In each file, `set-cluster` names the cluster `kubernetes-the-hard-way`, sets the CA file to `ca.crt`, embeds it, and sets the server to `https://server.kubernetes.local:6443`. `set-credentials` names the user `system:node:node-0` or `system:node:node-1` and embeds that host's certificate and key: `node-0.crt` with `node-0.key`, or `node-1.crt` with `node-1.key`. `set-context` names the context `default` and points it at cluster `kubernetes-the-hard-way` and that user. `use-context default` sets `current-context` to `default`. In `ca.conf`, section `node-0` has `CN = system:node:node-0` and `O = system:nodes`. Section `node-1` has `CN = system:node:node-1` and `O = system:nodes`. `units/kubelet.service` loads the file with `--kubeconfig=/var/lib/kubelet/kubeconfig` after the copy later in this lab. `kubectl config view --kubeconfig=node-0.kubeconfig` prints the cluster, the user, and `current-context` for the file you just wrote.

**Why this way.** The user-entry name is `system:node:node-0` or `system:node:node-1`, and that string is also the certificate CN, which is the username the API server records. The [Node authorizer](https://kubernetes.io/docs/reference/access-authn-authz/node/) authorizes a kubelet whose group is `system:nodes` and whose username is `system:node:<nodeName>`, and `<nodeName>` must match the node name the kubelet registers. `kubelet-config.yaml` sets `registerNode: true`. The kubelet command in the unit is `--config`, `--kubeconfig`, and `--v=2`, and the kubelet registers the machine hostname. In [lab 03](03-compute-resources.md), `hostname` prints `node-0` on node-0 and `node-1` on node-1. Each kubeconfig therefore embeds that node's certificate. The node sections in `ca.conf` set `extendedKeyUsage` to `clientAuth, serverAuth`. This kubeconfig uses the certificate as a client certificate. Lab 04 also copies `node-0.crt` to `/var/lib/kubelet/kubelet.crt` and `node-0.key` to `/var/lib/kubelet/kubelet.key` (and the same pair for `node-1`). `kubelet-config.yaml` points `tlsCertFile` and `tlsPrivateKeyFile` at those paths for the kubelet's own HTTPS server. The kubeconfig holds an embedded copy of the same PEM for calls to the API server. When you rotate a node certificate, update the serving files and this kubeconfig. The CA embedded here is how the kubelet verifies the API server certificate. The kubelet's `clientCAFile`, `/var/lib/kubelet/ca.crt`, is how the kubelet verifies clients that call the kubelet. `--embed-certs=true` stores the PEM bytes in the file you copy to the worker.

**If this is wrong.**

- **Wrong server URL.** These commands set `https://server.kubernetes.local:6443`. Lab 03 appends that name to `/etc/hosts` on the jumpbox (`cat hosts >> /etc/hosts`) and, through `cat hosts >> /etc/hosts` over SSH, on `server`, `node-0`, and `node-1`. `ca.conf` lists `DNS.5 = server.kubernetes.local` on the API server certificate. A server value of `https://127.0.0.1:6443` on the worker dials the worker. kube-apiserver runs on `server` with `--bind-address=0.0.0.0`.
- **Wrong client cert.** `node-0.kubeconfig` embeds `node-0.crt`. If `node-1` loads that file, the API server sees user `system:node:node-0` and group `system:nodes`. The Node authorizer requires `system:node:<nodeName>` to match the node name the kubelet registered. `units/kube-apiserver.service` includes `NodeRestriction` in `--enable-admission-plugins`. That plugin allows a kubelet in `system:nodes`, with a username `system:node:<nodeName>`, to modify its own Node object and Pods bound to that node, so this swapped certificate is limited to `node-0`.
- **Missing CA.** The cluster entry's `ca.crt` is how the client verifies the serving certificate. Lab 04 signed `kube-api-server.crt` with `ca.key`. A cluster entry missing that CA fails that check. The API server verifies this client certificate with `--client-ca-file=/var/lib/kubernetes/ca.crt`. Lab 08 installs that path from the same `ca.crt`.
- **Context not selected.** `use-context default` sets `current-context` to `default`, which points at cluster `kubernetes-the-hard-way` and the node user. With an empty `current-context`, the [kubeconfig load rules](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) find an empty context, and they fail when the server location is missing. The kubelet unit's API address is the server field in this file.

> The following commands must be run in the same directory used to generate the SSL certificates during the [Generating TLS Certificates](04-certificate-authority.md) lab.

```bash
for host in node-0 node-1; do
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443 \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-credentials system:node:${host} \
    --client-certificate=${host}.crt \
    --client-key=${host}.key \
    --embed-certs=true \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:node:${host} \
    --kubeconfig=${host}.kubeconfig

  kubectl config use-context default \
    --kubeconfig=${host}.kubeconfig
done
```

Results:

```text
node-0.kubeconfig
node-1.kubeconfig
```

### The kube-proxy Kubernetes Configuration File

**Intention.** You build one kubeconfig for kube-proxy, which both workers will load, so each proxy authenticates as `system:kube-proxy`.

**What this does.** These commands write `kube-proxy.kubeconfig`. The cluster name is `kubernetes-the-hard-way`, the CA file is `ca.crt` (embedded), and the server is `https://server.kubernetes.local:6443`. The user entry is named `system:kube-proxy` and embeds `kube-proxy.crt` and `kube-proxy.key`. The context is named `default`, its cluster is `kubernetes-the-hard-way`, its user is `system:kube-proxy`, and `current-context` is `default`. In `ca.conf`, section `kube-proxy` has `CN = system:kube-proxy` and `O = system:node-proxier`. `units/kube-proxy.service` starts kube-proxy with `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`. `configs/kube-proxy-config.yaml` sets `clientConnection.kubeconfig` to `/var/lib/kube-proxy/kubeconfig`. The copy later in this lab writes this file to that path on `node-0` and on `node-1`. Lab 09 installs the yaml and the unit.

**Why this way.** One certificate pair is shared. The API server records the same user and group from either worker: CN `system:kube-proxy`, O `system:node-proxier`. The server URL is `https://server.kubernetes.local:6443`, the same hosts entry and serving-certificate name as the kubelet files. `--embed-certs=true` puts `ca.crt`, `kube-proxy.crt`, and `kube-proxy.key` inside the file both nodes receive.

**If this is wrong.** The server URL, the CA, and `current-context` follow the same rules as the kubelet file. The client certificate in this file is `kube-proxy.crt`. A file that embeds `node-0.crt` presents CN `system:node:node-0` and group `system:nodes` for a kube-proxy process. Both workers load `/var/lib/kube-proxy/kubeconfig`, so the bytes you copy here are the bytes both proxies present.

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443 \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-credentials system:kube-proxy \
    --client-certificate=kube-proxy.crt \
    --client-key=kube-proxy.key \
    --embed-certs=true \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-proxy \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-proxy.kubeconfig
}
```

Results:

```text
kube-proxy.kubeconfig
```

### The kube-controller-manager Kubernetes Configuration File

**Intention.** You build the kubeconfig the controller-manager unit loads with `--kubeconfig`: the API server URL, the CA, and the controller-manager client certificate.

**What this does.** These commands write `kube-controller-manager.kubeconfig`. The cluster name is `kubernetes-the-hard-way`, the CA file is `ca.crt` (embedded), and the server is `https://server.kubernetes.local:6443`. The user entry is named `system:kube-controller-manager` and embeds `kube-controller-manager.crt` and `kube-controller-manager.key`. The context is named `default`, its cluster is `kubernetes-the-hard-way`, its user is `system:kube-controller-manager`, and `current-context` is `default`. In `ca.conf`, section `kube-controller-manager` has `CN = system:kube-controller-manager` and `O = system:kube-controller-manager`. `units/kube-controller-manager.service` passes `--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig` and `--use-service-account-credentials=true`. This lab copies the file to `root@server:~/`. [Lab 08](08-bootstrapping-kubernetes-controllers.md) moves it with `mv kube-controller-manager.kubeconfig /var/lib/kubernetes/`.

**Why this way.** The controller manager runs on `server`, and these commands set the server to `https://server.kubernetes.local:6443`. Lab 03's `/etc/hosts` on `server` resolves that name, the same hosts entry `node-0` and `node-1` receive, and the serving certificate lists it as `DNS.5`. The user entry embeds `kube-controller-manager.crt`. In `ca.conf` that certificate is `CN = system:kube-controller-manager` and `O = system:kube-controller-manager`.

The unit sets `--use-service-account-credentials=true`, so controllers use individual service-account credentials rather than all making requests as the controller-manager certificate identity. The manager kubeconfig still provides the API endpoint and CA and is the configuration source; do not infer that every controller request is authorized as `system:kube-controller-manager`. The RBAC reference describes the per-controller accounts and `system:controller:` roles.

**If this is wrong.** If `server.kubernetes.local` is missing from `/etc/hosts` on the server, lookup of `https://server.kubernetes.local:6443` fails. That URL is the server address in this file, and the unit loads the file with `--kubeconfig`. A missing `ca.crt` fails verification of `kube-api-server.crt`. An empty `current-context` leaves the load rules with an empty cluster selection, and they fail when the server location is missing. Embedding `admin.crt` stores CN `admin` and group `system:masters` as the certificate on the client built directly from this file. The unit opens `/var/lib/kubernetes/kube-controller-manager.kubeconfig`, the path lab 08's `mv kube-controller-manager.kubeconfig /var/lib/kubernetes/` creates.

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443 \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-credentials system:kube-controller-manager \
    --client-certificate=kube-controller-manager.crt \
    --client-key=kube-controller-manager.key \
    --embed-certs=true \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-controller-manager \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-controller-manager.kubeconfig
}
```

Results:

```text
kube-controller-manager.kubeconfig
```

### The kube-scheduler Kubernetes Configuration File

**Intention.** You build the kubeconfig kube-scheduler will use to call the API server with its own client certificate.

**What this does.** These commands write `kube-scheduler.kubeconfig`. The cluster name is `kubernetes-the-hard-way`, the CA file is `ca.crt` (embedded), and the server is `https://server.kubernetes.local:6443`. The user entry is named `system:kube-scheduler` and embeds `kube-scheduler.crt` and `kube-scheduler.key`. The context is named `default`, its cluster is `kubernetes-the-hard-way`, its user is `system:kube-scheduler`, and `current-context` is `default`. In `ca.conf`, section `kube-scheduler` has `CN = system:kube-scheduler` and `O = system:system:kube-scheduler`. `units/kube-scheduler.service` starts the process with `--config=/etc/kubernetes/config/kube-scheduler.yaml`. `configs/kube-scheduler.yaml` sets `clientConnection.kubeconfig` to `/var/lib/kubernetes/kube-scheduler.kubeconfig`. This lab copies the kubeconfig to `root@server:~/`. Lab 08 moves it to `/var/lib/kubernetes/` and moves the yaml to `/etc/kubernetes/config/`.

**Why this way.** The scheduler runs on `server` and dials `https://server.kubernetes.local:6443`. Lab 03's hosts entry on `server` resolves that name, the same name check as the controller-manager file. Copy the group from `ca.conf` exactly: `O = system:system:kube-scheduler`. The API server records that O value as the group when this client certificate is presented. The unit selects the scheduler settings through `--config`. The kubeconfig path sits in that yaml. Lab 08 moves the kubeconfig with `mv kube-scheduler.kubeconfig /var/lib/kubernetes/` and the yaml with `mv kube-scheduler.yaml /etc/kubernetes/config/`.

**If this is wrong.** The scheduler opens `/etc/kubernetes/config/kube-scheduler.yaml` and, through that file, `/var/lib/kubernetes/kube-scheduler.kubeconfig`. Those are the paths lab 08 creates from this kubeconfig and from `configs/kube-scheduler.yaml`. A wrong server URL, a missing `ca.crt`, or an empty `current-context` fails the same way as for the controller manager. Embedding `admin.crt` would present CN `admin` and group `system:masters` on the scheduler.

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443 \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-credentials system:kube-scheduler \
    --client-certificate=kube-scheduler.crt \
    --client-key=kube-scheduler.key \
    --embed-certs=true \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-scheduler \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-scheduler.kubeconfig
}
```

Results:

```text
kube-scheduler.kubeconfig
```

### The admin Kubernetes Configuration File

**Intention.** You build the kubeconfig kubectl will use on the server, presenting the admin client certificate to `https://127.0.0.1:6443`.

**What this does.** These commands write `admin.kubeconfig`. The cluster name is `kubernetes-the-hard-way`, the CA file is `ca.crt` (embedded), and the server is `https://127.0.0.1:6443`. The user entry is named `admin` and embeds `admin.crt` and `admin.key`. The context is named `default`, its cluster is `kubernetes-the-hard-way`, its user is `admin`, and `current-context` is `default`. In `ca.conf`, section `admin` has `CN = admin` and `O = system:masters`. The copy later in this lab places the file at `root@server:~/admin.kubeconfig`. Lab 08 runs `kubectl cluster-info --kubeconfig admin.kubeconfig` and `kubectl apply -f kube-apiserver-to-kubelet.yaml --kubeconfig admin.kubeconfig` on the server. Lab 09 runs `kubectl get nodes --kubeconfig admin.kubeconfig` there. The cluster-info sample in lab 08 is `Kubernetes control plane is running at https://127.0.0.1:6443`, the server value these commands set.

On `server`, loopback reaches kube-apiserver and `127.0.0.1` is an IP SAN. The other five files use the `server.kubernetes.local` hosts entry and DNS SAN. The admin certificate has CN `admin` and group `system:masters`; official guidance calls that a break-glass super-user group that can bypass authorization such as RBAC. This repository has no admin ClusterRoleBinding: the manifest here binds user `kubernetes` for API-server-to-kubelet calls. Lab 10 creates a separate jumpbox `~/.kube/config` with the DNS URL, rather than reusing this server-local file.

**If this is wrong.** Using this file on the jumpbox dials the jumpbox loopback at `https://127.0.0.1:6443`. Lab 10's jumpbox kubeconfig uses `https://server.kubernetes.local:6443` for remote kubectl. Embedding `kube-proxy.crt` would present CN `system:kube-proxy` and group `system:node-proxier`. A missing `ca.crt` fails verification of the serving certificate. An empty `current-context` leaves the cluster selection empty, and the lab 08 kubectl commands take their server address from `--kubeconfig admin.kubeconfig`.

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://127.0.0.1:6443 \
    --kubeconfig=admin.kubeconfig

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key \
    --embed-certs=true \
    --kubeconfig=admin.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=admin \
    --kubeconfig=admin.kubeconfig

  kubectl config use-context default \
    --kubeconfig=admin.kubeconfig
}
```

Results:

```text
admin.kubeconfig
```

## Distribute the Kubernetes Configuration Files

**Intention.** You install each worker's kubelet kubeconfig, and the shared kube-proxy kubeconfig, on the paths those processes open.

**What this does.** For `node-0` and for `node-1`, the loop creates `/var/lib/kube-proxy` and `/var/lib/kubelet`, copies `kube-proxy.kubeconfig` to `/var/lib/kube-proxy/kubeconfig`, and copies `node-0.kubeconfig` or `node-1.kubeconfig` to `/var/lib/kubelet/kubeconfig` on that host. `kubelet.service` reads `--kubeconfig=/var/lib/kubelet/kubeconfig`. kube-proxy reads `/var/lib/kube-proxy/kubeconfig` through `clientConnection.kubeconfig` in `kube-proxy-config.yaml`. Lab 09 installs the unit files and that yaml. The kubeconfig bytes on the workers are the ones this copy places.

**Why this way.** The remote file name is `kubeconfig` in each component directory. Those are the paths in the kubelet unit and in the proxy config. The jumpbox keeps the source names `node-0.kubeconfig`, `node-1.kubeconfig`, and `kube-proxy.kubeconfig`. `node-0` receives the file that embeds `node-0.crt`. `node-1` receives the file that embeds `node-1.crt`. Both hosts receive the same `kube-proxy.kubeconfig`.

**If this is wrong.** If `node-1` receives `node-0.kubeconfig` at `/var/lib/kubelet/kubeconfig`, its kubelet presents `system:node:node-0`. A copy that misses `/var/lib/kubelet/kubeconfig` or `/var/lib/kube-proxy/kubeconfig` leaves kubelet and kube-proxy opening a missing file at the path in the unit and in the proxy config.

```bash
for host in node-0 node-1; do
  ssh root@${host} "mkdir -p /var/lib/{kube-proxy,kubelet}"

  scp kube-proxy.kubeconfig \
    root@${host}:/var/lib/kube-proxy/kubeconfig \

  scp ${host}.kubeconfig \
    root@${host}:/var/lib/kubelet/kubeconfig
done
```

**Intention.** You place `admin.kubeconfig`, `kube-controller-manager.kubeconfig`, and `kube-scheduler.kubeconfig` in the server home directory that lab 08 uses.

**What this does.** The command copies those three files to `root@server:~/`. Lab 08 runs `mv kube-controller-manager.kubeconfig /var/lib/kubernetes/`, which is the directory in `--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig`. It runs `mv kube-scheduler.kubeconfig /var/lib/kubernetes/`, matching `clientConnection.kubeconfig` in `kube-scheduler.yaml`, and `mv kube-scheduler.yaml /etc/kubernetes/config/`, matching `--config` in `kube-scheduler.service`. `admin.kubeconfig` stays in the server home directory. The kubectl commands in labs 08 and 09 pass `--kubeconfig admin.kubeconfig`.

**Why this way.** Controller-manager and scheduler are systemd services on `server`. kubectl uses the admin file from that same home directory when you are logged in as root on `server`. kube-apiserver is started from `kube-apiserver.service`, which serves with `--tls-cert-file` and `--tls-private-key-file` and checks clients with `--client-ca-file`. These three files are the client bundles for controller-manager, scheduler, and kubectl.

**If this is wrong.** Lab 08 moves `kube-controller-manager.kubeconfig` and `kube-scheduler.kubeconfig` from the server home directory into `/var/lib/kubernetes/`. A copy into a different directory means those `mv` commands miss the files, and the units open `/var/lib/kubernetes/kube-controller-manager.kubeconfig` and `/var/lib/kubernetes/kube-scheduler.kubeconfig`. If `admin.kubeconfig` is absent from that home directory, the lab 08 and lab 09 commands that pass `--kubeconfig admin.kubeconfig` open a missing file. Lab 08 runs them in the root shell on `server`. Lab 09 runs `ssh root@server "kubectl get nodes --kubeconfig admin.kubeconfig"` from the jumpbox.

```bash
scp admin.kubeconfig \
  kube-controller-manager.kubeconfig \
  kube-scheduler.kubeconfig \
  root@server:~/
```

Next: [Generating the Data Encryption Config and Key](06-data-encryption-keys.md)
