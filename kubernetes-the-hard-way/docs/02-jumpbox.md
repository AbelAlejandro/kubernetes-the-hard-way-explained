# Set Up The Jumpbox

*The steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower; this copy's LICENSE file is [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), and README.md and COPYRIGHT.md also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

Lab 01 established the four hosts; this one turns `jumpbox` into the source of the cluster's artifacts. It is not a Kubernetes node. It is where you download binaries, generate the CA and component credentials, render encryption settings, and assemble kubeconfigs. Later labs copy selected files from here to `server` and the workers.

That creates the first important handoff: a file's presence on the jumpbox does not mean a component can use it. The next steps install files at the exact paths named by each unit or config. Keep the shell in `/root/kubernetes-the-hard-way` so relative paths resolve consistently.

### Log in

The root shell matters because this lab writes under `/usr/local/bin` and later uses root SSH to install files on the other machines. Confirm the prompt is on `jumpbox`; artifacts created on the wrong host will not be where later `scp` commands expect them.

```bash
ssh root@jumpbox
```

### Install Command Line Utilities

Refresh the package index, then install the tools this course will use:

- `wget` downloads the binary list in the next section of this lab.
- `curl` is used in later labs on the jumpbox. Lab 08 and lab 10 request `https://server.kubernetes.local:6443/version` with `curl --cacert ca.crt`. Lab 12 runs `curl --head` against the port-forward on `127.0.0.1:8080` and `curl -I` against the node port.
- `vim` is installed with that set. No later lab runs `vim`.
- `openssl` is the tool lab 04 uses on the jumpbox. That lab reads `ca.conf` and runs `openssl genrsa`, `openssl req`, and `openssl x509`. It creates the CA, then the certificates named `admin`, `node-0`, `node-1`, `kube-proxy`, `kube-scheduler`, `kube-controller-manager`, `kube-api-server`, and `service-accounts`. The `node-0` and `node-1` certificates are the kubelet client certificates.
- `git` is used in the next section to clone the upstream tutorial repository.

`wget` and `git` are used here; `openssl` creates credentials in lab 04; `curl` checks API reachability later. `vim` is installed too, though no later lab invokes it. If the install fails, check mirror reachability before diagnosing any missing command downstream.

```bash
{
  apt-get update
  apt-get -y install wget curl vim openssl git
}
```

### Sync GitHub Repository

This clone supplies the `ca.conf`, `configs/`, and `units/` files that later commands stage on each host. `--depth 1` fetches the default branch tip without its full history:

- Lab 04 passes `-config ca.conf` to `openssl`.
- Lab 06 runs `envsubst` on `configs/encryption-config.yaml`.
- Lab 07 copies `units/etcd.service` to the server.
- Lab 08 copies `units/kube-apiserver.service`, `units/kube-controller-manager.service`, `units/kube-scheduler.service`, `configs/kube-scheduler.yaml`, and `configs/kube-apiserver-to-kubelet.yaml` to the server.
- Lab 09 copies `configs/10-bridge.conf`, `configs/kubelet-config.yaml`, `configs/99-loopback.conf`, `configs/containerd-config.toml`, `configs/kube-proxy-config.yaml`, `units/containerd.service`, `units/kubelet.service`, and `units/kube-proxy.service` to node-0 and node-1.

A copy of these pages may already be on disk. The working tree for the remaining steps is the directory this clone creates from `https://github.com/kelseyhightower/kubernetes-the-hard-way.git`.

All later relative paths assume the clone exists here and contains the expected upstream files. If a later copy reports a missing source path, first confirm the working directory and that this clone includes the named file.

```bash
git clone --depth 1 \
  https://github.com/kelseyhightower/kubernetes-the-hard-way.git
```

Enter the clone and check the current directory. This is the working-directory boundary for all later relative paths; a missing file can be a location problem rather than a bad configuration.

```bash
cd kubernetes-the-hard-way
```

```bash
pwd
```

```text
/root/kubernetes-the-hard-way
```

### Download Binaries

**Intention.** Download one copy of every component binary onto the jumpbox, for the architecture of this machine, so later labs copy those files to the server and the workers.

