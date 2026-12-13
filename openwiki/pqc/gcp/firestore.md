---
type: Runbook
title: "SOP: GCP Cloud Firestore — Post-Quantum Cryptography (PQC) Migration"
description: "All Google Cloud Firestore databases across Native mode, Datastore mode, and Firestore Enterprise Edition with MongoDB compatibility, including Point-in-Time Recovery (PITR), managed Backup Schedules, GCS."
tags: [pqc, gcp, firestore, datastore, mongodb, firebase, sop, security, cryptography, tls, cmek]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: GCP Cloud Firestore — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-GCP-FIRESTORE-PQC-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Google Cloud Firestore databases across **Native mode**, **Datastore mode**, and **Firestore Enterprise Edition with MongoDB compatibility**, including Point-in-Time Recovery (PITR), managed Backup Schedules, **GCS exports/imports**, Cloud/Firebase SDKs, MongoDB wire-protocol drivers, and VPC Service Controls (VPC-SC).  
> **Owners:** Application Platform Engineering, DBRE, Cloud Security Engineering, Mobile/Web Client Teams.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Cloud Firestore is a serverless, globally replicated document database built atop Google's Spanner/Colossus storage stack. It supports three distinct access paradigms—**Firestore Native (gRPC/REST)**, **Datastore mode (gRPC/REST)**, and **Firestore Enterprise with MongoDB compatibility (MongoDB wire protocol over TLS + `SCRAM-SHA-256`)**—plus direct mobile/browser access via Firebase SDKs.

### Shared Responsibility Matrix (Cloud Firestore)

| Cryptographic Layer | Google Cloud Responsibility | Customer (Data Platform Owner) Responsibility |
| :--- | :--- | :--- |
| **Document Storage, Indexes, PITR & Managed Backups (At Rest)** | Encrypts all documents, indexes, PITR logs, and managed backups with **AES-256** envelope encryption. | Provisions **CMEK** (`--kms-key-name` in matching regional or multi-region `us`/`europe` location) at database creation; enforces CMEK + Bucket Lock on **GCS export buckets** (exports do *not* inherit Firestore CMEK!). |
| **Multi-Region Replication** | Protects internal multi-region (`nam5`, `eur3`) replication using Google's **quantum-confidential ALTS** (completed 2025). | Selects compliant regional/multi-region residency and matching KMS key locations. |
| **Client-to-Firestore Transport (gRPC, REST, MongoDB Wire)** | Terminates TLS 1.3 (and hybrid `X25519MLKEM768` on Google Front End / `firestore.googleapis.com` & MongoDB-compatible endpoints). | Upgrades server Cloud SDKs, Firebase Mobile/Web SDKs, and MongoDB drivers to PQC-capable TLS 1.3 stacks; enforces `tls=true` + strict cert validation (`tlsInsecure=false`) in MongoDB connection strings; enforces VPC-SC for server workloads. |
| **Authentication & Authorization** | Manages Cloud IAM, Firebase Auth / Identity Platform (OIDC/JWT), Firestore Security Rules, and `SCRAM-SHA-256` for MongoDB-compatible access. | Eliminates static JSON SA keys, hardens Firestore Security Rules (zero open `allow read, write: if true;`), enforces `authMechanism=SCRAM-SHA-256` (or IAM/OIDC) and credential rotation for MongoDB-compatible users. |
| **Application / Field-Level Encryption** | N/A (opaque document fields). | Encrypts Tier-0 PII/PHI fields client-side using Google Tink HPKE / AES-256-GCM (or MongoDB CSFLE/Queryable Encryption patterns) wrapped by Cloud KMS symmetric or `ML-KEM-1024` KEKs. |

### Google Cloud 2026–2029 PQC Roadmap Context (December 2026 Snapshot)

- **Cloud KMS PQC (GA in 2026):** `ML-KEM`, `ML-DSA`, and `SLH-DSA` are GA in Cloud KMS. Firestore CMEK uses Cloud KMS **256-bit symmetric AES** keys (Software or Cloud HSM), fulfilling `PQC-R1` and `PQC-K1` today.
- **Quantum-Confidential ALTS (Completed 2025):** All internal Firestore storage and multi-region replication traffic is natively quantum-confidential (`PQC-T4` **COMPLIANT**).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Google Front End endpoints (`firestore.googleapis.com`, `datastore.googleapis.com`, and Enterprise MongoDB-compatible endpoints) negotiate TLS 1.3 with hybrid `X25519MLKEM768` for modern browsers (Chrome/Edge/Firefox/Safari), Go 1.24+, BoringSSL, and OpenSSL 3.5+ clients.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Cloud IAM, Firebase Auth / Identity Platform JWT signing, and Google PKI transition to NIST PQC signatures (`ML-DSA`/Merkle Tree Certificates) by end-2028.

