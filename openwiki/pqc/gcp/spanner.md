---
type: Runbook
title: "SOP: GCP Cloud Spanner — Post-Quantum Cryptography (PQC) Migration"
description: "All Google Cloud Spanner instances, databases (GoogleSQL and PostgreSQL dialects), multi-region and regional configurations, PGAdapter proxies, Spanner Backups & Backup Schedules, Change Streams, Dataflow/GCS Avro."
tags: [pqc, gcp, spanner, cloud-spanner, sop, security, cryptography, tls, cmek, grpc, alts]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: GCP Cloud Spanner — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-GCP-SPANNER-PQC-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Google Cloud Spanner instances, databases (**GoogleSQL** and **PostgreSQL** dialects), multi-region and regional configurations, **PGAdapter** proxies, Spanner Backups & Backup Schedules, Change Streams, Dataflow/GCS Avro exports, and gRPC / JDBC / client SDK fleets.  
> **Owners:** Database Reliability Engineering (DBRE), Cloud Security Engineering, Application Teams.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Cloud Spanner is a globally distributed, strongly consistent, horizontally scalable relational database accessed exclusively via Google APIs (`spanner.googleapis.com` over gRPC/HTTP2, DirectPath, or REST) and optionally through **PGAdapter** for PostgreSQL-dialect workloads. Unlike VM-based databases, Spanner exposes no raw TCP database listener to harden—making client gRPC crypto stacks, DirectPath/VPC-SC isolation, CMEK/Autokey lifecycle, and PGAdapter transport the primary customer PQC responsibilities.

### Shared Responsibility Matrix (Cloud Spanner)

| Cryptographic Layer | Google Cloud Responsibility | Customer (Data Platform Owner) Responsibility |
| :--- | :--- | :--- |
| **Storage & Paxos Logs (At Rest)** | Encrypts all Colossus SSTables, Paxos transaction logs, and managed backups using **AES-256** envelope encryption. | Provisions **CMEK** (regional `--kms-key` or multi-region `--kms-keys` via Cloud KMS / **Cloud KMS Autokey**) at database and backup creation; enforces CMEK on GCS export buckets. |
| **Inter-Zone / Multi-Region Paxos Replication** | Protects all inter-zone and cross-region Paxos replication and internal RPCs via **quantum-confidential ALTS** (completed 2025). | None for internal Spanner replication; customer owns transport encryption for external Change Stream / Dataflow sinks. |
| **Client-to-Spanner Transport (gRPC / DirectPath / TLS)** | Terminates TLS 1.3 (and hybrid `X25519MLKEM768` as rolled out on Google Front End / `*.googleapis.com`) and provides **DirectPath** (ALTS directly from GCE/GKE VMs to Spanner backends). | Upgrades Spanner client libraries, gRPC crypto engines (BoringSSL / OpenSSL 3.5+ / Go 1.24+ / JDK 24+ Conscrypt), enforces Private Google Access / PSC + VPC-SC, and hardens **PGAdapter** local/sidecar channels. |
| **Authentication & Authorization** | Manages Cloud IAM, Workload Identity Federation, and Fine-Grained Access Control (FGAC) inside Spanner. | Eliminates static JSON service account keys, enforces Workload Identity + FGAC database roles, and enables Data Access Audit Logs. |
| **Application / Column-Level Encryption** | N/A (opaque to Spanner). | Implements Tink HPKE / AES-256-GCM envelope encryption backed by Cloud KMS symmetric or `ML-KEM-1024` KEKs for Tier-0 columns. |

### Google Cloud 2026–2029 PQC Roadmap Context (December 2026 Snapshot)

- **Cloud KMS PQC (GA in 2026) & Cloud KMS Autokey:** `ML-KEM`, `ML-DSA`, and `SLH-DSA` are GA in Cloud KMS. Spanner CMEK uses Cloud KMS **256-bit symmetric AES** keys (Software or Cloud HSM) and supports **Cloud KMS Autokey** for automated, consistent CMEK provisioning—satisfying `PQC-R1` and `PQC-K1` today.
- **Quantum-Confidential ALTS & DirectPath (Completed 2025):** Spanner internal replication and **DirectPath** RPCs from GCE/GKE workloads directly to Spanner already run over Google's **quantum-confidential ALTS**, delivering full `PQC-T1`/`PQC-T4` SNDL resistance inside GCP today.
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Google Front End (`spanner.googleapis.com`) supports TLS 1.3 and hybrid `X25519MLKEM768` negotiation for modern BoringSSL / Go 1.24+ / OpenSSL 3.5+ gRPC clients, completing full Domain 1 coverage by end-2027.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Cloud IAM OAuth2/JWT token signing, gRPC service attestations, and Binary Authorization transition to NIST `ML-DSA`/`SLH-DSA` ahead of Google's 2029 target.

