---
type: Runbook
title: "SOP: Azure SQL (SQL Database, Managed Instance & SQL on Azure VMs) — Post-Quantum Cryptography (PQC) Migration"
description: "All three Microsoft Azure SQL deployment models: Azure SQL Database (Single DB, Elastic Pool, Hyperscale), Azure SQL Managed Instance (SQL MI), and SQL Server on Azure Virtual Machines (IaaS). *(For deep."
tags: [pqc, security, cryptography, sop, azure, azure-sql, sql-managed-instance, tds-8, tls-1.3, aes-256-cmk, managed-hsm, always-encrypted]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Azure SQL (SQL Database, Managed Instance & SQL on Azure VMs) — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-AZ-SQL-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All three Microsoft Azure SQL deployment models: **Azure SQL Database** (Single DB, Elastic Pool, Hyperscale), **Azure SQL Managed Instance (SQL MI)**, and **SQL Server on Azure Virtual Machines (IaaS)**. *(For deep OS/engine-level Windows/Linux SQL Server hardening, also reference [SOP: Microsoft SQL Server (On-Premises & IaaS)](../enterprise/sql-server.md).)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Azure SQL is uniquely positioned in the Azure data portfolio for Post-Quantum Cryptography because **Azure SQL Database and Azure SQL Managed Instance support GA AES-256 symmetric Customer-Managed Keys (`oct-HSM`) for Transparent Data Encryption (TDE)** in Azure Key Vault Managed HSM—allowing organizations to reach **`COMPLIANT`** for `PQC-K1` (quantum-resilient symmetric key wrapping) *today*, without waiting for `ML-KEM` KMS support.

### Shared Responsibility Matrix (PQC Scope)

| Layer | Azure SQL Database / SQL MI (PaaS) | SQL Server on Azure VMs (IaaS) |
| :--- | :--- | :--- |
| **Client-to-Server Transit (TLS 1.3 & TDS 8.0)** | **Microsoft:** Operates TLS 1.3 / TDS 8.0 gateway & cert rotation; rolls out SymCrypt hybrid `X25519MLKEM768` under QSP 2029.<br>**Customer:** Enforces `minimalTlsVersion=1.2` floor, upgrades drivers to TDS 8.0 (`Encrypt=Strict`), deploys Private Link / VNet isolation. | **Microsoft:** Hypervisor & Azure virtual network fabric.<br>**Customer:** OS upgrades (Windows Server 2025 / RHEL 9+), SymCrypt PQC group policy, SQL Server 2022+ `Force Strict Encryption` (TDS 8.0 + TLS 1.3), automated PKI leaf cert rotation. |
| **Data at Rest (TDE & Backups)** | **Microsoft:** AES-256 TDE engine & encrypted storage/backups.<br>**Customer:** Configures **AES-256 `oct-HSM` CMK** in Azure Key Vault Managed HSM (or `RSA-HSM` 4096 interim) with auto-rotation. | **Customer:** Enforces AES-256 TDE (`AES_256` DEK, eliminating `AES_128`/`TRIPLE_DES`), EKM provider backed by Azure Key Vault Managed HSM, Azure Disk Encryption / Encryption at Host, encrypted `.bak` files. |
| **Column / In-Use Encryption** | **Microsoft:** Provides VBS / Intel SGX Secure Enclave compute.<br>**Customer:** Configures **Always Encrypted with Secure Enclaves** (`AEAD_AES_256_CBC_HMAC_SHA_256`) and Key Vault/Managed HSM CMK. | **Customer:** Configures Always Encrypted (with VBS enclaves on WS2022/2025), manages CMK in Key Vault/Managed HSM, eliminates legacy `ENCRYPTBYASYMKEY` / `TRIPLE_DES` cell-level encryption. |
| **Authentication & Identity** | **Microsoft:** Entra ID token issuance & QSP `ML-DSA` roadmap.<br>**Customer:** Enables Entra-only authentication (`ad-only-auth enable`), removes SQL logins. | **Customer:** Enables Microsoft Entra ID auth (SQL Server 2022+ with Azure Extension) or hardened Kerberos AES-256, disables mixed-mode static `sa` / SQL logins. |