> **Two Critical Firestore CMEK Caveats:**
> 1. **Creation-Time Only:** CMEK (`--kms-key-name`) can **only** be enabled when creating a Firestore database; existing non-CMEK databases require creating a new CMEK database and migrating data via export/import or dual-write.
> 2. **GCS Exports Do NOT Inherit Firestore CMEK:** Running `gcloud firestore export gs://<bucket>` encrypts the exported files using the **destination GCS bucket's** encryption configuration—not Firestore's CMEK key. Always enforce CMEK + Bucket Lock on export buckets.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Cloud Firestore Implementation Area | COMPLIANT | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | Transport Protocol | Native/Datastore gRPC & REST and Enterprise MongoDB-compatible endpoints negotiate **TLS 1.3 + hybrid `X25519MLKEM768`** via modern SDKs/browsers/MongoDB drivers; MongoDB URIs explicitly enforce `tls=true`. | Classical TLS 1.3 over Private Google Access / PSC (VPC-SC for backend services) while upgrading legacy mobile OS targets or older backend SDKs to OpenSSL 3.5+ / Go 1.24+ (Domain 1 end-2027). | Legacy SDKs/OS runtimes negotiating TLS 1.2, Firestore Emulator accidentally targeted in prod, or MongoDB URIs missing `tls=true`. |
| **PQC-T2** | Certificate Validation | Full hostname & Google root CA verification enabled across Cloud SDKs, Firebase SDKs, and MongoDB drivers (`tlsAllowInvalidCertificates=false`, `tlsAllowInvalidHostnames=false`). | None — bypassing TLS validation is never permitted. | MongoDB URIs passing `tlsInsecure=true` or `tlsAllowInvalidCertificates=true`, or custom HTTP/gRPC clients disabling cert checks. |
| **PQC-T3** | Client Drivers & SDKs | **Server SDKs (2026+):** Go 1.24+, Java (`google-cloud-firestore` + BoringSSL PQC / JDK 24+), Node.js 22/24+ (OpenSSL 3.5+), Python (`grpcio` BoringSSL PQC). **MongoDB Drivers (2026+):** PyMongo 4.10+, Node `mongodb` 6.10+, Java Sync 5.2+ on OpenSSL 3.5+ / JDK 24+. **Firebase Mobile/Web:** iOS 18+/Android 14+ Conscrypt PQC + modern Chrome/Safari/Firefox. | Current-gen 2025+ Cloud/Firebase/MongoDB drivers enforcing TLS 1.3 + strict cert validation while upgrading OS/crypto providers to hybrid `ML-KEM`. | EOL Firebase SDKs, legacy Datastore v1beta clients, Node < 18 / Python < 3.9 on OpenSSL 1.1.1, or MongoDB drivers < 4.x incapable of TLS 1.3 / `SCRAM-SHA-256`. |
| **PQC-T4** | Multi-Region Replication | Managed Firestore replication (`nam5`, `eur3`) runs over Google's **quantum-confidential ALTS** (`COMPLIANT`). | N/A for internal replication; Eventarc / Cloud Functions triggers run over Google internal fabric. | Unencrypted downstream sync pipelines (e.g., plaintext webhooks triggered by Firestore writes). |
| **PQC-T5** | GCS Exports & External Feeds | `gcloud firestore export` targets CMEK-encrypted GCS buckets over Google internal fabric; B2B partner feeds use OpenSSH 9.9+ (`mlkem768x25519-sha256`). | SFTP via modern ECDH + AES-256-GCM to CMEK GCS staging with OpenSSH PQC cutover plan. | Exporting Firestore data to public/unencrypted GCS buckets or RSA-2048 PGP partner drops. |
| **PQC-R1** | Storage Symmetric Cipher | AES-256 across all documents, indexes, PITR, and managed backups. | None — AES-256 is default in Firestore. | Client-side AES-128 field encryption or unencrypted offline local cache on unmanaged devices for Tier-0 PHI/PII. |
| **PQC-R2** | Hashing & Password Auth | Enterprise MongoDB-compatible access enforces **`authMechanism=SCRAM-SHA-256`** (or IAM/OIDC); application integrity checks use SHA-384/512. | `SCRAM-SHA-256` (MongoDB wire standard, uses SHA-256) where IAM auth is not yet supported by the driver. | Legacy `SCRAM-SHA-1` attempts, weak unsalted hashes stored in Firestore user docs, or MD5/SHA-1 integrity checks. |
| **PQC-R3** | Backups, PITR & GCS Exports | Database CMEK + PITR + automated **Backup Schedules** (inheriting CMEK); manual GCS export buckets separately enforce **CMEK + Bucket Lock WORM**. | Google-managed AES-256 on Tier 2 dev/ephemeral databases; CMEK + backup schedules mandated for Tier 0/1. | Tier 0/1 databases without CMEK, missing Backup Schedules/PITR, or GCS exports landing in Google-managed/mutable buckets. |
| **PQC-R4** | Field / App-Layer Encryption | Tier-0 PII/PHI fields encrypted client-side via Tink HPKE / AES-256-GCM wrapped by Cloud KMS symmetric AES-256 or `ML-KEM-1024` KEKs. | AES-256 client-side field encryption using KMS RSA-3072+ KEK queued for symmetric/`ML-KEM` re-wrap. | Plaintext Tier-0 regulated fields where CLE is mandated, AES-128 CLE, or encryption keys stored in Firestore config documents. |
| **PQC-K1** | KEK Wrapping Mechanism | Cloud KMS `GOOGLE_SYMMETRIC_ENCRYPTION` (256-bit AES) CMEK configured via `--kms-key-name` in matching regional or multi-region (`us`/`europe`) KMS location. | None required — symmetric AES-256 CMEK is GA today. | Hard-coded client-side keys or RSA-2048 wrapping for app-layer DEKs. |
| **PQC-K2** | KMS / HSM Hardware Readiness | Cloud KMS Software or FIPS 140-3 Level 3 Cloud HSM (`--protection-level=hsm`) with Cloud KMS PQC GA. | Cloud KMS Software keys on Tier 1/2; Cloud HSM mandated for Tier 0. | Unvalidated external keystores. |
| **PQC-K3** | Automated Key Rotation | Cloud KMS rotation $\le$ 90 days (Tier 0) or $\le$ 365 days (Tier 1/2); quarterly restore test from CMEK managed backup into staging DB. | Annual rotation with documented restore test runbook. | Rotation unset (`rotationPeriod = null`), unverified Firestore Service Agent KMS IAM binding, or untested restore. |
| **PQC-K4** | BYOK / HYOK Key Import | Cloud KMS quantum-safe key import or Cloud EKM over VPC with TLS 1.3. | `RSA_OAEP_4096_SHA256_AES_256` import ceremony with scheduled re-key. | SHA-1 key imports or shared prod/non-prod keys. |
| **PQC-I1** | Database & Platform Auth | Server apps use **Cloud IAM + Workload Identity** (zero static JSON keys); mobile/web apps use **Firebase Auth / Identity Platform + App Check + strict Security Rules**; MongoDB-compatible access uses **`SCRAM-SHA-256`** rotated $\le$ 90 days (or IAM auth). | Short-lived IAM / Firebase OIDC JWTs (Domain 2 PQC track, end-2028) + rotated MongoDB `SCRAM-SHA-256` secrets in Secret Manager. | Static JSON SA keys, open Firestore Security Rules (`if true`), shared unrotated MongoDB passwords, or missing App Check on public mobile/web apps. |
| **PQC-I2** | PKI & Certificate Hierarchy | Google-managed `firestore.googleapis.com` & MongoDB-endpoint PKI (Domain 2 PQC / Merkle Tree Cert track). | Same as Compliant (tracked under Google Domain 2 end-2028). | Hard-coded certificate pinning inside mobile apps that breaks Google PKI/PQC certificate rotation! |
| **PQC-I3** | Artifact & Code Signing | Backend containers, Cloud Functions, and mobile app binaries signed via Binary Authorization / Cosign / Play & Apple App Signing (`ML-DSA` track). | SHA-256 checksums + Cosign ECDSA P-384 in CI/CD. | Unsigned backend images or unchecked third-party Firebase/MongoDB SDK packages. |
| **PQC-I4** | Audit Logs & Non-Repudiation | Cloud Audit Logs (Admin Activity + Data Access `DATA_READ`/`DATA_WRITE`) routed to CMEK WORM GCS Bucket Lock archive. | Cloud Audit Logs exported to WORM GCS bucket. | Data Access logs disabled on Tier 0/1 Firestore databases or mutable audit log retention. |
| **PQC-A1** | Zero Hard-Coded Crypto | Terraform manages Firestore databases, CMEK, backup schedules, and Security Rules; zero hard-coded TLS ciphers or cert pins in mobile/backend code. | Partial IaC with quarterly CBOM audits. | Hard-coded TLS 1.2 overrides, mobile cert pinning, or custom JS/Dart crypto helpers. |
| **PQC-A2** | Document & Field Sizing | Firestore supports up to 1 MiB per document (plenty for 16 KB–64 KB PQC certs/signatures); ensure Security Rules (`request.resource.data.<field>.size()`) and schema validators do not enforce $\le$ 4 KB caps on cert/signature fields. | Security Rules & MongoDB JSON Schema validators audited for field-length limits. | Security Rules or MongoDB `$jsonSchema` `maxLength: 2048` rules that reject PQC certs/signatures. |
| **PQC-A3** | Vendor & SDK Governance | GCP PQC milestones, Firebase SDK releases, and MongoDB driver PQC roadmaps tracked quarterly. | Mobile/web minimum OS support policy aligned to TLS 1.3 / hybrid `ML-KEM` support. | Maintaining legacy mobile app minimum OS targets (e.g., Android < 10 / iOS < 13) incapable of TLS 1.3. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Inventory All Firestore Databases (Mode, Edition, CMEK, PITR, Backup Schedules)