> **Multi-Region CMEK Caveat:** Multi-region and dual-region Spanner instances **cannot** use a single multi-region Cloud KMS key. You must supply a comma-separated list of **regional Cloud KMS keys** matching every replica region via `gcloud spanner databases create --kms-keys=...` (the GCP Console does not support multi-region CMEK database creation).

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Cloud Spanner Implementation Area | COMPLIANT | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | Transport Protocol | Clients connect via **DirectPath (quantum-confidential ALTS)** OR gRPC/TLS 1.3 negotiating hybrid `X25519MLKEM768` against `spanner.googleapis.com` (via PSC/Private Google Access); **PGAdapter** runs strictly as localhost/Unix-socket sidecar (or TLS 1.3 hybrid if networked). | Classical TLS 1.3 over Private Google Access / PSC with VPC-SC while upgrading remaining language runtimes to Go 1.24+ / OpenSSL 3.5+ / BoringSSL PQC releases (Domain 1 end-2027). | Legacy SDKs negotiating TLS 1.2, plaintext networked **PGAdapter** (`-s` exposed across network without TLS 1.3), or public egress without VPC-SC on Tier 0. |
| **PQC-T2** | Certificate Validation | Default Google root CA bundle with strict hostname verification in gRPC/Spanner SDKs; PGAdapter local Unix socket or `sslmode=verify-full`. | None — disabling gRPC TLS verification or `sslmode=disable` across network hops is prohibited. | Custom gRPC channels overriding `SslContext` to trust all certificates, or remote PGAdapter connections using `sslmode=require/disable`. |
| **PQC-T3** | Client Drivers & SDKs | Latest 2026+ Spanner SDKs: Go (`cloud.google.com/go/spanner` on Go 1.24+), Java (`google-cloud-spanner` + `grpc-netty-shaded` BoringSSL PQC / JDK 24+), Python/Node/C++ (`grpcio` on BoringSSL PQC / OpenSSL 3.5+), latest PGAdapter + JDBC. | Current-gen Spanner SDKs (2025+) enforcing TLS 1.3 + DirectPath on GCE/GKE, queued for runtime upgrade to hybrid `ML-KEM`. | EOL Spanner SDKs, legacy `grpc-java` with JDK 8/11 TLS 1.2, outdated `grpcio` linked against OpenSSL 1.1.1, or legacy Spanner JDBC drivers. |
| **PQC-T4** | Inter-Node & Replication | Managed Paxos replication & multi-region sync protected by Google **quantum-confidential ALTS** (`COMPLIANT` natively). Change Streams routed via Dataflow/Pub/Sub over Google internal fabric. | N/A for Spanner internal fabric; external Change Stream Kafka/sink targets on classical TLS 1.3 over private peering with PQC roadmap. | External Change Stream consumers streaming unencrypted or over TLS 1.2. |
| **PQC-T5** | External Exports & Imports | Spanner-to-GCS Avro/CSV exports via Dataflow over Private IP/VPC-SC into CMEK-encrypted GCS buckets; external partner feeds via OpenSSH 9.9+ (`mlkem768x25519-sha256`). | SFTP with modern ECDH + AES-256-GCM staging to CMEK GCS with scheduled OpenSSH PQC migration. | Plaintext data dumps over public endpoints or RSA-2048 PGP exports. |
| **PQC-R1** | Storage Symmetric Cipher | AES-256 across all Spanner storage, Paxos logs, and backups. | None — AES-256 is universal in Spanner. | Unencrypted local staging copies of Spanner exports or AES-128 app-side column encryption. |
| **PQC-R2** | Hashing & Integrity | `SHA512()` / `SHA256()` (GoogleSQL) or `digest(..., 'sha512')` (PostgreSQL dialect) for application integrity; IAM auth eliminates password hashes entirely. | `SHA256()` where required for downstream schema compatibility. | Application logic using `MD5()` or `SHA1()` for security digests, tokens, or integrity verification. |
| **PQC-R3** | Backups, Schedules & Exports | Spanner backups & Backup Schedules explicitly configured with `--encryption-type=CUSTOMER_MANAGED_ENCRYPTION` (matching regional/multi-region KMS keys); Dataflow GCS export buckets use CMEK + Bucket Lock WORM. | Google-managed AES-256 on Tier 2 dev/sandbox DBs; CMEK backups mandated for Tier 0/1. | Tier 0/1 databases or backups using Google-managed keys where CMEK is required, or Avro exports in non-CMEK/mutable GCS buckets. |
| **PQC-R4** | Column / App-Layer Encryption | Tier-0 PII/PHI encrypted via Tink HPKE / AES-256-GCM using Cloud KMS symmetric AES-256 or `ML-KEM-1024` KEKs before writing to `BYTES(MAX)` / `BYTEA`. | AES-256 CLE wrapped with Cloud KMS RSA-3072+ queued for symmetric/`ML-KEM` re-wrap. | Direct RSA encryption of columns, AES-128 CLE, or static app-embedded keys. |
| **PQC-K1** | KEK Wrapping Mechanism | Cloud KMS `GOOGLE_SYMMETRIC_ENCRYPTION` (256-bit AES) CMEK (single-region `--kms-key` or multi-region `--kms-keys`), optionally automated via **Cloud KMS Autokey**. | None required — symmetric AES-256 CMEK is GA today. | Unmanaged external keys or RSA-2048 wrapping for app-layer DEKs. |
| **PQC-K2** | KMS / HSM Hardware Readiness | Cloud KMS Software or FIPS 140-3 Level 3 Cloud HSM (`--protection-level=hsm`) with Cloud KMS PQC GA. | Cloud KMS Software keys on Tier 1/2; Cloud HSM mandated for Tier 0. | Non-FIPS external key managers. |
| **PQC-K3** | Automated Key Rotation | Cloud KMS rotation $\le$ 90 days (Tier 0) or $\le$ 365 days (Tier 1/2) on *all* regional keys in multi-region configs; quarterly backup restore drill verified. | Annual key rotation with documented restore runbook. | Unrotated CMEK keys, mismatched rotation across multi-region keys, or untested restore after key rotation. |
| **PQC-K4** | BYOK / HYOK Key Import | Cloud KMS quantum-safe key import or Cloud EKM via VPC with TLS 1.3. | `RSA_OAEP_4096_SHA256_AES_256` import with documented re-key plan. | Legacy SHA-1 import jobs or keys shared across environments. |
| **PQC-I1** | Database & Platform Auth | Cloud IAM + Workload Identity Federation + Spanner **Fine-Grained Access Control (FGAC)** database roles; zero static credentials or SA JSON key files. | Short-lived IAM OAuth2 tokens (Domain 2 PQC signing track, end-2028) with least-privilege FGAC roles. | Static downloaded JSON service account keys (`*.json`), broad `roles/spanner.admin` granted to app workloads, or unauthenticated remote PGAdapter. |
| **PQC-I2** | PKI & Certificate Hierarchy | Google-managed `spanner.googleapis.com` PKI (Domain 2 PQC / Merkle Tree Cert track); PGAdapter sidecar on localhost/Unix socket (no cert sprawl) or Private CA ($\le$ 90-day certs). | Automated internal PKI ($\le$ 90-day ECDSA P-384) for shared networked PGAdapter deployments. | Static multi-year self-signed certs on PGAdapter gateways or custom pinned root CAs. |
| **PQC-I3** | Artifact & Code Signing | PGAdapter images, Dataflow Flex Templates, and app containers verified via Binary Authorization / Cosign (`ML-DSA` track). | SHA-256 digest pinning + Cosign ECDSA P-384 verification in CI/CD. | Unsigned Dataflow templates, `:latest` PGAdapter tags, or unverified driver JARs. |
| **PQC-I4** | Audit Logs & Non-Repudiation | Cloud Audit Logs (Admin Activity + Data Access `DATA_READ`/`DATA_WRITE`) routed to CMEK-encrypted GCS Bucket Lock (WORM) archive. | Cloud Audit Logs exported to immutable WORM GCS bucket. | Data Access logs disabled on Tier 0/1 Spanner instances or mutable log retention. |
| **PQC-A1** | Zero Hard-Coded Crypto | Terraform / Cloud KMS Autokey governs all CMEK and IAM/VPC-SC policy; zero hard-coded TLS ciphers/endpoints in application code. | IaC governs Spanner; quarterly script-driven CBOM refresh. | Hard-coded TLS 1.2 overrides in gRPC Netty builders or embedded SA credentials. |
| **PQC-A2** | Schema & Buffer Sizing | GoogleSQL columns storing certs/public keys/signatures use `STRING(MAX)` or `BYTES(MAX)`; PostgreSQL dialect uses `TEXT` or `BYTEA` ($\ge$ 16 KB–64 KB capacity). | Columns audited via `INFORMATION_SCHEMA.COLUMNS` and queued for DDL expansion. | Bounded `STRING(256..2048)` or `BYTES(2048)` columns holding X.509 certs, JWKS, or detached signatures. |
| **PQC-A3** | Vendor & Ecosystem Governance | GCP Domain 1/2 PQC milestones and gRPC/BoringSSL releases tracked quarterly; third-party BI/ETL tools require modern Spanner JDBC/ODBC PQC support. | Tier-0 analytics/BI vendors queried for Spanner driver PQC roadmaps. | Buying/retaining legacy ETL connectors pinned to EOL gRPC/TLS 1.2 libraries. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Inventory Spanner Instances, Databases, Dialects, CMEK & Backups

