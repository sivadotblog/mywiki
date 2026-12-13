---
type: Runbook
title: "SOP: GCP Cloud Bigtable — Post-Quantum Cryptography (PQC) Migration"
description: "All Google Cloud Bigtable instances, SSD/HDD clusters, multi-cluster replication profiles, managed Backups, Change Streams, VPC Service Controls (VPC-SC) perimeters, DirectPath, and client libraries (Java, Go."
tags: [pqc, gcp, bigtable, cloud-bigtable, hbase, sop, security, cryptography, tls, cmek, vpc-sc]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: GCP Cloud Bigtable — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-GCP-BIGTABLE-PQC-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Google Cloud Bigtable instances, SSD/HDD clusters, multi-cluster replication profiles, managed Backups, Change Streams, **VPC Service Controls (VPC-SC)** perimeters, **DirectPath**, and client libraries (**Java, Go, Python, Node.js, C++, and Apache HBase 1.x/2.x Bigtable Java clients**).  
> **Owners:** Database Reliability Engineering (DBRE), Data Platform Engineering, Cloud Security Engineering.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Cloud Bigtable is a petabyte-scale, low-latency wide-column NoSQL database built on Google's Colossus storage layer and accessed exclusively via **gRPC over HTTP/2** (`bigtable.googleapis.com`) or **DirectPath** (including through the Apache HBase Java client wrapper, which translates HBase API calls directly into gRPC).

### Shared Responsibility Matrix (Cloud Bigtable)

| Cryptographic Layer | Google Cloud Responsibility | Customer (Data Platform Owner) Responsibility |
| :--- | :--- | :--- |
| **Storage, Tablet Logs & Backups (At Rest)** | Encrypts all Colossus tablets, WALs, and backups with **AES-256** envelope encryption. | Configures per-cluster **CMEK** (`--kms-key` in matching region) via Cloud KMS / **Cloud KMS Autokey**; enforces KMS key lifecycle (avoiding the 30-day unavailability deletion rule) and CMEK on GCS export buckets. |
| **Multi-Cluster Replication & Storage RPCs** | Protects all inter-cluster replication and node-to-Colossus traffic using Google's **quantum-confidential ALTS** (completed 2025). | Configures cluster replication topologies and ensures *every* replicated cluster in a Tier 0/1 instance uses regional CMEK. |
| **Client-to-Bigtable Transport (gRPC / DirectPath / TLS)** | Terminates TLS 1.3 (and hybrid `X25519MLKEM768` on Google Front End) and provides **DirectPath** (quantum-confidential ALTS directly from GCE/GKE VMs). | Upgrades native Java/Go/Python/C++ and **HBase (`bigtable-hbase-2.x`)** client libraries & gRPC/BoringSSL/OpenSSL 3.5+ runtimes; enables DirectPath, Private Google Access/PSC, and VPC-SC. |
| **Authentication & Access Control** | Enforces Cloud IAM (instance & table-level IAM) and Workload Identity Federation (no database passwords exist in Bigtable). | Eliminates static JSON service account keys, enforces table-level least-privilege IAM, and enables Data Access Audit Logs (`DATA_READ`/`DATA_WRITE`). |
| **Application / Cell-Level Encryption** | N/A (Bigtable cell values are opaque byte arrays). | Encrypts Tier-0 sensitive cell values client-side with Google Tink HPKE / AES-256-GCM wrapped by Cloud KMS symmetric or `ML-KEM-1024` KEKs. |

### Google Cloud 2026–2029 PQC Roadmap Context (December 2026 Snapshot)

- **Cloud KMS PQC (GA in 2026) & Cloud KMS Autokey:** `ML-KEM`, `ML-DSA`, and `SLH-DSA` are GA in Cloud KMS. Bigtable CMEK uses Cloud KMS **256-bit symmetric AES** keys (Software or FIPS 140-3 Level 3 Cloud HSM) and supports **Cloud KMS Autokey**, achieving `PQC-R1`/`PQC-K1` compliance today.
- **Quantum-Confidential ALTS & DirectPath (Completed 2025):** Internal Bigtable tablet-to-storage RPCs, multi-cluster replication, and GCE/GKE **DirectPath** connections already operate over Google's **quantum-confidential ALTS** (`PQC-T1`/`PQC-T4` **COMPLIANT** inside GCP).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** `bigtable.googleapis.com` supports TLS 1.3 and hybrid `X25519MLKEM768` negotiation for updated BoringSSL / Go 1.24+ / OpenSSL 3.5+ gRPC clients, reaching full Domain 1 coverage by end-2027.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Cloud IAM credentials, VPC-SC attestation tokens, and Binary Authorization transition to NIST `ML-DSA`/`SLH-DSA` by end-2028 ahead of Google's 2029 deadline.

