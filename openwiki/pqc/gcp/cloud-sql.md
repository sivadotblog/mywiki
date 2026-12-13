---
type: Runbook
title: "SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server) — Post-Quantum Cryptography (PQC) Migration"
description: "All Google Cloud SQL instances across PostgreSQL, MySQL, and SQL Server engines (Enterprise & Enterprise Plus editions), including primary instances, HA standby replicas, read replicas, automated/on-demand backups."
tags: [pqc, gcp, cloud-sql, postgresql, mysql, sql-server, sop, security, cryptography, tls, cmek]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server) — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-GCP-CLOUDSQL-PQC-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Google Cloud SQL instances across **PostgreSQL**, **MySQL**, and **SQL Server** engines (Enterprise & Enterprise Plus editions), including primary instances, HA standby replicas, read replicas, automated/on-demand backups, GCS exports, **Cloud SQL Auth Proxy v2**, and **Cloud SQL Language Connectors**.  
> **Owners:** Database Reliability Engineering (DBRE), Cloud Security Engineering, Application Teams.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Cloud SQL provides managed relational database instances running inside Google-managed VMs with Persistent Disk storage, fronted by a Cloud SQL connection proxy/endpoint. Because Cloud SQL supports three distinct database engines (PostgreSQL, MySQL, SQL Server), cryptographic enforcement flags and capabilities differ subtly by engine—especially around mTLS (`TRUSTED_CLIENT_CERTIFICATE_REQUIRED`), IAM authentication, and TLS 1.3 flags.

### Shared Responsibility Matrix (Cloud SQL)

