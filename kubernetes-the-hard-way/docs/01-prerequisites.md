# Prerequisites

*The steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This copy's [LICENSE](../LICENSE) file is [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

This lab establishes the physical boundary for everything that follows: four Debian 12 (bookworm) machines on one reachable network. `jumpbox` is where you operate and assemble files; `server` will host etcd and the three control-plane processes; `node-0` and `node-1` will run Pods. The later handoffs follow that layout: certificates and kubeconfigs identify callers, kube-apiserver stores state in etcd, controllers and the scheduler act on that state, and each worker's kubelet asks containerd and CNI to run and connect Pods.

This is a teaching cluster, not a production topology. The tutorial README keeps the control plane on one server and uses two workers. Kubernetes documents a [stacked high-availability layout](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/) with at least three control-plane nodes, each with a local etcd member. The [getting-started guide](https://kubernetes.io/docs/setup/) also lists managed services for operators who do not want to run the control plane themselves.

## Virtual or Physical Machines

Provision four reachable machines named `jumpbox`, `server`, `node-0`, and `node-1`, running Debian 12 on ARM64 or AMD64 and meeting the table's minimums. The jumpbox lab selects binaries using `dpkg --print-architecture`, so the architecture determines which download list is used.

Think of the roles as a chain of responsibility. The jumpbox creates and distributes credentials and binaries. On `server`, etcd stores API state; kube-apiserver is the API clients use, while kube-controller-manager reconciles stored objects and kube-scheduler assigns Pods to nodes. On each worker, kubelet turns an assigned Pod into running containers through containerd and CNI; kube-proxy implements Service forwarding. A Pod is one or more containers that share a network and storage context. The lab pins Kubernetes v1.32.x, containerd v2.1.x, CNI plugins v1.6.x, and etcd v3.6.x, and requires the four machines to share a network because later steps use SSH and SCP between them.

Debian 12 is pinned so every machine has the userspace those commands expect. bookworm is the name [Debian's bookworm page](https://www.debian.org/releases/bookworm/) uses for the Debian 12 release. The jumpbox lab and the worker lab install packages with [`apt-get`](https://manpages.debian.org/bookworm/apt/apt-get.8.en.html), the command-line tool for handling packages. The bookworm manual titles it the APT package handling utility. `apt-get update` resynchronizes the package index files from their sources, and `apt-get install` installs the packages you name, along with the packages they require. The worker lab's list is `socat`, `conntrack`, `ipset`, and `kmod`. The jumpbox lab also runs `dpkg --print-architecture` to pick the `arm64` or `amd64` binary list. The etcd, control-plane, and worker labs then call [`systemctl`](https://www.freedesktop.org/software/systemd/man/systemctl.html). `systemctl` controls the systemd system and service manager. `daemon-reload` reloads the manager configuration, including unit files. `enable` creates the symlinks encoded in the unit's `[Install]` section. That hooks the unit in, for example so that it starts on boot. `start` activates the unit. The components overview notes that a Linux node may run systemd to supervise local components.

The [Kubernetes v1.32 kubeadm installation guide](https://github.com/kubernetes/website/blob/release-1.32/content/en/docs/setup/production-environment/tools/kubeadm/install-kubeadm.md) says the kubeadm installation is done via binaries that use dynamic linking and assume the target system provides glibc (the GNU C library). It names Debian among the distributions where that assumption holds, and Alpine Linux as a distribution that does not include glibc by default. The note's expectation is that the distribution includes glibc or a compatibility layer that provides the expected symbols. In the section for installing without a package manager, that guide downloads the kubelet release binary together with kubeadm and tells you to read that note. The worker lab installs kubelet from the release binary: the jumpbox downloads it, the worker lab copies it to `node-0` and `node-1`, and systemd starts it. When `ID` is a value other than `debian`, check that `apt-get` exists before you run the jumpbox and worker labs. When the distribution does not include glibc, read that note before you start the kubelet release binary the worker lab copies onto each worker. When `VERSION_ID` is a value other than `12`, you are on a different Debian release from the bookworm baseline these labs target.

The CPU, memory, and disk figures are the lab floor, the size this tutorial asks you to provision so the four roles have room to run. The v1.32 kubeadm guide asks for 2 GB or more of RAM per machine, and it says any less leaves little room for your apps. It asks for 2 CPUs or more for control plane machines. This table gives `server` and each worker 2GB, which meets that RAM line, and it gives `server` 1 CPU, which is under that control-plane CPU line. [etcd's v3.6 hardware guide](https://etcd.io/docs/v3.6/op-guide/hardware/) says etcd usually runs well with limited resources for development or testing, and that a laptop or a cheap cloud machine is a common place for that work. Typical production clusters need two to four cores, and typically 8GB of memory is enough. The example configurations on that page assume the machines are totally dedicated to etcd. One CPU and 2GB on `server` is the size you use to learn, with etcd sharing that machine. It sits under that typical production hardware.

The [etcd operations guide](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) tells you to use a single-node etcd cluster only for testing purposes. For production it tells you to run a multi-node cluster on dedicated machines or in isolated environments, and it recommends a five-member cluster. The same page describes scaling a three-member cluster to five members. The stacked layout's minimum for a highly available cluster is three control plane nodes, and each of those nodes has a local etcd member. This tutorial runs one etcd member on `server`, beside kube-apiserver, kube-scheduler, and kube-controller-manager. The tutorial README states that the results of this tutorial should not be viewed as production ready. Use the table to finish the labs. Use the kubeadm guide, the etcd hardware guide, and the workload you intend to run when you size a production cluster.

[This repository's Vagrantfile](../../Vagrantfile) is one way to create the machines. It defines `jumpbox`, `server`, `node-0`, and `node-1`, sets 1 CPU on each, and sets memory to 512 MB for `jumpbox` and 2048 MB for the other three. Those values are the table's 512MB and 2GB. The box is `debian/bookworm64`. The [Vagrant Cloud box record](https://app.vagrantup.com/api/v1/box/debian/bookworm64) describes that box as Debian 12 "bookworm". Where a provider build names a CPU architecture, the name is `amd64`. Some builds in that record set the architecture to `unknown`. This page's requirement is Debian 12 on ARM64 or AMD64, so an ARM64 machine is one you provision to this table yourself. The Vagrantfile leaves disk size unset. The Storage column is the disk you need on each machine, including when you use that file. `jumpbox` is listed at 10GB because the jumpbox lab downloads over 500 megabytes of binaries onto that host, on top of the operating system. `server` and the workers are listed at 20GB.

If a later SSH or file-copy step cannot reach a host, first check its hostname, shared-network reachability, and the CPU, memory, and disk actually assigned. This is the infrastructure boundary: resolve it before diagnosing Kubernetes components that have not yet been installed.

The following table lists the four machines and their CPU, memory, and storage requirements.

| Name    | Description            | CPU | RAM   | Storage |
|---------|------------------------|-----|-------|---------|
| jumpbox | Administration host    | 1   | 512MB | 10GB    |
| server  | Kubernetes server      | 1   | 2GB   | 20GB    |
| node-0  | Kubernetes worker node | 1   | 2GB   | 20GB    |
| node-1  | Kubernetes worker node | 1   | 2GB   | 20GB    |

Run the following command on `jumpbox`, `server`, `node-0`, and `node-1`.

Read `/etc/os-release` on each machine before installing packages or starting services. The relevant fields are `ID`, `VERSION_ID`, and `VERSION_CODENAME`; for this lab they should identify Debian 12 bookworm (`debian`, `12`, `bookworm`). These are machine identity, not cosmetic labels: a different distribution can change package tooling, and a different release is outside the baseline this sequence targets.

If a package install or unit later behaves differently on one host, compare those three fields there with the intended image first. That separates a host-image mismatch from a Kubernetes configuration problem.

```bash
cat /etc/os-release
```

You should see something similar to the following output:

```text
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
```

Next: [setting-up-the-jumpbox](02-jumpbox.md)
