# Bootstrapping the Kubernetes Worker Nodes

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This repository's LICENSE file is the Apache License 2.0, and README.md and COPYRIGHT.md name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

The control plane can now store objects and assign Pods to nodes. This lab completes the worker-side handoff: kubelet registers the node and watches for Pods assigned to it; it asks containerd through CRI to create each Pod sandbox and container. During sandbox creation, CNI attaches networking: `bridge` connects the Pod to `cni0`, `host-local` allocates from the node's subnet, and `loopback` configures `lo`. Separately, kube-proxy watches Service and EndpointSlice objects and installs iptables rules for Service traffic.

Diagnose at the first missing handoff. No Node or a Node that is not Ready: inspect the kubelet unit, kubeconfig, and containerd socket. A container that does not start: inspect containerd and its CRI config. A Pod without an address: inspect `/etc/cni/net.d/10-bridge.conf`, its subnet, and the plugin binaries under `/opt/cni/bin`.

## Prerequisites

The commands in this section must be run from the `jumpbox`.

**Intention.** Give each worker its own pod CIDR in the bridge config, and place the binaries, units, and remaining configs on that machine.

**What this does.** For `node-0` and `node-1`, you read column 4 of `machines.txt`. The machine database in the compute-resources lab defines that column as `POD_SUBNET`, and its example lists `node-0` as `10.200.0.0/24` and `node-1` as `10.200.1.0/24`. `sed` replaces the `SUBNET` token in `10-bridge.conf`. That token is the host-local subnet. `configs/kubelet-config.yaml` has no `SUBNET` token and no `podCIDR`, so the same `sed` leaves the kubelet file unchanged. The loop copies both files to the node. The next loop copies the worker binaries, `kubectl`, `99-loopback.conf`, the containerd and kube-proxy configs, and the three systemd units. The last loop copies the CNI plugin binaries into `~/cni-plugins/` on the node.

