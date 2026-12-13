---
type: Runbook
title: "SOP: SQL Server Integration Services (SSIS) Post-Quantum Cryptography (PQC) Migration"
description: "On-premises and IaaS SQL Server Integration Services (SSIS 2019/2022/2025) running the SSIS Catalog (SSISDB), SSIS Scale Out (Master/Worker), legacy File System / msdb Package Deployment Model packages, Visual Studio."
tags: [pqc, security, cryptography, sop, ssis, ssisdb, etl, tds-8, tls-1.3, sftp, pgp, windows-server-2025]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: SQL Server Integration Services (SSIS) Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-SSIS-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** `2026-12-05`  
> **Scope:** On-premises and IaaS SQL Server Integration Services (SSIS 2019/2022/2025) running the SSIS Catalog (`SSISDB`), SSIS Scale Out (Master/Worker), legacy File System / `msdb` Package Deployment Model packages, Visual Studio SSDT developer workstations, and Azure-SSIS Integration Runtimes (Azure-SSIS IR).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

SSIS sits at the highest-risk intersection for **Harvest Now, Decrypt Later (HNDL)** attacks in enterprise data estates: it extracts bulk regulated data across dozens of heterogeneous databases, stages files on disk, moves B2B feeds over FTP/SFTP/PGP, and holds hundreds of privileged service credentials.

### Cryptographic Layers in SSIS

1. **SSIS Catalog (`SSISDB`) Encryption Hierarchy:**
   - Sensitive project/package parameters, environment variables, and connection string passwords stored in `SSISDB` are encrypted by per-project symmetric keys generated with the catalog's **`ENCRYPTION_ALGORITHM`** property (default `AES_256`, but legacy upgrades may still run `AES_128`, `TRIPLE_DES_3KEY`, or `DES`).
   - Those symmetric keys are protected by certificates wrapped by the `SSISDB` **Database Master Key (DMK)**, which in turn is protected by the SQL Server **Service Master Key (SMK)**.
2. **Package Protection Levels (Legacy `.dtsx` / `msdb`):**
   - Legacy file-system and `msdb` packages rely on `DTS:ProtectionLevel` (Windows DPAPI user keys or password-based symmetric encryption using legacy PBKDF/3DES/AES wrapping). Migrating to the **Project Deployment Model (`SSISDB` + `ServerStorage`)** or externalizing secrets to Azure Key Vault / HashiCorp Vault eliminates vulnerable local package encryption.
3. **Outbound Database & API Transport (Drivers + Host Schannel/.NET):**
   - SSIS executes as a **`.NET Framework 4.8` / native C++ runtime (`ISServerExec.exe` / `DTExec.exe`)** in both **64-bit and 32-bit (WoW64)** modes.
   - All OLE DB (`MSOLEDBSQL19`), ODBC (Driver 18+), ADO.NET (`Microsoft.Data.SqlClient`), HTTP/REST, and Scale-Out Master/Worker TLS channels rely on **Windows Schannel + SymCrypt** on the SSIS execution host (plus `.NET Framework 4.8` `SystemDefaultTlsVersions` & `SchUseStrongCrypto` registry settings).
4. **External File Transfer & Script Tasks (Primary HNDL Blind Spots):**
   - Built-in SSIS **FTP Task** transmits credentials and payloads in **plaintext** (does not support FTPS or SFTP).
   - Third-party SFTP tasks (WinSCP, KingswaySoft, COZYROC, CozyRoc/nSoftware) and **Execute Process Tasks** invoking `gpg.exe` / `pgp.exe` / `psftp.exe` frequently retain legacy RSA-2048 PGP keys or classical Diffie-Hellman SSH key exchange.

### December 2026 PQC Readiness Snapshot

| Component | Dec 2026 PQC Status | Notes & Prerequisites |
| :--- | :--- | :--- |
| **SSIS Host OS (Windows Server 2025 + SymCrypt)** | **GA (Hybrid ML-KEM)** | Enables `X25519_MLKEM768` TLS 1.3 for all Schannel-backed drivers (`MSOLEDBSQL19`, ODBC 18+, `Microsoft.Data.SqlClient`, Scale Out) once WS2025 PQC update (KB5099536+) and `.NET 4.8` registry keys are applied. |
| **SSISDB Encryption (`AES_256`) + TDE (`AES_256`)** | **Quantum-Resilient Today** | `ENCRYPTION_ALGORITHM = AES_256` plus SQL Server TDE `AES_256` on `SSISDB` and `msdb` meets `PQC-R1`. |
| **Database Drivers (SQL Server / Oracle / Postgres / Snowflake)** | **GA (TLS 1.3) / Hybrid Ready** | `MSOLEDBSQL19` (19.3+), ODBC 18.4+, `Microsoft.Data.SqlClient` 5.2+ support TDS 8.0 + TLS 1.3; Oracle ODP.NET 23ai/26ai, Npgsql 8+, Snowflake ODBC 3.x support TLS 1.3 + PQC via OS/OpenSSL 3.5+. |
| **Third-Party SFTP Tasks (WinSCP / KingswaySoft / COZYROC)** | **GA on Current Releases** | WinSCP 6.5+ (PuTTY 0.82+/0.83+ backend) and updated KingswaySoft/COZYROC suites support `mlkem768x25519-sha256` (OpenSSH 9.9+/10.0+ PQC KEX). Legacy builds do not. |
| **PGP / GPG Execute Process & Script Tasks** | **Transitional $\rightarrow$ Replace** | Legacy RSA-2048 PGP drops are **Non-Compliant**; migrate to cloud-to-cloud TLS 1.3 hybrid transfer, PQC-SFTP, or OpenPGP PQC (GnuPG 2.5+ / RFC 9580 + ML-KEM). |
| **Azure-SSIS Integration Runtime (IR)** | **Transitional** | Managed Windows host OS managed by Microsoft (Azure QSP roadmap); requires custom setup (`main.cmd`) to install `MSOLEDBSQL19` / ODBC 18+ / PQC SFTP clients and enforce `.NET 4.8` TLS 1.3 registry keys. |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

