# Smoke Test

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This copy's [LICENSE](../LICENSE) is Apache 2.0, and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

This is the course's end-to-end test: each result crosses a different handoff, so start troubleshooting at the first one that fails. The Secret test follows API server → encryption provider → etcd. The Deployment test follows desired state → controller-created ReplicaSet and Pod → scheduler binding → kubelet → containerd. Port-forward, logs, and exec follow kubectl → API server → kubelet, and depend on the API-server-to-kubelet authorization configured in lab 08. The NodePort test follows a node address and port through kube-proxy to a ready Pod endpoint, then through the worker's Pod network.

## Data Encryption

You are proving encryption at rest for a Secret. The path is `kubectl` to kube-apiserver, which encrypts, then etcd, which stores the ciphertext, then `etcdctl get` on `server`, which prints the raw record. A stored value missing the prefix `k8s:enc:aescbc:v1:key1` means the `aescbc` provider and `key1` from lab 06 did not encrypt this write.

[Encrypting Confidential Data at Rest](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/tasks/administer-cluster/encrypt-data.md) is the v1.32 page for this check.

**Intention.** Create a new Secret so the next command can show the bytes etcd stored for that write.

**What this does.** `kubectl create secret generic` creates a Secret named `kubernetes-the-hard-way` in the `default` namespace. `--from-literal=mykey=mydata` sets data key `mykey` to `mydata`. kube-apiserver accepts the object. `units/kube-apiserver.service` sets `--encryption-provider-config=/var/lib/kubernetes/encryption-config.yaml`. Lab 06 rendered that file from `configs/encryption-config.yaml`, and lab 08 moved it to `/var/lib/kubernetes/`. The file lists resource `secrets`, provider `aescbc` with key name `key1`, then `identity: {}`. The encryption page says the first provider encrypts resources written into storage, and on a read each provider that matches the stored data is tried in order. This write is encrypted with `aescbc` and `key1`. etcd stores the ciphertext at `/registry/secrets/default/kubernetes-the-hard-way`.

**Trace the write.** `kubectl create secret` sends the object to kube-apiserver. The API server encrypts `secrets` with the first provider and first key, then writes ciphertext to etcd. The next step reads etcd directly; an API read would go back through kube-apiserver and return decrypted data instead.

**If this is wrong.** An error from kubectl points at the admin kubeconfig from lab 10 or kube-apiserver from lab 08. A successful create still leaves the etcd bytes unread. The next command is the encryption check.

```bash
kubectl create secret generic kubernetes-the-hard-way \
  --from-literal="mykey=mydata"
```

**Intention.** Read the raw etcd value for this Secret. The provider prefix is in that value. On the API path, kube-apiserver decrypts before kubectl prints the Secret.

**What this does.** From the jumpbox you SSH to `server` and run `etcdctl get /registry/secrets/default/kubernetes-the-hard-way`. etcdctl prints the key and the value. `hexdump -C` shows both. The key text is `/registry/secrets/default/kubernetes-the-hard-way`. In the sample, the value starts with `k8s:enc:aescbc:v1:key1`. The verification section says a stored Secret prefixed with `k8s:enc:aescbc:v1:` means the `aescbc` provider encrypted the data, and the key name after that prefix has to match the `EncryptionConfiguration`. Here that name is `key1`, so the prefix you look for is `k8s:enc:aescbc:v1:key1`. The bytes after the prefix are ciphertext.

**Why this way.** `units/etcd.service` sets `--listen-client-urls http://127.0.0.1:2379` and `--advertise-client-urls http://127.0.0.1:2379`, so etcdctl runs on `server`, where that address is local, with no TLS flags. The same verification section shows `kubectl get secret` returning `mykey: bXlkYXRh`, the base64 form of `mydata`, because kube-apiserver decrypted the object on the way out. The hexdump is where the prefix is visible. A plain-text Secret, the form the page describes when the `identity` provider writes the resource as-is, is the stored object with that prefix absent. The page calls the `identity` provider plain text and says it provides no confidentiality protection. The default with no encryption config is the same plain-text representation in etcd.

**If this is wrong.** A value missing `k8s:enc:aescbc:v1:key1` means kube-apiserver stored this Secret as plain text. That isolates lab 06 and the API server flag from lab 08: `--encryption-provider-config` is not in effect, or `identity` is the first provider. A prefix `k8s:enc:aescbc:v1:` with a different key name means a different key encrypted the write. An etcdctl connection error points at etcd from lab 07. A missing key means this Secret is absent from this etcd.

