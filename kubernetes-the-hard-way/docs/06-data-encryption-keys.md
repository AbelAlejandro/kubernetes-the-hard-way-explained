# Generating the Data Encryption Config and Key

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower. This copy's [LICENSE](../LICENSE) file is Apache 2.0, and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) also name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

## Where this fits

The API server is the boundary between Kubernetes objects and etcd's stored bytes. For a resource named in an EncryptionConfiguration, kube-apiserver encrypts on the way into etcd and decrypts on the way back out; etcd itself does not perform that encryption. A Secret is the object this lab protects.

You create the config on the jumpbox, copy it to `server`, and lab 08 installs the path named by `--encryption-provider-config`. The smoke test later inspects etcd directly for `k8s:enc:aescbc:v1:key1`; an API read alone would show decrypted Secret data and would not prove the stored representation. See [Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/).

## The Encryption Key

Generate 32 random bytes, base64-encode them for the YAML field, and keep the result in `ENCRYPTION_KEY` for the rendering step.

Standard base64 of those 32 bytes is 44 characters, including the padding character. Command substitution removes trailing newlines, so the stored length stays 44 characters when the only extra character is a trailing newline. GNU `base64` wraps at 76 characters by default. macOS `base64` leaves the stream unbroken by default (`-b` defaults to 0). This command sets no wrap width. With those defaults, `ENCRYPTION_KEY` holds 44 characters. A wrap width below 44 leaves line breaks inside the variable, and the length is then greater than 44.

[Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#generate-key-no-kms) describes this same pipeline: "Generate a 32-byte random key and base64 encode it." The provider in the template is `aescbc`. The provider table lists `aescbc` as "AES-CBC with PKCS#7 padding" and the key length as "16, 24, or 32-byte". This command uses the 32-byte length.

The key is base64-encoded because that is the representation the EncryptionConfiguration accepts. This lab generates it on the jumpbox and copies the rendered file to its single API server. If rendering produces an empty `secret`, stop before copying: an unset or empty `ENCRYPTION_KEY` leaves the template without usable key material. Treat the key as confidential; without the matching key and provider configuration, the API server cannot decrypt the stored Secret.

In a multi-control-plane deployment, every API server needs a consistent configuration and access to the key. This lab has only one API server; it does not teach a key rotation.

```bash
export ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
```

## The Encryption Config File

From the repository root on the jumpbox, render `configs/encryption-config.yaml` into `encryption-config.yaml`. `envsubst` replaces `${ENCRYPTION_KEY}` with the value generated above. The template is:

```yaml
kind: EncryptionConfiguration
apiVersion: apiserver.config.k8s.io/v1
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: ${ENCRYPTION_KEY}
      - identity: {}
```

This file names `secrets` as the resource to protect. Providers are ordered: the first provider (`aescbc`) and its first key (`key1`) encrypt new writes; `identity` is second so the API server can still read plaintext values. The stored data is protected from an etcd-only disclosure, not from someone who can read the encryption config on the control-plane host.

The smoke test checks the raw etcd value for `k8s:enc:aescbc:v1:key1`. If that prefix is absent, inspect the rendered key, the provider order, and whether kube-apiserver loaded the file at `--encryption-provider-config`. An API read tests that decryption still works; a raw etcd read tests how the value was stored.

```bash
envsubst < configs/encryption-config.yaml \
  > encryption-config.yaml
```

**Intention.** Copy `encryption-config.yaml` to the controller that will run kube-apiserver, so the process can load the providers and the key.

**What this does.** `scp` copies the rendered file to root's home directory on `server`. [Bootstrapping the Kubernetes Control Plane](08-bootstrapping-kubernetes-controllers.md) then moves `encryption-config.yaml` to `/var/lib/kubernetes/`. The unit `kube-apiserver.service` sets `--encryption-provider-config=/var/lib/kubernetes/encryption-config.yaml`, which is the path kube-apiserver reads when it decides how to encrypt data before the etcd write.

**Why this way.** This tutorial has one API server, on `server`, so this lab copies the file to that one host. `scp` copies the file over SSH. Kubernetes says: "At a minimum, use encryption in transit - for example, secure shell (SSH)."

For a control plane with two or more nodes, Kubernetes says: "Make sure that you use the same encryption configuration on each control plane host." This rendered file contains key material in the `secret` field. Kubernetes says: "The encryption configuration file may contain keys that can decrypt content in etcd. If the configuration file contains any key material, you must properly restrict permissions on all your control plane hosts so only the user who runs the kube-apiserver can read this configuration."

**If this is wrong.** The smoke-test hexdump shows the prefix `k8s:enc:aescbc:v1:key1` when `aescbc` encrypted the Secret with `key1`. Plain text in that etcd value is what the docs describe when `--encryption-provider-config` is absent: "By default, the API server stores plain-text representations of resources into etcd, with no at-rest encryption." The `identity`-first example says the identity mechanism "stores resources as plain text."

This copy has to arrive on `server`. Lab 08 moves `encryption-config.yaml` from that host into `/var/lib/kubernetes/encryption-config.yaml`, the path the unit flag names. A file left on the jumpbox stays outside that path.

```bash
scp encryption-config.yaml root@server:~/
```

Next: [Bootstrapping the etcd Cluster](07-bootstrapping-etcd.md)