Mapped directly to [`STD-DATA-PQC-001`](../standard.md):

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | SSIS hosts on **Windows Server 2025** with `X25519_MLKEM768` prioritized, `.NET 4.8` OS-default TLS enabled, and all SQL/API connections using **TDS 8.0 / TLS 1.3**. | SSIS hosts on WS2022 or Azure-SSIS IR enforcing classical TLS 1.3 + TDS 8.0 over Private Link / isolated VNet while WS2025 migration or Azure host PQC GA is tracked. | TLS 1.0/1.1/1.2 fallback, unencrypted OLE DB/ODBC/HTTP connections, or missing `SystemDefaultTlsVersions` in `.NET 4.8`. |
| **PQC-T2** | **Certificate Validation** | `Encrypt=Strict` / `Use Encryption for Data=Strict` and `TrustServerCertificate=False` across all connection managers; strict CA validation on HTTPS/REST and Scale Out Master/Worker certs. | Same as Compliant (no transitional exception for MitM bypass). | `TrustServerCertificate=True`, `Encrypt=Optional`/`False`, `ServerCertificateValidationCallback => true` in Script Tasks, or self-signed certs. |
| **PQC-T3** | **Connection Managers & Drivers** | `MSOLEDBSQL19` (19.3+), ODBC Driver 18.4+, `Microsoft.Data.SqlClient` 5.2+, Oracle 23ai/26ai, Postgres ODBC 16+/Npgsql 8+ deployed uniformly across SSIS servers, SSDT dev boxes, and Azure-SSIS IR. | Current-gen TLS 1.3 drivers installed on WS2022/Azure-SSIS IR ready for hybrid ML-KEM flag-flip on OS upgrade. | Legacy `SQLNCLI` / `SQLNCLI11`, `MSOLEDBSQL` (v18), `System.Data.SqlClient`, ODBC Driver 17-, legacy Oracle 19c client without TLS 1.3, or 32-bit legacy Jet/OLEDB drivers. |
| **PQC-T4** | **East-West / Scale Out & Staging** | SSIS Scale Out Master-Worker gRPC/TLS 1.3 with `X25519_MLKEM768` + mTLS CA certs; staging file shares using SMB 3.1.1 (`AES-256-GCM`) encryption. | Scale Out Master-Worker over classical TLS 1.3 on isolated private VNet; SMB 3.1.1 encryption enforced. | Unencrypted SMB 2/3.0 staging shares, Scale Out using self-signed certs on TLS 1.2, or plaintext cross-datacenter ETL streams. |
| **PQC-T5** | **External B2B Feeds (FTP/SFTP/PGP)** | Zero `FTP Task` usage; SFTP tasks enforcing `mlkem768x25519-sha256` (WinSCP 6.5+ / OpenSSH 9.9+/10.0+); PGP replaced with TLS 1.3 hybrid API/cloud sharing or OpenPGP PQC (`ML-KEM`). | SFTP over ECDH + `aes256-gcm@openssh.com` with ephemeral staging and tracked partner upgrade to OpenSSH PQC / cloud-native sharing. | **Built-in SSIS FTP Task**, FTPS on TLS 1.2, legacy RSA-2048/1024 PGP/GPG Execute Process Tasks, or SSH RSA/SHA-1 KEX. |
| **PQC-R1** | **SSISDB & Staging Encryption at Rest** | `SSISDB` `ENCRYPTION_ALGORITHM = AES_256`; SQL Server TDE `AES_256` on `SSISDB` and `msdb`; BitLocker `AES-256-XTS` on SSIS host local buffer/staging/temp drives. | None — `AES_256` is universally available today. | `SSISDB` using `DES`, `TRIPLE_DES`, `TRIPLE_DES_3KEY`, `DESX`, `AES_128`, or `AES_192`; unencrypted `SSISDB` TDE; unencrypted flat-file staging disks. |
| **PQC-R2** | **Hashing & Integrity** | `SHA-384` / `SHA-512` (or `SHA-256`) in Script Tasks / file checksum validations (`Get-FileHash -Algorithm SHA384`). | `SHA-256` where partner checksum manifests require it. | `MD5` or `SHA-1` file integrity checks or legacy hash functions in SSIS Script Components / custom transforms. |
| **PQC-R3** | **SSISDB & Package Backups** | `SSISDB` and `msdb` backed up with `ENCRYPTION (ALGORITHM = AES_256)` wrapped via EKM/HSM key; `SSISDB` DMK backed up to vault; `.ispac` artifacts stored in encrypted Git/artifact repos. | `AES_256` backups with RSA-3072/4096 protector inside KMS/HSM. | Unencrypted `SSISDB` `.bak` files, unbacked-up `SSISDB` DMK, or plaintext `.dtsConfig` files containing passwords on disk/Git. |
| **PQC-R4** | **Package Protection & Secrets** | Project Deployment Model (`ServerStorage` in `SSISDB`) with sensitive parameters sourced dynamically from Azure Key Vault / HashiCorp Vault (zero embedded credentials in `.dtsx`). | `ServerStorage` (`SSISDB` `AES_256`) with strict RBAC and annual DMK/credential rotation while Key Vault integration rolls out. | `DontSaveSensitive` with cleartext `.dtsConfig` passwords, `EncryptSensitiveWithUserKey`, or `EncryptSensitiveWithPassword` / `EncryptAllWithPassword` on file system. |
| **PQC-K1** | **KEK Wrapping (SSISDB DMK / SMK / Vault)** | `SSISDB` DMK wrapped by SMK + EKM/HSM TDE protector; external secrets in FIPS 140-3 KMS/Key Vault using symmetric AES-256 / PQC wrapping. | `SSISDB` DMK protected by SMK + RSA-3072/4096 TDE cert on Tier-1/Tier-2 servers. | Lost/unbacked `SSISDB` DMK password, hard-coded passwords in `.dtsx` XML or SQL Agent `/DECRYPT` command lines. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | Secret store (Azure Key Vault Managed HSM / CyberArk / HashiCorp Vault HSM) FIPS 140-3 compliant on PQC track. | FIPS 140-2/3 Key Vault / Vault with documented PQC roadmap. | Local DPAPI-only user-key encryption tied to individual developer accounts or service account profiles. |
| **PQC-K3** | **Automated Key & Credential Rotation** | Automated rotation ($\le$ 90 days Tier-0; $\le$ 365 days Tier-1/2) of external DB/SFTP credentials in Key Vault + annual `SSISDB` DMK backup/restore DR test. | Semi-automated annual rotation with tested `SSISDB` restore (`OPEN MASTER KEY` + `ALTER MASTER KEY ADD ENCRYPTION BY SERVICE MASTER KEY`). | Static service passwords never rotated; untested `SSISDB` DR recovery. |
| **PQC-K4** | **Key & Secret Import Path** | Secrets provisioned via CI/CD workload identity directly into Key Vault / `SSISDB` over TLS 1.3; strict Prod/Non-Prod isolation. | TLS 1.3 manual vault entry by privileged operators. | Plaintext `.dtsConfig` or password spreadsheets emailed or committed to source control. |
| **PQC-I1** | **Execution & Source Auth** | gMSA / Kerberos AES-256 or Azure Managed Identity (on Azure-SSIS IR / Arc-enabled servers) for database and storage auth; SFTP Ed25519/PQC-ready host/user keys rotated $\le$ 90 days. | Kerberos AES-256 + Key Vault dynamic credentials. | Static SQL logins, SQL Agent proxy accounts with non-expiring passwords, or static RSA-2048 SSH keys without rotation. |
| **PQC-I2** | **PKI & Scale Out Certificates** | Internal PKI issuing automated $\le$ 90-day certs for SSIS Scale Out Master & Workers, ready for `ML-DSA` swap. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs. | Multi-year static self-signed Scale Out certificates generated at install time. |
| **PQC-I3** | **Package & Custom Assembly Signing** | `.ispac` deployment bundles and custom C# SSIS task DLLs signed in CI/CD (ECDSA P-384 $\rightarrow$ `ML-DSA`); `CheckSignatureOnLoad` enforced where supported. | Automated CI/CD Authenticode/artifact signing with SHA-256+. | Unsigned third-party SSIS task DLLs in GAC or unverified `.ispac` deployments from developer desktops. |
| **PQC-I4** | **Execution & Audit Logs** | `SSISDB.catalog.event_messages` & SQL Agent execution logs forwarded to immutable WORM SIEM with SHA-384/512 digests. | Immutable WORM log archive with SHA-256+ integrity checks. | Local volatile logs only or verbose logging inadvertently capturing plaintext secrets. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Zero hardcoded `ServicePointManager.SecurityProtocol`, zero legacy `System.Security.Cryptography` DES/3DES/RSA-1024/MD5 in Script Tasks; connection strings parameterized via `SSISDB` Environments. | Partial parameterization; quarterly automated `.dtsx` XML scan in CI/CD. | Hardcoded connection strings, hardcoded `Tls12` in Script Tasks, or custom encryption code inside C#/VB.NET Script Components. |
| **PQC-A2** | **Buffer & Column Sizing** | SSIS data flow columns (`DT_BYTES`/`DT_IMAGE`/`DT_NTEXT`) and staging tables handling certificates, tokens, or signatures sized $\ge$ 16 KB (`VARBINARY(MAX)` / `NVARCHAR(MAX)`). | Audited and ticketed prior to `ML-DSA` cert/signature ingestion. | Narrow `DT_STR(512)` / `DT_BYTES(2048)` data flow columns truncating PQC certs/signatures. |
| **PQC-A3** | **Procurement & Vendor Governance** | Third-party SSIS component vendors (KingswaySoft, COZYROC, ZappySys, CData, Pragmatic Works) vetted for TDS 8.0, TLS 1.3, and PQC SFTP/KEM support. | Vendor PQC roadmaps requested and logged. | Renewing EOL SSIS connector packs that bundle outdated OpenSSL 1.1.1 / PuTTY 0.7x / legacy drivers. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 T-SQL: Audit `SSISDB` Encryption Algorithm, TDE, Parameters & Legacy `msdb` Packages