> **Critical Bigtable CMEK Operational Rules:**
> 1. **Zero-Downtime CMEK Migration Pattern:** CMEK cannot be patched onto an existing cluster in place, **but** Bigtable supports zero-downtime migration via multi-cluster replication: add a new CMEK-protected cluster to the same instance → wait for replication sync → switch app profiles → remove the legacy non-CMEK cluster!
> 2. **30-Day Key Inaccessibility Deletion Rule:** If a Bigtable CMEK key is disabled, destroyed, or blocked by IAM/VPC-SC policy for **more than 30 consecutive days**, Google Cloud **permanently deletes** the protected cluster data and backups.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Cloud Bigtable Implementation Area | COMPLIANT | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | Transport Protocol | GCE/GKE workloads use **DirectPath (quantum-confidential ALTS)** OR gRPC/TLS 1.3 negotiating hybrid `X25519MLKEM768` against `bigtable.googleapis.com` over PSC / Private Google Access. | Classical TLS 1.3 over Private Google Access / PSC inside a VPC-SC perimeter while upgrading legacy HBase/Java/Python clients to BoringSSL PQC / OpenSSL 3.5+ (Domain 1 end-2027). | Legacy gRPC / HBase clients negotiating TLS 1.2, or Tier 0 Bigtable API traffic traversing public internet without VPC-SC. |
| **PQC-T2** | Certificate Validation | Default Google Trust Services root bundle with strict hostname verification in gRPC / `bigtable-hbase-2.x` clients. | None — custom trust-all SSL handlers are strictly prohibited. | Overriding Netty `SslContext` with `InsecureTrustManagerFactory` or disabling cert validation in HBase/Hadoop jobs. |
| **PQC-T3** | Client Drivers & SDKs | Native clients (2026+): Go (`cloud.google.com/go/bigtable` on Go 1.24+), Java (`google-cloud-bigtable` + `grpc-netty-shaded` BoringSSL PQC / JDK 24+), Python (`google-cloud-bigtable` + `grpcio` BoringSSL PQC), **HBase** `bigtable-hbase-2.x` (latest 2026+ release on JDK 21/24+). | Current-gen native & `bigtable-hbase-2.x` clients running TLS 1.3 + DirectPath on GCE/GKE, queued for runtime hybrid `ML-KEM` update. | EOL **`bigtable-hbase-1.x`** on JDK 8/11, legacy `grpc-netty` with OpenSSL 1.1.1, or unmaintained Python/Go Bigtable SDKs incapable of TLS 1.3. |
| **PQC-T4** | Inter-Cluster Replication | Managed multi-cluster replication runs natively over Google's **quantum-confidential ALTS** (`COMPLIANT`). | N/A for internal Bigtable replication; Dataflow Change Stream pipelines over private VPC TLS 1.3. | Unencrypted downstream sinks (e.g., plaintext Kafka/Hadoop connectors fed by Bigtable Change Streams). |
| **PQC-T5** | External Exports / B2B | Dataflow / `cbt` exports directly to CMEK-encrypted GCS buckets inside VPC-SC; external transfers via OpenSSH 9.9+ (`mlkem768x25519-sha256`). | SFTP via modern ECDH + AES-256-GCM to CMEK GCS staging with OpenSSH PQC cutover plan. | Plaintext Hadoop/HBase snapshots exported outside VPC-SC or RSA-2048 PGP drops. |
| **PQC-R1** | Storage Symmetric Cipher | AES-256 across all SSD/HDD clusters, tablets, WALs, and backups. | None — AES-256 is built into Bigtable storage. | Unencrypted local staging exports or AES-128 client-side cell encryption. |
| **PQC-R2** | Hashing & Integrity | SHA-384/512 (or SHA-256 where schema-bound) for application row-key salting/MACs and audit checksums; IAM auth removes password hashes. | SHA-256 for deterministic row-key hashing where SHA-384/512 breaks key-space layout. | Using MD5/SHA-1 for cryptographic integrity, auth tokens, or tamper-detection digests inside Bigtable cells. |
| **PQC-R3** | Backups & Exports | Source clusters & inherited Bigtable Backups protected by regional Cloud KMS AES-256 CMEK; GCS export buckets encrypted with CMEK + WORM Bucket Lock. | Google-managed AES-256 on Tier 2 dev/test instances; CMEK mandated on all Tier 0/1 clusters & backups. | Tier 0/1 clusters or backups without CMEK, or Dataflow SequenceFile/Avro exports in non-CMEK mutable GCS buckets. |
| **PQC-R4** | Cell / App-Layer Encryption | Tier-0 sensitive cells encrypted client-side using Google Tink HPKE / AES-256-GCM wrapped by Cloud KMS symmetric AES-256 or `ML-KEM-1024` KEKs. | AES-256 cell encryption with KMS RSA-3072+ KEK queued for symmetric/`ML-KEM` re-wrap. | Plaintext Tier-0 secrets where CLE is required, AES-128 cell encryption, or hard-coded keys in Dataproc/Dataflow jobs. |
| **PQC-K1** | KEK Wrapping Mechanism | Regional Cloud KMS `GOOGLE_SYMMETRIC_ENCRYPTION` (256-bit AES) CMEK configured on every cluster in the instance (optionally via **Cloud KMS Autokey**). | None needed — symmetric AES-256 CMEK is GA today. | Mixed CMEK / non-CMEK clusters in a replicated Tier 0/1 instance or unmanaged local app keys. |
| **PQC-K2** | KMS / HSM Hardware Readiness | Cloud KMS Software or FIPS 140-3 Level 3 Cloud HSM (`--protection-level=hsm`) with Cloud KMS PQC GA. | Cloud KMS Software keys on Tier 1/2; Cloud HSM mandated for Tier 0. | Non-FIPS external keystores. |
| **PQC-K3** | Automated Key Rotation | Cloud KMS rotation $\le$ 90 days (Tier 0) or $\le$ 365 days (Tier 1/2); key availability monitored with P0 alerts (preventing 30-day deletion); quarterly backup restore test. | Annual rotation with documented restore runbook and KMS health alerts. | Unrotated keys, missing KMS key-disable alerts (risking 30-day permanent data wipe), or untested backup restore. |
| **PQC-K4** | BYOK / HYOK Key Import | Cloud KMS quantum-safe key import or Cloud EKM over VPC with TLS 1.3. | `RSA_OAEP_4096_SHA256_AES_256` import ceremony with scheduled re-key. | SHA-1 key imports or prod/non-prod key reuse. |
| **PQC-I1** | Platform & Data Auth | Cloud IAM + Workload Identity / Workload Identity Federation with table-level IAM policies; zero static JSON SA keys. | Short-lived IAM tokens (Domain 2 PQC track, end-2028) + VPC-SC perimeter isolation. | Static JSON service account key files (`GOOGLE_APPLICATION_CREDENTIALS`) distributed to Dataproc/Hadoop/GKE nodes, or overly broad `roles/bigtable.admin` on apps. |
| **PQC-I2** | PKI & Certificate Hierarchy | Google-managed `bigtable.googleapis.com` PKI (Domain 2 PQC / Merkle Tree Cert track); zero manual cert management. | Same as Compliant (tracked under Google Domain 2 end-2028). | Pinned legacy root certificates hardcoded inside Java `cacerts` / HBase client truststores. |
| **PQC-I3** | Artifact & Code Signing | Dataproc/Dataflow/GKE images and HBase shaded JARs verified via Binary Authorization / Maven checksums / Cosign (`ML-DSA` track). | SHA-256 checksum & Cosign ECDSA P-384 signing in CI/CD. | Unverified shaded HBase/Netty JARs downloaded over untrusted mirrors or unsigned container images. |
| **PQC-I4** | Audit Logs & Non-Repudiation | Cloud Audit Logs (Admin Activity + Data Access `DATA_READ`/`DATA_WRITE` + VPC-SC Policy Denied + Cloud KMS usage logs) exported to CMEK WORM GCS Bucket Lock. | Cloud Audit Logs + KMS logs exported to WORM GCS bucket. | Data Access logs disabled on Tier 0/1 instances or mutable log storage. |
| **PQC-A1** | Zero Hard-Coded Crypto | Terraform / Autokey controls all clusters, CMEK keys, and VPC-SC; zero hard-coded cipher/TLS overrides in HBase/gRPC configs. | Partial IaC with quarterly automated CBOM scans. | Hard-coded `hbase-site.xml` TLS/cipher overrides or embedded JSON credentials. |
| **PQC-A2** | Schema & Buffer Sizing | Bigtable cells natively support up to 10 MB per cell (100 MB per row); verify application protobuf/Avro/JSON deserializers and gRPC `maxInboundMessageSize` accommodate 16 KB–64 KB PQC certs/signatures. | App deserializers audited for fixed byte-array limits. | Application serialization buffers or row-key/metadata schemas capping certs/signatures at $\le$ 2 KB. |
| **PQC-A3** | Vendor & Ecosystem Governance | GCP PQC roadmap and Apache HBase / Hadoop / Spark connector compatibility tracked quarterly. | Tier-0 Spark/Dataproc HBase connector dependencies audited for JDK 21+ / BoringSSL PQC. | Retaining EOL HBase 1.x / Hadoop 2.x clusters unable to upgrade off JDK 8 / TLS 1.2. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Inventory Bigtable Instances, Clusters, CMEK, App Profiles & Backups