### December 2026 Microsoft PQC Readiness Snapshot
- **Microsoft Quantum Safe Program (QSP 2029) & SymCrypt:** Microsoft accelerated QSP to **2029**. **SymCrypt** (native to Windows Server 2025 Schannel/CNG and Azure Linux SymCrypt-OpenSSL) supports NIST FIPS 203 (`ML-KEM`) and FIPS 204 (`ML-DSA`), including hybrid TLS 1.3 (`X25519MLKEM768`). On **SQL Server 2022/2025 on Windows Server 2025 Azure VMs**, enabling TDS 8.0 (`Force Strict Encryption`) + Windows Server 2025 PQC TLS groups enables **true end-to-end hybrid PQC TLS 1.3 today**.
- **TDS 8.0 & TLS 1.3 Nuance on PaaS:** Legacy TDS 7.x performs plaintext pre-login negotiation *before* starting TLS, which prevents clean TLS 1.3 negotiation. **TDS 8.0 (`Encrypt=Strict`)** executes the TLS 1.3 handshake *before* any TDS bytes are sent (RFC-compliant TLS). **Important Platform Caveat:** While Azure SQL Database and SQL Managed Instance natively support TLS 1.3 over TDS 8.0, the Azure control plane's `minimalTlsVersion` toggle still caps at **`1.2`** (no server-side `1.3`-only toggle yet on PaaS). Therefore, PaaS `PQC-T1` compliance requires **client-side `Encrypt=Strict` (TDS 8.0 + TLS 1.3)** combined with **Private Link** (`publicNetworkAccess=Disabled`) as an approved **`TRANSITIONAL`** bridge until Microsoft exposes server-side TLS 1.3 / hybrid `ML-KEM` enforcement.
- **GA AES-256 Symmetric CMK (`oct-HSM`) for TDE:** Azure SQL Database and SQL Managed Instance support **256-bit symmetric AES keys (`oct-HSM`)** in **Azure Key Vault Managed HSM** (FIPS 140-3 Level 3) as the TDE protector—eliminating RSA key wrapping completely and achieving **`COMPLIANT`** for `PQC-K1` today!

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | **SQL on Azure VM (WS2025):** `Force Strict Encryption` (TDS 8.0) + TLS 1.3 + hybrid `X25519MLKEM768`.<br>**Azure SQL DB/MI:** TDS 8.0 (`Encrypt=Strict`) + TLS 1.3 + Azure PaaS hybrid `ML-KEM` (post-QSP rollout). | **Azure SQL DB/MI:** `minimalTlsVersion=1.2` floor + all clients enforcing **TDS 8.0 (`Encrypt=Strict`)** negotiating TLS 1.3 + **Private Link** (`publicNetworkAccess=Disabled`) + QSP 2029 roadmap tracked. | `minimalTlsVersion` set to `None`/`1.0`/`1.1`; clients connecting over TDS 7.x / TLS 1.2 without migration plan; plaintext connections on SQL VMs; public endpoint open to `0.0.0.0/0` or `AllowAzureServices`. |
| **PQC-T2** | **Certificate Validation** | `Encrypt=Strict` (or `Encrypt=Mandatory;TrustServerCertificate=False`) with full CA & hostname validation across all clients. | Same as Compliant (no transitional exception for MitM bypass). | `TrustServerCertificate=True`, `Encrypt=Optional`/`False`, or custom DNS aliases breaking hostname validation without `HostNameInCertificate`. |
| **PQC-T3** | **Client Drivers & SDKs** | ODBC Driver 18.3+, OLE DB Driver 19.3+, `Microsoft.Data.SqlClient` 5.2+/6.x, JDBC 12.6+ on WS2025 / OpenSSL 3.5+ / JDK 24+ negotiating TDS 8.0 + hybrid `ML-KEM`. | ODBC Driver 18.1+, OLE DB Driver 19.2+, `Microsoft.Data.SqlClient` 5.1+, JDBC 12.2+ (JDK 21+), `sqlcmd` (Go) negotiating TDS 8.0 + TLS 1.3. | `System.Data.SqlClient` (legacy/deprecated), ODBC Driver 17 or older, SQLNCLI (SNAC), OLE DB 18, JDBC < 12.2, legacy SSIS/SSRS connectors lacking TDS 8.0. |
| **PQC-T4** | **East-West & Replication** | Active Geo-Replication, Failover Groups, MI Link, and Always On AGs over hybrid PQC TLS 1.3 (or Azure quantum-protected backbone) on Private VNet. | Managed Geo-Replication/Failover Groups over Azure private backbone; SQL VM Always On AG endpoints enforcing `ENCRYPTION = REQUIRED ALGORITHM AES` (AES-256) + TLS 1.3 over isolated VNet. | SQL VM AG/Mirroring endpoints using `RC4` or unencrypted; Linked Servers using `Encrypt=Optional` or legacy OLE DB 18. |
| **PQC-T5** | **External B2B Feeds** | ADF / Fabric / SFTP (`mlkem768x25519-sha256`) or Private Link Azure Storage `BULK INSERT` over TLS 1.3; zero RSA PGP files. | Modern ECDH SFTP / ADF TLS 1.3 staging with short TTL and PGP retirement plan. | `bcp` / SSIS / ADF pipelines ingesting RSA-2048 PGP files or TLS 1.2 FTPS. |
| **PQC-R1** | **Storage & TDE Cipher** | TDE enabled on 100% of user DBs & `tempdb` using **AES-256** (`key_algorithm='AES'`, `key_length=256`). | None — AES-256 TDE is universally supported across all Azure SQL models. | TDE disabled, SQL VM databases using `AES_128`, `AES_192`, or `TRIPLE_DES_3KEY`, or unencrypted SQL VM OS/data/tempdb disks. |
| **PQC-R2** | **Hashing & Integrity** | `HASHBYTES('SHA2_512', ...)` / `SHA2_256` for integrity; Entra ID auth (zero legacy hashes). | `SHA2_256` where `SHA2_512` is not configurable. | `HASHBYTES('MD5', ...)`, `MD2`/`MD4`/`SHA`/`SHA1` used for security checksums or password hashing, or legacy `PWDENCRYPT`. |
| **PQC-R3** | **Backups & Archives** | Automated AES-256 TDE backups wrapped by **AES-256 `oct-HSM` CMK**; LTR backups & SQL VM `.bak` files encrypted with AES-256 (`ENCRYPTION (ALGORITHM = AES_256, ...)`) in WORM Immutable Blob Storage. | Automated AES-256 backups protected by `RSA-HSM` 4096 CMK inside Managed HSM / Key Vault Premium + WORM retention with migration plan to `oct-HSM`. | Unencrypted `.bak`/`.bacpac` exports in Blob Storage, `AES_128` backup encryption, or RSA-2048-wrapped multi-year LTR archives. |
| **PQC-R4** | **Column Encryption (Always Encrypted)** | **Always Encrypted with Secure Enclaves** (VBS/SGX) using `AEAD_AES_256_CBC_HMAC_SHA_256` with CMK in Managed HSM (`oct-HSM`/PQC track) for Tier-0 PII/PHI. | Always Encrypted with Secure Enclaves using `RSA-HSM` 3072/4096 CMK in Azure Key Vault Premium / Managed HSM queued for KEK upgrade. | Legacy T-SQL `ENCRYPTBYKEY` using `TRIPLE_DES`/`AES_128`, `ENCRYPTBYASYMKEY` (direct RSA column encryption), or plaintext Tier-0 regulated data where CLE is mandated. |
| **PQC-K1** | **KEK Wrapping (TDE CMK)** | **Azure SQL DB / MI:** **GA AES-256 symmetric CMK (`oct-HSM`)** in Azure Key Vault Managed HSM (quantum-resilient symmetric KEK!). | **Tier 0/1 interim:** `RSA-HSM` 4096-bit (3072 min) CMK in Key Vault Premium / Managed HSM with auto-rotation.<br>**Tier 2:** Azure Service-Managed TDE. | `RSA` 2048-bit TDE protector, software-only RSA keys for Tier 0, SQL VM TDE cert backed by local unbacked Service Master Key without EKM/HSM, or no purge protection. |
| **PQC-K2** | **KMS / HSM Readiness** | **Azure Key Vault Managed HSM** (FIPS 140-3 Level 3) running `oct-HSM` AES-256 keys on Microsoft QSP 2029 roadmap. | Azure Key Vault Premium (`RSA-HSM`) with migration plan to Managed HSM `oct-HSM` for Tier-0 DBs. | Software-only vaults for Tier 0, or on-host `.cer`/`.pvk` files stored on the same SQL VM disk as `.mdf`/`.bak`. |
| **PQC-K3** | **Automated Key Rotation** | Automated TDE CMK rotation (`--auto-rotation-enabled true`) + Key Vault rotation policy ($\le$ 365 days; $\le$ 90 days Tier-0) using envelope re-wrap; tested geo-restore / PITR. | Semi-automated annual CMK rotation via `az sql server tde-key set` / `az sql mi tde-key set` with tested restore runbook. | Never-rotated TDE protector, missing old key versions needed for LTR restore, or disabled auto-rotation with expired keys. |
| **PQC-K4** | **BYOK Import Path** | HSM-to-HSM AES-KWP or `ML-KEM` key transfer into Managed HSM. | Offline RSA-4096 OAEP-SHA256 BYOK import ceremony into Managed HSM / Key Vault Premium. | Keys transferred over plaintext/TLS 1.2, RSA-2048 import wrapper, or shared across Prod/Non-Prod. |
| **PQC-I1** | **Database Authentication** | Microsoft Entra-only authentication (`ad-only-auth enable`) using Managed Identities across SQL DB, SQL MI, and SQL 2022+ VMs. | Entra ID enabled alongside locked-down break-glass SQL login rotated $\le$ 90 days in Key Vault. | Mixed-mode SQL logins for apps, shared `sa` / server admin passwords, or unrotated SQL credentials in connection strings. |
| **PQC-I2** | **PKI & Certificates** | SQL VMs: automated ACME/EST/Key Vault VM Extension cert rotation ($\le$ 90 days) ready for `ML-DSA`. PaaS: automated OS/client trust store management. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs on SQL VMs; updated DigiCert G2 / Microsoft RSA Root CA 2017 trust stores for PaaS. | Multi-year manual self-signed certs on SQL VMs, SHA-1 certs, or undocumented cert pinning. |
| **PQC-I3** | **Artifacts & Pipelines** | DACPACs, SQLCLR assemblies, SSIS packages, and driver installers signed via automated CI/CD (Notation/Authenticode SHA-384+ on `ML-DSA` track). | Signed with ECDSA P-384 / RSA-3072 Authenticode; `CLR STRICT SECURITY = 1` enforced on SQL VMs/MI. | Unsigned SQLCLR assemblies (`TRUSTWORTHY ON`), SHA-1 Authenticode signatures, or unverified driver downloads. |
| **PQC-I4** | **Audit Logs** | Azure SQL Auditing enabled to Immutable Blob Storage (WORM) / Log Analytics + **Azure SQL Ledger** (SHA-256 digest stored in Immutable Storage / Confidential Ledger) for Tier-0 tamper-evidence. | Azure SQL Auditing streamed to WORM-locked Blob Storage with retention matching SLA. | Auditing disabled, mutable log containers, or local-only SQL VM audit files. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Connection strings (`Encrypt=Strict`) externalized in Key Vault / App Config; automated Resource Graph + DMV CBOM. | Quarterly CBOM audit; partial config externalization. | Hard-coded `TrustServerCertificate=True`, `Encrypt=False`, or embedded `System.Data.SqlClient`. |
| **PQC-A2** | **Schema & Buffer Sizing** | Columns storing X.509 certs, public keys, JWTs, or signatures sized as `VARBINARY(MAX)` or `NVARCHAR(MAX)` ($\ge$ 16 KB). | Audited and ticketed for expansion before `ML-DSA`/`SLH-DSA` rollout. | `VARBINARY(2048)` / `VARCHAR(1024)` columns truncating PQC certs/signatures. |
| **PQC-A3** | **Vendor Governance** | QSP 2029 tracked quarterly; ERP/BI/ISV apps audited for `Microsoft.Data.SqlClient` / ODBC 18+ TDS 8.0 compliance. | Key ISVs queried on TDS 8.0 and SymCrypt PQC timelines. | Renewing ISV apps permanently locked to `System.Data.SqlClient` or SQLNCLI. |