```sql
-- 1. Check SSISDB catalog ENCRYPTION_ALGORITHM (MUST be AES_256)
USE SSISDB;
GO
SELECT property_name, property_value
FROM catalog.catalog_properties
WHERE property_name IN ('ENCRYPTION_ALGORITHM', 'SCHEMA_VERSION', 'VERSION_BUILD');

-- 2. Verify SSISDB and msdb TDE status (MUST be AES 256, state=3)
SELECT
    d.name AS DatabaseName,
    dek.encryption_state,
    dek.key_algorithm,
    dek.key_length,
    dek.encryptor_type
FROM sys.databases AS d
LEFT JOIN sys.dm_database_encryption_keys AS dek ON d.database_id = dek.database_id
WHERE d.name IN ('SSISDB', 'msdb');

-- 3. Audit non-sensitive SSISDB connection strings & environment variables for legacy drivers or weak TLS flags
SELECT
    f.name AS FolderName,
    p.name AS ProjectName,
    op.object_name AS PackageOrProject,
    op.parameter_name,
    op.design_default_value AS DefaultVal,
    op.default_value AS ConfiguredVal,
    op.sensitive
FROM SSISDB.internal.object_parameters AS op
JOIN SSISDB.catalog.projects AS p ON op.project_id = p.project_id
JOIN SSISDB.catalog.folders AS f ON p.folder_id = f.folder_id
WHERE op.sensitive = 0
  AND (
      CAST(op.design_default_value AS nvarchar(max)) LIKE '%SQLNCLI%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%MSOLEDBSQL;%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%MSOLEDBSQL.1%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%ODBC Driver 1[0-7]%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%TrustServerCertificate=True%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%Encrypt=False%'
   OR CAST(op.design_default_value AS nvarchar(max)) LIKE '%Encrypt=Optional%'
   OR CAST(op.default_value AS nvarchar(max)) LIKE '%SQLNCLI%'
   OR CAST(op.default_value AS nvarchar(max)) LIKE '%TrustServerCertificate=True%'
  );

-- 4. Audit SSISDB Environment Variables for legacy drivers / weak encryption flags
SELECT
    f.name AS FolderName, e.name AS EnvironmentName,
    ev.name AS VarName, ev.type, ev.sensitive, ev.value
FROM SSISDB.catalog.environment_variables AS ev
JOIN SSISDB.catalog.environments AS e ON ev.environment_id = e.environment_id
JOIN SSISDB.catalog.folders AS f ON e.folder_id = f.folder_id
WHERE ev.sensitive = 0
  AND (
      CAST(ev.value AS nvarchar(max)) LIKE '%SQLNCLI%'
   OR CAST(ev.value AS nvarchar(max)) LIKE '%MSOLEDBSQL;%'
   OR CAST(ev.value AS nvarchar(max)) LIKE '%TrustServerCertificate=True%'
   OR CAST(ev.value AS nvarchar(max)) LIKE '%ftp://%'
  );

-- 5. Discover legacy MSDB-stored SSIS packages (Package Deployment Model)
SELECT
    p.name AS PackageName,
    f.foldername,
    p.packagetype,
    p.vermajor, p.verminor,
    p.createdate
FROM msdb.dbo.sysssispackages AS p
LEFT JOIN msdb.dbo.sysssispackagefolders AS f ON p.folderid = f.folderid
WHERE f.foldername NOT IN ('Data Collector', 'Maintenance Plans')
ORDER BY p.createdate DESC;

-- 6. Audit SQL Agent SSIS job steps for /DECRYPT passwords or 32-bit /X86 execution flags
SELECT
    j.name AS JobName, js.step_id, js.step_name, js.subsystem, js.command
FROM msdb.dbo.sysjobs AS j
JOIN msdb.dbo.sysjobsteps AS js ON j.job_id = js.job_id
WHERE js.subsystem = 'SSIS'
  AND (js.command LIKE '%/DECRYPT%' OR js.command LIKE '%/FILE%' OR js.command LIKE '%/SQL%' OR js.command LIKE '%/X86%');
```