```bash
PROJECT_ID="your-gcp-project"

# 1. List all Bigtable instances
gcloud bigtable instances list --project="${PROJECT_ID}" \
  --format="table(name.basename():label=INSTANCE,displayName,state,type)"

# 2. Audit every cluster's zone, storage type, and CMEK encryption status
for inst in $(gcloud bigtable instances list --project="${PROJECT_ID}" --format="value(name.basename())"); do
  echo "=== Instance: ${inst} ==="
  gcloud bigtable clusters list --project="${PROJECT_ID}" --instances="${inst}" \
    --format="table(
      name.basename():label=CLUSTER,
      location.basename():label=ZONE,
      defaultStorageType:label=STORAGE,
      encryptionConfig.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=ENC,
      encryptionConfig.kmsKeyName:label=KMS_KEY
    )"

  echo "--- App Profiles (${inst}) ---"
  gcloud bigtable app-profiles list --project="${PROJECT_ID}" --instance="${inst}" \
    --format="table(name.basename(),singleClusterRouting.clusterId,multiClusterRoutingUseAny)"

  echo "--- Backups (${inst}) ---"
  gcloud bigtable backups list --project="${PROJECT_ID}" --instance="${inst}" --cluster="-" \
    --format="table(name.basename(),sourceTable.basename(),encryptionInfo.encryptionType,encryptionInfo.kmsKeyVersion,expireTime)"
done
```

