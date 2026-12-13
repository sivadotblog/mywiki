---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration — GCP Cloud Storage (GCS Buckets)"
description: "Google Cloud Storage (GCS) buckets, objects, multi-decade data lakes (Parquet/Iceberg/Delta/Avro), CMEK/CSEK encryption, Cloud KMS Autokey, Bucket Lock & Object Retention Lock (WORM), Uniform Bucket-Level Access."
tags: [pqc, gcp, cloud-storage, gcs, sop, security, cryptography, cmek, worm, signed-urls, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration — GCP Cloud Storage (GCS Buckets)

> **SOP ID:** `SOP-DATA-PQC-GCP-008`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** 2026-12-05  
> **Scope:** Google Cloud Storage (GCS) buckets, objects, multi-decade data lakes (Parquet/Iceberg/Delta/Avro), CMEK/CSEK encryption, Cloud KMS Autokey, Bucket Lock & Object Retention Lock (WORM), Uniform Bucket-Level Access (UBLA), V4 Signed URLs & Signed Policy Documents, Storage Transfer Service (STS), HMAC keys, and Cloud Storage CLI/SDKs (`gcloud storage`, Python/Java/Go/C++ SDKs, GCS FUSE, Hadoop GCS Connector).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Google Cloud Storage is the foundational object store for enterprise data lakes, ML feature stores, database backups, and regulatory archives—making it the **#1 Harvest Now, Decrypt Later (HNDL) target** for multi-decade Tier-0 data (`X >= 10 years`). Fortunately, GCS's at-rest encryption uses **AES-256** (already quantum-resilient under Grover's bound), so PQC migration focuses on four real exposure vectors:
1. **In-Transit HNDL on Uploads/Downloads & Storage Transfer Service (STS):** Public `storage.googleapis.com` endpoints already negotiate **TLS 1.3 + hybrid `X25519MLKEM768`** on Google Front End (GFE), but legacy SDKs, `gsutil` on old Python/OpenSSL, Hadoop GCS connectors on JDK 8/11, and external S3/on-prem STS agents still negotiate classical TLS 1.2/1.3.
2. **Envelope Key Wrapping & Legacy CSEK:** Default GMEK and symmetric **Cloud KMS CMEK** use quantum-resilient 256-bit symmetric AES KEKs, whereas **Customer-Supplied Encryption Keys (CSEK)** require transmitting raw 256-bit keys per HTTP header (`x-goog-encryption-key`) without KMS audit/rotation and break Autokey/Dual-Region/BigLake features.
3. **V4 Signed URLs & Static RSA-2048 Service Account Keys:** GCS V4 Signed URLs use **RSA-2048 (`GOOG4-RSA-SHA256`)** signatures. Worse, many teams embed downloadable static Service Account `.json` RSA private keys in web/ETL apps instead of using short-lived IAM Credentials API (`signBlob`) or Workload Identity Federation.
4. **External File Drops (RSA-2048 PGP / Legacy SFTP):** Raw third-party data drops encrypted with RSA-2048 PGP inside GCS lakes remain permanently decryptable by a future CRQC if captured in transit or leaked.

### Shared Responsibility Matrix (Dec 2026)

| Cryptographic Layer | Google Cloud Responsibility | Data Platform Owner Responsibility |
| :--- | :--- | :--- |
| **GFE Ingress (`storage.googleapis.com`)** | Serves **TLS 1.3** with NIST FIPS 203 hybrid **`X25519MLKEM768`** on all public and Private Google Access endpoints (GA in 2026). | Migrate off legacy `gsutil` to **`gcloud storage`**; upgrade Python/Java/Go/C++ SDKs, GCS FUSE, and Hadoop GCS connectors to OpenSSL 3.5+ / BoringSSL / JDK 24+ / Go 1.24+. |
| **Storage Media & Object Encryption** | Encrypts every object chunk in Colossus with **AES-256** DEKs wrapped via symmetric envelope encryption. | Mandate **symmetric AES-256 Cloud KMS CMEK** (or **Cloud KMS Autokey**) on Tier-0/1 buckets; migrate off CSEK; enforce **Bucket Lock / Object Retention Lock (WORM)** for regulated archives and audit logs. |
| **Access Control & Identity** | Provides Uniform Bucket-Level Access (UBLA), Public Access Prevention (PAP), VPC-SC, and IAM `signBlob` API. | Enforce **UBLA + PAP** on all buckets; eliminate static SA JSON keys and legacy HMAC keys; restrict V4 Signed URL TTLs ($\le$ 15–60 min) and prepare for GCP Domain 2 PQC signing. |
| **Data Movement (Storage Transfer Service)** | Operates managed STS workers and Transfer Appliances (Domain 1 SNDL protection completing by end-2027). | Restrict external source connectors to TLS 1.3+; eliminate RSA-2048 PGP archive drops; encrypt on-prem Transfer Agent traffic over Cloud Interconnect MACsec / PQC VPN. |

### Google Cloud 2026–2029 PQC Roadmap Alignment

- **Current State (Dec 2026):** `storage.googleapis.com` negotiates **TLS 1.3 + `X25519MLKEM768`** natively via GFE. **Cloud KMS PQC is GA** (`ML-KEM`, `ML-DSA`, `SLH-DSA`), and GCS CMEK uses quantum-resilient **256-bit symmetric AES KEKs** (supporting **Cloud KMS Autokey** for automated per-bucket key provisioning).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Default hybrid PQC key exchange across Google Cloud Storage SDKs, `gcloud storage`, Storage Transfer Service pipelines, and Cloud Interconnect/VPN transport.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Quantum-safe signing transition for IAM tokens, GFE certificates, and object signing workflows (replacing classical RSA-2048 signing dependencies).
- **Domain 3 — Foundations & Hardware (2028–2029):** Hardware roots of trust (OpenTitan/Caliptra) and full KMS/HSM crypto-agility.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | GCS Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **API, CLI & SDK Transport** | All clients (`gcloud storage`, Cloud Storage SDKs, GCS FUSE, Spark/Hadoop GCS connector) negotiate **TLS 1.3 + `X25519MLKEM768`** to `storage.googleapis.com` over Private Google Access / VPC-SC. | Clients enforce **TLS 1.3** (classical) over Private Google Access + VPC-SC while awaiting runtime upgrade to OpenSSL 3.5+ / JDK 24+ (tracked for 2027). | Legacy `gsutil` on OpenSSL 1.1.1, TLS 1.2 clients, plaintext HTTP custom domains serving sensitive objects, or unverified proxy SSL stripping. |
| **PQC-T2** | **Certificate Validation** | Full TLS chain and hostname verification enforced on all SDKs, STS agents, and GCS FUSE mounts. | Same as Compliant (no transitional exception). | `verify=False`, disabled CA verification in custom proxies, or pinned static leaf certs. |
| **PQC-T3** | **SDKs, CLI & Connectors** | `gcloud storage` (2026+ SDK), `google-cloud-storage` Python on OpenSSL 3.5+/BoringSSL, Java `google-cloud-storage` & Hadoop GCS connector 3.x on **JDK 24+**, Go SDK on **Go 1.24+**, GCS FUSE 2.5+ (Go 1.24+). | Current-gen SDKs on JDK 21 LTS / OpenSSL 3.0–3.4 enforcing TLS 1.3 with tracked upgrade to JDK 24+ / OpenSSL 3.5+. | Deprecated **`gsutil`**, EOL XML API clients, Hadoop GCS connector 1.x/2.x on JDK 8/11, or unmaintained S3-interop clients. |
| **PQC-T4** | **Cross-Region & Dual-Region Replication** | GCS Dual-Region / Multi-Region turbo replication operates over Google's encrypted internal fabric (ALTS with PQC hybrid). | Same as Compliant (cloud-inherited). | Custom self-managed bucket sync scripts running over public internet TLS 1.2. |
| **PQC-T5** | **Storage Transfer Service & B2B Drops** | STS transfers from AWS/Azure/POSIX over TLS 1.3 hybrid or Cloud Interconnect MACsec; B2B file transfers via direct IAM bucket access or OpenSSH 9.9+ PQC SFTP (`mlkem768x25519-sha256`). | STS transfers over TLS 1.3 with short-lived staging buckets; migration plan off legacy PGP file drops. | Multi-year **RSA-2048 PGP**-encrypted files archived in GCS data lakes, FTP/FTPS TLS 1.2 feeds, or unencrypted on-prem STS agents over public internet. |
| **PQC-R1** | **Object Storage Symmetric Cipher** | **AES-256** natively enforced across all storage classes (Standard, Nearline, Coldline, Archive). | None (AES-256 is native and universal on GCS). | External/client-side pre-encrypted objects using **AES-128**, 3DES, or Blowfish stored inside GCS. |
| **PQC-R2** | **Object Integrity & Checksums** | Object integrity verified with **CRC32C** (transport) + **SHA-256/SHA-384/SHA-512** manifest hashes for regulatory/data-lake lineage (no MD5 for cryptographic integrity). | CRC32C for standard GCS transfer checks while replacing legacy `MD5` integrity checks in ETL pipelines. | Relying on legacy **`Content-MD5`** headers as a cryptographic tamper-evidence control for compliance archives. |
| **PQC-R3** | **Archives, Backups & WORM Retention** | Tier-0/1 data lakes, DB backups, and audit archives stored with **AES-256 CMEK** + **Bucket Lock** (`lock-retention-policy`) or **Object Retention Lock** (`--enable-object-retention`) + Soft Delete ($\ge$ 30d). | Unlocked retention policy + CMEK on Tier-1 operational backups; GMEK on ephemeral Tier-2 staging buckets. | Mutable audit/backup buckets with no retention lock, or RSA-2048-wrapped off-platform backup blobs uploaded to GCS. |
| **PQC-R4** | **Client-Side Envelope Encryption (Tier-0 Lakes)** | Where application-layer encryption is required on Tier-0 objects, encrypt with **AES-256-GCM** via Google Tink + symmetric Cloud KMS or `ML-KEM` KEK (never CSEK). | Standard GCS symmetric AES-256 CMEK for buckets where client-side encryption is not required. | Legacy **CSEK** (`x-goog-encryption-key` passed per request) or client-side RSA-2048 direct/PGP object encryption. |
| **PQC-K1** | **CMEK vs. CSEK vs. GMEK** | Tier-0/1 buckets enforce **256-bit symmetric Cloud KMS CMEK** (or **Cloud KMS Autokey**) via `--default-encryption-key` and org policy. | GMEK permitted only on Tier-2 public/ephemeral scratch buckets; existing Tier-1 buckets queued for CMEK object rewrite. | Tier-0/1 buckets on GMEK where CMEK is mandated, or buckets relying on **CSEK** (no KMS audit, no automated rotation, raw key transmission). |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | Cloud KMS FIPS 140-3 HSM (`protection-level=hsm`) or PQC-ready Cloud EKM for Tier-0 data lakes; `constraints/gcp.restrictNonCmekServices` enforced. | Cloud KMS `SOFTWARE` keys on Tier-1/2 buckets. | Unmanaged local CSEK key files stored on ETL VMs or EOL external HSMs connected via TLS 1.2. |
| **PQC-K3** | **Key Rotation & Object Re-Encryption** | Automated Cloud KMS KEK rotation ($\le$ 90d Tier-0, $\le$ 365d Tier-1/2); Storage Batch Operations / `gcloud storage objects update` re-wrap runbook for high-sensitivity objects. | Automated Cloud KMS rotation for all newly written objects; legacy immutable Archive objects tracked under key-version retention policy. | Never-rotated KMS keys, manual CSEK keys that cannot be rotated, or accidental destruction of historical KMS key versions protecting Coldline/Archive objects. |
| **PQC-K4** | **BYOK / Key Import Path** | Imported Cloud KMS keys wrapped via `ML-KEM` / AES-KWP or isolated HSM ceremony; strict Prod/Non-Prod key separation. | Imported via RSA-4096 OAEP-SHA256 pending PQC import adoption. | Keys imported via RSA-2048 or shared across Prod and Dev buckets. |
| **PQC-I1** | **Access Control, Signed URLs & HMAC Keys** | **Uniform Bucket-Level Access (UBLA)** + **Public Access Prevention (PAP)** enforced; short-lived IAM/WIF auth; zero static SA JSON keys; zero legacy HMAC keys. | V4 Signed URLs generated via **IAM Credentials API (`signBlob`)** (no static JSON key!) with strict TTL **$\le$ 1 hour** while awaiting GCP Domain 2 PQC signing. | Legacy ACLs (fine-grained), **static SA JSON RSA-2048 keys** used to sign URLs, **7-day V4 Signed URLs** on Tier-0 data, or static GCS **HMAC keys** without rotation. |
| **PQC-I2** | **PKI & Custom Load Balancer Domains** | Direct `storage.googleapis.com` endpoints or Cloud Load Balancer backend buckets configured with **TLS 1.3 + `X25519MLKEM768`** TLS policy and automated Google-managed certs. | Cloud Load Balancer TLS 1.3 policy with ECDSA P-384 certs on GCP Domain 2 track. | Custom LB backend buckets serving TLS 1.2 or manual multi-year RSA-2048 certs. |
| **PQC-I3** | **ETL & Transfer Agent Artifact Signing** | STS on-prem Docker agents, GCS FUSE binaries, and data-lake ingestion containers verified via Binary Authorization / Sigstore. | Signed via ECDSA P-384 in CI/CD. | Unsigned custom storage sync binaries or unverified third-party S3-compatible tools. |
| **PQC-I4** | **Audit Logs & WORM Immutability** | GCS Data Access logs (Read/Write) routed to a separate, **Bucket-Lock WORM** logging bucket with CMEK and SHA-384/512 digest verification. | Cloud Audit Logs enabled with locked retention policy. | Data Access logging disabled on Tier-0 buckets or logs stored in mutable buckets. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Bucket CMEK, UBLA, PAP, and retention policies enforced via Terraform + Org Policies; automated CBOM from Cloud Asset Inventory. | Quarterly CBOM export via `gcloud storage buckets list`. | Hardcoded CSEK keys, hardcoded SA JSON paths, or custom cipher strings in ETL scripts. |
| **PQC-A2** | **Metadata & Header Sizing** | Downstream pipelines and reverse proxies sized for larger TLS 1.3 hybrid handshakes and future PQC-signed URL/header payloads ($\ge$ 16 KB HTTP header buffers). | Audited reverse proxies / API gateways ahead of Domain 2 PQC Signed URLs. | Legacy proxies or WAFs enforcing strict 4 KB URL/header limits that will truncate PQC-signed URLs/tokens. |
| **PQC-A3** | **Tooling & Connector Modernization** | Standardized on `gcloud storage` (replacing `gsutil`), Cloud KMS Autokey, and vendor-supported TLS 1.3+ storage clients. | Migration plan retiring `gsutil` and legacy HMAC S3-interop tools by Q2 2027. | Building new pipelines on deprecated `gsutil`, CSEK, or static HMAC keys. |

---

## 3. Phase 1: Discovery (How to Identify)

Run these commands across every GCP project to inventory buckets, encryption modes (GMEK vs. CMEK vs. CSEK), WORM locks, UBLA/PAP posture, HMAC keys, and Signed URL RSA key exposure.

### 3.1 Inventory All Buckets for CMEK, UBLA, Public Access Prevention & Retention Lock (`PQC-K1`, `PQC-R3`, `PQC-I1`)

```bash
# Full security & encryption inventory across all buckets in a project
gcloud storage buckets list \
  --project=PROJECT_ID \
  --format="table(
    name,
    location,
    storageClass,
    default_kms_key:label=CMEK_KEY,
    uniform_bucket_level_access:label=UBLA,
    public_access_prevention:label=PAP,
    retention_policy.retentionPeriod:label=RETENTION_SEC,
    retention_policy.isLocked:label=WORM_LOCKED,
    soft_delete_policy.retentionDurationSeconds:label=SOFT_DELETE_SEC
  )"

# Flag buckets missing CMEK or missing Uniform Bucket-Level Access
gcloud storage buckets list \
  --project=PROJECT_ID \
  --filter="NOT default_kms_key:* OR uniform_bucket_level_access=False" \
  --format="table(name,location,default_kms_key,uniform_bucket_level_access,public_access_prevention)"
```

### 3.2 Detect Objects Using GMEK, Legacy KMS Versions, or CSEK (`PQC-K1`, `PQC-R4`)

```bash
# Sample or scan objects inside a Tier-0 bucket to find GMEK-only or CSEK-encrypted objects
# (customerEncryption indicates CSEK; empty kmsKey indicates GMEK)
gcloud storage ls --recursive --json "gs://BUCKET_NAME/**" | \
  jq -r '.[] | select(.type=="cloud_object") | [
    .metadata.name,
    (.metadata.kmsKeyName // "NONE_GMEK"),
    (.metadata.customerEncryption.encryptionAlgorithm // "NO_CSEK"),
    (.metadata.md5Hash // "NONE")
  ] | @tsv' | head -n 50

# For petabyte-scale buckets (millions of objects), enable Storage Insights Inventory Reports
# to export encryption metadata directly into BigQuery for SQL analysis!
gcloud storage insights inventory-reports create "gs://BUCKET_NAME" \
  --destination="gs://INVENTORY_REPORT_BUCKET/reports/" \
  --metadata-fields="name,bucket,size,storageClass,kmsKey,customerEncryption,retentionExpirationTime" \
  --schedule-repeats=WEEKLY
```

### 3.3 Audit Legacy HMAC Keys, Static SA JSON Keys & Signed URL Usage (`PQC-I1`, `PQC-T5`)

```bash
# 1. List all active GCS HMAC keys in the project (flag any ACTIVE HMAC keys for retirement)
gcloud storage hmac list \
  --project=PROJECT_ID \
  --format="table(accessId,serviceAccountEmail,state,timeCreated,updated)"

# 2. Audit Storage Transfer Service jobs (inspect external S3/Azure/POSIX sources & schedules)
gcloud transfer jobs list \
  --project=PROJECT_ID \
  --format="table(name,status,transferSpec.awsS3DataSource.bucketName,transferSpec.azureBlobStorageDataSource.container,transferSpec.posixDataSource.rootDirectory,transferSpec.gcsDataSink.bucketName)"

# 3. Search Cloud Audit Logs for legacy gsutil user agents or V4 Signed URL usage
gcloud logging read \
  'protoPayload.serviceName="storage.googleapis.com" AND (protoPayload.requestMetadata.callerSuppliedUserAgent:"gsutil" OR protoPayload.requestMetadata.callerSuppliedUserAgent:"Python-urllib")' \
  --project=PROJECT_ID \
  --limit=100 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.resourceName,protoPayload.requestMetadata.callerSuppliedUserAgent)"
```

### 3.4 GCS CBOM Discovery Checklist

- [ ] Every bucket classified by Mosca Tier (Tier 0 multi-decade lakes/archives vs. Tier 1 operational vs. Tier 2 scratch).
- [ ] All Tier-0/1 buckets missing `--default-encryption-key`, UBLA, PAP, or WORM retention lock flagged.
- [ ] All CSEK-encrypted objects and buckets identified via Storage Insights Inventory Reports.
- [ ] All legacy HMAC keys, static SA JSON keys used for Signed URLs, and RSA-2048 PGP archive drops cataloged.
- [ ] All client environments using deprecated `gsutil`, old Python/Java SDKs, or outdated Hadoop GCS connectors inventoried.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovered Finding | Failed Control(s) | Target State | Remediation Pattern |
| :--- | :--- | :--- | :--- |
| Tier-0/1 bucket lacks CMEK (`default_kms_key` empty) | `PQC-K1` | `COMPLIANT` | Attach symmetric AES-256 Cloud KMS CMEK (or **Cloud KMS Autokey**) via `gcloud storage buckets update --default-encryption-key` + re-encrypt existing Tier-0 objects via **Storage Batch Operations**. |
| Bucket/objects use **CSEK** (`customerEncryption` populated) | `PQC-K1`, `PQC-R4`, `PQC-K3` | `COMPLIANT` | Rewrite objects from CSEK to symmetric Cloud KMS CMEK (`gcloud storage objects update --decryption-keys=... --encryption-key=...`); purge local CSEK key files. |
| Apps embed static SA JSON RSA-2048 keys to generate V4 Signed URLs | `PQC-I1` | `TRANSITIONAL` → `COMPLIANT` | Refactor Signed URL generation to use **IAM Credentials API (`signBlob`)** via Workload Identity (zero static JSON keys) + enforce TTL $\le$ 15–60 min; migrate internal consumers to direct IAM auth. |
| Buckets lack Uniform Bucket-Level Access (UBLA) or Public Access Prevention (PAP) | `PQC-I1` | `COMPLIANT` | Audit legacy object ACLs, convert to IAM policies, enable `--uniform-bucket-level-access` and `--public-access-prevention`. |
| Audit log / compliance archive buckets lack WORM protection | `PQC-R3`, `PQC-I4` | `COMPLIANT` | Configure `--retention-period` and permanently lock with `gcloud storage buckets lock-retention-policy` (or enable Object Retention Lock). |
| Legacy `gsutil` or JDK 8/11 Hadoop GCS connector accessing Tier-0 lakes | `PQC-T1`, `PQC-T3` | `COMPLIANT` | Replace `gsutil` with **`gcloud storage`** (2026+); upgrade Hadoop GCS connector to 3.x on JDK 24+ and Python/Go SDKs to OpenSSL 3.5+ / Go 1.24+. |
| Multi-decade data lake contains RSA-2048 PGP-encrypted partner files | `PQC-T5`, `PQC-R3` | `COMPLIANT` | Decrypt and re-ingest into CMEK-encrypted Parquet/Iceberg (AES-256 at rest) in a clean pipeline; move partner feeds to direct IAM / Analytics Hub / OpenSSH 9.9+ PQC SFTP. |

### 4.2 Blast Radius & Operational Gotchas

1. **Setting `--default-encryption-key` Does NOT Re-Encrypt Existing Objects:** It only encrypts *newly uploaded* objects. Existing GMEK or old-key-version objects remain on their original key until rewritten via `gcloud storage objects update --encryption-key=...` or **Cloud Storage Batch Operations** (which incurs Class A operation fees and—for Nearline/Coldline/Archive classes—potential early-deletion fees if objects haven't met minimum storage duration!).
2. **Do NOT Blindly Rewrite Petabytes of Coldline/Archive GMEK Data Without Cost Modeling:** Remember Core Principle #1 of `STD-DATA-PQC-001`: **GMEK already uses AES-256 at rest** (quantum-resilient). Rewriting petabytes solely to switch from GMEK to CMEK is a governance/key-control decision—model Class A rewrite costs and Archive 365-day early-deletion charges first, and prioritize active Tier-0 lakes and net-new partitions.
3. **Bucket Lock Is IRREVERSIBLE:** Once `gcloud storage buckets lock-retention-policy` is executed, the retention period can **never** be shortened or removed, and the bucket cannot be deleted until every object ages past its retention period. Always test in Wave 0 Dev first!
4. **V4 Signed URL `signBlob` Quotas & Short TTLs:** Migrating Signed URL generation from local RSA JSON keys to IAM Credentials API (`iamcredentials.googleapis.com:signBlob`) introduces an RPC call per generated URL (~10–25 ms). For high-volume CDN/asset serving, use **Cloud CDN Signed Cookies/URLs** or direct federated IAM access instead of per-object `signBlob`.
5. **CSEK Migration Requires Both Old CSEK & New CMEK Simultaneously:** Rewriting a CSEK object to CMEK requires supplying the existing raw base64 CSEK (`--decryption-keys`) alongside the target Cloud KMS key (`--encryption-key`). Losing the CSEK before migration results in permanent data loss.

### 4.3 Approved Compensating Controls (Transitional Bridge)

- **V4 Signed URLs (RSA-2048 Signature Pending GCP Domain 2 End-2028):** Keep Signed URLs strictly **short-lived ($\le$ 15–60 minutes)**, generate exclusively via **IAM Credentials `signBlob`** (no static JSON keys), bind to specific HTTP methods (`GET`/`PUT`) and `Content-Type` headers, and restrict caller IP ranges where feasible.
- **External S3/Azure Storage Transfer Service Pipelines:** Enforce **TLS 1.3** on source endpoints, land data into an isolated CMEK staging bucket inside a **VPC-SC** perimeter, and validate SHA-256/CRC32C checksums before promotion to Tier-0 lakes.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Target Window | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/QA buckets, CI/CD `gcloud storage` migration, Storage Batch Operations test | Tier 2 | Q1 2027 (Weeks 1–3) | Enable Cloud KMS Autokey on Dev folder; validate `gcloud storage` TLS 1.3 + `X25519MLKEM768`; test `signBlob` Signed URL refactor and Bucket Lock behavior. |
| **Wave 1 (Hygiene & Identity)** | All projects — UBLA, PAP, HMAC & static SA key retirement | Tier 1/2 | Q1 2027 (Weeks 4–8) | Enable UBLA + PAP on all non-public buckets; retire legacy `gsutil` scripts and HMAC keys; migrate Signed URL generators to IAM `signBlob` with $\le$ 1h TTL. |
| **Wave 2 (High-Value Data Lakes)** | Operational lakes, Spark/Dataproc staging buckets, DB backup buckets | Tier 1 | Q1–Q2 2027 | Apply default CMEK + 365-day KMS rotation; rewrite CSEK objects to CMEK; upgrade Hadoop GCS connectors & Python/Java/Go SDKs. |
| **Wave 3 (Crown Jewels & WORM Archives)** | Tier-0 PII/PHI lakes, BigLake buckets, financial/audit WORM archives | Tier 0 | Q1–Q3 2027 | Enforce HSM CMEK (90-day rotation), VPC-SC + `restricted.googleapis.com`, Bucket Lock / Object Retention Lock, Storage Batch Operations CMEK re-wrap, and Org Policy `restrictNonCmekServices`. |

### 5.2 Downtime & Maintenance Requirements

- **Enabling Default CMEK, PAP, Soft Delete, and KMS Rotation:** **Zero downtime** (instant metadata change).
- **Enabling Uniform Bucket-Level Access (UBLA):** **Zero downtime** *after* migrating legacy object ACLs to bucket IAM roles (UBLA has a 90-day reversibility window after enablement before becoming permanent).
- **Re-Encrypting Existing Objects (GMEK/CSEK → CMEK):** **Zero read downtime**—Storage Batch Operations performs atomic object rewrites in place; schedule during off-peak ETL windows to avoid read-modify-write generation conflicts on actively mutated objects.
- **Migrating Signed URLs to `signBlob`:** **Zero downtime** via rolling app deployment (old and new V4 Signed URLs are cryptographically identical format to callers).

### 5.3 Rollback Procedure

1. **UBLA Rollback:** Within 90 days of enabling UBLA, revert if an uninventoried legacy ACL consumer breaks: `gcloud storage buckets update gs://BUCKET_NAME --no-uniform-bucket-level-access`.
2. **CMEK Rollback:** Never disable or destroy the old KMS key version (or legacy CSEK vault secret) for at least **30 days** after a Storage Batch Operations rewrite completes and object readability is verified across BigLake, Spark, and Dataflow consumers.
3. **Bucket Lock Safeguard:** Because Bucket Lock cannot be rolled back, enforce a mandatory **7-day unlocked retention dry-run** (`--retention-period` *without* `lock-retention-policy`) and dual-approval peer review before running `lock-retention-policy`.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Provision HSM Cloud KMS Key (or Autokey) & Bind GCS Service Agent (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
# 1. Create HSM-backed symmetric AES-256 KMS key with 90-day rotation (Tier-0)
gcloud kms keyrings create gcs-pqc-keyring \
  --project=KMS_PROJECT_ID \
  --location=us

gcloud kms keys create gcs-tier0-lake-cmek \
  --project=KMS_PROJECT_ID \
  --location=us \
  --keyring=gcs-pqc-keyring \
  --purpose=encryption \
  --protection-level=hsm \
  --default-algorithm=google-symmetric-encryption \
  --rotation-period=90d \
  --next-rotation-time="2027-03-05T00:00:00Z" \
  --destroy-scheduled-duration=30d

# 2. Retrieve GCS Service Agent for the data project and bind Encrypter/Decrypter
GCS_SA=$(gcloud storage service-agent --project=DATA_PROJECT_ID)
echo "GCS Service Agent: $GCS_SA"

gcloud kms keys add-iam-policy-binding gcs-tier0-lake-cmek \
  --project=KMS_PROJECT_ID \
  --location=us \
  --keyring=gcs-pqc-keyring \
  --member="serviceAccount:${GCS_SA}" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

### Task 4.2: Harden Buckets (CMEK, UBLA, PAP, Soft Delete & WORM Lock) (`PQC-K1`, `PQC-R3`, `PQC-I1`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us/keyRings/gcs-pqc-keyring/cryptoKeys/gcs-tier0-lake-cmek"

# 1. Create a new PQC-compliant Tier-0 data lake / WORM archive bucket
gcloud storage buckets create gs://prod-tier0-lake-us \
  --project=DATA_PROJECT_ID \
  --location=US \
  --uniform-bucket-level-access \
  --public-access-prevention \
  --default-encryption-key="$KMS_KEY" \
  --soft-delete-duration=30d \
  --enable-object-retention

# 2. Harden an existing bucket in place
gcloud storage buckets update gs://existing-tier0-bucket \
  --uniform-bucket-level-access \
  --public-access-prevention \
  --default-encryption-key="$KMS_KEY" \
  --soft-delete-duration=30d

# 3. For compliance/audit log buckets: apply 7-year retention and lock WORM permanently
# (WARNING: IRREVERSIBLE — complete 7-day dry-run before running lock-retention-policy!)
gcloud storage buckets update gs://prod-tier0-audit-worm \
  --retention-period=220752000s

gcloud storage buckets lock-retention-policy gs://prod-tier0-audit-worm
```

**Terraform with Cloud KMS Autokey (`google_kms_key_handle`):**

```hcl
resource "google_kms_key_handle" "gcs_lake_key" {
  provider               = google-beta
  project                = var.data_project_id
  name                   = "gcs-tier0-lake-handle"
  location               = "us"
  resource_type_selector = "storage.googleapis.com/Bucket"
}

resource "google_storage_bucket" "tier0_lake" {
  project                     = var.data_project_id
  name                        = "prod-tier0-lake-us"
  location                    = "US"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"

  encryption {
    default_kms_key_name = google_kms_key_handle.gcs_lake_key.kms_key
  }

  soft_delete_policy {
    retention_duration_seconds = 2592000 # 30 days
  }
}
```

### Task 4.3: Re-Encrypt Existing GMEK or CSEK Objects to CMEK (`PQC-K1`, `PQC-R4`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us/keyRings/gcs-pqc-keyring/cryptoKeys/gcs-tier0-lake-cmek"

# A. Small/medium prefix rewrite (GMEK -> CMEK)
gcloud storage objects update "gs://existing-tier0-bucket/active-partitions/**" \
  --encryption-key="$KMS_KEY"

# B. Migrate CSEK-encrypted objects -> Cloud KMS CMEK (supply base64 CSEK from Vault/Secret Manager)
gcloud storage objects update "gs://legacy-csek-bucket/**" \
  --decryption-keys="$OLD_BASE64_CSEK_KEY" \
  --encryption-key="$KMS_KEY"

# C. Large-scale data lakes (millions of objects): use Cloud Storage Batch Operations
gcloud storage batch-operations jobs create reencrypt-tier0-cmek-job \
  --project=DATA_PROJECT_ID \
  --bucket=existing-tier0-bucket \
  --included-object-prefixes="curated/,pii/" \
  --rewrite-object-kms-key="$KMS_KEY"
```

### Task 4.4: Eliminate Static RSA JSON Keys for V4 Signed URLs (`PQC-I1`)

**Python SDK — Keyless V4 Signed URL via IAM Credentials `signBlob` (Zero Static RSA JSON Keys):**

```python
import datetime
import google.auth
from google.auth.transport import requests
from google.cloud import storage

def generate_keyless_signed_url(bucket_name: str, blob_name: str) -> str:
    # Uses Workload Identity / GCE metadata / ADC — NO static JSON private key file!
    credentials, project_id = google.auth.default()
    auth_req = requests.Request()
    credentials.refresh(auth_req)

    client = storage.Client(project=project_id, credentials=credentials)
    blob = client.bucket(bucket_name).blob(blob_name)

    # Strict short TTL (<= 15 min for Tier-0/1) using IAM signBlob API
    return blob.generate_signed_url(
        version="v4",
        expiration=datetime.timedelta(minutes=15),
        method="GET",
        service_account_email=credentials.service_account_email,
        access_token=credentials.token,
    )
```

```bash
# Enforce GCS CMEK Org Policy & disable static HMAC key creation / SA key creation
cat << 'EOF' > /tmp/gcs-cmek-policy.yaml
name: projects/DATA_PROJECT_ID/policies/gcp.restrictNonCmekServices
spec:
  rules:
    - values:
        deniedValues:
          - storage.googleapis.com
EOF
gcloud org-policies set-policy /tmp/gcs-cmek-policy.yaml

# Enforce constraint blocking new user-managed Service Account JSON keys
gcloud org-policies enable-enforce iam.disableServiceAccountKeyCreation --project=DATA_PROJECT_ID
```

### Task 4.5: Post-Implementation Verification (`COMPLIANT` Sign-Off)

```bash
# 1. Verify GFE Cloud Storage endpoint negotiates TLS 1.3 + X25519MLKEM768 (OpenSSL 3.5+)
openssl s_client -connect storage.googleapis.com:443 -tls1_3 -groups X25519MLKEM768 -brief </dev/null
# Expected:
#   Protocol version: TLSv1.3
#   Peer Temp Key: X25519MLKEM768

# 2. Verify bucket configuration (CMEK, UBLA, PAP, WORM)
gcloud storage buckets describe gs://prod-tier0-lake-us \
  --format="yaml(default_kms_key,uniform_bucket_level_access,public_access_prevention,retention_policy,soft_delete_policy)"

# 3. Verify uploaded object is encrypted with expected CMEK key version (no CSEK)
gcloud storage objects describe gs://prod-tier0-lake-us/test-verify.parquet \
  --format="yaml(kms_key,customer_encryption,crc32c_hash)"

# 4. Verify zero active HMAC keys remain in project
gcloud storage hmac list --project=DATA_PROJECT_ID --filter="state=ACTIVE"
# Expected: empty output
```

---

## 7. Database User & Application Team FAQ

**Q1: We have 5 PB of Parquet/Iceberg files in GCS encrypted with default Google-managed keys (GMEK). Do we have to re-encrypt everything for PQC?**  
**No, not for cryptographic strength alone.** GCS encrypts every object at rest with **AES-256**, which is already quantum-resilient under NIST and NSA CNSA 2.0 standards. You only need to rewrite objects when **governance mandates CMEK** (customer-controlled Cloud KMS keys on Tier-0/1 lakes), when migrating off legacy **CSEK**, or when decrypting legacy **RSA-2048 PGP** files stored inside GCS.

**Q2: Why do we have to stop using `gsutil` and switch to `gcloud storage`?**  
`gsutil` is legacy tooling frequently pinned to older Python/OpenSSL stacks that may fall back to TLS 1.2 or lack hybrid `X25519MLKEM768` support. `gcloud storage` is Google Cloud's modern, high-throughput CLI actively maintained on Google's Domain 1 PQC roadmap.

**Q3: Why is CSEK (Customer-Supplied Encryption Keys) marked Non-Compliant when it uses AES-256?**  
CSEK forces applications to transmit a raw 256-bit key in HTTP headers on every request, provides no Cloud KMS audit trail, supports no automated rotation, blocks Cloud KMS Autokey and several BigLake/Dual-Region features, and increases key-loss blast radius. **Cloud KMS CMEK** gives you the same AES-256 protection with FIPS 140-3 HSM wrapping, full audit logging, and automated rotation.

**Q4: Are GCS V4 Signed URLs broken by quantum computers today?**  
No—Signed URLs protect **authorization integrity** (short-lived access tokens), not long-term data confidentiality (HNDL). Because V4 Signed URLs currently rely on RSA-2048 (`GOOG4-RSA-SHA256`), they are **TRANSITIONAL** until Google Cloud completes Domain 2 PQC signing (end-2028)—**provided** you eliminate static SA JSON private keys (use IAM `signBlob` instead) and keep expiration TTLs short ($\le$ 15–60 minutes).

**Q5: What happens to our Archive/Coldline backups if Cloud KMS rotates our CMEK key every 90 days?**  
Nothing breaks—Cloud KMS keeps previous key versions **ENABLED** for decryption while using the new primary version for new uploads. **Never disable or destroy** historical KMS key versions that still wrap active Archive/Coldline objects, or those objects will become permanently unreadable.

**Q6: We use Bucket Lock (WORM) on our compliance archive. Can we still enable CMEK or rotate keys?**  
Bucket Lock prevents deleting or overwriting objects before retention expires, which means you *cannot* overwrite locked objects in place to change their CMEK key. Always configure `--default-encryption-key` (CMEK) **before** writing objects to a WORM-locked bucket! Cloud KMS key rotation still works cleanly for all *newly written* objects.

**Q7: How does GCS protect against HNDL when transferring data from AWS S3 or on-prem NAS via Storage Transfer Service?**  
Ensure the source endpoint (S3/Azure/HTTPS/on-prem STS agent) enforces **TLS 1.3** and—for on-prem transfers—route STS agent traffic over **Cloud Interconnect with MACsec** or **Cloud VPN** rather than the public internet. Google is upgrading Storage Transfer Service pipelines to full hybrid PQC under Domain 1 (target end-2027).

**Q8: Do our Spark/Dataproc or BigLake jobs need code changes after enabling CMEK on GCS buckets?**  
**No code changes.** You only need to grant `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the Cloud KMS key to the GCS Service Agent (`service-PROJECT_NUMBER@gs-project-accounts.iam.gserviceaccount.com`)—BigLake, BigQuery, Dataflow, and Dataproc read/write CMEK objects transparently once authorized.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP BigQuery & BigLake](bigquery.md)
- [SOP: GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)](analytics-streaming.md)
- [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](memorystore.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](../azure/storage.md)