### 3.2 PowerShell: Scan `.dtsx`, `.conmgr`, and `.ispac` Repositories for PQC & HNDL Hotspots

Run this scanner against your SSIS Git repositories, build servers, and legacy file-system package shares to uncover **Protection Levels, legacy providers, plaintext FTP Tasks, SFTP tasks, PGP/GPG calls, and hardcoded `.NET` TLS/crypto in Script Tasks**:

```powershell
param(
    [Parameter(Mandatory=$true)][string]$RootPath,
    [string]$OutputCsv = ".\ssis-pqc-cbom-findings.csv"
)

$findings = [System.Collections.Generic.List[object]]::new()

# Expand any .ispac archives to a temporary folder for inspection
$tempDir = Join-Path $env:TEMP ("ispac_scan_" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $tempDir | Out-Null
Get-ChildItem -Path $RootPath -Recurse -Filter "*.ispac" -ErrorAction SilentlyContinue | ForEach-Object {
    $dest = Join-Path $tempDir $_.BaseName
    Expand-Archive -Path $_.FullName -DestinationPath $dest -Force
}

$files = @(Get-ChildItem -Path $RootPath, $tempDir -Recurse -Include "*.dtsx","*.conmgr","*.dtsConfig" -ErrorAction SilentlyContinue)

$patterns = [ordered]@{
    "ProtectionLevel_Insecure"   = 'DTS:ProtectionLevel="(0|1|2|3|4)"' # 0=DontSaveSensitive, 1=UserKey, 2/3=Password, 4=AllUserKey
    "Legacy_SQLNCLI"             = 'SQLNCLI(10|11)?\.1?'
    "Legacy_MSOLEDBSQL_v18"      = 'Provider=MSOLEDBSQL(\.1)?;'
    "Legacy_ODBC_17_Or_Older"    = 'ODBC Driver (11|13|17) for SQL Server|SQL Server Native Client'
    "Legacy_SystemDataSqlClient" = 'System\.Data\.SqlClient'
    "Weak_TrustServerCert"       = 'TrustServerCertificate\s*=\s*(True|Yes|1)|Trust Server Certificate\s*=\s*(True|Yes|1)'
    "Weak_EncryptOptionalFalse"  = 'Encrypt\s*=\s*(False|No|Optional|0)|Use Encryption for Data\s*=\s*(False|Optional)'
    "HNDL_Plaintext_FTP_Task"    = 'Microsoft\.FtpTask|DTS:CreationName="FTP"|ConnectionManager.*FTP'
    "HNDL_SFTP_Task"             = 'SFTP|WinSCP|KingswaySoft.*SFTP|CozyRoc.*SFTP|psftp\.exe|sftp\.exe'
    "HNDL_PGP_GPG_Process"       = 'gpg\.exe|gpg2\.exe|pgp\.exe|GnuPG|OpenPGP|BouncyCastle\.Bcpg'
    "Hardcoded_NET_TLS12_Or_Old" = 'SecurityProtocolType\.(Ssl3|Tls|Tls11|Tls12)\b'
    "Script_CertValidationBypass"= 'ServerCertificateValidationCallback'
    "Script_Legacy_Crypto"       = '(MD5|SHA1|DES|TripleDES|RC2|RSACryptoServiceProvider)\b'
}

foreach ($file in $files) {
    $content = Get-Content -Path $file.FullName -Raw -ErrorAction SilentlyContinue
    if (-not $content) { continue }
    foreach ($rule in $patterns.Keys) {
        $matches = [regex]::Matches($content, $patterns[$rule], [System.Text.RegularExpressions.RegexOptions]::IgnoreCase)
        if ($matches.Count -gt 0) {
            $findings.Add([PSCustomObject]@{
                File      = $file.FullName
                Rule      = $rule
                HitCount  = $matches.Count
                Sample    = ($matches[0].Value -replace '[\r\n]+',' ').Substring(0, [Math]::Min(100, $matches[0].Value.Length))
            })
        }
    }
}

Remove-Item -Path $tempDir -Recurse -Force -ErrorAction SilentlyContinue
$findings | Export-Csv -Path $OutputCsv -NoTypeInformation
$findings | Group-Object Rule | Sort-Object Count -Descending | Format-Table Name, Count -AutoSize
Write-Host "Full CBOM findings exported to $OutputCsv"
```

