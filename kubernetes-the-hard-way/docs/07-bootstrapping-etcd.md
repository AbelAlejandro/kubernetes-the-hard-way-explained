# Bootstrapping the etcd Cluster

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. In this repository, `LICENSE` is the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and `README.md` and `COPYRIGHT.md` name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

This is the storage handoff: kube-apiserver will accept Kubernetes API requests and persist their state by writing to etcd. You start etcd first on `server`; the unit stores its data in `/var/lib/etcd` and exposes a local client endpoint at `http://127.0.0.1:2379`. Lab 08 points kube-apiserver at that same URL. It is loopback because both processes run on the same host, not a network endpoint for workers.

A quorum is the majority of members, `(n/2)+1`, that must agree before etcd commits an update. The [etcd FAQ](https://etcd.io/docs/v3.6/faq/) lists a one-member cluster as majority 1 and failure tolerance 0, so this member commits writes, and the cluster cannot continue if that member is lost. The same FAQ recommends an odd number of members. Its table gives a three-member cluster failure tolerance 1 and a five-member cluster failure tolerance 2, so those clusters can lose a minority and still commit writes. The [Kubernetes etcd guide](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) recommends five members in production and says to use a single-node cluster only for testing. This lab runs one member so you can see the process.

## Prerequisites

Copy the server binary, client, and unit from the jumpbox to `server`. The lab uses the staged copies first, then installs them at `/usr/local/bin` and `/etc/systemd/system`. If the service cannot start, inspect `systemctl status etcd` and `journalctl -u etcd`; if etcd is not answering at the client URL, kube-apiserver cannot persist API changes.

```bash
scp \
  downloads/controller/etcd \
  downloads/client/etcdctl \
  units/etcd.service \
  root@server:~/
```

**Intention.** Open a root shell on `server` and run the rest of this lab there.

**What this does.** `ssh root@server` logs you into `server` as root.

**Why this way.** This member, its data directory, and the kube-apiserver that will persist objects all run on `server`. Root can write `/usr/local/bin`, `/var/lib/etcd`, and `/etc/systemd/system`, and root can start the service. The client URL in the unit is `127.0.0.1`, which is an address on this machine.

```bash
ssh root@server
```

## Bootstrapping an etcd Cluster

### Install the etcd Binaries

**Intention.** Put the etcd server and etcdctl where the systemd unit and your shell can execute them.

**What this does.** The command moves `etcd` and `etcdctl` from root's home directory to `/usr/local/bin`.

**Why this way.** `ExecStart` in the unit is `/usr/local/bin/etcd`. The same directory is on the default `PATH`, so the verification command `etcdctl member list` finds the v3.6.0-rc.3 client. Extraction already happened on the jumpbox; this step is the install onto `server`.

**If this is wrong.** If `/usr/local/bin/etcd` is missing, systemd fails `ExecStart`. `systemctl status etcd` shows the unit is not active, and `journalctl -u etcd` shows the failed start. `etcdctl member list` fails, and kube-apiserver cannot complete writes to `http://127.0.0.1:2379`.

```bash
{
  mv etcd etcdctl /usr/local/bin/
}
```

### Configure the etcd Server

The unit's `--data-dir` is `/var/lib/etcd`; `chmod 700` limits that directory to its owner. The command also copies the CA and API-server files into `/etc/etcd`, but the unit uses HTTP URLs and does not reference those files. That is a lab artifact, not etcd TLS configuration. The originals remain in root's home for lab 08. Losing `/var/lib/etcd` loses this one-member cluster's stored state.

```bash
{
  mkdir -p /etc/etcd /var/lib/etcd
  chmod 700 /var/lib/etcd
  cp ca.crt kube-api-server.key kube-api-server.crt \
    /etc/etcd/
}
```

**Intention.** Install the systemd unit that starts this one etcd member, and read every flag it actually passes.

**What this does.** `mv etcd.service /etc/systemd/system/` puts the unit on the path systemd uses for system services. The flags below are the complete `ExecStart` list in `units/etcd.service`.

`--name controller` is the human-readable name of this member. `controller` is also the name on the left side of `--initial-cluster`.

`--data-dir=/var/lib/etcd` is the data directory. etcd stores the keyspace there, including the snapshot database and the write-ahead log, and Kubernetes stores API objects in that keyspace. For this one member, that directory is the cluster's stored state. Losing `/var/lib/etcd` loses the keyspace.

Client URLs are the addresses clients use to reach etcd. The [etcd FAQ](https://etcd.io/docs/v3.6/faq/) says `--listen-client-urls` is a local address the process binds, and `--advertise-client-urls` is the address clients should use to contact this member. This unit sets both to `http://127.0.0.1:2379`. The [configuration reference](https://etcd.io/docs/v3.6/op-guide/configuration/) defaults those client URLs to `http://localhost:2379`. The [clustering guide](https://etcd.io/docs/v3.6/op-guide/clustering/) says etcd listens on `listen-client-urls` for client traffic and advertises `advertise-client-urls` to clients. In `units/kube-apiserver.service` the etcd flag is `--etcd-servers=http://127.0.0.1:2379`. [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) name kube-apiserver as the control-plane component that exposes the API, and etcd as the store for all API server data. A Pod, a Secret, or any other object reaches the keyspace when kube-apiserver writes it to that client URL.

Peer URLs are the addresses etcd members use to contact each other. `--listen-peer-urls http://127.0.0.1:2380` is the local peer address this process binds. `--initial-advertise-peer-urls http://127.0.0.1:2380` is this member's peer URL for the rest of the cluster. The configuration reference defaults those peer URLs to `http://localhost:2380`. The clustering guide says each URL in `--initial-cluster` is an advertised peer URL and matches `--initial-advertise-peer-urls` on that member. This unit's list is one entry: `--initial-cluster controller=http://127.0.0.1:2380`. `--initial-cluster-state new` starts a new cluster; the configuration reference allows `new` or `existing`. `--initial-cluster-token etcd-cluster-0` is the bootstrap token. The clustering guide says a unique `initial-cluster-token` lets etcd generate unique cluster IDs and member IDs for clusters that otherwise share the same configuration, which protects etcd from cross-cluster interaction. The same guide says the `--initial-cluster` flags are ignored on later runs, after the initial bootstrap.

This is a one-member static bootstrap: `controller` is the only name in `--initial-cluster`, with loopback peer traffic on port 2380 and client traffic on port 2379. Both advertised URLs are HTTP loopback addresses. That is suitable only because etcd and kube-apiserver share `server`; a client on another machine cannot reach etcd through `127.0.0.1`.

If startup fails, compare the member name with the `--initial-cluster` entry, then read `systemctl status etcd` and `journalctl -u etcd`. If the member list cannot be read, test the local client endpoint; failure there is the boundary lab 08 depends on. A single member has quorum of one and failure tolerance of zero: it can commit writes while up, but losing it stops the cluster.

```bash
mv etcd.service /etc/systemd/system/
```

### Start the etcd Server

**Intention.** Make systemd load this unit, start the member on boot, and start it now.

**What this does.** `systemctl daemon-reload` rereads unit files, including `/etc/systemd/system/etcd.service`. `systemctl enable etcd` installs the boot link declared by `WantedBy=multi-user.target`, so the member starts when the machine reaches multi-user mode. `systemctl start etcd` runs `/usr/local/bin/etcd` with the flags in the unit. `Type=notify` means systemd treats the service as started after the process sends a `READY=1` notification through `sd_notify`, as described in [systemd.service](https://manpages.debian.org/unstable/systemd/systemd.service.5.en.html). [etcd's sample unit](https://raw.githubusercontent.com/etcd-io/etcd/v3.6.0-rc.3/contrib/systemd/etcd.service) at v3.6.0-rc.3 uses that service type. `Restart=on-failure` and `RestartSec=5` start the process again five seconds after it exits in failure.

**Why this way.** The unit is how this lab keeps etcd running across a reboot and a crash. `daemon-reload` comes before `enable` and `start` because systemd picks up the file you just placed when it reloads. `systemctl status etcd` shows whether the unit is active. `journalctl -u etcd` shows the log lines from the process. Those two commands are how you see a failed start.

**If this is wrong.** An inactive unit, including one that `Restart=on-failure` is still retrying, means the member is down. Read `systemctl status etcd` and `journalctl -u etcd` for the failure. `etcdctl member list` fails, and kube-apiserver cannot complete object writes to `--etcd-servers=http://127.0.0.1:2379`. The Kubernetes etcd guide describes that outage the same way: with etcd failed, Kubernetes cannot change its current state.

```bash
{
  systemctl daemon-reload
  systemctl enable etcd
  systemctl start etcd
}
```

## Verification

**Intention.** Ask etcd who its members are, and check that the running member is the one this unit configured.

**What this does.** You run `etcdctl member list` as written. The command leaves `ETCDCTL_API` unset and passes no certificate flags and no `--endpoints` flag. The [etcd v3.6 interacting guide](https://etcd.io/docs/v3.6/dev-guide/interacting_v3/) says `ETCDCTL_API` selects API version 2 or 3, and that the default is the v3 API (the default since etcd 3.4). Unset, this `etcdctl` uses that v3 API. The [cluster status guide](https://etcd.io/docs/v3.6/tasks/operator/how-to-check-cluster-status/) gives the inherited defaults `--endpoints=127.0.0.1:2379` and `--write-out=simple`. That default endpoint is `127.0.0.1:2379`, the host and port of this unit's client URL. Simple output is one comma-separated line per member. In etcd v3.6.0-rc.3 the fields are member ID, status, name, peer URLs, client URLs, and learner.

The sample line breaks apart like this. `6702b0a34e2cfd39` is the member ID in hex in the sample. When this unit bootstraps a new static cluster, etcd v3.6.0-rc.3 derives the member ID from the peer URLs and `--initial-cluster-token`. For `http://127.0.0.1:2380` and `etcd-cluster-0`, that ID is the sample's first field. Also confirm the member by the name and the two URLs. `started` is the status printed for a member that has a name. `controller` is `--name`. `http://127.0.0.1:2380` is the peer URL from `--initial-advertise-peer-urls` and `--initial-cluster`. `http://127.0.0.1:2379` is the client URL from `--advertise-client-urls`. `false` is the learner column. etcd's [learner design](https://etcd.io/docs/v3.6/learning/design-learner/) describes a learner as a non-voting member until it is promoted to a voting member. `false` means this member is a voting member.

**Why this way.** `member list` reads membership through the client URL and prints the peer URL, the client URL, and the name etcd recorded. You match those fields to the unit you installed. etcdctl uses its default endpoint, `127.0.0.1:2379`, which is the HTTP client URL in the unit.

**If this is wrong.** When the command fails to print a member, check `systemctl status etcd` and `journalctl -u etcd`. Until this member answers on `http://127.0.0.1:2379`, kube-apiserver cannot complete writes to `--etcd-servers`.

```bash
etcdctl member list
```

```text
6702b0a34e2cfd39, started, controller, http://127.0.0.1:2380, http://127.0.0.1:2379, false
```

Next: [Bootstrapping the Kubernetes Control Plane](08-bootstrapping-kubernetes-controllers.md)
