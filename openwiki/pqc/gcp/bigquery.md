---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration — GCP BigQuery & BigLake"
description: "Google Cloud BigQuery (datasets, tables, materialized views, snapshots, BigQuery Omni/BigLake tables, Storage Read/Write APIs, Data Transfer Service, Analytics Hub, BI Engine, bq CLI, JDBC/ODBC drivers, and SQL AEAD."
tags: [pqc, gcp, bigquery, biglake, sop, security, cryptography, cmek, aead, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration — GCP BigQuery & BigLake

> **SOP ID:** `SOP-DATA-PQC-GCP-004`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** 2026-12-05  
> **Scope:** Google Cloud BigQuery (datasets, tables, materialized views, snapshots, BigQuery Omni/BigLake tables, Storage Read/Write APIs, Data Transfer Service, Analytics Hub, BI Engine, `bq` CLI, JDBC/ODBC drivers, and SQL AEAD column-level encryption).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

BigQuery is a serverless, multi-tenant analytical data warehouse backed by Google's Colossus distributed storage and Borg compute fabrics. Unlike self-managed RDBMS platforms, BigQuery does not expose database listeners or OS-level OpenSSL configurations; instead, cryptographic posture spans **Google Front End (GFE)** TLS termination, **Storage Read/Write gRPC APIs**, **Cloud KMS CMEK** (or **Cloud KMS Autokey**), **BigLake external GCS/multi-cloud bindings**, and **SQL-layer Tink AEAD column encryption**.

### Shared Responsibility Matrix (Dec 2026)

| Cryptographic Layer | Google Cloud Responsibility | Data Platform Owner Responsibility |
| :--- | :--- | :--- |
| **Public API Ingress (`bigquery.googleapis.com`, `bigquerystorage.googleapis.com`)** | Serves **TLS 1.3** with NIST FIPS 203 hybrid key exchange (**`X25519MLKEM768`**) on GFE (GA in 2026). | Upgrade `bq` CLI, SDKs, JDBC/ODBC drivers, and BI gateways to runtimes capable of negotiating TLS 1.3 + `X25519MLKEM768` (OpenSSL 3.5+, BoringSSL, JDK 24+, Go 1.24+). |
| **Internal Fabric (Colossus / Dremel / BI Engine / Analytics Hub)** | Encrypts all internal RPCs using ALTS with hybrid PQC key exchange; encrypts storage chunks at rest using **AES-256** (Colossus DEKs). | Enforce **VPC Service Controls (VPC-SC)** and Private Google Access (`restricted.googleapis.com`) to eliminate public internet exposure for Tier-0/1 projects. |
| **Key Management (GMEK vs. CMEK / Autokey)** | Operates FIPS 140-3 HSM-backed **Cloud KMS** (PQC `ML-KEM`/`ML-DSA`/`SLH-DSA` GA in 2026); symmetric AES-256-GCM CMEK KEKs are already quantum-resilient. | Mandate symmetric AES-256 **CMEK** (or **Cloud KMS Autokey**) for Tier-0/1 datasets, BigLake GCS buckets, and Data Transfer Service; configure automated key rotation ($\le$ 90/365 days). |
| **Column-Level Encryption (AEAD)** | Provides Tink-backed SQL `AEAD.*` and `KEYS.*` primitives (`AEAD_AES_GCM_256` wrapped by Cloud KMS). | Replace any legacy unwrapped keysets or `AES-128` AEAD keys with `KEYS.NEW_WRAPPED_KEYSET(..., 'AEAD_AES_GCM_256')` wrapped by symmetric Cloud KMS KEKs. |
| **External Data Transfers & BI Consumers** | Operates BigQuery Data Transfer Service (DTS) and Analytics Hub clean-room/zero-copy sharing. | Eliminate legacy SFTP/RSA-PGP batch drops into BigQuery; upgrade third-party DTS connectors and enforce short-lived Workload Identity / Cloud IAM instead of static SA JSON keys. |

### Google Cloud 2026–2029 PQC Roadmap Alignment

- **Current State (Dec 2026):** All `*.googleapis.com` BigQuery REST and gRPC endpoints serve **TLS 1.3 + `X25519MLKEM768`**. **Cloud KMS PQC is GA** (`ML-KEM`, `ML-DSA`, `SLH-DSA`), and BigQuery CMEK uses **256-bit symmetric AES KEKs** (which satisfy `PQC-K1` today without waiting for asymmetric KEM CMEK support).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Full default hybrid PQC key exchange across Google-shipped developer tools (`gcloud`/`bq` CLI, BigQuery Python/Java/Go/Node SDKs, Storage Read/Write gRPC clients, and Data Transfer Service pipelines).
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Transition of IAM/OAuth2/OIDC token signatures, GFE TLS server certificates, and Binary Authorization/CI attestations to `ML-DSA` / hybrid signatures.
- **Domain 3 — Foundations & Hardware (2028–2029):** OpenTitan/Caliptra hardware roots of trust and full crypto-agility across GCP infrastructure ahead of 2029 readiness.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | BigQuery / BigLake Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **API, CLI & Storage API Transport** | All clients (`bq`, SDKs, Storage Read/Write gRPC, BI gateways) negotiate **TLS 1.3 with `X25519MLKEM768`** to `bigquery.googleapis.com` / `bigquerystorage.googleapis.com` over Private Google Access / VPC-SC. | Clients enforce **TLS 1.3** (classical `X25519`/`P-256`) over VPC-SC + Private Google Access while awaiting vendor BI/JDBC driver update to JDK 24+/OpenSSL 3.5+ (tracked for 2027). | Clients negotiating **TLS 1.2**, legacy Python/Java runtimes, or unverified proxy middleboxes terminating TLS with RSA/TLS 1.2. |
| **PQC-T2** | **Certificate Validation** | Strict TLS chain & hostname verification enabled across all JDBC/ODBC/SDK/BI connections (`SSLTrustStore` / system CA bundle). | Same as Compliant (no transitional exception). | `AllowSelfSignedCerts=1`, disabled SSL verification in Python (`verify=False`), or custom unpinned corporate MITM proxy certs. |
| **PQC-T3** | **Client Drivers, JDBC/ODBC & SDKs** | Google/Simba BigQuery JDBC 1.6+/1.7+ on **JDK 24+**, ODBC 3.x+ linked to **OpenSSL 3.5+** / Windows Schannel PQC, `google-cloud-bigquery` / `google-cloud-bigquery-storage` on OpenSSL 3.5+ / BoringSSL, `gcloud`/`bq` 2026+ releases. | BigQuery JDBC 1.5+ on **JDK 21 LTS** or ODBC 3.x enforcing TLS 1.3 with tracked upgrade to JDK 24+ / OpenSSL 3.5+ before Q4 2027. | Legacy Simba JDBC $\le$ 1.3 on JDK 8/11, EOL ODBC 2.x, or legacy `bq` CLI / `pandas-gbq` builds incapable of TLS 1.3. |
| **PQC-T4** | **Internal Replication, BigLake & BI Engine** | BigQuery internal storage/compute/BI Engine/cross-region replication protected by GCP ALTS (PQC-upgraded fabric); BigLake GCS buckets within same VPC-SC perimeter. | BigQuery Omni cross-cloud connections (AWS/Azure) over classical TLS 1.3 while awaiting cross-cloud hybrid PQC support. | External tables/federated queries pulling from unencrypted or TLS 1.2 on-prem/third-party databases or public GCS buckets. |
| **PQC-T5** | **External Data Feeds & Sharing** | External data sharing via **Analytics Hub** (zero-copy) or cloud-to-cloud TLS 1.3 hybrid; DTS external transfers over TLS 1.3 hybrid / OpenSSH 9.9+ `mlkem768x25519-sha256`. | DTS transfers from SaaS/S3/Azure over TLS 1.3 with short-lived staging buckets; migration plan to Analytics Hub / PQC SFTP. | Batch CSV/Parquet drops over legacy RSA-2048 PGP, FTP/FTPS on TLS 1.2, or unencrypted third-party connectors into BigQuery. |
| **PQC-R1** | **Storage & BI Engine Symmetric Cipher** | **AES-256** enforced natively across BigQuery storage, BigLake GCS objects, temp query results, and BI Engine reservations. | None (AES-256 is native and always on). | External BigLake/federated data stored in non-compliant external stores (e.g., unencrypted HDFS or AES-128 external stores). |
| **PQC-R2** | **Hashing & SQL Cryptographic Functions** | SQL integrity checks, surrogate keys, and row digests use **`SHA256`** or **`SHA512`** (`SHA512()` preferred for CNSA 2.0). | `SHA256()` where downstream schema constrains digest width to 32 bytes. | SQL pipelines, views, or UDFs using **`MD5()`** or **`SHA1()`** for security-relevant digests, tokenization, or deduplication of PII. |
| **PQC-R3** | **Snapshots, Time Travel & Exports** | BigQuery table snapshots, clones, and GCS exports inherit **AES-256 CMEK**; archival exports stored in WORM-locked GCS buckets with symmetric CMEK. | GMEK-encrypted snapshots on Tier-2 datasets; scheduled migration to CMEK for Tier-0/1. | Unencrypted local exports (`bq extract` to insecure endpoints) or RSA-2048 PGP-wrapped multi-year archival extracts. |
| **PQC-R4** | **Column-Level Encryption (AEAD)** | Tier-0 PII/PHI columns encrypted with **`AEAD_AES_GCM_256`** (or `DETERMINISTIC_AEAD_AES_SIV_CMAC_256`) using Cloud KMS-wrapped keysets (`KEYS.NEW_WRAPPED_KEYSET` + `KEYS.KEYSET_CHAIN`). | Existing `AEAD_AES_GCM_256` keysets queued for KMS rotation or migration from manual wrapping to `KEYS.KEYSET_CHAIN`. | Plaintext raw keysets stored in tables (`KEYS.NEW_KEYSET` without KMS wrapping), `AES-128` AEAD keys, custom JS/Python UDF crypto, or plaintext Tier-0 secrets where CLE is required. |
| **PQC-K1** | **KEK Wrapping (CMEK / Autokey)** | Tier-0/1 datasets, tables, BigLake GCS buckets, and DTS jobs enforce **256-bit symmetric Cloud KMS CMEK** (or **Cloud KMS Autokey**), backed by `HSM` or `SOFTWARE` Cloud KMS keys. | GMEK on Tier-2 ephemeral/public datasets; Tier-1 datasets with approved CMEK onboarding ticket. | Tier-0/1 regulated datasets lacking CMEK where policy mandates customer key control, or misconfigured datasets inheriting GMEK when org policy requires CMEK. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | Cloud KMS (FIPS 140-3 HSM / Cloud EKM with PQC-capable external HSM) configured with `constraints/gcp.restrictNonCmekServices` and `constraints/gcp.restrictCmekCryptoKeyProjects`. | Cloud KMS `SOFTWARE` protection level on Tier-1/2 with documented HSM upgrade path for Tier-0. | External Key Manager (Cloud EKM) connected to EOL on-prem HSMs without PQC firmware support or over TLS 1.2. |
| **PQC-K3** | **Automated Key Rotation & Re-Wrap** | Cloud KMS automatic rotation ($\le$ 90 days Tier-0, $\le$ 365 days Tier-1/2) enabled; `ALTER TABLE` / table-copy re-wrap runbook verified for BigQuery CMEK key version upgrades; AEAD keyset rotation via `KEYS.ROTATE_WRAPPED_KEYSET`. | Annual Cloud KMS rotation enabled on KEK; periodic table re-encryption scheduled for multi-year immutable partitions. | Static KMS keys with no rotation schedule, disabled key destruction protection (`destroy_scheduled_duration` too short), or unrotated AEAD keysets. |
| **PQC-K4** | **BYOK / Key Import Path** | Imported Cloud KMS keys wrapped via `ML-KEM` / AES-KWP or FIPS 140-3 HSM ceremony (`gcloud kms keys versions import`). | Imported via RSA-4096 OAEP-SHA256 import job pending PQC import method adoption. | Imported via RSA-2048 or shared across prod/non-prod projects. |
| **PQC-I1** | **Authentication & Identity** | Short-lived **Cloud IAM / Workload Identity Federation (WIF)** tokens for all human users, BI tools, and ETL pipelines; zero static Service Account JSON keys. | Short-lived impersonated SA tokens (`roles/iam.serviceAccountTokenCreator`) while migrating legacy BI tools off static JSON keys. | **Static Service Account JSON keys** (RSA-2048 private keys) embedded in Tableau/Power BI/Airflow/dbt/JDBC strings or stored in Secret Manager without $\le$ 90d rotation. |
| **PQC-I2** | **PKI & Trust Stores** | Standard Google Trust Services / system trust bundles updated automatically; internal proxies use automated $\le$ 90d PKI. | Automated ECDSA P-384 internal proxy certs on roadmap to `ML-DSA`. | Pinned leaf certificates or hardcoded CA certs inside BI servers/JDBC truststores that break on Google CA rotation to PQC. |
| **PQC-I3** | **Pipeline, UDF & Artifact Signing** | BigQuery remote functions (Cloud Run), Dataform/dbt repos, and Spark/BigLake JARs signed via CI/CD + Binary Authorization (moving to `ML-DSA`). | Signed via ECDSA P-384 / Sigstore keyless OIDC in CI/CD. | Unsigned external JS/Python UDF libraries loaded from public/unverified GCS buckets. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | BigQuery Data Access & Admin Audit Logs routed via Cloud Logging sink to **WORM-locked GCS bucket** (Bucket Lock) with CMEK and SHA-384/512 log integrity. | Cloud Audit Logs routed to retention-locked GCS or locked BigQuery audit dataset with CMEK. | Data Access audit logs disabled for Tier-0 datasets or exported to mutable, unencrypted destinations. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All CMEK policies managed via Terraform/Org Policy/Autokey; no custom crypto in SQL/JS/Python UDFs; automated CBOM refreshed from `INFORMATION_SCHEMA` + Cloud Asset Inventory. | Quarterly manual CBOM export from `INFORMATION_SCHEMA` and `gcloud asset`. | Hard-coded `KMS` paths/keys in SQL scripts, custom JS AES/RSA UDFs, or pinned TLS 1.2 cipher lists in BI connectors. |
| **PQC-A2** | **Schema Sizing for PQC Artifacts** | BigQuery `STRING` / `BYTES` columns storing external public keys, X.509 certificates, or JWT/COSE signatures have no restrictive length caps (or `STRING(65536)` / `BYTES(65536)` if parameterized). | Audited parameterized `STRING(N)` / `BYTES(N)` columns queued for expansion prior to `ML-DSA`/`SLH-DSA` rollout. | Parameterized `STRING(512)` / `BYTES(2048)` columns storing certs or signatures that will fail inserts once PQC certs/signatures exceed 4–25 KB. |
| **PQC-A3** | **Vendor & BI Ecosystem Governance** | BI vendors (Looker, Tableau, Power BI, Qlik, dbt, Fivetran) tracked for TLS 1.3 + `X25519MLKEM768` driver GA. | Vendor PQC questionnaires sent for Tier-0 BI/ETL tools. | Deploying legacy ETL/BI connectors with EOL JDBC/ODBC stacks and no PQC roadmap. |

---

## 3. Phase 1: Discovery (How to Identify)

Execute these commands across every GCP project hosting BigQuery datasets, BigLake tables, DTS configs, and BI connectors to assemble the BigQuery **Cryptographic Bill of Materials (CBOM)**.

### 3.1 Inventory Datasets & Tables Missing CMEK (`PQC-K1`, `PQC-R1`)

Run in BigQuery (`bq query --use_legacy_sql=false`) per region (replace `region-us` with `region-eu`, `region-us-central1`, etc.):

```sql
-- 1. Identify all datasets and their default CMEK key (NULL = GMEK only)
SELECT
  s.catalog_name AS project_id,
  s.schema_name AS dataset_id,
  s.location,
  COALESCE(o.option_value, 'GMEK_ONLY') AS default_kms_key_name
FROM `region-us`.INFORMATION_SCHEMA.SCHEMATA AS s
LEFT JOIN `region-us`.INFORMATION_SCHEMA.SCHEMATA_OPTIONS AS o
  ON s.catalog_name = o.catalog_name
  AND s.schema_name = o.schema_name
  AND o.option_name = 'default_kms_key_name'
ORDER BY default_kms_key_name, dataset_id;
```

```sql
-- 2. Identify individual tables/BigLake tables without CMEK or using legacy KMS versions
SELECT
  t.table_catalog AS project_id,
  t.table_schema AS dataset_id,
  t.table_name,
  t.table_type,
  COALESCE(o.option_value, 'GMEK_ONLY') AS kms_key_name
FROM `region-us`.INFORMATION_SCHEMA.TABLES AS t
LEFT JOIN `region-us`.INFORMATION_SCHEMA.TABLE_OPTIONS AS o
  ON t.table_catalog = o.table_catalog
  AND t.table_schema = o.table_schema
  AND t.table_name = o.table_name
  AND o.option_name = 'kms_key_name'
WHERE o.option_value IS NULL
ORDER BY dataset_id, table_name;
```

### 3.2 Inspect Project-Level Default KMS Key, BigLake Connections & Cloud KMS Key Posture

```bash
# Check project-level default KMS key for BigQuery in a region
bq show --format=prettyjson --project_id=PROJECT_ID --location=us --project_default_config

# List all BigLake / External connections (inspect AWS/Azure/CloudSQL/GCS targets)
bq ls --connection --project_id=PROJECT_ID --location=us --format=prettyjson

# List all BigQuery Data Transfer Service configs and inspect encryption/sources
bq ls --transfer_config --transfer_location=us --project_id=PROJECT_ID --format=prettyjson

# Inspect Cloud KMS keys used by BigQuery: algorithm, protection level, rotation period
gcloud kms keys list \
  --project=KMS_PROJECT_ID \
  --location=us \
  --keyring=BQ_KEYRING \
  --format="table(name,purpose,primary.algorithm,primary.protectionLevel,rotationPeriod,nextRotationTime)"

# Check if Cloud KMS Autokey is enabled at the folder level
gcloud kms autokey-config describe-folder --folder=FOLDER_ID
```

### 3.3 Detect Legacy Hashing (`MD5`/`SHA1`), Unwrapped AEAD Keysets & Parameterized Column Truncation Risks (`PQC-R2`, `PQC-R4`, `PQC-A2`)

```sql
-- 1. Scan views, materialized views, and routines (UDFs/stored procs) for weak crypto or unwrapped AEAD keys
SELECT
  routine_catalog AS project_id,
  routine_schema AS dataset_id,
  routine_name,
  routine_type,
  CASE
    WHEN REGEXP_CONTAINS(UPPER(routine_definition), r'\bMD5\s*\(|\bSHA1\s*\(') THEN 'WEAK_HASH_MD5_OR_SHA1'
    WHEN REGEXP_CONTAINS(UPPER(routine_definition), r'KEYS\.NEW_KEYSET\s*\(') THEN 'UNWRAPPED_AEAD_KEYSET'
    WHEN REGEXP_CONTAINS(UPPER(routine_definition), r'AEAD_AES_GCM_128|AES_128') THEN 'WEAK_AES_128'
    ELSE 'REVIEW'
  END AS finding
FROM `region-us`.INFORMATION_SCHEMA.ROUTINES
WHERE REGEXP_CONTAINS(
  UPPER(routine_definition),
  r'\bMD5\s*\(|\bSHA1\s*\(|KEYS\.NEW_KEYSET|AEAD_AES_GCM_128|AES_128'
);

-- 2. Scan recent 90-day query history for MD5/SHA1/unwrapped AEAD usage in ad-hoc ETL & dbt jobs
SELECT
  user_email,
  COUNT(*) AS job_count,
  ANY_VALUE(SUBSTR(query, 1, 200)) AS sample_query
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
  AND REGEXP_CONTAINS(UPPER(query), r'\bMD5\s*\(|\bSHA1\s*\(|KEYS\.NEW_KEYSET\s*\(')
GROUP BY user_email
ORDER BY job_count DESC;

-- 3. Identify parameterized STRING/BYTES columns likely storing certs/keys/signatures (< 16384 bytes)
SELECT
  table_schema AS dataset_id,
  table_name,
  column_name,
  data_type
FROM `region-us`.INFORMATION_SCHEMA.COLUMNS
WHERE REGEXP_CONTAINS(LOWER(column_name), r'(cert|pubkey|public_key|signature|jwks|token|x509|pem)')
  AND REGEXP_CONTAINS(data_type, r'^(STRING|BYTES)\(\d+\)$');
```

### 3.4 Audit Static Service Account Keys & Client Driver Versions (`PQC-I1`, `PQC-T3`)

```bash
# Find user-managed (static RSA-2048) Service Account keys used by BigQuery ETL/BI tools
for sa in $(gcloud iam service-accounts list --project=PROJECT_ID --format="value(email)"); do
  gcloud iam service-accounts keys list \
    --iam-account="$sa" \
    --managed-by=user \
    --format="table(name.basename(),keyAlgorithm,validAfterTime,validBeforeTime)" \
    --filter="keyType=USER_MANAGED"
done

# Inspect recent BigQuery job user-agents / client libraries via Cloud Audit Logs
gcloud logging read \
  'protoPayload.serviceName="bigquery.googleapis.com" AND timestamp>="2026-11-05T00:00:00Z"' \
  --project=PROJECT_ID \
  --limit=200 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.requestMetadata.callerSuppliedUserAgent)"
```

### 3.5 BigQuery CBOM Discovery Checklist

- [ ] All datasets and tables classified by Mosca Tier (Tier 0 / 1 / 2) and mapped to CMEK vs. GMEK.
- [ ] All BigLake tables mapped to underlying GCS buckets (cross-reference [SOP: GCP Cloud Storage](cloud-storage.md)) and AWS/Azure Omni connections.
- [ ] All AEAD-encrypted columns cataloged with keyset type (`AEAD_AES_GCM_256` vs. legacy), wrapping method (`KEYS.KEYSET_CHAIN` vs. raw), and KMS key rotation cadence.
- [ ] Every BI server (Looker, Tableau, Power BI, dbt, Airflow, custom Java/Python apps) inventoried for JDBC/ODBC/SDK version, JVM/OpenSSL runtime, and authentication method (WIF vs. static SA JSON key).
- [ ] All Data Transfer Service jobs and external SFTP/PGP ingestion pipelines documented.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovered Finding | Failed Control(s) | Target State | Remediation Pattern |
| :--- | :--- | :--- | :--- |
| Tier-0/1 dataset uses GMEK (`default_kms_key_name IS NULL`) | `PQC-K1` | `COMPLIANT` | Enable Cloud KMS Autokey or attach symmetric AES-256 Cloud KMS CMEK to dataset, project defaults, and copy/update existing tables. |
| BigLake table uses CMEK in BQ, but backing GCS bucket uses GMEK | `PQC-K1`, `PQC-R1` | `COMPLIANT` | Enforce CMEK on backing GCS bucket and re-encrypt existing Parquet/Iceberg objects via Storage Batch Operations. |
| BI/ETL apps use legacy Simba JDBC $\le$ 1.3 on JDK 8/11 or old Python SDK | `PQC-T1`, `PQC-T3` | `COMPLIANT` / `TRANSITIONAL` | Upgrade to Google/Simba JDBC 1.6+/1.7+ on JDK 24+ (or JDK 21 LTS transitional) and `google-cloud-bigquery` 3.25+ on OpenSSL 3.5+ / BoringSSL. |
| Static SA JSON keys (RSA-2048) used in BI tools / Airflow / dbt | `PQC-I1` | `COMPLIANT` | Migrate to Workload Identity Federation (WIF), GKE Workload Identity, or short-lived SA impersonation; delete all `USER_MANAGED` keys. |
| Raw unwrapped AEAD keysets or `MD5()`/`SHA1()` used on PII columns | `PQC-R2`, `PQC-R4` | `COMPLIANT` | Migrate to `KEYS.NEW_WRAPPED_KEYSET(..., 'AEAD_AES_GCM_256')` with `KEYS.KEYSET_CHAIN`; replace `MD5()`/`SHA1()` with `SHA512()`/`SHA256()`. |
| External partners drop RSA-2048 PGP-encrypted CSVs into GCS for BQ load | `PQC-T5` | `COMPLIANT` | Migrate partner sharing to **BigQuery Analytics Hub** (zero-copy) or OpenSSH 9.9+ PQC SFTP into CMEK GCS staging. |
| Org lacks CMEK enforcement guardrails | `PQC-K2`, `PQC-A1` | `COMPLIANT` | Enforce `constraints/gcp.restrictNonCmekServices` for `bigquery.googleapis.com` and enable Cloud KMS Autokey. |

### 4.2 Blast Radius & Operational Gotchas

1. **Setting `default_kms_key_name` Does NOT Retroactively Encrypt Existing Tables:** Updating a dataset's default CMEK applies only to *newly created* tables. Existing tables continue using GMEK (or their prior CMEK key) until explicitly updated (`bq update --destination_kms_key`) or copied (`CREATE OR REPLACE TABLE ... OPTIONS(kms_key_name=...)`).
2. **Updating a KMS Key Version Does NOT Re-Wrap Existing Table Data Automatically:** Cloud KMS automatic rotation creates a new primary key version, but existing BigQuery table metadata remains pinned to the older key version until the table is overwritten or updated via `bq update --destination_kms_key`. Keep previous key versions **ENABLED** until re-encryption completes—disabling/destroying an active key version immediately makes those tables unreadable!
3. **BI Engine & Materialized View Compatibility:** BI Engine supports CMEK-encrypted tables seamlessly, provided the BigQuery service agent (`bq-PROJECT_NUMBER@bigquery-encryption.iam.gserviceaccount.com`) retains `roles/cloudkms.cryptoKeyEncrypterDecrypter`. However, revoking a KMS key immediately invalidates cached BI Engine blocks.
4. **TLS ClientHello MTU Fragmentation:** Hybrid `X25519MLKEM768` increases TLS 1.3 `ClientHello` packets from ~500 bytes to ~1,700 bytes (spanning 2 TCP segments). Legacy on-prem firewalls, SSL-inspecting corporate proxies, or misconfigured Cloud Interconnect MTUs in front of BI servers (Tableau/Power BI on-prem gateways) may drop fragmented ClientHellos unless tested in Wave 0.
5. **AEAD Keyset Access Latency & KMS Quotas:** `KEYS.KEYSET_CHAIN` calls Cloud KMS once per query/keyset (cached per slot execution), not per row—however, wrapping thousands of distinct per-tenant keysets in a single analytical scan can hit Cloud KMS regional RPS quotas. Use per-tenant keyset tables judiciously or request KMS quota increases ahead of cutover.

### 4.3 Approved Compensating Controls (Transitional Bridge)

Where a third-party BI tool or legacy ERP connector cannot yet negotiate `X25519MLKEM768` (e.g., stuck on JDK 21 LTS or TLS 1.3 classical until vendor 2027 GA):
- Route all BigQuery API traffic through **Private Google Access (`restricted.googleapis.com`)** over **Cloud Interconnect with MACsec** or **Cloud VPN** (eliminating public internet HNDL exposure).
- Wrap the project inside a **VPC Service Controls (VPC-SC)** perimeter restricting `bigquery.googleapis.com` and `bigquerystorage.googleapis.com`.
- Enforce **TLS 1.3 minimum** on all egress proxies and track the vendor driver GA date quarterly.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Target Window | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/QA BigQuery projects, test BI gateways, CI/CD `bq` runners | Tier 2 | Q1 2027 (Weeks 1–3) | Enable Cloud KMS Autokey / CMEK; test JDBC 1.7+ on JDK 24+, OpenSSL 3.5+ Python SDKs, and ClientHello MTU traversal through corporate proxies. |
| **Wave 1 (Foundations)** | Non-sensitive operational analytics & sandbox datasets | Tier 2 | Q1 2027 (Weeks 4–6) | Enforce WIF (retire static SA keys), upgrade all CI/CD `gcloud`/`bq` images, enable WORM audit log sinks. |
| **Wave 2 (High Value)** | CRM/ERP/HR warehouses, dbt production projects, Looker/Tableau/Power BI gateways | Tier 1 | Q1–Q2 2027 | Apply dataset/table CMEK, upgrade BI gateways to TLS 1.3 + hybrid PQC drivers, migrate BigLake GCS buckets to CMEK, remediate `MD5`/`SHA1` routines. |
| **Wave 3 (Crown Jewels)** | PII/PHI lakes, financial ledgers, R&D IP, Analytics Hub exchanges | Tier 0 | Q1–Q3 2027 | Full HSM-backed CMEK (90-day rotation), VPC-SC + `restricted.googleapis.com`, wrapped `AEAD_AES_GCM_256` CLE on Tier-0 PII, org policy `restrictNonCmekServices` enforced. |

### 5.2 Downtime & Maintenance Requirements

- **Dataset Default CMEK & Project Default CMEK:** **Zero downtime** (metadata change only).
- **Table CMEK Conversion (`bq update` / table copy):** **Zero read downtime** for `bq update --destination_kms_key` (BigQuery performs atomic metadata re-encryption on existing tables when moving from GMEK to CMEK or rotating KMS versions); schedule during low-write windows for tables with heavy Streaming Insert / Storage Write API ingestion to avoid lock contention.
- **JDBC/ODBC/SDK Driver Upgrades:** Requires brief restart of BI gateway services (Tableau Server, Power BI On-Premises Data Gateway, Airflow workers); execute via rolling blue/green node pools.
- **AEAD Column Re-Encryption:** Execute as an additive dual-column migration (`ssn_enc_v2` populated via `AEAD.ENCRYPT` using wrapped `AEAD_AES_GCM_256` keyset → switch views/consumers → drop legacy column) for **zero downtime**.

### 5.3 Rollback Procedure

1. **Driver / Client Rollback:** Keep previous container image tags (e.g., `etl-runner:prev-jdk21`) and previous JDBC JARs staged; if `X25519MLKEM768` ClientHello triggers proxy drops, temporarily pin `-Djdk.tls.namedGroups="x25519,secp256r1"` on JDK 24+ while network team fixes the firewall/proxy (never downgrade to TLS 1.2).
2. **CMEK Rollback:** Never destroy the prior Cloud KMS key version during a 30-day bake window. If a table copy to a new CMEK key fails validation, revert table pointer/view to the pre-migration snapshot (`FOR SYSTEM_TIME AS OF` or BigQuery Table Snapshot).
3. **Auth Rollback:** Keep legacy Service Account IAM roles intact (with static keys disabled—not deleted—for 72 hours during cutover) so emergency re-enablement takes < 2 minutes if an uninventoried BI job fails WIF auth.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Provision FIPS 140-3 HSM Cloud KMS Key (or Autokey) & Grant BigQuery Service Agent (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
# 1. Create KeyRing and HSM-backed 256-bit symmetric CMEK key with 90-day rotation (Tier-0)
gcloud kms keyrings create bq-pqc-keyring \
  --project=KMS_PROJECT_ID \
  --location=us

gcloud kms keys create bq-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us \
  --keyring=bq-pqc-keyring \
  --purpose=encryption \
  --protection-level=hsm \
  --default-algorithm=google-symmetric-encryption \
  --rotation-period=90d \
  --next-rotation-time="2027-03-05T00:00:00Z" \
  --destroy-scheduled-duration=30d

# 2. Retrieve BigQuery's encryption service account for the target data project
BQ_SA=$(bq show --encryption_service_account --project_id=DATA_PROJECT_ID)
echo "BigQuery Service Agent: $BQ_SA"

# 3. Grant Encrypter/Decrypter role to BigQuery Service Agent
gcloud kms keys add-iam-policy-binding bq-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us \
  --keyring=bq-pqc-keyring \
  --member="serviceAccount:${BQ_SA}" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

**Alternative — Terraform with Cloud KMS Autokey (`google_kms_key_handle`):**

```hcl
resource "google_kms_key_handle" "bq_dataset_key" {
  provider               = google-beta
  project                = var.data_project_id
  name                   = "bq-tier0-autokey-handle"
  location               = "us"
  resource_type_selector = "bigquery.googleapis.com/Dataset"
}

resource "google_bigquery_dataset" "tier0_warehouse" {
  project    = var.data_project_id
  dataset_id = "tier0_finance"
  location   = "US"

  default_encryption_configuration {
    kms_key_name = google_kms_key_handle.bq_dataset_key.kms_key
  }
}
```

### Task 4.2: Apply Project/Dataset Default CMEK & Re-Encrypt Existing Tables (`PQC-K1`, `PQC-K3`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek"

# 1. Set project-level default KMS key for all new BigQuery tables/jobs in US
bq update --project_id=DATA_PROJECT_ID --location=us --default_kms_key="$KMS_KEY"

# 2. Set dataset-level default KMS key
bq update --default_kms_key="$KMS_KEY" DATA_PROJECT_ID:tier0_finance

# 3. Convert an existing GMEK table (or re-wrap to latest KMS key version) in place
bq update --destination_kms_key="$KMS_KEY" DATA_PROJECT_ID:tier0_finance.ledger_transactions
```

**SQL equivalent for datasets and materialized/rebuilt tables:**

```sql
ALTER SCHEMA `DATA_PROJECT_ID.tier0_finance`
SET OPTIONS (
  default_kms_key_name = 'projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek'
);

ALTER TABLE `DATA_PROJECT_ID.tier0_finance.ledger_transactions`
SET OPTIONS (
  kms_key_name = 'projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek'
);
```

### Task 4.3: Implement KMS-Wrapped AEAD AES-256 Column-Level Encryption for Tier-0 PII (`PQC-R4`)

```sql
-- 1. Create a secure keyset table storing Cloud KMS-wrapped AEAD_AES_GCM_256 keysets
CREATE TABLE IF NOT EXISTS `DATA_PROJECT_ID.sec_keys.tenant_aead_keysets` (
  tenant_id STRING NOT NULL,
  keyset_version INT64 NOT NULL,
  wrapped_keyset BYTES NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
)
OPTIONS (
  kms_key_name = 'projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek'
);

-- 2. Generate a KMS-wrapped 256-bit AEAD keyset (plaintext key NEVER stored in BigQuery)
INSERT INTO `DATA_PROJECT_ID.sec_keys.tenant_aead_keysets` (tenant_id, keyset_version, wrapped_keyset)
SELECT
  'tenant_global',
  1,
  KEYS.NEW_WRAPPED_KEYSET(
    'gcp-kms://projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek',
    'AEAD_AES_GCM_256'
  );

-- 3. Encrypt sensitive column with associated authenticated data (tenant_id)
CREATE OR REPLACE TABLE `DATA_PROJECT_ID.tier0_finance.customers_encrypted`
OPTIONS (
  kms_key_name = 'projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek'
) AS
SELECT
  c.customer_id,
  c.tenant_id,
  AEAD.ENCRYPT(
    KEYS.KEYSET_CHAIN(
      'gcp-kms://projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek',
      k.wrapped_keyset
    ),
    c.tax_id,
    c.tenant_id
  ) AS tax_id_enc
FROM `DATA_PROJECT_ID.tier0_finance.customers_staging` AS c
JOIN `DATA_PROJECT_ID.sec_keys.tenant_aead_keysets` AS k
  ON c.tenant_id = k.tenant_id AND k.keyset_version = 1;

-- 4. Rotate wrapped keyset (adds new primary AES-256 key while preserving old keys for decrypt)
UPDATE `DATA_PROJECT_ID.sec_keys.tenant_aead_keysets`
SET
  wrapped_keyset = KEYS.ROTATE_WRAPPED_KEYSET(
    'gcp-kms://projects/KMS_PROJECT_ID/locations/us/keyRings/bq-pqc-keyring/cryptoKeys/bq-tier0-cmek',
    wrapped_keyset,
    'AEAD_AES_GCM_256'
  ),
  keyset_version = keyset_version + 1
WHERE tenant_id = 'tenant_global';
```

### Task 4.4: Enforce CMEK Org Policy & Upgrade Client/Driver Stack (`PQC-T1`, `PQC-T3`, `PQC-I1`)

```bash
# 1. Enforce CMEK for BigQuery via Organization Policy (Tier-0 folder/project)
cat << 'EOF' > /tmp/bq-cmek-policy.yaml
name: projects/DATA_PROJECT_ID/policies/gcp.restrictNonCmekServices
spec:
  rules:
    - values:
        deniedValues:
          - bigquery.googleapis.com
EOF
gcloud org-policies set-policy /tmp/bq-cmek-policy.yaml

# 2. Update gcloud & bq CLI to latest PQC-capable SDK release
gcloud components update --quiet
gcloud version

# 3. Verify Python BigQuery & Storage API libraries use OpenSSL 3.5+ / BoringSSL
python3 -c "import ssl, google.cloud.bigquery as bq; print('OpenSSL:', ssl.OPENSSL_VERSION, 'BQ SDK:', bq.__version__)"
```

**JDBC Connection String Hardening (Google/Simba JDBC 1.6+/1.7+ on JDK 24+):**
```text
jdbc:bigquery://https://www.googleapis.com/bigquery/v2:443;ProjectId=DATA_PROJECT_ID;OAuthType=3;EnableHighThroughputAPI=1;
```
- `OAuthType=3` enforces **Application Default Credentials (ADC) / Workload Identity Federation** (eliminating `OAuthType=0` static SA JSON key files).
- Launch JVM with JDK 24+ default TLS 1.3 + `X25519MLKEM768` enabled (remove any legacy `-Dhttps.protocols=TLSv1.2` or `-Djdk.tls.client.protocols=TLSv1.2` flags!).

### Task 4.5: Post-Implementation Verification (`COMPLIANT` Sign-Off)

```bash
# 1. Verify GFE BigQuery API negotiates TLS 1.3 + X25519MLKEM768 from an upgraded client/worker (OpenSSL 3.5+)
openssl s_client -connect bigquery.googleapis.com:443 -tls1_3 -groups X25519MLKEM768 -brief </dev/null
openssl s_client -connect bigquerystorage.googleapis.com:443 -tls1_3 -groups X25519MLKEM768 -brief </dev/null
# Expected output:
#   Protocol version: TLSv1.3
#   Peer Temp Key: X25519MLKEM768

# 2. Verify zero Tier-0 tables remain on GMEK
bq query --use_legacy_sql=false --project_id=DATA_PROJECT_ID \
  "SELECT COUNT(*) AS non_cmek_tables
   FROM \`DATA_PROJECT_ID.tier0_finance.INFORMATION_SCHEMA.TABLES\` t
   LEFT JOIN \`DATA_PROJECT_ID.tier0_finance.INFORMATION_SCHEMA.TABLE_OPTIONS\` o
     ON t.table_name = o.table_name AND o.option_name = 'kms_key_name'
   WHERE o.option_value IS NULL;"
# Expected: 0

# 3. Verify zero user-managed static SA keys remain in project
gcloud iam service-accounts list --project=DATA_PROJECT_ID --format="value(email)" | \
  xargs -I{} gcloud iam service-accounts keys list --iam-account={} --managed-by=user --format="value(name)"
# Expected: empty output
```

---

## 7. Database User & Application Team FAQ

**Q1: Do we need to rewrite petabytes of existing BigQuery tables to become quantum-safe?**  
**No.** BigQuery encrypts all data at rest using **AES-256**, which is already quantum-resilient under NIST and NSA CNSA 2.0 guidelines. For Tier-0/1 datasets migrating from Google-managed keys (GMEK) to Cloud KMS CMEK, `bq update --destination_kms_key` re-wraps encryption metadata cleanly without requiring manual ETL reloads.

**Q2: Will enabling hybrid PQC (`X25519MLKEM768`) slow down our BigQuery SQL queries or BI dashboards?**  
**No.** The hybrid key exchange occurs once during TLS 1.3 handshake setup (adding < 1 ms of CPU overhead and ~1.2 KB to the initial handshake). Once established, HTTP/2 and Storage Read API gRPC streams reuse persistent connections encrypted with AES-256-GCM at wire speed.

**Q3: Why do we have to stop using Service Account JSON key files in Tableau, Power BI, and dbt?**  
Static Service Account JSON files embed long-lived **RSA-2048** private keys (`PQC-I1` non-compliant) that pose both immediate credential-leak risk and future quantum forgery risk. Switching to Workload Identity Federation (WIF), Google Cloud OAuth, or ADC (`OAuthType=3`) eliminates static RSA keys and automatically inherits Google's Domain 2 PQC token transition.

**Q4: We use BigLake tables backed by Cloud Storage Parquet/Iceberg files. Is setting BigQuery CMEK enough?**  
**No.** BigQuery CMEK protects BigQuery-managed metadata and cached query results, but the actual Parquet/Iceberg objects live in Cloud Storage. You must *also* configure Cloud KMS CMEK on the underlying GCS bucket (see [SOP: GCP Cloud Storage](cloud-storage.md)) and grant the BigLake connection service account `roles/cloudkms.cryptoKeyEncrypterDecrypter`.

**Q5: How does BigQuery AEAD column-level encryption interact with PQC?**  
BigQuery's `AEAD_AES_GCM_256` and `DETERMINISTIC_AEAD_AES_SIV_CMAC_256` ciphers are 256-bit symmetric algorithms—already quantum-resilient—**provided** the AEAD keyset itself is wrapped by a symmetric Cloud KMS key using `KEYS.NEW_WRAPPED_KEYSET` and `KEYS.KEYSET_CHAIN`. Raw unwrapped keysets stored in SQL tables are non-compliant.

**Q6: Our on-prem Tableau/Power BI gateway failed to connect after upgrading to JDK 24 / OpenSSL 3.5. What happened?**  
This is almost always **TLS ClientHello MTU fragmentation**: hybrid `X25519MLKEM768` expands the ClientHello past 1,500 bytes, and an intermediate corporate firewall or SSL-inspection proxy is dropping the second TCP packet. Work with Network Security to allow fragmented TLS 1.3 ClientHellos or route traffic via Private Google Access over Cloud Interconnect.

**Q7: Does BI Engine work with CMEK-encrypted tables and PQC TLS?**  
**Yes.** BI Engine natively supports CMEK tables and inherits GFE's TLS 1.3 + `X25519MLKEM768` ingress protection. Just ensure the BigQuery encryption service agent maintains KMS permissions, as disabling a KMS key immediately evicts BI Engine cache for that table.

**Q8: How should external partners share multi-year regulated datasets with our BigQuery warehouse going forward?**  
Stop using legacy SFTP + RSA-2048 PGP encrypted file drops (`PQC-T5` non-compliant). Use **BigQuery Analytics Hub** for zero-copy, IAM-governed data sharing over Google's PQC-protected internal fabric, or require OpenSSH 9.9+ (`mlkem768x25519-sha256`) when SFTP cannot be avoided.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP Cloud Storage (GCS Buckets)](cloud-storage.md)
- [SOP: GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)](analytics-streaming.md)
- [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](memorystore.md)
- [SOP: GCP AlloyDB for PostgreSQL](alloydb.md)
