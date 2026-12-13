---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration for Snowflake"
description: "Snowflake Data Cloud across AWS, Microsoft Azure, and Google Cloud (GCP) — covering Virtual Warehouses, Micro-Partition Storage, Tri-Secret Secure (TSS), Workload Identity Federation (WIF), Key-Pair Authentication."
tags: [pqc, security, cryptography, sop, snowflake, tri-secret-secure, wif, key-pair-auth, tls-1.3, ml-kem, privatelink, iceberg]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration for Snowflake

> **SOP ID:** `SOP-DATA-PQC-SNOWFLAKE-001`  
> **Parent Standard:** [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 13, 2026  
> **Applies To:** Snowflake Data Cloud across **AWS**, **Microsoft Azure**, and **Google Cloud (GCP)** — covering Virtual Warehouses, Micro-Partition Storage, **Tri-Secret Secure (TSS)**, **Workload Identity Federation (WIF)**, Key-Pair Authentication, Programmatic Access Tokens (PATs), **External Stages** (S3/ADLS/GCS), **Snowpipe & Snowpipe Streaming**, **Apache Iceberg Tables & Snowflake Open Catalog (Polaris)**, **Snowpark Container Services (SPCS)**, **Secure Data Sharing & Replication**, **AWS PrivateLink / Azure Private Link / GCP PSC**, and all Snowflake clients/drivers (JDBC, ODBC, Python, Go, .NET, Node, Spark, ADBC, SnowSQL, Snowflake CLI `snow`).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Snowflake is a fully managed multi-cloud SaaS data platform with a hierarchical envelope-encryption architecture and an Envoy-based HTTPS/TLS ingress layer. Because Snowflake manages compute clusters, storage micro-partitions, and cloud service nodes internally, **the primary PQC exposure for Snowflake customers lies in client-to-Snowflake TLS/driver hygiene, Tri-Secret Secure CMK wrapping, External Stage cloud buckets, and legacy static RSA Key-Pair / password authentication.**

### Shared Responsibility Boundary

| Cryptographic Layer | Snowflake (Vendor) Owns | Customer (Platform Owner) Owns |
| :--- | :--- | :--- |
| **Ingress Transport (Public & PrivateLink / PSC Endpoints)** | Envoy proxy TLS termination, TLS 1.3 enforcement, cipher-suite hardening (**BCR-1727**), and server-side hybrid `X25519MLKEM768` rollout. | Upgrading all client drivers/SDKs/BI connectors (JDBC 5.x+, ODBC 4.x+, Python, `snow` CLI) and host OS crypto libraries (OpenSSL 3.5+, WS2025 SymCrypt, JDK 24+ with `SunEC`); enabling **PrivateLink / PSC** + **Network Policies** to block public ingress. |
| **Data at Rest (Managed Micro-Partitions, Time Travel, Fail-Safe)** | Hierarchical **AES-256** envelope encryption (Root Key $\rightarrow$ Account Master Key $\rightarrow$ Table Master Key $\rightarrow$ File Key) in FIPS 140-2/3 cloud HSMs. | Enabling **Tri-Secret Secure (TSS)** (Business Critical+) with customer Cloud KMS CMKs (AWS KMS / Azure Key Vault / GCP Cloud KMS) and enabling **`PERIODIC_DATA_REKEYING = TRUE`** (annual automatic micro-partition rekeying). |
| **External Stages, Snowpipe & Iceberg Storage** | Client-side encryption for Snowflake internal stages (`AES-256`) and short-lived credential vending via `STORAGE INTEGRATION`. | Enforcing **AES-256 + Cloud KMS CMK** and TLS 1.3 on every external S3, ADLS Gen2, and GCS bucket; banning static cloud access keys/SAS tokens in stage definitions; eliminating RSA-2048 PGP file drops into landing buckets. |
| **Authentication & Identity (Users, Service Accounts, APIs)** | Authentication policy enforcement, SAML/OIDC SSO validation, MFA enforcement, and Workload Identity Federation (WIF) token verification. | Retiring passwords and static **RSA Key-Pair Authentication** for automated workloads in favor of **Workload Identity Federation (WIF)** (AWS IAM, Entra ID, GCP SA) or short-lived OAuth2; governing **PATs** via `AUTHENTICATION POLICY` and `ORGANIZATION_USAGE.CREDENTIALS`. |
| **Data Sharing, Replication & Snowpark Container Services (SPCS)** | TLS-encrypted cross-region account replication, internal SPCS service mesh, and Secure Data Sharing metadata layer. | Ensuring Cross-Cloud Auto-Fulfillment target accounts use matching TSS/CMK posture, hardening SPCS ingress/egress (`EXTERNAL ACCESS INTEGRATION` TLS 1.3), and applying Dynamic Data Masking / external AES-256 tokenization for Tier-0 columns. |

### December 2026 Vendor PQC Readiness Snapshot

* **Transport Hardening (`BCR-1727` & Envoy Proxy Migration — `PQC-T1`):**
  * Snowflake's Envoy proxy migration and **Behavior Change Release `BCR-1727`** actively phase out weak legacy TLS 1.2 cipher suites (such as static RSA bulk ciphers) in favor of **TLS 1.3** and strong ECDHE-GCM suites across **both public and PrivateLink/PSC endpoints**.
  * **Client-Driver Universal Core (Rust):** Snowflake's next-generation drivers (**JDBC `5.x+`**, **ODBC `4.x+`**, updated Python Connector, and **Snowflake CLI `snow`**) natively negotiate TLS 1.3 and inherit OS/runtime hybrid **`X25519MLKEM768`** (RFC 10024) as endpoints enable PQC key exchange. Always probe your exact `<account>.snowflakecomputing.com` and `.privatelink.snowflakecomputing.com` endpoints with OpenSSL 3.5+ to confirm live negotiated key-exchange groups and certificate key strengths (`RSA-3072` / `ECDSA P-384`).
* **Data at Rest & Tri-Secret Secure (`PQC-R1`, `PQC-K1`):**
  * All Snowflake-managed micro-partitions, internal stages, and Fail-Safe data are encrypted with **AES-256** (already quantum-resilient against Grover's algorithm).
  * **Tri-Secret Secure (TSS)** merges Snowflake's HSM key with your cloud CMK into a composite master key:
    * **Snowflake on AWS (AWS KMS)** and **Snowflake on GCP (Cloud KMS):** Use symmetric **AES-256** CMKs (`COMPLIANT` on `PQC-K1`).
    * **Snowflake on Azure (Azure Key Vault / Managed HSM):** Uses asymmetric **RSA-HSM** (3072/4096-bit) keys for TSS composite wrapping (`TRANSITIONAL` bridge on `PQC-K1` until Microsoft/Snowflake support symmetric `oct-HSM` or `ML-KEM` wrapping).
* **Authentication Shift (`PQC-I1`):**
  * Snowflake's mandatory MFA rollout for human users and GA **Workload Identity Federation (WIF)** make static passwords and static **RSA-2048 Key-Pair Authentication** obsolete for cloud-hosted pipelines. Where RSA Key-Pair Auth must remain temporarily (e.g., on-prem ETL appliances), require **RSA-3072/4096** with automated dual-slot (`RSA_PUBLIC_KEY` / `RSA_PUBLIC_KEY_2`) rotation $\le$ 90 days.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Snowflake Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Account & Stage Transport Protocol** | **TLS 1.3** with hybrid **`X25519MLKEM768`** verified on account, PrivateLink/PSC, and external cloud storage endpoints; public ingress blocked via Network Policies on Tier-0/1. | **TLS 1.3** negotiated with classical `X25519`/`P-384` strictly over **AWS PrivateLink / Azure Private Link / GCP PSC** + Network Policy blocking public internet while Snowflake completes endpoint `ML-KEM` rollout. | Weak TLS 1.2 cipher fallbacks (failing BCR-1727), public ingress on Tier-0 without Network Policy, or legacy proxies downgrading TLS. |
| **PQC-T2** | **Certificate & OCSP/CRL Validation** | Full CA chain & hostname verification enforced on all drivers (`insecure_mode=false`, `ocspFailOpen` governed per security policy); proper `.privatelink.snowflakecomputing.com` DNS CNAMEs. | Same as Compliant (no transitional exception for `insecure_mode=true`). | `insecure_mode=true`, `ocsp_fail_open` disabled without CRL/cert validation, or SSL-inspecting corporate proxies breaking TLS pinning with weak ciphers. |
| **PQC-T3** | **Client Drivers, BI & CLI** | **JDBC `5.x+`** (JDK 24+ with `SunEC`), **ODBC `4.x+`** (OpenSSL 3.5+ / WS2025), latest **Python Connector**, **Snowflake CLI (`snow`)**, and updated Tableau/Power BI/dbt/Fivetran/Informatica connectors. | JDBC `3.19+`/`4.x` or ODBC `3.x` enforcing TLS 1.3 on JDK 21 / OpenSSL 3.0–3.4 scheduled for Universal Core (`5.x`/`4.x`) upgrade. | Legacy/EOL JDBC (`< 3.16`), ODBC (`< 3.0`), deprecated **SnowSQL** on outdated OpenSSL, or JDK runtimes missing `SunEC`. |
| **PQC-T4** | **Replication, Snowpipe Streaming & SPCS** | Cross-region replication, Snowpipe Streaming (Java/Python SDK v2+), and SPCS inter-service calls over TLS 1.3; `EXTERNAL ACCESS INTEGRATION` endpoints restricted to TLS 1.3. | Snowflake-managed replication & SPCS internal fabric + private network isolation while streaming SDKs upgrade to PQC runtimes. | Plaintext external API calls from Snowpark UDFs/SPCS, or unencrypted external Kafka connectors feeding Snowpipe. |
| **PQC-T5** | **External Stages, B2B Feeds & Sharing** | **Secure Data Sharing** / **Clean Rooms** (zero file movement) or External Stages over cloud-native TLS 1.3 hybrid; B2B SFTP feeds migrated off RSA-PGP to direct cloud sharing or OpenSSH 9.9+ PQC (`mlkem768x25519-sha256`). | External Stages over TLS 1.3 with short-lived landing staging and documented migration off RSA-2048 PGP drops. | RSA-2048 PGP file drops into S3/ADLS/GCS landing stages, FTP/TLS 1.2 ingest, or pre-signed URLs distributed externally. |
| **PQC-R1** | **Micro-Partition, Stage & Iceberg Cipher** | **AES-256** across all Snowflake micro-partitions, internal stages (`SNOWFLAKE_FULL` / `SNOWFLAKE_SSE`), External Stages (S3 `SSE-KMS` / GCS CMEK / ADLS AES-256), and Iceberg buckets. | None — AES-256 is default in Snowflake and cloud storage today. | External Stages or Iceberg tables pointing to buckets without enforced SSE-KMS/CMEK AES-256, or `CLIENT_SIDE_ENCRYPTION` using AES-128. |
| **PQC-R2** | **Hashing & Integrity** | `SHA2(..., 512)` or `SHA2(..., 384)` / `SHA2(..., 256)` in SQL/Snowpark; federated SSO / WIF eliminating password hashes. | `SHA2(..., 256)` where downstream schemas require 32-byte digests. | `MD5()`, `MD5_HEX()`, or `SHA1()` used for cryptographic integrity, security tokens, or PII pseudonymization without HMAC-SHA256+. |
| **PQC-R3** | **Time Travel, Fail-Safe, Clones & DR** | Business Critical+ with **Tri-Secret Secure** + **`PERIODIC_DATA_REKEYING = TRUE`** + cross-region Replication to TSS-enabled DR account; exported archives stored on WORM Object Lock/Immutable Blob buckets. | Standard/Enterprise with `PERIODIC_DATA_REKEYING = TRUE` on Tier-2 workloads, or Azure TSS using RSA-4096 HSM key. | `PERIODIC_DATA_REKEYING = FALSE` on Tier-0/1 accounts, or unencrypted `COPY INTO` exports written to unprotected buckets. |
| **PQC-R4** | **Column Encryption & Masking (Horizon)** | Snowflake **Dynamic Data Masking / Row Access Policies** + external KMS-backed AES-256-GCM tokenization/encryption (e.g., Protegrity / Skyflow / External Function with KMS DEK) for Tier-0 multi-decade PII/PHI. | Dynamic Data Masking + External Function CLE using RSA-4096 KMS wrapping queued for symmetric/PQC wrapper migration. | Hard-coded encryption keys inside SQL UDFs, `ENCRYPT_RAW` with AES-128 or static IVs, or unmasked Tier-0 PII/PHI. |
| **PQC-K1** | **Tri-Secret Secure (CMK Wrapping)** | **Tri-Secret Secure** enabled with **AWS KMS** or **GCP Cloud KMS** symmetric **AES-256** CMK (plus matching CMKs on all External Stage & Iceberg buckets). | **Tri-Secret Secure** enabled with **Azure Key Vault Managed HSM `RSA-HSM` 3072/4096** (pending symmetric/`ML-KEM` TSS support on Azure). | No Tri-Secret Secure on Tier-0 regulated accounts, or External Stages using static client-supplied master keys (`MASTER_KEY = '...'`) in DDL. |
| **PQC-K2** | **KMS / HSM & Secret Management** | FIPS 140-3 Cloud KMS/HSM for TSS + Snowflake **External Secret Providers** (WIF-backed AWS Secrets Manager / Azure Key Vault / GCP Secret Manager) or Snowflake `SECRET` objects protected by TSS. | FIPS 140-2/3 KMS with confirmed vendor PQC roadmap. | Plaintext API keys/passwords in Snowpark notebooks, SQL worksheets, dbt profiles, or stage DDL `CREDENTIALS=(AWS_KEY_ID=...)`. |
| **PQC-K3** | **Automated Key Rotation & Rekeying** | **`PERIODIC_DATA_REKEYING = TRUE`** (annual automatic table/file rekeying) + automated KMS CMK annual rotation ($\le$ 90d Tier-0) + verified TSS re-registration/failover drill. | `PERIODIC_DATA_REKEYING = TRUE` + semi-annual CMK rotation runbook. | `PERIODIC_DATA_REKEYING = FALSE`, disabled Cloud KMS auto-rotation, or untested CMK revocation/recovery procedures. |
| **PQC-K4** | **BYOK & Storage Integration Scoping** | BYOK imported via `ML-KEM`/AES-KWP/HSM ceremony; all External Stages & Iceberg Volumes use **`STORAGE INTEGRATION`** (IAM Role / Azure Managed Identity / GCP SA) with zero static keys. | RSA-4096 OAEP-SHA256 BYOK import ceremony; scoped `STORAGE INTEGRATION`. | Static `AWS_SECRET_KEY`, `AZURE_SAS_TOKEN`, or GCP HMAC keys embedded in `CREATE STAGE` DDL. |
| **PQC-I1** | **User & Service Authentication** | **SAML/OIDC SSO + Phishing-Resistant MFA (Passkeys)** for `TYPE = PERSON` users; **Workload Identity Federation (WIF)** or **OAuth 2.0** for `TYPE = SERVICE` accounts; passwords disabled via `AUTHENTICATION POLICY`. | WIF/OAuth for cloud workloads + **RSA-3072/4096 Key-Pair Auth** (rotated $\le$ 90d via dual-slot) or short-lived **PATs** ($\le$ 30d, network-policy-bound) strictly for legacy on-prem tools. | Password-only human logins without MFA, static **RSA-2048** key pairs never rotated, shared service passwords, or unrestricted long-lived PATs. |
| **PQC-I2** | **TLS Certificates & PKI** | Snowflake server certificates upgraded to **RSA-3072 / ECDSA P-384** (tracking `ML-DSA`); internal client/proxy certs automated ($\le$ 90d) via Vault/ACME. | Automated $\le$ 90d ECDSA P-384 / RSA-3072 certs for internal BI gateways and reverse proxies. | Static multi-year proxy/gateway certs, SHA-1/RSA-1024 CAs, or unmonitored OCSP/CA bundles in BI servers. |
| **PQC-I3** | **SPCS Images, Native Apps & Packages** | Signed **Snowpark Container Services (SPCS)** OCI images, verified Snowflake Marketplace Native Apps, and pinned Anaconda/PyPI channels with SHA-256 verification. | Signed internal OCI registry images + pinned package versions. | Unsigned third-party containers in SPCS or unverified external JARs/wheels uploaded to internal stages. |
| **PQC-I4** | **Audit Logs & Governance** | `ACCOUNT_USAGE` (`ACCESS_HISTORY`, `LOGIN_HISTORY`, `QUERY_HISTORY`) and `ORGANIZATION_USAGE.CREDENTIALS` continuously streamed to SIEM + immutable WORM bucket (365d+ beyond Snowflake's 1-year retention). | Automated daily export of `ACCOUNT_USAGE` audit tables to WORM cloud storage with SHA-256+ digests. | Relying solely on Snowflake's rolling 365-day `ACCOUNT_USAGE` retention without immutable archival for regulated workloads. |
| **PQC-A1** | **Policy-as-Code & Automated CBOM** | `AUTHENTICATION POLICY`, `NETWORK POLICY`, `STORAGE INTEGRATION`, and TSS configurations managed via Terraform/Snowflake DCM; automated weekly SQL CBOM audit. | Version-controlled SQL governance scripts; quarterly CBOM audit. | Ad-hoc `ACCOUNTADMIN` console edits, hard-coded cipher suites in client apps, or custom crypto UDFs. |
| **PQC-A2** | **Schema & Column Sizing for PQC** | Tables storing X.509 certs, public keys, JWTs, or signatures use `VARCHAR` (default 16 MB in Snowflake) or `BINARY` (default 8 MB) without restrictive `VARCHAR(2048)` caps < 16 KB. | Audited and widened prior to `ML-DSA`/`SLH-DSA` artifact ingestion. | Fixed `VARCHAR(1024)` / `BINARY(2048)` columns storing certs/signatures (will truncate 3–49 KB PQC artifacts). |
| **PQC-A3** | **Edition & Vendor Governance** | Business Critical+ edition for all Tier-0/1 accounts (enabling TSS + PrivateLink); Snowflake PQC & BCR release notes tracked every sprint. | Enterprise edition for Tier-2 non-regulated accounts; Business Critical budgeted for Tier-0/1. | Hosting Tier-0 PII/PHI on Standard edition (lacks Tri-Secret Secure and PrivateLink) or ignoring Snowflake BCR deprecation notices. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Snowflake SQL Cryptographic & Client CBOM Discovery

Run as `ACCOUNTADMIN` (or a dedicated `SECURITY_AUDITOR` role with `IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE`):

```sql
-- 1. Account Edition, Periodic Data Rekeying, Tri-Secret Secure & PrivateLink status
SHOW PARAMETERS LIKE 'PERIODIC_DATA_REKEYING' IN ACCOUNT;
SHOW PARAMETERS LIKE 'MIN_DATA_RETENTION_TIME_IN_DAYS' IN ACCOUNT;
SELECT SYSTEM$GET_CMK_INFO();             -- Verify Tri-Secret Secure CMK ARN / Vault URI (Business Critical+)
SELECT SYSTEM$GET_PRIVATELINK_CONFIG();   -- Verify PrivateLink / PSC configuration

-- 2. Audit ALL Client Drivers & Versions (last 30 days) — FLAG legacy JDBC <5.x, ODBC <4.x, old SnowSQL!
SELECT
    client_application_id,
    client_application_version,
    PARSE_JSON(client_environment):OS::STRING          AS client_os,
    PARSE_JSON(client_environment):OS_VERSION::STRING  AS client_os_version,
    PARSE_JSON(client_environment):JAVA_VERSION::STRING AS java_version,
    PARSE_JSON(client_environment):PYTHON_VERSION::STRING AS python_version,
    COUNT(*) AS session_count,
    COUNT(DISTINCT user_name) AS distinct_users,
    MAX(created_on) AS last_seen
FROM snowflake.account_usage.sessions
WHERE created_on >= DATEADD('day', -30, CURRENT_TIMESTAMP())
GROUP BY 1, 2, 3, 4, 5, 6
ORDER BY session_count DESC;

-- 3. Audit Authentication Methods (FLAG PASSWORD without MFA, static RSA_KEYPAIR, old tokens!)
SELECT
    first_authentication_factor,
    second_authentication_factor,
    reported_client_type,
    reported_client_version,
    COUNT(*) AS login_count,
    COUNT(DISTINCT user_name) AS distinct_users
FROM snowflake.account_usage.login_history
WHERE event_timestamp >= DATEADD('day', -30, CURRENT_TIMESTAMP())
  AND is_success = 'YES'
GROUP BY 1, 2, 3, 4
ORDER BY login_count DESC;

-- 4. Inventory Active Credentials Across Organization (PATs, Passkeys, WIF, RSA Key Pairs)
--    (Requires ORGADMIN or SNOWFLAKE.ORGANIZATION_USAGE access)
SELECT
    account_name,
    user_name,
    credential_type,          -- KEYPAIR, PAT, WORKLOAD_IDENTITY, PASSWORD, etc.
    status,
    created_on,
    expires_at,
    DATEDIFF('day', created_on, CURRENT_TIMESTAMP()) AS age_days
FROM snowflake.organization_usage.credentials
WHERE status = 'ACTIVE'
ORDER BY credential_type, age_days DESC;

-- 5. Find Users with Static RSA Keys or Missing Type Classification (PERSON vs SERVICE)
SELECT
    name,
    type,                     -- FLAG NULL or PERSON using KEYPAIR without SSO/MFA
    has_password,
    has_rsa_public_key,
    has_mfa,
    default_secondary_roles,
    last_success_login
FROM snowflake.account_usage.users
WHERE deleted_on IS NULL
  AND disabled = 'false'
  AND (has_password = 'true' OR has_rsa_public_key = 'true')
ORDER BY type, has_rsa_public_key DESC;

-- 6. Audit External Stages & Storage Integrations (FLAG stages NOT using STORAGE INTEGRATION!)
SELECT
    stage_catalog,
    stage_schema,
    stage_name,
    stage_type,
    stage_url,
    storage_integration,      -- NON-COMPLIANT if NULL on an External Stage (likely static keys/SAS!)
    stage_owner
FROM snowflake.account_usage.stages
WHERE deleted IS NULL
  AND stage_type = 'External Named'
ORDER BY storage_integration NULLS FIRST, stage_url;

-- 7. Audit Network Policies & Authentication Policies attached at Account Level
SHOW NETWORK POLICIES;
SHOW AUTHENTICATION POLICIES;
SELECT * FROM TABLE(INFORMATION_SCHEMA.POLICY_REFERENCES(
    REF_ENTITY_NAME => CURRENT_ACCOUNT(),
    REF_ENTITY_DOMAIN => 'ACCOUNT'
));

-- 8. Detect Schema Columns Storing Certs/Keys/Signatures That Could Truncate PQC Artifacts (PQC-A2)
SELECT table_catalog, table_schema, table_name, column_name, data_type, character_maximum_length, character_octet_length
FROM snowflake.account_usage.columns
WHERE deleted IS NULL
  AND table_catalog NOT IN ('SNOWFLAKE', 'SNOWFLAKE_SAMPLE_DATA')
  AND REGEXP_LIKE(column_name, '.*(CERT|PUBKEY|PUBLIC_KEY|SIGNATURE|X509|JWT|TOKEN).*', 'i')
  AND ((data_type = 'TEXT' AND character_maximum_length < 16384)
    OR (data_type = 'BINARY' AND character_octet_length < 16384));
```

### 3.2 Live TLS 1.3, Hybrid `X25519MLKEM768` & Certificate Key Probe

Test **both** your public account URL and PrivateLink/PSC URL (plus every External Stage cloud bucket) using OpenSSL 3.5+:

```bash
SF_ACCOUNT_HOST="<orgname-accountname>.snowflakecomputing.com"
SF_PRIVATELINK_HOST="<orgname-accountname>.privatelink.snowflakecomputing.com"

for HOST in "$SF_ACCOUNT_HOST" "$SF_PRIVATELINK_HOST"; do
  echo "=== Probing $HOST ==="
  openssl s_client -connect "${HOST}:443" \
    -servername "$HOST" \
    -tls1_3 \
    -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
    </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Server public key|Peer signature|Verify return code"
done

# Confirm legacy weak TLS 1.2 RSA ciphers are rejected (BCR-1727 check)
openssl s_client -connect "${SF_ACCOUNT_HOST}:443" -tls1_2 -cipher 'AES256-SHA256' </dev/null 2>&1 \
  | grep -E "alert handshake failure|no cipher|Protocol"
```

### 3.3 CBOM Discovery Checklist
- [ ] All Snowflake accounts across AWS, Azure, and GCP inventoried with Edition, Region, Cloud, and Mosca Tier (`0`/`1`/`2`).
- [ ] `Tri-Secret Secure` (`SYSTEM$GET_CMK_INFO`) and `PERIODIC_DATA_REKEYING` status recorded per account.
- [ ] 30-day client driver inventory exported from `ACCOUNT_USAGE.SESSIONS` (capturing all BI tools, dbt, Airflow, Informatica, Fivetran, custom Python/Java apps).
- [ ] Every active `KEYPAIR`, `PASSWORD`, `PAT`, and `WORKLOAD_IDENTITY` credential mapped from `ORGANIZATION_USAGE.CREDENTIALS`.
- [ ] Every `External Named` stage URL and Apache Iceberg `EXTERNAL VOLUME` cross-referenced with its underlying S3/ADLS/GCS SOP (`pqc-sop-azure-storage.md` / `pqc-sop-gcp-cloud-storage.md`).

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Finding | Control Violated | Remediation Action | Target Compliance State |
| :--- | :--- | :--- | :--- |
| Public/PrivateLink endpoint negotiates TLS 1.3 classical `X25519` (no `ML-KEM` yet) | `PQC-T1` | Enforce **PrivateLink / PSC** + Account `NETWORK POLICY` blocking public internet; track Snowflake Envoy hybrid `ML-KEM` GA; upgrade client runtimes so `X25519MLKEM768` negotiates automatically once live. | `TRANSITIONAL` $\rightarrow$ `COMPLIANT` |
| Legacy JDBC (`< 5.x`), ODBC (`< 4.x`), old Python/SnowSQL, or JDK missing `SunEC` | `PQC-T3`, `PQC-T1` | Upgrade to Snowflake Universal Core **JDBC 5.x+**, **ODBC 4.x+**, latest **Python Connector**, and **Snowflake CLI (`snow`)** on OpenSSL 3.5+ / WS2025 / JDK 24+. | `COMPLIANT` |
| Tier-0/1 account lacks Tri-Secret Secure or `PERIODIC_DATA_REKEYING = FALSE` | `PQC-K1`, `PQC-K3`, `PQC-R3` | Upgrade to Business Critical (if needed), enable `PERIODIC_DATA_REKEYING = TRUE`, and register Cloud KMS CMK for **Tri-Secret Secure**. | `COMPLIANT` (AWS/GCP) or `TRANSITIONAL` (Azure HSM RSA-4096) |
| Service accounts using static **RSA-2048 Key-Pair Auth** or passwords | `PQC-I1` | Migrate cloud workloads to **Workload Identity Federation (WIF)**; migrate BI/SaaS to **OAuth 2.0**; for unavoidable on-prem legacy tools, rotate to **RSA-4096** ($\le$ 90d) or network-bound short-lived **PATs** ($\le$ 30d). | `COMPLIANT` |
| External Stages with `storage_integration IS NULL` or buckets lacking KMS CMK | `PQC-K4`, `PQC-R1`, `PQC-T1` | Replace static keys/SAS tokens with **`STORAGE INTEGRATION`** (IAM Role / Managed Identity / GCP SA); enforce bucket-level AES-256 KMS CMK + TLS 1.3 and grant KMS permissions to the Snowflake integration principal. | `COMPLIANT` |
| `MD5()` / `SHA1()` used for PII hashing or RSA-2048 PGP file drops into landing stages | `PQC-R2`, `PQC-T5` | Replace with `SHA2(col, 512)` / HMAC; migrate B2B partners from PGP file drops to **Snowflake Secure Data Sharing** or OpenSSH 9.9+ PQC SFTP. | `COMPLIANT` |

### Blast Radius & Operational Caveats

1. **Tri-Secret Secure CMK Revocation = Instant Account-Wide Outage:**
   * Disabling, deleting, or misconfiguring IAM/Key Policy permissions on the AWS KMS / Azure Key Vault / GCP Cloud KMS key backing Tri-Secret Secure immediately blocks Snowflake from unwrapping the composite master key—halting **all queries, warehouses, and logins** within minutes. Always enable **KMS deletion protection (30-day pending window)**, Azure Key Vault **Soft-Delete + Purge Protection**, and automated IAM drift alerts before activating TSS.
2. **External Stage & Iceberg KMS Coupling:**
   * Enabling SSE-KMS/CMEK on an S3/ADLS/GCS bucket backing External Stages, Snowpipe, or Iceberg External Volumes **without first granting KMS `Decrypt`/`Encrypt`/`GenerateDataKey*` to the Snowflake `STORAGE INTEGRATION` IAM Role / Managed Identity / GCP SA** causes immediate `COPY INTO` and Iceberg query failures.
3. **BCR-1727 & Universal Core Driver Migration:**
   * Legacy Java 8/11 servers with stripped security providers (`SunEC` disabled) or old BI gateways (Tableau Server, Power BI On-Premises Data Gateway, Informatica PowerCenter) fail with TLS handshake errors once weak TLS 1.2 ciphers are retired. Always audit `ACCOUNT_USAGE.SESSIONS` over a full 30-day billing/close cycle before tightening policies.
4. **PrivateLink DNS + OCSP / CRL Egress:**
   * PrivateLink endpoints require exact `.privatelink.snowflakecomputing.com` hostnames (not the public hostname) and reachable OCSP/CRL endpoints via PrivateLink (`ocsp.<account>.privatelink.snowflakecomputing.com`) or proxy; otherwise `insecure_mode=false` blocks connections.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

| Wave | Scope | Mosca Tier | Key Deliverables | Gate Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Non-prod Snowflake account & staging pipelines | Tier 2 | Upgrade to JDBC 5.x / ODBC 4.x / `snow` CLI on WS2025/OpenSSL 3.5+; test WIF (`TYPE=SERVICE`), `AUTHENTICATION POLICY`, TSS activation, and External Stage KMS CMK. | Zero TLS/auth errors across dbt, Airflow, BI gateway, Snowpipe, and Iceberg tests. |
| **Wave 1: Drivers, Stages & Rekeying** | All accounts (Prod & Non-Prod) | Tier 2 / 1 / 0 | Enable `PERIODIC_DATA_REKEYING = TRUE` globally; upgrade all BI/ETL/app drivers; convert all External Stages & Iceberg Volumes to `STORAGE INTEGRATION` + bucket KMS CMK. | 0 legacy drivers in `ACCOUNT_USAGE.SESSIONS`; 0 External Stages with `storage_integration IS NULL`. |
| **Wave 2: Identity & Network Hardening** | Enterprise Analytics & BI Prod accounts | Tier 1 | Migrate cloud pipelines from RSA Key-Pair Auth to **Workload Identity Federation (WIF)**; enforce MFA/SSO + `AUTHENTICATION POLICY`; enable **PrivateLink / PSC** + Account `NETWORK POLICY`. | 0 password-only logins; 0 unrotated RSA-2048 keys; 100% private connectivity verified. |
| **Wave 3: Crown-Jewel Sovereignty** | Regulated PII/PHI/Finance Prod accounts | Tier 0 | Activate **Tri-Secret Secure** on Primary + DR Replication accounts; enforce 90-day KMS rotation + WORM `ACCOUNT_USAGE` audit export; deploy Horizon Dynamic Data Masking + external AES-256 tokenization on Tier-0 columns. | `SYSTEM$GET_CMK_INFO()` active on Primary & DR; quarterly DR failover & audit verification signed off. |

### Maintenance Windows & Rollback Strategy
* **`PERIODIC_DATA_REKEYING = TRUE`:** Zero downtime; Snowflake rekeys micro-partitions transparently in the background (note minor background serverless credit usage for large historical tables).
* **Tri-Secret Secure Activation:** Requires Snowflake Support registration (`SYSTEM$REGISTER_CMK_INFO` $\rightarrow$ `SYSTEM$VERIFY_CMK_INFO` $\rightarrow$ `SYSTEM$ACTIVATE_CMK_INFO`). Zero query downtime during activation; **always validate `SYSTEM$VERIFY_CMK_INFO()` returns `OK`** before activation.
* **Authentication & Network Policies:** Test new policies at the **User level first** (`ALTER USER ... SET AUTHENTICATION POLICY ...`) before promoting to Account level; keep a break-glass `ACCOUNTADMIN` user with phishing-resistant MFA excluded from automated lockouts for < 5-minute rollback.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Enable Annual Automatic Rekeying & Tri-Secret Secure (`PQC-K1`, `PQC-K3`, `PQC-R3`)

```sql
USE ROLE ACCOUNTADMIN;

-- 1. Enable annual automatic micro-partition rekeying (all Enterprise+ accounts)
ALTER ACCOUNT SET PERIODIC_DATA_REKEYING = TRUE;

-- 2. Register Customer-Managed Key for Tri-Secret Secure (Business Critical+ — AWS KMS example)
--    Prerequisite: Grant Snowflake's AWS IAM principal kms:Decrypt, kms:Encrypt, kms:GenerateDataKey* on the symmetric AES-256 KMS key
SELECT SYSTEM$REGISTER_CMK_INFO(
    'arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab'
);

-- 3. Verify Snowflake can reach and unwrap with your CMK BEFORE activating!
SELECT SYSTEM$VERIFY_CMK_INFO();
-- Expected: "CMK verification succeeded"

-- 4. Activate Tri-Secret Secure (self-service on supported regions, or coordinate with Snowflake Support)
SELECT SYSTEM$ACTIVATE_CMK_INFO();
```
*(For GCP, pass the Cloud KMS symmetric key resource path `projects/<proj>/locations/<loc>/keyRings/<ring>/cryptoKeys/<key>`; for Azure, pass the Azure Key Vault Managed HSM `RSA-HSM` 4096-bit key URI.)*

### Task 2: Migrate Service Accounts from Static RSA Keys to Workload Identity Federation (`PQC-I1`)

```sql
USE ROLE SECURITYADMIN;

-- 1. Create a SERVICE user authenticated via AWS IAM Role / Entra ID / GCP Service Account (zero static RSA keys!)
-- Example: AWS IAM Workload Identity Federation
CREATE USER svc_airflow_prod
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = AWS
    ARN  = 'arn:aws:iam::123456789012:role/prod-airflow-snowflake-role'
  )
  DEFAULT_ROLE = ROLE_ETL_PROD
  DEFAULT_WAREHOUSE = WH_ETL_PROD
  COMMENT = 'PQC-compliant WIF service account (replaces static RSA key-pair)';

-- Example: Microsoft Entra ID Workload Identity Federation
CREATE USER svc_adf_prod
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER  = 'https://login.microsoftonline.com/<entra-tenant-id>/v2.0'
    SUBJECT = '<managed-identity-object-id>'
  )
  DEFAULT_ROLE = ROLE_ETL_PROD;

-- 2. Enforce strict Authentication Policy across the account (block raw passwords; require SSO/MFA, WIF, OAuth, or governed PAT/RSA-4096)
CREATE OR REPLACE AUTHENTICATION POLICY corp_pqc_auth_policy
  AUTHENTICATION_METHODS = ('SAML', 'OAUTH', 'WORKLOAD_IDENTITY', 'KEYPAIR', 'PROGRAMMATIC_ACCESS_TOKEN')
  MFA_AUTHENTICATION_METHODS = ('PASSKEY', 'TOTP')
  MFA_ENROLLMENT = REQUIRED
  PAT_POLICY = (
    DEFAULT_EXPIRY_IN_DAYS = 15,
    MAX_EXPIRY_IN_DAYS = 30,
    NETWORK_POLICY_EVALUATION = ENFORCED_REQUIRED
  );

-- Apply to canary user first, then promote to account:
-- ALTER USER canary_test_user SET AUTHENTICATION POLICY corp_pqc_auth_policy;
ALTER ACCOUNT SET AUTHENTICATION POLICY corp_pqc_auth_policy;
```

### Task 3: Harden External Stages & Enforce PrivateLink Network Policy (`PQC-K4`, `PQC-T1`, `PQC-R1`)

```sql
USE ROLE ACCOUNTADMIN;

-- 1. Create Storage Integration backed by IAM Role / Managed Identity / GCP SA (zero static keys)
CREATE OR REPLACE STORAGE INTEGRATION prod_s3_pqc_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/snowflake-prod-stage-role'
  STORAGE_ALLOWED_LOCATIONS = ('s3://corp-prod-snowflake-stage/');

-- 2. Enforce AES-256 KMS encryption on the External Stage
CREATE OR REPLACE STAGE prod_db.landing.ext_stage_pqc
  STORAGE_INTEGRATION = prod_s3_pqc_int
  URL = 's3://corp-prod-snowflake-stage/'
  ENCRYPTION = (
    TYPE = 'AWS_SSE_KMS',
    KMS_KEY_ID = 'arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab'
  );

-- 3. Restrict Tier-0/1 Account Ingress strictly to PrivateLink / PSC + Corporate Egress Rules
CREATE NETWORK RULE prod_privatelink_ingress_rule
  TYPE = AWSVPCEID
  VALUE_LIST = ('vpce-0123456789abcdef0')
  MODE = INGRESS;

CREATE NETWORK POLICY prod_privatelink_only_policy
  ALLOWED_NETWORK_RULE_LIST = ('prod_privatelink_ingress_rule');

ALTER ACCOUNT SET NETWORK_POLICY = prod_privatelink_only_policy;
```

### Task 4: Upgrade Client Drivers & Connection Configurations (`PQC-T2`, `PQC-T3`)

```properties
# Snowflake JDBC Driver 5.x+ (JDK 24+ with SunEC) over PrivateLink + Workload Identity / OAuth
jdbc:snowflake://<org-account>.privatelink.snowflakecomputing.com/?\
db=PROD_DB&warehouse=WH_BI_PROD&role=ROLE_BI_READER&\
authenticator=WORKLOAD_IDENTITY&workload_identity_provider=AWS&\
insecureMode=false
```

```python
# Snowflake Python Connector (latest, OpenSSL 3.5+) using Workload Identity Federation
import snowflake.connector

conn = snowflake.connector.connect(
    account="<org-account>",
    host="<org-account>.privatelink.snowflakecomputing.com",
    authenticator="WORKLOAD_IDENTITY",
    workload_identity_provider="OIDC",  # or "AWS" / "AZURE" / "GCP"
    database="PROD_DB",
    warehouse="WH_ETL_PROD",
    insecure_mode=False,
)
```

### Task 5: Post-Change Verification Suite

```sql
-- 1. Confirm PERIODIC_DATA_REKEYING = TRUE and Tri-Secret Secure active
SHOW PARAMETERS LIKE 'PERIODIC_DATA_REKEYING' IN ACCOUNT;
SELECT SYSTEM$GET_CMK_INFO();

-- 2. Verify zero External Stages lack a STORAGE INTEGRATION
SELECT COUNT(*) AS non_compliant_stages
FROM snowflake.account_usage.stages
WHERE deleted IS NULL AND stage_type = 'External Named' AND storage_integration IS NULL;
-- Expected: 0

-- 3. Verify zero password-only logins in the last 7 days
SELECT COUNT(*) AS password_only_logins
FROM snowflake.account_usage.login_history
WHERE event_timestamp >= DATEADD('day', -7, CURRENT_TIMESTAMP())
  AND is_success = 'YES'
  AND first_authentication_factor = 'PASSWORD'
  AND second_authentication_factor IS NULL;
-- Expected: 0
```

```bash
# 4. Verify live TLS 1.3 handshake, hybrid ML-KEM negotiation & cert key strength
openssl s_client -connect "<org-account>.privatelink.snowflakecomputing.com:443" \
  -servername "<org-account>.privatelink.snowflakecomputing.com" \
  -tls1_3 -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Server public key|Verify return code"
```

---

## 7. Database User & Application Team FAQ

**Q1: Do we need to rebuild or re-encrypt our existing Snowflake tables for PQC?**  
No. Snowflake already encrypts all micro-partitions, Time Travel, and Fail-Safe storage with **AES-256**, which is quantum-resilient under `STD-DATA-PQC-001`. Enabling `PERIODIC_DATA_REKEYING = TRUE` and Tri-Secret Secure automatically rotates and re-wraps keys in the background with zero application downtime.

**Q2: We currently use RSA Key-Pair Authentication for dbt, Airflow, and Python jobs. Do we have to remove it immediately?**  
RSA key-pair signatures are not vulnerable to *Harvest Now, Decrypt Later* confidentiality loss today, so you will not have an immediate break—**provided** the underlying TLS 1.3 channel is hardened. However, under `STD-DATA-PQC-001` (`PQC-I1`), static RSA keys are being phased out in favor of **Workload Identity Federation (WIF)** (for AWS/Azure/GCP workloads) and **OAuth 2.0**. If an on-prem tool still needs key-pair auth during transition, upgrade it from RSA-2048 to **RSA-4096** and rotate every 90 days using `RSA_PUBLIC_KEY` / `RSA_PUBLIC_KEY_2`.

**Q3: Will upgrading to Snowflake JDBC 5.x / ODBC 4.x or Snowflake CLI (`snow`) break our queries or BI dashboards?**  
SQL syntax and query behavior remain identical. The main changes are: (a) dropping legacy weak TLS 1.2 ciphers (BCR-1727), (b) enforcing valid certificate chains (`insecureMode=false`), and (c) retiring deprecated **SnowSQL** in favor of **`snow` CLI**. Test BI gateways (Power BI, Tableau, Looker, MicroStrategy) in Wave 0 to catch old Java/OpenSSL runtimes.

**Q4: Why did our Java app fail to connect after Snowflake's TLS hardening even after upgrading the JDBC driver?**  
Check your JVM security providers (`java.security`). Snowflake's Envoy TLS 1.3 / strong ECDHE handshakes require the **`SunEC`** elliptic-curve provider enabled on JDK 17/21/24+. Stripped JRE builds or legacy FIPS configs disabling `SunEC` cause handshake failures.

**Q5: Does enabling Tri-Secret Secure or `PERIODIC_DATA_REKEYING` impact query latency or cost?**  
Query latency is unchanged because micro-partition decryption uses hardware-accelerated AES-256. `PERIODIC_DATA_REKEYING` consumes a small amount of background Snowflake serverless credit once per year per partition older than 1 year (typically < 0.5% of compute spend), and Tri-Secret Secure requires Business Critical edition plus minor Cloud KMS API call charges.

**Q6: We use Snowflake Apache Iceberg Tables on S3 / ADLS Gen2 / GCS. Does Tri-Secret Secure encrypt those Parquet files?**  
No! Iceberg tables stored in customer-managed **External Volumes** are encrypted by your cloud storage bucket's KMS policy—**not** by Snowflake's internal Tri-Secret Secure key hierarchy. You must separately apply the bucket-level PQC SOP ([Azure Storage SOP](../azure/storage.md) or [GCP Cloud Storage SOP](../gcp/cloud-storage.md)) and grant the Snowflake External Volume IAM Role / Managed Identity / GCP SA KMS access.

**Q7: How do we share data with external partners without sending RSA-2048 PGP files over SFTP?**  
Replace file drops with **Snowflake Secure Data Sharing** (or **Reader Accounts** / **Data Clean Rooms**), which eliminate file movement and static encryption keys completely. If a partner requires raw files, transfer them via direct cloud-to-cloud TLS 1.3 staging or OpenSSH 9.9+ PQC SFTP (`mlkem768x25519-sha256`).

**Q8: Why does Snowflake on Azure show `TRANSITIONAL` for `PQC-K1` while Snowflake on AWS/GCP shows `COMPLIANT`?**  
Snowflake Tri-Secret Secure on AWS KMS and GCP Cloud KMS uses **256-bit symmetric AES CMKs** (quantum-resilient today). On Azure, Snowflake Tri-Secret Secure currently wraps with **Azure Key Vault `RSA-HSM`** keys (3072/4096-bit), which qualifies as an approved `TRANSITIONAL` bridge under `STD-DATA-PQC-001` until Microsoft and Snowflake enable symmetric `oct-HSM` or `ML-KEM` TSS wrapping.

---

## See Also
- [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)
- [SOP: Databricks & Unity Catalog](databricks-uc.md)
- [SOP: GCP BigQuery & BigLake](../gcp/bigquery.md)
- [SOP: Microsoft Fabric & Azure Synapse Analytics](../azure/fabric-synapse.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](../azure/storage.md)
- [SOP: GCP Cloud Storage (GCS Buckets)](../gcp/cloud-storage.md)
