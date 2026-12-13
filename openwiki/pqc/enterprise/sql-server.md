---
type: Runbook
title: "SOP: Microsoft SQL Server (On-Premises & IaaS) Post-Quantum Cryptography (PQC) Migration"
description: "Self-managed Microsoft SQL Server 2019, 2022, and 2025 instances running on Windows Server (2019/2022/2025), Linux (RHEL 9/10, Ubuntu 22.04/24.04, SLES 15+), and Linux Containers / Kubernetes across on-premises."
tags: [pqc, security, cryptography, sop, sql-server, sql-server-2025, tds-8, tls-1.3, tde, ekm, always-encrypted, polybase, service-broker, ssas, windows-server-2025, linux]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Microsoft SQL Server (On-Premises & IaaS) Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-SQLSERVER-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** `2026-12-13` (Expanded for SQL Server 2025 Azure Arc Managed Identity EKM, RSA OAEP Padding, Native PolyBase, Service Broker, SSAS & Containers/Kubernetes)  
> **Scope:** Self-managed Microsoft SQL Server 2019, 2022, and **2025** instances running on Windows Server (2019/2022/2025), Linux (RHEL 9/10, Ubuntu 22.04/24.04, SLES 15+), and **Linux Containers / Kubernetes** across on-premises datacenters and cloud IaaS VMs (AWS EC2, Azure VMs, GCP Compute Engine). Covers Database Engine, Always On Availability Groups (AGs), Failover Cluster Instances (FCIs), Linked Servers, Replication, Log Shipping, **Service Broker**, **Native PolyBase**, **SQL Server Analysis Services (SSAS)**, SQL Server Agent, Database Mail, TDE, Backup Encryption, **EKM/HSM (incl. Azure Arc Managed Identity)**, Always Encrypted, and CLI tooling (`sqlcmd`, `bcp`, SSMS 21+, `dbatools`).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Unlike PaaS databases (Azure SQL Database, Cloud SQL), **self-managed SQL Server places 100% of the cryptographic stack—OS TLS provider, PKI certificates, database engine cipher configuration, client drivers, key storage, and backup encryption—under enterprise DBA and infrastructure ownership.**

### Cryptographic Layers in Self-Managed SQL Server

1. **Transport Layer (Data in Transit):**
   - **SQL Server on Windows** delegates TLS termination and outbound TLS handshakes to **Windows Schannel** backed by **SymCrypt**.
   - **SQL Server on Linux** delegates TLS to the host **OpenSSL** shared libraries (`libssl.so` / `libcrypto.so`, optionally overridden in `/opt/mssql/lib/`).
   - **TDS 8.0 (`Encrypt=strict`):** Introduced in SQL Server 2022 for client connections and **expanded in SQL Server 2025 across internal and distributed features**—including Always On Availability Groups (inter-replica endpoints), Failover Cluster Instances (FCIs), Linked Servers, Transactional/Merge/Snapshot Replication, Log Shipping, SQL Server Agent, and Database Mail. Under TDS 8.0, the TLS handshake executes *before* any TDS pre-login packet, enabling **TLS 1.3** and eliminating plaintext protocol negotiation.