---

## 3. Phase 1: Discovery (How to Identify)

### Step 1.1: Fleet-Wide Discovery via Azure Resource Graph (KQL)
Inventory every Azure SQL logical server, Managed Instance, and SQL Server on Azure VM (via `Microsoft.SqlVirtualMachine/sqlVirtualMachines`):

```bash
az graph query -q "
Resources
| where type in~ ('microsoft.sql/servers', 'microsoft.sql/managedinstances', 'microsoft.sqlvirtualmachine/sqlvirtualmachines')
| extend
    minTls = tostring(properties.minimalTlsVersion),
    publicAccess = tostring(properties.publicNetworkAccess),
    entraOnly = tostring(properties.administrators.azureADOnlyAuthentication),
    identityType = tostring(identity.type),
    sqlVersion = tostring(properties.sqlImageOffer)
| project subscriptionId, resourceGroup, type, name, location, minTls, publicAccess, entraOnly, identityType, sqlVersion
| order by type asc, subscriptionId asc
" --first 1000 -o table
```

### Step 1.2: Audit TDE Protectors (CMK Type, `oct-HSM` vs. `RSA`, Auto-Rotation) (`az` CLI)
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "ResourceType,RG,ServerOrMI,KeyType,KeyUri,AutoRotation" > azsql_tde_cbom.csv