| Cryptographic Layer | Google Cloud Responsibility | Customer (Data Platform Owner) Responsibility |
| :--- | :--- | :--- |
| **Storage & Backups (At Rest)** | Encrypts all Persistent Disks, automated backups, and transaction logs with **AES-256** (envelope encryption). | Configures **CMEK** (`--disk-encryption-key-name`) at instance creation using Cloud KMS AES-256 symmetric/HSM keys, configures rotation, and encrypts GCS SQL/CSV export buckets with CMEK + Bucket Lock. |
| **HA Standby & Read-Replica Replication** | Protects internal GCP replication fabric using **quantum-confidential ALTS** (completed 2025) and Google-managed encrypted links. | Eliminates unencrypted external replicas (e.g., external MySQL/PostgreSQL replicas over public internet without TLS 1.3 + `verify-full`). |
| **Client-to-Instance Transport (TLS)** | Terminates TLS 1.3 on Cloud SQL endpoints and manages Cloud SQL Auth Proxy v2 ephemeral cert issuance via Cloud SQL Admin API (`*.googleapis.com`). | Enforces `--ssl-mode` (`ENCRYPTED_ONLY` or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`), sets engine TLS 1.3 flags (`ssl_min_protocol_version`, `tls_version`), deploys **Cloud SQL Auth Proxy v2** / Language Connectors, upgrades client drivers, and migrates `serverCaMode` to **CAS CA**. |
| **Authentication & PKI** | Provides IAM DB Authentication (PostgreSQL & MySQL) and Managed Active Directory integration (SQL Server); manages CAS CA (`GOOGLE_MANAGED_CAS_CA` / `CUSTOMER_MANAGED_CAS_CA`). | Enables `cloudsql.iam_authentication` (PG/MySQL), eliminates `md5` & `mysql_native_password`, rotates SQL Server/break-glass logins, and enforces short-lived certs / Auth Proxy v2. |
| **Column / Application-Layer Encryption** | N/A (opaque to Cloud SQL). | Implements Tink / Cloud KMS AES-256-GCM / `ML-KEM` CLE or SQL Server Always Encrypted with Cloud KMS / HSM key protection for Tier-0 secrets. |

### Google Cloud 2026–2029 PQC Roadmap Context (December 2026 Snapshot)

- **Cloud KMS PQC (GA in 2026):** `ML-KEM`, `ML-DSA`, and `SLH-DSA` are GA in Cloud KMS. Cloud SQL CMEK uses Cloud KMS **256-bit symmetric AES** keys (Software or Cloud HSM), which are natively quantum-resilient under NIST and CNSA 2.0 (`PQC-R1`, `PQC-K1` **COMPLIANT**).
- **Quantum-Confidential ALTS (Completed 2025):** Google's internal infrastructure fabric protecting Cloud SQL control-plane RPCs, storage I/O, and managed replication is already quantum-confidential (`PQC-T4`).
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Cloud SQL Auth Proxy v2 (Go 1.24+ runtime with hybrid `X25519MLKEM768` TLS 1.3) and `*.googleapis.com` endpoints are rolling out hybrid post-quantum TLS 1.3 ahead of the end-2027 Domain 1 milestone.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Cloud IAM token signing, Cloud SQL Certificate Authority Service (`GOOGLE_MANAGED_CAS_CA` / `CUSTOMER_MANAGED_CAS_CA`), and Private CA migrate to NIST PQC signatures (`ML-DSA` / Merkle Tree Certificates) by end-2028.

> **Engine-Specific Caveat (SQL Server):** Unlike PostgreSQL and MySQL, **Cloud SQL for SQL Server** does **not** support `--ssl-mode=TRUSTED_CLIENT_CERTIFICATE_REQUIRED` (API returns `INVALID_REQUEST`) and does **not** support IAM Database Authentication. For SQL Server, enforce `--ssl-mode=ENCRYPTED_ONLY`, connect via **Cloud SQL Auth Proxy v2** (which enforces mTLS 1.3 + IAM authorization on the tunnel) or Private Service Connect + `Encrypt=strict`, and use Managed Microsoft AD (Kerberos) instead of static SQL logins wherever feasible.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Cloud SQL Implementation Area | COMPLIANT | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | Transport Protocol | **PG:** `--ssl-mode=ENCRYPTED_ONLY` (or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`) + `ssl_min_protocol_version=TLSv1.3`. **MySQL:** `--ssl-mode` enforced + `tls_version=TLSv1.3`. **SQL Server:** `--ssl-mode=ENCRYPTED_ONLY` + Auth Proxy v2 (TLS 1.3 hybrid `X25519MLKEM768`). | TLS 1.3 enforced on PG/MySQL/SQL Server via Auth Proxy v2 or Private IP/PSC while awaiting engine-native direct-endpoint hybrid `ML-KEM` (Google Domain 1, end-2027). | `ALLOW_UNENCRYPTED_AND_ENCRYPTED`, `TLSv1.2` or older permitted, or Public IP `0.0.0.0/0` authorized networks. |
| **PQC-T2** | Certificate Validation | **Cloud SQL Auth Proxy v2 / Language Connectors** (ephemeral mTLS + identity check) OR direct `sslmode=verify-full` (PG), `ssl-mode=VERIFY_IDENTITY` (MySQL), `Encrypt=strict;TrustServerCertificate=false` (SQL Server) using **CAS CA**. | None — `TrustServerCertificate=true` and `sslmode=require` are prohibited. | `sslmode=require/prefer/disable` (PG), `ssl-mode=PREFERRED/REQUIRED` (MySQL), `TrustServerCertificate=true` (SQL Server). |
| **PQC-T3** | Client Drivers & Proxies | Cloud SQL Auth Proxy **v2.14+** (Go 1.24+ hybrid PQC TLS 1.3); Cloud SQL Language Connectors (2026+); PG `libpq` 17+ / OpenSSL 3.5+; MySQL Connector/J 9+ / Connector/C++ on OpenSSL 3.5+; SQL Server **ODBC 18+** / `Microsoft.Data.SqlClient` 5.2+ on WS2025/OpenSSL 3.5+. | Current-gen TLS 1.3 drivers (`libpq` 16+, MySQL Connector 8.4+, ODBC 18+, JDBC on JDK 21) routed through Auth Proxy v2. | **Cloud SQL Auth Proxy v1 (EOL)**, ODBC 17 or older, `SQLNCLI`, legacy MySQL 5.7 connectors, JDK 8/11 without TLS 1.3. |
| **PQC-T4** | Replication & East-West | Managed HA & Cloud SQL Read Replicas (quantum-confidential ALTS backbone); external replicas over TLS 1.3 hybrid / Cloud VPN PQC track. | External read replicas or DMS migrations using classical TLS 1.3 + `verify-full` over Private IP/PSC with scheduled PQC upgrade. | External MySQL/PG replication without TLS or over TLS 1.2; unencrypted DMS jobs. |
| **PQC-T5** | External Exports / B2B | `gcloud sql export` directly to CMEK-encrypted GCS bucket over Google internal fabric; external feeds via OpenSSH 9.9+ (`mlkem768x25519-sha256`). | SFTP via modern ECDH + AES-256-GCM to GCS staging with OpenSSH PQC cutover plan. | Plaintext `mysqldump`/`pg_dump`/`bcp` over internet or RSA-2048 PGP file drops. |
| **PQC-R1** | Storage Symmetric Cipher | AES-256 Persistent Disk & backup encryption across all engines. | None — AES-256 is default in Cloud SQL. | Exporting unencrypted dumps to local/unencrypted disks or using AES-128 in SQL Server TDE/app encryption. |
| **PQC-R2** | Hashing & Password Auth | **PG:** `password_encryption=scram-sha-256`. **MySQL:** `caching_sha2_password` (zero `mysql_native_password` users). **SQL Server:** Managed AD Kerberos (AES-256) or SHA-512 salted SQL logins. | `scram-sha-256` / `caching_sha2_password` (SHA-256) where IAM/AD auth is not yet viable. | PG `md5` passwords, MySQL `mysql_native_password` (SHA-1) or `sha256_password` over plaintext, SQL Server `MD5`/`SHA1` `HASHBYTES` for security integrity. |
| **PQC-R3** | Backups, PITR & Exports | Instance + backups protected by Cloud KMS AES-256 CMEK; GCS export buckets encrypted with CMEK + WORM Bucket Lock. | Google-managed AES-256 on Tier 2 instances; CMEK migration planned for Tier 0/1. | Tier 0/1 instances without CMEK, unencrypted `.bak`/`.sql` dumps outside CMEK GCS buckets, or backups without retention governance. |
| **PQC-R4** | Column / App-Layer Encryption | Tier-0 PII/PHI protected via Tink / Cloud KMS symmetric AES-256 or `ML-KEM-1024` CLE, or SQL Server Always Encrypted (`AEAD_AES_256_CBC_HMAC_SHA_256`) backed by HSM CMK. | Always Encrypted / CLE using AES-256 CEKs with RSA-3072+ CMK in Cloud HSM queued for PQC CMK swap. | Plaintext Tier-0 secrets where CLE is mandated, AES-128 CLE, or local static encryption keys. |
| **PQC-K1** | KEK Wrapping Mechanism | Cloud KMS `GOOGLE_SYMMETRIC_ENCRYPTION` (256-bit AES) CMEK on instance disk & backups. | None needed for Cloud SQL CMEK (AES-256 symmetric is GA). | Unmanaged local keys for app-layer/SQL Server symmetric keys or RSA-2048 wrapped keys. |
| **PQC-K2** | KMS / HSM Hardware Readiness | Cloud KMS Software or FIPS 140-3 Level 3 Cloud HSM (`--protection-level=hsm`) with Cloud KMS PQC GA. | Cloud KMS Software keys on Tier 1/2; Cloud HSM targeted for Tier 0. | External unvalidated keystores or unmanaged local certificate files on app hosts. |
| **PQC-K3** | Automated Key Rotation | KMS key rotation $\le$ 90 days (Tier 0) or $\le$ 365 days (Tier 1/2) + automated backup restore testing. | Annual rotation with manual restore verification. | Rotation unset (`rotationPeriod = null`), broken KMS permissions, or untested CMEK clone/restore. |
| **PQC-K4** | BYOK / HYOK Key Import | Cloud KMS quantum-safe key import or Cloud EKM over VPC with TLS 1.3. | `RSA_OAEP_4096_SHA256_AES_256` import ceremony with scheduled re-key. | Legacy SHA-1 import jobs or keys shared across environments. |
| **PQC-I1** | Database & Platform Auth | **PG/MySQL:** `cloudsql.iam_authentication=on` with Workload Identity + Auth Proxy v2 (`--auto-iam-authn`). **SQL Server:** Cloud SQL Auth Proxy v2 + Managed Microsoft AD (Kerberos AES-256). | IAM/AD auth for services; rotated break-glass native accounts ($\le$ 90 days in Secret Manager). | Static shared DB passwords, `mysql_native_password`, PG `md5`, long-lived JSON SA keys. |
| **PQC-I2** | PKI & Certificate Hierarchy | `serverCaMode` set to `GOOGLE_MANAGED_CAS_CA` or `CUSTOMER_MANAGED_CAS_CA` (Private CA on Domain 2 PQC track) + Auth Proxy v2 ephemeral 1-hour certs. | `GOOGLE_MANAGED_CAS_CA` with ECDSA/RSA-3072 certs awaiting Google Domain 2 (`ML-DSA`) rollout (end-2028). | Legacy `GOOGLE_MANAGED_INTERNAL_CA` (self-signed 10-year root CA) or static unrotated client certs (10-year TTL). |
| **PQC-I3** | Artifact & Code Signing | Auth Proxy v2 container/binaries verified via Binary Authorization / Cosign (`ML-DSA` track). | Signed releases verified via SHA-256 checksums / Cosign ECDSA P-384. | Unverified proxy binaries, pinned EOL Proxy v1 images, or unchecked driver downloads. |
| **PQC-I4** | Audit Logs & Non-Repudiation | Cloud Audit Logs (Admin + Data Access) + engine audit (`pgaudit`, MySQL Enterprise/Audit plugin, SQL Server Audit to GCS) routed to CMEK WORM GCS Bucket Lock. | Cloud Audit Logs + engine audit logs in WORM GCS bucket. | Data Access logs off, engine audit disabled on Tier 0/1, or mutable log storage. |
| **PQC-A1** | Zero Hard-Coded Crypto | Terraform manages `ssl_mode`, `server_ca_mode`, `database_flags`, and CMEK; zero hard-coded TLS versions/ciphers in app code. | Partial IaC with quarterly CBOM audits. | Hard-coded `TLSv1.2`, `sslmode=require`, or `TrustServerCertificate=true` in app code/ORM configs. |
| **PQC-A2** | Schema & Buffer Sizing | Columns storing certs, public keys, JWTs, or signatures use `TEXT`/`BYTEA` (PG), `MEDIUMTEXT`/`MEDIUMBLOB` (MySQL), or `NVARCHAR(MAX)`/`VARBINARY(MAX)` (SQL Server). | Columns inventoried and ticketed for expansion. | Fixed `VARCHAR(255..2048)` / `VARBINARY(2048)` columns that truncate 3–50 KB PQC certs/signatures. |
| **PQC-A3** | Vendor & Driver Governance | GCP PQC milestones & Microsoft/Oracle/PostgreSQL driver PQC releases tracked quarterly. | Tier-0 vendors queried for ODBC/JDBC OpenSSL 3.5 / SymCrypt PQC timelines. | Renewing legacy middleware/BI tools stuck on ODBC 17 or TLS 1.2. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Inventory All Cloud SQL Instances (SSL Mode, CA Mode, CMEK, Flags, Public IP)