**Why this way.** A pod CIDR is the address range reserved for pods on one machine. The [host-local](https://www.cni.dev/plugins/current/ipam/host-local/) IPAM plugin allocates addresses from the subnet in the bridge config and records them on that host, so uniqueness is per machine. Assigning `10.200.0.0/24` to node-0 and `10.200.1.0/24` to node-1 gives each node a separate slice, and a pod IP stays inside the slice of the node that created it. The kube-proxy config sets `clusterCIDR` to `10.200.0.0/16`, the cluster-wide range that contains both slices. host-local in the bridge file is what assigns each pod address. Lab 11 adds a route for each slice toward that node's internal IP so a pod on one worker can reach a pod on the other. Until those routes exist, each pod has an address from its own node's slice and cross-node pod traffic has no path.

**If this is wrong.** If both nodes receive the same subnet, host-local on each host can hand out the same address. The [CNI spec](https://github.com/containernetworking/cni/blob/spec-v1.0.0/SPEC.md) says `type` matches the name of the plugin binary on disk. If the plugin tarball never arrives, `/opt/cni/bin` (containerd's `bin_dir`) has no `bridge`, `host-local`, or `loopback` binary for those `type` values. If the rendered bridge file is left in the home directory, containerd never reads it: its CRI plugin loads CNI config from `conf_dir`, which is `/etc/cni/net.d`. The pod then has no address from this bridge.

Copy the Kubernetes binaries and systemd unit files to each worker instance:

```bash
for HOST in node-0 node-1; do
  SUBNET=$(grep ${HOST} machines.txt | cut -d " " -f 4)
  sed "s|SUBNET|$SUBNET|g" \
    configs/10-bridge.conf > 10-bridge.conf

  sed "s|SUBNET|$SUBNET|g" \
    configs/kubelet-config.yaml > kubelet-config.yaml

  scp 10-bridge.conf kubelet-config.yaml \
  root@${HOST}:~/
done
```

```bash
for HOST in node-0 node-1; do
  scp \
    downloads/worker/* \
    downloads/client/kubectl \
    configs/99-loopback.conf \
    configs/containerd-config.toml \
    configs/kube-proxy-config.yaml \
    units/containerd.service \
    units/kubelet.service \
    units/kube-proxy.service \
    root@${HOST}:~/
done
```

```bash
for HOST in node-0 node-1; do
  scp \
    downloads/cni-plugins/* \
    root@${HOST}:~/cni-plugins/
done
```

The commands in the next section must be run on each worker instance: `node-0`, `node-1`. Login to the worker instance using the `ssh` command. Example:

```bash
ssh root@node-0
```

## Provisioning a Kubernetes Worker Node

The package list is the lab's prerequisite set. `kmod` supplies `modprobe`, which the containerd unit uses for `overlay` and this section uses for `br-netfilter`. `conntrack` is installed for the worker networking setup. The later unit files do not call `socat` or `ipset`; they are included by the original lab command, so no later dependency should be inferred from that list. If module loading fails, check `kmod` and the module commands before debugging CNI behavior.

Install the OS dependencies:

```bash
{
  apt-get update
  apt-get -y install socat conntrack ipset kmod
}
```

**Intention.** Turn swap off so pod memory stays in RAM.

**What this does.** `swapon --show` prints active swap. Empty output means swap is already off. `swapoff -a` disables swap for this boot. To keep swap off after reboot, consult your distribution's documentation.

**Why this way.** `swapoff -a` turns swap off for this boot. The kubelet configuration sets `failSwapOn: false` and `memorySwap.swapBehavior: NoSwap`. In the [1.32 kubelet configuration](https://github.com/kubernetes/kubernetes/blob/release-1.32/staging/src/k8s.io/kubelet/config/v1beta1/types.go), `failSwapOn` tells the kubelet to fail its start when swap is enabled, and the default is `true`. This file sets `false`, so this kubelet starts while swap is on. The [1.32 node docs](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/architecture/nodes.md) say `NoSwap` means Kubernetes workloads will not use swap. Those docs warn that when the memory swap feature is turned on, Kubernetes data such as the content of Secret objects written to tmpfs can be swapped to disk.

**If this is wrong.** If swap is still enabled, the kubelet starts, because `failSwapOn` is `false`. Workloads stay off swap because `swapBehavior` is `NoSwap`. An empty `swapon --show` is the check that `swapoff -a` took effect for this boot.

Verify if swap is disabled:

```bash
swapon --show
```

If output is empty then swap is disabled. If swap is enabled run the following command to disable swap immediately:

```bash
swapoff -a
```

**Intention.** Create the directories the CRI config, the kubelet unit, and the kube-proxy unit read, then put each binary on the path that unit expects.

**What this does.** The directories include `/etc/cni/net.d`, `/opt/cni/bin`, `/var/lib/kubelet`, `/var/lib/kube-proxy`, `/var/lib/kubernetes`, and `/var/run/kubernetes`. `kubelet`, `kube-proxy`, `runc`, and `crictl` go to `/usr/local/bin`. `containerd`, `containerd-shim-runc-v2`, and `containerd-stress` go to `/bin`. The CNI plugins go to `/opt/cni/bin`.

**Why this way.** containerd's CRI plugin sets `conf_dir` to `/etc/cni/net.d` and `bin_dir` to `/opt/cni/bin`. The kubelet unit uses `--config=/var/lib/kubelet/kubelet-config.yaml` and `--kubeconfig=/var/lib/kubelet/kubeconfig`, and the certificate lab already placed `ca.crt`, `kubelet.crt`, and `kubelet.key` under `/var/lib/kubelet`. The kube-proxy unit uses `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`, and that file points `clientConnection.kubeconfig` at `/var/lib/kube-proxy/kubeconfig`. `ExecStart=/bin/containerd` needs the `containerd` binary in `/bin`, and the runc v2 shim binary is `containerd-shim-runc-v2`, which you install beside it. `runc` on `/usr/local/bin` is the OCI runtime that shim executes. `crictl` is the CRI command-line client for listing pods and containers on the node later.

**If this is wrong.** A plugin binary left under `~/cni-plugins/` is invisible to containerd, because the CRI plugin loads binaries from `/opt/cni/bin`. A kubelet or kube-proxy binary left in the home directory is invisible to the unit files, which call `/usr/local/bin/kubelet` and `/usr/local/bin/kube-proxy`.

Create the installation directories:

```bash
mkdir -p \
  /etc/cni/net.d \
  /opt/cni/bin \
  /var/lib/kubelet \
  /var/lib/kube-proxy \
  /var/lib/kubernetes \
  /var/run/kubernetes
```

Install the worker binaries:

```bash
{
  mv crictl kube-proxy kubelet runc \
    /usr/local/bin/
  mv containerd containerd-shim-runc-v2 containerd-stress /bin/
  mv cni-plugins/* /opt/cni/bin/
}
```

### Configure CNI Networking

**Intention.** Install the bridge and loopback CNI configs where containerd loads them, and send packets that cross the bridge through iptables.

**What this does.** `10-bridge.conf` and `99-loopback.conf` move to `/etc/cni/net.d/`. `modprobe br-netfilter` loads the bridge netfilter module and the following line keeps that module listed for later boots. The sysctl file sets `net.bridge.bridge-nf-call-iptables` and `net.bridge.bridge-nf-call-ip6tables` to `1`, and `sysctl -p` applies that file.

**Why this way.** CNI is the interface the runtime uses to ask plugins to attach a sandbox to a network. Here, `type: bridge` selects the `bridge` binary and connects the Pod veth to `cni0`; `host-local` assigns and records an address from the per-node subnet; `99-loopback.conf` selects the loopback plugin. `isGateway: true` gives the bridge the subnet gateway. The config also sets `ipMasq: true`: the v1.6.2 bridge plugin masquerades traffic leaving the local pod subnet, so cross-node traffic may leave with the node IP as source. Lab 11 still needs a route to the remote Pod subnet. The bridge netfilter sysctls let bridged packets pass through iptables, where this lab's kube-proxy rules operate.

**If this is wrong.** containerd reads CNI configuration only from `conf_dir` `/etc/cni/net.d`. Config files left in the home directory never run, and the pod has no IP from this bridge. Check `/etc/cni/net.d/10-bridge.conf`, the host-local subnet, and the `bridge` and `host-local` binaries in `/opt/cni/bin`. If `br-netfilter` is unloaded, the bridge sysctls are absent. If `bridge-nf-call-iptables` stays at `0`, bridged IPv4 traffic does not pass iptables, so the Service rules kube-proxy installs do not see those packets.

Create the `bridge` network configuration file:

```bash
mv 10-bridge.conf 99-loopback.conf /etc/cni/net.d/
```

To ensure network traffic crossing the CNI `bridge` network is processed by `iptables`, load and configure the `br-netfilter` kernel module:

```bash
{
  modprobe br-netfilter
  echo "br-netfilter" >> /etc/modules-load.d/modules.conf
}
```

```bash
{
  echo "net.bridge.bridge-nf-call-iptables = 1" \
    >> /etc/sysctl.d/kubernetes.conf
  echo "net.bridge.bridge-nf-call-ip6tables = 1" \
    >> /etc/sysctl.d/kubernetes.conf
  sysctl -p /etc/sysctl.d/kubernetes.conf
}
```

### Configure containerd

**Intention.** Point containerd at the CRI plugin, runc, the systemd cgroup driver, and the CNI directories, and install the unit that starts the daemon.

**What this does.** The toml becomes `/etc/containerd/config.toml`, which is the path containerd reads by default. The unit becomes `/etc/systemd/system/containerd.service`. That unit waits for `network.target`, runs `modprobe overlay`, and starts `/bin/containerd`.

**Why this way.** The jumpbox extracts `containerd-2.1.0-beta.0`. The file is config `version = 2`. The [CRI config guide for that tag](https://github.com/containerd/containerd/blob/v2.1.0-beta.0/docs/cri/config.md) says config version 2 is still supported and is converted to version 3 on startup. The CRI table in this file is `io.containerd.grpc.v1.cri`, the version 2 plugin id that guide still documents, including `SystemdCgroup` and the CNI `bin_dir` and `conf_dir`. Under it, `snapshotter` is `overlayfs`, `default_runtime_name` is `runc`, and the runc runtime's `runtime_type` is `io.containerd.runc.v2`. That runtime type is the shim which runs an OCI runtime such as runc; the shim binary you installed is `containerd-shim-runc-v2`. `SystemdCgroup` is `true` on that runc runtime. The kubelet config sets `cgroupDriver: systemd`. The [1.32 container runtime docs](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/setup/production-environment/container-runtimes.md) say the kubelet and the container runtime need to use the same cgroup driver, and they show this `SystemdCgroup = true` setting for containerd with runc. Those docs also say that using the `cgroupfs` driver on a systemd host gives the system two cgroup managers, and that nodes configured that way can become unstable under resource pressure. The CRI plugin's CNI table sets `bin_dir` to `/opt/cni/bin` and `conf_dir` to `/etc/cni/net.d`. The toml sets no gRPC address. The [config man page at that tag](https://github.com/containerd/containerd/blob/v2.1.0-beta.0/docs/man/containerd-config.toml.5.md) names the default address `/run/containerd/containerd.sock`. The kubelet config sets `containerRuntimeEndpoint` to `unix:///var/run/containerd/containerd.sock`. On Debian 12, the [file-hierarchy](https://manpages.debian.org/bookworm/systemd/file-hierarchy.7.en.html) page says `/var/run` is a compatibility symlink to `/run`, so those two strings are the same socket.

**If this is wrong.** If the kubelet dials a different socket from the one containerd is listening on, the CRI client has no runtime to talk to and containers do not start. Check `containerRuntimeEndpoint` in `/var/lib/kubelet/kubelet-config.yaml` against the socket containerd is serving. If `cgroupDriver` and `SystemdCgroup` disagree, the kubelet and the runtime are using different cgroup drivers. The 1.32 container runtime docs say those two have to match.

Install the `containerd` configuration files:

```bash
{
  mkdir -p /etc/containerd/
  mv containerd-config.toml /etc/containerd/config.toml
  mv containerd.service /etc/systemd/system/
}
```

### Configure the Kubelet

**Intention.** Give the kubelet its API client identity, its serving certificate, and the CRI socket so it can register this node and start the pods the API assigns here.

**What this does.** `kubelet-config.yaml` moves to `/var/lib/kubelet/kubelet-config.yaml`. The unit moves to `/etc/systemd/system/kubelet.service`. The unit starts `/usr/local/bin/kubelet` with `--config=/var/lib/kubelet/kubelet-config.yaml`, `--kubeconfig=/var/lib/kubelet/kubeconfig`, and `--v=2`. It sets `After=containerd.service` and `Requires=containerd.service`.

**Why this way.** `--kubeconfig` is how the kubelet connects to the API server. The [1.32 kubelet reference](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/command-line-tools-reference/kubelet.md) says providing `--kubeconfig` enables API server mode. `registerNode: true` in the config file then registers this node. The certificate lab copied `ca.crt` to `/var/lib/kubelet/ca.crt`, `${host}.crt` to `/var/lib/kubelet/kubelet.crt`, and `${host}.key` to `/var/lib/kubelet/kubelet.key`. The configuration-files lab embedded that same certificate in `/var/lib/kubelet/kubeconfig` as the user `system:node:node-0` or `system:node:node-1`. In `ca.conf` the node-0 certificate has `CN = system:node:node-0` and `O = system:nodes`, and node-1 has `CN = system:node:node-1` and `O = system:nodes`. Both certificates request `clientAuth` and `serverAuth`. The client use is the kubeconfig identity. The server use is `tlsCertFile` `/var/lib/kubelet/kubelet.crt` and `tlsPrivateKeyFile` `/var/lib/kubelet/kubelet.key`, which the kubelet presents on its HTTPS server (`address` `0.0.0.0`, `port` `10250`, `enableServer` `true`). The [Node authorizer](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/access-authn-authz/node.md) allows a kubelet through when the credential is in the group `system:nodes` with username `system:node:<nodeName>`, and `<nodeName>` must match the name the kubelet registers. The unit's `ExecStart` is `--config`, `--kubeconfig`, and `--v=2`. The kubelet reference uses the actual hostname when `--hostname-override` is empty, which is how this unit starts. The registered name is that hostname. The compute-resources lab set those hostnames to `node-0` and `node-1`, which is the name inside each CN. `authorization.mode` is `Webhook`: the [1.32 kubelet configuration](https://github.com/kubernetes/kubernetes/blob/release-1.32/staging/src/k8s.io/kubelet/config/v1beta1/types.go) uses the SubjectAccessReview API for that mode. `authentication.x509.clientCAFile` is `/var/lib/kubelet/ca.crt`. A client certificate signed by one of the authorities in that bundle is authenticated with a username from the CommonName. Anonymous authentication is disabled. `cgroupDriver` is `systemd`, matching containerd's `SystemdCgroup`. `containerRuntimeEndpoint` is `unix:///var/run/containerd/containerd.sock`, the CRI socket from the previous section.

**If this is wrong.** If `/var/lib/kubelet/kubeconfig` is missing, the kubelet has no API server to register with, and `kubectl get nodes` never lists this machine. The Node authorizer accepts `CN = system:node:node-0` when the registered name is `node-0`, and `CN = system:node:node-1` when the registered name is `node-1`. A different username is rejected. The 1.32 kubelet configuration generates a self-signed serving certificate when `tlsCertFile` and `tlsPrivateKeyFile` are unset. This file sets both paths to the certificates from the certificate lab. If `kubelet.crt` or `kubelet.key` is missing, the serving certificate this config names is missing. When `containerRuntimeEndpoint` differs from the socket containerd is serving, containers do not start.

Create the `kubelet-config.yaml` configuration file:

```bash
{
  mv kubelet-config.yaml /var/lib/kubelet/
  mv kubelet.service /etc/systemd/system/
}
```

### Configure the Kubernetes Proxy

**Intention.** Run kube-proxy so this node forwards traffic sent to Service virtual IPs.

**What this does.** The config moves to `/var/lib/kube-proxy/kube-proxy-config.yaml`. The unit moves to `/etc/systemd/system/kube-proxy.service` and starts `/usr/local/bin/kube-proxy` with `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`.

**Why this way.** A [Service](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/concepts/services-networking/service.md) is an API object that selects a set of pods and, for a ClusterIP Service, receives a cluster IP. kube-proxy implements the virtual IP for that address. The [1.32 virtual IP docs](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/networking/virtual-ips.md) say each kube-proxy watches Service and EndpointSlice objects and, in iptables mode, installs rules that redirect the virtual IP to a backend pod with destination NAT. The unit passes `--config`. The [1.32 kube-proxy reference](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/command-line-tools-reference/kube-proxy.md) ignores `--proxy-mode` when `--config` is set. This file sets `mode` to `iptables`. `clusterCIDR` is `10.200.0.0/16`, the pod range for the whole cluster, and the file leaves `detectLocalMode` unset. The [1.32 kube-proxy configuration](https://github.com/kubernetes/kubernetes/blob/release-1.32/staging/src/k8s.io/kube-proxy/config/v1alpha1/types.go) defaults `detectLocalMode` to `ClusterCIDR`, and in that mode kube-proxy considers traffic local when its source IP is inside `clusterCIDR`. `10.200.0.0/16` contains both `10.200.0.0/24` and `10.200.1.0/24`. host-local in the bridge file assigns the pod addresses. `clientConnection.kubeconfig` is `/var/lib/kube-proxy/kubeconfig`, the file the configuration-files lab copied from `kube-proxy.kubeconfig`, which is how this process authenticates to the API to watch Services.

**If this is wrong.** If that kubeconfig path is wrong, kube-proxy cannot watch Service and EndpointSlice objects, so the virtual IP rules never appear. Those rules are iptables rules because `mode` is `iptables`. With `bridge-nf-call-iptables` at `1`, bridged IPv4 traffic passes iptables, so those rules can see it. With that sysctl at `0`, bridged IPv4 traffic does not pass iptables, and a cluster IP can fail while the pods are running and already have addresses.

```bash
{
  mv kube-proxy-config.yaml /var/lib/kube-proxy/
  mv kube-proxy.service /etc/systemd/system/
}
```

### Start the Worker Services

**Intention.** Start containerd before the kubelet so the CRI socket exists, then start kube-proxy so Service rules are programmed on this node.

**What this does.** `systemctl daemon-reload` picks up the new units. `systemctl enable` and `systemctl start` name `containerd`, `kubelet`, and `kube-proxy` in that order. `systemctl is-active kubelet` should print `active`.

**Why this way.** One `systemctl start` line lists all three units, with containerd first. The kubelet unit `Requires=containerd.service` and `After=containerd.service`, so systemd starts containerd before the kubelet and tears the kubelet down when containerd is stopped. The kubelet needs the CRI socket `unix:///var/run/containerd/containerd.sock` before it can create containers. The containerd unit itself is ordered after `network.target` and loads the `overlay` module first. The kube-proxy unit has no ordering dependency on containerd: it watches the API with its kubeconfig and writes iptables rules for Service virtual IPs.

**If this is wrong.** If containerd fails to start, the kubelet's `Requires=` relationship keeps the kubelet from staying up, the CRI socket is absent, and this node does not become `Ready`. `systemctl is-active kubelet` prints `active` only when that unit is running. Repeat this whole provisioning section on `node-1` before you check the node list. A node you skip stays absent from `kubectl get nodes`.

```bash
{
  systemctl daemon-reload
  systemctl enable containerd kubelet kube-proxy
  systemctl start containerd kubelet kube-proxy
}
```

Check if the kubelet service is running:

```bash
systemctl is-active kubelet
```

```text
active
```

Be sure to complete the steps in this section on each worker node, `node-0` and `node-1`, before moving on to the next section.

## Verification

**Intention.** Confirm both workers registered with the API and are ready to accept pods.

**What this does.** From the jumpbox, this asks the API server, through `admin.kubeconfig` on `server`, for the node list. The sample output shows `node-0` and `node-1` with status `Ready` and version `v1.32.3`.

**Why this way.** `registerNode: true` plus a kubeconfig whose client certificate is `system:node:<nodeName>` is what creates those Node objects. The [troubleshooting guide](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/tasks/debug/debug-cluster/_index.md) starts from this same list: every node you expect should be present and `Ready`. In the [node status docs](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/reference/node/node-status.md), `Ready` is `True` when the node is healthy and ready to accept pods.

**If this is wrong.** A missing name means the kubelet never registered: the kubeconfig is missing, the client certificate was rejected, or the kubelet could not talk to the API. The troubleshooting guide shows status `NotReady` when the node is down or the kubelet has stopped posting status. `Ready` set to `False` means the node is not healthy and is not accepting pods. `NetworkUnavailable` set to `True` means the node network is not correctly configured. A node that stays `NotReady` while `systemctl is-active kubelet` prints `active` is a runtime check: the containerd socket in the kubelet config, and `journalctl -u kubelet`. A pod that never receives an address is a CNI check: `/etc/cni/net.d/10-bridge.conf`, the host-local subnet, and the `bridge` and `host-local` binaries in `/opt/cni/bin`.

Run the following commands from the `jumpbox` machine.

List the registered Kubernetes nodes:

```bash
ssh root@server \
  "kubectl get nodes \
  --kubeconfig admin.kubeconfig"
```

```
NAME     STATUS   ROLES    AGE    VERSION
node-0   Ready    <none>   1m     v1.32.3
node-1   Ready    <none>   10s    v1.32.3
```

Next: [Configuring kubectl for Remote Access](10-configuring-kubectl.md)
