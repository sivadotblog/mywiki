---
type: Runbook
title: "SOP: Azure Database for MySQL (Flexible Server) — Post-Quantum Cryptography (PQC) Migration"
description: "All Azure Database for MySQL – Flexible Server instances (MySQL 8.0 and 8.4 LTS across Burstable, General Purpose, and Business Critical tiers). *(Note: Azure Database for MySQL – Single Server and MySQL 5.7 are."
tags: [pqc, security, cryptography, sop, azure, mysql, flexible-server, tls-1.3, key-vault, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Azure Database for MySQL (Flexible Server) — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-AZ-MYSQL-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Azure Database for MySQL – Flexible Server instances (MySQL 8.0 and 8.4 LTS across Burstable, General Purpose, and Business Critical tiers). *(Note: Azure Database for MySQL – Single Server and MySQL 5.7 are retired; any remaining instances are automatically `NON-COMPLIANT` and must migrate to Flexible Server MySQL 8.4 LTS immediately.)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Azure Database for MySQL Flexible Server runs managed MySQL 8.0 / 8.4 engines on Azure Linux compute with OpenSSL TLS termination, Azure Storage AES-256 disk/backup encryption, and Azure Key Vault / Managed HSM integration.

### Shared Responsibility Matrix (PQC Scope)

| Layer | Cryptographic Mechanism | Microsoft (Azure) Owns | Customer (Data Platform Team) Owns |
| :--- | :--- | :--- | :--- |
| **Client-to-Server Transit** | TLS 1.3 (`require_secure_transport=ON`, `tls_version=TLSV1.3`) | Server-side TLS listener (OpenSSL / SymCrypt-OpenSSL), DigiCert/Microsoft Root CA leaf cert rotation, future QSP hybrid `X25519MLKEM768` enablement | Enforcing `require_secure_transport=ON` and `tls_version=TLSV1.3`, Private Access / Private Endpoint, upgrading MySQL connectors, enforcing `VERIFY_IDENTITY` |
| **East-West & Replication** | Zone-redundant HA sync, Read Replicas, Data-in Replication | Managed HA and managed read-replica encrypted transport inside Azure fabric | Securing external Data-in / binlog replication (`SOURCE_SSL=1`, `SOURCE_TLS_VERSION='TLSv1.3'`, `SOURCE_SSL_VERIFY_SERVER_CERT=1`) |
| **Data at Rest & Backups** | AES-256 storage, binlogs, temp files, automated backups | Underlying Azure Storage AES-256 encryption (FIPS 140-2/3) & double encryption | Configuring CMK (`RSA-HSM` 4096-bit in Key Vault Premium / Managed HSM) + UAMI + auto-rotation; encrypting `mysqldump`/`mydumper` exports |
| **Authentication & Identity** | Microsoft Entra ID (`aad_auth_only`) & `caching_sha2_password` | Entra ID token signing and QSP migration to `ML-DSA` | Eliminating SHA-1 `mysql_native_password` accounts, enforcing `caching_sha2_password` and Entra ID Managed Identity auth |
| **Column / App Encryption** | Client-side AEAD AES-256-GCM | N/A | Encrypting Tier-0 multi-decade fields in the application tier; banning legacy `AES_ENCRYPT()` using default **AES-128-ECB** (`block_encryption_mode`)! |

### December 2026 Microsoft PQC Readiness Snapshot
- **Microsoft Quantum Safe Program (QSP 2029):** Microsoft accelerated QSP completion to **2029** under its Secure Future Initiative (SFI), with **SymCrypt** (and SymCrypt-OpenSSL) implementing NIST `ML-KEM` (FIPS 203) and `ML-DSA` (FIPS 204) and progressive hybrid `X25519MLKEM768` TLS 1.3 deployment across Azure infrastructure.
- **MySQL Flexible Server TLS 1.3:** **Natively enforceable today** on MySQL 8.0 and 8.4 via `tls_version=TLSV1.3` (note: `tls_version` is a **static** server parameter requiring a server restart). Because Azure MySQL Flexible Server's managed gateway has not yet enabled hybrid `ML-KEM` key exchange globally, enforcing `TLSV1.3` + Private Access/Private Endpoint achieves approved **`TRANSITIONAL`** status for `PQC-T1`.
- **Key Vault CMK Reality (`RSA-HSM` vs. `oct-HSM`):** Azure Database for MySQL Flexible Server supports **`RSA` and `RSA-HSM` (2048, 3072, or 4096-bit)** keys in Azure Key Vault / Managed HSM (`oct-HSM` symmetric AES-256 keys are **not** supported for MySQL Flexible Server CMK). Unlike PostgreSQL Flexible Server, MySQL Flexible Server allows enabling or updating CMK on an existing server via `az mysql flexible-server update --identity --key`. Configuring `RSA-HSM` 4096-bit with versionless auto-rotation achieves approved **`TRANSITIONAL`** status for `PQC-K1`.
- **MySQL Built-in Crypto Trap:** MySQL's default `block_encryption_mode` is **`aes-128-ecb`** (both AES-128 and ECB mode are strictly `NON-COMPLIANT` under `PQC-R1` and `PQC-R4`!). Any SQL-level encryption must be migrated to client-side AES-256-GCM or at minimum `aes-256-cbc` with proper IVs and HMAC.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | `require_secure_transport=ON`, `tls_version=TLSV1.3`, **AND** hybrid `X25519MLKEM768` negotiated (post-QSP Azure rollout). | `require_secure_transport=ON` + `tls_version=TLSV1.3` + Private Access (VNet) or Private Endpoint (`publicNetworkAccess=Disabled`) + QSP roadmap tracked. | `require_secure_transport=OFF`, `tls_version` includes `TLSV1.2`, or public internet exposure over TLS 1.2. |
| **PQC-T2** | **Certificate Validation** | All clients enforce `ssl-mode=VERIFY_IDENTITY` (`sslMode=VERIFY_IDENTITY` in Connector/J; `SslMode=VerifyFull` in .NET) with trusted DigiCert G2 / Microsoft RSA Root CA 2017 bundle. | Same as Compliant (no transitional exception). | `ssl-mode=DISABLED`, `PREFERRED`, `REQUIRED`, or `VERIFY_CA` (skips hostname check), or JDBC `useSSL=false`. |
| **PQC-T3** | **Client Drivers & SDKs** | MySQL Connector/J 9.x (JDK 24+), `MySqlConnector` / Connector/NET 9.x (.NET 9+ / WS2025), `libmysqlclient` / OpenSSL 3.5+ negotiating hybrid `ML-KEM`. | MySQL Connector/J 8.4+/9.x (JDK 21+), `MySqlConnector` 2.3+ (.NET 8+), PyMySQL/mysqlclient on OpenSSL 3.x negotiating TLS 1.3 + `VERIFY_IDENTITY`. | Legacy `mysql-connector-java` 5.1/8.0.x < 8.0.28, old PHP `mysqlnd` on OpenSSL 1.1.1, legacy ODBC 5.x/8.0.x lacking TLS 1.3 or `caching_sha2_password`. |
| **PQC-T4** | **East-West & Replication** | Managed HA/Read Replicas + Data-in binlog replication over hybrid PQC TLS 1.3 on private VNet/Private Link. | Managed HA/Read Replicas + Data-in replication configured with `TLSv1.3` + `SOURCE_SSL_VERIFY_SERVER_CERT=1` over private VNet/Private Link. | Plaintext or TLS 1.2 Data-in replication or cross-region binlog streaming over public endpoints. |
| **PQC-T5** | **External B2B Feeds** | SFTP (`mlkem768x25519-sha256`) or direct cloud-to-cloud TLS 1.3 ingestion; zero legacy RSA PGP files. | Modern ECDH SFTP / ADF TLS 1.3 staging with short retention and PGP retirement plan. | RSA-2048 PGP file drops or TLS 1.2 FTPS feeds feeding MySQL `LOAD DATA`. |
| **PQC-R1** | **Storage & Cipher** | Azure Storage AES-256 across data, InnoDB redo/undo, binlogs, and backups; zero `aes-128-ecb` in `block_encryption_mode`. | None — AES-256 storage is native; `block_encryption_mode` must be remediated immediately if used. | Unencrypted exports, or active usage of `AES_ENCRYPT()` under default `aes-128-ecb`. |
| **PQC-R2** | **Hashing & Passwords** | Entra ID passwordless auth (`aad_auth_only=ON`) or `caching_sha2_password` (SHA-256) exclusively; zero `mysql_native_password` (SHA-1) users; SHA-384/512 app hashes. | `caching_sha2_password` for remaining service/break-glass accounts while transitioning to Entra ID. | Any active user with `plugin='mysql_native_password'` (SHA-1), `sha256_password` legacy fallback, or SQL `MD5()`/`SHA1()` used for security digests. |
| **PQC-R3** | **Backups & Archives** | Managed AES-256 backups + CMK; logical backups (`mysqldump`/`mydumper`) encrypted with AES-256 + symmetric KMS/`ML-KEM` in Immutable Blob WORM storage. | Managed AES-256 backups with `RSA-HSM` 4096 CMK in Key Vault / Managed HSM + WORM Blob archive with re-wrap plan. | Unencrypted `.sql` dumps in Blob Storage, AES-128 encrypted dumps, or RSA-2048 wrapped long-retention archives. |
| **PQC-R4** | **Column / App Encryption** | Tier-0 PII/PHI encrypted client-side with AES-256-GCM wrapped by Managed HSM `oct-HSM` AES-256 KEK or `ML-KEM`. | Client-side AES-256-GCM with `RSA-HSM` 4096 KEK inside Key Vault Managed HSM queued for KEK swap. | Using MySQL `AES_ENCRYPT()` with `aes-128-ecb`, static keys in stored routines, or plaintext Tier-0 regulated data where CLE is required. |
| **PQC-K1** | **KEK Wrapping (CMK)** | Symmetric 256-bit AES (`oct-HSM`) or `ML-KEM` CMK wrapping (pending Azure MySQL Flexible Server support). | **Tier 0/1:** `RSA-HSM` **4096-bit** (3072 min) CMK in Key Vault Premium / Managed HSM with versionless URI + UAMI. **Tier 2:** Azure SMK. | `RSA` 2048-bit CMK, software-only RSA keys for Tier 0, shared keys across environments, or Key Vault without purge protection. |
| **PQC-K2** | **KMS / HSM Readiness** | Azure Key Vault Managed HSM (FIPS 140-3 Level 3) on QSP 2029 PQC roadmap. | Azure Key Vault Premium (`RSA-HSM`, FIPS 140-3 Level 2/3) with tracked QSP 2029 roadmap. | Standard software Key Vault for Tier-0 CMK or keys exported to app disks. |
| **PQC-K3** | **Key Rotation & Re-Wrap** | Automated Key Vault rotation ($\le$ 365 days; $\le$ 90 days Tier-0) + versionless CMK URI auto-synced by MySQL Flexible Server; tested PITR restore. | Semi-automated annual rotation via `az mysql flexible-server update` with tested restore runbook. | Never-rotated CMKs, missing purge protection, or untested restore with rotated key. |
| **PQC-K4** | **BYOK Import Path** | HSM-to-HSM AES-KWP or `ML-KEM` key transfer into Managed HSM. | Offline RSA-4096 OAEP-SHA256 BYOK ceremony into Key Vault Premium / Managed HSM. | Keys imported via RSA-2048 wrapper, over TLS 1.2, or shared across Prod/Non-Prod. |
| **PQC-I1** | **Database Authentication** | Microsoft Entra ID authentication (`aad_auth_only=ON`) using Managed Identities for all applications. | Entra ID enabled (`ad-admin` configured) with `caching_sha2_password` only for break-glass admin rotated $\le$ 90 days. | `mysql_native_password` accounts, shared root logins, or static passwords without rotation. |
| **PQC-I2** | **PKI & Certificates** | Automated trust-store updates via OS/container images ready for `ML-DSA` CA roots/leaf certs. | Automated CA bundle refresh verified against DigiCert Global Root G2 & Microsoft RSA Root CA 2017. | Pinned leaf certificates or undocumented legacy Baltimore/expired CA bundles. |
| **PQC-I3** | **Artifacts & Drivers** | Signed containers, Flyway/Liquibase migrations, and verified MySQL Connector packages. | Signed via ECDSA P-384 / Notation CI/CD pipeline ready for `ML-DSA` swap. | Unverified third-party connectors or unsigned migration images. |
| **PQC-I4** | **Audit Logs** | `audit_log_enabled=ON` (`CONNECTION`, `DDL`, `DCL`) streamed to Azure Monitor / Immutable Blob (WORM). | Audit logs exported to WORM-locked Blob Storage with retention meeting compliance SLA. | Audit logging disabled or mutable local-only logs. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | TLS modes & credentials externalized via Key Vault / App Config; automated Resource Graph CBOM. | Quarterly CBOM refresh; partial externalization. | Hard-coded `useSSL=false`, pinned TLS 1.2 ciphers, or `AES_ENCRYPT` in SQL triggers. |
| **PQC-A2** | **Schema & Buffer Sizing** | Columns holding certs, public keys, or signatures sized as `MEDIUMTEXT`/`TEXT` or `MEDIUMBLOB`/`VARBINARY(16384+)` ($\ge$ 16 KB). | Schema audited and ticketed for expansion before `ML-DSA`/`SLH-DSA` rollout. | `VARCHAR(512)` / `VARBINARY(2048)` columns truncating PQC certs/signatures. |
| **PQC-A3** | **Vendor Governance** | QSP 2029 roadmap tracked quarterly; ORM/BI connector vendors vetted for TLS 1.3 + PQC support. | Key BI/ETL connector vendors queried on OpenSSL 3.5 / PQC timelines. | Deploying EOL MySQL 5.7 connectors or unmaintained PHP/Java drivers. |

---

## 3. Phase 1: Discovery (How to Identify)

### Step 1.1: Fleet-Wide Inventory via Azure Resource Graph (KQL)
```bash
az graph query -q "
Resources
| where type in~ ('microsoft.dbformysql/flexibleservers', 'microsoft.dbformysql/servers')
| extend
    engineType = iff(type =~ 'microsoft.dbformysql/servers', 'SINGLE_SERVER_RETIRED', 'FLEXIBLE_SERVER'),
    mysqlVersion = tostring(properties.version),
    publicAccess = tostring(properties.network.publicNetworkAccess),
    delegatedSubnet = tostring(properties.network.delegatedSubnetResourceId),
    cmkType = tostring(properties.dataEncryption.type),
    cmkKeyUri = tostring(properties.dataEncryption.primaryKeyURI)
| project subscriptionId, resourceGroup, name, location, engineType, mysqlVersion, publicAccess, delegatedSubnet, cmkType, cmkKeyUri
| order by engineType desc, subscriptionId asc
" --first 1000 -o table
```

### Step 1.2: Audit Server Parameters Across All MySQL Flexible Servers (`az` CLI)
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Subscription,ResourceGroup,Server,require_secure_transport,tls_version,aad_auth_only,audit_log_enabled,ad_admin_count" > mysql_cbom_params.csv

az mysql flexible-server list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG SRV; do
  REQ_TLS=$(az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name require_secure_transport --query value -o tsv)
  TLS_VER=$(az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name tls_version --query value -o tsv)
  AAD_ONLY=$(az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name aad_auth_only --query value -o tsv 2>/dev/null || echo "OFF")
  AUDIT=$(az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name audit_log_enabled --query value -o tsv 2>/dev/null || echo "OFF")
  AD_ADMINS=$(az mysql flexible-server ad-admin list -g "$RG" -s "$SRV" --query "length(@)" -o tsv 2>/dev/null || echo "0")
  SUB=$(az account show --query id -o tsv)
  echo "$SUB,$RG,$SRV,$REQ_TLS,$TLS_VER,$AAD_ONLY,$AUDIT,$AD_ADMINS" >> mysql_cbom_params.csv
done

column -t -s, mysql_cbom_params.csv
```

### Step 1.3: In-Database Discovery (Active TLS Versions, Auth Plugins, Stored Crypto & Schema Sizing)
Connect to each Flexible Server and run these queries:

```sql
-- 1. Inspect ALL active client sessions and their negotiated TLS version & cipher
SELECT
    t.PROCESSLIST_USER AS db_user,
    t.PROCESSLIST_HOST AS client_host,
    MAX(CASE WHEN s.VARIABLE_NAME = 'Ssl_version' THEN s.VARIABLE_VALUE END) AS ssl_version,
    MAX(CASE WHEN s.VARIABLE_NAME = 'Ssl_cipher' THEN s.VARIABLE_VALUE END) AS ssl_cipher,
    COUNT(DISTINCT t.THREAD_ID) AS active_connections
FROM performance_schema.threads t
JOIN performance_schema.status_by_thread s ON t.THREAD_ID = s.THREAD_ID
WHERE t.TYPE = 'FOREGROUND'
  AND s.VARIABLE_NAME IN ('Ssl_version', 'Ssl_cipher')
GROUP BY t.PROCESSLIST_USER, t.PROCESSLIST_HOST
ORDER BY ssl_version ASC;

-- 2. Audit current session TLS details
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.session_status
WHERE VARIABLE_NAME IN ('Ssl_version', 'Ssl_cipher', 'Ssl_cipher_list');

-- 3. Identify legacy SHA-1 mysql_native_password users (PQC-R2 / PQC-I1 Non-Compliant)
SELECT
    user,
    host,
    plugin,
    ssl_type,
    CASE
        WHEN plugin = 'mysql_native_password' THEN 'NON_COMPLIANT_SHA1'
        WHEN plugin = 'caching_sha2_password' THEN 'TRANSITIONAL_SHA256'
        WHEN plugin = 'aad_auth' THEN 'COMPLIANT_ENTRA_ID'
        ELSE 'REVIEW'
    END AS pqc_auth_status
FROM mysql.user
WHERE user NOT IN ('mysql.infoschema', 'mysql.session', 'mysql.sys', 'azure_superuser')
ORDER BY pqc_auth_status, user;

-- 4. Detect legacy AES_ENCRYPT/MD5/SHA1 in stored routines, views, or triggers
SELECT ROUTINE_SCHEMA, ROUTINE_NAME, ROUTINE_TYPE
FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA NOT IN ('mysql', 'sys', 'performance_schema', 'information_schema')
  AND ROUTINE_DEFINITION REGEXP '(AES_ENCRYPT|MD5\\(|SHA1\\(|DES_ENCRYPT)';

-- 5. Schema Audit for PQC-A2: Small columns storing certs, keys, or signatures
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA NOT IN ('mysql', 'sys', 'performance_schema', 'information_schema')
  AND COLUMN_NAME REGEXP '(cert|pubkey|public_key|signature|x509|pem|jwks)'
  AND DATA_TYPE IN ('varchar', 'char', 'varbinary', 'binary')
  AND CHARACTER_MAXIMUM_LENGTH < 16384;
```

### Step 1.4: CBOM Checklist
- [ ] Subscription, RG, Server Name, Mosca Tier, MySQL version (`8.0` vs. `8.4 LTS`)
- [ ] Network exposure (`publicNetworkAccess`, VNet integration vs. Private Endpoint)
- [ ] `require_secure_transport` and `tls_version` values
- [ ] Active client `Ssl_version` distribution from `performance_schema.status_by_thread`
- [ ] Count of `mysql_native_password` users vs. `caching_sha2_password` vs. `aad_auth` (Entra ID)
- [ ] CMK configuration (`ServiceManaged` vs. `AzureKeyVault`), key type (`RSA-HSM`), key size (4096), versionless URI
- [ ] Any stored routines using `AES_ENCRYPT()` (`aes-128-ecb`!) or `MD5()`/`SHA1()`, plus `PQC-A2` columns

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Gap | Failed Control | Severity | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `tls_version` allows `TLSV1.2` or `require_secure_transport=OFF` | `PQC-T1` | **Critical (P0)** | Upgrade TLS 1.2 clients, then set `require_secure_transport=ON` and `tls_version=TLSV1.3` (planned restart window required). |
| Clients using `ssl-mode=REQUIRED` or `PREFERRED` | `PQC-T2` | **High (P1)** | Update client connection strings to `VERIFY_IDENTITY` / `VerifyFull` with trusted DigiCert G2 + Microsoft RSA Root CA 2017 certificates. |
| Users authenticated via `mysql_native_password` (SHA-1) | `PQC-R2`, `PQC-I1` | **High (P1)** | Upgrade client drivers to support `caching_sha2_password` (or Entra ID tokens), then run `ALTER USER ... IDENTIFIED WITH caching_sha2_password BY ...` or migrate to Entra ID `aad_auth`. |
| Tier-0/1 server on Service-Managed Keys or `RSA` 2048 CMK | `PQC-K1` | **High (P1)** | Provision `RSA-HSM` 4096-bit key in Key Vault Premium / Managed HSM with auto-rotation and apply via `az mysql flexible-server update --identity --key <versionless-uri>`. |
| Public network access enabled | `PQC-T1`, `PQC-T4` | **Critical (P0)** | Deploy Private Endpoint (or migrate to VNet-integrated Flexible Server) and disable public access. |
| Stored procedures using `AES_ENCRYPT()` under `aes-128-ecb` | `PQC-R1`, `PQC-R4` | **Critical (P0)** | Replace database-side `AES_ENCRYPT` with client-side AES-256-GCM envelope encryption backed by Key Vault Managed HSM. |

### Blast Radius & Compatibility Analysis
1. **Server Restart Required for `tls_version=TLSV1.3`:**
   - Unlike PostgreSQL Flexible Server, **`tls_version` in Azure Database for MySQL Flexible Server is a STATIC parameter**. Changing it triggers an automatic server restart (typically 30–90 seconds, or ~15–30 seconds with Zone-Redundant HA failover). Schedule inside an approved maintenance window!
2. **Driver & Runtime Breakage on `TLSV1.3` + `caching_sha2_password`:**
   - **Java:** `mysql-connector-java` 5.1.x fails both TLS 1.3 and `caching_sha2_password`. Upgrade to **MySQL Connector/J 8.4+ or 9.x** (`com.mysql.cj.jdbc.Driver`) on **JDK 21 LTS+**.
   - **.NET:** Legacy Oracle `MySql.Data` < 8.0.29 has known TLS 1.3 issues; migrate to **`MySqlConnector` 2.3+** (async, native TLS 1.3 & Entra token support) or `MySql.Data` 9.x on **.NET 8/9**.
   - **PHP / WordPress / Drupal:** Older PHP 7.x builds or OpenSSL 1.1.1 fail TLS 1.3 or `caching_sha2_password`. Upgrade to **PHP 8.3+** with OpenSSL 3.x and `PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT => true`.
   - **Python:** Upgrade `mysql-connector-python` to 8.4+/9.x or `PyMySQL` 1.1+ / `mysqlclient` 2.2+ linked against OpenSSL 3.x.
3. **CMK Availability Warning:**
   - If Key Vault access for the UAMI is revoked or the key is disabled, MySQL Flexible Server transitions to `Inaccessible` state within ~15 minutes. Always enforce Key Vault soft-delete, purge protection, and Azure `CanNotDelete` locks.
4. **Compensating Controls (`TRANSITIONAL` Bridge):**
   - Pair `tls_version=TLSV1.3` with **Private Endpoint / VNet Integration**, **Entra ID `aad_auth_only=ON`**, and **client-side AES-256-GCM** for Tier-0 columns while tracking Microsoft QSP 2029 hybrid `ML-KEM` and symmetric CMK availability.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Target Scope | Target Window | Key Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test MySQL Flexible Servers (Tier 2) | Weeks 1–2 | Upgrade to MySQL 8.4 LTS if on 8.0 EOL path; set `tls_version=TLSV1.3`, convert `mysql_native_password` users to `caching_sha2_password` / Entra ID, test `VERIFY_IDENTITY` and `RSA-HSM` 4096 CMK. | 100% sessions showing `TLSv1.3` in `performance_schema`; zero driver errors for 7 days. |
| **Wave 1 (Pre-Prod)** | Staging / UAT & Tier-2 Prod | Weeks 3–6 | Upgrade application connectors & BI tools; enforce `TLSV1.3` during planned restart; enable `audit_log_enabled=ON`. | Zero `TLSV1.2` clients; zero `mysql_native_password` users. |
| **Wave 2 (Tier 1 Prod)** | Operational/CRM/Web DBs (3–10 yr shelf life) | Weeks 7–14 | Apply `RSA-HSM` 4096 CMK online; enforce Private Endpoint + `TLSV1.3` in scheduled 30-min maintenance window; migrate apps to Entra Managed Identity. | All Tier-1 servers verified `TRANSITIONAL` (bridge-compliant). |
| **Wave 3 (Tier 0 Prod)** | Regulated PII/PHI/Financial DBs ($\ge$ 10 yr shelf life) | Weeks 15–20 (Q1 2027 baseline; Q2–Q4 2027 KEK hardening) | Managed HSM `RSA-HSM` 4096 CMK + `aad_auth_only=ON` + `TLSV1.3` + Private Endpoint + CLE for Tier-0 secrets + Azure Policy Deny enforcement. | DR PITR restore tested with rotated CMK; executive sign-off. |

### Maintenance Windows & Rollback Procedure
- **Window:** Reserve a 30-minute maintenance window per server for the `tls_version=TLSV1.3` static parameter restart.
- **Rollback Command (if an unmapped legacy client breaks after cutover):**
  ```bash
  az mysql flexible-server parameter set \
    --resource-group "<RG>" \
    --server-name "<SERVER>" \
    --name tls_version \
    --value "TLSV1.2,TLSV1.3"
  # Triggers static parameter restart (~60s) restoring TLS 1.2 temporarily
  ```
- **Auth Rollback:** Never drop a legacy user until the replacement `caching_sha2_password` / Entra ID identity is validated in production. Keep one break-glass `caching_sha2_password` DBA credential sealed in Azure Key Vault during Entra migration.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Enforce TLS 1.3, Secure Transport & Audit Logging
```bash
RG="rg-data-prod"
SRV="mysql-prod-core-01"

# 1. Enforce mandatory encrypted transport
az mysql flexible-server parameter set -g "$RG" -s "$SRV" \
  --name require_secure_transport --value ON

# 2. Enforce TLS 1.3 exclusively (STATIC parameter — restarts server!)
az mysql flexible-server parameter set -g "$RG" -s "$SRV" \
  --name tls_version --value TLSV1.3

# 3. Enable native audit logging (PQC-I4)
az mysql flexible-server parameter set -g "$RG" -s "$SRV" \
  --name audit_log_enabled --value ON
az mysql flexible-server parameter set -g "$RG" -s "$SRV" \
  --name audit_log_events --value "CONNECTION,DDL,DCL"
```

### Task 4.2: Configure Key Vault Premium / Managed HSM `RSA-HSM` 4096 CMK
```bash
RG="rg-data-prod"
KV="kv-pqc-prod-01"
KEY_NAME="mysql-cmk-rsa4096"
UAMI="uami-mysql-cmk-prod"
SRV="mysql-prod-core-01"

# 1. Create HSM-backed RSA-4096 key with 180-day auto-rotation
az keyvault key create --vault-name "$KV" --name "$KEY_NAME" \
  --kty RSA-HSM --size 4096 --ops wrapKey unwrapKey

# 2. Create UAMI and grant Key Vault Crypto Service Encryption User
UAMI_ID=$(az identity create -g "$RG" -n "$UAMI" --query id -o tsv)
UAMI_PRINCIPAL=$(az identity show -g "$RG" -n "$UAMI" --query principalId -o tsv)
KV_ID=$(az keyvault show -g "$RG" -n "$KV" --query id -o tsv)

az role assignment create \
  --assignee-object-id "$UAMI_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Crypto Service Encryption User" \
  --scope "$KV_ID"

# 3. Apply CMK using VERSIONLESS URI to existing MySQL Flexible Server
VERSIONLESS_KID="https://${KV}.vault.azure.net/keys/${KEY_NAME}"

az mysql flexible-server update \
  -g "$RG" -n "$SRV" \
  --identity "$UAMI_ID" \
  --key "$VERSIONLESS_KID"
```

### Task 4.3: Enable Microsoft Entra ID Authentication & Eliminate `mysql_native_password`
```bash
# 1. Assign UAMI for Entra lookup & set Entra security group as MySQL AD Admin
az mysql flexible-server identity assign -g "$RG" -s "$SRV" --identity "$UAMI_ID"

az mysql flexible-server ad-admin create \
  -g "$RG" -s "$SRV" \
  --display-name "sg-dba-mysql-admins" \
  --object-id "<ENTRA_GROUP_OBJECT_ID>" \
  --identity "$UAMI_ID"

# 2. Once all workloads authenticate via Entra ID, enforce Entra-only mode:
# az mysql flexible-server parameter set -g "$RG" -s "$SRV" --name aad_auth_only --value ON
```

```sql
-- Convert any remaining local SHA-1 accounts to caching_sha2_password
ALTER USER 'app_service'@'%' IDENTIFIED WITH caching_sha2_password BY '<NEW_HIGH_ENTROPY_SECRET>';

-- Create a Microsoft Entra Managed Identity database user (passwordless)
SET aad_auth_validate_oids_in_tenant = ON;
CREATE AADUSER 'app_mi_prod' IDENTIFIED BY '<MANAGED_IDENTITY_CLIENT_ID>';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app_mi_prod'@'%';
FLUSH PRIVILEGES;
```

### Task 4.4: Harden Client Connection Strings (`PQC-T2`)
- **MySQL CLI (`mysql` 8.4+):**
  ```bash
  mysql -h mysql-prod-core-01.mysql.database.azure.com -P 3306 -u app_service -p \
    --ssl-mode=VERIFY_IDENTITY \
    --ssl-ca=/etc/ssl/certs/ca-certificates.crt \
    --tls-version=TLSv1.3
  ```
- **Java (Connector/J 8.4+/9.x on JDK 21+):**
  ```text
  jdbc:mysql://mysql-prod-core-01.mysql.database.azure.com:3306/appdb?sslMode=VERIFY_IDENTITY&enabledTLSProtocols=TLSv1.3&trustCertificateKeyStoreUrl=file:/etc/ssl/certs/java/cacerts
  ```
- **.NET (`MySqlConnector` 2.3+):**
  ```text
  Server=mysql-prod-core-01.mysql.database.azure.com;Port=3306;Database=appdb;User ID=app_mi_prod;SslMode=VerifyFull;TlsVersion=Tls13;
  ```

### Task 4.5: Azure Policy Enforcement (Bicep Snippet)
```bicep
resource mysqlTlsPolicy 'Microsoft.Authorization/policyDefinitions@2023-04-01' = {
  name: 'enforce-mysql-flexible-tls13-pqc'
  properties: {
    displayName: 'PQC-T1: Deny MySQL Flexible Server without TLSV1.3'
    policyType: 'Custom'
    mode: 'All'
    policyRule: {
      if: {
        allOf: [
          { field: 'type', equals: 'Microsoft.DBforMySQL/flexibleServers/configurations' }
          { field: 'name', equals: 'tls_version' }
          { field: 'Microsoft.DBforMySQL/flexibleServers/configurations/value', notEquals: 'TLSV1.3' }
        ]
      }
      then: {
        effect: 'deny'
      }
    }
  }
}
```

### Task 4.6: Post-Implementation Verification
```bash
# 1. Verify Azure control plane parameters
az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name require_secure_transport --query value -o tsv
# Expected: ON
az mysql flexible-server parameter show -g "$RG" -s "$SRV" --name tls_version --query value -o tsv
# Expected: TLSV1.3

# 2. Negative test: confirm TLS 1.2 is rejected
openssl s_client -starttls mysql -connect "${SRV}.mysql.database.azure.com:3306" -tls1_2 </dev/null
# Expected: handshake failure

# 3. Positive test: confirm TLS 1.3 handshake succeeds
openssl s_client -starttls mysql -connect "${SRV}.mysql.database.azure.com:3306" -tls1_3 </dev/null | grep -E "Protocol|Cipher|Server Temp Key"
```

```sql
-- 4. Verify zero non-TLSv1.3 connections and zero mysql_native_password accounts
SELECT COUNT(*) AS non_tls13_sessions
FROM performance_schema.threads t
JOIN performance_schema.status_by_thread s ON t.THREAD_ID = s.THREAD_ID
WHERE t.TYPE = 'FOREGROUND'
  AND s.VARIABLE_NAME = 'Ssl_version'
  AND s.VARIABLE_VALUE <> 'TLSv1.3';
-- Expected: 0

SELECT COUNT(*) AS sha1_users
FROM mysql.user
WHERE plugin = 'mysql_native_password'
  AND user NOT IN ('mysql.infoschema', 'mysql.session', 'mysql.sys', 'azure_superuser');
-- Expected: 0
```

---

## 7. Database User & Application Team FAQ

1. **Will changing `tls_version` to `TLSV1.3` restart my MySQL Flexible Server?**  
   **Yes.** Unlike PostgreSQL, `tls_version` is a static parameter in Azure Database for MySQL Flexible Server and triggers an immediate restart (~30–90 seconds, or ~15–30 seconds with Zone-Redundant HA). Always execute during an approved maintenance window and verify application reconnect logic.
2. **My application fails with `Authentication plugin 'caching_sha2_password' cannot be loaded`—what happened?**  
   Your client driver is outdated and still expects MySQL's legacy SHA-1 `mysql_native_password` plugin (which is `NON-COMPLIANT` under `PQC-R2` and removed in MySQL 8.4). Upgrade to MySQL Connector/J 8.4+/9.x, `MySqlConnector` 2.3+, `PyMySQL` 1.1+, or PHP 8.3+ `mysqlnd`.
3. **Can we enable Customer-Managed Keys (CMK) on our existing MySQL Flexible Server without rebuilding it?**  
   Yes—Azure Database for MySQL Flexible Server supports adding or updating CMK on an existing server via `az mysql flexible-server update --identity --key`. Ensure your Key Vault has **soft-delete** and **purge protection** enabled and uses an `RSA-HSM` 4096-bit key with a versionless URI.
4. **Why is MySQL's built-in `AES_ENCRYPT()` flagged as `NON-COMPLIANT`?**  
   By default, MySQL's `block_encryption_mode` is `aes-128-ecb`—both **AES-128** (vulnerable to Grover's quantum reduction below 128-bit security) and **ECB mode** (leaks plaintext patterns) violate `STD-DATA-PQC-001`. For Tier-0 column encryption, implement client-side **AES-256-GCM** wrapped by Azure Key Vault Managed HSM.
5. **How do applications authenticate using Microsoft Entra ID against MySQL Flexible Server?**  
   Request an OAuth2 access token from Entra ID for scope `https://ossrdbms-aad.database.windows.net/.default` using Azure Identity SDK (`DefaultAzureCredential`) and pass it as the MySQL password with `enableCleartextPlugin=true` over mandatory TLS 1.3. Tokens expire automatically in ~60 minutes.
6. **Does enabling `TLSV1.3` increase query latency?**  
   No—TLS 1.3 cuts the initial TLS handshake from two round trips to one (1-RTT), speeding up new connections, while steady-state query execution over persistent connection pools experiences zero measurable overhead.
7. **Why did our connection fail after switching from `ssl-mode=REQUIRED` to `VERIFY_IDENTITY`?**  
   `REQUIRED` encrypts traffic but skips certificate chain and hostname checks (vulnerable to MitM). `VERIFY_IDENTITY` requires connecting to the official `*.mysql.database.azure.com` FQDN (resolved via Azure Private DNS) with both **DigiCert Global Root G2** and **Microsoft RSA Root CA 2017** in your trust store.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Azure Cosmos DB](cosmos-db.md)
- [SOP: Azure Managed Redis & Azure Cache for Redis](managed-redis.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](../gcp/cloud-sql.md)