```bash
PROJECT_ID="your-gcp-project"

# 1. Master Cloud SQL cryptographic posture table
gcloud sql instances list \
  --project="${PROJECT_ID}" \
  --format="table(
    name,
    databaseVersion:label=ENGINE,
    region,
    settings.ipConfiguration.sslMode:label=SSL_MODE,
    settings.ipConfiguration.serverCaMode:label=CA_MODE,
    settings.ipConfiguration.ipv4Enabled:label=PUB_IP,
    diskEncryptionConfiguration.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=DISK_ENC,
    settings.databaseFlags:label=FLAGS
  )"

# 2. Export full JSON for automated CBOM ingestion (flags, authorized networks, CMEK, CA mode)
gcloud sql instances list --project="${PROJECT_ID}" --format=json \
  | jq '[.[] | {
      name,
      engine: .databaseVersion,
      region,
      ssl_mode: (.settings.ipConfiguration.sslMode // "ALLOW_UNENCRYPTED_AND_ENCRYPTED"),
      server_ca_mode: (.settings.ipConfiguration.serverCaMode // "GOOGLE_MANAGED_INTERNAL_CA"),
      public_ip: .settings.ipConfiguration.ipv4Enabled,
      authorized_networks_count: ((.settings.ipConfiguration.authorizedNetworks // []) | length),
      cmek_key: (.diskEncryptionConfiguration.kmsKeyName // "NONE"),
      flags: ((.settings.databaseFlags // []) | from_entries)
    }]'

# 3. Inspect legacy client certificates still issued against an instance (detect static long-lived certs)
gcloud sql ssl client-certs list --instance=INSTANCE_NAME --project="${PROJECT_ID}" \
  --format="table(commonName,createTime,expirationTime,sha1Fingerprint)"
```

