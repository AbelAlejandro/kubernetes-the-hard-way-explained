# Provisioning Pod Network Routes

*The steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower; this copy includes [LICENSE](../LICENSE) ([Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)), and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

Lab 09 gave each worker a local Pod network: `host-local` assigns addresses from the worker's `machines.txt` subnet, and the bridge connects those Pods on that host. This lab adds the missing inter-host path. Each machine needs a kernel route for the other worker's Pod CIDR, with that worker's primary machine IP as the next hop. The route makes an address reachable; it does not allocate the address or create a Kubernetes object.

## The Routing Table

A pod scheduled to a node receives an address from that node's pod CIDR. Another pod on the same node is reachable across `cni0`. A pod on the other node is reachable when the sending host has a route for the destination pod CIDR via that node's primary IP. You add those routes on the server and on both workers.

[Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/) names four problems, and the [release-1.32 source](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/cluster-administration/networking.md) of that page names the same four: container-to-container, pod-to-pod, pod-to-Service, and external-to-Service. Container-to-container traffic stays on localhost inside the pod. Lab 09 also installs `configs/99-loopback.conf`, a CNI network named `lo` of type `loopback`, beside the bridge config. Pod-to-pod traffic across hosts is this lesson. The [services networking](https://kubernetes.io/docs/concepts/services-networking/) page and its [release-1.32 source](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/services-networking/_index.md) put direct reachability in these words: "without the use of proxies or address translation (NAT)." That page says a CNI plugin provides the pod network. This repo's worker configs name the bridge plugin and host-local IPAM, and you install ordinary host routes.

The commands run from the jumpbox. They read `machines.txt`, then SSH to each machine and install routes in that machine's kernel routing table. The `ip route` samples later use the lab 03 example prefixes: `10.200.0.0/24` on node-0 and `10.200.1.0/24` on node-1.

Capture the internal IP address and pod CIDR for each worker:

**Intention.** Load each worker's primary IP and pod CIDR from `machines.txt` so every route uses the same prefix lab 09 wrote into that node's bridge config.

**What this does.** Field 1 of `machines.txt` is the machine IPv4 address and field 4 is the pod subnet, the schema from lab 03. The block sets `NODE_0_IP`, `NODE_0_SUBNET`, `NODE_1_IP`, and `NODE_1_SUBNET` from the `node-0` and `node-1` rows. It also sets `SERVER_IP` from the `server` row, and the route commands below do not use `SERVER_IP`. In the lab 03 example, node-0's pod subnet is `10.200.0.0/24` and node-1's is `10.200.1.0/24`. Those are the prefixes in the `ip route` samples. Your `machines.txt` supplies the values that get substituted.

Lab 09 substitutes field 4 of `machines.txt` into `configs/10-bridge.conf` and installs the result at `/etc/cni/net.d/10-bridge.conf`. `host-local` allocates addresses from that subnet and records allocations on that host. The same substitution against `kubelet-config.yaml` changes nothing: that file has neither `SUBNET` nor a `podCIDR` field, and the kubelet unit does not request node-CIDR allocation. The bridge configuration—not `Node.spec.podCIDR`—is the source of the actual Pod subnet in this lab.

The route must match the subnet the worker actually received in its live bridge config. In the example, node-0 has `10.200.0.0/24` and node-1 has `10.200.1.0/24`; each route is that individual `/24`, not the containing `10.200.0.0/16`. The `/16` appears in the controller-manager and kube-proxy configs, but controller-manager does not allocate Node Pod CIDRs here because `--allocate-node-cidrs` is false by default and unset. If a route misses traffic, compare `machines.txt` column 4 with `/etc/cni/net.d/10-bridge.conf` on the destination worker, then check the route's `via` address.

```bash
{
  SERVER_IP=$(grep server machines.txt | cut -d " " -f 1)
  NODE_0_IP=$(grep node-0 machines.txt | cut -d " " -f 1)
  NODE_0_SUBNET=$(grep node-0 machines.txt | cut -d " " -f 4)
  NODE_1_IP=$(grep node-1 machines.txt | cut -d " " -f 1)
  NODE_1_SUBNET=$(grep node-1 machines.txt | cut -d " " -f 4)
}
```

**Intention.** Make both workers' pod CIDRs reachable from the server, so a program on the server that connects to a pod IP has a next hop.

**What this does.** On the server, `ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}` installs a route for node-0's pod CIDR whose next hop is node-0's primary IP. `ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}` does the same for node-1. With the lab 03 example those commands are `ip route add 10.200.0.0/24 via <node-0 primary IP>` and `ip route add 10.200.1.0/24 via <node-1 primary IP>`. The kernel on the server forwards packets for those prefixes to those node addresses, out the interface that can reach the machine network.

**Why this way.** Same-node pod traffic is switched by `cni0` on that worker. These two server routes are for pod IP reachability from the server.

`kubectl logs` and `kubectl exec` go to the API server, then to the kubelet. kubectl sends the request to the API server. The API server calls the kubelet HTTPS endpoint on port `10250` (`port: 10250` in `kubelet-config.yaml`). The API server unit passes `--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt`, `--kubelet-client-key=/var/lib/kubernetes/kube-api-server.key`, and `--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt`.

The ClusterRole `system:kube-apiserver-to-kubelet` grants `nodes/proxy`, `nodes/stats`, `nodes/log`, `nodes/spec`, and `nodes/metrics`, with verb `*`. The [v1.32 kubelet authentication page](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/access-authn-authz/kubelet-authn-authz.md) maps `/logs/*` to `nodes/log` and every other kubelet path to `nodes/proxy`. The [current kubelet authentication page](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) states that `nodes/proxy` permission includes APIs that can be used to execute commands in any container running on the node. The [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) reference describes those logs as requested from the kubelet, and the v1.32.3 kubectl source uses that same wording for `--insecure-skip-tls-verify-backend`. A pod IP from the server uses the routes in the next command. The logs and exec calls are the kubelet request on port 10250.

**If this is wrong.** Swapping the next hops sends node-0's pod CIDR to node-1. node-1's bridge assigns addresses from node-1's subnet, so those packets arrive on a machine that is assigning a different prefix. `ip route add` adds the prefix to the kernel routing table ([ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)). `add` creates a route; `replace` is the form that changes an existing one. Adding a prefix that is already present makes iproute2 print `RTNETLINK answers: File exists`. These commands do not save the table, and nothing in this lab reinstalls the prefixes at boot, so after a reboot you add the two prefixes again.

```bash
ssh root@server <<EOF
  ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
  ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

**Intention.** Let a pod on node-0 reach pod IPs in node-1's pod CIDR.

**What this does.** On node-0, `ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}` installs one route. With the example database that is `ip route add 10.200.1.0/24 via <node-1 primary IP>`. node-0's own example prefix, `10.200.0.0/24`, is the subnet its bridge assigns. This command adds node-1's prefix only.

**Why this way.** Two pods on node-0 are each plugged into `cni0` with a veth pair, so the bridge delivers packets between them. A destination in node-1's pod CIDR is outside that bridge subnet.

host-local installs `{"dst": "0.0.0.0/0"}` in the pod network namespace. That route omits `gw`, so host-local uses the gateway address. The range omits `gateway`, and host-local defaults it to the `.1` address of the subnet. `"isGateway": true` assigns that address to `cni0`. The [bridge plugin](https://www.cni.dev/plugins/current/main/bridge/) creates `cni0` when the bridge is missing. In [cni-plugins v1.6.2](https://github.com/containernetworking/plugins/blob/v1.6.2/plugins/main/bridge/bridge.go) that create is `ensureBridge`, and when `isGateway` is true the plugin assigns the gateway and enables IP forwarding for that address family. The pod sends off-subnet traffic to `cni0`. node-0's routing table then needs node-1's primary IP as the next hop, and node-1 delivers the packet onto its own `cni0`.

`"ipMasq": true` makes the v1.6.2 bridge plugin masquerade traffic from a Pod IP when it is destined outside that Pod's local subnet ([SetupIPMasqForNetworks](https://github.com/containernetworking/plugins/blob/v1.6.2/pkg/ip/ipmasq_linux.go)). A cross-node packet may therefore leave with the node IP as source. This is an operational detail of this lab's bridge config; it does not remove the need for the route that sends the remote Pod subnet to node-1.

**If this is wrong.** A pod can stay [Running](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/workloads/pods/pod-lifecycle.md) when this route is missing. Phase Running means all of the containers have been created and at least one is running or starting. The kubelet runs CNI when it creates the pod sandbox, before it starts those containers, so the address is already assigned.

kube-proxy starts from `units/kube-proxy.service` with `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`, where `mode` is `"iptables"`. In that mode kube-proxy [destination-NATs](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/networking/virtual-ips.md) the ClusterIP to a pod IP, and the kernel then routes that pod IP. A ClusterIP whose endpoint is on node-0 is delivered by `cni0` without this route. A ClusterIP whose endpoint is on node-1 needs this route after that translation, as does a direct connection to a pod IP in node-1's CIDR. With the route absent, node-0 has no next hop for that prefix and the connection times out. This repo does not install CoreDNS or another cluster DNS addon.

The `via` address has to be node-1's primary IP. A different address forwards the prefix to a machine whose bridge assigns a different subnet. The route has to match the subnet in node-1's live `10-bridge.conf`.

```bash
ssh root@node-0 <<EOF
  ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