# 1. Azure SQL Logical Servers
az sql server list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG SRV; do
  INFO=$(az sql server tde-key show -g "$RG" -s "$SRV" \
    --query "[serverKeyType, uri, autoRotationEnabled]" -o tsv 2>/dev/null || echo "ServiceManaged none false")
  echo "SQL_DB_SERVER,$RG,$SRV,$(echo "$INFO" | tr '\t' ',')" >> azsql_tde_cbom.csv
done

# 2. Azure SQL Managed Instances
az sql mi list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG MI; do
  INFO=$(az sql mi tde-key show -g "$RG" -n "$MI" \
    --query "[serverKeyType, uri, autoRotationEnabled]" -o tsv 2>/dev/null || echo "ServiceManaged none false")
  echo "SQL_MI,$RG,$MI,$(echo "$INFO" | tr '\t' ',')" >> azsql_tde_cbom.csv
done

column -t -s, azsql_tde_cbom.csv
```

### Step 1.3: In-Database Discovery (TDS 8.0 Sessions, TDE Cipher, Legacy Cell Crypto & Schema Sizing)
Run these T-SQL queries across Azure SQL DB, SQL MI, and SQL Server on Azure VMs:

```sql
-- 1. Identify active connections NOT using TDS 8.0 (0x08000001) or unencrypted
SELECT
    s.login_name,
    s.program_name,
    s.host_name,
    c.encrypt_option,
    FORMAT(c.protocol_version, 'X8') AS tds_hex_version,
    CASE
        WHEN c.encrypt_option = 'FALSE' THEN 'NON_COMPLIANT_PLAINTEXT'
        WHEN c.protocol_version >= 0x08000000 THEN 'TDS_8_0_TLS13_READY'
        ELSE 'LEGACY_TDS_7X_NEEDS_DRIVER_UPGRADE'
    END AS pqc_transit_status,
    COUNT(*) AS session_count
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON c.session_id = s.session_id
WHERE s.is_user_process = 1
GROUP BY s.login_name, s.program_name, s.host_name, c.encrypt_option, c.protocol_version
ORDER BY pqc_transit_status, session_count DESC;

-- 2. Audit TDE encryption state, algorithm, key length, and encryptor type (SQL MI / SQL VM / SQL DB)
SELECT
    DB_NAME(database_id) AS db_name,
    encryption_state, -- 3 = Encrypted
    key_algorithm,    -- Must be AES
    key_length,       -- Must be 256 (128/192 is NON-COMPLIANT)
    encryptor_type    -- CERTIFICATE / ASYMMETRIC KEY / SYMMETRIC KEY (oct-HSM)
FROM sys.dm_database_encryption_keys;

-- 3. Detect legacy cell-level symmetric/asymmetric keys & Always Encrypted column master keys
SELECT name, algorithm_desc, key_length
FROM sys.symmetric_keys
WHERE name NOT LIKE '##MS_%';

SELECT name, key_store_provider_name, key_path, allow_enclave_computations
FROM sys.column_master_keys;