### 3.2 Engine-Specific In-Database Discovery Queries

#### PostgreSQL (`psql`)

```sql
-- Active TLS protocol versions & cipher usage
SELECT a.usename, a.application_name, s.ssl, s.version, s.cipher, COUNT(*) AS sessions
FROM pg_stat_activity a
LEFT JOIN pg_stat_ssl s ON a.pid = s.pid
WHERE a.backend_type = 'client backend'
GROUP BY 1,2,3,4,5 ORDER BY s.ssl ASC NULLS FIRST, s.version ASC;

-- Check minimum TLS, SCRAM, IAM auth flags
SELECT name, setting FROM pg_settings
WHERE name IN ('ssl_min_protocol_version','password_encryption','cloudsql.iam_authentication','cloudsql.enable_pgaudit');

-- Detect legacy MD5 password hashes
SELECT rolname, left(rolpassword, 13) AS hash_prefix
FROM pg_authid WHERE rolcanlogin = true AND rolpassword LIKE 'md5%';
```

#### MySQL (`mysql`)

```sql
-- Check server TLS versions & default auth plugin
SHOW VARIABLES WHERE Variable_name IN (
  'tls_version', 'require_secure_transport', 'default_authentication_plugin', 'cloudsql_iam_authentication'
);

-- Inspect active client TLS versions across all sessions
SELECT
  t.PROCESSLIST_USER,
  t.PROCESSLIST_HOST,
  s.VARIABLE_VALUE AS tls_version,
  COUNT(*) AS sessions
FROM performance_schema.threads t
LEFT JOIN performance_schema.status_by_thread s
  ON t.THREAD_ID = s.THREAD_ID AND s.VARIABLE_NAME = 'Ssl_version'
WHERE t.PROCESSLIST_USER IS NOT NULL
GROUP BY 1,2,3 ORDER BY tls_version ASC;

-- Detect legacy mysql_native_password (SHA-1) or sha256_password accounts (PQC-R2 / PQC-I1)
SELECT user, host, plugin
FROM mysql.user
WHERE plugin NOT IN ('caching_sha2_password', 'mysql_clear_password', 'auth_socket')
  AND user NOT LIKE 'mysql.%' AND user NOT LIKE 'cloudsql%';
```

#### SQL Server (`sqlcmd` / SSMS)

```sql
-- Inspect active client connection encryption & protocol status
SELECT
  s.login_name,
  s.program_name,
  s.host_name,
  c.encrypt_option,
  c.auth_scheme,
  c.protocol_version,
  COUNT(*) AS sessions
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON c.session_id = s.session_id
WHERE s.is_user_process = 1
GROUP BY s.login_name, s.program_name, s.host_name, c.encrypt_option, c.auth_scheme, c.protocol_version
ORDER BY c.encrypt_option ASC;

-- Identify static SQL logins vs. Windows/AD logins
SELECT name, type_desc, is_disabled, is_policy_checked, is_expiration_checked
FROM sys.sql_logins
WHERE name NOT IN ('sqlserver', 'sa') AND name NOT LIKE '##%';

-- Schema crypto-agility check (PQC-A2): undersized columns for certs/signatures
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE (COLUMN_NAME LIKE '%cert%' OR COLUMN_NAME LIKE '%pubkey%' OR COLUMN_NAME LIKE '%sig%' OR COLUMN_NAME LIKE '%token%')
  AND DATA_TYPE IN ('varchar','nvarchar','varbinary','binary')
  AND CHARACTER_MAXIMUM_LENGTH BETWEEN 1 AND 16383;
```

### 3.3 Auth Proxy & Client Runtime Discovery

