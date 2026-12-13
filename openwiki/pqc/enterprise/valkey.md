---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration for Valkey (Self-Managed / Open-Source)"
description: "Self-managed Valkey 8.x and 9.x (standalone, Sentinel HA, and Valkey Cluster) running on Linux VMs, bare metal, or Kubernetes (StatefulSet / Valkey Operator), plus all Valkey clients (valkey-glide, valkey-py."
tags: [pqc, security, cryptography, sop, valkey, tls-1.3, openssl-3.5, ml-kem, mtls, cache]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration for Valkey (Self-Managed / Open-Source)

> **SOP ID:** `SOP-PQC-VALKEY-001`  
> **Parent Standard:** [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Applies To:** Self-managed **Valkey 8.x and 9.x** (standalone, Sentinel HA, and Valkey Cluster) running on Linux VMs, bare metal, or Kubernetes (`StatefulSet` / Valkey Operator), plus all Valkey clients (`valkey-glide`, `valkey-py`, `valkey-go`, `go-redis`, `lettuce`, `jedis`, `valkey-cli`). *(For managed cloud Valkey/Redis services, see [SOP: GCP Cloud Memorystore](../gcp/memorystore.md) and [SOP: Azure Managed Redis](../azure/managed-redis.md).)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Unlike managed cloud caches, **self-managed Valkey puts 100% of the cryptographic stack under customer control**—which is a major advantage for PQC: you can achieve full **end-to-end hybrid `ML-KEM` compliance today** without waiting on a PaaS vendor roadmap.

### Shared Responsibility Boundary (Self-Managed Linux / Kubernetes)

| Cryptographic Layer | Infrastructure / Platform Team | Valkey Owner / SRE | Application Team |
| :--- | :--- | :--- | :--- |
| **TLS Crypto Library (`OpenSSL 3.5+` / `s2n-tls`)** | Supplies hardened base OS / container images built with **OpenSSL 3.5+ LTS** (native NIST FIPS 203 `ML-KEM` & FIPS 204 `ML-DSA`). | Compiles/deploys Valkey 8.x/9.x linked against `libssl.so.3` ($\ge$ 3.5.0) or `s2n-tls`; validates `X25519MLKEM768` handshake. | Ships updated Valkey client libraries (`valkey-glide`, `valkey-py`, `valkey-go`, `lettuce`) on PQC-capable runtimes. |
| **Client-to-Valkey & Inter-Node TLS** | Provides private VPC/Kubernetes CNI network policies (`NetworkPolicy`) & MTU consistency. | Configures `port 0`, `tls-port 6379`, `tls-protocols "TLSv1.3"`, `tls-replication yes`, `tls-cluster yes`, and `tls-auth-clients yes`. | Uses persistent TLS connection pools, verifies server CA/hostname (`PQC-T2`), and presents client mTLS certs. |
| **Data at Rest (RDB / AOF / Swap)** | Provides LUKS2 (`aes-xts-plain64` 512-bit = AES-256-XTS) or KMS-encrypted Kubernetes CSI PVCs; disables OS swap. | Disables persistence (`save ""`, `appendonly no`) for ephemeral caches, or writes RDB/AOF exclusively to AES-256 encrypted volumes. | Encrypts Tier-0 PII/PHI values at the application layer (AES-256-GCM) before `SET` if cached in Valkey. |
| **PKI, Certificates & ACLs** | Operates automated internal CA (`cert-manager` / HashiCorp Vault PKI / SPIRE) issuing $\le$ 90-day leaf certs. | Automates zero-downtime cert reload (`CONFIG SET tls-cert-file ...`), disables `default` user, enforces Valkey ACLs. | Automates client mTLS certificate reload without dropping pooled connections. |

### December 2026 Valkey Ecosystem PQC Readiness Snapshot

* **Valkey Server (8.0 / 8.1 / 9.0):** Valkey dynamically links to OpenSSL (`BUILD_TLS=yes` / `USE_OPENSSL`). When compiled or run on a container/host with **OpenSSL 3.5+ LTS**, Valkey **immediately negotiates NIST hybrid `X25519MLKEM768` over TLS 1.3** for client links, primary–replica streams (`tls-replication yes`), and cluster gossip/bus traffic (`tls-cluster yes`). Valkey 9 also introduces enhanced certificate flexibility (alternate/fallback certificate configurations) that streamlines future dual classical + `ML-DSA` certificate rollouts.
* **Client Driver PQC Readiness:**
  * **Valkey GLIDE (`valkey-glide` for Python, Java, Node.js, Go):** Backed by a shared Rust core using `rustls` / `aws-lc-rs`, which supports **hybrid `X25519MLKEM768` over TLS 1.3 natively**.
  * **`valkey-go` / `go-redis` (Go 1.24+):** Go 1.24+ enables `X25519MLKEM768` **by default** in `crypto/tls` for all TLS 1.3 connections.
  * **`valkey-py` (Python 3.12+ / 3.13+):** Uses Python's `ssl` module; automatically negotiates `X25519MLKEM768` when built against **OpenSSL 3.5+**.
  * **Lettuce (Java):** Supports TLS 1.3 via **JDK 24+** JSSE (native `ML-KEM`) or Netty `netty-tcnative-boringssl-static` / OpenSSL 3.5+.
* **At-Rest Caveat:** Valkey does **not** natively encrypt RDB snapshots or AOF logs in application code. Compliance with `PQC-R1` and `PQC-R3` strictly relies on **LUKS2 AES-256-XTS** / KMS-encrypted CSI volumes (or disabling persistence entirely for stateless caches).

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Valkey Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | `port 0`, `tls-port 6379`, `tls-protocols "TLSv1.3"`, OpenSSL 3.5+ negotiating `X25519MLKEM768` (or `SecP256r1MLKEM768`). | `port 0`, `tls-protocols "TLSv1.3"` with classical `X25519`/`P-256` inside isolated VPC/K8s mesh while upgrading container base to OpenSSL 3.5+. | Plaintext `port 6379` open, `tls-protocols` permitting `TLSv1.2` or older, or TLS disabled. |
| **PQC-T2** | **Certificate Verification** | Clients enforce CA + hostname verification (`verify_mode=CERT_REQUIRED`, `check_hostname=True`); server enforces `tls-auth-clients yes`. | Same as Compliant (no transitional bypass allowed). | `ssl_cert_reqs=None`, `InsecureSkipVerify: true`, `tls-auth-clients no` on multi-tenant networks, or self-signed unpinned certs. |
| **PQC-T3** | **Client Drivers** | `valkey-glide`, `valkey-go` (Go 1.24+), `valkey-py` (OpenSSL 3.5+), or `lettuce` (JDK 24+/OpenSSL 3.5+) negotiating hybrid `ML-KEM`. | Current Valkey/Redis clients enforcing TLS 1.3 + strict cert validation on OpenSSL 3.0–3.4 / JDK 21 awaiting runtime upgrade. | EOL `redis-py` < 4.x, `jedis` < 4.x, legacy PHP/Ruby clients incapable of TLS 1.3, or unencrypted `redis-cli`. |
| **PQC-T4** | **Replication, Cluster Bus & Sentinel** | `tls-replication yes`, `tls-cluster yes`, and Sentinel TLS 1.3 with OpenSSL 3.5+ hybrid `X25519MLKEM768`. | `tls-replication yes` + `tls-cluster yes` on classical TLS 1.3 over private K8s CNI / isolated VPC. | Plaintext replication (`tls-replication no`), unencrypted cluster bus (`tls-cluster no`), or plaintext Sentinel traffic. |
| **PQC-T5** | **RDB/AOF Off-Host Transfers** | Backup sync to object storage (S3/GCS/Blob) over TLS 1.3 hybrid or OpenSSH 9.9+ `mlkem768x25519-sha256`. | Backup sync over TLS 1.3 / modern ECDH SFTP with AES-256-GCM. | Plaintext `rsync`/FTP/NFS copy of `.rdb` or `.aof` files or RSA-2048 PGP encrypted dumps. |
| **PQC-R1** | **Persistence Volume Encryption** | Persistence disabled (`save ""`, `appendonly no`) OR RDB/AOF/temp dirs on **LUKS2 `aes-xts-plain64` (512-bit = AES-256-XTS)** / KMS AES-256 CSI volumes; swap disabled (`swapoff -a`). | None (AES-256 disk encryption or disabled persistence is mandatory immediately). | RDB/AOF stored on unencrypted disks, AES-128 volumes, or unencrypted Linux swap leaking in-memory keys/values. |
| **PQC-R2** | **Password Hashing & Integrity** | Valkey ACLs store passwords as **SHA-256** (`#` hash prefix in `users.acl`), or passwordless mTLS CN-mapped auth; TLS 1.3 `TLS_AES_256_GCM_SHA384`. | SHA-256 ACL hashes with automated password rotation. | Plaintext `requirepass` in `valkey.conf`, weak/default passwords, or `default` user left `nopass`. |
| **PQC-R3** | **Backups & Snapshots** | Off-host RDB/AOF backups encrypted with AES-256 wrapped by symmetric KMS or `ML-KEM` in WORM storage. | AES-256 backups wrapped via RSA-3072/4096 inside cloud KMS with migration plan. | Unencrypted `.rdb` backups on shared NFS/S3 buckets or unencrypted PVC snapshots. |
| **PQC-R4** | **Cached Sensitive Payload Encryption** | Tier-0 PII/PHI/session tokens encrypted client-side with AES-256-GCM (KMS-wrapped DEKs) before caching, or prohibited from shared caches. | Application-level AES-256 encryption with RSA-3072+ KMS wrapper queued for re-wrap. | Plaintext Tier-0 secrets/PII stored in Valkey keys with long TTLs (`PERSIST`). |
| **PQC-K1** | **KEK Wrapping (Disk & Backup Keys)** | LUKS2 / CSI PVC volume DEKs wrapped by symmetric AES-256 Cloud KMS / KMIP HSM or Tang/Clevis with PQC-hardened vault. | Cloud CSI PVC encrypted with Azure Key Vault RSA-4096 Managed HSM pending symmetric/PQC support. | Static LUKS passphrase stored on host disk or unencrypted keyfile in `/etc/`. |
| **PQC-K2** | **KMS / HSM Infrastructure** | Cloud KMS (AWS/GCP FIPS 140-3) or HashiCorp Vault Enterprise HSM / KMIP backing cert issuance and disk keys. | FIPS 140-2/3 KMS with confirmed PQC roadmap. | Local self-signed CA private key stored unencrypted on a Valkey node or admin laptop. |
| **PQC-K3** | **Key & Cert Rotation** | Automated $\le$ 90-day leaf TLS cert rotation via `cert-manager` / Vault Agent + hot reload (`CONFIG SET`); annual KMS KEK rotation. | Semi-automated quarterly cert rotation runbook with tested hot reload. | Never-rotated TLS certs (causing silent cluster outages on expiry) or static `tls-key-file` shared across environments. |
| **PQC-K4** | **Key Distribution / Secret Delivery** | Certs/keys delivered via CSI Secrets Store Driver, Vault Agent sidecar (tmpfs `0400`), or SPIRE workload API. | Sealed Secrets / KMS-encrypted Kubernetes Secrets with etcd encryption at rest. | Private keys baked into Docker images, stored in Git, or copied over plaintext SSH/SCP. |
| **PQC-I1** | **Client Authentication** | Mutual TLS (`tls-auth-clients yes`) + least-privilege Valkey ACLs (`default` user disabled) + short-lived cert identity. | mTLS or Vault-rotated ACL credentials ($\le$ 30d) over TLS 1.3. | `default` user enabled with `nopass`, shared static `requirepass`, or anonymous access. |
| **PQC-I2** | **PKI & Cert Hierarchy** | Automated internal CA issuing $\le$ 90-day ECDSA P-384 or `ML-DSA` / dual-cert (Valkey 9) chains via ACME/Vault/cert-manager. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs ready for `ML-DSA` cutover. | Manual 5–10 year self-signed certs or SHA-1/RSA-1024 CAs. |
| **PQC-I3** | **Binary & Image Signing** | Valkey container images and RPM/DEB packages signed and verified (Cosign/Sigstore + Admission Controller). | Digest-pinned official Valkey images with SBOM scanning in CI/CD. | Unverified community images (`:latest`) or unsigned custom Valkey modules (`.so`). |
| **PQC-I4** | **Audit & Access Logging** | Valkey `ACL LOG` + TLS connection logs shipped to immutable WORM SIEM with SHA-256/384 digests. | Logs forwarded to centralized SIEM with restricted write access. | No audit/ACL logging or local-only logs wiped on pod restart. |
| **PQC-A1** | **Externalized Crypto Config** | `valkey.conf`, `openssl.cnf`, and client TLS profiles managed via Helm/GitOps/Ansible; automated CBOM scan. | Config templated in IaC; quarterly CBOM audit. | Hard-coded cipher strings in app code or ad-hoc manual edits on individual cache nodes. |
| **PQC-A2** | **Buffer & Header Sizing** | Client/proxy buffers (`client-query-buffer-limit`, Envoy/HAProxy TLS buffers) and metadata stores accommodate $\ge$ 16 KB PQC certs/handshakes. | Audited prior to `ML-DSA` cert deployment. | Small fixed TLS buffer sizes in sidecar proxies or custom C wrappers truncating PQC cert chains. |
| **PQC-A3** | **Supply Chain Governance** | Track Valkey 8.x/9.x LTS, OpenSSL 3.5+ LTS, and `valkey-glide` release tracks; no EOL Redis 6/7 forks without security support. | Active upgrade plan off legacy Redis/Valkey 7.2. | Running unpatched EOL Redis/Valkey binaries linked to OpenSSL 1.1.1. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Live Valkey Server & Crypto Library Inspection

```bash
# 1. Inspect Valkey version and linked OpenSSL library (Linux host or kubectl exec)
valkey-server --version
ldd "$(which valkey-server)" | grep -E "libssl|libcrypto|s2n"
openssl version
openssl list -kem-algorithms 2>/dev/null | grep -iE "ML-KEM|X25519MLKEM768"

# 2. Query active TLS, port, replication, cluster, and persistence configuration
valkey-cli -h "$VALKEY_HOST" -p 6379 --tls \
  --cacert /etc/valkey/tls/ca.crt \
  --cert /etc/valkey/tls/admin.crt \
  --key /etc/valkey/tls/admin.key \
  <<'EOF'
CONFIG GET port
CONFIG GET tls-*
CONFIG GET save
CONFIG GET appendonly
CONFIG GET dir
ACL LIST
INFO clients
INFO replication
INFO cluster
EOF

# 3. Check if plaintext port 6379 is dangerously open on any host/pod
nc -zv -w 2 "$VALKEY_HOST" 6379 && echo "CHECK: Port 6379 reachable; verify TLS vs plaintext"
```

### 3.2 Live TLS 1.3 & Hybrid `X25519MLKEM768` Probe

```bash
# Test client TLS port (6379) AND cluster bus port (16379) with OpenSSL 3.5+
for PORT in 6379 16379; do
  echo "=== Probing ${VALKEY_HOST}:${PORT} ==="
  openssl s_client -connect "${VALKEY_HOST}:${PORT}" \
    -servername "$VALKEY_HOST" \
    -CAfile /etc/valkey/tls/ca.crt \
    -cert /etc/valkey/tls/admin.crt \
    -key /etc/valkey/tls/admin.key \
    -tls1_3 \
    -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
    </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Peer signature|Verify return code"
done

# Confirm TLS 1.2 is rejected
openssl s_client -connect "${VALKEY_HOST}:6379" -tls1_2 </dev/null 2>&1 | grep -iE "protocol|cipher|alert"
```

### 3.3 Disk Encryption, Swap & Kubernetes Discovery

```bash
# Linux host: verify LUKS2 AES-256-XTS on Valkey data volume and zero swap
VALKEY_DIR=$(grep -E "^dir " /etc/valkey/valkey.conf | awk '{print $2}')
df -h "$VALKEY_DIR"
cryptsetup status "$(lsblk -no PKNAME,NAME,TYPE | awk '$3=="crypt"{print $2}' | head -n1)" 2>/dev/null \
  | grep -E "type:|cipher:|keysize:"
swapon --show   # Expected: empty (no swap)

# Kubernetes: audit Valkey StatefulSets, images, StorageClasses, and mounted TLS secrets
kubectl get statefulsets -A -l app.kubernetes.io/name=valkey \
  -o custom-columns="NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image,SC:.spec.volumeClaimTemplates[0].spec.storageClassName"
```

### 3.4 Valkey CBOM Checklist

| CBOM Attribute | Discovery Source | Flag as NON-COMPLIANT if... |
| :--- | :--- | :--- |
| Valkey & OpenSSL Versions | `valkey-server --version`, `ldd` | Valkey < 8.0 or OpenSSL < 3.5.0 (target) / < 3.0 (critical) |
| Plaintext Port Exposure | `CONFIG GET port` | `port` != `0` |
| TLS Protocol & Ciphers | `CONFIG GET tls-protocols` | Includes `TLSv1.2`, `TLSv1.1`, or `TLSv1.0` |
| Inter-Node Encryption | `CONFIG GET tls-replication`, `tls-cluster` | Either is `no` |
| Client Auth (mTLS / ACL) | `CONFIG GET tls-auth-clients`, `ACL LIST` | `tls-auth-clients no` or `default` user `on nopass` |
| Persistence / Disk Crypto | `CONFIG GET save`, `appendonly`, `cryptsetup` | RDB/AOF enabled on non-AES-256 disk, or OS swap active |
| Client Driver Versions | `CLIENT LIST` (`lib-name`, `lib-ver`) | EOL clients incapable of TLS 1.3 / strict cert checks |

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Finding | Control Violated | Remediation Action | Target Compliance State |
| :--- | :--- | :--- | :--- |
| `port 6379` open in plaintext or `tls-protocols` allows TLS 1.2 | `PQC-T1` | Upgrade clients to TLS 1.3 + dual-port cutover, then set `port 0`, `tls-port 6379`, `tls-protocols "TLSv1.3"`. | `COMPLIANT` (with OpenSSL 3.5+) |
| Valkey linked against OpenSSL 3.0–3.4 | `PQC-T1`, `PQC-T4` | Rebuild/upgrade Valkey image onto OpenSSL 3.5+ LTS base and set `Groups = X25519MLKEM768:SecP256r1MLKEM768:X25519` in `openssl.cnf`. | `COMPLIANT` |
| `tls-replication no` or `tls-cluster no` | `PQC-T4` | Perform rolling cluster/replica TLS migration (enable dual-mode during transition if migrating from plaintext, then enforce TLS-only). | `COMPLIANT` |
| `default` user enabled with `nopass` or static `requirepass` | `PQC-I1`, `PQC-R2` | Disable `default` (`user default off`), enable `tls-auth-clients yes`, create least-privilege ACL users per microservice. | `COMPLIANT` |
| RDB/AOF on unencrypted volume or Linux swap enabled | `PQC-R1`, `PQC-R3` | Disable RDB/AOF for stateless caches, OR migrate `dir` to LUKS2 `aes-xts-plain64` 512-bit / KMS-encrypted CSI PVC; run `swapoff -a`. | `COMPLIANT` |

### Blast Radius: Low-Latency Cache Performance & MTU Analysis

Valkey often serves **sub-millisecond (< 1 ms) P99 workloads** at 100k+ ops/sec. Misconfigured PQC TLS can degrade latency if you ignore three cache-specific pitfalls:

1. **TLS Handshake Churn & CPU Contention on Main Event Loop:**
   * A hybrid `X25519MLKEM768` TLS 1.3 handshake adds ~0.2–0.5 ms CPU and increases ClientHello size from ~517 B to ~1,650 B. If serverless functions or short-lived workers open a brand-new TCP/TLS connection per request, CPU spikes rapidly.
   * **Mandatory Tuning:**
     * Enable **Valkey I/O threading** (`io-threads 4` and `io-threads-do-reads yes` on multi-core hosts—Valkey 8+ offloads TLS encryption/decryption and socket I/O cleanly across threads).
     * Enable **TLS session resumption** (`tls-session-caching yes`, `tls-session-cache-size 20000`, `tls-session-cache-timeout 300`).
     * Enforce **persistent connection pooling** in every application (`valkey-glide` / `lettuce` / `valkey-go`). Once a connection is established, symmetric **AES-256-GCM** record encryption uses AES-NI hardware acceleration with < 0.05 ms overhead per command.
2. **MTU Fragmentation on Cluster Bus (`16379`) and Cross-AZ Links:**
   * Because `X25519MLKEM768` ClientHello exceeds a single 1500-byte Ethernet frame, verify Path MTU Discovery (PMTUD) and ensure Kubernetes CNI (Calico/Cilium/AWS VPC CNI) and security groups allow ICMP Fragmentation Needed packets—or enable Jumbo Frames (MTU 9001 on AWS/GCP VPCs) between cache shards and app nodes.
3. **Valkey Cluster Plaintext-to-TLS Migration Constraint:**
   * A live Valkey Cluster **cannot** mix plaintext and TLS nodes on the cluster bus simultaneously without downtime if flipped abruptly. Use Valkey's documented **dual-mode migration** (deploy parallel TLS-enabled cluster and cut over via blue/green cache warm-up, OR run staged dual-port migration where supported in Sentinel/standalone).

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Rollout Approach | Verification Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/QA Valkey standalone & 3-shard Cluster | Tier 2 | Deploy Valkey 8.x/9.x on OpenSSL 3.5+ image; test `valkey-glide`/`valkey-py`/`valkey-go`/`lettuce`; benchmark P99 latency & handshake rate. | P99 delta < 0.3 ms; `X25519MLKEM768` verified on ports `6379` & `16379`; zero MTU drops. |
| **Wave 1: Stateless Caches** | Ephemeral read-through caches (`save ""`, `appendonly no`) | Tier 2 | Blue/green cluster replacement with `port 0`, `TLSv1.3`, `X25519MLKEM768`, `tls-auth-clients yes`, `io-threads` tuned. | 100% app traffic on new TLS cluster; old plaintext cluster decommissioned. |
| **Wave 2: Session & Operational Caches** | User session stores, rate limiters, queues (Sentinel/Cluster) | Tier 1 | Provision KMS/LUKS2 AES-256 encrypted volumes for AOF/RDB; cut over clients to mTLS + ACLs; enforce `TLSv1.3`. | Automated 90-day cert hot-reload tested (`CONFIG SET`); zero `ACL LOG` auth failures. |
| **Wave 3: Regulated / Stateful Valkey** | Financial/healthcare low-latency state, Tier-0 token stores | Tier 0 | Full `TLSv1.3` + `X25519MLKEM768` + mTLS + LUKS2 AES-256-XTS + app-layer AES-256-GCM payload encryption + WORM audit logs. | Security sign-off; chaos failover test (primary kill + Sentinel/Cluster election over TLS 1.3). |

### Maintenance Windows & Rollback Strategy

* **Blue/Green Preferred for Caches:** Because most caches tolerate cold-start warm-up or dual-write mirroring, standing up a fresh TLS 1.3 + OpenSSL 3.5+ Valkey cluster and shifting DNS/Service endpoints provides **instant (< 30s) rollback** by pointing traffic back to the previous cluster.
* **In-Place Standalone/Sentinel Rollback:** Keep `port` and `tls-port` dual-bound during a 7-day transition window on separate ports (e.g., `port 6379` + `tls-port 6380`) only while migrating clients; once `port 0` is enforced, rollback requires restoring `tls-protocols "TLSv1.2 TLSv1.3"` via `CONFIG SET` (no restart needed for `tls-protocols` / `tls-ciphersuites` in Valkey 8+/9+!).

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Configure OpenSSL 3.5+ Policy for Hybrid `X25519MLKEM768` (`PQC-T1`, `PQC-T4`)

Deploy `/etc/valkey/openssl-pqc.cnf` (and export `OPENSSL_CONF=/etc/valkey/openssl-pqc.cnf` in the systemd unit or Kubernetes pod spec):

```ini
openssl_conf = openssl_init

[openssl_init]
providers = provider_sect
ssl_conf = ssl_sect

[provider_sect]
default = default_sect

[default_sect]
activate = 1

[ssl_sect]
system_default = system_default_sect

[system_default_sect]
MinProtocol = TLSv1.3
Groups = X25519MLKEM768:SecP256r1MLKEM768:X25519:P-256
```

### Task 2: Harden `valkey.conf` for TLS 1.3, mTLS, Inter-Node TLS & Performance (`PQC-T1..T4`, `PQC-I1`)

```conf
# --- Network & Strict TLS 1.3 ---
port 0
tls-port 6379
tls-protocols "TLSv1.3"
tls-ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
tls-prefer-server-ciphers yes

# --- X.509 Certificates & Mutual TLS (mTLS) ---
tls-cert-file /etc/valkey/tls/valkey.crt
tls-key-file /etc/valkey/tls/valkey.key
tls-ca-cert-file /etc/valkey/tls/ca.crt
tls-auth-clients yes

# --- East-West Inter-Node Encryption ---
tls-replication yes
tls-cluster yes

# --- Low-Latency Cache TLS Tuning ---
tls-session-caching yes
tls-session-cache-size 20000
tls-session-cache-timeout 300
io-threads 4
io-threads-do-reads yes

# --- Persistence (Option A: Stateless Cache — uncomment to disable disk writes) ---
# save ""
# appendonly no

# --- Persistence (Option B: Stateful — ensure /var/lib/valkey is LUKS2 AES-256-XTS) ---
dir /var/lib/valkey
appendonly yes
appendfsync everysec

# --- ACL Hardening (disable default user; load external ACL file) ---
aclfile /etc/valkey/users.acl
```

Create `/etc/valkey/users.acl` using SHA-256 password hashes (generated via `echo -n "<strong-secret>" | sha256sum`) or passwordless mTLS identities:

```conf
user default off -@all
user app-orders on #<sha256-hash-of-vault-rotated-secret> ~orders:* +@read +@write -@dangerous
user sre-monitor on #<sha256-hash-of-monitor-secret> +ping +info +cluster|info +acl|log
```

### Task 3: Provision LUKS2 AES-256-XTS Encrypted Persistence Volume & Disable Swap (`PQC-R1`, `PQC-K1`)

```bash
# 1. Permanently disable Linux swap so cached secrets never spill unencrypted to disk
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 2. Format Valkey data block device with LUKS2 AES-256-XTS (512-bit XTS key = two 256-bit AES keys)
sudo cryptsetup luksFormat \
  --type luks2 \
  --cipher aes-xts-plain64 \
  --key-size 512 \
  --hash sha512 \
  --pbkdf argon2id \
  /dev/nvme1n1

sudo cryptsetup open /dev/nvme1n1 valkey_data
sudo mkfs.ext4 /dev/mapper/valkey_data
sudo mount /dev/mapper/valkey_data /var/lib/valkey
sudo chown valkey:valkey /var/lib/valkey
```

### Task 4: Zero-Downtime Automated Certificate Hot-Reload (`PQC-K3`, `PQC-I2`)

Configure `cert-manager` / Vault Agent to write updated PEM files to `/etc/valkey/tls/` (tmpfs, mode `0400`) and run this post-renewal hook to reload TLS context in memory without dropping active connections:

```bash
#!/usr/bin/env bash
set -euo pipefail
# Valkey re-reads the certificate files when tls-cert-file / tls-key-file are re-applied via CONFIG SET
valkey-cli -h 127.0.0.1 -p 6379 --tls \
  --cacert /etc/valkey/tls/ca.crt \
  --cert /etc/valkey/tls/admin.crt \
  --key /etc/valkey/tls/admin.key \
  --user sre-admin --pass "$VALKEY_ADMIN_PASS" <<'EOF'
CONFIG SET tls-cert-file /etc/valkey/tls/valkey.crt
CONFIG SET tls-key-file /etc/valkey/tls/valkey.key
CONFIG SET tls-ca-cert-file /etc/valkey/tls/ca.crt
EOF
```

### Task 5: Update Client Drivers for Strict TLS 1.3 + Hybrid `ML-KEM` (`PQC-T2`, `PQC-T3`)

**Python (`valkey-py` on OpenSSL 3.5+):**
```python
import ssl, valkey

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
ctx.minimum_version = ssl.TLSVersion.TLSv1_3
ctx.verify_mode = ssl.CERT_REQUIRED
ctx.check_hostname = True
ctx.load_verify_locations(cafile="/etc/valkey/tls/ca.crt")
ctx.load_cert_chain(certfile="/etc/valkey/tls/client.crt", keyfile="/etc/valkey/tls/client.key")

client = valkey.Valkey(host="valkey.internal.corp", port=6379, ssl=True, ssl_context=ctx,
                       username="app-orders", password=os.environ["VALKEY_PASS"])
assert client.ping() is True
```

**Go (`valkey-go` on Go 1.24+ — `X25519MLKEM768` enabled by default):**
```go
tlsCfg := &tls.Config{
    MinVersion:   tls.VersionTLS13,
    RootCAs:      caCertPool,
    Certificates: []tls.Certificate{clientCert},
    CurvePreferences: []tls.CurveID{tls.X25519MLKEM768, tls.X25519},
}
client, err := valkey.NewClient(valkey.ClientOption{
    InitAddress: []string{"valkey.internal.corp:6379"},
    TLSConfig:   tlsCfg,
    Username:    "app-orders",
    Password:    os.Getenv("VALKEY_PASS"),
})
```

### Task 6: Post-Change Verification Suite

```bash
# 1. Verify hybrid X25519MLKEM768 negotiation on client port (6379) and cluster bus (16379)
openssl s_client -connect valkey.internal.corp:6379 \
  -servername valkey.internal.corp \
  -CAfile /etc/valkey/tls/ca.crt \
  -cert /etc/valkey/tls/admin.crt \
  -key /etc/valkey/tls/admin.key \
  -tls1_3 -groups X25519MLKEM768 </dev/null 2>&1 \
  | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"
# Expected:
#   Protocol  : TLSv1.3
#   Cipher    : TLS_AES_256_GCM_SHA384
#   Server Temp Key: X25519MLKEM768, 1216 bits
#   Verify return code: 0 (ok)

# 2. Verify TLS 1.2 rejection
openssl s_client -connect valkey.internal.corp:6379 -tls1_2 </dev/null 2>&1 | grep -i "protocol version"

# 3. Verify mTLS rejection when client cert is omitted
openssl s_client -connect valkey.internal.corp:6379 -tls1_3 \
  -CAfile /etc/valkey/tls/ca.crt </dev/null 2>&1 | grep -iE "certificate required|alert"

# 4. Benchmark steady-state P99 latency over TLS 1.3 + X25519MLKEM768
valkey-benchmark -h valkey.internal.corp -p 6379 --tls \
  --cacert /etc/valkey/tls/ca.crt \
  --cert /etc/valkey/tls/admin.crt \
  --key /etc/valkey/tls/admin.key \
  --user sre-admin -a "$VALKEY_ADMIN_PASS" \
  -t get,set -n 100000 -c 50 --threads 4
```

---

## 7. Database User & Application Team FAQ

**Q1: Does enabling TLS 1.3 and hybrid `X25519MLKEM768` ruin Valkey's sub-millisecond cache latency?**  
Not if you use connection pooling and enable `io-threads` + `tls-session-caching yes`. The hybrid `ML-KEM` cost (~0.3 ms) happens **only once** when establishing a new TCP/TLS connection. Steady-state `GET`/`SET` commands over an open pooled connection use hardware-accelerated AES-256-GCM with negligible (< 0.05 ms) overhead.

**Q2: Why do we need PQC on an ephemeral cache whose keys expire in 15 minutes?**  
Short cache TTLs do **not** protect data whose *confidentiality shelf-life* is long (Mosca's Theorem). If Valkey caches customer SSNs, medical records, JWT signing material, or financial balances—even for 60 seconds—an adversary recording network traffic today (HNDL) captures that sensitive data permanently unless transport uses hybrid `ML-KEM`.

**Q3: Do we have to switch from `redis-py` or `go-redis` to `valkey-glide`?**  
No, Valkey is wire-compatible with RESP2/RESP3 clients. However, **Valkey GLIDE** is strongly recommended for new services because its Rust core (`rustls`/`aws-lc-rs`) provides built-in `X25519MLKEM768` support across Python, Java, Node.js, and Go without depending on host OpenSSL versions.

**Q4: Why did our application start timing out on Valkey connections right after enabling `X25519MLKEM768`?**  
Check two common culprits: (1) an intermediate firewall/NAT/CNI dropping multi-packet ClientHello frames (~1,650 bytes) due to broken Path MTU Discovery, or (2) a serverless/short-lived worker opening a new connection per request without pooling, exhausting Valkey's main thread CPU (fix by enabling `io-threads` and connection pooling).

**Q5: How do we rotate TLS certificates on a production Valkey cluster without restarting nodes?**  
Write the updated certificate/key files atomically to disk and run `CONFIG SET tls-cert-file ...` / `CONFIG SET tls-key-file ...` via `valkey-cli`. Valkey reloads the OpenSSL context in memory with **zero dropped connections** and zero failover.

**Q6: We disabled RDB and AOF (`save ""`, `appendonly no`). Do we still need LUKS2 disk encryption?**  
If persistence is completely disabled AND Linux swap is disabled (`swapon --show` is empty), no Valkey dataset ever touches disk—making `PQC-R1` trivially satisfied. Still encrypt the OS/root volume under standard server baselines so logs and ACL files remain protected.

**Q7: Can we run mixed TLS 1.2 and TLS 1.3 during migration?**  
Yes—temporarily during Wave 0/1 cutover by setting `tls-protocols "TLSv1.2 TLSv1.3"` while upgrading legacy clients. However, the cluster remains `NON-COMPLIANT` on `PQC-T1` until `tls-protocols "TLSv1.3"` is enforced exclusively.

**Q8: Does Valkey support `ML-DSA` post-quantum X.509 certificates yet?**  
When linked against OpenSSL 3.5+, Valkey 8.x/9.x can load `ML-DSA` certificates issued by an OpenSSL 3.5+ CA, and Valkey 9 adds fallback/alternate certificate directives for dual classical + PQC cert migrations. Until all client runtimes (Java/Go/Python/.NET) uniformly validate `ML-DSA` leaf certs, use automated $\le$ 90-day **ECDSA P-384** certificates (`PQC-I2` Transitional/Compliant track) paired with **hybrid `X25519MLKEM768`** key exchange (`PQC-T1` Compliant).

---

## See Also
* [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)
* [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](../gcp/memorystore.md)
* [SOP: Azure Managed Redis & Azure Cache for Redis](../azure/managed-redis.md)
* [SOP: MongoDB Atlas (and MongoDB Enterprise)](mongodb-atlas.md)
* [SOP: Oracle Database (On-Prem, Exadata, OCI, @Azure, @GCP)](oracle-database.md)
* [SOP: Databricks & Unity Catalog](databricks-uc.md)