-- 4. Detect legacy MD5/SHA1/DES/RC4 in T-SQL modules (PQC-R2 / PQC-R4)
SELECT OBJECT_SCHEMA_NAME(object_id) AS schema_name, OBJECT_NAME(object_id) AS object_name
FROM sys.sql_modules
WHERE definition LIKE '%HASHBYTES%MD5%'
   OR definition LIKE '%HASHBYTES%SHA1%'
   OR definition LIKE '%TRIPLE_DES%'
   OR definition LIKE '%AES_128%'
   OR definition LIKE '%ENCRYPTBYASYMKEY%';

-- 5. Schema Audit for PQC-A2: Small columns storing certs, public keys, or signatures
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE (COLUMN_NAME LIKE '%cert%' OR COLUMN_NAME LIKE '%pubkey%' OR COLUMN_NAME LIKE '%public_key%'
       OR COLUMN_NAME LIKE '%signature%' OR COLUMN_NAME LIKE '%x509%' OR COLUMN_NAME LIKE '%jwks%')
  AND DATA_TYPE IN ('varchar', 'nvarchar', 'varbinary', 'char', 'nchar', 'binary')
  AND CHARACTER_MAXIMUM_LENGTH > 0
  AND CHARACTER_MAXIMUM_LENGTH < 16384;
