# Provisioning Compute Resources

*The steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This copy's [LICENSE](../LICENSE) file is [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

The jumpbox now has the tools and artifacts, but it still needs a reliable way to identify each destination. This lab establishes two identities that later must agree: the machine address used by SSH and the host name used by Kubernetes and TLS. `machines.txt` is the source for each machine's address, short name, and (for workers) Pod subnet. The hosts entries resolve those names locally; the node certificate names and kubelet registration must match them.

The repository's Vagrantfile uses `192.168.56.10` through `.13` for jumpbox, server, node-0, and node-1. Those are this Vagrant setup's addresses; the `machines.txt` sample deliberately keeps `XXX.XXX.XXX.XXX` placeholders. Substitute your actual values rather than treating the sample or Vagrant addresses as universal.

## Machine Database

You keep one row per cluster machine in `machines.txt`. The columns are:

```text
IPV4_ADDRESS FQDN HOSTNAME POD_SUBNET
```

Use one row per cluster machine (`server`, `node-0`, `node-1`); the jumpbox is named separately. Columns are address, FQDN, short hostname, then worker Pod subnet. The sample's worker subnets are `10.200.0.0/24` and `10.200.1.0/24`; they are later rendered into the CNI bridge config, not allocated by the controller manager in this lab. Keep columns in this order because the loops read them positionally. A swapped address or name breaks the SSH/name mapping; a swapped subnet later sends Pod traffic toward the wrong worker.

The sample looks like this:

```bash
cat machines.txt
```

```text
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0 10.200.0.0/24
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1 10.200.1.0/24
```

## Configuring SSH Access

SSH is how the jumpbox copies certificates and binaries onto `server`, `node-0`, and `node-1`, and how it runs commands there. Confirm that `root` can log in over SSH on each address in `machines.txt`.

### Enable root SSH Access

If root SSH already works on each machine, skip this section.

The tutorial uses root SSH so one jumpbox account can distribute files. On each machine, the `sed` command sets `PermitRootLogin yes` and restarts SSH. This is a convenience tradeoff, not a recommended exposure for an internet-reachable host: root password login increases the impact of a weak or reused password. The edit only helps if the directive is present and not overridden by an earlier setting in `/etc/ssh/sshd_config.d/`. If key setup later fails, inspect the effective SSH configuration and the remote user's `authorized_keys`.

```bash
su - root
```

```bash
sed -i \
  's/^#*PermitRootLogin.*/PermitRootLogin yes/' \
  /etc/ssh/sshd_config
```

```bash
systemctl restart sshd
```

### Generate and Distribute SSH Keys

Run this section on the jumpbox. The key you create here is how the jumpbox will log in to `server`, `node-0`, and `node-1` for the rest of the tutorial.

**Intention.** Create the key pair later SSH commands will use to log in as `root`.

**What this does.** `ssh-keygen` asks for a file path, then for a passphrase twice. The sample session saves an RSA private key at `/root/.ssh/id_rsa` and the matching public key at `/root/.ssh/id_rsa.pub`. The prompt allows an empty passphrase.

**Why this way.** Press Enter at the path prompt so the key stays at `/root/.ssh/id_rsa`, the default the prompt prints. Leave the passphrase empty. The prompt offers that, and the later loops then run without asking for one.