```bash
PROJECT_ID="your-gcp-project"

# 1. List all Firestore databases with type (Native/Datastore), edition (Standard/Enterprise), CMEK, and PITR
gcloud firestore databases list \
  --project="${PROJECT_ID}" \
  --format="table(
    name.basename():label=DATABASE,
    locationId:label=LOCATION,
    type:label=MODE,
    databaseEdition:label=EDITION,
    cmekConfig.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=ENC,
    pointInTimeRecoveryEnablement:label=PITR,
    deleteProtectionState:label=DEL_PROT
  )"

# 2. Export full JSON metadata including MongoDB compatibility & active KMS key versions
gcloud firestore databases list --project="${PROJECT_ID}" --format=json \
  | jq '[.[] | {
      database: (.name | split("/")[-1]),
      location: .locationId,
      mode: .type,
      edition: (.databaseEdition // "STANDARD"),
      mongodb_compatible: (.mongodbCompatibleDataAccessMode // "DISABLED"),
      cmek_key: (.cmekConfig.kmsKeyName // "NONE"),
      active_kms_versions: (.cmekConfig.activeKeyVersion // []),
      pitr: .pointInTimeRecoveryEnablement
    }]'

# 3. Audit managed backup schedules & existing backups per database
for db in $(gcloud firestore databases list --project="${PROJECT_ID}" --format="value(name.basename())"); do
  echo "=== Database: ${db} ==="
  gcloud firestore backups schedules list --project="${PROJECT_ID}" --database="${db}" \
    --format="table(name.basename(),retention,dailyRecurrence,weeklyRecurrence)"
  gcloud firestore backups list --project="${PROJECT_ID}" --location="-" \
    --format="table(name.basename(),database.basename(),state,expireTime)"
done
```