### 3.3 PowerShell: Inventory SSIS Host OS, Schannel, `.NET 4.8` (64-bit & 32-bit), Drivers & SFTP Binaries

```powershell
# Run as Administrator on every SSIS Execution Server, Scale Out Worker, and SSDT Dev Machine
[PSCustomObject]@{
    Hostname         = $env:COMPUTERNAME
    OS               = (Get-CimInstance Win32_OperatingSystem).Caption
    Build            = (Get-CimInstance Win32_OperatingSystem).BuildNumber
    TlsEccCurves     = (Get-TlsEccCurve) -join ", "
    Net48_64_SysDef  = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SystemDefaultTlsVersions
    Net48_64_Strong  = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SchUseStrongCrypto
    Net48_32_SysDef  = (Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SystemDefaultTlsVersions
    Net48_32_Strong  = (Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SchUseStrongCrypto
    MSOLEDBSQL19_64  = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\MSOLEDBSQL19" -ErrorAction SilentlyContinue).InstalledVersion
    MSOLEDBSQL19_32  = (Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\MSOLEDBSQL19" -ErrorAction SilentlyContinue).InstalledVersion
    ODBC18_Drivers   = ((Get-OdbcDriver | Where-Object { $_.Name -like "*ODBC Driver 18*" }).Platform -join ",")
    WinSCP_Version   = (Get-Item "C:\Program Files (x86)\WinSCP\WinSCP.exe" -ErrorAction SilentlyContinue).VersionInfo.ProductVersion
    OpenSSH_Version  = (& ssh.exe -V 2>&1) -join " "
} | Format-List
```

### 3.4 CBOM Discovery Checklist
- [ ] `SSISDB` `ENCRYPTION_ALGORITHM` and TDE status captured for every SSIS Catalog instance.
- [ ] All `.ispac`, `.dtsx`, `.conmgr`, `.dtsConfig`, and `msdb` packages scanned for protection levels, legacy drivers, FTP/SFTP/PGP tasks, and Script Task crypto.
- [ ] Every SSIS execution host (both 64-bit and 32-bit drivers!), Scale Out Worker, SSDT developer machine, and Azure-SSIS IR inventoried.
- [ ] All external B2B file transfer partners using FTP, SFTP, or PGP mapped to Mosca Tiers (`0`/`1`/`2`).

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovery Finding | Control Violated | Risk / Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `SSISDB` `ENCRYPTION_ALGORITHM` != `AES_256` | `PQC-R1` | **Critical** | Back up `SSISDB` + DMK, enter single-user mode, run `EXEC catalog.configure_catalog 'ENCRYPTION_ALGORITHM', 'AES_256'`. |
| `DTS:ProtectionLevel` = `0,1,2,3,4` or `msdb`/file-system packages | `PQC-R4`, `PQC-K1` | **High** | Convert to Project Deployment Model (`SSISDB` `ServerStorage`) and move secrets to Azure Key Vault / HashiCorp Vault; delete `.dtsConfig` credential files. |
| `SQLNCLI11`, `MSOLEDBSQL` v18, `System.Data.SqlClient`, ODBC 17- | `PQC-T3`, `PQC-T1` | **Critical (Breaks on TDS 8.0)** | Install `MSOLEDBSQL19` (19.3+) and ODBC 18.4+ (64-bit & 32-bit); update `.conmgr` / `.dtsx` providers and connection strings to `Encrypt=Strict;TrustServerCertificate=False;`. |
| Built-in SSIS `FTP Task` (`Microsoft.FtpTask`) | `PQC-T5` | **Critical (Plaintext HNDL)** | Decommission immediately; replace with PQC-capable SFTP (`mlkem768x25519-sha256`), HTTPS TLS 1.3 API, or direct cloud storage transfer (AzCopy/ADLS/GCS). |
| Legacy SFTP (`WinSCP < 6.5`, old KingswaySoft/COZYROC) | `PQC-T5` | **High (HNDL)** | Upgrade WinSCP to 6.5+ / OpenSSH 9.9+/10.0+ / latest KingswaySoft or COZYROC; negotiate `mlkem768x25519-sha256` with partners. |
| Execute Process / Script Task invoking RSA-2048 `gpg.exe`/`pgp.exe` | `PQC-T5`, `PQC-R3` | **Critical (Multi-year HNDL)** | Migrate partners to direct TLS 1.3 hybrid API / cloud sharing (Delta Sharing, Azure Blob/GCS Private Link) or OpenPGP PQC (GnuPG 2.5+ ML-KEM). |
| Missing `Wow6432Node` `.NET 4.8` TLS registry keys | `PQC-T1` | **High** | Apply `SystemDefaultTlsVersions=1` and `SchUseStrongCrypto=1` to **both** 64-bit and 32-bit (`Wow6432Node`) registry hives. |
| Hardcoded `ServicePointManager.SecurityProtocol = Tls12` in Script Tasks | `PQC-A1`, `PQC-T1` | **High** | Remove hardcoded TLS protocol assignments in C#/VB.NET Script Tasks and recompile/redeploy `.ispac`. |

### 4.2 Blast Radius & Operational Caveats