2. **Encryption at Rest (TDE, Backups, Always Encrypted):**
   - **TDE Key Hierarchy:** Windows DPAPI / Machine Key (or Linux machine key) $\rightarrow$ **Service Master Key (SMK)** (AES-256) $\rightarrow$ `master` **Database Master Key (DMK)** (AES-256) $\rightarrow$ **TDE Certificate** (RSA-2048/3072/4096) or **EKM/HSM Asymmetric Key** $\rightarrow$ **Database Encryption Key (DEK)** (`AES_256`). Once *any* user database uses TDE, `tempdb` is automatically encrypted with `AES_256`.
   - **Backup Encryption:** Native `BACKUP DATABASE ... WITH ENCRYPTION` uses `AES_256` symmetric encryption wrapped by a server certificate or EKM asymmetric key.
   - **Always Encrypted (AE):** Client-side column encryption using `AEAD_AES_256_CBC_HMAC_SHA_256` for Column Encryption Keys (CEKs), wrapped by Column Master Keys (CMKs) stored in Azure Key Vault, on-prem HSM (CNG/PKCS#11), or Windows Certificate Store. Supports Secure Enclaves (VBS / Intel SGX) for rich confidential queries.

### December 2026 PQC Readiness Snapshot

| Component | Dec 2026 PQC Status | Notes & Prerequisites |
| :--- | :--- | :--- |
| **Windows Server 2025 Schannel + SymCrypt** | **GA (Hybrid ML-KEM)** | Native `X25519_MLKEM768` TLS 1.3 hybrid key exchange available via mid-2026 updates (KB5099536+); enabled via `Enable-TlsEccCurve` or GPO. |
| **Linux Host OpenSSL 3.5+** | **GA (Hybrid ML-KEM)** | OpenSSL 3.5+ natively supports `X25519MLKEM768` / `SecP256r1MLKEM768` in TLS 1.3 when paired with SQL Server 2025 on Linux. |
| **SQL Server 2025 Engine** | **GA (TDS 8.0 + TLS 1.3 Full Coverage)** | Full TDS 8.0 & TLS 1.3 across client ingress, AGs, FCIs, Linked Servers, Replication, Log Shipping, Agent, `bcp`, `sqlcmd`, **PolyBase**, and Database Mail. Adds expanded **RSA OAEP padding** for certificates/asymmetric keys and **Microsoft Entra Managed Identity** (via Azure Arc) for passwordless EKM / Azure Key Vault & PolyBase data-lake access. Inherits OS hybrid `ML-KEM` automatically when TLS 1.3 + TDS 8.0 are enforced. |
| **SQL Server 2022 Engine** | **Partial (Client TDS 8.0 Only)** | Supports TDS 8.0 / TLS 1.3 for incoming client connections (CU6+ recommended); AGs, Linked Servers, and Replication remain on legacy TDS 7.x/TLS 1.2 without SQL Server 2025 upgrade. |
| **SQL Server 2019 Engine** | **Non-Compliant for PQC Transit** | No TDS 8.0 / TLS 1.3 support. Requires upgrade to SQL Server 2025 (or TLS 1.3 PQC terminating proxy as short-term compensating control only). |
| **SQL Server Analysis Services (SSAS)** | **Inherits WS2025 Schannel / IIS** | Tabular & Multidimensional semantic models inherit WS2025 SymCrypt hybrid `ML-KEM` when accessed over HTTPS/XMLA (`msmdpump.dll` on IIS) and require `MSOLEDBSQL19` / ODBC 18+ for outbound refresh against TDS 8.0 SQL targets. |
| **SQL Server on Containers / K8s** | **OpenSSL 3.5+ Base Image Ready** | SQL Server 2025 Linux container images layered with OpenSSL 3.5+ and CSI Secrets Store Provider for automated cert & TDE key mounting. |
| **TDE & Backup Data Encryption (AES-256)** | **Quantum-Resilient Today** | `AES_256` meets NIST & CNSA 2.0. Legacy `AES_128` / `TRIPLE_DES_3KEY` DEKs are Non-Compliant. |
| **TDE / AE Key Wrapping (EKM / HSM)** | **Transitional $\rightarrow$ Compliant via HSM** | SQL Server EKM asymmetric wrappers currently use RSA-3072/4096 inside FIPS 140-3 HSMs (Thales CipherTrust, Entrust nShield, Azure Key Vault EKM Connector). Track vendor `ML-KEM` / symmetric EKM updates. |
| **PKI Certificates (`ML-DSA`)** | **Transitional** | SQL Server certificate binding currently uses ECDSA P-384 / RSA-3072+ leaf certs with automated short-lived rotation ($\le$ 90 days) pending Windows/OpenSSL `ML-DSA` TLS certificate GA. |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

Mapped directly to [`STD-DATA-PQC-001`](../standard.md):

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | **SQL Server 2025** on **WS2025** (or Linux OpenSSL 3.5+) enforcing **Force Strict Encryption (TDS 8.0)** + **TLS 1.3** negotiating `X25519_MLKEM768` / `X25519MLKEM768`. | SQL Server 2022/2025 enforcing TDS 8.0 + classical TLS 1.3 (`curve25519` / `nistP384`) over private isolated VLAN/VNet while OS upgrade to WS2025 / OpenSSL 3.5+ is scheduled. | SQL Server 2019 or earlier without TLS 1.3, TLS 1.0/1.1/1.2 enabled for runtime, `ForceEncryption=0`, or TDS 7.4 fallback permitted. |
| **PQC-T2** | **Certificate Validation** | CA-issued TLS certificate with valid SANs (FQDN, AG Listener, FCI network name); all clients use `Encrypt=strict`, `TrustServerCertificate=False`, and `HostNameInCertificate` where aliased. | Same as Compliant (no transitional exception for MitM bypass). | Self-signed SQL Server auto-generated certificate, `TrustServerCertificate=True`, or mismatched CN/SAN bypassed by clients. |
| **PQC-T3** | **Client Drivers & SDKs** | ODBC Driver 18.4+, OLE DB Driver 19 (`MSOLEDBSQL19` 19.3+), `Microsoft.Data.SqlClient` 5.2+/6.x, JDBC 12.8+ on JDK 21/24+, all on WS2025/OpenSSL 3.5+ negotiating hybrid ML-KEM. | Current-gen TDS 8.0 drivers (ODBC 18+, `MSOLEDBSQL19` 19.2+, `Microsoft.Data.SqlClient` 5.0+, JDBC 12.2+) enforcing TLS 1.3 strict mode on older client OS awaiting OS PQC upgrade. | Legacy/EOL drivers: `SQLNCLI` / `SQLNCLI11`, `MSOLEDBSQL` (v18), `System.Data.SqlClient`, ODBC Driver 17 or older, JDBC < 12.2. |
| **PQC-T4** | **East-West / AG / FCI / Linked Servers / Replication** | SQL Server 2025 enforcing TLS 1.3 + hybrid ML-KEM across AG database mirroring endpoints (`ENCRYPTION = REQUIRED ALGORITHM AES`), Linked Servers (`MSOLEDBSQL19` `Encrypt=strict`), Replication, Log Shipping, and Database Mail. | SQL Server 2022/2025 AGs/FCIs over dedicated encrypted IPsec/MACsec or WireGuard-PQC private replication VLAN while upgrading to SQL Server 2025. | Plaintext AG endpoints, `RC4` mirroring endpoints, Linked Servers using `SQLNCLI` or `TrustServerCertificate=True`, or plaintext SMTP Database Mail. |
| **PQC-T5** | **External B2B Feeds** | Bulk loads (`bcp`, `BULK INSERT`) pulled exclusively from PQC-SFTP (`mlkem768x25519-sha256`) or TLS 1.3 hybrid cloud storage (`OPENROWSET` / Azure Blob SAS over Private Link). | SFTP ECDH + AES-256-GCM staging with zero-retention cleanup and planned OpenSSH 9.9+/10.0+ upgrade. | Unencrypted SMB 1/2/3.0 file drops, FTP, or RSA-2048 PGP archives ingested directly into SQL Server hosts. |
| **PQC-R1** | **Storage & TDE Symmetric Cipher** | TDE enabled with `AES_256` on all user databases (automatically encrypting `tempdb`), plus BitLocker/LUKS `AES-256-XTS` on OS, data, log, and backup volumes. | None — `AES_256` is universally available today. | Unencrypted databases, TDE using `AES_128`, `AES_192`, or `TRIPLE_DES_3KEY`, or unencrypted `tempdb`/spill disks. |
| **PQC-R2** | **Hashing & Integrity** | `HASHBYTES('SHA2_512', ...)` / `SHA2_256` in T-SQL; Windows Kerberos AES-256 auth or Entra ID; SQL logins (if unavoidable) on SQL 2012+ SHA-512 salted hashes. | `SHA2_256` where legacy app schemas require 32-byte digests. | Use of `MD2`, `MD4`, `MD5`, `SHA`, `SHA1` in T-SQL (`HASHBYTES`), NTLMv1/v2 fallback, or cleartext password columns. |
| **PQC-R3** | **Backups, Snapshots & Archives** | Native `BACKUP ... WITH ENCRYPTION (ALGORITHM = AES_256)` using HSM/EKM-backed protector (or immutable backup appliance using AES-256 + symmetric/PQC KEK) stored on WORM media. | `AES_256` native backup encryption protected by RSA-3072/4096 certificate/EKM key with tracked re-wrap plan before retention expiry. | Unencrypted `.bak`/`.trn` files, `AES_128`/`TRIPLE_DES` backups, or RSA-2048 certificate-encrypted multi-year backups stored off-site. |
| **PQC-R4** | **Always Encrypted / Column Encryption** | Always Encrypted (`AEAD_AES_256_CBC_HMAC_SHA_256`) with CMKs in FIPS 140-3 HSM/Key Vault (with Secure Enclaves where rich queries needed) for Tier-0 PII/PHI. | Always Encrypted with RSA-3072/4096 CMK in AKV/HSM queued for PQC CMK rotation when supported. | Legacy `EncryptByAsymKey` (direct RSA column encryption), `EncryptByKey` using `AES_128`/`TRIPLE_DES`, or plaintext Tier-0 regulated data where CLE is mandated. |
| **PQC-K1** | **KEK Wrapping (SMK / DMK / TDE / EKM)** | TDE DEKs and Always Encrypted CMKs wrapped by FIPS 140-3 **EKM/HSM** (`ASYMMETRIC KEY` or symmetric EKM when vendor-supported); SMK & DMK backed up offline encrypted with strong passphrase. | Local SQL Server RSA-3072/4096 TDE Certificate (CNG/EKM migration ticketed) strictly for Tier-1/Tier-2 instances; EKM mandatory for Tier-0. | Default RSA-2048 software TDE certificates with exported `.pvk` files left on DB host disks, or unbacked-up SMK/DMK. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | FIPS 140-3 Level 2/3 HSM (Thales Luna/CipherTrust, Entrust nShield, Azure Key Vault Managed HSM via SQL EKM Connector) on verified firmware PQC track. | FIPS 140-2/3 HSM/AKV Standard with documented vendor PQC upgrade timeline (Microsoft QSP 2029). | EOL on-prem HSMs incapable of firmware PQC upgrades or local unbacked software keystores. |
| **PQC-K3** | **Automated Key Rotation & Re-Wrap** | Annual ($\le$ 365 days; $\le$ 90 days Tier-0) TDE protector rotation (`ALTER DATABASE ENCRYPTION KEY ENCRYPTION BY SERVER ...` — instant envelope re-wrap, zero data rewrite) + tested DR restore. | Semi-automated annual rotation with documented runbook and tested backup restore. | Never-rotated TDE certificates (expired or multi-year static), missing certificate/DMK backups (catastrophic data loss risk). |
| **PQC-K4** | **BYOK / HYOK Key Import Path** | Keys generated inside HSM or imported via AES-KWP / out-of-band HSM ceremony; distinct keys per environment (Prod vs. Non-Prod). | RSA-4096 OAEP-SHA256 HSM import ceremony with planned re-key on PQC availability. | Copying `.cer`/`.pvk` over SMB/email/TLS 1.2 or sharing one TDE cert across Dev/Test/Prod. |
| **PQC-I1** | **Database & Platform Auth** | Kerberos (AES-256) via gMSA/Active Directory or Microsoft Entra ID (SQL Server 2022/2025 Azure Arc-enabled Entra Auth); zero static shared `sa` usage. | Kerberos AES-256 + short-lived dynamic SQL credentials brokered by CyberArk/HashiCorp Vault ($\le$ 24h TTL). | Enabled `sa` login, NTLM fallback, static SQL logins with non-expiring passwords, or hard-coded credentials in connection strings. |
| **PQC-I2** | **PKI & Certificate Hierarchy** | Internal PKI issuing short-lived ($\le$ 90-day) TLS certs via ADCS auto-enrollment / ACME / Vault PKI ready to switch to `ML-DSA` / composite certs. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs deployed via PowerShell/DSC/Ansible. | 3–10 year manually issued certs, SHA-1/RSA-1024 CAs, or expired/self-signed certs. |
| **PQC-I3** | **Code & Module Signing** | Signed stored procedures/assemblies (`ADD SIGNATURE` with SHA-256/512 cert), verified Authenticode-signed SQL Server CUs & ODBC/OLE DB installers. | Automated CI/CD verification of driver SHA-256 checksums and Authenticode signatures. | Unsigned CLR assemblies (`TRUSTWORTHY ON`), unverified third-party extended stored procedures, or SHA-1 signed drivers. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | SQL Server Audit writing to immutable WORM log sink / SIEM (Windows Security Log forwarded over TLS 1.3 + SHA-384/512 log hashing). | SQL Server Audit `.sqlaudit` files archived to WORM Azure Immutable Blob / GCS Bucket Lock with SHA-256+ digest. | Auditing disabled, mutable local `.sqlaudit` logs with DBA delete privileges, or unencrypted syslog forwarding. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Cipher suites, TLS groups, and key policies managed exclusively via Windows GPO / OpenSSL system config (`crypto-policies`) and externalized connection strings. | Partial GPO management; manual quarterly CBOM refresh. | Hard-coded TLS versions in app code (`ServicePointManager.SecurityProtocol = Tls12`), custom T-SQL crypto UDFs, or pinned classical curves. |
| **PQC-A2** | **Schema & Buffer Sizing** | Columns storing X.509 certificates, public keys, JWTs, or digital signatures sized as `VARBINARY(MAX)` / `NVARCHAR(MAX)` ($\ge$ 16 KB). | Audited and ticketed for `ALTER TABLE` expansion prior to `ML-DSA`/`SLH-DSA` rollout. | Fixed columns like `VARBINARY(2048)` or `VARCHAR(1024)` storing certs/tokens/signatures that will truncate PQC artifacts. |
| **PQC-A3** | **Procurement & Vendor Governance** | All EKM HSM providers, third-party backup agents (Veeam/Commvault/Rubrik), and monitoring tools (SolarWinds/Redgate) contracted for TDS 8.0 + NIST FIPS 203/204/205 support. | Vendor PQC readiness questionnaires issued and tracked. | Purchasing/renewing backup/monitoring agents or HSMs without TDS 8.0 or PQC firmware commitments. |

---

## 3. Phase 1: Discovery (How to Identify)

Run the following T-SQL, PowerShell (Windows), and Bash (Linux) inventory scripts across every SQL Server instance to populate your **Cryptographic Bill of Materials (CBOM)**.

### 3.1 T-SQL: Engine Version, Active Connections (TDS 8.0 vs. Legacy), and Encryption Audit

```sql
-- 1. Instance version, edition, and host OS
SELECT
    SERVERPROPERTY('MachineName')          AS MachineName,
    SERVERPROPERTY('ServerName')           AS InstanceName,
    SERVERPROPERTY('ProductVersion')       AS ProductVersion,
    SERVERPROPERTY('ProductMajorVersion')  AS MajorVersion, -- 15=2019, 16=2022, 17=2025
    SERVERPROPERTY('ProductLevel')         AS ProductLevel,
    SERVERPROPERTY('ProductUpdateLevel')   AS CumulativeUpdate,
    SERVERPROPERTY('Edition')              AS Edition,
    host_platform,
    host_distribution,
    host_release
FROM sys.dm_os_host_info;

-- 2. Audit live client connections for TDS 8.0 (0x08000000 / 134217728) vs legacy TDS & plaintext
SELECT
    c.encrypt_option,
    CONVERT(varchar(10), CONVERT(binary(4), c.protocol_version), 1) AS ProtocolHex,
    CASE c.protocol_version
        WHEN 134217728  THEN 'TDS 8.0 (Strict TLS 1.3 Capable)'
        WHEN 1946157060 THEN 'TDS 7.4 (Legacy Pre-Login)'
        WHEN 1929379843 THEN 'TDS 7.3B (Legacy)'
        ELSE 'Other/Legacy (' + CAST(c.protocol_version AS varchar(20)) + ')'
    END AS TdsProtocol,
    c.auth_scheme,
    s.program_name,
    s.host_name,
    s.login_name,
    s.client_interface_name,
    COUNT(*) AS ActiveConnections
FROM sys.dm_exec_connections AS c
INNER JOIN sys.dm_exec_sessions AS s ON c.session_id = s.session_id
WHERE s.is_user_process = 1
GROUP BY
    c.encrypt_option, c.protocol_version, c.auth_scheme,
    s.program_name, s.host_name, s.login_name, s.client_interface_name
ORDER BY c.encrypt_option ASC, c.protocol_version DESC, ActiveConnections DESC;
```

### 3.2 T-SQL: TDE, DEK Algorithms, Certificates, EKM/HSM, Backups & Always Encrypted

```sql
-- 3. Audit TDE status and DEK cipher strength across all databases (including tempdb)
SELECT
    d.name AS DatabaseName,
    d.is_encrypted,
    CASE dek.encryption_state
        WHEN 0 THEN 'No DEK'
        WHEN 1 THEN 'Unencrypted'
        WHEN 2 THEN 'Encryption in Progress'
        WHEN 3 THEN 'Encrypted'
        WHEN 4 THEN 'Key Change in Progress'
        WHEN 5 THEN 'Decryption in Progress'
        WHEN 6 THEN 'Protection Change in Progress'
        ELSE 'None'
    END AS EncryptionState,
    dek.key_algorithm,
    dek.key_length, -- NON-COMPLIANT if < 256 or TRIPLE_DES
    dek.encryptor_type, -- CERTIFICATE vs ASYMMETRIC KEY (EKM/HSM)
    COALESCE(c.name, ak.name) AS ProtectorName,
    c.expiry_date AS CertExpiryDate,
    c.pvt_key_encryption_type_desc,
    ak.algorithm_desc AS EkmKeyAlgorithm
FROM sys.databases AS d
LEFT JOIN sys.dm_database_encryption_keys AS dek ON d.database_id = dek.database_id
LEFT JOIN master.sys.certificates AS c ON dek.encryptor_thumbprint = c.thumbprint
LEFT JOIN master.sys.asymmetric_keys AS ak ON dek.encryptor_thumbprint = ak.thumbprint
WHERE d.database_id > 4 OR d.name = 'tempdb'
ORDER BY d.name;

-- 4. Audit EKM providers, AG mirroring endpoints, and Linked Servers
SELECT name, guid, dll_path, is_enabled FROM sys.cryptographic_providers;

SELECT
    e.name, e.state_desc, me.role_desc,
    me.is_encryption_enabled, me.encryption_algorithm_desc, me.connection_auth_desc
FROM sys.database_mirroring_endpoints AS me
JOIN sys.endpoints AS e ON me.endpoint_id = e.endpoint_id;

SELECT name, product, provider, data_source, provider_string
FROM sys.servers
WHERE is_linked = 1;

-- 5. Audit recent backups (last 30 days) for unencrypted or weak-algorithm backups
SELECT
    database_name,
    type AS BackupType, -- D=Full, I=Diff, L=Log
    COALESCE(key_algorithm, 'UNENCRYPTED') AS BackupCipher,
    COALESCE(encryptor_type, 'NONE') AS EncryptorType,
    COUNT(*) AS BackupCount,
    MAX(backup_finish_date) AS LastBackup
FROM msdb.dbo.backupset
WHERE backup_finish_date >= DATEADD(DAY, -30, GETDATE())
GROUP BY database_name, type, key_algorithm, encryptor_type
ORDER BY BackupCipher, database_name;

-- 6. Audit Always Encrypted CMKs/CEKs (run per user database)
SELECT
    cmk.name AS ColumnMasterKey,
    cmk.key_store_provider_name, -- Flag MSSQL_CERTIFICATE_STORE if local on DB host
    cmk.key_path,
    cmk.allow_enclave_computations,
    cek.name AS ColumnEncryptionKey,
    cekv.encryption_algorithm_name
FROM sys.column_master_keys AS cmk
LEFT JOIN sys.column_encryption_key_values AS cekv ON cmk.column_master_key_id = cekv.column_master_key_id
LEFT JOIN sys.column_encryption_keys AS cek ON cekv.column_encryption_key_id = cek.column_encryption_key_id;

-- 7. Audit Database Mail profiles, Service Broker endpoints, and PolyBase external data sources
SELECT
    a.name AS MailAccount, s.servername AS SmtpServer, s.port,
    s.enable_ssl, s.username, s.use_default_credentials
FROM msdb.dbo.sysmail_account AS a
JOIN msdb.dbo.sysmail_server AS s ON a.account_id = s.account_id;

SELECT
    e.name AS BrokerEndpoint, e.state_desc,
    sb.is_encryption_enabled, sb.encryption_algorithm_desc, sb.connection_auth_desc
FROM sys.service_broker_endpoints AS sb
JOIN sys.endpoints AS e ON sb.endpoint_id = e.endpoint_id;

-- Run per database with PolyBase / External Tables (flag plaintext HTTP, legacy keys, or non-strict SQL endpoints)
SELECT name, type_desc, location, credential_id
FROM sys.external_data_sources;

-- 8. Audit schema columns potentially storing certs/keys/signatures < 16 KB (PQC-A2)
SELECT
    SCHEMA_NAME(t.schema_id) AS SchemaName, t.name AS TableName,
    c.name AS ColumnName, ty.name AS DataType, c.max_length
FROM sys.columns AS c
JOIN sys.tables AS t ON c.object_id = t.object_id
JOIN sys.types AS ty ON c.user_type_id = ty.user_type_id
WHERE (c.name LIKE '%cert%' OR c.name LIKE '%pubkey%' OR c.name LIKE '%public_key%'
       OR c.name LIKE '%signature%' OR c.name LIKE '%token%' OR c.name LIKE '%x509%')
  AND c.max_length <> -1 -- -1 = MAX
  AND c.max_length < 16384;
```

### 3.3 PowerShell (Windows): Schannel, SymCrypt PQC Groups, SQL Registry & Driver Inventory

```powershell
# Run as Administrator on each Windows SQL Server host & application/ETL client host
$report = [ordered]@{}

# 1. OS Build & Patch Level (WS2025 + mid-2026 KB required for X25519_MLKEM768)
$os = Get-CimInstance Win32_OperatingSystem
$report.OS = "$($os.Caption) (Build $($os.BuildNumber))"

# 2. Active Schannel TLS ECC/KEM Curves (check for X25519_MLKEM768 at position 0)
$report.TlsEccCurves = (Get-TlsEccCurve) -join ", "

# 3. Schannel TLS Protocol Registry State
$protocols = @("SSL 2.0","SSL 3.0","TLS 1.0","TLS 1.1","TLS 1.2","TLS 1.3")
$schannelBase = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols"
$report.Schannel = foreach ($p in $protocols) {
    foreach ($side in @("Server","Client")) {
        $path = "$schannelBase\$p\$side"
        $props = if (Test-Path $path) { Get-ItemProperty $path } else { $null }
        [PSCustomObject]@{
            Protocol = $p; Side = $side
            Enabled = if ($null -ne $props.Enabled) { $props.Enabled } else { "OS Default" }
            DisabledByDefault = if ($null -ne $props.DisabledByDefault) { $props.DisabledByDefault } else { "OS Default" }
        }
    }
}

# 4. SQL Server SuperSocketNetLib ForceEncryption / ForceStrict / Certificate binding
$sqlInstances = Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\SQL" -ErrorAction SilentlyContinue
$report.SqlInstances = foreach ($prop in $sqlInstances.PSObject.Properties | Where-Object { $_.Name -notmatch '^PS' }) {
    $regPath = "HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\$($prop.Value)\MSSQLServer\SuperSocketNetLib"
    $net = Get-ItemProperty $regPath -ErrorAction SilentlyContinue
    $cert = if ($net.Certificate) { Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.Thumbprint -eq $net.Certificate } } else { $null }
    [PSCustomObject]@{
        Instance = $prop.Name; RegId = $prop.Value
        ForceEncryption = $net.ForceEncryption
        ForceStrict = $net.ForceStrict
        CertThumbprint = $net.Certificate
        CertSubject = $cert.Subject
        CertNotAfter = $cert.NotAfter
        CertKeyAlgo = $cert.PublicKey.Oid.FriendlyName
        CertKeySize = $cert.PublicKey.Key.KeySize
        CertSigAlgo = $cert.SignatureAlgorithm.FriendlyName
    }
}

# 5. Installed ODBC & OLE DB Drivers (flag SQLNCLI, MSOLEDBSQL v18, ODBC 17-)
$report.OdbcDrivers = Get-OdbcDriver | Where-Object { $_.Name -match "SQL Server" } | Select-Object Name, Platform
$report.OleDbProviders = Get-ItemProperty "HKLM:\SOFTWARE\Classes\MSOLEDBSQL*\*" -ErrorAction SilentlyContinue | Select-Object PSPath, '(default)'

$report | ConvertTo-Json -Depth 4
```

### 3.4 Bash (Linux): `mssql.conf`, OpenSSL 3.5+ PQC KEM Check & Certificate Inspection

```bash
# 1. Inspect SQL Server on Linux TLS configuration
sudo cat /var/opt/mssql/mssql.conf

# 2. Verify host OpenSSL version & custom /opt/mssql/lib overrides
openssl version
ls -la /opt/mssql/lib/libssl* /opt/mssql/lib/libcrypto* 2>/dev/null || echo "Using system OpenSSL"

# 3. Verify OpenSSL 3.5+ ML-KEM support
openssl list -kem-algorithms 2>/dev/null | grep -iE "ML-KEM|X25519MLKEM" || echo "NON-COMPLIANT: OpenSSL lacks ML-KEM"

# 4. Inspect bound SQL Server PEM certificate
CERT_PATH=$(sudo grep -E '^tlscert\s*=' /var/opt/mssql/mssql.conf | awk -F= '{print $2}' | xargs)
if [ -n "$CERT_PATH" ]; then
  openssl x509 -in "$CERT_PATH" -noout -subject -issuer -dates -ext subjectAltName -text | grep -E "Subject:|Issuer:|Not After|Signature Algorithm|Public-Key|DNS:"
fi
```

### 3.5 CBOM Discovery Checklist
- [ ] Every SQL Server instance inventoried with version (`2019`/`2022`/`2025`), OS version, and Mosca Tier (`0`/`1`/`2`).
- [ ] All active client applications captured over a 14-day Extended Events / `sys.dm_exec_connections` window (including monthly/quarterly batch jobs, SSIS, SSRS/PBIRS, Linked Servers, monitoring/backup agents).
- [ ] Every database TDE cipher, protector type (Cert vs. EKM), certificate expiration, and SMK/DMK backup verified.
- [ ] All backup jobs audited for `ALGORITHM = AES_256` and backup key retention lifecycle.
- [ ] All Always Encrypted CMKs, AG endpoints, Replication agents, and Database Mail profiles logged.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovery Finding | Control Violated | Risk / Mosca Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| SQL Server 2019 (or 2022 with AGs/Linked Servers on TDS 7.4) | `PQC-T1`, `PQC-T4` | **Critical (HNDL today)** | In-place or side-by-side upgrade to **SQL Server 2025** on **Windows Server 2025** (or Linux with OpenSSL 3.5+). |
| `ForceStrict = 0` or `protocol_version = 1946157060` (TDS 7.4) | `PQC-T1`, `PQC-T2` | **Critical** | Upgrade client drivers first, deploy CA-signed TLS cert with full SANs, then enable `Force Strict Encryption` (`ForceStrict = 1`). |
| `X25519_MLKEM768` missing from `Get-TlsEccCurve` | `PQC-T1` | **High (HNDL)** | Patch Windows Server 2025 (KB5099536+) and configure GPO `ECC Curve Order` with `X25519_MLKEM768` at position 0. |
| Clients using `SQLNCLI11`, `MSOLEDBSQL` v18, ODBC 17-, `System.Data.SqlClient` | `PQC-T3` | **High (Hard Blocker)** | Upgrade to `MSOLEDBSQL19` (19.3+), ODBC 18.4+, `Microsoft.Data.SqlClient` 5.2+/6.x, JDBC 12.8+ *before* enabling `ForceStrict`. |
| `TrustServerCertificate=True` or self-signed cert | `PQC-T2` | **Critical (MitM)** | Issue CA-trusted cert with all FQDNs/Listener SANs; update connection strings to `Encrypt=strict;TrustServerCertificate=False;`. |
| TDE disabled or `key_length = 128` / `TRIPLE_DES` | `PQC-R1` | **Critical** | Rotate/re-encrypt DEK to `AES_256` (`ALTER DATABASE ENCRYPTION KEY REGENERATE WITH ALGORITHM = AES_256`). |
| TDE protected by local RSA-2048 software cert on Tier-0 DB | `PQC-K1`, `PQC-K2` | **High** | Migrate protector to FIPS 140-3 EKM/HSM (Thales/Entrust/AKV EKM Connector) using RSA-3072/4096 now; plan PQC EKM swap. |
| Unencrypted `.bak`/`.trn` files or `AES_128` backups | `PQC-R3` | **Critical (HNDL)** | Enable `WITH ENCRYPTION (ALGORITHM = AES_256)` on native backups or AES-256 immutable backup vault encryption. |
| `.NET Framework 4.8` apps failing TLS 1.3 negotiation | `PQC-T1`, `PQC-A1` | **Medium-High** | Set `SystemDefaultTlsVersions=1` and `SchUseStrongCrypto=1` (64-bit & 32-bit); remove hardcoded `SecurityProtocolType.Tls12`. |

### 4.2 Blast Radius & Operational Caveats (Read Before Modifying Production)

1. **Immediate Breakage from `Force Strict Encryption` (`TDS 8.0`):** Enabling `ForceStrict = 1` immediately rejects **all** legacy drivers (`SQLNCLI`, `MSOLEDBSQL` v18, ODBC 17-, `System.Data.SqlClient`, older JDBC, legacy SSIS/SSRS connections, and older third-party monitoring/backup agents). You **must** upgrade every connecting client before flipping the server flag.
2. **`TrustServerCertificate=True` Removal & SAN Mismatches:** Under `Encrypt=strict`, `TrustServerCertificate` is ignored/rejected. Every DNS alias, AG Listener name, FCI Virtual Network Name (VNN), and multi-subnet alias **must** be present in the certificate's Subject Alternative Name (SAN) list, or clients must specify `HostNameInCertificate`.
3. **SQL Server 2025 Setup / CU Installation TLS 1.2 Caveat:** Microsoft documents that **SQL Server 2025 Setup and Cumulative Update installers still require TLS 1.2 enabled locally during installation/patching**, even when runtime enforces TLS 1.3 exclusively. Do not permanently strip TLS 1.2 from the local host without a patching runbook toggle (or restrict external listeners to TLS 1.3 via TDS 8.0 + Schannel policy while allowing local setup maintenance).
4. **Hybrid ML-KEM ClientHello MTU Fragmentation:** Hybrid `X25519MLKEM768` adds ~1.2 KB to the TLS 1.3 `ClientHello`, pushing it past a single 1,500-byte Ethernet frame. Legacy firewalls, IPS/IDS appliances, or load balancers performing deep packet inspection on TCP port 1433 may drop multi-packet ClientHellos. Test through every firewall/F5/NetScaler hop in Wave 0!
5. **`.NET Framework 4.8` vs. `.NET 8+` Caveat:** `.NET 8+` inherits OS Schannel TLS 1.3 + SymCrypt ML-KEM natively. `.NET Framework 4.8` (used by legacy apps, SSIS, and SSRS) will **not** use TLS 1.3 unless `SystemDefaultTlsVersions=1` and `SchUseStrongCrypto=1` are set in the registry AND application code does not hardcode `ServicePointManager.SecurityProtocol`.
6. **TDE / SMK / DMK Catastrophic Data Loss Risk:** Never rotate or drop a TDE certificate/EKM key or migrate an instance without verified, tested offline backups of the SMK, `master` DMK, and TDE certificates (with private keys).

### 4.3 Approved Compensating Controls (Transitional Bridge Only)
Where a Tier-1/Tier-2 legacy COTS application cannot immediately upgrade off SQL Server 2019 or legacy drivers:
- Isolate the database and application tier inside a dedicated micro-segmented VLAN/VNet with zero external ingress.
- Terminate hybrid PQC TLS 1.3 (`X25519MLKEM768`) via an accredited **IPsec/IKEv2 PQC (RFC 9370) or Envoy/HAProxy OpenSSL 3.5+ sidecar tunnel** between hosts.
- Log a formal `TRANSITIONAL` exception ticket with a hard retirement/upgrade date aligned to Mosca Tier SLAs in `STD-DATA-PQC-001`.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope (Mosca Tier) | Target Window | Key Milestones |
| :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test SQL Server 2025 on WS2025 + Linux OpenSSL 3.5+ | Immediate (Weeks 1–3) | Validate `X25519_MLKEM768` through corporate firewalls/load balancers; test ODBC 18 / `MSOLEDBSQL19` / `Microsoft.Data.SqlClient` / SSIS / SSRS connectivity. |
| **Wave 1 (Drivers & Rest)** | All App/ETL/BI client servers + All TDE/Backup `AES_256` | Q1 2027 | Upgrade all drivers enterprise-wide; re-encrypt any `AES_128`/unencrypted TDE DBs and backups to `AES_256`; deploy automated $\le$ 90-day CA certs with full SANs. |
| **Wave 2 (Tier 2 & Tier 1)** | Standard & High-sensitivity non-Tier-0 Prod clusters | Q1–Q2 2027 | Upgrade OS to WS2025 (or Linux OpenSSL 3.5+) & SQL Server 2025 via rolling AG failover; enable `ForceStrict=1` + `X25519_MLKEM768`. |
| **Wave 3 (Tier 0 Crown Jewels)** | Multi-decade PII/PHI, Financial Ledgers, ERP/Core DBs | Q2–Q4 2027 | Rolling AG migration to WS2025 + SQL Server 2025; migrate TDE/AE protectors to FIPS 140-3 EKM/HSM; enforce `ForceStrict=1` + TLS 1.3 hybrid ML-KEM; disable TLS 1.2 ingress. |

### 5.2 OS & Engine Upgrade Sequencing (Zero/Near-Zero Downtime with Always On AGs)
1. Provision new **Windows Server 2025** (or RHEL 9/10 with OpenSSL 3.5+) nodes running **SQL Server 2025** (with TLS 1.2 temporarily enabled during installation).
2. Join new nodes as secondary replicas to the existing Always On AG (or configure Distributed Availability Group for cross-OS/major-version migration).
3. Install CA-issued SAN TLS certificates on all new replicas; configure GPO `X25519_MLKEM768` (keeping classical fallback curves `curve25519`, `nistP256`, `nistP384` until all clients upgrade).
4. Synchronize, perform planned failover to the SQL Server 2025 / WS2025 primary during a 15–30 minute maintenance window, and decommission legacy nodes.
5. Monitor `sys.dm_exec_connections` for 14 days until **0** legacy TDS 7.4 connections remain, then enable `Force Strict Encryption` (`ForceStrict = 1`).

### 5.3 Rollback Procedure
- **If `ForceStrict = 1` breaks an undiscovered critical client:** Set `ForceStrict = 0` (leaving `ForceEncryption = 1` active so traffic stays encrypted) via SQL Server Configuration Manager / registry and restart the SQL Server service (or fail over AG). RTO: < 5 minutes.
- **If hybrid `X25519_MLKEM768` causes middlebox/firewall drops:** Temporarily disable `X25519_MLKEM768` via `Disable-TlsEccCurve -Name "X25519_MLKEM768"` (reverts immediately to classical TLS 1.3 `curve25519`), resolve firewall inspection MTU/rules, and re-enable.
- **If TDE protector rotation fails:** Restore the verified pre-change certificate/EKM binding from offline vault backup; never drop the old certificate until all dependent full/log backups referencing its thumbprint have aged out of retention.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Enable Hybrid PQC (`X25519_MLKEM768`) & TLS 1.3 on Windows Server 2025

Run on all Windows Server 2025 SQL Server hosts (prefer Domain GPO `Computer Configuration > Administrative Templates > Network > SSL Configuration Settings > ECC Curve Order` in production):

```powershell
# 1. Verify OS supports X25519_MLKEM768 (requires WS2025 + mid-2026 PQC update KB5099536+)
Get-TlsEccCurve

# 2. Enable and prioritize X25519_MLKEM768 at Position 0 while retaining classical TLS 1.3 fallbacks
Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0

# 3. Explicitly enable TLS 1.3 Server & Client in Schannel; disable SSL/TLS 1.0 & 1.1
$disableProtos = @("SSL 2.0", "SSL 3.0", "TLS 1.0", "TLS 1.1")
foreach ($proto in $disableProtos) {
    foreach ($side in @("Server", "Client")) {
        $p = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\$proto\$side"
        New-Item -Path $p -Force | Out-Null
        Set-ItemProperty -Path $p -Name "Enabled" -Value 0 -Type DWord
        Set-ItemProperty -Path $p -Name "DisabledByDefault" -Value 1 -Type DWord
    }
}
foreach ($side in @("Server", "Client")) {
    $p = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\$side"
    New-Item -Path $p -Force | Out-Null
    Set-ItemProperty -Path $p -Name "Enabled" -Value 1 -Type DWord
    Set-ItemProperty -Path $p -Name "DisabledByDefault" -Value 0 -Type DWord
}

# 4. Enforce .NET Framework 4.8 OS-default TLS 1.3 on DB & app hosts (64-bit & 32-bit)
$netPaths = @(
    "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319",
    "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319"
)
foreach ($np in $netPaths) {
    Set-ItemProperty -Path $np -Name "SystemDefaultTlsVersions" -Value 1 -Type DWord
    Set-ItemProperty -Path $np -Name "SchUseStrongCrypto" -Value 1 -Type DWord
}
# Reboot required for Schannel protocol changes to take full effect
```

> **Note on Disabling TLS 1.2:** Keep TLS 1.2 enabled during initial driver migration and SQL Server 2025 CU installations. Once all clients negotiate TDS 8.0 + TLS 1.3 (verified via Task 6), disable TLS 1.2 Server ingress or enforce TLS 1.3-only policy (re-enabling TLS 1.2 locally only inside CU patching windows if required by Microsoft Setup).

### Task 2: Bind CA-Issued TLS Certificate & Enable TDS 8.0 (`Force Strict Encryption`)

#### Windows (SQL Server 2022 / 2025)
```powershell
# 1. Verify certificate meets SQL Server requirements (Server Authentication EKU, FQDN + Listener SANs, private key readable by SQL service account)
$thumbprint = "<LOWERCASE_CERT_THUMBPRINT_NO_SPACES>"
$instanceRegId = "MSSQL17.MSSQLSERVER" # MSSQL16 for SQL 2022, MSSQL17 for SQL 2025
$regPath = "HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\$instanceRegId\MSSQLServer\SuperSocketNetLib"

# 2. Grant SQL Server service account Read permission on the private key via certlm.msc or icacls/CngKey
# 3. Bind certificate and enforce TDS 8.0 Strict Encryption
Set-ItemProperty -Path $regPath -Name "Certificate"     -Value $thumbprint -Type String
Set-ItemProperty -Path $regPath -Name "ForceEncryption" -Value 1 -Type DWord
Set-ItemProperty -Path $regPath -Name "ForceStrict"     -Value 1 -Type DWord

# 4. Restart SQL Server service during approved maintenance window
Restart-Service -Name "MSSQLSERVER" -Force
```

#### Linux (SQL Server 2025 on Linux + OpenSSL 3.5+)
```bash
# 1. Place CA-issued PEM cert & key with strict ownership for mssql user
sudo chown mssql:mssql /etc/ssl/certs/sqlserver.pem /etc/ssl/private/sqlserver.key
sudo chmod 640 /etc/ssl/certs/sqlserver.pem
sudo chmod 600 /etc/ssl/private/sqlserver.key

# 2. Configure mssql-conf for TLS 1.3 and Force Strict Encryption (TDS 8.0)
sudo /opt/mssql/bin/mssql-conf set network.tlscert /etc/ssl/certs/sqlserver.pem
sudo /opt/mssql/bin/mssql-conf set network.tlskey /etc/ssl/private/sqlserver.key
sudo /opt/mssql/bin/mssql-conf set network.tlsprotocols 1.3
sudo /opt/mssql/bin/mssql-conf set network.forceencryption 1
sudo /opt/mssql/bin/mssql-conf set network.forcestrictencryption 1

# 3. Ensure system OpenSSL 3.5+ config prioritizes X25519MLKEM768 (e.g. /etc/ssl/openssl.cnf [system_default_sect])
#    Groups = X25519MLKEM768:X25519:secp384r1:secp256r1
sudo systemctl restart mssql-server
```

### Task 3: Harden TDE (`AES_256`), EKM/HSM Key Wrapping, SMK/DMK & Backup Encryption

```sql
-- 1. Back up Service Master Key (SMK) and master Database Master Key (DMK) to secured HSM/vault share FIRST
USE master;
GO
BACKUP SERVICE MASTER KEY TO FILE = 'E:\SecureKeyVault\SMK_20261205.key'
    ENCRYPTION BY PASSWORD = '<STRONG_VAULT_PASSPHRASE_32_CHARS>';
GO
BACKUP MASTER KEY TO FILE = 'E:\SecureKeyVault\MasterDMK_20261205.key'
    ENCRYPTION BY PASSWORD = '<STRONG_VAULT_PASSPHRASE_32_CHARS>';
GO

-- 2. Register FIPS 140-3 EKM/HSM Provider (example: Azure Key Vault SQL Server Connector; substitute Thales/Entrust DLL for on-prem HSM)
EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
EXEC sp_configure 'EKM provider enabled', 1; RECONFIGURE;
GO
CREATE CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM
    FROM FILE = 'C:\Program Files\SQL Server Connector for Microsoft Azure Key Vault\Microsoft.AzureKeyVaultService.EKM.dll';
GO
CREATE CREDENTIAL sysadmin_ekm_cred
    WITH IDENTITY = '<AKV_VAULT_NAME>',
    SECRET = '<MANAGED_IDENTITY_OR_APP_SECRET>'
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM;
GO
-- Map credential to dedicated TDE login and create/import RSA-3072/4096 EKM Asymmetric Key
CREATE ASYMMETRIC KEY TDE_EKM_Key_2026
    FROM PROVIDER AzureKeyVault_EKM
    WITH PROVIDER_KEY_NAME = 'sql-tier0-tde-kek-2026',
    CREATION_DISPOSITION = OPEN_EXISTING;
GO

-- 3A. Enable AES_256 TDE on an unencrypted database using EKM protector
USE [Tier0CoreLedger];
GO
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2026;
GO
ALTER DATABASE [Tier0CoreLedger] SET ENCRYPTION ON;
GO

-- 3B. Upgrade legacy AES_128 / TRIPLE_DES TDE database to AES_256 and re-wrap with EKM protector
USE [LegacyFinDB];
GO
ALTER DATABASE ENCRYPTION KEY
    REGENERATE WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2026;
GO

-- 3C. Routine annual protector rotation (instant envelope re-wrap, zero data page rewrite!)
USE [Tier0CoreLedger];
GO
ALTER DATABASE ENCRYPTION KEY
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2027;
GO

-- 4. Enforce AES_256 Native Backup Encryption (wrapped by EKM Asymmetric Key)
BACKUP DATABASE [Tier0CoreLedger]
TO DISK = 'F:\Backups\Tier0CoreLedger_Full_20261205.bak'
WITH
    COMPRESSION,
    CHECKSUM,
    ENCRYPTION (
        ALGORITHM = AES_256,
        SERVER ASYMMETRIC KEY = TDE_EKM_Key_2026
    );
GO
```

### Task 4: Harden Always On AGs, Service Broker, Linked Servers, PolyBase, Arc Managed Identity EKM & SSAS

```sql
-- 1. Enforce AES encryption on Always On AG database mirroring endpoints (SQL 2025 uses TLS 1.3 + TDS 8.0)
ALTER ENDPOINT [Hadr_endpoint]
    FOR DATA_MIRRORING (
        ENCRYPTION = REQUIRED ALGORITHM AES
    );
GO

-- 2. Enforce AES encryption on Service Broker endpoints (eliminate legacy RC4 / unencrypted dialogs!)
ALTER ENDPOINT [ServiceBrokerEndpoint]
    FOR SERVICE_BROKER (
        ENCRYPTION = REQUIRED ALGORITHM AES
    );
GO

-- 3. Reconfigure Linked Servers to use MSOLEDBSQL19 with TDS 8.0 Strict Encryption
EXEC master.dbo.sp_dropserver @server = N'FIN_PARTNER_SQL', @droplogins = 'droplogins';
GO
EXEC master.dbo.sp_addlinkedserver
    @server     = N'FIN_PARTNER_SQL',
    @srvproduct = N'',
    @provider   = N'MSOLEDBSQL19',
    @datasrc    = N'sql-fin-01.corp.example.com',
    @provstr    = N'Use Encryption for Data=Strict;Trust Server Certificate=False;Host Name in Certificate=sql-fin-01.corp.example.com;';
GO

-- 4. SQL Server 2025 (Azure Arc-enabled): Passwordless Entra Managed Identity for PolyBase External Data Sources & EKM
--    Eliminates static storage SAS tokens / AKV client secrets on on-premises & IaaS SQL hosts!
CREATE DATABASE SCOPED CREDENTIAL [ManagedIdentityCred]
    WITH IDENTITY = 'Managed Identity';
GO
CREATE EXTERNAL DATA SOURCE [LakehouseParquetDelta]
    WITH (
        LOCATION   = 'abs://curated@corpprodadls.dfs.core.windows.net/',
        CREDENTIAL = [ManagedIdentityCred]
    );
GO
```

**SSAS (Tabular / Multidimensional) & CLI Tooling Checklist (`PQC-T1`, `PQC-T3`):**
* **SSAS Host Hardening:** Run SSAS on **Windows Server 2025** with `X25519_MLKEM768` enabled via GPO, serve external XMLA/HTTP exclusively over HTTPS (`msmdpump.dll` via IIS with TLS 1.3), and install **`MSOLEDBSQL19` (19.3+) / ODBC Driver 18.4+** so SSAS model refreshes succeed against TDS 8.0 SQL Server 2025 sources.
* **DBA & CI/CD Tooling:** Standardize on **SSMS 21+**, Go-based **`sqlcmd` v1.8+** (`-N strict`), **`bcp` v18.4+** (`-Yo` strict encryption), and current **`SqlServer` / `dbatools`** PowerShell modules built on `Microsoft.Data.SqlClient` 5.2+.
* **Containers / Kubernetes:** Mount CA-issued PEM certs via CSI Secrets Store Driver, verify `openssl list -kem-algorithms` includes `X25519MLKEM768` inside the container image, and enforce `MSSQL_FORCE_STRICT_ENCRYPTION=1` via `mssql.conf`.

### Task 5: Upgrade Client Connection Strings Across Application Fleets

| Driver / SDK | Minimum Compliant Version | Required PQC / TDS 8.0 Connection String Parameters |
| :--- | :--- | :--- |
| **ODBC Driver for SQL Server** | `18.4+` | `Driver={ODBC Driver 18 for SQL Server};Server=sql01.corp.example.com;Encrypt=strict;TrustServerCertificate=no;HostNameInCertificate=sql01.corp.example.com;` |
| **OLE DB Driver (`MSOLEDBSQL19`)** | `19.3+` (min `19.2.0`) | `Provider=MSOLEDBSQL19;Data Source=sql01.corp.example.com;Use Encryption for Data=Strict;Trust Server Certificate=False;` |
| **`.NET` (`Microsoft.Data.SqlClient`)** | `5.2+` / `6.x` | `Server=sql01.corp.example.com;Database=AppDB;Encrypt=Strict;TrustServerCertificate=False;` |
| **Java (`mssql-jdbc`)** | `12.8+` (on JDK 21/24+) | `jdbc:sqlserver://sql01.corp.example.com:1433;encrypt=strict;hostNameInCertificate=sql01.corp.example.com;` |

### Task 6: Post-Change Verification (Confirm `COMPLIANT` State)

```sql
-- 1. Confirm ZERO unencrypted or legacy TDS 7.x user connections remain
SELECT
    COUNT(*) AS NonCompliantConnections
FROM sys.dm_exec_connections AS c
JOIN sys.dm_exec_sessions AS s ON c.session_id = s.session_id
WHERE s.is_user_process = 1
  AND (c.encrypt_option <> 'TRUE' OR c.protocol_version <> 134217728);
-- Expected Result: 0

-- 2. Confirm ALL user DBs & tempdb are Encrypted (state=3) with AES 256
SELECT name, dek.encryption_state, dek.key_algorithm, dek.key_length, dek.encryptor_type
FROM sys.databases d
JOIN sys.dm_database_encryption_keys dek ON d.database_id = dek.database_id
WHERE (d.database_id > 4 OR d.name = 'tempdb')
  AND (dek.encryption_state <> 3 OR dek.key_algorithm <> 'AES' OR dek.key_length <> 256);
-- Expected Result: 0 rows
```

```bash
# 3. Verify live TLS 1.3 + Hybrid ML-KEM (X25519MLKEM768) handshake directly against SQL Server TCP 1433!
#    Because TDS 8.0 initiates pure TLS BEFORE any TDS bytes, OpenSSL 3.5+ can verify the live handshake directly:
openssl s_client -connect sql01.corp.example.com:1433 \
  -servername sql01.corp.example.com \
  -tls1_3 -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"

# Expected Output:
#   Protocol  : TLSv1.3
#   Cipher    : TLS_AES_256_GCM_SHA384
#   Server Temp Key: X25519MLKEM768, 1216 bits
#   Verify return code: 0 (ok)
```

---

## 7. Database User & Application Team FAQ

1. **Q: Do we need to rewrite terabytes of existing TDE-encrypted databases for PQC?**  
   **A:** No—if your database already uses `AES_256` TDE, the bulk data pages are already quantum-resilient under NIST and CNSA 2.0. You only rewrite pages if you are upgrading from unencrypted, `AES_128`, or `TRIPLE_DES`. Rotating the TDE protector from a local certificate to an EKM/HSM key (`ALTER DATABASE ENCRYPTION KEY ENCRYPTION BY SERVER ...`) is an instant metadata re-wrap with zero data rewrite.
2. **Q: Why did our application break with *"The certificate chain was issued by an authority that is not trusted"* after upgrading to `MSOLEDBSQL19` or `Encrypt=Strict`?**  
   **A:** TDS 8.0 strictly validates the server certificate chain and hostname against your machine's Trusted Root CA store and ignores `TrustServerCertificate=True`. Ensure your SQL Server has an enterprise CA-issued certificate whose SANs match the exact hostname/AG Listener you connect to, and that your client host trusts that internal root CA.
3. **Q: Does enabling hybrid `X25519_MLKEM768` slow down SQL queries?**  
   **A:** No. Key exchange occurs **only once during the TLS 1.3 connection handshake**, adding ~0.1–0.3 ms per new TCP connection. Because application connection pools reuse connections—and TLS 1.3 saves an entire round-trip compared to TLS 1.2—end-to-end query latency is unchanged or slightly faster.
4. **Q: Our app connects via a CNAME alias (e.g., `erp-db.corp.example.com`) rather than the server hostname. Will `Encrypt=Strict` fail?**  
   **A:** It will fail unless either (a) the CNAME is added to the SQL Server TLS certificate's SAN list (recommended), or (b) your connection string includes `HostNameInCertificate=<actual_cert_CN_or_SAN>`.
5. **Q: We still run `.NET Framework 4.8` apps on Windows Server 2022/2025. Do we have to rewrite them in `.NET 8` for TLS 1.3 / PQC?**  
   **A:** Not immediately for TLS 1.3. You must migrate from `System.Data.SqlClient` to `Microsoft.Data.SqlClient` 5.2+ (which supports `.NET Framework 4.6.2+`), apply the `SystemDefaultTlsVersions=1` and `SchUseStrongCrypto=1` registry keys, and remove any hardcoded `ServicePointManager.SecurityProtocol` statements so `.NET 4.8` inherits Windows Server 2025 Schannel + SymCrypt ML-KEM.
6. **Q: Why did SQL Server 2025 CU patching fail after we disabled TLS 1.2 globally?**  
   **A:** Microsoft SQL Server 2025 Setup and CU installers still require TLS 1.2 locally during installation steps. Keep TLS 1.2 enabled inside the controlled maintenance window during patching, or enforce TLS 1.3 externally via TDS 8.0 + network/Schannel policy while allowing local setup tasks.
7. **Q: What happens to existing SSIS packages and SSRS reports when we flip `Force Strict Encryption` on a SQL Server database?**  
   **A:** Any SSIS package using `SQLNCLI11` or `MSOLEDBSQL` v18—or any SSRS/PBIRS data source without updated drivers—will fail immediately. Always execute the [SSIS PQC SOP](ssis.md) and [SSRS/PBIRS PQC SOP](ssrs.md) driver upgrades **before** enabling `ForceStrict = 1` on target SQL Servers.
8. **Q: Is `tempdb` encrypted when we turn on TDE?**  
   **A:** Yes. The moment any single user database on a SQL Server instance enables TDE, SQL Server automatically encrypts `tempdb` using `AES_256`. Always verify `tempdb` in `sys.dm_database_encryption_keys` during Discovery and Verification.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](../azure/azure-sql.md)
- [SOP: SQL Server Integration Services (SSIS)](ssis.md)
- [SOP: SQL Server Reporting Services (SSRS & PBIRS)](ssrs.md)
- [SOP: Azure Data Factory (ADF & SHIR)](../azure/data-factory.md)
- [SOP: Oracle Database (On-Prem, Exadata, OCI, @Azure, @GCP)](oracle-database.md)
- [SOP: Snowflake](snowflake.md)