### 3.2 Audit Endpoints, GCS Export Buckets, MongoDB URIs, Security Rules & Static SA Keys

```bash
# 1. Verify hybrid PQC TLS 1.3 support on Firestore gRPC/REST endpoint
openssl s_client -connect firestore.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key|Verify return code'

# 2. Scan application repos for insecure MongoDB URIs (missing tls=true, tlsInsecure=true, SCRAM-SHA-1)
grep -rnE 'mongodb(\+srv)?://.*(tls=false|ssl=false|tlsInsecure=true|tlsAllowInvalid|SCRAM-SHA-1)' /path/to/repos 2>/dev/null

# 3. Audit GCS buckets used for Firestore exports for CMEK & Bucket Lock WORM (PQC-R3)
for bucket in gs://your-firestore-export-bucket; do
  gcloud storage buckets describe "${bucket}" \
    --format="yaml(name,location,default_kms_key,retention_policy)"
done

# 4. Check Data Access Audit Logs for firestore.googleapis.com & datastore.googleapis.com
gcloud projects get-iam-policy "${PROJECT_ID}" --format=json \
  | jq '.auditConfigs[]? | select(.service=="firestore.googleapis.com" or .service=="datastore.googleapis.com" or .service=="allServices")'

# 5. Detect static user-managed JSON keys on service accounts with Datastore/Firestore roles (PQC-I1)
for sa in $(gcloud projects get-iam-policy "${PROJECT_ID}" --flatten="bindings[]" \
  --filter="bindings.role:(roles/datastore OR roles/firebase)" --format="value(bindings.members)" \
  | grep "^serviceAccount:" | sed 's/serviceAccount://' | sort -u); do
  gcloud iam service-accounts keys list --iam-account="${sa}" --managed-by=user \
    --format="table(name.basename(),validAfterTime,validBeforeTime)" 2>/dev/null
done
```

