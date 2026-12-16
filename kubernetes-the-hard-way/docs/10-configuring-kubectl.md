# Configuring kubectl for Remote Access

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. In this repo, the LICENSE file is the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and README.md and COPYRIGHT.md name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

> Run the commands in this lab from the `jumpbox` machine.

## Where this fits

The workers and control plane are running; this lab moves the operator's client from `server` to `jumpbox`. A kubeconfig tells kubectl where to connect, which CA to trust, and which identity to present. The `admin.kubeconfig` from lab 05 targets `127.0.0.1`, which works only when kubectl runs on `server`. Here you create a separate default `~/.kube/config` targeting `https://server.kubernetes.local:6443`, resolved by the jumpbox's `/etc/hosts`.

The request path to test is: hosts lookup → TCP port 6443 → API-server TLS certificate verification → admin client-certificate authentication → authorization. Success at one boundary does not prove the next. The admin certificate's `system:masters` group is the documented break-glass super-user path; it bypasses authorization such as RBAC. The repo does not create an admin ClusterRoleBinding.

## The Admin Kubernetes Configuration File

Each kubeconfig requires a Kubernetes API Server to connect to. You should be able to ping `server.kubernetes.local` from the jumpbox. The `/etc/hosts` line from lab 03 is what resolves that name.

**Intention.** Confirm that `https://server.kubernetes.local:6443` answers TLS from the jumpbox before you store that address as kubectl's server.

**What this does.** `curl` resolves `server.kubernetes.local`, opens TCP to port 6443, and trusts `ca.crt` (`--cacert`). The request path is `/version`. A JSON body means the hosts entry resolved to a machine that accepted the connection, the server certificate chained to `ca.crt`, and the dialed name matched a SAN on that certificate. `ca.crt` stays on the jumpbox as the trust anchor curl uses to verify the server certificate. The kubectl steps below present `admin.crt`. Lab 04 signed `kube-api-server.crt` with that same `ca.crt`.

The kube-apiserver unit binds `0.0.0.0`; its default secure port is 6443. For TLS, this URL's hostname must match a serving-certificate SAN and the signer must match `ca.crt`. The certificate has DNS SAN `server.kubernetes.local` and IP SAN `127.0.0.1`, which cover this jumpbox URL and the server-local URL from lab 05. Note the in-cluster caveat from lab 04: DNS.4 is `kubernetes.svc.cluster.local` (missing `.default`), and the certificate IP SAN `10.32.0.1` does not match the API server's default `kubernetes` Service IP `10.0.0.1`.

Interpret this check by boundary. A lookup or connection failure points to the jumpbox hosts entry, route, listener, or port; a TLS error points to the CA or dialed-name SAN. Ping is only ICMP and does not prove TCP/6443 works. The raw machine IP from `machines.txt` is not a SAN in this certificate, so this lab uses the DNS name.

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

**Intention.** Generate a kubeconfig file suitable for authenticating as the `admin` user, aimed at the jumpbox server URL, in the default file `kubectl` reads.

**What this does.** With `KUBECONFIG` unset, these commands write `$HOME/.kube/config`, the default file `config` under `$HOME/.kube` ([Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)). `set-cluster` names the cluster `kubernetes-the-hard-way`, sets `server` to `https://server.kubernetes.local:6443`, and embeds `ca.crt` as the cluster certificate-authority data because `--embed-certs=true` is set on that command ([set-cluster](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-cluster/)). `set-credentials` names the user `admin` and omits `--embed-certs`. kubectl stores the absolute path of `admin.crt` and the absolute path of `admin.key`, resolved from the directory where you run the command ([set-credentials](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-credentials/)). `set-context` creates the context `kubernetes-the-hard-way` with cluster `kubernetes-the-hard-way` and user `admin`. `use-context` makes that the current context. kubectl uses the current context to reach the API server, so the verification commands below pick up this file on their own.