```bash
PROJECT_ID="your-gcp-project"

# 1. List all Spanner instances and their regional / multi-region configurations
gcloud spanner instances list \
  --project="${PROJECT_ID}" \
  --format="table(name.basename():label=INSTANCE,config.basename():label=CONFIG,nodeCount,processingUnits,state)"

# 2. Audit every database's dialect, CMEK configuration (single or multi-region), and KMS versions
for inst in $(gcloud spanner instances list --project="${PROJECT_ID}" --format="value(name.basename())"); do
  echo "=== Instance: ${inst} ==="
  gcloud spanner databases list \
    --project="${PROJECT_ID}" \
    --instance="${inst}" \
    --format="json(name,databaseDialect,encryptionConfig,encryptionInfo)" \
    | jq '[.[] | {
        database: (.name | split("/")[-1]),
        dialect: .databaseDialect,
        cmek_keys: (.encryptionConfig.kmsKeyNames // (if .encryptionConfig.kmsKeyName then [.encryptionConfig.kmsKeyName] else [] end)),
        encryption_type: (.encryptionInfo[0].encryptionType // "GOOGLE_DEFAULT_ENCRYPTION")
      }]'
done

# 3. Audit all backups & backup schedules for CMEK enforcement
for inst in $(gcloud spanner instances list --project="${PROJECT_ID}" --format="value(name.basename())"); do
  echo "=== Backups in ${inst} ==="
  gcloud spanner backups list --project="${PROJECT_ID}" --instance="${inst}" \
    --format="table(name.basename(),database.basename(),encryptionInfo.encryptionType,encryptionInfo.kmsKeyVersion,expireTime)"
  echo "=== Backup Schedules in ${inst} ==="
  gcloud spanner backup-schedules list --project="${PROJECT_ID}" --instance="${inst}" \
    --format="table(name.basename(),encryptionConfig.encryptionType,encryptionConfig.kmsKeyName,retentionDuration)"
done
```