**Intention.** Let a pod on node-1 reach pod IPs in node-0's pod CIDR.

**What this does.** On node-1, `ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}` installs the reverse prefix. With the example database that is `ip route add 10.200.0.0/24 via <node-0 primary IP>`. node-1's own example prefix is `10.200.1.0/24`, assigned by its bridge. This command adds node-0's prefix only.

**Why this way.** A pod on node-1 sends off-subnet traffic to the gateway on its `cni0`. This route forwards `NODE_0_SUBNET` to node-0's primary IP, and node-0's bridge delivers the packet to the local pod. node-1's bridge config has the same `"ipMasq": true`, so a packet for node-0's pod CIDR can leave with node-1's IP as the source.

**If this is wrong.** A pod on node-1 can be Running. A ClusterIP whose endpoint is on node-1 can succeed. A connection to an address in node-0's pod CIDR times out until `NODE_0_SUBNET via NODE_0_IP` is present, and so does a ClusterIP whose endpoint is on node-0, because kube-proxy has rewritten that ClusterIP to the pod IP. If `NODE_0_SUBNET` differs from the subnet in node-0's `10-bridge.conf`, this route points at a different prefix from the addresses that bridge assigns. The route has to match that CIDR. These `ip route add` entries live in the kernel table for this boot, the same as on the server.

