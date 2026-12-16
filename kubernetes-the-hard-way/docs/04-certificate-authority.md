# Provisioning a CA and Generating TLS Certificates

*Lab steps are from [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower; the repository [LICENSE](../LICENSE) file is the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and [README.md](../README.md) and [COPYRIGHT.md](../COPYRIGHT.md) name [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The notes under each step were added to explain the intention, the mechanism, and how to use that knowledge when troubleshooting.*

This lab establishes the trust and identity layer before any Kubernetes process starts. A certificate authority (CA) is the signing key and certificate that let components recognize certificates issued for this lab. The API server's certificate serves HTTPS and is also its client identity when it calls a kubelet; the other component certificates identify callers to the API server. A certificate's subject supplies the client username and groups, while its subject alternative names (SANs) are checked against the DNS name or IP a TLS client dials.

The handoff is deliberate: worker nodes receive the CA certificate and their own kubelet key pair; `server` receives the CA, API-server pair, and service-account signing pair; lab 05 embeds client certificates in kubeconfigs. A missing trust anchor breaks certificate verification; a mismatched SAN breaks name verification. Private keys are credentials and should be treated as such.

## Certificate Authority

Read `ca.conf` as the identity map for the cluster. The default `[req]` section creates the CA certificate; each named component section supplies a subject (CN and sometimes O) and requested extensions. Kubernetes later interprets a client certificate's CN as its username and O values as groups. SANs serve a different purpose: they let TLS verify the address a client actually dials.

```bash
cat ca.conf
```

CN is the common name in the certificate subject. O is the organization. [Kubernetes authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) uses the subject's common name as the username and the organization fields as groups. The [Kubernetes 1.32 page](https://raw.githubusercontent.com/kubernetes/website/release-1.32/content/en/docs/reference/access-authn-authz/authentication.md) says the same. The API server accepts a client certificate when it is signed by a CA in `--client-ca-file`. An organizational unit (OU) is the OU attribute in a distinguished name; none of the eight sections set one. Extended key usage (EKU) is the `extendedKeyUsage` extension. The [OpenSSL extension manual](https://docs.openssl.org/3.0/man5/x509v3_config/) lists `clientAuth` as SSL/TLS WWW client authentication and `serverAuth` as SSL/TLS WWW server authentication, and says OpenSSL assumes those values for TLS clients and servers generally. A SAN is a DNS name or IP address in the `subjectAltName` extension. A certificate signing request (CSR) is the PKCS#10 request OpenSSL writes. The CA signs that request and produces the certificate. On each component section, `req_extensions` places the EKU, and any SANs, onto the CSR.

`admin` and `service-accounts` both set `req_extensions` to `default_req_extensions`. That shared block sets `extendedKeyUsage = clientAuth` and the comment text `Admin Client Certificate`. `subjectAltName` is absent from that block, so both SAN cells below are empty. `admin` sets CN `admin` and O `system:masters`. `service-accounts` sets CN `service-accounts` and leaves O unset.

| Name | Role | CN | O | EKU | SANs |
| --- | --- | --- | --- | --- | --- |
| admin | kubectl client | admin | system:masters | clientAuth | none |
| node-0 | kubelet on node-0 | system:node:node-0 | system:nodes | clientAuth, serverAuth | DNS `node-0`, IP `127.0.0.1` |
| node-1 | kubelet on node-1 | system:node:node-1 | system:nodes | clientAuth, serverAuth | DNS `node-1`, IP `127.0.0.1` |
| kube-proxy | kube-proxy client | system:kube-proxy | system:node-proxier | clientAuth, serverAuth | DNS `kube-proxy`, IP `127.0.0.1` |
| kube-scheduler | kube-scheduler client | system:kube-scheduler | system:system:kube-scheduler | clientAuth, serverAuth | DNS `kube-scheduler`, IP `127.0.0.1` |
| kube-controller-manager | kube-controller-manager client | system:kube-controller-manager | system:kube-controller-manager | clientAuth, serverAuth | DNS `kube-controller-manager`, IP `127.0.0.1` |
| kube-api-server | API server serving certificate and kubelet client | kubernetes | none | clientAuth, serverAuth | DNS `kubernetes`, `kubernetes.default`, `kubernetes.default.svc`, `kubernetes.default.svc.cluster`, `kubernetes.svc.cluster.local`, `server.kubernetes.local`, `api-server.kubernetes.local`; IP `127.0.0.1`, `10.32.0.1` |
| service-accounts | service-account token signing key | service-accounts | none | clientAuth | none |

`admin` is the client certificate for kubectl. The next lab embeds `admin.crt` and `admin.key` in `admin.kubeconfig`. The username is the CN `admin`. The group is `system:masters`. The [certificates guide](https://kubernetes.io/docs/setup/best-practices/certificates/) describes `system:masters` as a break-glass super user group that can bypass the authorization layer of Kubernetes, such as RBAC.

`node-0` and `node-1` are the kubelet certificates. [Node authorization](https://kubernetes.io/docs/reference/access-authn-authz/node/) admits a kubelet that presents username `system:node:<nodeName>` and group `system:nodes`. `kube-apiserver.service` runs with `--authorization-mode=Node,RBAC` and enables the `NodeRestriction` admission plugin. The same certificate includes `serverAuth` and a SAN for that node name. The kubelet serves that certificate, and the next lab also embeds it in the kubelet kubeconfig so the kubelet can present it as a client. The node name in the CN has to be the name the kubelet registers. In this lab those hostnames are `node-0` and `node-1`.

`kube-proxy`, `kube-scheduler`, and `kube-controller-manager` are the client certificates for those processes. The next lab embeds each pair in a kubeconfig, and the units load that kubeconfig. `ca.conf` requests `clientAuth`, `serverAuth`, and the SAN in the table on each of those sections. The scheduler organization in the file is `system:system:kube-scheduler`. The API server records each CN as the username and each O as the group, including that scheduler value. These three units present the certificate on the kubeconfig client path. The hostname check applies to the certificate the caller dials, which for these processes is `kube-api-server`.

There is an intentional configuration mismatch to notice rather than silently repair. `ca.conf` gives the API server an IP SAN of `10.32.0.1` and DNS.4 `kubernetes.svc.cluster.local` (without `.default`). But the v1.32.3 API-server unit leaves `--service-cluster-ip-range` unset. Its default is `10.0.0.0/24`, so the `kubernetes` Service is `10.0.0.1`; a client validating that Service IP against this certificate will not find a matching IP SAN. The controller-manager unit's `--service-cluster-ip-range=10.32.0.0/24` does not change the API server's Service allocation. In v1.32.3 it is node-IPAM input, and that unit leaves `--allocate-node-cidrs` unset (default false), so it does not allocate Node Pod CIDRs either.

The [kubeadm implementation notes](https://raw.githubusercontent.com/kubernetes/website/release-1.32/content/en/docs/reference/setup-tools/kubeadm/implementation-details.md) describe the usual serving-certificate names, including `kubernetes.default.svc.cluster.local`. This lab's SAN list instead has `kubernetes.svc.cluster.local`. Thus the normal `kubernetes.default.svc.cluster.local` name also does not match. The commands below are preserved as the upstream lab specifies them; remember this when tracing in-cluster API access.

`service-accounts` is the key pair used to sign service-account tokens. The CN is `service-accounts`, and the section leaves O unset. The comment in `ca.conf` says the controller manager uses this key pair to generate and sign those tokens. kube-apiserver verifies the tokens with `--service-account-key-file` set to `service-accounts.crt`, signs them with `--service-account-signing-key-file` set to `service-accounts.key`, and sets `--service-account-issuer=https://server.kubernetes.local:6443`. kube-controller-manager signs with `--service-account-private-key-file` set to `service-accounts.key`. Clients see the `kube-api-server` certificate on the API port. The distribution section quotes the paths those flags use after lab 08 moves the files.

**Intention.** Create the CA private key and the self-signed CA certificate that signs every other certificate in this lab.

**What this does.** [`openssl genrsa`](https://docs.openssl.org/3.0/man1/openssl-genrsa/) writes `ca.key`, a 4096-bit RSA private key. The command passes no cipher option. The manual says that with none of the cipher options, no encryption is used.

[`openssl req -x509`](https://docs.openssl.org/3.0/man1/openssl-req/) writes `ca.crt`. The manual says `-x509` outputs a certificate, and that with no `-in` file it implies `-new`. This command also passes `-new` and `-key ca.key`, so it signs with the key `genrsa` wrote. The `[req]` section includes `CN = CA`. The command signs that subject with `ca.key`, which makes `ca.crt` the self-signed CA. `-noenc` means that if the command creates a private key, it leaves that key unencrypted. This invocation already passes `-key`, and `genrsa` wrote that key with no cipher, so `ca.key` is unencrypted. `-sha512` is the digest on that signature. `-days 3653` is the certificate lifetime. `-config ca.conf` selects the `[req]` section: `CN = CA`, `basicConstraints = CA:TRUE`, and `keyUsage = cRLSign, keyCertSign`.

**Why this way.** `ca.crt` is the trust anchor later processes load when they verify a certificate this CA signs. `ca.key` is the credential that produces those signatures.

**If this is wrong.** A TLS client that does not trust this `ca.crt` fails certificate verification. The [kubeadm troubleshooting guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm/) shows that outcome as `x509: certificate signed by unknown authority`. A copy of `ca.key` can sign new certificates that every component trusting `ca.crt` will accept, so you keep that file with the control-plane host.

Generate the CA configuration file, certificate, and private key:

```bash
{
  openssl genrsa -out ca.key 4096
  openssl req -x509 -new -sha512 -noenc \
    -key ca.key -days 3653 \
    -config ca.conf \
    -out ca.crt
}
```

Results:

```txt
ca.crt ca.key
```

## Create Client and Server Certificates

**Intention.** For each of the eight names, create a private key, a CSR that carries that section's extensions, and a certificate signed by `ca.crt`.

**What this does.** The `certs` array is the eight identities. The loop runs three commands for each name.

`openssl genrsa -out "${i}.key" 4096` writes that identity's 4096-bit RSA key. The command passes no cipher option, so the key file is unencrypted.

`openssl req -new -key "${i}.key" -sha256 -config ca.conf -section ${i} -out "${i}.csr"` writes the CSR. `-new` with `-key` signs the request with that identity's private key. `-sha256` is the digest for that signature. `-section` selects the matching block in `ca.conf`. `prompt = no` takes the CN and O from the file. `req_extensions` adds that block's extensions to the request: the EKU, and the SAN when the section sets one.

`openssl x509 -req -days 3653 -in "${i}.csr" -copy_extensions copyall -sha256 -CA ca.crt -CAkey ca.key -CAcreateserial -out "${i}.crt"` signs the CSR. The [`openssl x509` manual](https://docs.openssl.org/3.0/man1/openssl-x509/) says `-req` means the input is a PKCS#10 certificate request, and that extensions in the request are not copied by default. `-copy_extensions copyall` copies those extensions onto the certificate. The same page says `copy` and `copyall` both copy extensions onto a certificate. That copy places the SAN and the EKU from `ca.conf` on `*.crt`. `-CA ca.crt` sets the issuer to the subject of `ca.crt` and signs with the CA key. `-CAkey ca.key` must match the public key in `ca.crt`. `-CAcreateserial` creates `ca.srl` when the serial file is missing. `-days 3653` is the lifetime. `-sha256` is the digest on the CA signature.

**Why this way.** The SAN and the EKU reach `*.crt` because they sit in `req_extensions` and `-copy_extensions copyall` copies them. The [Kubernetes authentication guide](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) says a client certificate must include extended key usage for client authentication (`ClientAuth`), and that the API server reads the common name as the username and the organization as the group. A client compares the dialed name with the serving certificate's SAN list. This lab signs a separate `service-accounts` pair so `kube-apiserver.service` can set `--service-account-key-file` to `service-accounts.crt`. The same guide says that if that flag is unset, the API server uses `--tls-private-key-file`.

**If this is wrong.** When `-copy_extensions` is absent, the x509 manual says the request extensions are ignored. The signed certificate then lacks the SAN and EKU that `ca.conf` put on the CSR. A dialed name that is absent from the API server SAN list fails hostname verification. The [kubeadm troubleshooting guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm/) shows that name-check failure as `x509: certificate is valid for IP-foo not IP-bar`. A subject that differs from the CN and O in `ca.conf` is still a certificate this CA can sign, and the API server records the username and groups that are actually in that subject. The names this lab dials are on the `kube-api-server` SAN list: worker and control-plane kubeconfigs use `https://server.kubernetes.local:6443`, and `admin.kubeconfig` uses `https://127.0.0.1:6443`.

Generate the certificates and private keys:

```bash
certs=(
  "admin" "node-0" "node-1"
  "kube-proxy" "kube-scheduler"
  "kube-controller-manager"
  "kube-api-server"
  "service-accounts"
)
```

```bash
for i in ${certs[*]}; do
  openssl genrsa -out "${i}.key" 4096

  openssl req -new -key "${i}.key" -sha256 \
    -config "ca.conf" -section ${i} \
    -out "${i}.csr"

  openssl x509 -req -days 3653 -in "${i}.csr" \
    -copy_extensions copyall \
    -sha256 -CA "ca.crt" \
    -CAkey "ca.key" \
    -CAcreateserial \
    -out "${i}.crt"
done
```

**Intention.** Confirm that each name produced a private key, a CSR, and a signed certificate before you copy anything.

**What this does.** `ls -1 *.crt *.key *.csr` prints the certificate, key, and CSR files, one per line. Look for `ca.crt`, `ca.key`, and a `.crt`, `.key`, and `.csr` for every name in `certs`. `-CAcreateserial` also writes the serial file `ca.srl` in the same directory.

**Why this way.** Every component file should be on disk before the `scp` commands. Each of the eight names needs a `.crt`.

**If this is wrong.** An `scp` of a missing certificate fails, and the process that should present that identity finds no certificate at the path its unit loads.

```bash
ls -1 *.crt *.key *.csr
```

## Distribute the Client and Server Certificates

You copy each certificate to the machine and path where its process will load it. The private keys are credentials. `ca.key` can sign any certificate the holders of `ca.crt` will trust. Each component `*.key` is the credential that process presents.

**Intention.** Install the CA certificate and the kubelet certificate pair on `node-0` and `node-1`.

**What this does.** For each worker the loop creates `/var/lib/kubelet/`, copies `ca.crt` to that directory, and copies `${host}.crt` and `${host}.key` to `/var/lib/kubelet/kubelet.crt` and `/var/lib/kubelet/kubelet.key`. `node-0` receives the `node-0` pair. `node-1` receives the `node-1` pair. The files in this copy are `ca.crt`, `kubelet.crt`, and `kubelet.key`.

**Why this way.** `kubelet.service` starts kubelet with `--config=/var/lib/kubelet/kubelet-config.yaml` and `--kubeconfig=/var/lib/kubelet/kubeconfig`. The kubelet config sets `tlsCertFile` to `/var/lib/kubelet/kubelet.crt`, `tlsPrivateKeyFile` to `/var/lib/kubelet/kubelet.key`, and `clientCAFile` to `/var/lib/kubelet/ca.crt`. It also sets `enableServer: true` and `port: 10250`, so the kubelet presents `kubelet.crt` on that port and trusts client certificates signed by this CA. The API server calls the kubelet with `--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt` and checks the certificate the kubelet presents with `--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt`. The next lab embeds the same node certificate in `${host}.kubeconfig` and copies it to `/var/lib/kubelet/kubeconfig`. Lab 09 starts `kubelet.service` with those paths. The kubelet SAN on each node is the node DNS name and `127.0.0.1`.

**If this is wrong.** The kubelet presents the file named by `tlsCertFile`. The API server trusts the signer named by `--kubelet-certificate-authority`. A dialed address other than that node's DNS SAN or `127.0.0.1` fails hostname verification. The [kubeadm troubleshooting guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm/) shows that class of failure as `x509: certificate is valid for IP-foo not IP-bar`.

Copy the appropriate certificates and private keys to the `node-0` and `node-1` machines:

```bash
for host in node-0 node-1; do
  ssh root@${host} mkdir /var/lib/kubelet/

  scp ca.crt root@${host}:/var/lib/kubelet/

  scp ${host}.crt \
    root@${host}:/var/lib/kubelet/kubelet.crt

  scp ${host}.key \
    root@${host}:/var/lib/kubelet/kubelet.key
done
```

**Intention.** Install the CA, the API server certificate, and the service-account key pair on `server`, where kube-apiserver and kube-controller-manager load them.

**What this does.** `scp` puts six files in `root`'s home directory on `server`: `ca.key`, `ca.crt`, `kube-api-server.key`, `kube-api-server.crt`, `service-accounts.key`, and `service-accounts.crt`. Lab 08 moves that set to `/var/lib/kubernetes/`. Lab 07 copies `ca.crt`, `kube-api-server.key`, and `kube-api-server.crt` into `/etc/etcd/`. `etcd.service` does not reference those files. Its client URL is `http://127.0.0.1:2379`.

**Why this way.** After that move, `kube-apiserver.service` loads them with these flags:

- `--tls-cert-file=/var/lib/kubernetes/kube-api-server.crt`
- `--tls-private-key-file=/var/lib/kubernetes/kube-api-server.key`
- `--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt`
- `--kubelet-client-key=/var/lib/kubernetes/kube-api-server.key`
- `--client-ca-file=/var/lib/kubernetes/ca.crt`
- `--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt`
- `--service-account-key-file=/var/lib/kubernetes/service-accounts.crt`
- `--service-account-signing-key-file=/var/lib/kubernetes/service-accounts.key`
- `--service-account-issuer=https://server.kubernetes.local:6443`

`--tls-cert-file` and `--tls-private-key-file` are the serving certificate clients see on the API port. `--kubelet-client-certificate` and `--kubelet-client-key` are the same pair, presented when the API server calls a kubelet. The [certificates guide](https://kubernetes.io/docs/setup/best-practices/certificates/) describes that shared use. The EKU on `kube-api-server` includes `clientAuth` and `serverAuth`, and the section's `nsCertType` lists `client, server`. The subject leaves O unset. Lab 08 binds the user `kubernetes`, the CN of this certificate, to the `system:kube-apiserver-to-kubelet` ClusterRole, which authorizes those kubelet calls.

`--service-account-signing-key-file` and `--service-account-key-file` are the service-account pair. The [authentication guide](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) says `--service-account-signing-key-file` is the current private key of the service account token issuer, and `--service-account-key-file` is a PEM file of public or private keys used to verify service-account tokens. The same guide says `--service-account-issuer` is the identifier the issuer puts in the `iss` claim of each token. This unit sets that issuer to `https://server.kubernetes.local:6443`. Service-account tokens are signed JWTs. The [Kubernetes 1.32 authentication page](https://raw.githubusercontent.com/kubernetes/website/release-1.32/content/en/docs/reference/access-authn-authz/authentication.md) describes `--service-account-key-file` the same way, and says that if the flag is unspecified the API server uses `--tls-private-key-file`. This unit sets the flag, so verification uses `service-accounts.crt`.

`kube-controller-manager.service` points `--service-account-private-key-file=/var/lib/kubernetes/service-accounts.key`. The [kubeadm implementation notes](https://kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/) describe `sa.key` as the private key for signing service-account tokens and set `--service-account-private-key-file` to that key. The comment in `ca.conf` gives the controller manager that same role. The [Kubernetes 1.32 notes](https://raw.githubusercontent.com/kubernetes/website/release-1.32/content/en/docs/reference/setup-tools/kubeadm/implementation-details.md) say the same. The unit also passes `--cluster-signing-cert-file=/var/lib/kubernetes/ca.crt` and `--cluster-signing-key-file=/var/lib/kubernetes/ca.key`. The [kubeadm certificate management page](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/) says the built-in signer is part of kube-controller-manager and is activated with those two flags. The [Kubernetes 1.32 page](https://raw.githubusercontent.com/kubernetes/website/release-1.32/content/en/docs/tasks/administer-cluster/kubeadm/kubeadm-certs.md) says the same. The same unit passes `--root-ca-file=/var/lib/kubernetes/ca.crt`. The certificates guide lists that flag on kube-controller-manager for the cluster CA. The controller manager's own client certificate arrives later, inside `kube-controller-manager.kubeconfig`.

The scheduler unit loads `--config=/etc/kubernetes/config/kube-scheduler.yaml`. That file sets `clientConnection.kubeconfig` to `/var/lib/kubernetes/kube-scheduler.kubeconfig`. kube-proxy loads `--config=/var/lib/kube-proxy/kube-proxy-config.yaml`, which sets its kubeconfig to `/var/lib/kube-proxy/kubeconfig`.

**If this is wrong.** A client whose CA bundle is some other certificate fails verification with the unknown-authority outcome above. Lab 08's check `curl --cacert ca.crt https://server.kubernetes.local:6443/version` trusts this CA and dials a DNS name that is on the serving certificate. A file swap between the serving pair and the service-accounts pair breaks the two jobs those flags name: clients verify the certificate at `--tls-cert-file` against the dialed name, and the API server verifies service-account tokens with the key at `--service-account-key-file`. `ca.key` on the server is the signer credential. Keep it as restricted as the rest of the control-plane keys.

Copy the appropriate certificates and private keys to the `server` machine:

```bash
scp \
  ca.key ca.crt \
  kube-api-server.key kube-api-server.crt \
  service-accounts.key service-accounts.crt \
  root@server:~/
```

> The `kube-proxy`, `kube-controller-manager`, `kube-scheduler`, and `kubelet` client certificates will be used to generate client authentication configuration files in the next lab.

That next lab embeds `ca.crt` plus each client certificate and key into a kubeconfig, then copies them:

- `node-0.kubeconfig` and `node-1.kubeconfig` go to `/var/lib/kubelet/kubeconfig` on that node. The kubelet user inside the file is `system:node:node-0` or `system:node:node-1`.
- `kube-proxy.kubeconfig` goes to `/var/lib/kube-proxy/kubeconfig` on both workers. The user is `system:kube-proxy`.
- `kube-controller-manager.kubeconfig` and `kube-scheduler.kubeconfig` go to the server, and lab 08 moves them to `/var/lib/kubernetes/`. The controller-manager unit passes `--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig`.
- `admin.kubeconfig` goes to the server home directory. Lab 08 passes it as `kubectl --kubeconfig admin.kubeconfig`. Its server URL is `https://127.0.0.1:6443`, which is an IP SAN on `kube-api-server`.

Lab 09 starts kubelet and kube-proxy on the workers with the unit files that point at those kubeconfigs and at the kubelet certificate paths from this lab.

Next: [Generating Kubernetes Configuration Files for Authentication](05-kubernetes-configuration-files.md)