### 3.2 Audit Client Libraries (Native & HBase), VPC-SC, Audit Logs & Static SA Keys

```bash
# 1. Verify hybrid PQC TLS 1.3 support on Bigtable endpoint (from OpenSSL 3.5+ host)
openssl s_client -connect bigtable.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key|Verify return code'

# 2. Scan Java/Maven/Gradle repos or running Dataproc/GKE workloads for legacy bigtable-hbase-1.x or old grpc-netty
find /path/to/repos -name "pom.xml" -o -name "build.gradle*" \
  | xargs grep -HnE 'bigtable-hbase-1\.|google-cloud-bigtable|grpc-netty-shaded|tcnative' 2>/dev/null

# 3. Check VPC Service Controls perimeters protecting bigtable.googleapis.com
gcloud access-context-manager perimeters list \
  --policy="$(gcloud access-context-manager policies list --format='value(name)' | head -n1)" \
  --format="json(name,status.restrictedServices,status.resources)" \
  | jq '[.[] | select(.status.restrictedServices[]? == "bigtable.googleapis.com")]'

# 4. Verify Data Access Audit Logs for bigtable.googleapis.com
gcloud projects get-iam-policy "${PROJECT_ID}" --format=json \
  | jq '.auditConfigs[]? | select(.service=="bigtable.googleapis.com" or .service=="allServices")'

# 5. Detect static user-managed JSON keys on service accounts holding Bigtable IAM roles (PQC-I1)
for sa in $(gcloud projects get-iam-policy "${PROJECT_ID}" --flatten="bindings[]" \
  --filter="bindings.role:roles/bigtable" --format="value(bindings.members)" | grep "^serviceAccount:" | sed 's/serviceAccount://' | sort -u); do
  gcloud iam service-accounts keys list --iam-account="${sa}" --managed-by=user \
    --format="table(name.basename(),validAfterTime,validBeforeTime)" 2>/dev/null
done
```

