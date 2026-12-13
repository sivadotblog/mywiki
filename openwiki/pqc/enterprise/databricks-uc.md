---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration for Databricks & Unity Catalog"
description: "Databricks Lakehouse Platform across AWS, Microsoft Azure (Azure Databricks), and Google Cloud (GCP), including Unity Catalog (Catalogs, Schemas, Managed/External Tables, Volumes, External Locations, Storage."
tags: [pqc, security, cryptography, sop, databricks, unity-catalog, delta-sharing, cmk, spark, tls-1.3, x25519mlkem768, oidc]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration for Databricks & Unity Catalog

> **SOP ID:** `SOP-PQC-DBX-001`  
> **Parent Standard:** [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 13, 2026 (Updated for Databricks Hybrid `X25519MLKEM768` & `RSA-3072`/`ECDSA P-384` Certificate Announcement)  
> **Applies To:** Databricks Lakehouse Platform across **AWS**, **Microsoft Azure (Azure Databricks)**, and **Google Cloud (GCP)**, including **Unity Catalog** (Catalogs, Schemas, Managed/External Tables, Volumes, External Locations, Storage Credentials), **Delta Sharing**, **Databricks SQL Warehouses** (Serverless & Pro), **Classic & Serverless Compute**, **Databricks Secrets**, and JDBC/ODBC/Databricks Connect clients.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Databricks uses a split **Control Plane + Data Plane + Customer Cloud Storage** architecture. PQC compliance therefore spans **four distinct cryptographic trust boundaries**—and gaps almost always hide at the seams (Spark inter-node shuffle, Unity Catalog External Locations, legacy PATs/Delta Sharing bearer tokens, and old Simba BI drivers).

### Shared Responsibility Boundary

| Architectural Plane | Databricks (Vendor) Owns | Customer (Platform Owner) Owns |
| :--- | :--- | :--- |
| **Control Plane (Web UI, REST APIs, Unity Catalog Metastore, Managed Services)** | Control plane TLS termination, internal service mesh encryption, Managed Services encryption runtime, and Serverless compute isolation. | Enabling **Customer-Managed Keys (CMK) for Managed Services**, configuring **Front-End & Back-End Private Link / PSC**, disabling static PATs in favor of OAuth/OIDC, and enforcing IP Access Lists. |
| **Data Plane — Classic Compute (Customer VPC/VNet)** | Databricks Runtime (DBR) images, Spark engine binaries, and encrypted Control-to-Data plane secure cluster connectivity (SCC) relay. | Enforcing **Spark inter-node encryption** (`spark.authenticate`, `spark.network.crypto.enabled`, `spark.io.encryption.enabled`, `spark.ssl.*`) via Cluster Policies, encrypting local NVMe/EBS/Managed Disk spill volumes (AES-256), and managing VNet/VPC egress. |
| **Data Plane — Serverless Compute (SQL Warehouses, Jobs, Notebooks)** | Serverless compute VM isolation, internal worker-to-worker encryption, and runtime patching. | Configuring **Network Connectivity Configurations (NCC)** for private access to storage/DBs and upgrading BI/app SQL drivers. |
| **Customer Cloud Storage (S3 / ADLS Gen2 / GCS — Root Workspace & Unity Catalog External Locations)** | Short-lived credential vending from Unity Catalog to compute engines. | Enforcing **AES-256 + Cloud KMS CMK** on Workspace Storage, Unity Catalog Managed/Catalog Storage, and every **External Location bucket/container**; enforcing TLS 1.3 minimum on storage endpoints; removing legacy DBFS mounts. |
| **External Sharing & Clients (Delta Sharing, JDBC/ODBC, Databricks Connect)** | Delta Sharing protocol server and pre-signed short-lived cloud storage URL vending. | Eliminating static Delta Sharing bearer tokens in favor of **D2D Sharing** or **OIDC Token Federation**; migrating from legacy Simba drivers to **Databricks OSS JDBC Driver** / modern ODBC with **OAuth 2.0 (`AuthMech=11`)** on PQC-ready runtimes. |

### December 2026 Vendor PQC Readiness Snapshot

* **Control Plane, SQL Warehouse & API Transit — Hybrid `X25519MLKEM768` NOW LIVE (`PQC-T1`):**
  * **December 2026 Announcement:** Databricks now natively offers **hybrid post-quantum TLS 1.3 key exchange (`X25519MLKEM768`, IETF RFC 10024 / NIST FIPS 203)** across its TLS endpoints, directly mitigating *Harvest Now, Decrypt Later (HNDL)* interception of customer web UI, REST API, SQL Warehouse, and Delta Sharing traffic.
  * **Stronger Server Certificate Keys (`PQC-I2`):** Alongside `X25519MLKEM768`, Databricks has upgraded most of its TLS certificates to stronger **`RSA-3072`** or **`ECDSA P-384`** keys—moving off `ECDSA P-256` and `RSA-2048` in response to cryptographic community concerns (highlighted by Bruce Schneier and NIST's tighter deprecation posture) regarding `P-256` security margins ahead of full `ML-DSA` certificate rollout.
  * **Customer Action Required to Realize PQC Transit:** Server-side `X25519MLKEM768` only activates when **client drivers, BI gateways, browsers, and SDK runtimes** also advertise `X25519MLKEM768` (OpenSSL 3.5+, BoringSSL, Windows Server 2025 Schannel/SymCrypt, JDK 24+). Always probe each workspace endpoint (`https://<workspace-host>`) to confirm `Server Temp Key: X25519MLKEM768` and `RSA-3072` / `ECDSA P-384` server certificates (any residual regional/private endpoint still negotiating classical `X25519` or `P-256` remains `TRANSITIONAL` behind Private Link / PSC until rolled over).
  * Cloud storage endpoints backing Unity Catalog External Locations (AWS S3/KMS, GCP GCS/KMS) also support hybrid `X25519MLKEM768` TLS 1.3 (with Azure Storage rolling out on Microsoft's QSP 2029 track).
* **Spark Classic Compute Inter-Node Transit (`PQC-T4`):**
  * **Critical Caveat:** By default on Classic Compute clusters, **executor-to-executor Spark shuffle and RPC traffic inside the customer VPC/VNet is unencrypted** unless explicitly enabled via Spark configuration (`spark.authenticate=true`, `spark.network.crypto.enabled=true`, `spark.ssl.enabled=true`). Serverless Compute encrypts intra-compute links automatically.
* **Three-Layer Customer-Managed Keys (`PQC-K1`):**
  * Databricks supports CMKs across (1) **Managed Services** (notebooks, secrets, SQL queries), (2) **Workspace Storage** (root bucket/DBFS), and (3) **Unity Catalog Storage / Catalog-level CMK** (S3/ADLS/GCS buckets).
  * **AWS KMS** and **GCP Cloud KMS** use symmetric **AES-256** KEKs (`COMPLIANT`). **Azure Databricks CMK** with Azure Key Vault Managed HSM uses **RSA-3072/4096** (or `oct-HSM` where supported by Azure Storage encryption scopes) — track Azure Key Vault Managed Services CMK as `TRANSITIONAL` until Microsoft enables `ML-KEM`/symmetric wrapping across Azure Databricks control-plane CMKs.
* **Delta Sharing & Authentication (`PQC-T5`, `PQC-I1`):**
  * **OIDC Token Federation for Delta Sharing Recipients** (GA) eliminates static bearer-token credential files for external Open Sharing partners.
  * **Databricks OSS JDBC Driver (`com.databricks:databricks-jdbc`)** and **OAuth 2.0 M2M / U2M (`AuthMech=11`)** replace legacy Simba drivers and static Personal Access Tokens (PATs).

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Databricks & Unity Catalog Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Workspace, SQL Warehouse & Storage TLS** | **TLS 1.3 with Databricks native hybrid `X25519MLKEM768`** verified end-to-end (client + workspace API + SQL Warehouses + cloud object storage S3/GCS/ADLS) over Private Link / PSC. | TLS 1.3 enforced with classical `X25519`/`P-384` on legacy client runtimes or residual regional endpoints strictly over **Private Link / PSC** + IP Access Lists while client runtimes upgrade to OpenSSL 3.5+ / WS2025 / JDK 24+. | TLS 1.2 permitted on external storage buckets (ADLS `minimumTlsVersion: TLS1_2`), public workspace ingress on Tier-0/1 without Private Link, or plaintext JDBC links. |
| **PQC-T2** | **Certificate Validation** | Strict TLS verification on all JDBC/ODBC/Python SDK/Databricks Connect/Delta Sharing clients (`AllowSelfSignedCerts=0`). | Same as Compliant (no transitional bypass). | `AllowSelfSignedCerts=1`, `SSLTrustStore` disabled, or Python `verify=False` in notebooks/jobs calling external APIs. |
| **PQC-T3** | **Drivers, SDKs & Connectors** | **Databricks OSS JDBC Driver 2.x/3.x** (on JDK 24+), **Databricks ODBC 2.9+**, `databricks-sdk` / `databricks-sql-connector` (OpenSSL 3.5+), and **Databricks Connect 15.4+/16.x+**. | Current OSS JDBC / ODBC / Python SDK enforcing TLS 1.3 + OAuth2 on JDK 21 / OpenSSL 3.0–3.4 awaiting runtime bump. | Legacy EOL **Simba Spark JDBC/ODBC** drivers, old BI connectors incapable of TLS 1.3/OAuth2, or unsupported DBR < 14.3 LTS. |
| **PQC-T4** | **Spark Inter-Node & Shuffle Transit** | Serverless Compute OR Classic Compute Cluster Policy enforcing `spark.authenticate=true`, `spark.network.crypto.enabled=true` (AES-256), `spark.io.encryption.enabled=true` (AES-256), and `spark.ssl.protocol=TLSv1.3` over Private Link / SCC. | Classic Compute with `spark.network.crypto.enabled=true` (AES-256) + `spark.authenticate=true` inside isolated private VPC/VNet. | Classic Compute with default **unencrypted** Spark RPC/shuffle traffic or unencrypted local NVMe spill disks on Tier-0/1 clusters. |
| **PQC-T5** | **Delta Sharing & External B2B Feeds** | **Databricks-to-Databricks (D2D)** sharing OR **Open Sharing with OIDC Token Federation** over TLS 1.3 hybrid; zero static token files; SFTP feeds migrated off RSA-PGP to Delta Sharing or OpenSSH 9.9+ PQC. | Open Sharing with OIDC Token Federation over TLS 1.3 (classical ECDHE pending cloud frontend PQC). | **Static Delta Sharing bearer tokens** (`TOKEN` auth) with long/infinite expiration, static SAS/S3 presigned URLs shared by email, or RSA-2048 PGP file drops into landing buckets. |
| **PQC-R1** | **Lakehouse, Volume & Spill Storage** | **AES-256** across Managed Services, Workspace Root Storage, Unity Catalog Managed/External Buckets (S3 `SSE-KMS` / GCS CMEK / ADLS AES-256), and Classic Compute worker EBS/Managed Disks. | None — AES-256 is universally available today. | Unencrypted worker spill disks, legacy unencrypted DBFS mounts, or external buckets without enforced SSE-KMS/CMEK. |
| **PQC-R2** | **Hashing & Integrity** | SHA-384/512 (or SHA-256 minimum) for Delta Lake / pipeline checksums, HMACs, and notebook token digests. | SHA-256 where engine defaults cannot be overridden to SHA-384. | `MD5()` or `SHA1()` used for cryptographic integrity/signing or PII pseudonymization without HMAC-SHA256+. |
| **PQC-R3** | **Backups, Delta Time Travel & DR** | Cross-region storage replication (CRR/GRS/Dual-Region) encrypted with AES-256 CMK + WORM/Object Lock/Immutable Blob retention on archive buckets. | AES-256 replicated buckets with Azure Key Vault RSA-4096 CMK + rotation plan. | Unencrypted database exports to external storage or mutable cold archives without retention lock. |
| **PQC-R4** | **Column-Level Encryption & Masking** | Unity Catalog **Column Masks / Row Filters** + `aes_encrypt(..., 'GCM')` with 256-bit DEKs fetched dynamically from cloud KMS/Secrets (no hard-coded keys) for Tier-0 regulated columns. | AES-256 column encryption with RSA-4096 cloud KMS key wrapping queued for symmetric/PQC re-wrap. | Hard-coded encryption keys inside SQL views/notebooks, `aes_encrypt` with 128-bit keys or `ECB` mode, or plaintext Tier-0 secrets in Delta tables. |
| **PQC-K1** | **CMK Envelope Wrapping (3 Layers)** | **AWS KMS / GCP Cloud KMS symmetric AES-256 CMK** across Managed Services, Workspace Storage, AND Unity Catalog External Locations / Catalogs. | **Azure Key Vault Managed HSM** (RSA-4096 for Managed Services/Workspace + `oct-HSM`/RSA-4096 for ADLS) pending symmetric/PQC control-plane support. | Default Databricks/cloud-managed keys without CMK on Tier-0/1 workspaces, or Unity Catalog External Locations pointing to buckets without CMK. |
| **PQC-K2** | **KMS / HSM & Secret Backing** | FIPS 140-3 KMS/HSM for CMKs + Databricks Secret Scopes backed by **Azure Key Vault / AWS Secrets Manager / GCP Secret Manager** (or KMS-encrypted Databricks-backed scopes). | FIPS 140-2/3 KMS with confirmed PQC roadmap. | Plaintext credentials in notebooks, cluster env vars, init scripts, or legacy DBFS mount configs. |
| **PQC-K3** | **Key Rotation & Re-Wrap** | Automated annual ($\le$ 90d Tier-0) KMS KEK rotation (envelope re-wrap; zero Delta/Parquet rewrite) + verified restore/read tests across Unity Catalog. | Semi-automated annual CMK rotation runbook with tested read/restore validation. | Disabled KMS auto-rotation, unmonitored CMK deletion risk, or unrotated static secrets. |
| **PQC-K4** | **BYOK / Key Import & Credential Scoping** | BYOK keys imported via `ML-KEM`/AES-KWP/HSM ceremony; Unity Catalog **Storage Credentials** scoped via IAM Role / Managed Identity / GCP Service Account (zero static access keys). | RSA-4096 OAEP-SHA256 BYOK import ceremony; scoped Storage Credentials. | Legacy `fs.s3a.access.key` / Azure Storage Account keys / GCP JSON key files stored in Spark conf or DBFS mounts. |
| **PQC-I1** | **Workspace & SQL Authentication** | SSO (Entra ID / Okta SAML/OIDC) for users + **OAuth 2.0 M2M Service Principals / Workload Identity Federation** (`AuthMech=11`); Personal Access Tokens (PATs) disabled or strictly $\le$ 24h TTL. | OAuth 2.0 M2M Service Principals for automated pipelines; short-lived PATs ($\le$ 30d) temporarily allowed for legacy BI tools during migration. | **Non-expiring / long-lived PATs (> 90d)**, shared user tokens in CI/CD, or static cloud IAM keys inside notebooks. |
| **PQC-I2** | **PKI & Internal Cluster Certs** | Databricks server certs verified at **`RSA-3072` / `ECDSA P-384`** (tracking `ML-DSA`); automated ephemeral cluster JKS/PKCS#12 cert generation per cluster launch via Vault PKI / cloud PCA for `spark.ssl.*` (`ECDSA P-384` ready for `ML-DSA`). | Automated per-cluster short-lived `ECDSA P-384` / `RSA-3072` certs via init script backed by Secrets/Vault (flag any remaining `P-256` / `RSA-2048` server certs for tracking). | Static multi-year JKS keystore stored in DBFS/S3 and shared across all clusters, or SHA-1 / RSA-1024 / unmonitored legacy certs. |
| **PQC-I3** | **Libraries, Containers & Init Scripts** | Unity Catalog **Volumes-stored init scripts** (replacing deprecated DBFS init scripts), signed Databricks Container Services (DCS) images, and verified Maven/PyPI mirrors. | Checksum-pinned libraries and UC Volume init scripts. | Unsigned third-party JARs downloaded over HTTP/unverified mirrors or deprecated DBFS global init scripts. |
| **PQC-I4** | **System Tables & Audit Logs** | `system.access.audit` + Cloud Audit Log Delivery to immutable WORM bucket (S3 Object Lock / GCS Bucket Lock / Azure Immutable Blob) with SHA-256/384 digests. | `system.access.audit` enabled + SIEM ingestion with immutable retention. | Audit log delivery disabled or mutable audit buckets without retention lock. |
| **PQC-A1** | **Policy-as-Code & Automated CBOM** | Cluster Policies, Workspace CMKs, External Locations, and Token Policies managed via **Databricks Asset Bundles (DABs) / Terraform**; automated CBOM script. | Partial Terraform coverage; quarterly CBOM audit via `system.*` tables. | Ad-hoc manual cluster configs, hard-coded Spark cipher strings, or custom crypto UDFs. |
| **PQC-A2** | **Table Schema Sizing for PQC Artifacts** | Delta tables storing certificates, keys, or signatures use `STRING` / `BINARY` (unbounded in Delta/Parquet; no restrictive `CHECK` length constraints < 16 KB). | Audited prior to `ML-DSA`/`SLH-DSA` metadata ingestion. | `CHECK (LENGTH(cert_pem) <= 4096)` constraints or downstream BI/JDBC `MaxStringSize` truncation caps < 32 KB. |
| **PQC-A3** | **Runtime & Vendor Governance** | All clusters on supported **DBR LTS** (15.4 LTS / 16.4 LTS+); Databricks PQC roadmap tracked for Control Plane hybrid `ML-KEM` & `ML-DSA`. | Quarterly upgrade schedule retiring aging DBR runtimes before EOL. | Running EOL Databricks Runtime (DBR < 13.3 LTS) or legacy Hive Metastore instead of Unity Catalog. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Databricks CLI (v0.200+) Discovery Commands

```bash
# Authenticate using OAuth U2M/M2M (avoid static PATs)
databricks auth login --host "https://<your-workspace-host>"

# 1. Inventory Unity Catalog Catalogs, External Locations, and Storage Credentials
#    (Audit every external URL to cross-check underlying S3/ADLS/GCS KMS CMK & TLS 1.3 enforcement!)
databricks catalogs list --output json \
  | jq -r '.[] | [.name, .catalog_type, .storage_root // "MANAGED_DEFAULT", .owner] | @tsv'

databricks external-locations list --output json \
  | jq -r '.[] | [.name, .url, .credential_name, .read_only, .owner] | @tsv'

databricks storage-credentials list --output json \
  | jq -r '.[] | [.name, (.aws_iam_role.role_arn // .azure_managed_identity.access_connector_id // .databricks_gcp_service_account.email // "LEGACY_KEY"), .owner] | @tsv'

# 2. Audit Delta Sharing Shares & Recipients (FLAG authentication_type == "TOKEN"!)
databricks shares list --output json | jq -r '.[] | [.name, .owner] | @tsv'
databricks recipients list --output json \
  | jq -r '.[] | [.name, .authentication_type, (.tokens[0].expiration_time // "N/A"), .ip_access_list.allowed_ip_addresses // [] | tostring] | @tsv'

# 3. Audit Classic Compute Clusters for Spark Inter-Node Encryption & EOL DBR Versions
databricks clusters list --output json \
  | jq -r '.[] | [.cluster_id, .cluster_name, .spark_version,
                  (.spark_conf["spark.authenticate"] // "UNSET"),
                  (.spark_conf["spark.network.crypto.enabled"] // "UNSET"),
                  (.spark_conf["spark.io.encryption.enabled"] // "UNSET"),
                  (.spark_conf["spark.ssl.enabled"] // "UNSET")] | @tsv'

# 4. Audit Databricks SQL Warehouses (Serverless vs Pro/Classic & TLS/Channel)
databricks warehouses list --output json \
  | jq -r '.[] | [.id, .name, .warehouse_type, .enable_serverless_compute, .channel.name] | @tsv'

# 5. Audit Personal Access Tokens (FLAG non-expiring or > 90-day PATs!)
databricks token-management list --output json \
  | jq -r '.token_infos[] | [.token_id, .created_by_username, .creation_time, .expiry_time, .comment] | @tsv'

# 6. Audit Secret Scopes (verify Key Vault / external secret backing vs Databricks-backed)
databricks secrets list-scopes --output json \
  | jq -r '.scopes[] | [.name, .backend_type] | @tsv'

# 7. Audit Workspace Security & IP Access Lists
databricks ip-access-lists list --output json
databricks workspace-conf get-status enableTokensConfig,enableIpAccessLists,enforceUserIsolation
```

### 3.2 Unity Catalog System Tables SQL Audit (Drivers, Auth Types & Legacy Access)

Run in a Databricks SQL Warehouse against `system.access.audit` and `system.information_schema`:

```sql
-- 1. Identify JDBC/ODBC/API user agents, legacy Simba drivers, and PAT vs OAuth usage (last 30 days)
SELECT
  action_name,
  user_agent,
  CASE
    WHEN request_params['authType'] IS NOT NULL THEN request_params['authType']
    WHEN user_agent LIKE '%Simba%' THEN 'LEGACY_SIMBA_DRIVER'
    ELSE 'CHECK_USER_AGENT'
  END AS auth_or_driver_signal,
  COUNT(*) AS event_count,
  COUNT(DISTINCT user_identity.email) AS distinct_principals
FROM system.access.audit
WHERE event_date >= CURRENT_DATE() - INTERVAL 30 DAYS
  AND service_name IN ('databrickssql', 'accounts', 'unityCatalog', 'deltaSharing')
GROUP BY 1, 2, 3
ORDER BY event_count DESC
LIMIT 100;

-- 2. Detect Legacy Hive Metastore (hive_metastore) usage & External Tables bypassing Unity Catalog CMKs
SELECT table_catalog, table_schema, table_name, table_type, storage_path
FROM system.information_schema.tables
WHERE table_type = 'EXTERNAL'
ORDER BY table_catalog, storage_path;

-- 3. Detect Delta Sharing token downloads or static-token accesses
SELECT event_time, user_identity.email, action_name, request_params
FROM system.access.audit
WHERE service_name = 'deltaSharing'
  AND event_date >= CURRENT_DATE() - INTERVAL 30 DAYS
  AND action_name IN ('createRecipient', 'rotateRecipientToken', 'getActivationUrlInfo')
ORDER BY event_time DESC;
```

### 3.3 Live Workspace Endpoint TLS 1.3 & Hybrid PQC Probe

```bash
WORKSPACE_HOST="<adb-1234567890123456.12.azuredatabricks.net>" # or <org>.cloud.databricks.com / <id>.gcp.databricks.com

# Probe TLS 1.3, Hybrid X25519MLKEM768 negotiation AND RSA-3072 / ECDSA P-384 server cert key strength (OpenSSL 3.5+ client)
openssl s_client -connect "${WORKSPACE_HOST}:443" \
  -servername "$WORKSPACE_HOST" \
  -tls1_3 \
  -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Server public key|Peer signature|Verify return code"

# Inspect full leaf server certificate key size (expect >= 3072-bit RSA or P-384 ECDSA; flag P-256 / RSA-2048)
openssl s_client -connect "${WORKSPACE_HOST}:443" -servername "$WORKSPACE_HOST" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -text | grep -E "Subject:|Issuer:|Not After|Public-Key:|ASN1 OID:|Signature Algorithm:"

# Also probe each Unity Catalog External Location cloud storage endpoint (S3 / GCS / ADLS)
# Example for ADLS Gen2:
openssl s_client -connect "<storageacct>.dfs.core.windows.net:443" \
  -servername "<storageacct>.dfs.core.windows.net" \
  -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E "Protocol|Cipher|Server Temp Key"
```

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Finding | Control Violated | Remediation Action | Target Compliance State |
| :--- | :--- | :--- | :--- |
| Workspace missing Managed Services CMK or Workspace Storage CMK | `PQC-K1` | Attach symmetric AES-256 KMS CMK (AWS/GCP) or Azure Key Vault Managed HSM CMK via Account Console / Terraform. | `COMPLIANT` (AWS/GCP) or `TRANSITIONAL` (Azure) |
| Unity Catalog External Location points to S3/ADLS/GCS bucket without CMK or allowing TLS 1.2 | `PQC-K1`, `PQC-T1`, `PQC-R1` | Enable bucket-level KMS CMK + TLS 1.3 bucket policy AND update the Unity Catalog Storage Credential IAM/MI/SA role with `kms:Decrypt`/`kms:GenerateDataKey*` permissions (see blast radius below!). | `COMPLIANT` |
| Classic Compute clusters missing `spark.network.crypto.enabled` / `spark.authenticate` | `PQC-T4` | Enforce mandatory Spark encryption parameters via **Databricks Cluster Policies** (or migrate workloads to **Serverless Compute**). | `COMPLIANT` |
| Delta Sharing Recipients using `authentication_type: TOKEN` | `PQC-T5`, `PQC-I1` | Migrate Databricks partners to **D2D Sharing** and external partners to **Open Sharing with OIDC Token Federation**; revoke static tokens. | `COMPLIANT` |
| Long-lived PATs (`expiry_time` > 90d or unlimited) and legacy Simba drivers in `system.access.audit` | `PQC-I1`, `PQC-T3` | Enforce workspace max PAT lifetime ($\le$ 24h) or disable PATs; migrate BI tools & ETL jobs to **Databricks OSS JDBC Driver** + **OAuth 2.0 M2M (`AuthMech=11`)**. | `COMPLIANT` |
| Legacy DBFS mounts (`/mnt/...`) with static cloud access keys | `PQC-K4`, `PQC-R1` | Migrate all `/mnt/...` mounts to Unity Catalog **External Locations** and **Volumes** backed by IAM Role / Managed Identity / GCP SA. | `COMPLIANT` |

### Blast Radius & Cross-Cloud Alignment Risks

1. **Unity Catalog External Location IAM ↔ KMS CMK Coupling (High Outage Risk!):**
   * Turning on S3 `SSE-KMS` CMK, GCS CMEK, or Azure Key Vault CMK on an existing Unity Catalog External Location bucket **without first granting KMS decrypt/encrypt permissions to the Unity Catalog Storage Credential's IAM Role / Azure Access Connector Managed Identity / GCP Service Account** immediately breaks every SQL Warehouse, notebook, and DLT pipeline reading that catalog (`AccessDeniedException` / `KMS.AccessDeniedException`)!
   * **Mitigation:** Always update the **KMS Key Policy / IAM binding first**, test with a canary External Location table write/read, and *then* enforce the bucket default encryption + TLS 1.3 policy.
2. **Classic Compute `spark.network.crypto.enabled` + `spark.io.encryption.enabled` Overhead:**
   * Enabling AES-256 RPC and local shuffle spill encryption on Classic Compute adds ~3–8% CPU overhead on heavy shuffle-bound ETL jobs (zero overhead on CPU-light SQL/Photon workloads because AES-NI accelerates AES-256). Prefer migrating eligible workloads to **Serverless Compute** or **Photon-enabled** clusters where encryption is already optimized.
3. **Private Link / NCC & Serverless Storage Access:**
   * Blocking public access on ADLS Gen2 / S3 / GCS buckets (required for `PQC-T1` `TRANSITIONAL`/`COMPLIANT` isolation) will break Serverless SQL Warehouses and Serverless Jobs unless you first attach a **Network Connectivity Configuration (NCC)** Private Endpoint rule from the Databricks Account Console and approve the private endpoint on the storage account.
4. **Simba → Databricks OSS JDBC Driver & OAuth2 Migration:**
   * Legacy BI reports (Power BI, Tableau, MicroStrategy, Informatica) using Simba JDBC/ODBC URLs (`AuthMech=3;UID=token;PWD=dapi...`) require driver upgrades and connection string updates (`AuthMech=11` OAuth M2M/U2M). Coordinate BI team testing before setting `maxTokenLifetimeDays` or disabling PATs.
5. **Hybrid `X25519MLKEM768` ClientHello MTU Fragmentation & Corporate Proxies:**
   * Now that Databricks serves `X25519MLKEM768` on its TLS frontends, modern browsers and upgraded SDKs/drivers (OpenSSL 3.5+, WS2025, JDK 24+) send a ~1.5–1.6 KB `ClientHello` spanning two TCP segments. Legacy corporate SSL-inspecting proxies, firewalls, or DPI middleboxes between on-prem BI servers and Databricks may silently drop fragmented `ClientHello` packets or downgrade certificates to legacy `P-256` during MITM inspection. Validate end-to-end through every egress proxy in Wave 0!

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Key Deliverables | Gate Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Non-prod Workspace & Sandbox Unity Catalog | Tier 2 | Test 3-layer CMK, UC Storage Credential KMS permissions, Cluster Policy Spark encryption, OSS JDBC + OAuth2 M2M, Delta Sharing OIDC, and Private Link/NCC. | End-to-end ETL + BI query + Delta Sharing read pass with zero KMS/TLS errors. |
| **Wave 1: Standard Analytics** | Internal reporting & staging workspaces | Tier 2 | Roll out Cluster Policies (`spark.network.crypto.enabled=true`), retire `/mnt/` DBFS mounts to UC Volumes/External Locations, upgrade DBR to 15.4/16.4 LTS+. | 0 legacy DBFS mounts; 100% clusters bound to hardened policy or Serverless. |
| **Wave 2: High Prod (Enterprise BI/ML)** | Enterprise Lakehouse workspaces (CRM, ERP, ML) | Tier 1 | Enable Managed Services + Workspace Storage + UC Catalog CMKs; migrate BI tools to OSS JDBC + OAuth2; cap PAT TTL; migrate Delta Sharing recipients to D2D / OIDC. | 0 active Simba drivers or static Delta Sharing tokens in `system.access.audit` for 14 days. |
| **Wave 3: Critical Prod (PII/PHI/Finance)** | Regulated Tier-0 Lakehouse & AI estates | Tier 0 | Full Front-End & Back-End Private Link/PSC + Serverless NCC + 3-layer AES-256 KMS CMK + 90-day rotation + WORM audit buckets + UC Column Masks/AES-256 CLE + PATs disabled. | Automated CBOM & `system.access.audit` sign-off; DR cross-region read verified with rotated CMK. |

### Maintenance Windows & Rollback Strategy

* **Cluster Policy & Spark Encryption Rollout:** Zero downtime for running clusters; applies on next cluster restart/job run. Rollback: revert Cluster Policy JSON revision in GitOps/Terraform.
* **CMK Enablement on Existing Workspaces:** Adding Managed Services CMK takes effect immediately for new/re-saved notebooks and secrets; adding Workspace Storage CMK or rotating keys requires a brief coordination window (~15 min) and is **forward-only** (never revoke or schedule deletion on an active KMS CMK—always keep prior key versions enabled in KMS for rollback/decryption of historical Delta time-travel files).
* **PAT Disablement / OAuth Cutover:** Reduce `maxTokenLifetimeDays` incrementally (90d → 30d → 1d → disabled) rather than flipping off overnight; fast rollback via `databricks workspace-conf set-status '{"enableTokensConfig":"true"}'`.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Enforce Spark Inter-Node & Shuffle Encryption via Cluster Policy (`PQC-T4`, `PQC-R1`)

Apply a mandatory Databricks Cluster Policy (`pqc-hardened-classic-compute.json`) via CLI so no Classic Compute cluster can launch without AES-256 RPC and local disk spill encryption:

```bash
databricks cluster-policies create --json '{
  "name": "PQC-Hardened-Classic-Compute",
  "definition": "{\"spark_conf.spark.authenticate\":{\"type\":\"fixed\",\"value\":\"true\"},\"spark_conf.spark.network.crypto.enabled\":{\"type\":\"fixed\",\"value\":\"true\"},\"spark_conf.spark.network.crypto.keyLength\":{\"type\":\"fixed\",\"value\":\"256\"},\"spark_conf.spark.io.encryption.enabled\":{\"type\":\"fixed\",\"value\":\"true\"},\"spark_conf.spark.io.encryption.keySizeBits\":{\"type\":\"fixed\",\"value\":\"256\"},\"spark_conf.spark.ssl.enabled\":{\"type\":\"fixed\",\"value\":\"true\"},\"spark_conf.spark.ssl.protocol\":{\"type\":\"fixed\",\"value\":\"TLSv1.3\"},\"spark_version\":{\"type\":\"regex\",\"pattern\":\"^(15\\\\.4|16\\\\.[0-9]+).*\"}}"
}'
```

### Task 2: Align Unity Catalog Storage Credentials & External Locations with Cloud KMS CMK (`PQC-K1`, `PQC-K4`, `PQC-R1`)

**Step A (AWS Example — Grant KMS CMK permissions to the Unity Catalog Storage Credential IAM Role BEFORE enforcing bucket CMK):**
```json
{
  "Sid": "AllowUnityCatalogStorageCredentialKMS",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::123456789012:role/uc-prod-storage-credential-role" },
  "Action": [
    "kms:Decrypt",
    "kms:Encrypt",
    "kms:ReEncrypt*",
    "kms:GenerateDataKey*",
    "kms:DescribeKey"
  ],
  "Resource": "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab"
}
```
*(For GCP, grant `roles/cloudkms.cryptoKeyEncrypterDecrypter` to the Unity Catalog GCP Service Account on the symmetric Cloud KMS key; for Azure, grant `Key Vault Crypto Service Encryption User` to the Storage Account Managed Identity + `Storage Blob Data Contributor` to the Azure Databricks Access Connector.)*

**Step B (Enable Catalog-Level Encryption / Bind External Location in Unity Catalog):**
```bash
# Verify External Location validation passes with KMS CMK enforced on the bucket
databricks external-locations validate \
  --name prod_finance_ext_loc \
  --url s3://corp-prod-finance-lakehouse/ \
  --credential-name prod_finance_iam_cred
```

### Task 3: Migrate Delta Sharing Recipients to OIDC Token Federation & Eliminate Static Tokens (`PQC-T5`, `PQC-I1`)

```bash
# 1. Create an OIDC-federated Open Sharing Recipient (zero static bearer tokens!)
databricks recipients create \
  --name partner_analytics_oidc \
  --authentication-type OIDC_OAUTH \
  --comment "PQC-compliant OIDC federated recipient (Entra ID M2M)"

# 2. Attach the external OIDC Federation Policy to the recipient (Account / Workspace API)
databricks api post /api/2.1/unity-catalog/recipients/partner_analytics_oidc/federation-policies --json '{
  "name": "partner-entra-m2m-policy",
  "oidc_policy": {
    "issuer": "https://login.microsoftonline.com/<partner-tenant-id>/v2.0",
    "audiences": ["api://databricks-delta-sharing-partner"],
    "subject": "<partner-service-principal-object-id>"
  }
}'

# 3. Grant SELECT on share and retire legacy static TOKEN recipient once partner validates OIDC
databricks grants update SHARE prod_partner_share \
  --json '{"changes":[{"principal":"partner_analytics_oidc","add":["SELECT"]}]}'
```

### Task 4: Restrict Personal Access Tokens & Back Secrets with Cloud Secret Manager (`PQC-I1`, `PQC-K2`)

```bash
# 1. Cap workspace PAT maximum lifetime to 24 hours (86400s) during transition, then disable PATs entirely
databricks workspace-conf set-status --json '{
  "maxTokenLifetimeDays": "1",
  "enableTokensConfig": "true"
}'
# Final Tier-0 target state (OAuth 2.0 M2M/U2M only):
# databricks workspace-conf set-status --json '{"enableTokensConfig": "false"}'

# 2. Create an Azure Key Vault-backed Secret Scope (eliminates storing secrets inside Databricks)
databricks secrets create-scope \
  --scope prod-akv-secrets \
  --scope-backend-type AZURE_KEYVAULT \
  --resource-id "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/<kv-name>" \
  --dns-name "https://<kv-name>.vault.azure.net/"
```

### Task 5: Upgrade Clients to Databricks OSS JDBC Driver + OAuth 2.0 M2M (`PQC-T2`, `PQC-T3`, `PQC-I1`)

```properties
# Databricks OSS JDBC Driver (com.databricks:databricks-jdbc:2.7+ / 3.x on JDK 24+)
# AuthMech=11 (OAuth 2.0), OAuth2Flow=1 (Machine-to-Machine Service Principal), strict TLS 1.3
jdbc:databricks://<workspace-host>:443/default;\
transportMode=http;ssl=1;httpPath=/sql/1.0/warehouses/<warehouse-id>;\
AuthMech=11;Auth_Flow=1;\
OAuth2ClientId=<service-principal-client-id>;\
OAuth2Secret=<vault-injected-oauth-secret>;\
AllowSelfSignedCerts=0;UseSystemProxy=0
```

### Task 6: Post-Change Verification Suite

```bash
# 1. Confirm Workspace & SQL Warehouse endpoint negotiates TLS 1.3 (and check hybrid X25519MLKEM768)
openssl s_client -connect "${WORKSPACE_HOST}:443" \
  -servername "$WORKSPACE_HOST" \
  -tls1_3 -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"

# 2. Verify zero Delta Sharing recipients still use static TOKEN authentication
databricks recipients list --output json \
  | jq '[.[] | select(.authentication_type == "TOKEN")] | length'
# Expected: 0

# 3. Verify all running Classic Compute clusters enforce AES-256 Spark crypto
databricks clusters list --output json \
  | jq -r '.[] | select(.state=="RUNNING") | [.cluster_name, .spark_conf["spark.network.crypto.enabled"], .spark_conf["spark.io.encryption.enabled"]] | @tsv'
```

```sql
-- 4. Verify zero legacy Simba drivers or unapproved PAT logins in the last 7 days
SELECT user_agent, COUNT(*) AS calls
FROM system.access.audit
WHERE event_date >= CURRENT_DATE() - INTERVAL 7 DAYS
  AND (user_agent LIKE '%Simba%' OR action_name = 'tokenLogin')
GROUP BY 1;
-- Expected: 0 rows
```

---

## 7. Database User & Application Team FAQ

**Q1: Do we need to rewrite petabytes of Delta Lake Parquet files in S3/ADLS/GCS to become PQC-compliant?**  
No. Cloud object storage already encrypts Delta/Parquet files at rest using **AES-256**, which is quantum-resilient under `STD-DATA-PQC-001`. Enabling or rotating a Cloud KMS CMK re-wraps encryption keys at the KMS envelope layer without rewriting historical Parquet objects.

**Q2: What is the single most common cause of outages when hardening Databricks for PQC?**  
Enabling a KMS Customer-Managed Key on an S3/GCS/ADLS bucket backing a Unity Catalog **External Location** without first adding KMS `Decrypt`/`GenerateDataKey` permissions to the Unity Catalog **Storage Credential** (IAM Role / Managed Identity / GCP Service Account). Always grant KMS permissions first and validate with `databricks external-locations validate`.

**Q3: Why did our Classic Compute cluster fail compliance if Databricks uses TLS everywhere?**  
Databricks encrypts Control-to-Data plane traffic by default, but on **Classic Compute** clusters, **worker-to-worker Spark RPC and shuffle traffic is unencrypted by default**. Either migrate the workload to **Serverless Compute** or attach the `PQC-Hardened-Classic-Compute` Cluster Policy (`spark.authenticate=true`, `spark.network.crypto.enabled=true`, `spark.io.encryption.enabled=true`).

**Q4: How do our BI tools (Power BI, Tableau, Looker) connect once Personal Access Tokens (PATs) are disabled?**  
Use **OAuth 2.0 Federation**: Tableau, Power BI, and Looker natively support OAuth 2.0 (Entra ID / Okta / Databricks OAuth U2M & M2M) via the modern **Databricks OSS JDBC/ODBC connectors** (`AuthMech=11`). Static `dapi...` PAT tokens violate `PQC-I1` and must be retired.

**Q5: How do external partners consume our Delta Sharing tables without static bearer token files?**  
If the partner uses Databricks, switch to **Databricks-to-Databricks (D2D) Sharing** (zero credentials managed manually). If the partner uses non-Databricks tools (Python/Spark/Power BI/Snowflake), configure **Delta Sharing OIDC Token Federation** so their workloads exchange short-lived tokens from Entra ID/Okta/AWS/GCP directly with Databricks.

**Q6: Does enabling `spark.network.crypto.enabled=true` and `spark.io.encryption.enabled=true` slow down our ETL pipelines?**  
Expect only **3–8% CPU overhead** on shuffle-heavy Classic Compute jobs due to hardware AES-NI acceleration, and near-zero impact on SQL/Photon workloads. For new pipelines, prefer **Serverless Jobs & Serverless SQL Warehouses**, which handle inter-node encryption transparently with zero tuning.

**Q7: Our notebooks currently use `aes_encrypt(col, 'my-secret-key')` for PII columns. Is that PQC-compliant?**  
Only if you fix two things: (1) never hard-code the key string—fetch a 256-bit key dynamically from a **KMS/Key Vault-backed Secret Scope** (`dbutils.secrets.get(...)`), and (2) explicitly specify `'GCM'` mode with a 32-byte (256-bit) key (`aes_encrypt(col, key_32_bytes, 'GCM')`)—never `ECB` or 128-bit keys (`PQC-R4`, `PQC-A1`).

**Q8: Why does Azure Databricks show `TRANSITIONAL` on `PQC-K1` while AWS/GCP Databricks show `COMPLIANT`?**  
AWS KMS and GCP Cloud KMS wrap Databricks Managed Services and storage DEKs with **symmetric AES-256 KEKs** (`COMPLIANT`). Azure Key Vault CMKs for Databricks Managed Services currently rely on asymmetric **RSA-3072/4096** keys inside Key Vault Premium/Managed HSM, which qualifies as an approved **`TRANSITIONAL`** bridge state under `STD-DATA-PQC-001` until Microsoft enables native symmetric/`ML-KEM` control-plane wrapping.

**Q9: Databricks announced hybrid `X25519MLKEM768` TLS and `RSA-3072` / `ECDSA P-384` certificates in December 2026 — are our connections automatically quantum-safe now?**  
Only if **both sides** support `X25519MLKEM768`! Modern browsers (Chrome, Edge, Firefox, Safari) already negotiate `X25519MLKEM768` automatically when users open the Databricks Web UI. However, **automated pipelines, JDBC/ODBC BI gateways, and Python/Spark clients** will silently fall back to classical `X25519` unless their underlying OS/runtime (OpenSSL 3.5+, Windows Server 2025 Schannel, or JDK 24+) and Databricks drivers are upgraded. Also check whether corporate SSL-inspection proxies terminate TLS using older `P-256` certs or strip hybrid PQC groups.

---

## See Also
* [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)
* [SOP: Snowflake](snowflake.md)
* [SOP: Azure Storage (Blob Storage & ADLS Gen2)](../azure/storage.md)
* [SOP: GCP Cloud Storage (GCS Buckets)](../gcp/cloud-storage.md)
* [SOP: Microsoft Fabric & Azure Synapse Analytics](../azure/fabric-synapse.md)
* [SOP: GCP BigQuery & BigLake](../gcp/bigquery.md)
* [SOP: Oracle Database (On-Prem, Exadata, OCI, @Azure, @GCP)](oracle-database.md)
* [SOP: MongoDB Atlas (and MongoDB Enterprise)](mongodb-atlas.md)