```bash
ssh root@node-1 <<EOF
  ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
EOF
```

## Verification

You print each routing table and compare it with the routes you added. `XXX.XXX.XXX.XXX` in the samples stands for addresses from your `machines.txt`. The prefixes `10.200.0.0/24` and `10.200.1.0/24` are the lab 03 example. Your table should show your field-4 prefixes via the matching field-1 addresses.

**Intention.** Confirm the server has a route for each worker pod CIDR, with that worker's primary IP as the next hop.

**What this does.** `ssh root@server ip route` prints the server's kernel routing table. For the example subnets the lesson shows:

- `default via XXX.XXX.XXX.XXX dev ens160` is the default route. The next hop is the gateway of the machine network, and `ens160` is the primary interface in this sample.
- `10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160` is the route you added for node-0's pod CIDR. The `via` address is `NODE_0_IP`. `dev ens160` is how the server reaches that next hop. Once the packet arrives on node-0, `cni0` delivers it to the pod.
- `10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160` is the matching route for node-1, via `NODE_1_IP`.
- `XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX` is the connected subnet of `ens160`. `proto kernel` and `scope link` mean the kernel installed it because that interface has an address in the subnet. This entry is how the server reaches each node's primary IP, which the pod CIDR routes use as their next hop.

**Why this way.** `ip route` is the table the kernel consults for a destination. Both `/24` prefixes, each via the node that assigns that prefix, are the check that a pod IP on either worker is reachable from the server.

**If this is wrong.** A missing `10.200.0.0/24` or `10.200.1.0/24` line, or a missing line for your real pod CIDR, means that prefix has no next hop from the server and a connection to those pod IPs times out. A `via` address that belongs to the other node delivers the prefix to the wrong bridge. When your primary interface name differs from `ens160`, the `dev` field is your interface name. The prefix and the `via` address are the fields that must match `machines.txt` and the live bridge subnet.

```bash
ssh root@server ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160 
10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```

**Intention.** Confirm node-0 forwards node-1's pod CIDR to node-1's primary IP.

**What this does.** `ssh root@node-0 ip route` prints node-0's table. The sample lists `10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160`, the default route, and the kernel route for the `ens160` subnet. It lists `10.200.1.0/24` and leaves out `10.200.0.0/24`. The command you ran on node-0 added only `NODE_1_SUBNET`. node-0's own pod CIDR shows up as the connected route the kernel installs on `cni0` once that bridge has its gateway address. That connected route is absent from this sample. The sample is the manual route toward node-1, plus the routes for leaving the host and for the local machine subnet.

**Why this way.** Cross-node traffic from node-0 is forwarded on `ens160` toward node-1's primary IP. You read `ip route` to see that next hop.

**If this is wrong.** If `10.200.1.0/24`, or your `NODE_1_SUBNET`, is absent, the route from the command above is missing. The `via` address has to be node-1's primary IP. Any other address forwards the prefix to a host that assigns a different pod CIDR.

```bash
ssh root@node-0 ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```

**Intention.** Confirm node-1 forwards node-0's pod CIDR to node-0's primary IP.

**What this does.** `ssh root@node-1 ip route` prints node-1's table. The sample lists `10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160`, the default route, and the connected `ens160` subnet. The remote prefix in this sample is `10.200.0.0/24`, via node-0's primary IP. node-1's own example prefix, `10.200.1.0/24`, is the bridge subnet and is absent from this sample, for the same reason node-0's sample leaves out `10.200.0.0/24`.

**Why this way.** You check the direction a pod on node-1 uses to reach a pod IP on node-0. The `via` address has to be node-0's field-1 address, and the prefix has to be node-0's field-4 subnet.

**If this is wrong.** A missing `10.200.0.0/24` line, or a missing line for your `NODE_0_SUBNET`, means the route from the command above is missing. The `via` address has to be node-0's primary IP. Any other address sends the prefix to the wrong machine.

```bash
ssh root@node-1 ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```

Next: [Smoke Test](12-smoke-test.md)