### 3.2 In-Database Schema & Access Discovery (GoogleSQL & PostgreSQL Dialect)

**GoogleSQL Dialect (`gcloud spanner databases execute-sql`):**

```bash
gcloud spanner databases execute-sql YOUR_DATABASE \
  --instance=YOUR_INSTANCE --project="${PROJECT_ID}" \
  --sql="
    -- 1. Find undersized STRING/BYTES columns likely storing certs, keys, or signatures (PQC-A2)
    SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, SPANNER_TYPE
    FROM INFORMATION_SCHEMA.COLUMNS
    WHERE TABLE_SCHEMA = ''
      AND REGEXP_CONTAINS(LOWER(COLUMN_NAME), r'(cert|pubkey|public_key|signature|sig|jwks|token|x509|pem)')
      AND REGEXP_CONTAINS(SPANNER_TYPE, r'^(STRING|BYTES)\([0-9]+\)$')
      AND CAST(REGEXP_EXTRACT(SPANNER_TYPE, r'\(([0-9]+)\)') AS INT64) < 16384;
  "

# Check Fine-Grained Access Control (FGAC) database roles
gcloud spanner databases execute-sql YOUR_DATABASE \
  --instance=YOUR_INSTANCE --project="${PROJECT_ID}" \
  --sql="SELECT GRANTEE, ROLE_NAME FROM INFORMATION_SCHEMA.DATABASE_ROLE_PRIVILEGES;"
```

**PostgreSQL Dialect (`gcloud spanner databases execute-sql` or via PGAdapter):**

```sql
SELECT table_schema, table_name, column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_schema = 'public'
  AND column_name ~* '(cert|pubkey|public_key|signature|sig|jwks|token|x509|pem)'
  AND character_maximum_length IS NOT NULL
  AND character_maximum_length < 16384;
```

### 3.3 Client SDK, DirectPath, PGAdapter & Audit Log Discovery