```bash
# Detect Cloud SQL Auth Proxy v1 (EOL / Non-Compliant) vs v2.14+ (Go 1.24+ PQC-ready)
cloud-sql-proxy --version 2>/dev/null || cloud_sql_proxy --version

# Check Kubernetes deployments/sidecars for legacy gcr.io/cloudsql-docker/gce-proxy (v1) images
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' \
  | grep -iE 'cloudsql|cloud-sql-proxy' | sort | uniq -c
```

### 3.4 Required CBOM Output Fields

`instance_name`, `gcp_project`, `region`, `engine_version`, `mosca_tier`, `ssl_mode`, `server_ca_mode`, `public_ip_enabled`, `tls_min_flag`, `sessions_unencrypted_or_tls12`, `legacy_auth_users_count` (`md5` / `mysql_native_password`), `iam_or_ad_auth_enabled`, `cmek_key`, `kms_protection_level`, `kms_rotation_days`, `auth_proxy_version`, `static_client_certs_count`, `compliance_status`, `open_controls`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovered Finding | Failed Control | Severity | Remediation Action | Blast Radius & Compatibility Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| `sslMode = ALLOW_UNENCRYPTED_AND_ENCRYPTED` | `PQC-T1` | **Critical (P0)** | Patch to `--ssl-mode=ENCRYPTED_ONLY` (all engines) or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` (PG/MySQL only). | **SQL Server rejects `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`**. Changing `sslMode` to/from `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` on MySQL 8.0+ triggers an instance restart. |
| `ssl_min_protocol_version` (PG) or `tls_version` (MySQL) permits TLS 1.2 | `PQC-T1` | **High (P0)** | Patch flag to `ssl_min_protocol_version=TLSv1.3` (PG) or `tls_version=TLSv1.3` (MySQL 8.0.26+/8.4). | **Triggers instance restart.** Breaks older Java 8/11 apps, PHP < 7.4/OpenSSL 1.0.2, Python < 3.7, and legacy BI drivers. |
| Cloud SQL Auth Proxy v1 (`gcr.io/cloudsql-docker/gce-proxy`) in use | `PQC-T3` | **Critical (P0)** | Migrate all sidecars/VMs to `gcr.io/cloud-sql-connectors/cloud-sql-proxy:2.14+` (Go 1.24+ hybrid PQC TLS 1.3). | CLI flag syntax changed between v1 (`-instances=...=tcp:5432`) and v2 (`INSTANCE_CONNECTION_NAME --port=5432`). Test startup scripts in Dev first. |
| `serverCaMode = GOOGLE_MANAGED_INTERNAL_CA` | `PQC-I2` | **Medium (P2)** | Migrate to `GOOGLE_MANAGED_CAS_CA` or `CUSTOMER_MANAGED_CAS_CA` (Private CA). | Direct-IP clients pinning the old internal CA cert must add the new regional CAS CA chain before rotating certs; Auth Proxy v2 handles CA rotation automatically. |
| Non-CMEK instance on Tier 0 / Tier 1 | `PQC-R3`, `PQC-K1` | **High (P1)** | **Caveat:** CMEK is **creation-time only** (`gcloud sql instances patch` cannot add CMEK). Create a new CMEK instance and migrate via Database Migration Service (DMS) or clone/restore. | Requires DNS/Auth Proxy connection-name cutover and brief write freeze during DMS promotion. |
| MySQL `mysql_native_password` or PG `md5` accounts | `PQC-R2`, `PQC-I1` | **High (P1)** | Migrate apps to Cloud IAM DB Auth (`--auto-iam-authn`); convert remaining users to `caching_sha2_password` (MySQL) or `scram-sha-256` (PG). | Legacy MySQL 5.x/early 8.0 drivers fail on `caching_sha2_password`; `ALTER USER ... IDENTIFIED WITH caching_sha2_password BY '...'` is required to regenerate hashes. |
| SQL Server clients passing `TrustServerCertificate=true` | `PQC-T2` | **High (P1)** | Upgrade to ODBC 18+ / `Microsoft.Data.SqlClient` 5.2+, route through Auth Proxy v2, or install CAS CA root cert and set `Encrypt=strict;TrustServerCertificate=false`. | Direct-IP connections will fail if hostname does not match SAN; use Auth Proxy v2 or Private Service Connect DNS. |
| Firewall / NGFW drops hybrid PQC ClientHello | `PQC-T1`, `PQC-T3` | **High (P1)** | Audit VPC egress firewalls/proxies for >1500-byte TLS ClientHello (`X25519MLKEM768`) fragmentation before upgrading Auth Proxy v2.14+. | Sudden connection timeouts on first TLS handshake if deep-packet inspection middleboxes drop fragmented ClientHello frames. |

### 4.2 Compensating Controls for Approved `TRANSITIONAL` States

- **SQL Server Direct Connections:** While Cloud SQL for SQL Server awaits native hybrid `ML-KEM` on the TDS listener (Google Domain 1, end-2027), wrap 100% of traffic inside **Cloud SQL Auth Proxy v2.14+** (which provides mTLS 1.3 + Go 1.24+ hybrid PQC tunnel + IAM authorization) over Private IP / Private Service Connect with zero Public IP.
- **PG/MySQL Direct Connections:** Require `ssl_min_protocol_version=TLSv1.3` / `tls_version=TLSv1.3` over Private IP/PSC with VPC Service Controls until Google enables hybrid `ML-KEM` on direct engine listeners.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Timeline | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/Test PG, MySQL, SQL Server instances | Weeks 1–2 | Auth Proxy v2.14+ deployed; TLS 1.3 flags enabled; driver smoke tests pass; CMEK restore validated. |
| **Wave 1: Tier 2 (Staging/QA)** | Pre-prod & ephemeral databases | Weeks 3–4 | Zero TLS 1.2/unencrypted sessions across 7 days; zero `md5` / `mysql_native_password` logins; CAS CA validated. |
| **Wave 2: Tier 1 (High)** | Operational ERP/CRM/App DBs (3–10 yr) | Q1–Q2 2027 | 100% Auth Proxy v2 or `verify-full` clients; CMEK DMS migration completed for non-CMEK Tier 1 instances. |
| **Wave 3: Tier 0 (Critical)** | Regulated PII/PHI/Financial DBs ($\ge$ 10 yr) | Q1–Q3 2027 | Cloud HSM CMEK active; `ENCRYPTED_ONLY` / `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` enforced; WORM audit sink verified. |

### 5.2 Downtime & Restart Requirements

| Action | Downtime / Restart Behavior |
| :--- | :--- |
| Upgrade Cloud SQL Auth Proxy v1 → v2.14+ | **Zero DB downtime** (rolling application deployment) |
| `gcloud sql instances patch --ssl-mode=ENCRYPTED_ONLY` | **No restart** on PG/SQL Server (verify per engine version); immediately rejects new plaintext logins |
| `gcloud sql instances patch --ssl-mode=TRUSTED_CLIENT_CERTIFICATE_REQUIRED` | **Instance restart** on MySQL 8.0+ (~1–3 min failover on HA); drops clients without client cert or Auth Proxy |
| `gcloud sql instances patch --database-flags=ssl_min_protocol_version=TLSv1.3` (PG) / `tls_version=TLSv1.3` (MySQL) | **Instance restart required** (~1–3 min on HA; ~3–5 min on single-zone) |
| Migrating `serverCaMode` to `GOOGLE_MANAGED_CAS_CA` | **Zero downtime** via two-step CA rotation (download new CA → update direct clients → rotate server cert) |
| Non-CMEK → CMEK migration (new instance via DMS) | **2–5 minutes write cutover** during DMS promotion |

### 5.3 Rollback Procedure

1. **TLS 1.3 Handshake Outage:** Revert the database flag immediately for the affected instance (triggers a ~1–3 min restart; track as 72-hour P1 exception):
   ```bash
   # PostgreSQL rollback to TLS 1.2 floor
   gcloud sql instances patch INSTANCE_NAME --database-flags=ssl_min_protocol_version=TLSv1.2

   # MySQL rollback to TLS 1.2 + 1.3
   gcloud sql instances patch INSTANCE_NAME --database-flags=tls_version=TLSv1.2,TLSv1.3
   ```
2. **mTLS / Client Cert Outage (PG/MySQL):** Downgrade `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` back to `ENCRYPTED_ONLY` (never `ALLOW_UNENCRYPTED_AND_ENCRYPTED`).
3. **Auth Proxy v2 Sidecar Regression:** Roll back Kubernetes Deployment revision (`kubectl rollout undo deploy/<app>`) if flag syntax failed, fix CLI flags, and redeploy.

### 5.4 Change-Window Checklist

- [ ] 7-day telemetry confirms 0 plaintext and 0 TLS 1.2 client sessions.
- [ ] All Auth Proxy v1 instances replaced with `cloud-sql-proxy:2.14+` (`--auto-iam-authn` where supported).
- [ ] SQL Server instances confirmed to use `ENCRYPTED_ONLY` (not `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`).
- [ ] Cloud SQL service agent (`service-<PROJECT_NUMBER>@gcp-sa-cloud-sql.iam.gserviceaccount.com`) holds `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the regional CMEK key.
- [ ] Pre-change on-demand backup completed (`gcloud sql backups create --instance=INSTANCE_NAME`).

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision Regional Cloud HSM CMEK with Rotation (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
PROJECT_ID="your-gcp-project"
PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
REGION="us-central1"
KEYRING="cloudsql-pqc-kr"
KEY_NAME="cloudsql-tier0-cmek"

gcloud kms keyrings create "${KEYRING}" --project="${PROJECT_ID}" --location="${REGION}"

gcloud kms keys create "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --purpose="encryption" \
  --protection-level="hsm" \
  --rotation-period="90d" \
  --next-rotation-time="$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)"