### 3.3 Required CBOM Output Fields

`instance_id`, `cluster_id`, `gcp_project`, `zone`, `mosca_tier`, `storage_type`, `cmek_enabled`, `kms_key_path`, `kms_protection_level`, `kms_rotation_days`, `backups_cmek_status`, `client_sdk_types` (`native-java` | `native-go` | `native-python` | `hbase-1.x` | `hbase-2.x`), `directpath_enabled`, `vpc_sc_protected`, `data_access_logs_enabled`, `static_sa_keys_count`, `compliance_status`, `open_controls`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovered Finding | Failed Control | Severity | Remediation Action | Blast Radius & Compatibility Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| Tier 0/1 cluster uses `GOOGLE_MANAGED` encryption | `PQC-R3`, `PQC-K1` | **High (P1)** | **Zero-downtime CMEK migration:** Create a new CMEK-enabled cluster in the same instance (matching regional KMS key) → wait for replication sync → repoint app profiles → delete legacy non-CMEK cluster. | Temporarily doubles cluster node/storage billing during replication sync; verify single-cluster routing profiles before removing the old cluster. |
| Legacy `bigtable-hbase-1.x` on JDK 8/11 or old `grpcio` on OpenSSL 1.1.1 | `PQC-T1`, `PQC-T3` | **Critical (P0)** | Upgrade HBase apps to **`bigtable-hbase-2.x` (2026+)** on JDK 21/24+ with shaded BoringSSL PQC (`grpc-netty-shaded`); upgrade Go to 1.24+ and Python `grpcio` to 1.70+. | HBase 1.x → 2.x involves minor Java API adjustments (`Table`, `Admin` interfaces) and Dataproc image upgrades; test in Wave 0 Canary first. |
| GCE/GKE clients not using DirectPath | `PQC-T1`, `PQC-T4` | **Medium (P1)** | Enable DirectPath in Bigtable client builders (uses Google's **quantum-confidential ALTS** directly over Google's internal fabric). | Requires IPv6 subnet support / GCE metadata access; verify IAM `roles/bigtable.user` and VPC firewall egress to DirectPath VIPs (`34.126.0.0/18`, `2001:4860:8040::/42`). |
| CMEK key resides outside Bigtable's VPC-SC perimeter | `PQC-K1`, `PQC-T1` | **Critical (P0)** | Add explicit VPC-SC ingress/egress rules for `cloudkms.googleapis.com` and the Bigtable service agent **before** enforcing VPC-SC! | **High blast radius:** Blocking Bigtable's access to Cloud KMS blocks all reads/writes immediately and triggers **permanent deletion after 30 days**. |
| Static JSON SA keys on Dataproc / GKE / VM clients | `PQC-I1` | **Critical (P0)** | Migrate to GKE Workload Identity, Dataproc VM Service Account, or Workload Identity Federation; delete JSON keys. | Ensure attached SA has identical table/instance IAM roles before revoking JSON keys. |
| Missing KMS key-disable monitoring / rotation | `PQC-K3` | **High (P1)** | Configure 90-day (Tier 0) or 365-day (Tier 1/2) automated KMS rotation + Cloud Monitoring alert on Cloud KMS `DisableCryptoKeyVersion` / `DestroyCryptoKeyVersion` audit logs. | Protects against accidental trigger of Bigtable's irreversible 30-day CMEK deletion timer. |

### 4.2 Compensating Controls for Approved `TRANSITIONAL` States