### 3.3 Required CBOM Output Fields

`database_id`, `gcp_project`, `location`, `mode` (`FIRESTORE_NATIVE` | `DATASTORE_MODE`), `edition` (`STANDARD` | `ENTERPRISE`), `mongodb_compatible`, `mosca_tier`, `cmek_enabled`, `kms_key_path`, `kms_protection_level`, `kms_rotation_days`, `pitr_enabled`, `backup_schedule_configured`, `gcs_export_bucket_cmek`, `sdk_and_driver_versions`, `static_sa_keys_count`, `vpc_sc_protected`, `data_access_logs_enabled`, `compliance_status`, `open_controls`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovered Finding | Failed Control | Severity | Remediation Action | Blast Radius & Compatibility Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| Tier 0/1 database uses Google-managed encryption (non-CMEK) | `PQC-R3`, `PQC-K1` | **High (P1)** | **Caveat:** CMEK is **creation-time only**. Provision a new CMEK-enabled named database (`--kms-key-name`), migrate via `gcloud firestore export` → `import` (or dual-write), and cut over apps. | Multi-region DBs (`nam5`/`eur3`) **require** a multi-region KMS key in `us`/`europe` respectively (not single-region KMS keys). Note `(default)` DB cannot be renamed—apps must point to the new named DB ID or perform an export/recreate window. |
| GCS export bucket lacks CMEK or Bucket Lock | `PQC-R3` | **High (P1)** | Configure default CMEK KMS key and Retention Policy / Bucket Lock on export GCS buckets; re-copy legacy archives. | GCS bucket location must match its KMS key location; Firestore Service Agent needs `roles/storage.objectAdmin` on the bucket. |
| MongoDB-compatible URIs missing `tls=true` or `authMechanism=SCRAM-SHA-256` | `PQC-T1`, `PQC-T2`, `PQC-R2` | **Critical (P0)** | Update all MongoDB connection strings to enforce `tls=true&authMechanism=SCRAM-SHA-256` and remove `tlsInsecure`/`tlsAllowInvalidCertificates`. | Upgrade legacy MongoDB drivers (< 4.x) that lack `SCRAM-SHA-256` or TLS 1.3 support before cutover. |
| Legacy backend SDKs (Node < 18, Python on OpenSSL 1.1.1, Java 8/11) or mobile cert pinning | `PQC-T1`, `PQC-T3`, `PQC-I2` | **High (P0)** | Upgrade backend runtimes & Cloud SDKs (Go 1.24+, Node 22/24+, JDK 21/24+, latest `grpcio`); **remove hard-coded certificate pins** in mobile apps. | Hard-coded cert pinning in iOS/Android apps causes immediate production outages when Google rotates certificates during Domain 2 PQC rollout! |
| Static JSON SA keys used by backend services | `PQC-I1` | **Critical (P0)** | Migrate to Workload Identity / Cloud Run attached SA / Workload Identity Federation; delete JSON keys. | Confirm IAM `roles/datastore.user` is bound on the workload SA before deleting keys. |
| Firestore Security Rules or MongoDB `$jsonSchema` cap cert/signature fields at $\le$ 2 KB | `PQC-A2` | **Medium (P2)** | Raise field size bounds in Security Rules / JSON Schema to $\ge$ 65,536 bytes (64 KB). | Zero downtime; deploy via Firebase CLI / CI/CD after unit tests with Firebase Emulator. |