```bash
# 1. Verify hybrid PQC TLS 1.3 negotiation on Spanner API endpoint from an OpenSSL 3.5+ host
openssl s_client -connect spanner.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key|Verify return code'

# 2. Check GKE pods for PGAdapter versions and exposed network flags (must bind localhost/Unix socket or TLS 1.3)
kubectl get pods -A -o json \
  | jq -r '.items[] | .metadata.namespace as $ns | .metadata.name as $pod | .spec.containers[] | select(.image | test("pgadapter"; "i")) | "\($ns)/\($pod) \(.image) args=\(.args)"'

# 3. Verify Data Access Audit Logs are enabled for spanner.googleapis.com
gcloud projects get-iam-policy "${PROJECT_ID}" --format=json \
  | jq '.auditConfigs[]? | select(.service=="spanner.googleapis.com" or .service=="allServices")'

# 4. Check for static user-managed JSON keys on service accounts with Spanner roles (PQC-I1)
for sa in $(gcloud projects get-iam-policy "${PROJECT_ID}" --flatten="bindings[]" \
  --filter="bindings.role:roles/spanner" --format="value(bindings.members)" | grep "^serviceAccount:" | sed 's/serviceAccount://' | sort -u); do
  gcloud iam service-accounts keys list --iam-account="${sa}" --managed-by=user \
    --format="table(name.basename():label=KEY_ID,validAfterTime,validBeforeTime)" 2>/dev/null
done
```

### 3.4 Required CBOM Output Fields

`instance_id`, `database_id`, `gcp_project`, `instance_config` (regional/multi-region), `dialect` (`GOOGLE_STANDARD_SQL` | `POSTGRESQL`), `mosca_tier`, `cmek_enabled`, `cmek_key_paths`, `kms_protection_level`, `kms_rotation_days`, `backup_cmek_enforced`, `directpath_enabled`, `vpc_sc_perimeter`, `pgadapter_deployment_mode`, `static_sa_keys_count`, `fgac_enabled`, `undersized_crypto_columns`, `compliance_status`, `open_controls`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovered Finding | Failed Control | Severity | Remediation Action | Blast Radius & Compatibility Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| Tier 0/1 database uses `GOOGLE_DEFAULT_ENCRYPTION` instead of CMEK | `PQC-R3`, `PQC-K1` | **High (P1)** | **Caveat:** CMEK is **creation-time only** on Spanner databases. Create a CMEK backup (`--encryption-type=CUSTOMER_MANAGED_ENCRYPTION`) or Dataflow export, restore into a new CMEK-protected database, and cut over (or create new DB with `--kms-key` / `--kms-keys`). | Requires application connection cutover to the new database name (or dual-write/Change Streams zero-downtime migration via Dataflow). |
| Multi-region database CMEK attempted with single multi-region KMS key | `PQC-K1` | **High (P1)** | Create one regional KMS key per replica region of the multi-region instance config and supply all via `--kms-keys` in CLI/Terraform (Console not supported). | Revoking or misconfiguring IAM on *any* regional key can make the multi-region database inaccessible. |
| Spanner SDKs / gRPC clients on legacy JDK 8/11, OpenSSL 1.1.1, or Go < 1.24 | `PQC-T1`, `PQC-T3` | **High (P0)** | Upgrade Spanner SDKs & runtimes (Go 1.24+, JDK 21/24+ with `grpc-netty-shaded` BoringSSL PQC, Python `grpcio` 1.70+); enable **DirectPath** (`GOOGLE_CLOUD_ENABLE_DIRECT_PATH_XDS=true` / `directpath` client option) on GCE/GKE. | **MTU / Proxy check:** DirectPath requires IPv6 enabled on GCE/GKE subnets (or Private Google Access fallback); hybrid `ML-KEM` ClientHello (~1.8 KB) must pass egress proxies. |
| PGAdapter exposed over TCP without TLS across pods/VMs | `PQC-T1`, `PQC-T2` | **Critical (P0)** | Run PGAdapter as a **localhost / Unix domain socket sidecar** inside the app pod (`-dir /tmp`), OR enable PGAdapter TLS 1.3 + `sslmode=verify-full` with Private CA certs. | App connection strings switch to Unix socket or `localhost:5432`. |
| Static JSON service account keys used by Spanner clients | `PQC-I1` | **Critical (P0)** | Migrate workloads to GKE Workload Identity / GCE attached SA / Workload Identity Federation; delete user-managed JSON keys. | Verify IAM bindings on the attached service account before deleting JSON keys to prevent `PERMISSION_DENIED`. |
| Backup schedules using `USE_DATABASE_ENCRYPTION` on non-CMEK DB or missing CMEK | `PQC-R3` | **High (P1)** | Explicitly configure backup schedules with `CUSTOMER_MANAGED_ENCRYPTION` + regional/multi-region KMS keys. | Ensure Spanner service agent has KMS permissions on every backup key; disabling a backup KMS key blocks restores. |
| Bounded `STRING(n)` / `BYTES(n)` (< 16 KB) storing certs/signatures | `PQC-A2` | **Medium (P2)** | Run online DDL `ALTER TABLE ... ALTER COLUMN ... SET DATA TYPE STRING(MAX)` (GoogleSQL) or `TYPE TEXT` (PG dialect). | Online schema update in Spanner (zero downtime), though very large tables may incur brief schema propagation delay. |