**If this is wrong.** [ssh-copy-id](https://manpages.debian.org/bookworm/openssh-client/ssh-copy-id.1.en.html) installs the most recent `~/.ssh/id*.pub` unless you pass `-i`. A public key saved outside that pattern never reaches `authorized_keys`, and `ssh root@...` is refused. A passphrase makes each later `ssh` read it from the terminal ([ssh](https://manpages.debian.org/bookworm/openssh-client/ssh.1.en.html)).

```bash
ssh-keygen
```

```text
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa
Your public key has been saved in /root/.ssh/id_rsa.pub
```

**Intention.** Authorize the jumpbox public key for `root` on each address in `machines.txt`.

**What this does.** The loop reads each row and runs `ssh-copy-id root@${IP}`. [ssh-copy-id](https://manpages.debian.org/bookworm/openssh-client/ssh-copy-id.1.en.html) logs in with ssh, presumably using a password, and appends the public key to the remote user's `~/.ssh/authorized_keys`, creating the file and the directory when they are missing. For `root` that path is `/root/.ssh/authorized_keys`. [ssh](https://manpages.debian.org/bookworm/openssh-client/ssh.1.en.html) says that file lists the public keys permitted to log in as that user.

**Why this way.** You copy by the `IP` column. The short names `server`, `node-0`, and `node-1` become usable for SSH after you install the hosts file later in this lab. The same public key on all three machines lets the jumpbox push files for the rest of the labs. Anyone who copies `/root/.ssh/id_rsa` from the jumpbox can log in as `root` on `server`, `node-0`, and `node-1`.

**If this is wrong.** The next `ssh root@${IP}` is refused when that public key is absent from `authorized_keys`. A wrong `IP` installs the key on a different machine than the hostname in that row.

```bash
while read IP FQDN HOST SUBNET; do
  ssh-copy-id root@${IP}
done < machines.txt
```

**Intention.** Confirm key login works, and that each address is the machine named in that row.

**What this does.** For each row, `ssh -n root@${IP} hostname` logs in as `root` and prints the hostname. `ssh -n` points standard input at `/dev/null`, so `ssh` leaves the rest of `machines.txt` for the next `read`.

**Why this way.** The printed hostname is the identity check. In row order you want `server`, then `node-0`, then `node-1`. This repository's Vagrantfile already sets those hostnames. A login that prints a different name means that address belongs to a different machine.

**If this is wrong.** A refusal means this public key is absent from that machine's `authorized_keys`, or the password login from the previous step is still refused. A connection failure means that address is unreachable from the jumpbox. One hostname, then the loop stops, means `ssh` read the rest of `machines.txt` on its standard input. `ssh -n` redirects that stdin to `/dev/null`, so the next `read` still sees the file ([ssh](https://manpages.debian.org/bookworm/openssh-client/ssh.1.en.html)).

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname
done < machines.txt
```

```text
server
node-0
node-1
```

## Hostnames

Set each short hostname from the row, and put the FQDN beside it on the machine's `127.0.1.1` hosts line. The kubelet unit does not set `--hostname-override`, and the kubelet config enables `registerNode`; therefore the worker hostname becomes the registered Node name. This must match the certificate CN (`system:node:node-0` or `system:node:node-1`) and its `system:nodes` group, or Node authorization cannot associate the caller with its Node.

[Node authorization](https://kubernetes.io/docs/reference/access-authn-authz/node/) admits a kubelet in the group `system:nodes` whose username is `system:node:<nodeName>`. `<nodeName>` must match that registered name. `ca.conf` gives the node-0 certificate the common name `system:node:node-0`, the organization `system:nodes`, and the DNS name `node-0`. The node-1 certificate uses `node-1` the same way. A subject alternative name (SAN) is a DNS name or address on a certificate. TLS compares it with the name the client dialed. Lab 04 copies the `node-0` certificate onto node-0 and the `node-1` certificate onto node-1.

**If this is wrong.** `hostname` prints a value other than `server`, `node-0`, or `node-1`. That string is the name kubelet registers, and it disagrees with `system:node:node-0` or `system:node:node-1`.

```bash
while read IP FQDN HOST SUBNET; do
    CMD="sed -i 's/^127.0.1.1.*/127.0.1.1\t${FQDN} ${HOST}/' /etc/hosts"
    ssh -n root@${IP} "$CMD"
    ssh -n root@${IP} hostnamectl set-hostname ${HOST}
    ssh -n root@${IP} systemctl restart systemd-hostnamed
done < machines.txt
```

**Intention.** Confirm each machine now reports the long name from its row.

**What this does.** `hostname --fqdn` prints the fully qualified name. [hostname](https://manpages.debian.org/bookworm/hostname/hostname.1.en.html) says that name is what the resolver returns for the short hostname, usually from the `127.0.1.1` line you just rewrote. The sample output is `server.kubernetes.local`, `node-0.kubernetes.local`, and `node-1.kubernetes.local`.

**Why this way.** The short hostname is what kubelet registers. The long name `server.kubernetes.local` is DNS.5 on the API server certificate in `ca.conf`. Lab 10 dials `https://server.kubernetes.local:6443`. You build that certificate in [lab 04](04-certificate-authority.md). This check shows you the long name before those clients use it.

**If this is wrong.** The printed name disagrees with the `FQDN` column. The `127.0.1.1` line still holds the previous hostname, so the resolver returns that old name.

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname --fqdn
done < machines.txt
```

```text
server.kubernetes.local
node-0.kubernetes.local
node-1.kubernetes.local
```

## Host Lookup Table

**Intention.** Build a hosts block that maps each cluster address to its long name and its short hostname.

**What this does.** The `echo` commands create a file named `hosts`, starting with a blank line and the comment `# Kubernetes The Hard Way`. In a hosts file, a line that starts with `#` is a comment. The loop appends one line per machine: address, FQDN, short hostname. The pod subnet stays in `machines.txt`. `cat hosts` prints the block before you install it anywhere.

**Why this way.** This lab uses the hosts file as its stand-in for DNS. One line can list several names for one address, so `server` and `server.kubernetes.local` both mean the server machine, and the same for `node-0` and `node-1`. The comment marks the block so you can find it inside `/etc/hosts` later. Check the printed lines before the next section appends them.

**If this is wrong.** A name sits next to the wrong address. Every machine that receives this file then resolves that name to the wrong place, and SSH by hostname fails or reaches the wrong machine.

```bash
echo "" > hosts
echo "# Kubernetes The Hard Way" >> hosts
```

```bash
while read IP FQDN HOST SUBNET; do
    ENTRY="${IP} ${FQDN} ${HOST}"
    echo $ENTRY >> hosts
done < machines.txt
```

```bash
cat hosts
```

```text

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1
```

## Adding `/etc/hosts` Entries To A Local Machine

**Intention.** Make the jumpbox resolve `server`, `node-0`, `node-1`, and their long names.

**What this does.** `cat hosts >> /etc/hosts` appends the block to the jumpbox hosts file. `cat /etc/hosts` prints the result. The sample keeps the lines Debian already wrote, including `127.0.0.1` for `localhost` and `127.0.1.1` for `jumpbox`, then shows your block under the comment. When `/etc/nsswitch.conf` lists `hosts: files dns`, the [Debian network reference](https://www.debian.org/doc/manuals/debian-reference/ch05.en.html) says lookup reads `/etc/hosts` and stops when the name is there, before DNS. The same page says `libnss-resolve` with `systemd-resolved`, or `libnss-myhostname`, can override that order when listed on the `hosts` line.

**Why this way.** The jumpbox is where you run `kubectl`. Lookup happens on the machine that dials. Lab 10 dials `https://server.kubernetes.local:6443`, and TLS checks that dialed name against the server certificate. [Kubernetes PKI guidance](https://kubernetes.io/docs/setup/best-practices/certificates/) recommends that the API server certificate include the hostname and any other DNS name you contact the cluster on. In `ca.conf`, DNS.5 is `server.kubernetes.local`, the long name in this hosts block. The hosts line has to send that name to the machine that presents the certificate.

The SSH check in this lab dials the short name on that same line.

**If this is wrong.** From the jumpbox, the name fails to resolve, or `server` resolves to an address other than the server row in `machines.txt`. Appending the block twice stacks a second copy in `/etc/hosts`. A dialed name fails closed when this hosts file and the certificate SAN disagree: the client connects to the address in the file, and the name check passes when the certificate lists the name in the URL.

```bash
cat hosts >> /etc/hosts
```

```bash
cat /etc/hosts
```

```text
127.0.0.1       localhost
127.0.1.1       jumpbox

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1
```

**Intention.** Prove the jumpbox reaches `server`, `node-0`, and `node-1` by the short hostname.

**What this does.** The loop logs in as `root` to each short name and prints `hostname`.

**Why this way.** This uses both pieces you just built: the key in `authorized_keys`, and the name-to-address lines on the jumpbox. The printed names should be `server`, `node-0`, and `node-1`.

**If this is wrong.** The name fails to resolve when the hosts line is missing or mistyped. A refusal means the key login from the earlier step is failing for that host. A printed hostname that disagrees with the name you dialed means the hosts line points at a different machine.

```bash
for host in server node-0 node-1
   do ssh root@${host} hostname
done
```

```text
server
node-0
node-1
```

## Adding `/etc/hosts` Entries To The Remote Machines

**Intention.** Give `server`, `node-0`, and `node-1` the same name-to-address map the jumpbox now uses.

**What this does.** For each row, `scp` copies `hosts` to `root`'s home directory on that machine, using the short hostname. The `ssh` command appends that file to the remote `/etc/hosts`. `ssh -n` again keeps the loop's input intact.

**Why this way.** `server`, `node-0`, and `node-1` resolve names on themselves when their processes dial `https://server.kubernetes.local:6443`. TLS checks that dialed name against the certificate. `server.kubernetes.local` is DNS.5 in `ca.conf`. The same lines also let each cluster machine reach the others by hostname. Compare this hosts block with `ca.conf` in [lab 04](04-certificate-authority.md) when you check the certificate names, and keep each hosts entry on the machine that presents that name.

**If this is wrong.** On a machine whose `/etc/hosts` lacks this block, the name fails to resolve. A name in a later URL fails closed when this file and the certificate SAN disagree: the client connects to the address here, and the name check passes when the certificate lists the dialed name. `scp` fails to resolve `root@${HOST}` when that short name is absent from the jumpbox hosts file. This loop depends on the previous section.

```bash
while read IP FQDN HOST SUBNET; do
  scp hosts root@${HOST}:~/
  ssh -n \
    root@${HOST} "cat hosts >> /etc/hosts"
done < machines.txt
```

From the jumpbox you can SSH to `server`, `node-0`, and `node-1` by hostname. The key in `authorized_keys` is the login, and the hosts lines are the lookup. Those same hosts lines on `server`, `node-0`, and `node-1` make the names resolve there too.

Next: [Provisioning a CA and Generating TLS Certificates](04-certificate-authority.md)