- **Legacy On-Prem / Hybrid HBase Workloads Pending JDK 21+ Upgrade:** Route traffic exclusively over Dedicated/Partner Interconnect + Private Service Connect (`*.p.googleapis.com`) inside a **VPC-SC** perimeter, enforcing TLS 1.3 via an internal Envoy/gRPC proxy running OpenSSL 3.5+ (`X25519MLKEM768`) until the HBase application runtime is upgraded.
- **IAM Authentication Signatures (Domain 2, end-2028):** Combine short-lived Workload Identity tokens with strict table-level IAM bindings and VPC-SC perimeters.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Timeline | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/Test Bigtable instances + Dataproc/HBase sandbox | Weeks 1–2 | Zero-downtime CMEK cluster add/sync/remove rehearsed; DirectPath ALTS verified; `bigtable-hbase-2.x` validated. |
| **Wave 1: Tier 2 (Staging/QA)** | Staging, telemetry, ephemeral feature stores | Weeks 3–4 | 100% Workload Identity (0 JSON keys); VPC-SC dry-run clean (0 KMS/Bigtable denials); Data Access Audit Logs flowing. |
| **Wave 2: Tier 1 (High)** | Operational NoSQL/time-series workloads (3–10 yr) | Q1–Q2 2027 | All clusters CMEK-protected; native & HBase clients upgraded; CMEK backup restore verified. |
| **Wave 3: Tier 0 (Critical)** | Financial, fraud, regulated PII/PHI feature stores ($\ge$ 10 yr) | Q1–Q3 2027 | Cloud HSM CMEK active on all clusters; DirectPath + enforced VPC-SC; KMS disable P0 alert live; WORM audit sink active. |

### 5.2 Downtime & Restart Requirements

| Change Operation | Downtime / Disruption |
| :--- | :--- |
| Non-CMEK → CMEK cluster migration (multi-cluster add → sync → switch → delete) | **Zero Bigtable downtime** (verify app profiles switch smoothly without dropping in-flight RPCs) |
| Client SDK / `bigtable-hbase-2.x` upgrade & DirectPath enablement | **Zero Bigtable downtime** (rolling application / Dataproc cluster upgrade) |
| VPC-SC enforcement & Data Access Audit Log enablement | **Zero Bigtable downtime** (validate in dry-run mode for 7+ days first) |

### 5.3 Rollback Procedure

1. **CMEK Cluster Migration Rollback:** Do **not** delete the original non-CMEK cluster for 24–48 hours after shifting app profiles; rollback simply repoints the app profile back to the original cluster ID.
2. **DirectPath Regression:** Disable DirectPath flag in application config (`GOOGLE_CLOUD_ENABLE_DIRECT_PATH_XDS=false` or builder option) to immediately fall back to standard TLS 1.3 gRPC.
3. **VPC-SC Policy Denied Incident:** Immediately switch the perimeter back to dry-run mode and confirm Cloud KMS audit logs show `Decrypt` calls succeeding so the 30-day CMEK unavailability timer never accumulates.

### 5.4 Change-Window Checklist

- [ ] Bigtable service agent (`service-<PROJECT_NUMBER>@gcp-sa-bigtable.iam.gserviceaccount.com`) granted `roles/cloudkms.cryptoKeyEncrypterDecrypter` on each regional KMS key.
- [ ] Cloud KMS key resides in the **exact same region** as the target Bigtable cluster zone (e.g., `us-central1` key for `us-central1-a` cluster).
- [ ] Cross-project VPC-SC ingress/egress rules allow Bigtable → Cloud KMS calls (verified in dry-run).
- [ ] Cloud Monitoring P0 alert configured on KMS key disable/destroy events (30-day deletion safeguard).

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision Regional Cloud HSM CMEK Key & Bind Bigtable Service Agent (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
PROJECT_ID="your-gcp-project"
PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
REGION="us-central1"
KEYRING="bigtable-pqc-kr"
KEY_NAME="bigtable-tier0-cmek"

gcloud kms keyrings create "${KEYRING}" --project="${PROJECT_ID}" --location="${REGION}"

gcloud kms keys create "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --purpose="encryption" \
  --protection-level="hsm" \
  --rotation-period="90d" \
  --next-rotation-time="$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)"