### 4.2 Compensating Controls for Approved `TRANSITIONAL` States

- **Non-GCE/GKE External Clients Pending Runtime PQC Upgrade:** Enforce TLS 1.3 over Dedicated/Partner Interconnect + Private Service Connect (`*.p.googleapis.com`) inside a **VPC Service Controls (VPC-SC)** perimeter while upgrading legacy Java/Python/C++ runtimes to PQC-capable BoringSSL/OpenSSL 3.5+ builds.
- **IAM Token Signing (Domain 2, end-2028):** Enforce short-lived Workload Identity tokens (default 1-hour TTL), VPC-SC ingress/egress rules, and Spanner FGAC least-privilege roles while Google completes Domain 2 `ML-DSA` IAM migration.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Timeline | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/Sandbox Spanner instances (both GoogleSQL & PG dialects) | Weeks 1–2 | DirectPath ALTS verified; hybrid TLS 1.3 confirmed from OpenSSL 3.5+/Go 1.24+ clients; CMEK backup & restore tested. |
| **Wave 1: Tier 2 (Staging/QA)** | Staging & load-test instances | Weeks 3–4 | 100% Workload Identity (0 static JSON keys); PGAdapter sidecar hardened; Data Access Audit Logs flowing to WORM GCS. |
| **Wave 2: Tier 1 (High)** | Operational regional/multi-region DBs (3–10 yr) | Q1–Q2 2027 | CMEK/Autokey applied (via backup-restore or Change Streams cutover); SDKs upgraded across all services. |
| **Wave 3: Tier 0 (Critical)** | Global ledgers, financial/PII/PHI DBs ($\ge$ 10 yr) | Q1–Q3 2027 | Cloud HSM CMEK active on all replica regions; DirectPath + VPC-SC enforced; quarterly DR restore drill signed off. |

### 5.2 Downtime & Restart Requirements

| Change Operation | Downtime / Disruption |
| :--- | :--- |
| Upgrading Spanner client SDKs / enabling DirectPath / removing JSON SA keys | **Zero Spanner downtime** (rolling application deployment) |
| Enabling VPC-SC (dry-run first → enforce) & Data Access Audit Logs | **Zero Spanner downtime** |
| Online DDL column expansion (`STRING(MAX)` / `BYTES(MAX)`) | **Zero downtime** (online schema change) |
| Migrating existing non-CMEK database to CMEK database | **Option A (Backup → Restore into new CMEK DB):** Maintenance window matching restore + cutover (typically 15–60 min). **Option B (Live Migration via Spanner Change Streams + Dataflow):** Near-zero downtime (~30–60 sec write cutover). |

### 5.3 Rollback Procedure

1. **DirectPath Connectivity Regression:** Unset DirectPath client env/flag (`GOOGLE_CLOUD_ENABLE_DIRECT_PATH_XDS=false`) to fall back cleanly to standard gRPC TLS 1.3 over Private Google Access / PSC.
2. **VPC-SC Enforcement Blocks:** Revert perimeter from `enforced` back to `dry-run` mode immediately via Access Context Manager while updating missing ingress/egress rules (especially cross-project KMS access!).
3. **CMEK Database Cutover Abort:** Keep the original source database online (read-only after cutover) for 48 hours; point application configuration back to source DB ID if validation fails.

### 5.4 Change-Window Checklist

