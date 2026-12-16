# Cleaning Up

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This copy's [LICENSE](../LICENSE) file is Apache 2.0, and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

The cluster's state and credentials are distributed across the four machine disks. `server` holds etcd's `/var/lib/etcd`, the CA and API-server private keys, and the encryption config; the workers hold kubelet credentials; the jumpbox holds the generated keys, certificates, and kubeconfigs. Deleting the VMs removes those local copies, including the cluster state. If any machine or working directory will be reused instead of deleted, cleanup is not complete merely because the VMs were stopped.

Before removing them, decide whether you need to preserve diagnostic evidence or recoverable state. This lab's one-member etcd data directory is the only copy of API objects, and loss of the encryption key leaves encrypted Secret values unreadable from an etcd backup alone.

In this lab you will delete the compute resources created during this tutorial.

## Compute Instances

The cleanup target is every machine created for the exercise, including the jumpbox. The disks contain both sensitive credentials and the only etcd member's state: `/var/lib/etcd`, `/var/lib/kubernetes/encryption-config.yaml`, private keys, and kubeconfigs. The workers also retain kubelet keys and config. Remove the machines only when you intend to discard that state; if you need to investigate a failure, capture the relevant status, logs, routes, or data before deleting the disks.

Lab 04 writes `ca.key` and the issued private keys in `/root/kubernetes-the-hard-way`. `ca.key` is the signing key for the certificates. That lab copies `ca.key` to `server`. Lab 05's `admin.kubeconfig` embeds `admin.key` with `--embed-certs=true`. Lab 10's `~/.kube/config` on the jumpbox names the user `admin` and stores the paths `admin.crt` and `admin.key`.

`configs/encryption-config.yaml` lists the resource `secrets` and puts the `aescbc` provider first, with the key named `key1`. Lab 06 sets that key's `secret` to the base64 encoding of 32 random bytes. `aescbc` is AES-CBC with PKCS#7 padding. The `secret` under `key1` is what decrypts those Secrets.

[Kubernetes encryption at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) uses the first provider to encrypt resources written into storage. On a read, each provider that matches the stored data is tried in order to decrypt it. In this file the first provider is `aescbc`, so a Secret is encrypted when the API server writes it to etcd. The `identity` provider is second, so a Secret that was stored as plaintext can still be read.

If every copy of `key1` is gone, Secrets written with it stay ciphertext, so a backup of `/var/lib/etcd` leaves those Secrets as ciphertext. A copy of `encryption-config.yaml` together with that etcd data reveals the Secrets, because the key material is in the file on the control plane host. Remove the machines and the jumpbox working directory so those credentials, `encryption-config.yaml`, and `/var/lib/etcd` go away with the disks. In an incident, protect `ca.key`, the issued private keys, the admin kubeconfigs, `encryption-config.yaml`, and `/var/lib/etcd`.

If you retain a jumpbox or server disk, its secrets and state remain on disk. In particular, keep the encryption config protected with etcd data if you need that data to remain readable; deleting either one independently can make recovery impossible.

Before you delete the machines, record the checks the earlier labs already use. On `server`, lab 08 reads control-plane logs with `journalctl -u kube-apiserver`, and lab 07 lists etcd members with `etcdctl member list`. From the jumpbox, lab 10 lists the nodes with `kubectl get nodes`. Lab 11 prints `ip route` on `server`, `node-0`, and `node-1`. Deleting the machines removes the only copy of those logs and of `/var/lib/etcd` in this lab.

Previous versions of this guide made use of GCP resources for various aspects of compute and networking. The current version is agnostic, and all configuration is performed on the `jumpbox`, `server`, or nodes.

Clean up is as simple as deleting all virtual machines you created for this exercise.

## This repository's machines

This local repository creates the four machines with the [Vagrantfile](../../Vagrantfile) at the repository root. That file defines `jumpbox` at `192.168.56.10`, `server` at `192.168.56.11`, `node-0` at `192.168.56.12`, and `node-1` at `192.168.56.13`. VirtualBox names them `kthw-jumpbox`, `kthw-server`, `kthw-node-0`, and `kthw-node-1`. The cleanup above is deleting the virtual machines you created for the exercise, which are these four.

Next: [Start Over](../README.md)