### 4.2 Compensating Controls for Approved `TRANSITIONAL` States

- **Older Mobile Clients (Android/iOS Fleet Tail):** While phasing out legacy mobile OS builds incapable of hybrid `X25519MLKEM768`, enforce minimum TLS 1.3 at the mobile API layer, require **Firebase App Check** (Play Integrity / DeviceCheck), and avoid storing Tier-0 multi-decade secrets unencrypted in client-accessible documents (encrypt Tier-0 fields server-side via Tink + Cloud KMS).
- **IAM & Firebase Auth JWT Signatures (Domain 2, end-2028):** Enforce short-lived OIDC/ID tokens (1-hour TTL), App Check, and VPC-SC on backend service paths while Google completes Domain 2 `ML-DSA` token signing.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Timeline | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/Sandbox Native, Datastore & Enterprise MongoDB-compatible DBs | Weeks 1–2 | CMEK DB creation, PITR, Backup Schedule & restore tested; hybrid TLS 1.3 verified; MongoDB `SCRAM-SHA-256` validated. |
| **Wave 1: Tier 2 (Staging/QA)** | Pre-prod & non-sensitive app databases | Weeks 3–4 | Zero static JSON SA keys; GCS export buckets CMEK + Bucket Lock enforced; Security Rules audited. |
| **Wave 2: Tier 1 (High)** | Enterprise web/mobile operational DBs (3–10 yr) | Q1–Q2 2027 | CMEK cutover complete; backend SDKs & MongoDB drivers upgraded; mobile cert pinning removed. |
| **Wave 3: Tier 0 (Critical)** | Regulated PII/PHI/Financial document stores ($\ge$ 10 yr) | Q1–Q3 2027 | Cloud HSM CMEK active; VPC-SC + Data Access Audit Logs to WORM GCS verified; quarterly CMEK restore drill signed off. |

### 5.2 Downtime & Restart Requirements

| Change Operation | Downtime / Disruption |
| :--- | :--- |
| Upgrading Cloud/Firebase/MongoDB SDKs & switching to Workload Identity | **Zero Firestore downtime** (rolling app deployment) |
| Enabling PITR (`--enable-pitr`), delete protection, and Backup Schedules | **Zero downtime** (`gcloud firestore databases update`) |
| Securing GCS export buckets (CMEK + Bucket Lock) | **Zero Firestore downtime** |
| Migrating non-CMEK database → new CMEK database | **Export/Import window** (typically 10–60 min read-only cutover depending on collection size) OR **zero downtime** using application dual-write + backfill |

### 5.3 Rollback Procedure

1. **SDK / MongoDB Driver Upgrade Regression:** Roll back Kubernetes/Cloud Run revision; verify TLS 1.3 remains enabled (`tls=true`).
2. **CMEK Named-Database Cutover Abort:** Keep the source database intact and read-only for 48 hours after cutover; repoint application `databaseId` config back to the original database if smoke tests fail.
3. **VPC-SC Policy Block:** Switch VPC-SC perimeter to `dry-run` mode while verifying `firestore.googleapis.com` and `cloudkms.googleapis.com` ingress/egress rules.

### 5.4 Change-Window Checklist

- [ ] Cloud KMS key location matches Firestore database location (`us` for `nam5`, `europe` for `eur3`, or identical single region such as `us-central1`).
- [ ] Firestore Service Agent (`service-<PROJECT_NUMBER>@gcp-sa-firestore.iam.gserviceaccount.com`) holds `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the KMS key.
- [ ] GCS export bucket has default CMEK configured and Bucket Lock tested.
- [ ] Mobile app releases have zero hard-coded TLS certificate pins.
- [ ] Pre-cutover managed backup verified (`gcloud firestore backups list`).

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision Cloud HSM CMEK Key & Bind Firestore Service Agent (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
PROJECT_ID="your-gcp-project"
PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
# Match KMS location to Firestore DB: e.g., "us-central1" for regional, or "us" for nam5 / "europe" for eur3
KMS_LOCATION="us"
KEYRING="firestore-pqc-kr"
KEY_NAME="firestore-tier0-cmek"

gcloud kms keyrings create "${KEYRING}" --project="${PROJECT_ID}" --location="${KMS_LOCATION}"

gcloud kms keys create "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${KMS_LOCATION}" \
  --keyring="${KEYRING}" \
  --purpose="encryption" \
  --protection-level="hsm" \
  --rotation-period="90d" \
  --next-rotation-time="$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)"

# Create Firestore service identity (idempotent) and bind KMS permission
gcloud beta services identity create --service=firestore.googleapis.com --project="${PROJECT_ID}"

gcloud kms keys add-iam-policy-binding "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${KMS_LOCATION}" \
  --keyring="${KEYRING}" \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-firestore.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

### Task 2: Create CMEK-Protected Firestore Databases (Native, Datastore & Enterprise MongoDB-Compatible) (`PQC-R1`, `PQC-K1`)

```bash
KMS_KEY="projects/${PROJECT_ID}/locations/${KMS_LOCATION}/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"

