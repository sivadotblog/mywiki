---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration — GCP Cloud Memorystore (Valkey, Redis, Memcached)"
description: "Google Cloud Memorystore for Valkey, Memorystore for Redis Cluster, Memorystore for Redis (Standalone Basic/Standard), and Memorystore for Memcached, plus all client libraries (valkey-py, valkey-glide, redis-py."
tags: [pqc, gcp, memorystore, valkey, redis, memcached, sop, security, cryptography, tls, cmek, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration — GCP Cloud Memorystore (Valkey, Redis, Memcached)

> **SOP ID:** `SOP-DATA-PQC-GCP-007`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** 2026-12-05  
> **Scope:** Google Cloud **Memorystore for Valkey**, **Memorystore for Redis Cluster**, **Memorystore for Redis (Standalone Basic/Standard)**, and **Memorystore for Memcached**, plus all client libraries (`valkey-py`, `valkey-glide`, `redis-py`, Lettuce, Jedis, `go-redis`, `ioredis`, `StackExchange.Redis`, `pymemcache`).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Unlike public-endpoint PaaS services terminated at Google Front End (GFE), **Cloud Memorystore** data planes reside inside VPC-private networks accessed via **Private Service Connect (PSC)** (Valkey and Redis Cluster) or **Private Service Access / Direct Peering** (Redis Standalone and Memcached). Consequently, Memorystore's cryptographic posture differs sharply across its four product lines:

| Product Line | In-Transit Encryption (`TLS`) | Auth Mechanism | Persistence & CMEK | Dec 2026 PQC Readiness |
| :--- | :--- | :--- | :--- | :--- |
| **Memorystore for Valkey** *(Recommended Target)* | **Yes** (`server-authentication`, TLS 1.2/1.3, per-instance or CAS CA) | **IAM Auth** (`iam-auth`) or Password/ACL | RDB/AOF + Backups with **Cloud KMS CMEK** (AES-256) | **TRANSITIONAL** (TLS 1.3 over PSC + CMEK; awaiting GCP Domain 1 hybrid `X25519MLKEM768` data-plane GA in 2027) |
| **Memorystore for Redis Cluster** | **Yes** (`SERVER_AUTHENTICATION`, TLS 1.2/1.3, per-instance or CAS CA) | **IAM Auth** (`AUTH_MODE_IAM_ENABLED`) | RDB/AOF + Backups with **Cloud KMS CMEK** (AES-256) | **TRANSITIONAL** (TLS 1.3 over PSC + CMEK; awaiting GCP Domain 1 hybrid PQC data-plane GA in 2027) |
| **Memorystore for Redis (Standalone)** | **Yes** (`SERVER_AUTHENTICATION`, TLS 1.2/1.3, per-instance CA) | Static `AUTH` string (`--enable-auth`, no native IAM Auth) | RDB persistence with **Cloud KMS CMEK** (Standard tier) | **TRANSITIONAL** (TLS 1.3 + CMEK; migrate Tier-0/1 to Valkey for IAM Auth & PSC) |
| **Memorystore for Memcached** | **NO native TLS** (plaintext TCP port 11211 inside VPC!) | **NO native AUTH / IAM** | Volatile RAM only (**NO CMEK**) | **NON-COMPLIANT** for Tier-0/1 data unless app-layer AES-256-GCM AEAD is enforced or workload migrates to Memorystore for Valkey |

### Shared Responsibility Matrix (Dec 2026)

| Cryptographic Layer | Google Cloud Responsibility | Data Platform Owner Responsibility |
| :--- | :--- | :--- |
| **Control Plane APIs (`memorystore.googleapis.com`, `redis.googleapis.com`, `memcache.googleapis.com`)** | Serves **TLS 1.3 + `X25519MLKEM768`** via GFE (GA in 2026). | Keep `gcloud` CLI (v489.0.0+ / 2026 releases) and Terraform providers updated. |
| **Data Plane TLS Termination** | Terminates TLS on Valkey/Redis nodes; manages Google-managed per-instance CAs (or integrates with Certificate Authority Service) and GCP Domain 1 PQC upgrade path. | **Enable `transit-encryption-mode` at creation time** (cannot be toggled in-place!); configure clients to enforce **TLS 1.3 minimum** and **strict CA verification** (`verify-full`). |
| **Inter-Node / Replication Traffic** | Encrypts internal shard/replica traffic across Google's private VPC/Borg fabric (ALTS). | Isolate clusters via **PSC** (no public IPs) and VPC Service Controls. |
| **Data at Rest (RDB/AOF/Backups)** | Encrypts persistent disks & backups with **AES-256** (GMEK default, or Cloud KMS CMEK). | Specify **symmetric AES-256 Cloud KMS CMEK** at creation time (`--kms-key` / `--customer-managed-key`); never store unencrypted Tier-0 PII in Memcached. |
| **Client Libraries & Crypto Providers** | Provides IAM auth token helpers and CA certificate APIs. | Upgrade app containers to **OpenSSL 3.5+ / BoringSSL / JDK 24+ / Go 1.24+** and modern Valkey/Redis clients; refresh short-lived IAM tokens before expiry. |

### Google Cloud 2026–2029 PQC Roadmap Alignment

- **Current State (Dec 2026):** Control-plane APIs (`memorystore.googleapis.com`, `redis.googleapis.com`) support **TLS 1.3 + `X25519MLKEM768`**, and **Cloud KMS PQC is GA**. Data-plane endpoints on Memorystore for Valkey and Redis Cluster enforce **TLS 1.3 over Private Service Connect (PSC)** with Google-managed per-instance CAs or Cloud Certificate Authority Service (CAS).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Rollout of hybrid `X25519MLKEM768` TLS 1.3 negotiation on VPC-internal managed database/cache data planes and Google Cloud client SDKs.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Transition of managed server CAs, CAS certificates, and IAM Auth tokens to `ML-DSA` / hybrid signatures.
- **Domain 3 — Foundations (2028–2029):** Full hardware/HSM crypto-agility across GCP managed services.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Memorystore Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Client-to-Cache Transport** | Valkey / Redis Cluster enforcing `server-authentication` with **TLS 1.3 + `X25519MLKEM768`** (once GCP data-plane hybrid PQC lands) over PSC. | Valkey / Redis Cluster / Redis Standalone enforcing `server-authentication` + client-pinned **TLS 1.3** over PSC/VPC-SC (tracked against GCP Domain 1 end-2027 milestone). | `transit-encryption-mode=DISABLED`, TLS 1.2 clients, or **Memorystore for Memcached** carrying unencrypted Tier-0/1 sensitive payloads. |
| **PQC-T2** | **Certificate Validation** | Clients pin the Memorystore **per-instance CA** (or CAS root) and enforce full chain + hostname/SAN verification (`CERT_REQUIRED`). | Same as Compliant (no transitional exception). | `ssl_cert_reqs=None`, `InsecureSkipVerify=true`, `verifyPeer=false`, or ignoring server CA bundle. |
| **PQC-T3** | **Cache Client Libraries & Runtimes** | `valkey-glide`, `valkey-py`, `redis-py` 5.2+ on Python 3.12+/OpenSSL 3.5+, Lettuce 6.5+/Jedis 5.2+ on **JDK 24+**, `go-redis` v9 on **Go 1.24+**, `ioredis` on Node 22/24+. | Current-gen clients enforcing `TLSv1_3` on OpenSSL 3.0–3.4 / JDK 21 LTS ready for automatic hybrid KEM negotiation upon runtime upgrade. | EOL clients (`redis-py` < 4.x, Jedis < 4.x, JDK 8/11, OpenSSL 1.1.1) unable to negotiate TLS 1.3 or refresh IAM tokens. |
| **PQC-T4** | **Replication & Inter-Shard Traffic** | Google-managed Valkey / Redis Cluster internal replication over GCP encrypted fabric (ALTS) + PSC-only access. | Redis Standalone HA replication over Private Service Access inside private VPC with zero public ingress. | Self-managed plaintext Redis/Memcached bridges or cross-VPC unencrypted replication tunnels. |
| **PQC-T5** | **External Cache Ingestion / Exports** | RDB/AOF imports and exports strictly via CMEK-protected GCS buckets over TLS 1.3 hybrid. | Exports via CMEK GCS over TLS 1.3. | Exporting Redis RDB snapshots to unencrypted buckets or transferring dumps over legacy SFTP/TLS 1.2. |
| **PQC-R1** | **Persistence & Snapshot Cipher** | **AES-256** encryption for all RDB/AOF persistence files and automated backups. | None (AES-256 is native when persistence is enabled). | Unencrypted external backup dumps or storing sensitive unencrypted payloads in Memcached without app-layer AES-256-GCM. |
| **PQC-R2** | **Hashing & Auth Derivation** | Cloud IAM short-lived OAuth2 tokens (`iam-auth`) or Redis ACL SHA-256 password hashes; no MD5/SHA-1 cache integrity digests. | High-entropy 256-bit `AUTH` strings on Redis Standalone (scheduled migration to Valkey IAM Auth). | Unauthenticated clusters (`auth-disabled`) or weak/short static Redis `AUTH` strings. |
| **PQC-R3** | **Backups & RDB Snapshots** | Automated backups & GCS RDB exports protected with **symmetric AES-256 CMEK** and retention policies. | GMEK-encrypted automated backups on Tier-2 ephemeral caches. | Tier-0/1 persistent caches exporting RDB files to non-CMEK or publicly accessible buckets. |
| **PQC-R4** | **Application-Layer Encryption (CLE)** | Tier-0 secrets (or any sensitive data temporarily forced onto Memcached) encrypted by the application with **AES-256-GCM** (Tink/Cloud KMS envelope) *before* `SET`. | Standard TLS 1.3 + CMEK for Tier-1/2 caches where application-layer CLE is not mandated. | Storing plaintext Tier-0 PII/PHI/tokens in Memcached (no TLS) or in shared multi-tenant Redis/Valkey keyspaces without encryption. |
| **PQC-K1** | **CMEK Wrapping** | Persistent Valkey / Redis Cluster / Redis Standalone instances configured with **256-bit symmetric Cloud KMS CMEK** at creation time. | GMEK on strictly ephemeral, persistence-disabled Tier-2 caches (`persistence-mode=DISABLED`). | Tier-0/1 persistent Valkey/Redis instances running without CMEK (requires recreation to remediate). |
| **PQC-K2** | **KMS / HSM Readiness** | Cloud KMS FIPS 140-3 HSM key for Tier-0 persistent caches; Cloud CAS for customer-managed server CAs where required. | Cloud KMS `SOFTWARE` keys for Tier-1/2 caches. | Manual self-managed keys stored on app hosts without KMS/HSM protection. |
| **PQC-K3** | **Key & CA Rotation** | Automated Cloud KMS KEK rotation ($\le$ 90d Tier-0, $\le$ 365d Tier-1/2) AND automated client CA bundle refresh prior to Memorystore CA expiry. | Documented CA rotation runbook (Memorystore per-instance CAs have a 5-year lifetime; new CA published ahead of rotation). | Hardcoded static CA cert baked into container images with no rotation mechanism. |
| **PQC-K4** | **Key Import / Isolation** | Separate Cloud KMS keys per environment (Prod vs. Non-Prod) and per region. | Same-region dedicated KMS keyring per application tier. | Shared KMS keys or shared `AUTH` secrets across Prod and Dev/Test. |
| **PQC-I1** | **Authentication** | **IAM Authentication** (`iam-auth` / `AUTH_MODE_IAM_ENABLED`) with short-lived Workload Identity tokens on Valkey / Redis Cluster. | High-entropy rotated `AUTH` string stored in Secret Manager on legacy Redis Standalone (queued for Valkey migration). | `auth-disabled` / `AUTH_MODE_DISABLED`, Memcached with no auth on shared VPC, or hardcoded `AUTH` passwords in code. |
| **PQC-I2** | **PKI & Server CAs** | Customer-managed **Cloud Certificate Authority Service (CAS)** pool (automated short-lived certs on GCP Domain 2 `ML-DSA` track) or Google-managed per-instance CA fetched dynamically at startup. | Google-managed per-instance CA mounted via Secret Manager / ConfigMap with automated rotation alerts. | Manual unmanaged certs or disabled cert verification. |
| **PQC-I3** | **Client Artifact Signing** | App containers and cache client packages signed in CI/CD (Binary Authorization / Sigstore). | Signed via ECDSA P-384 in CI/CD. | Unverified third-party client forks or unsigned base images. |
| **PQC-I4** | **Audit Logging** | Cloud Audit Logs (Admin + Data Access for IAM Auth & KMS) routed to WORM-locked GCS bucket. | Admin Activity audit logs retained in Cloud Logging + GCS sink. | Audit logging disabled or unmonitored Memcached VPC traffic. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | TLS version, cipher policy, CA bundle path, and endpoint externalized via env/Secret Manager/Terraform. | Partial externalization; quarterly CBOM audit via `gcloud` scripts. | Hardcoded `tls://` disabled flags, pinned TLS 1.2 cipher lists, or hardcoded IP/CA strings. |
| **PQC-A2** | **Buffer & Cert Sizing** | Client TLS truststore/buffer handling verified for 10–25 KB PQC CA chains and `X25519MLKEM768` handshakes. | Audited client libraries prior to CAS `ML-DSA` cert rollout. | Embedded/IoT/legacy C clients with small fixed TLS handshake buffers (< 4 KB). |
| **PQC-A3** | **Engine & Vendor Lifecycle** | Standardizing on **Memorystore for Valkey 8.x+** (open-source Linux Foundation engine on active GCP PQC track). | Redis Cluster 7.2+ tracked for Valkey consolidation or GCP PQC updates. | Provisioning net-new **Memorystore for Memcached** or EOL Redis 6.x standalone instances for sensitive data. |

---

## 3. Phase 1: Discovery (How to Identify)

Run these commands across every GCP project and region to build the Memorystore CBOM across all four Memorystore services.

### 3.1 Inventory Memorystore for Valkey (`gcloud memorystore`)

```bash
# List all Memorystore for Valkey instances across all regions with TLS, Auth, Engine, and CMEK posture
gcloud memorystore instances list \
  --project=PROJECT_ID \
  --location=- \
  --format="table(name.basename(),location,engineVersion,transitEncryptionMode,authorizationMode,kmsKey,persistenceConfig.mode,state)"

# Inspect detailed CA certificate & PSC endpoints for a specific Valkey instance
gcloud memorystore instances describe INSTANCE_ID \
  --project=PROJECT_ID \
  --location=us-central1 \
  --format=yaml

# Retrieve the Server CA certificate bundle for inspection
gcloud memorystore instances get-certificate-authority INSTANCE_ID \
  --project=PROJECT_ID \
  --location=us-central1 \
  --format=yaml
```

### 3.2 Inventory Memorystore for Redis Cluster (`gcloud redis clusters`)

```bash
# List all Redis Clusters and flag any missing SERVER_AUTHENTICATION, IAM auth, or CMEK
gcloud redis clusters list \
  --project=PROJECT_ID \
  --region=- \
  --format="table(name.basename(),region,transitEncryptionMode,authorizationMode,kmsKey,persistenceConfig.mode,state)"

# Inspect per-cluster CA certs and PSC configuration
gcloud redis clusters get-cluster-certificate-authority CLUSTER_ID \
  --project=PROJECT_ID \
  --region=us-central1 \
  --format=yaml
```

### 3.3 Inventory Memorystore for Redis Standalone (`gcloud redis instances`)

```bash
# List all standalone Redis instances (flag DISABLED transit encryption, authEnabled=False, or missing CMEK)
gcloud redis instances list \
  --project=PROJECT_ID \
  --region=- \
  --format="table(name.basename(),region,tier,redisVersion,transitEncryptionMode,authEnabled,customerManagedKey,connectMode)"
```

### 3.4 Inventory Memorystore for Memcached (`gcloud memcache instances`)

```bash
# List ALL Memcached instances — every instance is PLAINTEXT (no native TLS, no AUTH, no CMEK)!
gcloud memcache instances list \
  --project=PROJECT_ID \
  --region=- \
  --format="table(name.basename(),region,memcacheVersion,authorizedNetwork,discoveryEndpoint,state)"
```

### 3.5 Probe Active TLS Version & Cipher Negotiation from a VPC Client VM

```bash
# Run from a GCE VM / GKE pod inside the authorized VPC (requires OpenSSL 3.5+ to test hybrid KEM)
TARGET_HOST="10.x.x.x"
TARGET_PORT="6379"

# Test TLS 1.3 support and inspect server certificate chain
openssl s_client -connect "${TARGET_HOST}:${TARGET_PORT}" -tls1_3 -showcerts </dev/null 2>&1 | \
  grep -E "Protocol|Cipher|Peer Temp Key|Server public key|subject=|issuer=|notAfter"

# Test whether TLS 1.2 is still accepted (informational: clients MUST still pin TLS 1.3 minimum!)
openssl s_client -connect "${TARGET_HOST}:${TARGET_PORT}" -tls1_2 -brief </dev/null 2>&1 | grep -E "Protocol|Cipher"
```

### 3.6 Memorystore CBOM Checklist

- [ ] Every Valkey, Redis Cluster, Redis Standalone, and Memcached instance cataloged with Mosca Tier and data classification (PII/session tokens/ephemeral HTML cache).
- [ ] All instances with `transitEncryptionMode=DISABLED` or `TRANSIT_ENCRYPTION_DISABLED` flagged **NON-COMPLIANT**.
- [ ] All **Memcached** instances flagged for data-classification review (Tier-0/1 must migrate to Valkey or add app-layer AES-256-GCM).
- [ ] All persistent instances lacking `--kms-key` / `--customer-managed-key` flagged for recreation.
- [ ] All application client libraries (`redis-py`, `valkey-py`, Lettuce, Jedis, `go-redis`, `ioredis`, `StackExchange.Redis`) and container OpenSSL/JDK/Go versions inventoried.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovered Finding | Failed Control(s) | Target State | Remediation Pattern |
| :--- | :--- | :--- | :--- |
| Valkey / Redis Cluster / Redis Standalone has `transitEncryptionMode=DISABLED` | `PQC-T1` | `TRANSITIONAL` → `COMPLIANT` | **Recreate** instance/cluster with `--transit-encryption-mode=server-authentication` (in-place toggle is unsupported on GCP!). |
| Tier-0/1 persistent Valkey/Redis lacks CMEK | `PQC-K1` | `COMPLIANT` | **Recreate** with symmetric AES-256 `--kms-key` (CMEK is immutable after creation). |
| Redis Standalone uses static `AUTH` string or `authEnabled=False` | `PQC-I1` | `COMPLIANT` | Migrate to **Memorystore for Valkey** with `--authorization-mode=iam-auth` and PSC (or enable `--enable-auth` + Secret Manager rotation on Tier-2 standalone). |
| **Memorystore for Memcached** caches Tier-0/1 sensitive data (PII, auth sessions, financial data) | `PQC-T1`, `PQC-I1`, `PQC-R4` | `COMPLIANT` | **Option A (Recommended):** Migrate workload to **Memorystore for Valkey** (TLS 1.3 + IAM Auth + PSC + CMEK). **Option B (Short-Term Bridge):** Enforce app-layer **AES-256-GCM AEAD** (Google Tink + Cloud KMS envelope) prior to Memcached `set()` + strict VPC firewall isolation. |
| Clients connect with TLS 1.2 or `ssl_cert_reqs=None` | `PQC-T1`, `PQC-T2`, `PQC-T3` | `TRANSITIONAL` → `COMPLIANT` | Upgrade client libraries & OS/JDK/Go runtimes; enforce `TLSv1_3` minimum and mount Memorystore CA bundle with full certificate verification. |
| Redis Standalone runs EOL Redis 5.x/6.x | `PQC-A3` | `COMPLIANT` | Migrate to **Memorystore for Valkey 8.0+** (or Redis Cluster 7.2+) during the TLS recreation window. |

### 4.2 Critical Platform Limitations & Blast Radius

1. **In-Place TLS & CMEK Enablement Is NOT Supported:** Across Memorystore for Valkey, Redis Cluster, and Redis Standalone, **both `transit-encryption-mode` and `kms-key` (CMEK) are immutable after creation**. Remediating a plaintext or non-CMEK instance requires provisioning a parallel compliant instance/cluster and performing an application cutover.
2. **Memorystore for Memcached Has ZERO Native Encryption or Auth:** Memcached on GCP uses the classic unencrypted binary/text protocol over TCP 11211 with no TLS, no SASL/IAM authentication, and no CMEK. While GCP encrypts traffic between physical hosts below the guest VPC layer (Andromeda/ALTS), traffic inside guest network stacks and shared VPC segments lacks application-layer TLS and authentication—making it **non-compliant** for Tier-0/1 sensitive data without app-layer AEAD encryption or migration to Valkey.
3. **IAM Auth Token Expiration (1-Hour TTL):** Enabling `iam-auth` on Valkey or Redis Cluster requires clients to authenticate using short-lived OAuth2 access tokens (typically valid 60 minutes) and re-authenticate (`AUTH default <new_token>`) *before* expiry on long-lived connection pools, or connections will be dropped.
4. **TLS Handshake & CPU Overhead on High-QPS Caches:** Enabling TLS 1.3 increases CPU utilization by ~5–15% for connection-churn-heavy workloads. **Always use persistent connection pools** (with TLS session resumption) and size Memorystore node types (`highmem-medium` / `standard-small`) with 20% CPU headroom during cutover.
5. **Per-Instance CA Certificate Lifecycle:** Memorystore per-instance CAs expire after 5 years (or shorter if using **Cloud Certificate Authority Service (CAS)**). Applications must load the CA PEM dynamically from Secret Manager / CSI driver rather than baking it into immutable container images.

### 4.3 Compensating Controls (Transitional Bridge)

- **For Valkey & Redis Cluster (Awaiting GCP Domain 1 Hybrid `ML-KEM` Data-Plane GA):** Enforce **TLS 1.3 strictly** at clients + **Private Service Connect (PSC)** + **VPC Service Controls** + **IAM Auth** + **CMEK**. Track GCP Domain 1 (end-2027) milestone for hybrid PQC data-plane activation.
- **For Tier-2 Ephemeral Memcached (Non-Sensitive Public Data Only):** Restrict ingress via strict VPC firewall rules allowing TCP 11211 *only* from specific tagged GKE/GCE service accounts, and verify zero PII/credentials are cached via quarterly keyspace sampling.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Target Window | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Staging caches + benchmark load generators | Tier 2 | Q1 2027 (Weeks 1–3) | Provision Valkey 8.0 (`server-authentication` + `iam-auth` + CMEK + PSC); validate client TLS 1.3 pinning, CA mounting, IAM token refresh loops, and p99 latency under peak QPS. |
| **Wave 1 (Memcached Audit & Offboarding)** | All Memcached instances storing sessions/PII | Tier 0/1 | Q1 2027 (Weeks 4–8) | Migrate sensitive Memcached apps to Memorystore for Valkey 8.0 (or deploy app-layer Tink AES-256-GCM wrapper where migration is deferred). |
| **Wave 2 (Standard & High-Value Caches)** | Operational Redis Standalone & Redis Clusters | Tier 1 | Q1–Q2 2027 | Blue-green provision compliant Valkey / Redis Cluster instances with TLS 1.3 + CMEK + IAM Auth; execute dual-write/cache-warm cutovers; decommission legacy plaintext instances. |
| **Wave 3 (Crown Jewels & Hybrid PQC Cutover)** | Tier-0 session stores, real-time fraud/feature stores, auth caches | Tier 0 | Q2–Q4 2027 | Enforce HSM CMEK + CAS CA + VPC-SC; upgrade app runtimes to OpenSSL 3.5+/JDK 24+/Go 1.24+ to automatically negotiate `X25519MLKEM768` as GCP Domain 1 data-plane PQC rolls out. |

### 5.2 Migration & Downtime Strategy (Because In-Place Toggle Is Impossible)

- **Stateless / Rebuildable Caches (Zero Downtime via Cold-Start or Dual-Write):**
  1. Provision new TLS + CMEK + IAM Auth Valkey/Redis Cluster alongside legacy instance.
  2. Deploy app config with **dual-write** (writes to legacy + new; reads from legacy) for $1 \times \text{max TTL}$ to warm the new cache.
  3. Flip reads to the new TLS endpoint via feature flag / config rollout; disable writes to legacy.
  4. Monitor error rates and p99 latency for 24–72 hours, then delete legacy instance.
- **Stateful Persistent Caches (Brief Write-Freeze Window, 5–15 Minutes):**
  1. Export RDB snapshot from legacy instance to a **CMEK-encrypted GCS bucket** (`gcloud redis instances export`).
  2. Import RDB into the new CMEK + TLS instance (`gcloud memorystore instances import` / `gcloud redis instances import`), or use RIOT / `valkey-shake` over TLS for near-zero-downtime live sync.
  3. Switch app endpoint and verify key counts.

### 5.3 Rollback Procedure

1. Keep the legacy Memorystore instance running in standby for **48–72 hours** post-cutover (do not delete immediately).
2. If TLS handshake errors, IAM token refresh failures, or latency regressions exceed SLA, toggle the application's feature flag / Secret Manager endpoint back to the legacy instance (completes in < 2 minutes via rolling restart).
3. **Never** disable certificate verification (`CERT_NONE`) in production to "fix" a cutover failure—roll back cleanly, fix the CA bundle mount in Wave 0, and re-attempt.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Prepare Cloud KMS CMEK Key & PSC Service Connection Policy (`PQC-K1`, `PQC-T4`)

```bash
# 1. Create symmetric AES-256 HSM-backed KMS key for Memorystore CMEK
gcloud kms keyrings create memorystore-pqc-keyring \
  --project=KMS_PROJECT_ID \
  --location=us-central1

gcloud kms keys create valkey-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us-central1 \
  --keyring=memorystore-pqc-keyring \
  --purpose=encryption \
  --protection-level=hsm \
  --default-algorithm=google-symmetric-encryption \
  --rotation-period=90d \
  --next-rotation-time="2027-03-05T00:00:00Z"

# 2. Grant Memorystore Service Agent access to KMS key
PROJECT_NUMBER=$(gcloud projects describe DATA_PROJECT_ID --format="value(projectNumber)")

# For Memorystore for Valkey:
gcloud kms keys add-iam-policy-binding valkey-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us-central1 \
  --keyring=memorystore-pqc-keyring \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-memorystore.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"

# For Memorystore for Redis / Redis Cluster:
gcloud kms keys add-iam-policy-binding valkey-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us-central1 \
  --keyring=memorystore-pqc-keyring \
  --member="serviceAccount:service-${PROJECT_NUMBER}@cloud-redis.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"

# 3. Ensure PSC Service Connection Policy exists in VPC for Memorystore for Valkey
gcloud network-connectivity service-connection-policies create valkey-psc-policy \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --network=projects/DATA_PROJECT_ID/global/networks/prod-vpc \
  --service-class=gcp-memorystore \
  --subnets=projects/DATA_PROJECT_ID/regions/us-central1/subnetworks/prod-psc-subnet
```

### Task 4.2: Provision Compliant Memorystore for Valkey 8.0 Instance (CLI & Terraform) (`PQC-T1`, `PQC-K1`, `PQC-I1`)

```bash
gcloud memorystore instances create prod-tier0-valkey \
  --project=DATA_PROJECT_ID \
  --location=us-central1 \
  --engine-version=VALKEY_8_0 \
  --node-type=highmem-medium \
  --shard-count=3 \
  --replica-count=1 \
  --zone-distribution-mode=multi-zone \
  --psc-auto-connections="network=projects/DATA_PROJECT_ID/global/networks/prod-vpc,projectId=DATA_PROJECT_ID" \
  --transit-encryption-mode=server-authentication \
  --authorization-mode=iam-auth \
  --persistence-mode=aof \
  --aof-append-fsync=every-sec \
  --kms-key=projects/KMS_PROJECT_ID/locations/us-central1/keyRings/memorystore-pqc-keyring/cryptoKeys/valkey-tier0-cmek
```

**Equivalent for Memorystore for Redis Cluster (if Redis API compatibility is mandated):**

```bash
gcloud redis clusters create prod-tier1-redis-cluster \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --node-type=redis-standard-small \
  --shard-count=3 \
  --replica-count=1 \
  --zone-distribution-config=MULTI_ZONE \
  --network=projects/DATA_PROJECT_ID/global/networks/prod-vpc \
  --transit-encryption-mode=SERVER_AUTHENTICATION \
  --auth-mode=AUTH_MODE_IAM_ENABLED \
  --server-ca-mode=google-managed-per-instance-ca \
  --kms-key=projects/KMS_PROJECT_ID/locations/us-central1/keyRings/memorystore-pqc-keyring/cryptoKeys/valkey-tier0-cmek
```

**Export the Instance CA Bundle into Secret Manager for Automated Client Mounting:**

```bash
gcloud memorystore instances get-certificate-authority prod-tier0-valkey \
  --project=DATA_PROJECT_ID \
  --location=us-central1 \
  --format="value(managedServerCa.caCerts[0].certificates[0])" > /tmp/valkey-ca.pem

gcloud secrets create prod-tier0-valkey-ca \
  --project=DATA_PROJECT_ID \
  --replication-policy=automatic \
  --data-file=/tmp/valkey-ca.pem
rm -f /tmp/valkey-ca.pem
```

### Task 4.3: Harden Application Client Code (TLS 1.3 Strict + CA Verification + IAM Auth) (`PQC-T1`, `PQC-T2`, `PQC-T3`, `PQC-I1`)

**Python (`valkey-py` / `redis-py` on Python 3.12+ with OpenSSL 3.5+):**

```python
import ssl
import google.auth
import google.auth.transport.requests
from valkey.cluster import ValkeyCluster

def get_iam_token() -> str:
    creds, _ = google.auth.default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
    creds.refresh(google.auth.transport.requests.Request())
    return creds.token

ssl_ctx = ssl.create_default_context(cafile="/etc/secrets/valkey-ca.pem")
ssl_ctx.minimum_version = ssl.TLSVersion.TLSv1_3   # Enforce TLS 1.3 strictly (PQC-T1)
ssl_ctx.verify_mode = ssl.CERT_REQUIRED             # Strict CA verification (PQC-T2)

client = ValkeyCluster(
    host="10.x.x.x",        # PSC discovery endpoint IP
    port=6379,
    ssl=True,
    ssl_context=ssl_ctx,
    username="default",
    password=get_iam_token(),  # Refresh token on a background timer every 45 min
)
print("PING:", client.ping())
```

**Go (`go-redis` v9 on Go 1.24+ — native `X25519MLKEM768` enabled by default in `crypto/tls`):**

```go
caCert, _ := os.ReadFile("/etc/secrets/valkey-ca.pem")
pool := x509.NewCertPool()
pool.AppendCertsFromPEM(caCert)

rdb := redis.NewClusterClient(&redis.ClusterOptions{
    Addrs: []string{"10.x.x.x:6379"},
    TLSConfig: &tls.Config{
        MinVersion: tls.VersionTLS13, // Enforce TLS 1.3 (Go 1.24+ negotiates X25519MLKEM768 automatically)
        RootCAs:    pool,
    },
    CredentialsProvider: func() (string, string) {
        return "default", fetchGoogleIAMToken()
    },
})
```

### Task 4.4: Post-Implementation Verification (`TRANSITIONAL` / `COMPLIANT` Sign-Off)

```bash
# 1. Verify Memorystore instance posture via gcloud
gcloud memorystore instances describe prod-tier0-valkey \
  --project=DATA_PROJECT_ID \
  --location=us-central1 \
  --format="yaml(engineVersion,transitEncryptionMode,authorizationMode,kmsKey,persistenceConfig)"
# Expected:
#   transitEncryptionMode: SERVER_AUTHENTICATION
#   authorizationMode: IAM_AUTH
#   kmsKey: projects/.../cryptoKeys/valkey-tier0-cmek

# 2. Verify plaintext TCP connection is strictly REJECTED from VPC VM
echo -e "PING\r\n" | nc -w 3 10.x.x.x 6379
# Expected: connection reset / no +PONG response

# 3. Verify TLS 1.3 connection succeeds with pinned CA (and check Peer Temp Key for hybrid KEM once GA)
openssl s_client -connect 10.x.x.x:6379 -tls1_3 -CAfile /etc/secrets/valkey-ca.pem -verify_return_error </dev/null | \
  grep -E "Verify return code|Protocol|Cipher|Peer Temp Key"
# Expected: Verify return code: 0 (ok), Protocol: TLSv1.3

# 4. Verify zero remaining Tier-0/1 instances with transitEncryptionMode=DISABLED
gcloud memorystore instances list --project=DATA_PROJECT_ID --location=- \
  --filter="transitEncryptionMode!=SERVER_AUTHENTICATION" --format="table(name,transitEncryptionMode)"
gcloud redis clusters list --project=DATA_PROJECT_ID --region=- \
  --filter="transitEncryptionMode!=TRANSIT_ENCRYPTION_MODE_SERVER_AUTHENTICATION" --format="table(name,transitEncryptionMode)"
gcloud redis instances list --project=DATA_PROJECT_ID --region=- \
  --filter="transitEncryptionMode!=SERVER_AUTHENTICATION" --format="table(name,transitEncryptionMode)"
```

---

## 7. Database User & Application Team FAQ

**Q1: Why can't we just flip a checkbox to enable TLS and CMEK on our existing Memorystore instance?**  
Google Cloud Memorystore does not support enabling `transit-encryption-mode` or attaching a `kms-key` in-place on an existing Valkey, Redis Cluster, or Redis Standalone instance. You must provision a new compliant instance/cluster and execute a dual-write or RDB-import cutover.

**Q2: We use Memorystore for Memcached. Why is it flagged Non-Compliant?**  
Memorystore for Memcached has **no native TLS encryption**, **no authentication (neither IAM nor password)**, and **no CMEK**. Any Tier-0/1 sensitive data (PII, OAuth sessions, financial state) stored in Memcached violates `PQC-T1` and `PQC-I1`. Migrate those workloads to **Memorystore for Valkey** (or encrypt payloads in your app with AES-256-GCM before writing to Memcached as a short-term bridge).

**Q3: Should new workloads choose Memorystore for Valkey or Memorystore for Redis Cluster?**  
Choose **Memorystore for Valkey (8.0+)**. Valkey is the open-source Linux Foundation successor to Redis, fully wire-compatible with Redis clients, and receives Google Cloud's primary investment for PSC, IAM Auth, CMEK, and Domain 1/2 PQC updates. (For self-managed clusters outside GCP, see [SOP: Valkey (Self-Managed / Open-Source)](../enterprise/valkey.md).)

**Q4: How much latency does enabling TLS 1.3 add to cache operations?**  
With **persistent connection pooling** enabled, TLS 1.3 adds **< 0.1–0.2 ms** per command (AES-256-GCM hardware acceleration via AES-NI). However, applications that open a brand-new TCP/TLS connection per request will experience major latency spikes—audit and fix connection pooling before migrating!

**Q5: Why did our application disconnect exactly 60 minutes after enabling `iam-auth`?**  
Google Cloud IAM OAuth2 tokens expire after 1 hour. Your Valkey/Redis client library must refresh the token and re-authenticate existing pooled connections proactively (every 40–45 minutes) using a credentials provider callback (supported natively in `go-redis`, Lettuce, Jedis, and `valkey-glide`).

**Q6: How do we handle Memorystore CA certificate rotation without causing an outage?**  
Never bake the per-instance CA PEM into your Docker image. Store it in **Secret Manager** (or mount it via the GKE Secret Manager CSI driver) and monitor Google Cloud's CA rotation notifications. Memorystore publishes the new CA alongside the old CA well before cutover so clients trusting the concatenated bundle rotate seamlessly with zero downtime.

**Q7: Does Memorystore encrypt data stored in RAM with CMEK?**  
RAM is volatile memory protected by GCP's hardware/hypervisor isolation (and Confidential VMs where supported). **Cloud KMS CMEK** encrypts all persistent storage artifacts—AOF logs, RDB snapshots, automated backups, and security metadata—with AES-256 wrapped by your Cloud KMS key.

**Q8: When will Memorystore data-plane endpoints negotiate hybrid `X25519MLKEM768`?**  
Google Cloud's Domain 1 (SNDL mitigation) targets completion by **end of 2027**. By enforcing **TLS 1.3 + PSC + IAM Auth + CMEK** today and upgrading application runtimes to **OpenSSL 3.5+ / JDK 24+ / Go 1.24+**, your clients will negotiate hybrid `ML-KEM` automatically the moment GCP enables it on the Memorystore data plane with zero additional code changes.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Valkey (Self-Managed / Open-Source)](../enterprise/valkey.md)
- [SOP: GCP BigQuery & BigLake](bigquery.md)
- [SOP: GCP Cloud Storage (GCS Buckets)](cloud-storage.md)
- [SOP: GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)](analytics-streaming.md)