```

### Step 1.4: CBOM Checklist
- [ ] Deployment model (SQL DB / Hyperscale / SQL MI / SQL VM), Mosca Tier, SQL Engine version
- [ ] `minimalTlsVersion`, `publicNetworkAccess`, Private Endpoint status, firewall rules (`AllowAzureServices` must be disabled!)
- [ ] Distinct `program_name` + TDS protocol version (`0x08000001` vs. `0x74000004`) from `sys.dm_exec_connections`
- [ ] TDE protector type (`ServiceManaged` vs. `AzureKeyVault`), Key Vault SKU (Managed HSM vs. Premium), key type (**`oct-HSM` AES-256** vs. `RSA-HSM` 4096 vs. `RSA` 2048), `autoRotationEnabled`
- [ ] Entra-only auth (`azureADOnlyAuthentication`) and count of remaining SQL logins
- [ ] Always Encrypted column master keys & enclave status (VBS / SGX)

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Gap | Failed Control | Severity | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `minimalTlsVersion` < `1.2` or clients on TDS 7.x (`protocol_version < 0x08000000`) | `PQC-T1`, `PQC-T3` | **Critical (P0)** | Set `minimalTlsVersion=1.2`; upgrade drivers to ODBC 18+ / OLE DB 19+ / `Microsoft.Data.SqlClient` 5.1+ / JDBC 12.2+; flip connection strings to **`Encrypt=Strict`** (TDS 8.0 + TLS 1.3). On SQL 2022+ VMs, enable `Force Strict Encryption`. |
| Clients using `TrustServerCertificate=True` or `Encrypt=False` | `PQC-T2` | **Critical (P0)** | Remove `TrustServerCertificate=True`; enforce `Encrypt=Strict` (which implicitly forbids `TrustServerCertificate=True`!). |
| Tier-0/1 Azure SQL DB/MI using Service-Managed TDE or `RSA` 2048/3072/4096 CMK | `PQC-K1` | **High (P1)** | Provision **Azure Key Vault Managed HSM** with an **`oct-HSM` 256-bit AES key** and configure as the TDE protector with `--auto-rotation-enabled true` to achieve full **`COMPLIANT`** status on `PQC-K1`! |
| SQL VM database using `AES_128` TDE or unencrypted | `PQC-R1` | **Critical (P0)** | Rotate DEK with `ALTER DATABASE <db> SET ENCRYPTION ON` / `REGENERATE WITH ALGORITHM = AES_256` backed by Managed HSM EKM. |
| SQL logins active on Tier-0/1 servers | `PQC-I1` | **High (P1)** | Migrate apps to Entra Managed Identities (`CREATE USER [mi] FROM EXTERNAL PROVIDER`), then run `az sql server ad-only-auth enable` / `az sql mi ad-only-auth enable`. |
| Tier-0 PII/PHI lacks column-level protection | `PQC-R4` | **High (P1)** | Enable **Always Encrypted with VBS/SGX Secure Enclaves** (`AEAD_AES_256_CBC_HMAC_SHA_256`) backed by Key Vault Managed HSM. |

### Blast Radius & Compatibility Analysis
1. **`Encrypt=Strict` (TDS 8.0) Breakage Profile:**
   - Setting `Encrypt=Strict` **rejects** `TrustServerCertificate=True` (driver throws an immediate configuration error) and **requires TLS 1.3** (on Windows, requires **Windows Server 2022+** or Windows 11; Windows Server 2019 Schannel lacks TLS 1.3 and will fail `Encrypt=Strict`!).
   - **`System.Data.SqlClient` (Legacy .NET):** Does **not** support TDS 8.0 or TLS 1.3 strict mode. Applications must migrate NuGet packages to **`Microsoft.Data.SqlClient` 5.2+ / 6.x**.
   - **Custom DNS CNAMEs:** If an app connects to `sqldb.corp.internal` (CNAME to `myserver.database.windows.net`), `Encrypt=Strict` fails hostname validation unless the connection string sets `HostNameInCertificate=*.database.windows.net` (or preferably connects directly to the Azure FQDN resolved via `privatelink.database.windows.net`).
2. **Managed HSM `oct-HSM` AES-256 TDE Nuances:**
   - `oct-HSM` symmetric CMK for TDE requires **Azure Key Vault Managed HSM** (single-tenant FIPS 140-3 Level 3) and **User-Assigned Managed Identity (UAMI)** or System-Assigned Managed Identity with the `Managed HSM Crypto Service Encryption User` RBAC role.
   - Switching a TDE protector from Service-Managed or RSA CMK to `oct-HSM` AES-256 **only re-wraps the Database Encryption Key (DEK)**—it takes seconds and causes **zero downtime** and zero bulk data rewrite!
   - **Critical Warning:** Never purge or revoke access to historical TDE CMK key versions if Long-Term Retention (LTR) backups exist; LTR restores require the key version that wrapped the backup's DEK.
3. **Always Encrypted with Secure Enclaves:**
   - Supports rich queries (`LIKE`, range comparisons, `ORDER BY`, joins) and **in-place encryption** without extracting data out of Azure SQL. For Azure SQL Database, **VBS enclaves** are available on standard General Purpose / Business Critical vCore hardware (no specialized DC-series SGX hardware required!).

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Target Scope | Target Window | Key Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test SQL DB, SQL MI & SQL VMs (Tier 2) | Weeks 1–2 | Upgrade drivers (`Microsoft.Data.SqlClient` 5.2+, ODBC 18.3+, JDBC 12.6+); test `Encrypt=Strict` (TDS 8.0); pilot Managed HSM **`oct-HSM` AES-256** TDE CMK + auto-rotation; pilot WS2025 hybrid `ML-KEM` on canary SQL VM. | 100% of canary connections show `0x08000001` (TDS 8.0); zero driver regressions. |
| **Wave 1 (Pre-Prod)** | Staging / UAT & Tier-2 Prod | Weeks 3–6 | Roll out `Encrypt=Strict`, Private Link, Entra-only auth, and Azure SQL Auditing to WORM Blob; validate BI/SSIS/ADF connectors. | Zero legacy TDS 7.x sessions; zero `TrustServerCertificate=True`. |
| **Wave 2 (Tier 1 Prod)** | Enterprise ERP/CRM/Operational SQL DB & MI | Weeks 7–14 | Enforce `minimalTlsVersion=1.2` + `Encrypt=Strict` across apps; enable `oct-HSM` AES-256 TDE CMK (or `RSA-HSM` 4096 interim); disable public access. | All Tier-1 databases encrypted with AES-256 TDE + CMK + Private Link. |
| **Wave 3 (Tier 0 Prod)** | Regulated Financial/PHI/PII Crown Jewels ($\ge$ 10 yr shelf life) | Weeks 15–22 (Q1 2027 baseline; Q2–Q4 2027 `oct-HSM` & CLE) | Cut over TDE protector to **Managed HSM `oct-HSM` AES-256** (`COMPLIANT` for `PQC-K1`); enable Always Encrypted (VBS enclaves) for Tier-0 columns; enable Entra-only auth & Azure SQL Ledger; enforce Azure Policy Deny. | Verified PITR & LTR restore using rotated `oct-HSM` key; executive sign-off. |

### Maintenance Windows & Rollback Plan
- **TDE Protector Swap (`oct-HSM` AES-256):** Online operation with zero downtime; execute during low-traffic business hours with DBA on standby. Rollback: re-point `az sql server tde-key set` back to prior key URI or `--server-key-type ServiceManaged` (keep prior key active in Managed HSM!).
- **Client `Encrypt=Strict` Rollout:** Application-side config change; roll out per microservice canary. Rollback: temporarily revert connection string to `Encrypt=Mandatory;TrustServerCertificate=False` (retaining TLS + cert validation while investigating TDS 8.0 driver incompatibility—*never* revert to `TrustServerCertificate=True`).
- **SQL Server on Azure VM (`Force Strict Encryption`):** Requires SQL Server service restart; schedule a 30-minute window (rolling failover across Always On AG replicas). Rollback: set `ForceStrictEncryption=0` in SQL Server Configuration Manager / `mssql-conf` and restart.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Provision Managed HSM `oct-HSM` AES-256 TDE Protector (`PQC-K1` COMPLIANT!)
```bash
RG="rg-data-prod"
MHSM_NAME="mhsm-pqc-prod-01"
KEY_NAME="azsql-tde-aes256-cmk"
SQL_SERVER="sql-prod-core-01"
UAMI="uami-azsql-tde-prod"

# 1. Create 256-bit symmetric AES key (oct-HSM) directly inside Azure Key Vault Managed HSM
az keyvault key create \
  --hsm-name "$MHSM_NAME" \
  --name "$KEY_NAME" \
  --kty oct-HSM \
  --size 256 \
  --ops wrapKey unwrapKey

# 2. Configure automated 180-day rotation policy on Managed HSM
cat <<'EOF' > mhsm-rotation.json
{
  "lifetimeActions": [
    { "trigger": { "timeAfterCreate": "P180D" }, "action": { "type": "Rotate" } },
    { "trigger": { "timeBeforeExpiry": "P30D" }, "action": { "type": "Notify" } }
  ],
  "attributes": { "expiryTime": "P365D" }
}
EOF
az keyvault key rotation-policy update --hsm-name "$MHSM_NAME" --name "$KEY_NAME" --value mhsm-rotation.json