**What this does.** These files are a binary distribution: executables each project has already built, which you download and later copy onto the machines that run them. `dpkg --print-architecture` prints the architecture of the packages `dpkg` installs ([dpkg(1)](https://manpages.debian.org/bookworm/dpkg/dpkg.1.en.html)). The manual's example is `i386`. On the Debian machines from lab 01 that string is `amd64` or `arm64`. The shell substitutes it into the filename, so `cat` prints either `downloads-amd64.txt` or `downloads-arm64.txt`.

Both files list the same components. The `amd64` file points at `linux/amd64` and `runc.amd64`. The `arm64` file points at `linux/arm64` and `runc.arm64`. The Kubernetes binaries in those lists are release `v1.32.3` from `dl.k8s.io`: `kubectl`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`, and `kubelet`. The other lines are the `crictl` v1.32.0 archive, the `runc` file from the `v1.3.0-rc.1` release path, the CNI plugins archive `v1.6.2`, the containerd archive whose name contains `2.1.0-beta.0`, and the etcd archive whose name contains `v3.6.0-rc.3`.

**Why this way.** One list per Debian architecture name means the jumpbox fetches binaries the local kernel can execute. Downloading them once into `downloads/` avoids fetching the same hundreds of megabytes again for the server and for each worker. `cat` shows you the exact URLs before `wget` requests them.

**If this is wrong.** `cat` fails when the shell is outside the clone, or when `dpkg --print-architecture` prints a name other than `amd64` or `arm64`, because the clone has no matching `downloads-*.txt` file. Binaries for the other architecture will not run on this jumpbox: the shell reports `Exec format error` when it tries to execute them.

```bash
cat downloads-$(dpkg --print-architecture).txt
```

**Intention.** Fetch every URL in the architecture file into `downloads/`.

**What this does.** `wget` reads the URL list and writes the files under `downloads/`. The flags in the command are:

- `-q` (`--quiet`) turns off Wget's output ([wget(1)](https://manpages.debian.org/bookworm/wget/wget.1.en.html)).
- `--show-progress` forces the progress bar at any verbosity, including with `--quiet`, so you still see progress for this large download.
- `--https-only` applies when wget recurses: it follows only HTTPS links. This command does not recurse. Every URL in the architecture file already starts with `https://`.
- `--timestamping` turns on time-stamping. On a later run, whether wget downloads a newer copy depends on the local and remote timestamp and size of the file. By default, wget sets the local file's timestamp from the remote file, which is what that later comparison uses.
- `-P downloads` sets the directory prefix. Every file is saved under `downloads/`.
- `-i` reads URLs from the file, one per line. The same `dpkg --print-architecture` substitution selects `downloads-amd64.txt` or `downloads-arm64.txt`.

The transfer is over 500 megabytes. When it finishes, `ls -oh downloads` lists the files in that directory with human-readable sizes, so you can see each archive and each standalone binary arrived.

**Why this way.** Quiet output plus a progress bar keeps a long transfer readable. The directory prefix gathers every artifact in one place the extract step and the later `scp` commands both use. On a re-run after a dropped connection, `--timestamping` is what decides whether a file already in `downloads/` is fetched again.

**If this is wrong.** A missing `downloads-$(dpkg --print-architecture).txt` makes `-i` fail and nothing lands in `downloads/`. If `ls -oh downloads` shows a file that is far too small and a second `wget` keeps it, remove that file and run the command again. `--timestamping` leaves that short file in place when the local and remote timestamp and size do not lead wget to download a newer copy.

```bash
wget -q --show-progress \
  --https-only \
  --timestamping \
  -P downloads \
  -i downloads-$(dpkg --print-architecture).txt
```

```bash
ls -oh downloads
```

Extract each archive and move each binary into the directory that matches the machine role later labs copy it to. `client` holds command-line clients, `controller` holds binaries that run on the server, `worker` holds binaries that run on node-0 and node-1, and `cni-plugins` holds the network plugins those workers execute.

**Intention.** Turn the downloaded archives and standalone files into four directories labs 07, 08, and 09 copy to specific machines.

**What this does.** `ARCH` is again `dpkg --print-architecture`, so each archive name matches the file `wget` just saved. `mkdir -p` creates `downloads/client`, `downloads/cni-plugins`, `downloads/controller`, and `downloads/worker`.

- `crictl` v1.32.0. The archive `crictl-v1.32.0-linux-${ARCH}.tar.gz` contains a single file, `crictl`. `tar -xvf` extracts it into `downloads/worker/`. [crictl](https://raw.githubusercontent.com/kubernetes-sigs/cri-tools/v1.32.0/README.md) is the CLI for the kubelet Container Runtime Interface (CRI). CRI is the API the kubelet uses to ask a container runtime to start and stop pods. The cri-tools v1.32.0 README recommends the same cri-tools and Kubernetes minor version. Kubernetes patch releases are scheduled every month. cri-tools publishes a patch release only when one is needed. The file you extract is v1.32.0. The Kubernetes binaries in the download list are v1.32.3. Lab 09 copies `downloads/worker/*` to node-0 and node-1 and moves `crictl` to `/usr/local/bin` on each worker.
- `containerd` 2.1.0-beta.0. The Linux release packs `bin/containerd`, `bin/containerd-shim-runc-v2`, `bin/containerd-stress`, and `bin/ctr`. `--strip-components 1` removes the `bin/` prefix, so those four files land directly in `downloads/worker/`. [containerd](https://raw.githubusercontent.com/containerd/containerd/v2.1.0-beta.0/README.md) is the container runtime. Its CRI plugin is built into the release binary and enabled by default, which is how the kubelet talks to it. The [v2.1.0-beta.0 getting-started guide](https://raw.githubusercontent.com/containerd/containerd/v2.1.0-beta.0/docs/getting-started.md) describes `ctr` as bundled with containerd and made for debugging. The sample `tar` listing on that page is `containerd-1.6.2-linux-amd64.tar.gz`. The archive this lab downloads is the 2.1.0-beta.0 Linux release, with the four names above. Lab 09 copies `downloads/worker/*` to each worker, then moves `containerd`, `containerd-shim-runc-v2`, and `containerd-stress` to `/bin`. `units/containerd.service` starts `/bin/containerd`. That `mv` does not name `ctr`, so `ctr` remains in the worker home directory after the copy.
- CNI plugins v1.6.2. CNI, the Container Networking Interface, is the specification of a common interface between network plugins and container execution ([CNI](https://www.cni.dev/docs/)). The archive `cni-plugins-linux-${ARCH}-v1.6.2.tgz` extracts the plugin binaries, plus `README.md` and `LICENSE`, into `downloads/cni-plugins/`. The plugin binaries in that archive are `bridge`, `host-local`, `loopback`, `portmap`, `firewall`, `bandwidth`, `tuning`, `dummy`, `vlan`, `ipvlan`, `macvlan`, `ptp`, `host-device`, `tap`, `vrf`, `dhcp`, `static`, and `sbr`. The configs this clone ships call three of those types: `bridge` and `host-local` in `configs/10-bridge.conf`, and `loopback` in `configs/99-loopback.conf`. Lab 09 copies `downloads/cni-plugins/*` to `~/cni-plugins/` on node-0 and node-1, then moves those files to `/opt/cni/bin/`.
- `etcd` and `etcdctl`, archive name `v3.6.0-rc.3`. The `tar` command names two members, `etcd-v3.6.0-rc.3-linux-${ARCH}/etcd` and `.../etcdctl`, and `--strip-components 1` writes them to `downloads/etcd` and `downloads/etcdctl`. The archive also contains `etcdutl` and documentation; those members are not in the `tar` command, so they stay inside the archive. [`etcd`](https://etcd.io/docs/v3.6/quickstart/) is the server you start, and [`etcdctl`](https://etcd.io/docs/v3.6/dev-guide/interacting_v3/) is the command-line tool that reads and writes its keys. Lab 07 describes Kubernetes cluster state as stored in etcd. The next lines move `etcd` to `downloads/controller/` and `etcdctl` to `downloads/client/`. Lab 07 copies both to the server and moves them to `/usr/local/bin`.
- `kubectl`. `wget` saved this as a standalone file, `downloads/kubectl`, from the `v1.32.3` URL in the architecture list. It is not inside a tar archive. The `mv` places it in `downloads/client/`. This lab then copies it to `/usr/local/bin` on the jumpbox. Lab 05 uses that jumpbox `kubectl` to write kubeconfig files (`--kubeconfig`) for the kubelet, kube-proxy, controller manager, scheduler, and admin user. Lab 08 copies `downloads/client/kubectl` to the server and moves it to `/usr/local/bin` there. Lab 09's `scp` also sends `downloads/client/kubectl` to each worker's home directory; the worker install `mv` in that lab does not name `kubectl`. Lab 09's node check runs `kubectl get nodes` on the server, over `ssh` from the jumpbox.
- `kube-apiserver`, `kube-controller-manager`, and `kube-scheduler`. These are standalone `v1.32.3` binaries saved in `downloads/` by `wget`. The `mv` places them in `downloads/controller/` next to `etcd`. `kube-apiserver` is the front end of the control plane: it validates API objects and serves the Kubernetes HTTP API. `kube-controller-manager` runs the controllers that implement API behavior. `kube-scheduler` assigns each Pod that has no node yet to a node. Lab 08 copies the three binaries to the server and moves them to `/usr/local/bin`.
- `kubelet` and `kube-proxy`. These are standalone `v1.32.3` binaries. The `mv` places them in `downloads/worker/`. `kubelet` is the agent on each node that keeps the containers in a Pod running, using the CRI to talk to containerd. `kube-proxy` maintains the network rules on the node that implement Services. Lab 09 copies them with `downloads/worker/*` and moves both to `/usr/local/bin` on node-0 and node-1.
- `runc`. The download list saves a single file named `runc.amd64` or `runc.arm64` from the release path `v1.3.0-rc.1`. The `mv` renames `downloads/runc.${ARCH}` to `downloads/worker/runc`. [`runc`](https://raw.githubusercontent.com/opencontainers/runc/v1.3.0-rc.1/README.md) is the CLI that creates and runs a container on Linux according to the OCI specification. containerd uses it for that low-level step. Lab 09 moves `runc` to `/usr/local/bin` on each worker.

**Why this way.** Sorting by role on the jumpbox means each later lab has a directory that matches its `scp`. `downloads/controller/` is copied to the server in labs 07 and 08. `downloads/worker/` and `downloads/cni-plugins/` are copied to node-0 and node-1 in lab 09. `downloads/client/` holds `etcdctl` and `kubectl`, and the labs named above copy those two by path. `--strip-components 1` is what makes the containerd and etcd files land as bare filenames the later `mv` commands expect. The etcd `tar` lists two members so the extract writes `etcd` and `etcdctl` and leaves the rest of that archive packed.

**If this is wrong.** `tar` fails immediately when `downloads/` has no file for that `ARCH`, which is the same architecture mismatch as the `wget` step. If the containerd `--strip-components 1` is skipped, the binaries stay under `downloads/worker/bin/`. Lab 09 then cannot `mv containerd`, `containerd-shim-runc-v2`, and `containerd-stress` by those names from the worker home directory. If the etcd member paths do not match the archive name `v3.6.0-rc.3`, `tar` does not write `downloads/etcd` or `downloads/etcdctl`, and the following `mv` has nothing to move.

```bash
{
  ARCH=$(dpkg --print-architecture)
  mkdir -p downloads/{client,cni-plugins,controller,worker}
  tar -xvf downloads/crictl-v1.32.0-linux-${ARCH}.tar.gz \
    -C downloads/worker/
  tar -xvf downloads/containerd-2.1.0-beta.0-linux-${ARCH}.tar.gz \
    --strip-components 1 \
    -C downloads/worker/
  tar -xvf downloads/cni-plugins-linux-${ARCH}-v1.6.2.tgz \
    -C downloads/cni-plugins/
  tar -xvf downloads/etcd-v3.6.0-rc.3-linux-${ARCH}.tar.gz \
    -C downloads/ \
    --strip-components 1 \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcdctl \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcd
  mv downloads/{etcdctl,kubectl} downloads/client/
  mv downloads/{etcd,kube-apiserver,kube-controller-manager,kube-scheduler} \
    downloads/controller/
  mv downloads/{kubelet,kube-proxy} downloads/worker/
  mv downloads/runc.${ARCH} downloads/worker/runc
}
```

**Intention.** Delete the archives now that the binaries have been extracted, and leave the arranged files in place.

**What this does.** `rm -rf downloads/*gz` removes names in `downloads/` that end in `gz`. That matches the `.tar.gz` archives and the CNI `.tgz`. It does not match the files already moved into `downloads/client`, `downloads/controller`, `downloads/worker`, and `downloads/cni-plugins`, and it does not match `runc`, which was renamed and has no `gz` suffix.

**Why this way.** The four archives are about 134MB on amd64 and about 124MB on arm64. The jumpbox in lab 01 has a 10GB disk. Removing them after a successful extract frees that space, and the directories you will `scp` stay.

**If this is wrong.** Running this `rm` before the `tar` commands deletes the archives, and `tar` then cannot open them. After a successful extract, a second run of this `rm` is a no-op as long as the only remaining names are inside the four directories.

```bash
rm -rf downloads/*gz
```

**Intention.** Mark every extracted binary executable before any later lab copies it.

**What this does.** `chmod +x` sets the execute bit for user, group, and others on every file directly inside `downloads/client`, `downloads/cni-plugins`, `downloads/controller`, and `downloads/worker`. The brace expansion does not descend into subdirectories. After the extract above, the binaries are files in those four directories, so the glob covers them. That includes the CNI plugin binaries and the `README.md` and `LICENSE` files that arrived in `downloads/cni-plugins/`.

**Why this way.** The kernel executes a file by pathname only when the execute bit is set. `wget` saves the standalone Kubernetes binaries as ordinary files, so this `chmod` is what makes `kubectl`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kubelet`, and `kube-proxy` executable. The same command covers the archived tools and the CNI plugins (`bridge`, `host-local`, and `loopback` are the types named in the configs this clone ships). The next step copies `kubectl` with `cp`, which keeps the mode, so `/usr/local/bin/kubectl` is executable. Labs 07, 08, and 09 copy the other files and move them into place. They do not run `chmod +x` again. Lab 07 runs `chmod 700` on the etcd data directory `/var/lib/etcd`.

**If this is wrong.** A missing execute bit makes the shell report `Permission denied` when you run the file, including `kubectl` on the jumpbox. On the server or a worker, a unit that starts a non-executable binary fails the same way, and a CNI plugin that is not executable fails when the runtime applies the pod network. Compare `ls -l` of the jumpbox file with the copy on that machine. The later `scp` commands do not pass `-p`, which is the OpenSSH flag documented to preserve file mode bits. If the remote copy lost the execute bit, set it on that machine before starting the unit.

```bash
{
  chmod +x downloads/{client,cni-plugins,controller,worker}/*
}
```

### Install kubectl

**Intention.** Install `kubectl` on the jumpbox itself, so this machine can write kubeconfigs and, once the control plane is up, talk to the API.

**What this does.** `cp` copies `downloads/client/kubectl` to `/usr/local/bin/kubectl`. The previous `chmod +x` already set the execute bit on the source, and `cp` preserves that mode, so the copy in `/usr/local/bin` is executable. `kubectl` is the Kubernetes command-line client. You use the jumpbox copy in lab 05 to write kubeconfig files, in lab 10 to configure remote access to the API, and in lab 12 when the smoke test runs `kubectl`. The server gets its own copy from `downloads/client/kubectl` in lab 08.

**Why this way.** The following check runs `kubectl` by name, with no directory prefix. `/usr/local/bin` is where this lab places it so that name resolves. Keeping a copy on the jumpbox, separate from the copy lab 08 installs on the server, lets you generate kubeconfig files here before `kube-apiserver` is running, and lets you query the cluster from the admin machine afterward.

**If this is wrong.** `kubectl version --client` in the next step reports `command not found` when `/usr/local/bin` is not on `PATH` or the `cp` did not run. A client version other than `v1.32.3` means the shell is running a different `kubectl` than the file you just copied.

```bash
{
  cp downloads/client/kubectl /usr/local/bin/
}
```

**Intention.** Confirm the jumpbox is running the `kubectl` you just installed, before any later lab depends on it.

**What this does.** `kubectl version --client` prints the version embedded in the local client binary. [`--client`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_version/) shows the client version only (no server required). The command reads the local binary and does not contact an API server. The sample output is client `v1.32.3` and Kustomize `v5.5.0`. `v1.32.3` is the release in the `kubectl` URL in `downloads-amd64.txt` and `downloads-arm64.txt`. The kubectl v1.32.3 source records Kustomize `v5.5.0`.

**Why this way.** Checking the client here, on the jumpbox, separates "the binary is installed and is the expected build" from later failures that come from certificates, kubeconfig, or the API server. Lab 05 can then use this same binary to write kubeconfig files.

**If this is wrong.** `command not found` means the copy is not on `PATH`. `Exec format error` means the binary's architecture does not match this jumpbox, which traces back to the `dpkg --print-architecture` selection. A client version other than `v1.32.3` means another `kubectl` is earlier on `PATH`.

```bash
kubectl version --client
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
```

The jumpbox now has the command-line tools, the upstream configs and units, and the binaries the later labs copy to the server and the workers.

Next: [Provisioning Compute Resources](03-compute-resources.md)