# 1. Native Mode database with CMEK, PITR, and delete protection
gcloud firestore databases create \
  --project="${PROJECT_ID}" \
  --database="prod-native-cmek" \
  --location="nam5" \
  --type="firestore-native" \
  --kms-key-name="${KMS_KEY}" \
  --enable-pitr \
  --delete-protection

# 2. Datastore Mode database with CMEK
gcloud firestore databases create \
  --project="${PROJECT_ID}" \
  --database="prod-datastore-cmek" \
  --location="nam5" \
  --type="datastore-mode" \
  --kms-key-name="${KMS_KEY}" \
  --delete-protection

# 3. Enterprise Edition with MongoDB Compatibility + CMEK
gcloud firestore databases create \
  --project="${PROJECT_ID}" \
  --database="prod-mongo-cmek" \
  --location="nam5" \
  --edition="enterprise" \
  --enable-mongodb-compatible-data-access \
  --kms-key-name="${KMS_KEY}" \
  --enable-pitr \
  --delete-protection
```

**Equivalent Terraform Snippet (`google_firestore_database` + Backup Schedule):**

```hcl
resource "google_firestore_database" "prod_native" {
  project                           = var.project_id
  name                              = "prod-native-cmek"
  location_id                       = "nam5"
  type                              = "FIRESTORE_NATIVE"
  point_in_time_recovery_enablement = "POINT_IN_TIME_RECOVERY_ENABLED"
  delete_protection_state           = "DELETE_PROTECTION_ENABLED"

  cmek_config {
    kms_key_name = google_kms_crypto_key.firestore_cmek.id
  }
}

resource "google_firestore_backup_schedule" "daily" {
  project   = var.project_id
  database  = google_firestore_database.prod_native.name
  retention = "2592000s" # 30 days
  daily_recurrence {}
}
```

### Task 3: Configure Automated CMEK Backup Schedules & Hardened GCS Export Bucket (`PQC-R3`)

```bash
# 1. Enable daily automated managed backups (inherits database CMEK)
gcloud firestore backups schedules create \
  --project="${PROJECT_ID}" \
  --database="prod-native-cmek" \
  --recurrence="daily" \
  --retention="30d"

# 2. Enforce CMEK + WORM Retention Policy on GCS bucket used for exports
gcloud storage buckets update "gs://${PROJECT_ID}-firestore-exports" \
  --default-encryption-key="${KMS_KEY}" \
  --retention-period="90d"
gcloud storage buckets update "gs://${PROJECT_ID}-firestore-exports" --lock-retention-period

# 3. Run compliant export to CMEK-protected GCS bucket
gcloud firestore export "gs://${PROJECT_ID}-firestore-exports/export-$(date +%Y%m%d)" \
  --project="${PROJECT_ID}" \
  --database="prod-native-cmek" \
  --async
```

### Task 4: Enforce Hardened MongoDB-Compatible Connection String (`PQC-T1`, `PQC-T2`, `PQC-R2`)

```text
# Compliant Enterprise MongoDB-compatible URI (TLS 1.3 + strict cert validation + SCRAM-SHA-256)
mongodb://<USER>:<SECRET_FROM_SECRET_MANAGER>@<ENDPOINT_UID>.nam5.firestore.goog:443/prod-mongo-cmek?loadBalanced=true&tls=true&authMechanism=SCRAM-SHA-256&retryWrites=false
```

### Task 5: Verification Commands Proving Compliance

```bash
# 1. Confirm CMEK, active KMS key version, PITR, and delete protection
gcloud firestore databases describe \
  --project="${PROJECT_ID}" --database="prod-native-cmek" \
  --format="yaml(type,databaseEdition,cmekConfig,pointInTimeRecoveryEnablement,deleteProtectionState)"