- [ ] Spanner service agent (`service-<PROJECT_NUMBER>@gcp-sa-spanner.iam.gserviceaccount.com`) has `roles/cloudkms.cryptoKeyEncrypterDecrypter` on **every** regional KMS key (including all replica regions for multi-region configs).
- [ ] VPC-SC dry-run logs show **0 Policy Denied** events for Spanner and Cloud KMS APIs over 7 days.
- [ ] DirectPath subnets have IPv6 / Private Google Access properly routed.
- [ ] All backup schedules explicitly specify CMEK keys and retention policies.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision Regional (or Multi-Region) Cloud HSM CMEK Keys & IAM Bindings (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
PROJECT_ID="your-gcp-project"
PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
KEYRING="spanner-pqc-kr"
KEY_NAME="spanner-tier0-cmek"
REGIONS=("us-central1" "us-east1" "us-west1") # For single-region, list only 1 region

# Ensure Spanner service agent exists
gcloud beta services identity create --service=spanner.googleapis.com --project="${PROJECT_ID}"

for REGION in "${REGIONS[@]}"; do
  gcloud kms keyrings create "${KEYRING}" --project="${PROJECT_ID}" --location="${REGION}" 2>/dev/null || true

  gcloud kms keys create "${KEY_NAME}" \
    --project="${PROJECT_ID}" \
    --location="${REGION}" \
    --keyring="${KEYRING}" \
    --purpose="encryption" \
    --protection-level="hsm" \
    --rotation-period="90d" \
    --next-rotation-time="$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)"

  gcloud kms keys add-iam-policy-binding "${KEY_NAME}" \
    --project="${PROJECT_ID}" \
    --location="${REGION}" \
    --keyring="${KEYRING}" \
    --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-spanner.iam.gserviceaccount.com" \
    --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
done
```

### Task 2: Create CMEK-Protected Spanner Databases (Single-Region & Multi-Region, GoogleSQL & PostgreSQL) (`PQC-R1`, `PQC-K1`)

```bash
# 1. Single-region PostgreSQL-dialect database with CMEK
gcloud spanner databases create ledger-pg-prod \
  --project="${PROJECT_ID}" \
  --instance="prod-regional-spanner" \
  --database-dialect="POSTGRESQL" \
  --kms-key="projects/${PROJECT_ID}/locations/us-central1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"

# 2. Multi-region GoogleSQL database with per-replica regional CMEK keys (--kms-keys)
gcloud spanner databases create ledger-global-prod \
  --project="${PROJECT_ID}" \
  --instance="prod-nam6-spanner" \
  --database-dialect="GOOGLE_STANDARD_SQL" \
  --kms-keys="projects/${PROJECT_ID}/locations/us-central1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME},projects/${PROJECT_ID}/locations/us-east1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME},projects/${PROJECT_ID}/locations/us-west1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"
```

**Equivalent Terraform Snippet (`google_spanner_database` with Multi-Region CMEK):**

```hcl
resource "google_spanner_database" "ledger_global" {
  instance                 = google_spanner_instance.nam6.name
  name                     = "ledger-global-prod"
  database_dialect         = "GOOGLE_STANDARD_SQL"
  deletion_protection      = true
  version_retention_period = "7d"

  encryption_config {
    kms_key_names = [
      google_kms_crypto_key.spanner_us_central1.id,
      google_kms_crypto_key.spanner_us_east1.id,
      google_kms_crypto_key.spanner_us_west1.id,
    ]
  }
}
```

### Task 3: Configure CMEK Backups & Automated Backup Schedules (`PQC-R3`)

```bash
# 1. Create an explicit CMEK-protected on-demand backup (single-region example)
gcloud spanner backups create "ledger-pqc-backup-$(date +%Y%m%d)" \
  --project="${PROJECT_ID}" \
  --instance="prod-regional-spanner" \
  --database="ledger-pg-prod" \
  --retention-period="30d" \
  --encryption-type="CUSTOMER_MANAGED_ENCRYPTION" \
  --kms-key="projects/${PROJECT_ID}/locations/us-central1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}" \
  --async

# 2. Create a daily CMEK backup schedule
gcloud spanner backup-schedules create daily-cmek-full \
  --project="${PROJECT_ID}" \
  --instance="prod-regional-spanner" \
  --database="ledger-pg-prod" \
  --cron="0 2 * * *" \
  --retention-duration="30d" \
  --backup-type="full-backup" \
  --encryption-type="CUSTOMER_MANAGED_ENCRYPTION" \
  --kms-key="projects/${PROJECT_ID}/locations/us-central1/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"
```

### Task 4: Harden PGAdapter as Localhost / Unix-Socket Sidecar & Enable DirectPath (`PQC-T1`, `PQC-T3`, `PQC-I1`)

```yaml
# GKE sidecar for PostgreSQL-dialect workloads (local Unix socket + Workload Identity + DirectPath)
containers:
  - name: pgadapter
    image: gcr.io/cloud-spanner-pg-adapter/pgadapter:v0.45.0@sha256:<PINNED_DIGEST>
    args:
      - "-p"
      - "your-gcp-project"
      - "-i"
      - "prod-regional-spanner"
      - "-d"
      - "ledger-pg-prod"
      - "-dir"
      - "/pgadapter"
      - "-s"
      - "0"             # Disable TCP listener; use Unix domain socket only
      - "-x"            # Enforce localhost/socket-only connections
    env:
      - name: GOOGLE_CLOUD_ENABLE_DIRECT_PATH_XDS
        value: "true"
```

### Task 5: Expand Undersized Crypto Columns (`PQC-A2`)

```bash
# GoogleSQL online DDL expansion
gcloud spanner databases ddl update ledger-global-prod \
  --instance="prod-nam6-spanner" --project="${PROJECT_ID}" \
  --ddl="ALTER TABLE UserCredentials ALTER COLUMN PublicKeyPem STRING(MAX);
         ALTER TABLE UserCredentials ALTER COLUMN DetachedSignature BYTES(MAX);"
```

### Task 6: Verification Commands Proving Compliance

```bash
# 1. Verify CMEK protection & active KMS key versions on the database
gcloud spanner databases describe ledger-global-prod \
  --instance="prod-nam6-spanner" --project="${PROJECT_ID}" \
  --format="yaml(databaseDialect,encryptionConfig,encryptionInfo)"
# Expected: encryptionType: CUSTOMER_MANAGED_ENCRYPTION with active kmsKeyVersion for each region.

# 2. Verify backup CMEK status
gcloud spanner backups list --instance="prod-regional-spanner" --project="${PROJECT_ID}" \
  --format="table(name.basename(),state,encryptionInfo.encryptionType,encryptionInfo.kmsKeyVersion)"

# 3. Verify hybrid PQC TLS 1.3 handshake to Spanner endpoint from workload container
openssl s_client -connect spanner.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key'
# Expected: Protocol: TLSv1.3, Server Temp Key: X25519MLKEM768

# 4. Verify zero user-managed static JSON keys remain on Spanner application SAs
gcloud iam service-accounts keys list \
  --iam-account="spanner-app@${PROJECT_ID}.iam.gserviceaccount.com" \
  --managed-by=user
# Expected: Listed 0 items.
```

---

## 7. Database User & Application Team FAQ

**Q1: Does Cloud Spanner require downtime or schema rewrites for PQC?**  
No for transport and authentication—upgrading Spanner client SDKs, enabling DirectPath (quantum-confidential ALTS), and migrating to Workload Identity happen with **zero Spanner downtime**. Only existing Tier 0/1 databases originally built *without* CMEK require migrating into a new CMEK-protected database (via CMEK backup/restore or zero-downtime Change Streams).

**Q2: Do we need to change our application SQL queries or connection strings?**  
Your GoogleSQL or PostgreSQL queries stay identical. For native Spanner SDKs, you simply bump library/runtime versions (e.g., Go 1.24+, JDK 21/24+, latest `google-cloud-spanner` / `grpcio`) and remove static `GOOGLE_APPLICATION_CREDENTIALS` JSON key files in favor of Workload Identity. For **PGAdapter**, switch to a pod-local Unix socket or `localhost:5432` sidecar rather than a remote unencrypted PGAdapter host.

**Q3: What is DirectPath and why is it recommended for PQC?**  
DirectPath routes gRPC traffic directly from GCE/GKE workloads to Spanner's internal backends over Google's **quantum-confidential ALTS** (which achieved PQC confidentiality in 2025), bypassing the public Google Front End entirely—improving both tail latency *and* post-quantum confidentiality.

**Q4: How does hybrid PQC TLS 1.3 affect Spanner read/write latency?**  
Spanner uses persistent, multiplexed HTTP/2 gRPC session pools. Hybrid `X25519MLKEM768` adds < 0.5 ms *only* when a gRPC channel is initially opened or re-established—steady-state query latency is completely unchanged (and enabling DirectPath typically *reduces* P99 latency).

**Q5: Why can't we enable CMEK in the Cloud Console for our multi-region Spanner database?**  
Multi-region Spanner CMEK requires supplying a separate regional KMS key for *every* replica region via `--kms-keys` in `gcloud`, Terraform, or the Spanner API. A single multi-region Cloud KMS key is not supported, and the Cloud Console UI currently supports single-region CMEK creation only.

**Q6: What happens if a Spanner CMEK key is accidentally disabled or destroyed?**  
Within minutes, Spanner blocks all reads and writes to the database and marks it unavailable until the key is re-enabled. Always enforce `roles/cloudkms.admin` separation of duties, enable key destruction delays ($\ge$ 30 days), and verify VPC-SC cross-project KMS ingress rules before modifying keys.

**Q7: Our application fails with `UNAVAILABLE: Handshake failed` or `PERMISSION_DENIED` after upgrading SDKs — how do we troubleshoot?**  
- `Handshake failed` / TLS alert: Ensure your container's root CA bundle (`ca-certificates`) is current, upgrade `grpc-netty-shaded` / `grpcio` to a 2026+ build, and check whether an egress proxy/NGFW is dropping ~1.8 KB hybrid `ML-KEM` ClientHello packets.
- `PERMISSION_DENIED` after removing JSON keys: Verify the GKE Kubernetes Service Account (KSA) is annotated for Workload Identity and bound to the GCP Service Account holding `roles/spanner.databaseUser` + the appropriate FGAC database role.

---

## See Also

- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP AlloyDB for PostgreSQL](alloydb.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](cloud-sql.md)
- [SOP: GCP Cloud Bigtable](bigtable.md)
- [SOP: GCP Cloud Firestore](firestore.md)