**Why this way.** Lab 05's `admin.kubeconfig` has `--server=https://127.0.0.1:6443` for kubectl running on the server. This file has `--server=https://server.kubernetes.local:6443` for kubectl running on the jumpbox. The certificate authority stays `ca.crt`. The client certificate stays `admin.crt` with key `admin.key`. TLS compares the hostname in the server URL to the certificate SANs, and `server.kubernetes.local` is DNS.5. The admin certificate subject in `ca.conf` is `CN = admin` and `O = system:masters`. kube-apiserver is started with `--client-ca-file=/var/lib/kubernetes/ca.crt`, the server's copy of the same CA. It authenticates a client certificate signed by that CA, takes the common name as the username, and takes the organization as the group ([X.509 client certificates](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#x509-client-certificates)). Requests from this kubeconfig present the admin certificate, so the identity is that subject. The kubelet kubeconfig is a separate file for a separate caller. Lab 05 wrote `node-0.kubeconfig` with user `system:node:node-0` and client certificate `node-0.crt`, subject `CN = system:node:node-0` and `O = system:nodes`, and copied it to `/var/lib/kubelet/kubeconfig` on node-0. The kubelet process presents that node certificate when it registers its node. Your kubectl presents the admin certificate.

**If this is wrong.** `ca.crt`, `admin.crt`, and `admin.key` have to be in the working directory, the directory where lab 04 wrote them and lab 05 built the kubeconfigs. `set-cluster` passes `--embed-certs=true`, so the CA bytes are stored in the cluster entry. Lab 05's `set-credentials` for `admin.kubeconfig` passes `--embed-certs=true`, so that file contains the bytes of `admin.crt` and `admin.key`. These commands omit `--embed-certs` on `set-credentials`, so this file stores the absolute paths of `admin.crt` and `admin.key` from this directory. After the file exists, kubectl opens those paths. Connection refused means nothing is listening at that IP and port, or a firewall or route problem. A certificate error means the dialed name is missing from the SANs, or the CA embedded in the kubeconfig is a different authority from the signer of the API server certificate.

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key

  kubectl config set-context kubernetes-the-hard-way \
    --cluster=kubernetes-the-hard-way \
    --user=admin

  kubectl config use-context kubernetes-the-hard-way
}
```

Those commands create `~/.kube/config`. You can run `kubectl` on the jumpbox and it reads that file.

## Verification

**Intention.** Check the version of the remote Kubernetes cluster through the kubeconfig you just wrote.

**What this does.** `kubectl version` loads the current context from `~/.kube/config`. The client version is the local kubectl binary. The server version is kube-apiserver's answer at the context's server URL. The client verifies the server certificate with the embedded CA and presents `admin.crt`, so the API server can authenticate the caller as `CN = admin`, `O = system:masters`.

**Why this way.** A server version line means the jumpbox completed the path you will use for later kubectl commands: hosts lookup, TCP to 6443, TLS to a name on the certificate, and the admin client certificate. The curl above checked reachability and the server certificate. This command adds the admin client identity.

**If this is wrong.** Connection refused means nothing is listening at the resolved IP and port, or a firewall or route problem. A certificate error means the dialed name is missing from the SANs, or the CA in the kubeconfig is a different authority from the signer of the API server certificate. If kubectl fails to open `admin.crt` or `admin.key`, the absolute paths `set-credentials` recorded do not point at readable files.

```bash
kubectl version
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
Server Version: v1.32.3
```

**Intention.** List the nodes in the remote Kubernetes cluster.

**What this does.** `kubectl get nodes` is an authenticated request to kube-apiserver, `GET /api/v1/nodes`. kube-apiserver reads those Node objects from etcd. etcd is the [backing store for all cluster data](https://kubernetes.io/docs/concepts/architecture/#etcd). On this cluster the API server uses `--etcd-servers=http://127.0.0.1:2379`, so that read happens on the server. Your kubectl talks to the API server. The API server talks to etcd.

**Why this way.** Lab 09 starts each kubelet with `--kubeconfig=/var/lib/kubelet/kubeconfig` and a kubelet config that sets `registerNode: true`. With node self-registration, the kubelet registers itself with the API server ([Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/#self-registration-of-nodes)). Workers must already have registered in lab 09, or the node list is empty. Lab 09 checked the list by SSHing to the server and running kubectl with `admin.kubeconfig`. You run the same read from the jumpbox, using the current context and the admin certificate. The group `system:masters` on `admin.crt` is a break-glass super-user group that bypasses authorization such as RBAC ([PKI certificates and requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)), which is why this request is authorized.

**If this is wrong.** An empty list means the API accepted the request and the Node list in etcd is empty, which is the state before those kubelets register. Connection refused and certificate errors are the same dial and TLS mechanisms as above. The kubelet file on node-0 presents `CN = system:node:node-0` and `O = system:nodes`, the node identity that kubelet uses for its own node. This command presents the admin subject from `admin.crt`.

```bash
kubectl get nodes
```

```
NAME     STATUS   ROLES    AGE    VERSION
node-0   Ready    <none>   10m   v1.32.3
node-1   Ready    <none>   10m   v1.32.3
```

Next: [Provisioning Pod Network Routes](11-pod-network-routes.md)