1. **The 32-Bit (`DTExec.exe` / SSDT) vs. 64-Bit Trap:** Visual Studio SSDT designs packages in 32-bit/64-bit hybrid tooling, and many legacy Excel/Access/Oracle SSIS packages still execute with the `/X86` (32-bit) runtime flag. If you only install 64-bit `MSOLEDBSQL19` / ODBC 18 or only set 64-bit `.NET 4.8` registry keys, 32-bit package executions will silently fall back to TLS 1.2 or fail outright. Always patch **both 64-bit and 32-bit (`Wow6432Node`)**!
2. **`MSOLEDBSQL19` Breaking Change (`Encrypt` Data Type & Default):** In `MSOLEDBSQL19`, `Use Encryption for Data` changed from boolean to string (`Optional`, `Mandatory`, `Strict`) and defaults to **`Mandatory`** with strict certificate verification. Existing packages pointing to dev/test SQL Servers with self-signed certificates will fail immediately until CA-signed certificates are deployed to those SQL instances.
3. **`SSISDB` Single-User Downtime:** Changing `ENCRYPTION_ALGORITHM` via `catalog.configure_catalog` requires `ALTER DATABASE SSISDB SET SINGLE_USER WITH ROLLBACK IMMEDIATE`, which aborts running ETL jobs and re-encrypts every sensitive parameter/environment variable in `SSISDB`. Schedule this in a clean ETL quiet window with SQL Agent disabled.
4. **Azure-SSIS IR Ephemeral Nodes:** Any driver or registry fix applied manually to an Azure-SSIS IR VM is wiped when the IR restarts or scales. All driver installs (`MSOLEDBSQL19`, ODBC 18+, WinSCP 6.5+) and `.NET 4.8` registry keys **must** be baked into the Azure-SSIS IR **Custom Setup Script (`main.cmd`)** in Azure Blob Storage.
5. **External B2B Partner Dependency (SFTP/PGP):** You cannot unilaterally enforce `mlkem768x25519-sha256` or OpenPGP PQC until the external bank/clearinghouse/vendor upgrades its SFTP/PGP endpoint. Classify unupgraded Tier-0 partner feeds as `TRANSITIONAL` only when using ECDH + AES-256-GCM with an active vendor remediation ticket and zero long-term RSA-wrapped file archiving.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Target Window | Key Milestones |
| :--- | :--- | :--- | :--- |
| **Wave 0 (Dev/SSDT Canary)** | Dev SSIS Server (WS2025) + Dev SSDT Workstations | Weeks 1–3 | Install `MSOLEDBSQL19` / ODBC 18 (x64+x86), apply `.NET 4.8` keys & `X25519_MLKEM768`; test package builds & execution against TDS 8.0 SQL Server 2025. |
| **Wave 1 (`SSISDB` & Plaintext Kill)** | All `SSISDB` catalogs + all `FTP Task` / cleartext `.dtsConfig` packages | Q1 2027 | Upgrade `SSISDB` to `AES_256` + TDE `AES_256`; back up all `SSISDB` DMKs; eliminate 100% of `FTP Task` & `.dtsConfig` plaintext passwords. |
| **Wave 2 (Drivers & Package Refactor)** | All Prod SSIS Servers, Scale Out Workers, Azure-SSIS IR | Q1–Q2 2027 | Deploy `MSOLEDBSQL19` / ODBC 18+ / updated third-party connectors; refactor `.conmgr`/Script Tasks to `Encrypt=Strict` + remove hardcoded `Tls12`. **Complete BEFORE target SQL Servers flip `ForceStrict=1`!** |
| **Wave 3 (WS2025 OS & External B2B)** | Tier-1 & Tier-0 Prod SSIS Hosts + SFTP/PGP Partner Feeds | Q2–Q4 2027 | Migrate SSIS hosts to Windows Server 2025 + `X25519_MLKEM768`; upgrade Scale Out mTLS certs; migrate SFTP to `mlkem768x25519-sha256` & retire RSA-2048 PGP drops. |

### 5.2 Maintenance Window & Rollback Plan
- **`SSISDB` Algorithm Upgrade Window:** 30–60 minutes with SQL Agent stopped. Rollback: restore pre-change `SSISDB` backup + `OPEN MASTER KEY` + `ALTER MASTER KEY ADD ENCRYPTION BY SERVICE MASTER KEY`.
- **Connection Manager / Driver Rollout:** Deploy updated `.ispac` versions via SSISDB version history. Rollback: in SSISDB (`catalog.restore_project`), revert a specific project to its previous version ID in < 2 minutes if an edge-case target database lacks a trusted CA certificate.
- **Schannel Hybrid ML-KEM Rollback:** `Disable-TlsEccCurve -Name "X25519_MLKEM768"` immediately reverts outbound ETL handshakes to classical TLS 1.3 (`curve25519`) without uninstalling drivers.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Upgrade `SSISDB` Encryption Algorithm to `AES_256` & Back Up DMK

```sql
-- 1. Back up SSISDB database and its Database Master Key BEFORE making any changes!
BACKUP DATABASE SSISDB
TO DISK = 'F:\Backups\SSISDB_PrePQC_20261205.bak'
WITH COMPRESSION, CHECKSUM, ENCRYPTION (ALGORITHM = AES_256, SERVER ASYMMETRIC KEY = TDE_EKM_Key_2026);
GO

USE SSISDB;
GO
BACKUP MASTER KEY TO FILE = 'E:\SecureKeyVault\SSISDB_DMK_20261205.key'
    ENCRYPTION BY PASSWORD = '<STRONG_VAULT_PASSPHRASE_32_CHARS>';
GO

-- 2. Upgrade SSISDB catalog ENCRYPTION_ALGORITHM to AES_256 (requires single-user mode)
USE master;
GO
ALTER DATABASE SSISDB SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO
EXEC SSISDB.catalog.configure_catalog
    @property_name  = N'ENCRYPTION_ALGORITHM',
    @property_value = N'AES_256';
GO
ALTER DATABASE SSISDB SET MULTI_USER;
GO

-- 3. Enable TDE AES_256 on SSISDB if not already encrypted
USE SSISDB;
GO
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2026;
GO
ALTER DATABASE SSISDB SET ENCRYPTION ON;
GO
```

*(Note for DR / Migration to a new Windows Server 2025 SQL host: after restoring `SSISDB`, run `USE SSISDB; OPEN MASTER KEY DECRYPTION BY PASSWORD = '<OriginalPassword>'; ALTER MASTER KEY ADD ENCRYPTION BY SERVICE MASTER KEY;` to re-bind automatic decryption.)*