# Create Cloud SQL service identity (idempotent) and bind KMS permission
gcloud beta services identity create --service=sqladmin.googleapis.com --project="${PROJECT_ID}"

gcloud kms keys add-iam-policy-binding "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-cloud-sql.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

### Task 2: Provision New CMEK-Enabled Cloud SQL Instance (or Target for Non-CMEK Cutover) (`PQC-R1`, `PQC-R3`, `PQC-I2`)

```bash
KMS_KEY="projects/${PROJECT_ID}/locations/${REGION}/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"

# Example: Cloud SQL for PostgreSQL 16 (Enterprise Plus, CMEK, Regional CAS CA, Private IP only, TLS 1.3)
gcloud sql instances create prod-pg-tier0 \
  --project="${PROJECT_ID}" \
  --database-version="POSTGRES_16" \
  --edition="ENTERPRISE_PLUS" \
  --tier="db-perf-optimized-N-8" \
  --region="${REGION}" \
  --availability-type="REGIONAL" \
  --no-assign-ip \
  --network="projects/${PROJECT_ID}/global/networks/prod-vpc" \
  --disk-encryption-key-name="${KMS_KEY}" \
  --ssl-mode="ENCRYPTED_ONLY" \
  --server-ca-mode="GOOGLE_MANAGED_CAS_CA" \
  --database-flags="ssl_min_protocol_version=TLSv1.3,password_encryption=scram-sha-256,cloudsql.iam_authentication=on,cloudsql.enable_pgaudit=on,pgaudit.log=ddl,role"
```