# Create Bigtable service agent (idempotent) and grant KMS encrypt/decrypt
gcloud beta services identity create --service=bigtableadmin.googleapis.com --project="${PROJECT_ID}"

gcloud kms keys add-iam-policy-binding "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-bigtable.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

### Task 2: Zero-Downtime Migration to a CMEK-Protected Cluster (`PQC-R1`, `PQC-R3`, `PQC-K1`)

```bash
KMS_KEY="projects/${PROJECT_ID}/locations/${REGION}/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"

# 1. Add a new CMEK-encrypted cluster to the existing Bigtable instance
gcloud bigtable clusters create prod-cmek-cluster-1 \
  --project="${PROJECT_ID}" \
  --instance="prod-bt-instance" \
  --zone="us-central1-b" \
  --num-nodes=3 \
  --kms-key="${KMS_KEY}"

# 2. Wait until cluster state is READY and replication backlog reaches 0 (monitor Cloud Monitoring replication_max_delay)
gcloud bigtable clusters describe prod-cmek-cluster-1 \
  --project="${PROJECT_ID}" --instance="prod-bt-instance" \
  --format="value(state,encryptionConfig.kmsKeyName)"

# 3. Repoint single-cluster app profiles to the new CMEK cluster
gcloud bigtable app-profiles update prod-app-profile \
  --project="${PROJECT_ID}" \
  --instance="prod-bt-instance" \
  --route-to="prod-cmek-cluster-1" \
  --transactional-writes

# 4. After 24-48h soak & verification, delete the legacy non-CMEK cluster
# gcloud bigtable clusters delete legacy-cluster-1 --project="${PROJECT_ID}" --instance="prod-bt-instance"
```

**Equivalent Terraform Snippet (`google_bigtable_instance`):**

```hcl
resource "google_bigtable_instance" "prod_tier0" {
  name                = "prod-bt-instance"
  deletion_protection = true

  cluster {
    cluster_id   = "prod-cmek-cluster-1"
    zone         = "us-central1-b"
    num_nodes    = 3
    storage_type = "SSD"
    kms_key_name = google_kms_crypto_key.bigtable_cmek.id
  }
}
```

### Task 3: Create CMEK-Protected Backups (`PQC-R3`)

Bigtable backups automatically inherit the CMEK configuration of the source cluster:

```bash
gcloud bigtable backups create "prod-table-pqc-$(date +%Y%m%d)" \
  --project="${PROJECT_ID}" \
  --instance="prod-bt-instance" \
  --cluster="prod-cmek-cluster-1" \
  --table="transactions" \
  --expire-time="$(date -u -v+30d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+30 days' +%Y-%m-%dT%H:%M:%SZ)"
```

### Task 4: Upgrade Native & HBase Clients for PQC TLS 1.3 / DirectPath (`PQC-T1`, `PQC-T3`, `PQC-I1`)

**Java Native Client (DirectPath + TLS 1.3 / BoringSSL PQC):**

```java
BigtableDataSettings.Builder settingsBuilder = BigtableDataSettings.newBuilder()
    .setProjectId("your-gcp-project")
    .setInstanceId("prod-bt-instance")
    .setAppProfileId("prod-app-profile");
// DirectPath uses quantum-confidential ALTS automatically on GCE/GKE when enabled
BigtableDataSettings settings = settingsBuilder.build();
```

**Apache HBase Java Client (`pom.xml` & `hbase-site.xml`):**

```xml
<!-- Upgrade off EOL bigtable-hbase-1.x to bigtable-hbase-2.x on JDK 21/24+ -->
<dependency>
  <groupId>com.google.cloud.bigtable</groupId>
  <artifactId>bigtable-hbase-2.x-hadoop</artifactId>
  <version>2.16.0</version> <!-- Use latest 2026+ GA release -->
</dependency>
```

### Task 5: Verification Commands Proving Compliance