### Task 2: Harden Windows Server 2025 SSIS Host Schannel, SymCrypt ML-KEM & `.NET 4.8` (64-Bit & 32-Bit)

```powershell
# Run as Administrator on every SSIS Execution Server, Scale Out Worker, and SSDT machine

# 1. Prioritize SymCrypt hybrid ML-KEM on Windows Server 2025 (or deploy via Domain GPO)
Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0

# 2. Enforce .NET Framework 4.8 & 3.5 OS-default TLS 1.3 for BOTH 64-bit and 32-bit (WoW64) SSIS runtimes
$netKeys = @(
    "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319",
    "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319",
    "HKLM:\SOFTWARE\Microsoft\.NETFramework\v2.0.50727",
    "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v2.0.50727"
)
foreach ($key in $netKeys) {
    if (-not (Test-Path $key)) { New-Item -Path $key -Force | Out-Null }
    Set-ItemProperty -Path $key -Name "SystemDefaultTlsVersions" -Value 1 -Type DWord
    Set-ItemProperty -Path $key -Name "SchUseStrongCrypto"       -Value 1 -Type DWord
}

# 3. Install latest MSOLEDBSQL19 (x64 installs both x64 + x86 providers) and ODBC Driver 18 (x64 + x86)
Start-Process msiexec.exe -Wait -ArgumentList '/i "C:\Installers\msoledbsql_19.3_x64.msi" IACCEPTMSOLEDBSQLLICENSETERMS=YES /qn'
Start-Process msiexec.exe -Wait -ArgumentList '/i "C:\Installers\msodbcsql_18.4_x64.msi" IACCEPTMSODBCSQLLICENSETERMS=YES /qn'
Start-Process msiexec.exe -Wait -ArgumentList '/i "C:\Installers\msodbcsql_18.4_x86.msi" IACCEPTMSODBCSQLLICENSETERMS=YES /qn'

# 4. Restart SSIS Service & Scale Out Worker (or reboot after Schannel changes)
Restart-Service -Name "MsDtsServer170" -ErrorAction SilentlyContinue # 150=2019, 160=2022, 170=2025
Restart-Service -Name "SSISScaleOutWorker170" -ErrorAction SilentlyContinue
```

### Task 3: Azure-SSIS IR Custom Setup Script (`main.cmd`) for Drivers & `.NET 4.8` TLS 1.3

Place `main.cmd` alongside `msoledbsql_19.3_x64.msi`, `msodbcsql_18.4_x64.msi`, and `WinSCP-6.5-Setup.exe` in your Azure-SSIS IR custom setup Blob container:

```bat
@echo off
echo [PQC-SETUP] Installing MSOLEDBSQL19 and ODBC Driver 18...
msiexec /i "%~dp0msoledbsql_19.3_x64.msi" IACCEPTMSOLEDBSQLLICENSETERMS=YES /qn /lv "%TEMP%\msoledbsql19.log"
msiexec /i "%~dp0msodbcsql_18.4_x64.msi" IACCEPTMSODBCSQLLICENSETERMS=YES /qn /lv "%TEMP%\msodbcsql18.log"

echo [PQC-SETUP] Enabling .NET Framework 4.8 SystemDefaultTlsVersions and SchUseStrongCrypto (x64 + x86)...
reg add "HKLM\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" /v SystemDefaultTlsVersions /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" /v SchUseStrongCrypto /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319" /v SystemDefaultTlsVersions /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319" /v SchUseStrongCrypto /t REG_DWORD /d 1 /f

echo [PQC-SETUP] Installing WinSCP 6.5+ for PQC SFTP (mlkem768x25519-sha256)...
"%~dp0WinSCP-6.5-Setup.exe" /VERYSILENT /ALLUSERS /NORESTART
exit /b 0
```

### Task 4: Update SSIS Connection Managers, Script Tasks & External SFTP/PGP Flows

1. **OLE DB Connection Manager (`.conmgr` / SSISDB Environment Variable):**
   ```text
   Provider=MSOLEDBSQL19;Data Source=sql01.corp.example.com;Initial Catalog=EnterpriseDW;Integrated Security=SSPI;Use Encryption for Data=Strict;Trust Server Certificate=False;Host Name in Certificate=sql01.corp.example.com;
   ```
2. **ADO.NET Connection Manager (`Microsoft.Data.SqlClient`):**
   ```text
   Data Source=sql01.corp.example.com;Initial Catalog=EnterpriseDW;Integrated Security=True;Encrypt=Strict;TrustServerCertificate=False;
   ```
3. **ODBC Connection Manager (Driver 18+):**
   ```text
   Driver={ODBC Driver 18 for SQL Server};Server=sql01.corp.example.com;Database=EnterpriseDW;Trusted_Connection=Yes;Encrypt=strict;TrustServerCertificate=no;
   ```
4. **Script Tasks (Remove Hardcoded TLS 1.2 & Legacy Crypto):**
   - Delete any `ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12;` lines (let `.NET 4.8` inherit OS Schannel TLS 1.3 + `X25519_MLKEM768`).
   - Replace `MD5.Create()` / `SHA1.Create()` with `SHA384.Create()` or `SHA512.Create()`.
5. **Replace `FTP Task` & Upgrade SFTP Tasks to PQC KEX (`mlkem768x25519-sha256`):**
   Example WinSCP 6.5+ CLI / .NET Assembly configuration invoked from SSIS Execute Process or Script Task:
   ```text
   # WinSCP 6.5+ script (prefers ML-KEM-768 hybrid KEX with classical fallback where partner pending)
   open sftp://etl_svc@partner-sftp.example.com/ -hostkey="ssh-ed25519 255 SHA256:<VERIFIED_HOST_FINGERPRINT>" -rawsettings KEX=mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,ecdh
   option batch abort
   option confirm off
   put -transfer=binary "E:\Staging\Outbound\ledger_20261205.parquet" "/incoming/"
   exit
   ```

### Task 5: Post-Change Verification (Confirm `COMPLIANT` State)