```bash
ssh root@server \
    'etcdctl get /registry/secrets/default/kubernetes-the-hard-way | hexdump -C'
```

```text
00000000  2f 72 65 67 69 73 74 72  79 2f 73 65 63 72 65 74  |/registry/secret|
00000010  73 2f 64 65 66 61 75 6c  74 2f 6b 75 62 65 72 6e  |s/default/kubern|
00000020  65 74 65 73 2d 74 68 65  2d 68 61 72 64 2d 77 61  |etes-the-hard-wa|
00000030  79 0a 6b 38 73 3a 65 6e  63 3a 61 65 73 63 62 63  |y.k8s:enc:aescbc|
00000040  3a 76 31 3a 6b 65 79 31  3a 4f 1b 80 d8 89 72 f4  |:v1:key1:O....r.|
00000050  60 8a 2c a0 76 1a e1 dc  98 d6 00 7a a4 2f f3 92  |`.,.v......z./..|
00000060  87 63 c9 22 f4 58 c8 27  b9 ff 2c 2e 1a b6 55 be  |.c.".X.'..,...U.|
00000070  d5 5c 4d 69 82 2f b7 e4  b3 b0 12 e1 58 c4 9c 77  |.\Mi./......X..w|
00000080  78 0c 1a 90 c9 c1 23 6c  73 8e 6e fd 8e 9c 3d 84  |x.....#ls.n...=.|
00000090  7d bf 69 81 ce c9 aa 38  be 3b dd 66 aa a3 33 27  |}.i....8.;.f..3'|
000000a0  df be 6d ac 1c 6d 8a 82  df b3 19 da 0f 93 94 1e  |..m..m..........|
000000b0  e0 7d 46 8d b5 14 d0 c5  97 e2 94 76 26 a8 cb 33  |.}F........v&..3|
000000c0  57 2a d0 27 a6 5a e1 76  a7 3f f0 b7 0a 7b ff 53  |W*.'.Z.v.?...{.S|
000000d0  cf c9 1a 18 5b 45 f8 b1  06 3b a9 45 02 76 23 61  |....[E...;.E.v#a|
000000e0  5e dc 86 cf 8e a4 d3 c9  5c 6a 6f e6 33 7b 5b 8f  |^.......\jo.3{[.|
000000f0  fb 8a 14 74 58 f9 49 2f  97 98 cc 5c d4 4a 10 1a  |...tX.I/...\.J..|
00000100  64 0a 79 21 68 a0 9e 7a  03 b7 19 e6 20 e4 1b ce  |d.y!h..z.... ...|
00000110  91 64 ce 90 d9 4f 86 ca  fb 45 2f d6 56 93 68 e1  |.d...O...E/.V.h.|
00000120  0b aa 8c a0 20 a6 97 fa  a1 de 07 6d 5b 4c 02 96  |.... ......m[L..|
00000130  31 70 20 83 16 f9 0a 22  5c 63 ad f1 ea 41 a7 1e  |1p ...."\c...A..|
00000140  29 1a d4 a4 e9 d7 0c 04  74 66 04 6d 73 d8 2e 3f  |).......tf.ms..?|
00000150  f0 b9 2f 77 bd 07 d7 7c  42 0a                    |../w...|B.|
0000015a
```

In that hexdump the first ASCII run is the etcd key, `/registry/secrets/default/kubernetes-the-hard-way`. After the newline, the value starts with `k8s:enc:aescbc:v1:key1`. That is the `aescbc` provider and the `key1` encryption key from `configs/encryption-config.yaml`.

## Deployments

A Deployment stores the desired number and template of Pods. kube-controller-manager's deployment controller creates a ReplicaSet; the ReplicaSet creates Pods; kube-scheduler binds an unassigned Pod to a node; then that node's kubelet asks containerd over CRI to start it. The kubelet's configured socket is `unix:///var/run/containerd/containerd.sock`. This is a sequence of state handoffs, not one command launching a container.

You are proving that path for one [nginx](https://nginx.org/en/) Pod. The fields this command sets are the image, the replica count, and the label. The container port shows up later, on the port-forward and on the Service.

**Intention.** Ask the cluster to run nginx so the later checks have a Pod.

**What this does.** `kubectl create deployment nginx --image=nginx:latest` creates a Deployment named `nginx`. The image field is `nginx:latest`. kubectl v1.32.3 sets the label `app` to the Deployment name on the Deployment and on the Pod template, and the selector matches that label, so the label is `app=nginx`. The command omits `--replicas`. The [kubectl create deployment](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/kubectl/generated/kubectl_create/kubectl_create_deployment.md) reference says `--replicas` defaults to 1, so `.spec.replicas` is 1. The command omits `--port`. That flag defaults to `-1`, and kubectl adds a container port only when `--port` is zero or greater. This Pod template therefore carries the image `nginx:latest`, one replica, and the label `app=nginx`. The container name is taken from the image name, `nginx`. The nginx process in that image listens on port 80. The deployment controller creates the ReplicaSet, the ReplicaSet creates the Pod, kube-scheduler from lab 08 binds it, and the kubelet has containerd run `nginx:latest`.

One replica is enough to exercise the chain. The generated Pod name can change, but its `app=nginx` label is the stable selector used below.

If kubectl cannot create the Deployment, inspect the jumpbox kubeconfig and API server first. If no Pod appears, inspect the deployment controller and its ReplicaSet. `Pending` points to scheduling or image acquisition; compare node readiness and scheduler activity, then inspect kubelet/containerd if the Pod has been assigned but the image is still being prepared. A running Pod proves neither cross-node routes nor Service forwarding.

```bash
kubectl create deployment nginx \
  --image=nginx:latest
```

**Intention.** List the Pod this Deployment created and confirm it is Running.

**What this does.** `kubectl get pods -l app=nginx` lists Pods with label `app=nginx`. The sample name `nginx-56fcf95486-c8dnx` follows the Deployment page's ReplicaSet name pattern, `[DEPLOYMENT-NAME]-[HASH]`, plus a Pod suffix. Status `Running` matches the pod lifecycle page: the Pod is bound to a node, the containers have been created, and at least one is running or starting. The sample's `1/1` Ready is that one container reported ready.

**Why this way.** The hash changes when the Pod template changes, and the suffix changes when the Pod is recreated. The label stays `app=nginx`, so the selector still finds it.

**If this is wrong.** An empty list means the ReplicaSet has not created a Pod. That points at the deployment controller in kube-controller-manager. Status `Pending` points at scheduling or the image download described above. Port-forward, logs, exec, and the Service need this Pod in `Running`.

```bash
kubectl get pods -l app=nginx
```

```bash
NAME                     READY   STATUS    RESTARTS   AGE
nginx-56fcf95486-c8dnx   1/1     Running   0          8s
```

### Port Forwarding

Port forwarding proves a TCP connection from the jumpbox to a port inside the Pod. `kubectl port-forward` listens on the jumpbox and asks kube-apiserver to connect to the kubelet on the Pod's node. The kubelet connects to the container's port. [Use Port Forwarding to Access Applications in a Cluster](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/tasks/access-application-cluster/port-forward-access-application-cluster.md) says connections to the local port are forwarded to the Pod port, and that this is implemented for TCP ports. The command stays in the foreground.

That kubelet call depends on the RBAC from lab 08. `configs/kubelet-config.yaml` sets `authorization.mode` to `Webhook`, disables anonymous authentication, and serves on port `10250`. kube-apiserver connects with `--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt` and `--kubelet-client-key=/var/lib/kubernetes/kube-api-server.key`, and it checks the kubelet certificate with `--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt`. The client certificate CN is `kubernetes`. Lab 08 binds user `kubernetes` to ClusterRole `system:kube-apiserver-to-kubelet`. `configs/kube-apiserver-to-kubelet.yaml` grants verb `*` on `nodes/proxy`, `nodes/stats`, `nodes/log`, `nodes/spec`, and `nodes/metrics`. [Kubelet authentication/authorization](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/access-authn-authz/kubelet-authn-authz.md) maps `/stats/*` to `nodes/stats`, `/metrics/*` to `nodes/metrics`, `/logs/*` to `nodes/log`, and `/spec/*` to `nodes/spec`. The table's remaining row, "all others," is `nodes/proxy`. In v1.32.3 the kubelet serves port-forward on `/portForward/`, exec on `/exec/`, and container logs on `/containerLogs/`. `GetRequestAttributes` in `pkg/kubelet/server/auth.go` assigns each of those paths the subresource `proxy`. Lab 09 installs `socat` and says that binary enables `kubectl port-forward`.

**Intention.** Save the nginx Pod's current name. The generated suffix changes every time the Pod is created, and the later commands need this name.

**What this does.** The jsonpath `{.items[0].metadata.name}` reads the first Pod with label `app=nginx` into `POD_NAME`.

**Why this way.** `kubectl port-forward`, `kubectl logs`, and `kubectl exec` take that object name. The label selects the same Pod the previous list showed.

**If this is wrong.** An empty `POD_NAME` means the label matched no Pod. The Deployment section is where that Pod is created.

```bash
POD_NAME=$(kubectl get pods -l app=nginx \
  -o jsonpath="{.items[0].metadata.name}")
```

**Intention.** Forward port 8080 on the jumpbox to port 80 in the nginx container, and leave that forward running.

**What this does.** `kubectl port-forward $POD_NAME 8080:80` listens locally and forwards TCP to port 80 of the Pod. The sample prints `Forwarding from 127.0.0.1:8080 -> 80` and the IPv6 localhost line. You leave this terminal here and run curl in another one.

**Why this way.** The Deployment command omitted `--port`, so the Pod template has the image and the label, and the listen port is the one nginx uses, port 80. Local port 8080 is the port on the jumpbox. The path is kubectl, then kube-apiserver, then the kubelet on the node in `spec.nodeName`, then the container port.

**If this is wrong.** `Forbidden` means the kubelet webhook rejected kube-apiserver. That isolates lab 08: ClusterRole `system:kube-apiserver-to-kubelet`, the binding of user `kubernetes`, and the resources `nodes/proxy`, `nodes/stats`, `nodes/log`, `nodes/spec`, and `nodes/metrics`. It also isolates `authorization.mode: Webhook` in the kubelet config from lab 09. If the forward starts but cannot reach the container port, check the selected Pod, its node, and whether the nginx container is running and listening on port 80. A Pod that is still Pending or Waiting has no nginx process listening on port 80.

```bash
kubectl port-forward $POD_NAME 8080:80
```

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

**Intention.** Send an HTTP request through the local forward and read nginx's response headers.

**What this does.** In a new terminal, `curl --head http://127.0.0.1:8080` sends an HTTP HEAD to the forwarded port. The request travels the port-forward path to port 80 in the container. The sample is `HTTP/1.1 200 OK` with `Server: nginx/1.27.4`. The port-forward terminal prints `Handling connection for 8080` when this request arrives.

**Why this way.** HEAD asks for headers on the TCP connection the forward already opened. `Server: nginx/1.27.4` is the nginx build recorded in this lesson's sample, from the `nginx:latest` image the Deployment started.

**If this is wrong.** Connection refused on `127.0.0.1:8080` means the port-forward process is not listening. A `Server` header without `nginx` means the forward reached a different port.

```bash
curl --head http://127.0.0.1:8080
```

```text
HTTP/1.1 200 OK
Server: nginx/1.27.4
Date: Sun, 06 Apr 2025 17:17:12 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Wed, 05 Feb 2025 11:06:32 GMT
Connection: keep-alive
ETag: "67a34638-267"
Accept-Ranges: bytes
```

**Intention.** Stop the port forward so local port 8080 is released.

**What this does.** Switch back to the port-forward terminal and press Ctrl-C. The sample shows `Handling connection for 8080` and then `^C`.

**Why this way.** The forward stays in the foreground until you interrupt it. You stop it after the HEAD request has been handled.

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
Handling connection for 8080
^C
```

### Logs

Logs prove the kubelet captured nginx's output and served it. [Logging](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/cluster-administration/logging.md) says the container runtime redirects an application's stdout and stderr, the kubelet integrates that through the CRI logging format, and `kubectl logs` reads it. The kubelet makes logs available through the Kubernetes API. When you run `kubectl logs`, the kubelet on the node reads the log file and returns it. kubectl talks to kube-apiserver, and kube-apiserver calls that kubelet with the client certificate and the lab 08 ClusterRole from the port-forward section. On the kubelet, this Pod log request is authorized as `nodes/proxy`. The kubelet auth page maps `/logs/*` to `nodes/log` and the remaining paths to `nodes/proxy`. v1.32.3 registers `/logs/` in `InstallSystemLogHandler` and container logs at `/containerLogs/`. `/containerLogs/` takes the `nodes/proxy` row. The role grants verb `*` on `nodes/log` and on `nodes/proxy`.

**Intention.** Print the nginx container log and find the HEAD request from the port-forward.

**What this does.** `kubectl logs $POD_NAME` requests the log for that Pod. kube-apiserver calls the kubelet on `spec.nodeName`. The kubelet reads the current log file for the container's stdout and stderr. The sample line is the HEAD to `/` from `127.0.0.1`, status 200, user agent `curl/7.88.1`. That is the curl you sent through the forward.

**Why this way.** The Pod has one container, named `nginx`, so this command names the Pod and omits `-c`. The logging page tells you to pass `-c` when a Pod has several containers. This log line is the evidence the HEAD reached the nginx process.

**If this is wrong.** `Forbidden` isolates the lab 08 ClusterRole `system:kube-apiserver-to-kubelet` and user `kubernetes`, the same failure as port-forward. An empty log means this container did not write that HEAD line, so the port-forward curl is the step to repeat. A line from a different Pod means `POD_NAME` is stale.

```bash
kubectl logs $POD_NAME
```

```text
...
127.0.0.1 - - [06/Apr/2025:17:17:12 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/7.88.1" "-"
```

### Exec

Exec proves you can run a command inside the container. The path matches logs and port-forward: kubectl to kube-apiserver to the kubelet, and the kubelet runs the command in the container. The kubelet authorizes that call as `nodes/proxy` under the lab 08 ClusterRole. [Running individual commands in a container](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/tasks/debug/debug-application/get-shell-running-container.md) shows `kubectl exec` for a single command.

**Intention.** Print the nginx version from the binary that is running in the container.

**What this does.** `kubectl exec -ti $POD_NAME -- nginx -v` runs `nginx -v` in the Pod. `-t` allocates a terminal and `-i` keeps stdin open. `--` ends kubectl's flags so `nginx` and `-v` are the container command. The sample prints `nginx version: nginx/1.27.4`.

**Why this way.** The page runs one command with `kubectl exec` and the command after `--`. This Pod's only container is named `nginx`, from the image name, so the command names the Pod. The version string comes from the process inside the `nginx:latest` image, the same server that answered the HEAD request.

**If this is wrong.** `Forbidden` isolates the lab 08 RBAC, as with logs and port-forward. An error that `nginx` cannot be executed means the container image is missing that binary, which points at the containerd pull from lab 09.

```bash
kubectl exec -ti $POD_NAME -- nginx -v
```

```text
nginx version: nginx/1.27.4
```

## Services

A Service is the object that exposes a set of Pods at a stable address. A ClusterIP is the virtual IP kube-apiserver assigns to that Service. Endpoints are the ready Pod IP and port pairs that receive the Service's traffic. Kubernetes v1.32 records those addresses in EndpointSlices and still maintains the older Endpoints object. [Service](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/services-networking/service.md) describes a Service as a logical set of endpoints, usually Pods, and a policy for reaching them. The control plane updates the EndpointSlices as the matching Pods change. [Virtual IPs and Service Proxies](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/networking/virtual-ips.md) says each node's kube-proxy watches Services and EndpointSlices and programs the node to capture traffic for the Service and redirect it to one endpoint.

This check uses a NodePort. The Service has a ClusterIP too, but the client request here is `http://${NODE_NAME}:${NODE_PORT}`. The node name comes from the Pod's `spec.nodeName` and resolves through the jumpbox's hosts file.

**Intention.** Expose the nginx Deployment on a node port.

**What this does.** `kubectl expose deployment nginx --port 80 --type NodePort` creates a Service named `nginx`. The selector is the Deployment's Pod selector, `app=nginx`. `--port 80` is the Service port. The Service page says `targetPort` defaults to the same value as `port`, so the target is port 80 on the Pod, the port nginx listens on. The type `NodePort` makes the control plane allocate a node port as well as a ClusterIP.

The API server allocates ClusterIPs from its own service range. Its unit leaves `--service-cluster-ip-range` unset, so Kubernetes v1.32.3 uses the default `10.0.0.0/24`; the built-in `kubernetes` Service is therefore `10.0.0.1`, and the nginx Service receives another address in that range. The unit sets NodePorts to `30000-32767`.

Do not read the controller-manager's `--service-cluster-ip-range=10.32.0.0/24` as the API server's Service range. In v1.32.3 it is a node-IPAM input, and `--allocate-node-cidrs` is false by default and unset here, so it does not allocate Node Pod CIDRs or change Service IP allocation. The worker Pod subnets still come from `machines.txt` and the bridge config.

There is a second related mismatch: `ca.conf` gives the API server an IP SAN of `10.32.0.1`, but the built-in Service is `10.0.0.1`; a client validating the Service IP against that certificate will fail the IP check. The smoke-test curl avoids that path by dialing the node hostname and NodePort. The lab has no cloud load-balancer integration, so NodePort is the path it can verify; see [LoadBalancer](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/services-networking/service.md#type-loadbalancer-loadbalancer) and [NodePort](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/services-networking/service.md#type-nodeport-type-nodeport).

**If this is wrong.** An error on create points at kube-apiserver. A ClusterIP outside `10.0.0.0/24` means the running kube-apiserver had `--service-cluster-ip-range` set. `units/kube-apiserver.service` leaves that flag empty, and an empty flag selects `10.0.0.0/24`. `journalctl -u kube-apiserver` shows the deprecation warning naming `10.0.0.0/24` when the flag was empty at startup. A node port outside `30000-32767` means `--service-node-port-range` differs from the unit file.

```bash
kubectl expose deployment nginx \
  --port 80 --type NodePort
```

**Intention.** Read the node port the API server allocated for the nginx Service.

**What this does.** The jsonpath `{range .spec.ports[0]}{.nodePort}` reads `.spec.ports[0].nodePort` from Service `nginx` into `NODE_PORT`.

**Why this way.** The expose command left the node port for the control plane to choose from `30000-32767`. The Service page says the allocated port is reported in `.spec.ports[*].nodePort`.

**If this is wrong.** An empty `NODE_PORT` means the Service has an empty node port. That isolates the expose command's `type: NodePort`, or a Service object that was created as a different type.

```bash
NODE_PORT=$(kubectl get svc nginx \
  --output=jsonpath='{range .spec.ports[0]}{.nodePort}')
```

**Intention.** Read the hostname of the node running the nginx Pod.

**What this does.** The jsonpath `{.items[0].spec.nodeName}` reads the node where kube-scheduler bound the first `app=nginx` Pod. In this cluster the name is `node-0` or `node-1`.

**Why this way.** A NodePort listens on every node. You send the request to the node that runs the Pod, which is where this Service's endpoint is local.

**If this is wrong.** An empty node name means the Pod has no `spec.nodeName` yet. That is the Pending check from the Deployment section: kube-scheduler from lab 08, and `node-0` and `node-1` Ready from labs 09 and 10.

```bash
NODE_NAME=$(kubectl get pods \
  -l app=nginx \
  -o jsonpath="{.items[0].spec.nodeName}")
```

**Intention.** Request nginx through the NodePort on the node that runs the Pod.

**What this does.** `curl -I http://${NODE_NAME}:${NODE_PORT}` sends an HTTP HEAD to that hostname and port. Lab 03's `/etc/hosts` on the jumpbox resolves `node-0` and `node-1`. kube-proxy on that node handles the packet. `units/kube-proxy.service` starts kube-proxy with `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`, the copy of `configs/kube-proxy-config.yaml` from lab 09. That file sets `mode: "iptables"` and `clusterCIDR: "10.200.0.0/16"`. In iptables mode, kube-proxy installs iptables rules that redirect the Service to a backend endpoint with destination NAT. The virtual IPs page says this same flow runs for traffic that arrives on a node port, and that the rules follow EndpointSlice updates. The endpoint is a ready address for a Pod labeled `app=nginx`, on target port 80. `clusterCIDR` is the cluster pod range, the same `10.200.0.0/16` as `--cluster-cidr` on kube-controller-manager and the pod routes from lab 11. The sample shows `Server: nginx/1.27.4`.

**Trace the Service packet.** kube-proxy watches Service and EndpointSlice state, then programs iptables. The request reaches the selected node's NodePort; kube-proxy translates it to a ready Pod IP and target port 80. The kernel then routes that Pod IP: if the endpoint is on the other worker, lab 11's route for that worker's Pod subnet is required. The Service's ClusterIP is allocated by kube-apiserver from its default `10.0.0.0/24` range, not from the controller-manager's `10.32.0.0/24` flag. The API server certificate's `10.32.0.1` SAN therefore does not match the `kubernetes` Service at `10.0.0.1`.

When port-forward works but NodePort fails, the container is serving and the fault lies later in the Service path: verify the resolved node name, the Service's ready EndpointSlice address, kube-proxy and its iptables rules, and the route if the endpoint is remote. This repository does not install CoreDNS or another cluster DNS addon; hostnames in this lab resolve through `/etc/hosts`.

```bash
curl -I http://${NODE_NAME}:${NODE_PORT}
```

```text
Server: nginx/1.27.4
Date: Sun, 06 Apr 2025 17:18:36 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Wed, 05 Feb 2025 11:06:32 GMT
Connection: keep-alive
ETag: "67a34638-267"
Accept-Ranges: bytes
```

Next: [Cleaning Up](13-cleanup.md)