# 3. Assign UAMI to Azure SQL Server & grant Managed HSM Crypto Service Encryption User
UAMI_ID=$(az identity create -g "$RG" -n "$UAMI" --query id -o tsv)
UAMI_PRINCIPAL=$(az identity show -g "$RG" -n "$UAMI" --query principalId -o tsv)

az keyvault role assignment create \
  --hsm-name "$MHSM_NAME" \
  --role "Managed HSM Crypto Service Encryption User" \
  --assignee-object-id "$UAMI_PRINCIPAL" \
  --scope "/keys/${KEY_NAME}"

az sql server update -g "$RG" -n "$SQL_SERVER" \
  --identity-type UserAssigned \
  --user-assigned-identity-id "$UAMI_ID" \
  --primary-user-assigned-identity-id "$UAMI_ID"

# 4. Add key and set as TDE Protector with Auto-Rotation Enabled (Zero Downtime DEK Re-wrap!)
KID=$(az keyvault key show --hsm-name "$MHSM_NAME" --name "$KEY_NAME" --query "key.kid" -o tsv)

az sql server key create -g "$RG" -s "$SQL_SERVER" --kid "$KID"
az sql server tde-key set -g "$RG" -s "$SQL_SERVER" \
  --server-key-type AzureKeyVault \
  --kid "$KID" \
  --auto-rotation-enabled true

# Equivalent for Azure SQL Managed Instance:
# az sql mi key create -g "$RG" --managed-instance "$MI_NAME" --kid "$KID"
# az sql mi tde-key set -g "$RG" --managed-instance "$MI_NAME" --server-key-type AzureKeyVault --kid "$KID" --auto-rotation-enabled true
```

### Task 4.2: Harden Transport, Disable Public Access & Enforce Entra-Only Auth
```bash
RG="rg-data-prod"
SQL_SERVER="sql-prod-core-01"

# 1. Enforce Minimal TLS 1.2 floor (maximum PaaS toggle) & disable public network access
az sql server update -g "$RG" -n "$SQL_SERVER" \
  --minimal-tls-version 1.2 \
  --enable-public-network false

# 2. Enforce Microsoft Entra-only authentication (disables all SQL logins)
az sql server ad-admin create -g "$RG" -s "$SQL_SERVER" \
  --display-name "sg-dba-azsql-admins" \
  --object-id "<ENTRA_GROUP_OBJECT_ID>"

az sql server ad-only-auth enable -g "$RG" -n "$SQL_SERVER"

# Equivalent for Azure SQL Managed Instance:
# az sql mi update -g "$RG" -n "$MI_NAME" --minimal-tls-version 1.2 --public-data-endpoint-enabled false
# az sql mi ad-only-auth enable -g "$RG" -n "$MI_NAME"
```

### Task 4.3: Enable TDS 8.0 + TLS 1.3 (`Encrypt=Strict`) in Client Connection Strings
- **.NET (`Microsoft.Data.SqlClient` 5.2+/6.x):**
  ```text
  Server=tcp:sql-prod-core-01.database.windows.net,1433;Database=CoreLedger;Authentication=Active Directory Default;Encrypt=Strict;
  ```
- **ODBC Driver 18.3+ for SQL Server:**
  ```text
  Driver={ODBC Driver 18 for SQL Server};Server=tcp:sql-prod-core-01.database.windows.net,1433;Database=CoreLedger;Authentication=ActiveDirectoryMsi;Encrypt=strict;
  ```
- **Java (Microsoft JDBC Driver 12.6+ on JDK 21+):**
  ```text
  jdbc:sqlserver://sql-prod-core-01.database.windows.net:1433;database=CoreLedger;authentication=ActiveDirectoryDefault;encrypt=strict;
  ```
- **SQL Server 2022+ on Azure VMs (Enforce TDS 8.0 Server-Side via PowerShell / Linux `mssql-conf`):**
  ```powershell
  # Windows Server 2022/2025 SQL VM (requires SQL Server 2022+):
  # Enable Force Strict Encryption in SQL Server Configuration Manager -> Protocols -> Force Strict Encryption = Yes
  # On Windows Server 2025, prioritize hybrid ML-KEM TLS 1.3 group via PowerShell:
  Enable-TlsEccCurve -Name "X25519MLKEM768" -ErrorAction SilentlyContinue
  ```

### Task 4.4: Enable Always Encrypted with VBS Secure Enclaves (Tier-0 Columns)
```bash
# Enable VBS secure enclave on Azure SQL Database (vCore tier)
az sql db update -g "$RG" -s "$SQL_SERVER" -n "CoreLedger" \
  --preferred-enclave-type VBS
```

```sql
-- Verify enclave initialization inside the database
SELECT name, value, value_in_use
FROM sys.configurations
WHERE name = 'column encryption enclave type';
-- Expected: 2 (VBS) or 1 (SGX)
```

### Task 4.5: Azure Policy Enforcement (Bicep Snippet)
```bicep
resource sqlPqcBaseline 'Microsoft.Authorization/policyAssignments@2024-04-01' = {
  name: 'pqc-azsql-tde-cmk-enforce'
  properties: {
    displayName: 'PQC-K1: SQL servers should use customer-managed keys to encrypt data at rest'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/0a370ff3-6cab-4e85-8995-295fd854c5b8'
    enforcementMode: 'Default'
  }
}
```

### Task 4.6: Post-Implementation Verification
```bash
# 1. Confirm TDE Protector is Managed HSM oct-HSM with Auto-Rotation Enabled
az sql server tde-key show -g "$RG" -s "$SQL_SERVER" \
  --query "{type:serverKeyType, uri:uri, autoRotate:autoRotationEnabled}" -o table