# 2. Confirm automated backup schedule is active
gcloud firestore backups schedules list \
  --project="${PROJECT_ID}" --database="prod-native-cmek" \
  --format="table(name.basename(),retention,dailyRecurrence)"

# 3. Verify hybrid PQC TLS 1.3 negotiation on Firestore endpoint
openssl s_client -connect firestore.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key'

# 4. Verify GCS export bucket has default CMEK + locked retention policy
gcloud storage buckets describe "gs://${PROJECT_ID}-firestore-exports" \
  --format="yaml(default_kms_key,retention_policy)"

# 5. Confirm zero static JSON SA keys on backend Firestore workload service accounts
gcloud iam service-accounts keys list \
  --iam-account="firestore-app@${PROJECT_ID}.iam.gserviceaccount.com" --managed-by=user
# Expected: Listed 0 items.
```

---

## 7. Database User & Application Team FAQ

**Q1: Does migrating to PQC cause downtime for our Firestore apps?**  
Upgrading backend Cloud SDKs, Firebase SDKs, MongoDB drivers, and enabling PITR/Backup Schedules incurs **zero downtime**. Only Tier 0/1 databases originally created *without* CMEK require creating a new CMEK-enabled database and migrating documents (via export/import maintenance window or zero-downtime dual-write).

**Q2: We use Firestore Enterprise with MongoDB compatibility — what must our app team change?**  
Ensure your MongoDB driver is upgraded to a 2026+ release running on OpenSSL 3.5+ / JDK 21–24+ / Go 1.24+, verify your connection string explicitly includes `tls=true&authMechanism=SCRAM-SHA-256` (with **no** `tlsInsecure=true` or `tlsAllowInvalidCertificates=true`), and load credentials from Secret Manager with $\le$ 90-day rotation.

**Q3: Do mobile/web apps using Firebase SDKs need code changes?**  
Mostly no—modern Chrome, Safari, Firefox, iOS 18+, and Android 14+ negotiate TLS 1.3 and hybrid `X25519MLKEM768` automatically against `firestore.googleapis.com`. **However**, if your mobile app uses hard-coded TLS certificate pinning, you **must remove it immediately** so Google's upcoming Domain 2 PQC certificate rollouts do not break your app in the field.

**Q4: Why did our `gcloud firestore export` files not use our Firestore CMEK key?**  
Firestore's managed backups and PITR automatically inherit the database's CMEK key, **but manual exports to Cloud Storage (`gcloud firestore export`) inherit the destination GCS bucket's encryption key instead**. Always configure a default Cloud KMS CMEK key and Bucket Lock retention policy on every GCS export bucket.

**Q5: How does PQC TLS 1.3 impact latency for real-time listeners (`onSnapshot`) and API reads?**  
Virtually zero impact. Firestore Native clients multiplex reads, writes, and real-time listeners over long-lived HTTP/2 gRPC streams; hybrid `X25519MLKEM768` adds < 0.5 ms only once during initial connection setup.

**Q6: Do we need to re-encrypt existing Firestore documents for PQC?**  
No. All Firestore documents and indexes are already encrypted at rest using quantum-resilient **AES-256**. Only Tier-0 PII/PHI fields subject to application-layer encryption policy need client-side Tink AES-256-GCM / `ML-KEM` envelope encryption.

**Q7: Our backend fails with `PERMISSION_DENIED` or `KMS key location mismatch` during CMEK database creation — how do we fix it?**  
1. **`KMS key location mismatch`:** Multi-region Firestore databases (`nam5`, `eur3`) require a multi-region Cloud KMS key in `us` or `europe` respectively (not `us-central1`). Regional Firestore databases require a matching regional KMS key.
2. **`PERMISSION_DENIED`:** Confirm `service-<PROJECT_NUMBER>@gcp-sa-firestore.iam.gserviceaccount.com` holds `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the KMS key and that VPC-SC permits cross-project KMS access if keys live in a central security project.

---

## See Also

- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP AlloyDB for PostgreSQL](alloydb.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](cloud-sql.md)
- [SOP: GCP Cloud Spanner](spanner.md)
- [SOP: GCP Cloud Bigtable](bigtable.md)