### Task 3: Harden Existing Instances by Engine (`PQC-T1`, `PQC-I1`, `PQC-I2`)

```bash
# 1. PostgreSQL: Enforce TLS 1.3, SCRAM-SHA-256, IAM Auth, CAS CA, and mTLS/Encrypted-Only
#    Note: Use ENCRYPTED_ONLY if apps connect via Auth Proxy v2 + direct verify-full;
#    use TRUSTED_CLIENT_CERTIFICATE_REQUIRED to block all non-mTLS / non-Proxy traffic.
gcloud sql instances patch prod-pg-existing \
  --project="${PROJECT_ID}" \
  --ssl-mode="TRUSTED_CLIENT_CERTIFICATE_REQUIRED" \
  --server-ca-mode="GOOGLE_MANAGED_CAS_CA" \
  --database-flags="ssl_min_protocol_version=TLSv1.3,password_encryption=scram-sha-256,cloudsql.iam_authentication=on,cloudsql.enable_pgaudit=on"

# 2. MySQL 8.0/8.4: Enforce TLS 1.3, IAM Auth, CAS CA, and mTLS
gcloud sql instances patch prod-mysql-existing \
  --project="${PROJECT_ID}" \
  --ssl-mode="TRUSTED_CLIENT_CERTIFICATE_REQUIRED" \
  --server-ca-mode="GOOGLE_MANAGED_CAS_CA" \
  --database-flags="tls_version=TLSv1.3,cloudsql_iam_authentication=on"

# 3. SQL Server: Enforce ENCRYPTED_ONLY (TRUSTED_CLIENT_CERTIFICATE_REQUIRED is unsupported) & CAS CA
gcloud sql instances patch prod-mssql-existing \
  --project="${PROJECT_ID}" \
  --ssl-mode="ENCRYPTED_ONLY" \
  --server-ca-mode="GOOGLE_MANAGED_CAS_CA"
```

> **Warning on `--database-flags`:** `gcloud sql instances patch --database-flags=...` replaces the entire flag list. Always inspect existing flags first (`gcloud sql instances describe INSTANCE --format="value(settings.databaseFlags)"`) and include all existing operational flags in the command—or manage them declaratively in Terraform.

**Terraform Example (`google_sql_database_instance`):**

```hcl
resource "google_sql_database_instance" "prod_pg" {
  name                = "prod-pg-tier0"
  database_version    = "POSTGRES_16"
  region              = var.region
  encryption_key_name = google_kms_crypto_key.cloudsql_cmek.id

  settings {
    tier              = "db-perf-optimized-N-8"
    edition           = "ENTERPRISE_PLUS"
    availability_type = "REGIONAL"

    ip_configuration {
      ipv4_enabled    = false
      private_network = var.vpc_id
      ssl_mode        = "TRUSTED_CLIENT_CERTIFICATE_REQUIRED"
      server_ca_mode  = "GOOGLE_MANAGED_CAS_CA"
    }

    database_flags { name = "ssl_min_protocol_version"; value = "TLSv1.3" }
    database_flags { name = "password_encryption";      value = "scram-sha-256" }
    database_flags { name = "cloudsql.iam_authentication"; value = "on" }
    database_flags { name = "cloudsql.enable_pgaudit";  value = "on" }
  }
}
```

### Task 4: Upgrade Auth Proxy v2 Sidecar & Eliminate Legacy Password Hashes (`PQC-T3`, `PQC-R2`, `PQC-I1`)

```yaml
# Kubernetes sidecar snippet: Cloud SQL Auth Proxy v2.14+ (Go 1.24+ hybrid PQC TLS 1.3)
containers:
  - name: cloud-sql-proxy
    image: gcr.io/cloud-sql-connectors/cloud-sql-proxy:2.14.3@sha256:<PINNED_DIGEST>
    args:
      - "--structured-logs"
      - "--private-ip"
      - "--auto-iam-authn"
      - "--port=5432"
      - "your-gcp-project:us-central1:prod-pg-tier0"
```

```sql
-- MySQL: upgrade legacy SHA-1 users to caching_sha2_password
ALTER USER 'app_legacy'@'%' IDENTIFIED WITH caching_sha2_password BY '<rotated-secret>';

-- PostgreSQL: re-hash any remaining native users with SCRAM-SHA-256
SET password_encryption = 'scram-sha-256';
ALTER ROLE app_breakglass WITH PASSWORD '<rotated-secret>';
```