```sql
-- 1. Confirm SSISDB catalog uses AES_256 and TDE AES_256
SELECT property_name, property_value
FROM SSISDB.catalog.catalog_properties
WHERE property_name = 'ENCRYPTION_ALGORITHM';
-- Expected: AES_256

SELECT d.name, dek.encryption_state, dek.key_algorithm, dek.key_length
FROM sys.databases d
JOIN sys.dm_database_encryption_keys dek ON d.database_id = dek.database_id
WHERE d.name IN ('SSISDB', 'msdb');
-- Expected: encryption_state=3, key_algorithm='AES', key_length=256

-- 2. Trigger a canary SSIS package connecting to SQL Server 2025 and verify live TDS 8.0 connection on target SQL Server
SELECT
    s.program_name, s.host_name, c.encrypt_option,
    CONVERT(varchar(10), CONVERT(binary(4), c.protocol_version), 1) AS ProtocolHex
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON c.session_id = s.session_id
WHERE s.host_name = '<SSIS_HOST_NAME>';
-- Expected: encrypt_option='TRUE', ProtocolHex='0x08000000' (TDS 8.0)
```

```powershell
# 3. Verify WinSCP / OpenSSH SFTP session negotiates mlkem768x25519-sha256 in session log
Select-String -Path "E:\Logs\winscp_session.log" -Pattern "Key exchange algorithm|mlkem768x25519"
# Expected: Key exchange algorithm: mlkem768x25519-sha256

# 4. Re-run Phase 1 .dtsx/.ispac scanner against production Git branch and confirm 0 Non-Compliant hits
.\Scan-SsisPqcCbom.ps1 -RootPath "D:\Git\Enterprise-SSIS" -OutputCsv ".\post-remediation-cbom.csv"
```

---

## 7. Database User & Application Team FAQ

1. **Q: Do ETL developers need to open and manually edit every single `.dtsx` package in Visual Studio?**  
   **A:** For packages using **Project Connection Managers** parameterized via `SSISDB` Environments, you can update the `Provider=MSOLEDBSQL19;...;Use Encryption for Data=Strict;` connection string centrally in SSISDB/CI-CD after updating the `.conmgr` XML (which can be batch-migrated via PowerShell/BIML/CI pipeline). Legacy packages with hardcoded connection strings or `FTP Task` / Script Task crypto do require package-level updates and redeployment.
2. **Q: Why did our SSIS package start failing with *"SSL Provider: The certificate chain was issued by an authority that is not trusted"* after upgrading to `MSOLEDBSQL19`?**  
   **A:** `MSOLEDBSQL19` defaults to encrypted connections with strict CA validation (unlike `SQLNCLI11` or `MSOLEDBSQL` v18). Never "fix" this by setting `TrustServerCertificate=True` in production—instead, have the DBA team bind an internal CA-issued TLS certificate to the target SQL Server and ensure the CA root certificate is in the SSIS host's Trusted Root store.
3. **Q: Our SSIS package runs in 32-bit mode (`/X86`) because of an Excel/Oracle source. Does it still get TLS 1.3 and hybrid ML-KEM?**  
   **A:** Yes—**provided** you install the 32-bit drivers (`MSOLEDBSQL19` x64 MSI includes x86; ODBC 18 requires the x86 MSI too) **and** set `SystemDefaultTlsVersions=1` + `SchUseStrongCrypto=1` under `HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319` on Windows Server 2025.
4. **Q: Will upgrading `SSISDB` `ENCRYPTION_ALGORITHM` to `AES_256` break existing deployed projects or require re-entering all passwords?**  
   **A:** No. `catalog.configure_catalog 'ENCRYPTION_ALGORITHM', 'AES_256'` automatically decrypts and re-encrypts existing sensitive values in `SSISDB` using the Database Master Key. However, it requires `SINGLE_USER` mode (brief ETL pause) and a verified pre-change backup of both `SSISDB` and its DMK.
5. **Q: Why is the built-in SSIS `FTP Task` marked Non-Compliant even inside our private network?**  
   **A:** The built-in SSIS `FTP Task` sends credentials and data completely unencrypted (`PQC-T5` violation) and has no TLS/SFTP capability. Even on internal networks, plaintext bulk data transfers violate zero-trust and HNDL controls. Replace it with PQC-capable SFTP, SMB 3.1.1 encrypted shares, or direct TLS 1.3 cloud storage APIs.
6. **Q: One of our external banking partners still requires PGP-encrypted files using their RSA-2048 public key. Are we blocked?**  
   **A:** Do not break the business feed unilaterally. Open a formal `TRANSITIONAL` exception ticket, document the partner's PQC/API modernization timeline, ensure files are transmitted over PQC-SFTP or TLS 1.3 HTTPS (never FTP) and purged from staging immediately after transfer, and proactively request migration to TLS 1.3 hybrid API, cloud-native sharing, or OpenPGP PQC (RFC 9580 + ML-KEM).
7. **Q: Does upgrading to `MSOLEDBSQL19` + TLS 1.3 hybrid ML-KEM slow down overnight ETL batch loads?**  
   **A:** No. Hybrid `X25519_MLKEM768` only adds ~0.2 ms during initial connection establishment. Bulk `AES-256-GCM` record encryption in TLS 1.3 leverages CPU AES-NI hardware acceleration and is as fast as—or faster than—legacy TLS 1.2 CBC ciphers.
8. **Q: How do we keep Azure-SSIS IR compliant if Microsoft manages the underlying VM OS?**  
   **A:** Under shared responsibility, Microsoft manages the Azure host OS PQC rollout (Azure QSP roadmap), while **your team owns** the Azure-SSIS IR Custom Setup Script (`main.cmd`) that installs `MSOLEDBSQL19`, ODBC 18+, PQC SFTP tools, and `.NET 4.8` TLS 1.3 registry keys, plus your `SSISDB` `AES_256` configuration and Key Vault secret integration.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Microsoft SQL Server (On-Premises & IaaS)](sql-server.md)
- [SOP: SQL Server Reporting Services (SSRS & PBIRS)](ssrs.md)
- [SOP: Azure Data Factory (ADF & SHIR)](../azure/data-factory.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](../azure/azure-sql.md)