# 2. Confirm Entra-only auth, minimal TLS, and disabled public access
az sql server show -g "$RG" -n "$SQL_SERVER" \
  --query "{minTls:minimalTlsVersion, publicAccess:publicNetworkAccess, entraOnly:administrators.azureADOnlyAuthentication}" -o table
```

```sql
-- 3. Verify 100% of active sessions use TDS 8.0 (0x08000001) + Encryption
SELECT COUNT(*) AS non_tds8_sessions
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON c.session_id = s.session_id
WHERE s.is_user_process = 1
  AND (c.encrypt_option <> 'TRUE' OR c.protocol_version < 0x08000000);
-- Expected: 0

-- 4. Verify AES-256 TDE is active
SELECT DB_NAME(database_id) AS db_name, encryption_state, key_algorithm, key_length, encryptor_type
FROM sys.dm_database_encryption_keys
WHERE encryption_state <> 3 OR key_algorithm <> 'AES' OR key_length <> 256;
-- Expected: 0 rows
```

---

## 7. Database User & Application Team FAQ

1. **Why is Azure SQL Database able to reach `COMPLIANT` for `PQC-K1` today when other Azure databases are `TRANSITIONAL`?**  
   Because Azure SQL Database and SQL Managed Instance support **GA 256-bit symmetric AES keys (`oct-HSM`)** in Azure Key Vault Managed HSM as the TDE protector. Symmetric AES-256 KEK wrapping is already quantum-resilient under NIST and CNSA 2.0 (Grover's algorithm leaves 128-bit post-quantum security), completely eliminating RSA key wrapping!
2. **Does switching our TDE protector to `oct-HSM` AES-256 cause downtime or rewrite our database?**  
   No. TDE uses envelope encryption: switching the TDE protector only re-wraps the tiny Database Encryption Key (DEK) with the new Managed HSM `oct-HSM` key. It finishes in seconds with zero downtime and zero I/O impact on terabyte-scale tables.
3. **What is the difference between `Encrypt=Mandatory` and `Encrypt=Strict` (TDS 8.0)?**  
   `Encrypt=Mandatory` (TDS 7.x) sends a plaintext pre-login packet before negotiating TLS (usually TLS 1.2) and still permits `TrustServerCertificate=True`. **`Encrypt=Strict` (TDS 8.0)** wraps the entire connection in **TLS 1.3** from packet zero and completely forbids `TrustServerCertificate=True`, making it mandatory for `PQC-T1` and `PQC-T2`.
4. **Why did our `.NET` app fail when we added `Encrypt=Strict`?**  
   Check two things: (a) ensure you migrated from the legacy `System.Data.SqlClient` package to **`Microsoft.Data.SqlClient` 5.2+**, and (b) ensure the host OS supports TLS 1.3 (**Windows Server 2022/2025** or modern Linux; Windows Server 2019 does not support TLS 1.3).
5. **Can we use `minimalTlsVersion=1.3` on Azure SQL Database or Managed Instance?**  
   Not yet—Azure's server-side `minimalTlsVersion` toggle currently caps at `1.2`, even though the gateway natively negotiates TLS 1.3 over TDS 8.0. Enforce `Encrypt=Strict` on all clients and verify via `sys.dm_exec_connections` (`protocol_version >= 0x08000000`) while locking down the endpoint behind Azure Private Link.
6. **Do we need special Intel SGX hardware to use Always Encrypted with Secure Enclaves?**  
   No. **VBS (Virtualization-Based Security) enclaves** are available on standard General Purpose and Business Critical Azure SQL Database vCore SKUs, supporting rich queries and in-place AES-256 column encryption without specialized DC-series hardware.
7. **What happens to our Long-Term Retention (LTR) backups if we rotate or delete our TDE CMK?**  
   Rotating the key (`--auto-rotation-enabled true`) creates a new key version while retaining historical versions—LTR restores remain fully functional. **Never purge or permanently disable old CMK versions** in Managed HSM while any LTR backup wrapped by that version is still within its retention window.
8. **How do we handle SQL Server on Azure VMs differently from Azure SQL Database?**  
   On IaaS SQL VMs, you own the OS TLS stack and SQL Server engine configuration. Upgrade to **SQL Server 2022+ on Windows Server 2025** to enforce server-side `Force Strict Encryption` (TDS 8.0) and SymCrypt hybrid `X25519MLKEM768` today. See [SOP: Microsoft SQL Server (On-Premises & IaaS)](../enterprise/sql-server.md) for full VM/OS hardening steps.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Microsoft SQL Server (On-Premises & IaaS)](../enterprise/sql-server.md)
- [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md)
- [SOP: Azure Database for MySQL (Flexible Server)](mysql.md)
- [SOP: Azure Cosmos DB](cosmos-db.md)
- [SOP: Azure Managed Redis & Azure Cache for Redis](managed-redis.md)
- [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)
- [SOP: SQL Server Reporting Services (SSRS & PBIRS)](../enterprise/ssrs.md)