### Task 5: Verification Commands Proving Compliance

```bash
# 1. Confirm SSL mode, CAS CA mode, CMEK, and TLS 1.3 flags
gcloud sql instances describe prod-pg-tier0 --project="${PROJECT_ID}" \
  --format="yaml(settings.ipConfiguration.sslMode,settings.ipConfiguration.serverCaMode,settings.ipConfiguration.ipv4Enabled,diskEncryptionConfiguration.kmsKeyName,settings.databaseFlags)"

# 2. Negative test: verify TLS 1.2 direct handshake is REJECTED (PG example via private bastion)
openssl s_client -connect <PRIVATE_IP>:5432 -starttls postgres -tls1_2 </dev/null 2>&1 \
  | grep -E 'alert protocol version|no protocols available|Protocol'
# Expected: handshake failure / protocol version alert.

# 3. Positive test: verify TLS 1.3 succeeds and live sessions show 100% TLSv1.3
openssl s_client -connect <PRIVATE_IP>:5432 -starttls postgres -tls1_3 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Verify return code'

# 4. Audit zero remaining legacy auth users (PG / MySQL)
# PG:    SELECT COUNT(*) FROM pg_authid WHERE rolpassword LIKE 'md5%';          -- Expect 0
# MySQL: SELECT COUNT(*) FROM mysql.user WHERE plugin='mysql_native_password';  -- Expect 0
```

---

## 7. Database User & Application Team FAQ

**Q1: Will enforcing TLS 1.3 or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` cause downtime?**  
Patching `ssl_min_protocol_version=TLSv1.3` (PostgreSQL) or `tls_version=TLSv1.3` (MySQL)—and switching MySQL 8.0+ to `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`—triggers an instance restart (~1–3 minutes failover on HA instances). We schedule these strictly during approved maintenance windows after verifying 0 legacy clients in telemetry.

**Q2: We run Cloud SQL Auth Proxy v1 (`cloud_sql_proxy`). Why must we upgrade to v2?**  
Auth Proxy v1 is end-of-life and built on legacy Go toolchains lacking hybrid post-quantum TLS 1.3 (`X25519MLKEM768`). Auth Proxy v2.14+ automatically negotiates TLS 1.3 with hybrid PQC key exchange, supports `--auto-iam-authn` seamlessly, and handles CAS CA rotation automatically without client cert files.

**Q3: Why is our SQL Server instance set to `ENCRYPTED_ONLY` instead of `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`?**  
Cloud SQL for SQL Server does not support client-certificate mTLS at the SQL Server engine level (`TRUSTED_CLIENT_CERTIFICATE_REQUIRED` returns an API error). Instead, we enforce `ENCRYPTED_ONLY` on the instance and require **Cloud SQL Auth Proxy v2** (which provides mTLS 1.3 + IAM authorization outside the TDS stream) or `Encrypt=strict;TrustServerCertificate=false` over Private IP/PSC.

**Q4: Do our JDBC / ODBC / Python connection strings need to change?**  
- If using **Cloud SQL Auth Proxy v2**: Connect to `127.0.0.1:<port>` (no cert files needed). For PG/MySQL with `--auto-iam-authn`, remove the static password.
- If connecting **directly** (without Auth Proxy):
  - **PostgreSQL:** `sslmode=verify-full&sslrootcert=/etc/ssl/cloudsql-ca.pem`
  - **MySQL:** `sslMode=VERIFY_IDENTITY&trustCertificateKeyStoreUrl=...`
  - **SQL Server:** `Encrypt=strict;TrustServerCertificate=false;` (ODBC 18+ / `Microsoft.Data.SqlClient` 5.2+)

**Q5: What happens to our existing database data and automated backups?**  
All Cloud SQL disks and backups are already encrypted with quantum-resilient **AES-256**. No data rewrite is needed for CMEK-enabled instances. Only Tier 0/1 instances originally created *without* CMEK require a one-time DMS migration to a new CMEK-enabled instance because Cloud SQL does not allow enabling CMEK in-place.

**Q6: How does TLS 1.3 + hybrid PQC affect query latency?**  
TLS 1.3 reduces connection handshake round trips compared to TLS 1.2, and hybrid `ML-KEM` adds less than **0.5 ms** to new connection setup with zero overhead on steady-state queries over pooled connections.

**Q7: Our application logs `Access denied` or `SSL connection error` after the upgrade — what should we check?**  
1. **`protocol version` / `TLS handshake failed`:** Upgrade your app runtime/driver (Java 21+, OpenSSL 3.x, ODBC 18+, Connector/J 8.4+).
2. **`caching_sha2_password` / `SCRAM` auth error:** Upgrade your MySQL/PG client library or switch to Auth Proxy v2 with `--auto-iam-authn`.
3. **`certificate verify failed` after CAS CA migration:** Download the new regional CAS CA certificate bundle (`gcloud sql ssl-certs` / Console) or migrate to Auth Proxy v2 so certificates rotate automatically.

---

## See Also

- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP AlloyDB for PostgreSQL](alloydb.md)
- [SOP: GCP Cloud Spanner](spanner.md)
- [SOP: GCP Cloud Bigtable](bigtable.md)
- [SOP: GCP Cloud Firestore](firestore.md)