```bash
# 1. Confirm 100% of clusters in the instance use CMEK
gcloud bigtable clusters list --project="${PROJECT_ID}" --instances="prod-bt-instance" \
  --format="table(name.basename(),state,encryptionConfig.kmsKeyName)"
# Expected: Every active cluster lists a valid Cloud KMS HSM key path.

# 2. Confirm backup inherited CUSTOMER_MANAGED_ENCRYPTION
gcloud bigtable backups describe "prod-table-pqc-$(date +%Y%m%d)" \
  --project="${PROJECT_ID}" --instance="prod-bt-instance" --cluster="prod-cmek-cluster-1" \
  --format="yaml(state,encryptionInfo)"

# 3. Verify hybrid PQC TLS 1.3 negotiation on Bigtable endpoint
openssl s_client -connect bigtable.googleapis.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key'

# 4. Confirm zero user-managed static JSON keys on Bigtable workload service accounts
gcloud iam service-accounts keys list \
  --iam-account="bigtable-app@${PROJECT_ID}.iam.gserviceaccount.com" --managed-by=user
# Expected: Listed 0 items.
```

---

## 7. Database User & Application Team FAQ

**Q1: Will migrating our Bigtable instance to CMEK cause downtime?**  
No! Although CMEK cannot be toggled on an existing cluster in place, we perform a **zero-downtime rolling cluster migration**: we add a new CMEK-encrypted cluster to your existing instance, let Bigtable replicate all data over Google's quantum-confidential ALTS backbone, seamlessly shift your app profiles, and then retire the old cluster.

**Q2: We use the Apache HBase Java API to talk to Bigtable—does PQC break our HBase code?**  
If you are already on **`bigtable-hbase-2.x`** running on JDK 21+, you only need a standard dependency bump so the underlying `grpc-netty-shaded` BoringSSL library negotiates hybrid PQC TLS 1.3 (`X25519MLKEM768`) and DirectPath. If you are still on EOL `bigtable-hbase-1.x` / JDK 8, you will need a planned migration to `bigtable-hbase-2.x` + JDK 21/24+.

**Q3: Do we need to rewrite our existing petabytes of Bigtable tables for PQC?**  
No. Bigtable already encrypts all storage blocks with quantum-resilient **AES-256**. Even when rotating a CMEK key version every 90 days, Cloud KMS envelope re-wrapping happens without forcing a full client-side table rewrite.

**Q4: How does DirectPath / PQC TLS 1.3 affect our sub-10 ms P99 read/write latency?**  
Positively or neutrally. Enabling **DirectPath** on GCE/GKE routes traffic directly to Bigtable backends over quantum-confidential ALTS (skipping the Google Front End proxy), which typically *reduces* P99 latency. On non-DirectPath gRPC channels, hybrid `ML-KEM` adds < 0.5 ms only during initial channel establishment—zero overhead per RPC on persistent HTTP/2 streams.

**Q5: Do we need to change our connection strings or authentication code?**  
Bigtable has no passwords or traditional JDBC connection strings—it uses Cloud IAM. The only required auth change is removing any static `GOOGLE_APPLICATION_CREDENTIALS` JSON key files and relying on **Workload Identity** (GKE) or attached VM service accounts (GCE/Dataproc).

**Q6: What is the 30-day CMEK deletion rule we heard about?**  
If a Bigtable cluster's Cloud KMS key is disabled, destroyed, or blocked by a misconfigured VPC-SC/IAM policy for more than **30 consecutive days**, GCP permanently deletes the cluster data and its CMEK backups. That is why we enforce strict KMS IAM separation of duties, 30-day key destruction delays, and P0 alerting on any KMS key state change.

**Q7: We see `FAILED_PRECONDITION` or `UNAVAILABLE: TLS handshake failed` after hardening — how do we troubleshoot?**  
- `FAILED_PRECONDITION` mentioning KMS: Verify the Bigtable service agent has `roles/cloudkms.cryptoKeyEncrypterDecrypter`, the key version is `ENABLED`, and VPC-SC allows cross-project KMS access.
- `UNAVAILABLE: TLS handshake failed`: Confirm your container has updated `ca-certificates`, upgraded `grpc-netty-shaded` / `grpcio`, and that no egress middlebox is dropping ~1.8 KB hybrid `ML-KEM` ClientHello frames.

---

## See Also

- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP AlloyDB for PostgreSQL](alloydb.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](cloud-sql.md)
- [SOP: GCP Cloud Spanner](spanner.md)
- [SOP: GCP Cloud Firestore](firestore.md)
