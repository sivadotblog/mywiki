---
type: Runbook
title: "SOP: SQL Server Reporting Services (SSRS & PBIRS) Post-Quantum Cryptography (PQC) Migration"
description: "On-premises and IaaS SQL Server Reporting Services (SSRS 2019 / 2022) and Power BI Report Server (PBIRS) (including scale-out report server farms). Covers Web Portal & Web Service HTTPS/TLS termination (HTTP.sys +."
tags: [pqc, security, cryptography, sop, ssrs, pbirs, power-bi-report-server, tls-1.3, tds-8, rskeymgmt, http-sys, windows-server-2025]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: SQL Server Reporting Services (SSRS & PBIRS) Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-SSRS-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** `2026-12-05`  
> **Scope:** On-premises and IaaS **SQL Server Reporting Services (SSRS 2019 / 2022)** and **Power BI Report Server (PBIRS)** (including scale-out report server farms). Covers Web Portal & Web Service HTTPS/TLS termination (`HTTP.sys` + Windows Schannel), `ReportServer` & `ReportServerTempDB` catalog encryption (`rskeymgmt.exe` + SQL TDE), outbound data source providers (SQL Server, Oracle, PostgreSQL, SSAS, Snowflake), and Report Subscriptions (Email SMTP & File Share delivery).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

> **Important 2025–2026 Product Roadmap Context:** Starting with the SQL Server 2025 wave, Microsoft consolidated its on-premises enterprise reporting platform under **Power BI Report Server (PBIRS)**, making **SSRS 2022** the final standalone SSRS release (supported with security updates through 2033). Both SSRS 2019/2022 and PBIRS share the identical core cryptographic architecture documented in this SOP (`HTTP.sys`, `RSReportServer.config`, `rskeymgmt.exe`, and `ReportServer`/`ReportServerTempDB`).

### Cryptographic Layers in SSRS & PBIRS

1. **Inbound Web Portal & SOAP/REST Web Service TLS (`HTTP.sys` + Schannel):**
   - SSRS/PBIRS does **not** use IIS; it binds directly to the Windows kernel-mode **`HTTP.sys`** listener configured via `netsh http` / Report Server Configuration Manager and `RSReportServer.config` (`SecureConnectionLevel`).
   - All inbound HTTPS traffic from browsers, REST API clients, and Report Builder terminates in **Windows Schannel + SymCrypt**. Migrating the SSRS/PBIRS host OS to **Windows Server 2025** with `X25519_MLKEM768` immediately upgrades Web Portal and Web Service traffic to **hybrid PQC TLS 1.3**.
2. **Catalog Database Encryption (`rskeymgmt.exe` + SQL Server TDE):**
   - **Application-Layer Secret Encryption:** SSRS/PBIRS encrypts stored data source credentials, connection strings, subscription parameters, and SMTP credentials inside `ReportServer.dbo.DataSource` / `Catalog` / `Subscriptions` using an **AES-256 symmetric key** stored in `ReportServer.dbo.Keys`. That symmetric key is wrapped by **Windows DPAPI / machine RSA key container** tied to the Report Server Windows service account and host machine. It is managed exclusively via **`rskeymgmt.exe`** (never directly edited in SQL).
   - **Database-Layer TDE:** Rendered report snapshots, cached execution data, and metadata in `ReportServer` and `ReportServerTempDB` are protected at rest by **SQL Server TDE (`AES_256`)** on the hosting SQL Server instance.
3. **Outbound Data Source Connections (`.NET Framework 4.8` + Native Providers):**
   - Report Server runs on **`.NET Framework 4.8`** and queries target databases via data processing extensions (`SQL`, `OLEDB`, `ODBC`, `ORACLE`, `OLEDB-MD`, etc.).
   - If downstream SQL Server 2022/2025 databases enable **TDS 8.0 (`Force Strict Encryption`)** before SSRS/PBIRS hosts upgrade their data providers and `.NET 4.8` TLS 1.3 registry settings, **every affected report and scheduled subscription will fail**.
4. **Subscriptions & Delivery Extensions (Major HNDL Blind Spots):**
   - **Email Subscriptions (`Report Server Email`):** Configured in `RSReportServer.config` (backed by legacy `cdosys.dll` / `.NET` SMTP). Frequently transmits sensitive PII/PHI/financial reports as **unencrypted PDF/Excel email attachments** or over plaintext/TLS 1.2 SMTP relays.
   - **File Share Subscriptions (`Report Server FileShare`):** Writes rendered sensitive reports to UNC file shares—requiring **SMB 3.1.1 (`AES-256-GCM`)** encryption in transit and BitLocker/storage `AES-256` at rest.

### December 2026 PQC Readiness Snapshot

| Component | Dec 2026 PQC Status | Notes & Prerequisites |
| :--- | :--- | :--- |
| **Web Portal / Web Service (`HTTP.sys` on WS2025)** | **GA (Hybrid ML-KEM)** | Native `X25519_MLKEM768` TLS 1.3 via Windows Server 2025 Schannel + SymCrypt (KB5099536+) with `SecureConnectionLevel=3`. |
| **ReportServer / ReportServerTempDB TDE (`AES_256`)** | **Quantum-Resilient Today** | Managed on the backing SQL Server instance (`AES_256` + EKM/HSM protector). |
| **SSRS Symmetric Key (`rskeymgmt.exe`)** | **AES-256 (DPAPI/RSA-wrapped)** | Data encrypted with AES-256; machine key wrapper relies on Windows DPAPI/RSA (`TRANSITIONAL` for asymmetric wrapping; mitigate with host hardening, annual `-s` rotation, and offline `.snk` vault backup). |
| **Outbound Data Providers (SQL / Oracle / Postgres)** | **GA (TLS 1.3) / Hybrid Ready** | Requires `MSOLEDBSQL19` (19.3+), ODBC 18.4+, Oracle ODP.NET 23ai/26ai, and `.NET 4.8` `SystemDefaultTlsVersions=1` + `SchUseStrongCrypto=1`. Note built-in SSRS `SQL` extension uses `System.Data.SqlClient` in legacy SSRS—verify TDS 8.0/TLS 1.3 support or switch to `OLEDB` (`MSOLEDBSQL19`) / `ODBC` (Driver 18) where needed. |
| **Email & File Share Subscriptions** | **High HNDL Risk** | Email attachments must be replaced with authenticated HTTPS portal links for Tier-0/Tier-1 data; File Shares must enforce SMB 3.1.1 encryption. |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

Mapped directly to [`STD-DATA-PQC-001`](../standard.md):

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Web & Outbound Transport Protocol** | SSRS 2022 / **PBIRS** on **Windows Server 2025** with `SecureConnectionLevel=3`, `HTTP.sys` + Schannel **TLS 1.3** negotiating `X25519_MLKEM768`, and outbound DB/SMTP connections enforcing TLS 1.3. | SSRS/PBIRS on WS2022 enforcing `SecureConnectionLevel=3` + classical TLS 1.3 behind a PQC-capable L7 load balancer/WAF while WS2025 upgrade is scheduled. | `SecureConnectionLevel` = `0`, `1`, or `2` (HTTP allowed); TLS 1.0/1.1/1.2 enabled for portal ingress; or missing `.NET 4.8` `SystemDefaultTlsVersions`. |
| **PQC-T2** | **Certificate Validation** | CA-issued TLS cert bound in `netsh http` with full FQDN/VIP SANs; all outbound data source connection strings enforce `Encrypt=Strict` / `TrustServerCertificate=False`. | Same as Compliant (no transitional exception for MitM bypass). | Self-signed portal certs, expired bindings, or `TrustServerCertificate=True` in shared/embedded report data sources. |
| **PQC-T3** | **Report Server Data Providers** | `MSOLEDBSQL19` (19.3+), ODBC Driver 18.4+, Oracle ODP.NET 23ai/26ai, PostgreSQL ODBC 16+ installed on all Report Server nodes; `.NET 4.8` configured for OS TLS 1.3. | Updated TLS 1.3 providers installed on WS2022 ready for hybrid ML-KEM upon OS upgrade. | Legacy `SQLNCLI` / `SQLNCLI11`, `MSOLEDBSQL` v18, ODBC 17-, legacy Oracle 19c client, or unpatched PBIRS/SSRS unable to negotiate TLS 1.3 with SQL Server 2025. |
| **PQC-T4** | **Scale-Out & Catalog DB Transport** | Report Server $\leftrightarrow$ `ReportServer` SQL catalog connection encrypted with **TDS 8.0 + TLS 1.3 (`X25519_MLKEM768`)**; scale-out nodes behind PQC-TLS 1.3 load balancer. | Catalog DB connection over classical TLS 1.3 inside isolated private subnet while upgrading OS/SQL to 2025. | Plaintext or TLS 1.2 connection to `ReportServer` database; unencrypted VIP-to-ReportServer HTTP offloading across shared networks. |
| **PQC-T5** | **Subscriptions & External Delivery** | Tier-0/Tier-1 email subscriptions send **HTTPS portal links only** (no sensitive PDF/Excel attachments) via TLS 1.3 authenticated SMTP relay; File Share subscriptions write exclusively to **SMB 3.1.1 (`AES-256-GCM`)** encrypted shares. | Email subscriptions restricted to internal TLS 1.3 Exchange/relay with DLP encryption while converting attachments to portal links. | Plaintext SMTP (port 25 without `StartTLS`), Tier-0 PII/PHI sent as unencrypted PDF/Excel attachments to external emails, or unencrypted SMB 2/3.0 file share drops. |
| **PQC-R1** | **Catalog & Temp Storage at Rest** | SQL Server TDE `AES_256` enabled on `ReportServer` and `ReportServerTempDB` (plus `tempdb`); BitLocker `AES-256-XTS` on Report Server OS/cache/render drives. | None — `AES_256` is universally available today. | Unencrypted `ReportServer`/`ReportServerTempDB`, `AES_128` TDE, or unencrypted local Report Server disk storing cached/temp snapshots. |
| **PQC-R2** | **Hashing & Integrity** | SHA-384/512 TLS handshake integrity and certificate signatures; Kerberos AES-256 auth. | SHA-256 where legacy reporting extensions require it. | SHA-1 signed portal certificates, MD5/SHA-1 custom security extensions, or NTLMv1 fallback. |
| **PQC-R3** | **Catalog & Key Backups** | `ReportServer` & `ReportServerTempDB` backed up with `AES_256` encryption (EKM/HSM protector); `rskeymgmt -e` `.snk` key backup encrypted with 32+ char vault passphrase stored offline in PAM/HSM vault. | `AES_256` DB backups with RSA-3072/4096 protector + encrypted `.snk` backup in vault. | Unencrypted `ReportServer.bak`, missing `.snk` symmetric key backup (causes total credential loss on DR!), or `.snk` file left on the Report Server C: drive. |
| **PQC-R4** | **Stored Credentials & Unattended Account** | Stored data source credentials encrypted by SSRS AES-256 symmetric key (rotated via `rskeymgmt -s`) with preference for **Windows Integrated / Kerberos Constrained Delegation** (zero stored passwords). | Stored credentials minimized and encrypted via SSRS AES-256 symmetric key with annual rotation. | Plaintext passwords hardcoded in `.rdl` XML expressions/connection strings, or shared `sa`/over-privileged unattended execution accounts. |
| **PQC-K1** | **KEK Wrapping (`rskeymgmt` / TDE)** | `ReportServer` TDE DEK wrapped by FIPS 140-3 EKM/HSM; SSRS symmetric key protected by OS-hardened DPAPI/TPM-backed machine key with strict admin separation. | Local RSA-3072/4096 TDE cert on Tier-1/2 + DPAPI machine key on hardened WS2025 host. | Unprotected `.snk` files on disk, shared service accounts across non-prod/prod, or missing EKM on Tier-0 catalog DBs. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | Backing SQL Server uses FIPS 140-3 EKM/HSM; Report Server `.snk` passphrase & TLS private keys stored in FIPS 140-3 vault / CNG HSM. | FIPS 140-2/3 vault & HSM on verified PQC firmware roadmap. | Local software-only unbacked keys with no vault escrow. |
| **PQC-K3** | **Key Rotation & Re-Encrypt** | Annual ($\le$ 365 days; $\le$ 90 days Tier-0) symmetric key rotation via `rskeymgmt.exe -s` + fresh `.snk` vault backup + tested DR restore (`rskeymgmt.exe -a`). | Semi-automated annual rotation with tested restore runbook. | Never-rotated SSRS symmetric key (often unchanged since initial install years ago) or untested `.snk` restore. |
| **PQC-K4** | **Key Import / Scale-Out Join Path** | Scale-out nodes joined over private TLS 1.3; `.snk` transferred only via encrypted PAM vault session. | Temporary encrypted transfer purged immediately after `rskeymgmt -a`. | Copying `.snk` files over unencrypted SMB shares or email. |
| **PQC-I1** | **User & Data Source Auth** | Kerberos (AES-256) / Constrained Delegation or OAuth/OIDC reverse proxy (Entra Application Proxy) for portal users; gMSA for Report Server service account. | Kerberos AES-256 + least-privilege vaulted DB service accounts for non-Kerberos sources. | Basic Auth over HTTP, NTLMv1, shared static DB logins across all reports, or non-expiring unattended execution passwords. |
| **PQC-I2** | **PKI & Portal Certificates** | Automated $\le$ 90-day leaf certificates via ADCS auto-enrollment / ACME / Vault PKI with automated `HTTP.sys` rebind, ready for `ML-DSA` swap. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 portal certs. | 3–5 year manually renewed portal certs, SHA-1 CAs, or expired/self-signed bindings. |
| **PQC-I3** | **Extensions & Report Code Signing** | Custom SSRS delivery/security/data-processing DLLs signed in CI/CD (ECDSA P-384 $\rightarrow$ `ML-DSA`); PBIRS/SSRS binaries verified via Authenticode. | Automated SHA-256+ Authenticode verification before deployment. | Unsigned third-party custom SSRS extensions dropped into `ReportServer\bin`. |
| **PQC-I4** | **Execution & Access Audit Logs** | `ReportServer.dbo.ExecutionLog3` and `HTTP.sys`/ReportServer logs forwarded to immutable WORM SIEM with SHA-384/512 log hashing. | WORM archive with SHA-256+ integrity hashing. | Default 60-day `ExecutionLogStorage` purge without SIEM archival. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Zero hardcoded TLS versions in custom SSRS code/assemblies; cipher suites & curves controlled centrally via Windows GPO. | Partial GPO management; quarterly CBOM audit. | Hardcoded `SecurityProtocolType.Tls12` in custom SSRS extensions or embedded `.rdl` VB custom code. |
| **PQC-A2** | **Schema & Buffer Sizing** | Custom auth/audit tables and HTTP header buffers (`MaxFieldLength`/`MaxRequestBytes` in `HTTP.sys`) sized for PQC certs/tokens ($\ge$ 16–64 KB). | Audited and ticketed prior to `ML-DSA` mTLS/token rollout. | Default small `HTTP.sys` header limits causing `HTTP 400 Bad Request` on larger PQC client certs/JWTs. |
| **PQC-A3** | **Procurement & Vendor Governance** | Plan migration from legacy SSRS 2019/2022 to **Power BI Report Server (PBIRS)** or **Microsoft Fabric / Power BI Service**; require PQC support from custom rendering/barcode/connector vendors. | Migration roadmap to PBIRS / Power BI Service approved. | Continuing on EOL SSRS 2016/2017 or procuring legacy third-party SSRS rendering extensions without TLS 1.3/PQC support. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 T-SQL: Audit `ReportServer` Data Sources, Providers, Subscriptions & TDE

Run against the SQL Server instance hosting `ReportServer` and `ReportServerTempDB`:

```sql
-- 1. Check TDE status on ReportServer and ReportServerTempDB (MUST be AES 256, state=3)
SELECT
    d.name AS DatabaseName,
    dek.encryption_state,
    dek.key_algorithm,
    dek.key_length,
    dek.encryptor_type
FROM sys.databases AS d
LEFT JOIN sys.dm_database_encryption_keys AS dek ON d.database_id = dek.database_id
WHERE d.name IN ('ReportServer', 'ReportServerTempDB', 'tempdb');

-- 2. Inventory Report Server instances & symmetric key entries in ReportServer.dbo.Keys
USE ReportServer;
GO
SELECT
    InstallationID, MachineName, InstanceName, Client,
    CASE WHEN SymmetricKey IS NOT NULL THEN 'Present' ELSE 'Missing' END AS SymmetricKeyState
FROM dbo.Keys;

-- 3. Inventory ALL Shared Data Sources (Type=5) & Embedded Data Sources (dbo.DataSource)
--    Flags legacy drivers (SQLNCLI, MSOLEDBSQL v18, ODBC 17-, ORACLE) and credential storage types
SELECT
    c.Path AS ItemPath,
    CASE c.Type WHEN 5 THEN 'Shared Data Source' WHEN 2 THEN 'Report (Embedded DS)' ELSE CAST(c.Type AS varchar(10)) END AS ItemType,
    ds.Name AS DataSourceName,
    ds.Extension AS ProviderExtension, -- SQL, OLEDB, ODBC, ORACLE, OLEDB-MD, etc.
    CASE ds.CredentialRetrieval
        WHEN 1 THEN 'Prompt'
        WHEN 2 THEN 'Stored (Encrypted by SSRS Symmetric Key)'
        WHEN 3 THEN 'Integrated (Windows/Kerberos)'
        WHEN 4 THEN 'None'
    END AS CredentialMode,
    ds.Flags
FROM dbo.DataSource AS ds
JOIN dbo.Catalog AS c ON ds.ItemID = c.ItemID
ORDER BY ds.Extension, c.Path;

-- 4. Inspect Shared Data Source XML definitions for legacy providers & TrustServerCertificate=True
--    (ConnectionString is plaintext XML when not encrypted as sensitive; stored credentials stay encrypted)
WITH DsXml AS (
    SELECT
        Path, Name,
        TRY_CAST(CAST(CAST(Content AS varbinary(max)) AS varchar(max)) AS xml) AS XmlContent
    FROM dbo.Catalog
    WHERE Type = 5 -- Shared Data Sources
)
SELECT
    Path, Name,
    XmlContent.value('(/DataSourceDefinition/Extension)[1]', 'nvarchar(100)') AS Extension,
    XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') AS ConnectString
FROM DsXml
WHERE XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') LIKE '%SQLNCLI%'
   OR XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') LIKE '%MSOLEDBSQL;%'
   OR XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') LIKE '%TrustServerCertificate=True%'
   OR XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') LIKE '%Encrypt=False%'
   OR XmlContent.value('(/DataSourceDefinition/ConnectString)[1]', 'nvarchar(max)') NOT LIKE '%Encrypt=Strict%';

-- 5. Audit ALL Report Subscriptions for HNDL Exposure (Email Attachments vs Links & UNC File Shares!)
WITH SubXml AS (
    SELECT
        s.SubscriptionID,
        c.Path AS ReportPath,
        s.DeliveryExtension,
        s.LastStatus,
        s.LastRunTime,
        TRY_CAST(s.ExtensionSettings AS xml) AS SettingsXml
    FROM dbo.Subscriptions AS s
    JOIN dbo.Catalog AS c ON s.Report_OID = c.ItemID
)
SELECT
    SubscriptionID, ReportPath, DeliveryExtension, LastRunTime,
    SettingsXml.value('(//ParameterValue[Name="IncludeReport"]/Value)[1]', 'nvarchar(20)') AS EmailIncludesAttachment,
    SettingsXml.value('(//ParameterValue[Name="IncludeLink"]/Value)[1]', 'nvarchar(20)')   AS EmailIncludesLink,
    SettingsXml.value('(//ParameterValue[Name="RenderFormat"]/Value)[1]', 'nvarchar(50)')  AS RenderFormat,
    SettingsXml.value('(//ParameterValue[Name="TO"]/Value)[1]', 'nvarchar(500)')           AS EmailRecipients,
    SettingsXml.value('(//ParameterValue[Name="PATH"]/Value)[1]', 'nvarchar(500)')         AS FileShareUncPath
FROM SubXml
ORDER BY DeliveryExtension, EmailIncludesAttachment DESC, ReportPath;
```

### 3.2 PowerShell: Audit `HTTP.sys` SSL Bindings, `RSReportServer.config`, Schannel, `.NET 4.8` & Data Providers

Run as Administrator on every SSRS / PBIRS node:

```powershell
# Detect SSRS vs PBIRS config path
$configPaths = @(
    "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer\rsreportserver.config",
    "C:\Program Files\Microsoft SQL Server Reporting Services\SSRS\ReportServer\rsreportserver.config"
)
$cfgPath = $configPaths | Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $cfgPath) { Write-Warning "RSReportServer.config not found at default paths."; return }

[xml]$cfg = Get-Content $cfgPath

# 1. Inspect SecureConnectionLevel, URL Reservations, and SMTP Email Settings
$secLevel = ($cfg.Configuration.Service.Add | Where-Object { $_.Key -eq "SecureConnectionLevel" }).Value
$smtpNode = ($cfg.Configuration.Extensions.Delivery.Extension | Where-Object { $_.Name -eq "Report Server Email" }).Configuration.RSEmailDPConfiguration

[PSCustomObject]@{
    Hostname              = $env:COMPUTERNAME
    OS                    = (Get-CimInstance Win32_OperatingSystem).Caption
    Build                 = (Get-CimInstance Win32_OperatingSystem).BuildNumber
    ConfigFile            = $cfgPath
    SecureConnectionLevel = $secLevel # MUST be 3
    TlsEccCurves          = (Get-TlsEccCurve) -join ", "
    Net48_64_SysDef       = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SystemDefaultTlsVersions
    Net48_64_Strong       = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319" -ErrorAction SilentlyContinue).SchUseStrongCrypto
    SmtpServer            = $smtpNode.SMTPServer
    SmtpPort              = $smtpNode.SMTPServerPort
    SmtpStartTls          = $smtpNode.StartTLS # Flag if not True!
    SmtpAuthMode          = $smtpNode.SMTPAuthenticate
    MSOLEDBSQL19          = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\MSOLEDBSQL19" -ErrorAction SilentlyContinue).InstalledVersion
    ODBC18                = ((Get-OdbcDriver | Where-Object { $_.Name -like "*ODBC Driver 18*" }).Name -join ", ")
} | Format-List

# 2. Audit HTTP.sys SSL Certificate Bindings (check cert hash, expiry, signature algorithm)
Write-Host "`n--- HTTP.sys SSL Bindings ---"
netsh http show sslcert

# 3. Audit HTTP.sys URL Reservations (flag any lingering http:// port 80 bindings!)
Write-Host "`n--- Report Server URL Reservations ---"
$cfg.Configuration.URLReservations.Application | ForEach-Object {
    $app = $_.Name
    $_.URLs.URL | ForEach-Object {
        [PSCustomObject]@{ Application = $app; UrlString = $_.UrlString }
    }
} | Format-Table -AutoSize

# 4. Audit target SMB File Share servers used by File Share Subscriptions (run on File Server)
# Get-SmbServerConfiguration | Select-Object EncryptData, RejectUnencryptedAccess, EnableSMB2Protocol
# Get-SmbShare | Select-Object Name, Path, EncryptData
```

### 3.3 CBOM Discovery Checklist
- [ ] Product version (SSRS 2019/2022 vs. PBIRS), OS version, and scale-out topology documented.
- [ ] `SecureConnectionLevel`, `netsh http show sslcert` bindings, and all `http://` vs. `https://` URL reservations audited.
- [ ] All shared and embedded data sources (`dbo.DataSource`), provider extensions, and credential retrieval modes inventoried.
- [ ] All email subscriptions sending `IncludeReport=True` (PDF/Excel attachments) and all file-share UNC targets cataloged.
- [ ] Existence and recoverability of the `rskeymgmt.exe` `.snk` backup file and `ReportServer` TDE `AES_256` state verified.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovery Finding | Control Violated | Risk / Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `SecureConnectionLevel` = `0`, `1`, or `2` or `http://` URLs active | `PQC-T1` | **Critical** | Bind CA-issued HTTPS certificate, set `SecureConnectionLevel=3` in `RSReportServer.config`, and remove `http://` URL reservations. |
| OS is Windows Server 2019/2022 or `X25519_MLKEM768` not enabled | `PQC-T1` | **High (HNDL)** | Migrate SSRS 2022 / PBIRS to **Windows Server 2025** + KB5099536+ and enable `X25519_MLKEM768` at Position 0. |
| Data sources using `SQLNCLI11`, `MSOLEDBSQL` v18, ODBC 17-, or `TrustServerCertificate=True` | `PQC-T2`, `PQC-T3` | **Critical (Breaks on TDS 8.0)** | Install `MSOLEDBSQL19` (19.3+) & ODBC 18.4+ on all Report Server nodes; update data sources to `Encrypt=Strict;TrustServerCertificate=False;`. |
| `ReportServer` / `ReportServerTempDB` missing TDE `AES_256` | `PQC-R1` | **Critical** | Enable SQL Server TDE `AES_256` (EKM/HSM protector) on both databases. |
| Missing `.snk` backup or symmetric key never rotated | `PQC-K3`, `PQC-R3` | **Critical (DR Loss Risk)** | Immediately extract `.snk` (`rskeymgmt -e`) into PAM vault; establish annual rotation (`rskeymgmt -s`). |
| Email subscriptions with `IncludeReport=True` for Tier-0/Tier-1 reports or `StartTLS != True` | `PQC-T5` | **Critical (HNDL)** | Configure `<StartTLS>True</StartTLS>` on port 587 to authenticated TLS 1.3 SMTP relay; convert Tier-0/Tier-1 subscriptions to `IncludeLink=True` + `IncludeReport=False`. |
| File share subscriptions writing to unencrypted SMB shares | `PQC-T5`, `PQC-R1` | **High (HNDL)** | Enable SMB 3.1.1 encryption (`Set-SmbShare -EncryptData $true` + `AES-256-GCM`) on target file shares and BitLocker on underlying disks. |
| Missing `.NET 4.8` `SystemDefaultTlsVersions` / `SchUseStrongCrypto` | `PQC-T1` | **High** | Apply registry keys (64-bit & 32-bit) and restart the Report Server service. |

### 4.2 Blast Radius & Operational Caveats

1. **`rskeymgmt.exe` Key Loss Catastrophe (`-d` Warning!):** Never run `rskeymgmt.exe -d` unless intentionally wiping all encrypted secrets. If you migrate `ReportServer` to a new Windows Server 2025 host (or change the Report Server service account) **without** a valid `.snk` backup from `rskeymgmt.exe -e`, **every stored data source credential, unattended execution credential, and encrypted subscription parameter becomes permanently undecryptable.**
2. **Built-In `SQL` (`System.Data.SqlClient`) vs. `OLEDB` (`MSOLEDBSQL19`) / `ODBC` Caveat:** In SSRS 2019/2022 and older PBIRS builds, the built-in `SQL` data processing extension wraps `.NET Framework 4.8` `System.Data.SqlClient`, which lacks native TDS 8.0 (`Encrypt=Strict`) support (even though it can negotiate TLS 1.3 over TDS 7.4 when `.NET 4.8` `SystemDefaultTlsVersions=1` is set). If your target SQL Server 2025 enforces `Force Strict Encryption` (TDS 8.0), either upgrade to a **PBIRS release supporting `Microsoft.Data.SqlClient` / TDS 8.0** or switch those data sources to `OLEDB` (`MSOLEDBSQL19`) or `ODBC` (ODBC Driver 18+)!
3. **`cdosys.dll` / SMTP Basic Auth Deprecation:** SSRS/PBIRS email delivery relies on legacy `cdosys.dll` and does not support OAuth2 directly against Exchange Online. Route SSRS SMTP over TLS 1.3 (`StartTLS=True`, port 587) to an **internal hardened Windows/Linux SMTP relay** that authenticates downstream to Exchange Online / cloud mail via OAuth2/mTLS.
4. **Hardcoded HTTP Report Links & Embedded Iframes:** Switching `SecureConnectionLevel` to `3` and removing `http://` bindings breaks bookmarks, SharePoint/intranet iframes, or automated SOAP scripts pointing to `http://`. Implement an external load balancer/reverse proxy HTTP-to-HTTPS redirect (301) during the transition window rather than leaving port 80 open on SSRS.
5. **Scale-Out Farm Synchronization:** In a multi-node SSRS/PBIRS farm, all nodes share one `ReportServer` database and one symmetric key. Rotate the symmetric key (`rskeymgmt -s`) from **one primary node while secondary nodes are paused/monitored**, verify all scale-out keys regenerate cleanly in `dbo.Keys`, and ensure identical driver versions (`MSOLEDBSQL19`, ODBC 18+, Oracle 23ai/26ai) are installed on **every** node.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Target Window | Key Milestones |
| :--- | :--- | :--- | :--- |
| **Wave 0 (Dev/Test Canary)** | Non-Prod PBIRS / SSRS on WS2025 | Weeks 1–3 | Validate `SecureConnectionLevel=3`, `HTTP.sys` `X25519_MLKEM768` handshake, `rskeymgmt -e`/`-a`/`-s` cycle, and TDS 8.0 queries against SQL Server 2025. |
| **Wave 1 (Keys, TDE & Drivers)** | All Prod SSRS/PBIRS nodes + `ReportServer` DBs | Q1 2027 | Back up `.snk` to PAM vault; enable `AES_256` TDE on `ReportServer`/`ReportServerTempDB`; install `MSOLEDBSQL19` / ODBC 18+ / ODP.NET 23ai + `.NET 4.8` TLS 1.3 keys. **Complete BEFORE target DBs enforce `ForceStrict=1`!** |
| **Wave 2 (Portal HTTPS & Subscriptions)** | Tier-2 & Tier-1 Prod Farms | Q1–Q2 2027 | Enforce `SecureConnectionLevel=3` + CA certs; enable SMTP `StartTLS=True` (TLS 1.3 relay); convert Tier-0/Tier-1 email attachments to portal links; enforce SMB 3.1.1 encryption on file share targets. |
| **Wave 3 (WS2025 & PBIRS Modernization)** | Tier-0 Prod Reporting Farms | Q2–Q4 2027 | Side-by-side migration to **Windows Server 2025** (PBIRS or SSRS 2022) with `X25519_MLKEM768` active on `HTTP.sys`; rotate symmetric key (`rskeymgmt -s`); retire legacy hosts. |

### 5.2 Side-by-Side Migration to Windows Server 2025 (Recommended Over In-Place OS Upgrade)
1. Back up `ReportServer`, `ReportServerTempDB`, `RSReportServer.config`, and extract the symmetric key (`rskeymgmt.exe -e`).
2. Provision new **Windows Server 2025** host(s) with PBIRS (or SSRS 2022), install all target DB providers (`MSOLEDBSQL19`, ODBC 18+, Oracle 23ai/26ai), apply `.NET 4.8` registry keys, and enable `X25519_MLKEM768`.
3. Point the new Report Server to the existing (or restored) `ReportServer` catalog database (or join temporarily to the scale-out farm) and apply the backed-up symmetric key (`rskeymgmt.exe -a`).
4. Bind the CA-issued TLS certificate, set `SecureConnectionLevel=3`, test representative reports/subscriptions, cut over DNS/load balancer VIP, and decommission legacy nodes.

### 5.3 Rollback Procedure
- **Portal TLS / `X25519_MLKEM768` Issue:** Run `Disable-TlsEccCurve -Name "X25519_MLKEM768"` to fall back to classical TLS 1.3 (`curve25519`), or swing load balancer VIP back to standby node.
- **Config / `SecureConnectionLevel` Rollback:** Restore timestamped backup of `RSReportServer.config` and restart `PowerBIReportServer` / `SQLServerReportingServices`.
- **Symmetric Key Corruption:** Restore pre-change `.snk` file via `rskeymgmt.exe -a -f "<vault_path>\RSKey.snk" -p "<passphrase>"` and restart the service.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Back Up & Rotate the SSRS/PBIRS Symmetric Key (`rskeymgmt.exe`)

Run from an **elevated Command Prompt** on the Report Server host (`C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer\bin\` or `...\SSRS\ReportServer\bin\`):

```cmd
REM 1. Extract (Back Up) current AES-256 symmetric key BEFORE any OS migration or rotation
rskeymgmt.exe -e -i PBIRS -f "E:\SecureKeyVault\PBIRS_Key_PreRotation_20261205.snk" -p "<STRONG_VAULT_PASSPHRASE_32_CHARS>"

REM 2. Rotate (Re-create symmetric key & re-encrypt all stored credentials in ReportServer DB)
rskeymgmt.exe -s -i PBIRS

REM 3. Immediately extract a fresh backup of the newly rotated key and move off-host to PAM/HSM vault
rskeymgmt.exe -e -i PBIRS -f "E:\SecureKeyVault\PBIRS_Key_Rotated_20261205.snk" -p "<STRONG_VAULT_PASSPHRASE_32_CHARS>"

REM 4. (DR / Migration to New WS2025 Host) Restore/Apply the backed-up key on the new server:
REM rskeymgmt.exe -a -i PBIRS -f "E:\SecureKeyVault\PBIRS_Key_Rotated_20261205.snk" -p "<STRONG_VAULT_PASSPHRASE_32_CHARS>"
```

*(For SSRS 2019/2022, substitute `-i SSRS` or omit `-i` for default instance. Immediately securely delete any local `.snk` copy once escrowed in your PAM vault.)*

### Task 2: Enable TDE (`AES_256`) on `ReportServer` & `ReportServerTempDB`

Run on the SQL Server instance hosting the catalog databases:

```sql
USE ReportServer;
GO
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2026;
GO
ALTER DATABASE ReportServer SET ENCRYPTION ON;
GO

USE ReportServerTempDB;
GO
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER ASYMMETRIC KEY TDE_EKM_Key_2026;
GO
ALTER DATABASE ReportServerTempDB SET ENCRYPTION ON;
GO
```

### Task 3: Configure Windows Server 2025 Schannel (`X25519_MLKEM768`), `.NET 4.8` TLS 1.3, `HTTP.sys` SSL Binding & `SecureConnectionLevel=3`

```powershell
# Run as Administrator on every SSRS / PBIRS node

# 1. Enable SymCrypt hybrid ML-KEM on Windows Server 2025 (prefer Domain GPO in production)
Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0

# 2. Enforce .NET Framework 4.8 OS-default TLS 1.3 (64-bit & 32-bit)
foreach ($p in @(
    "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319",
    "HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319"
)) {
    Set-ItemProperty -Path $p -Name "SystemDefaultTlsVersions" -Value 1 -Type DWord
    Set-ItemProperty -Path $p -Name "SchUseStrongCrypto"       -Value 1 -Type DWord
}

# 3. Install latest MSOLEDBSQL19 & ODBC Driver 18 for outbound TDS 8.0 / TLS 1.3 data sources
Start-Process msiexec.exe -Wait -ArgumentList '/i "C:\Installers\msoledbsql_19.3_x64.msi" IACCEPTMSOLEDBSQLLICENSETERMS=YES /qn'
Start-Process msiexec.exe -Wait -ArgumentList '/i "C:\Installers\msodbcsql_18.4_x64.msi" IACCEPTMSODBCSQLLICENSETERMS=YES /qn'

# 4. Bind CA-issued TLS certificate to HTTP.sys (or configure via Report Server Configuration Manager)
$certHash = "<CERT_THUMBPRINT_NO_SPACES>"
$appId    = "{1d40ebc7-1983-4ac5-82aa-1e17a7ae9a0e}" # Standard PBIRS/SSRS HTTP.sys AppID (verify existing via netsh http show sslcert)
netsh http delete sslcert ipport=0.0.0.0:443
netsh http add sslcert ipport=0.0.0.0:443 certhash=$certHash appid=$appId

# 5. Back up RSReportServer.config and enforce SecureConnectionLevel = 3
$cfgPath = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer\rsreportserver.config"
Copy-Item $cfgPath "$cfgPath.bak_20261205" -Force
[xml]$cfg = Get-Content $cfgPath
($cfg.Configuration.Service.Add | Where-Object { $_.Key -eq "SecureConnectionLevel" }).Value = "3"

# 6. Harden SMTP Email Delivery Extension for TLS (port 587 + StartTLS=True)
$smtpCfg = ($cfg.Configuration.Extensions.Delivery.Extension | Where-Object { $_.Name -eq "Report Server Email" }).Configuration.RSEmailDPConfiguration
$smtpCfg.SMTPServer     = "smtp-relay-tls13.corp.example.com"
$smtpCfg.SMTPServerPort = "587"
$smtpCfg.StartTLS       = "True"
$cfg.Save($cfgPath)

# 7. Size HTTP.sys buffers for larger PQC certs/headers (PQC-A2)
$httpParams = "HKLM:\SYSTEM\CurrentControlSet\Services\HTTP\Parameters"
Set-ItemProperty -Path $httpParams -Name "MaxFieldLength"  -Value 65534 -Type DWord
Set-ItemProperty -Path $httpParams -Name "MaxRequestBytes" -Value 65536 -Type DWord

# 8. Restart Report Server service (reboot required after HTTP.sys / Schannel protocol updates)
Restart-Service -Name "PowerBIReportServer" -Force # Or "SQLServerReportingServices" for SSRS 2019/2022
```

### Task 4: Harden File Share Subscription Targets (SMB 3.1.1 `AES-256-GCM`)

Run on the Windows File Server hosting report subscription output shares:

```powershell
# Enforce SMB 3.1.1 encryption (AES-256-GCM on WS2022/2025) and reject unencrypted access
Set-SmbServerConfiguration -EncryptData $true -RejectUnencryptedAccess $true -Force
Set-SmbShare -Name "BI_Report_Drops" -EncryptData $true -Force

# Verify AES-256-GCM cipher suite order on Windows Server 2022/2025
Set-SmbServerConfiguration -CipherSuiteOrder "AES_256_GCM,AES_256_CCM" -Force
Get-SmbServerConfiguration | Select-Object EncryptData, RejectUnencryptedAccess, CipherSuiteOrder
```

### Task 5: Update Report Data Source Connection Strings for TDS 8.0 / TLS 1.3

Update shared data sources (via Web Portal or PBIRS REST API `/api/v2.0/DataSources`) to eliminate `TrustServerCertificate=True` and enforce strict TLS 1.3:
- **OLE DB (`MSOLEDBSQL19`):** `Provider=MSOLEDBSQL19;Data Source=sql01.corp.example.com;Initial Catalog=EnterpriseDW;Use Encryption for Data=Strict;Trust Server Certificate=False;`
- **ODBC (Driver 18+):** `Driver={ODBC Driver 18 for SQL Server};Server=sql01.corp.example.com;Database=EnterpriseDW;Encrypt=strict;TrustServerCertificate=no;`
- **Oracle (ODP.NET 23ai/26ai):** Use `TCPS` descriptor with `SSL_VERSION=1.3` and CA wallet/OS trust store.

### Task 6: Post-Change Verification (Confirm `COMPLIANT` State)

```bash
# 1. Verify Report Server Web Portal HTTPS negotiates TLS 1.3 + X25519MLKEM768 via OpenSSL 3.5+
openssl s_client -connect reports.corp.example.com:443 \
  -servername reports.corp.example.com \
  -tls1_3 -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"

# Expected Output:
#   Protocol  : TLSv1.3
#   Cipher    : TLS_AES_256_GCM_SHA384
#   Server Temp Key: X25519MLKEM768, 1216 bits
#   Verify return code: 0 (ok)
```

```powershell
# 2. Verify HTTP port 80 is closed or redirects strictly to HTTPS; verify SecureConnectionLevel=3
[xml]$cfg = Get-Content "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer\rsreportserver.config"
($cfg.Configuration.Service.Add | Where-Object { $_.Key -eq "SecureConnectionLevel" }).Value
# Expected: 3
```

```sql
-- 3. Verify ReportServer & ReportServerTempDB TDE AES_256 on backing SQL Server
SELECT d.name, dek.encryption_state, dek.key_algorithm, dek.key_length
FROM sys.databases d
JOIN sys.dm_database_encryption_keys dek ON d.database_id = dek.database_id
WHERE d.name IN ('ReportServer', 'ReportServerTempDB');
-- Expected: encryption_state=3, key_algorithm='AES', key_length=256

-- 4. Run a test report against a TDS 8.0 SQL Server 2025 source and confirm ProtocolHex = 0x08000000
SELECT s.host_name, s.program_name, c.encrypt_option,
       CONVERT(varchar(10), CONVERT(binary(4), c.protocol_version), 1) AS ProtocolHex
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON c.session_id = s.session_id
WHERE s.host_name = '<REPORT_SERVER_HOSTNAME>';
-- Expected: encrypt_option='TRUE', ProtocolHex='0x08000000'
```

---

## 7. Database User & Application Team FAQ

1. **Q: Will business users notice any change when opening reports in the Web Portal after enabling hybrid PQC TLS 1.3?**  
   **A:** Modern browsers (Chrome, Edge, Firefox, Safari) already support `X25519MLKEM768` out of the box—users will see zero disruption and slightly faster TLS 1.3 page loads. Only old bookmarks pointing to `http://` will be redirected to `https://` once `SecureConnectionLevel=3` is active.
2. **Q: Why can't we keep emailing weekly financial and HR reports as PDF/Excel attachments?**  
   **A:** Standard email traverses multiple relays and sits indefinitely in user mailboxes—making sensitive PDF/Excel attachments a prime **Harvest Now, Decrypt Later (HNDL)** and data-leakage risk (`PQC-T5`). Switching subscriptions to **`IncludeLink=True` (Portal Link only)** ensures users authenticate over hybrid PQC HTTPS (`X25519MLKEM768`) to view/download the report directly from PBIRS/SSRS.
3. **Q: Why did our SSRS reports break immediately after the DBA team turned on `Force Strict Encryption` on SQL Server 2025?**  
   **A:** Older SSRS data providers (including legacy `SQLNCLI11`, `MSOLEDBSQL` v18, or `.NET` `System.Data.SqlClient` in legacy SSRS `SQL` data sources) cannot speak TDS 8.0. Upgrade the Report Server host to `MSOLEDBSQL19` (19.3+) / ODBC 18+ (or current PBIRS supporting `Microsoft.Data.SqlClient`), apply the `.NET 4.8` TLS 1.3 registry keys, and update data source connection strings to `Encrypt=Strict;TrustServerCertificate=False;`.
4. **Q: Is `rskeymgmt.exe -s` (rotating the SSRS symmetric key) safe to run in production, or does it wipe our data source passwords?**  
   **A:** `rskeymgmt.exe -s` is **non-destructive**—it generates a fresh AES-256 symmetric key and cleanly re-encrypts all existing stored credentials and connection strings in `ReportServer`. Always run `rskeymgmt.exe -e` first to back up the old key, schedule a brief quiet window, and **never** confuse `-s` with `-d` (which deletes all encrypted content).
5. **Q: We still run SSRS 2019. Do we have to migrate to Power BI Report Server (PBIRS)?**  
   **A:** SSRS 2019 can run on Windows Server 2022/2025 for Web Portal TLS, but Microsoft consolidated ongoing on-premises reporting innovation onto **Power BI Report Server (PBIRS)** starting with the SQL Server 2025 wave (while SSRS 2022 remains supported with security updates through 2033). Plan an upgrade to **PBIRS** (or Microsoft Fabric / Power BI Service) on Windows Server 2025 for full long-term PQC & TDS 8.0 alignment.
6. **Q: Do Report Builder users on developer laptops need driver updates too?**  
   **A:** Yes. Report authors running Microsoft Report Builder or Visual Studio SSRS Projects locally connect directly to dev/UAT SQL Servers. They must install `MSOLEDBSQL19` (19.3+) / ODBC 18+ and ensure their workstation trusts the enterprise internal root CA to author reports against TDS 8.0 databases.
7. **Q: How do we avoid breaking reports when our 90-day TLS certificate auto-renews?**  
   **A:** Automate certificate renewal via ADCS/ACME/Vault PKI paired with a post-renewal PowerShell hook that updates the `HTTP.sys` SSL binding (`netsh http delete/add sslcert` or WMI `MSReportServer_ConfigurationSetting.CreateSSLCertificateBinding`) and reloads cleanly—never rely on manual 3-year certificate renewals.
8. **Q: Are cached report snapshots and `ReportServerTempDB` data protected against quantum decryption at rest?**  
   **A:** Yes—once SQL Server TDE `AES_256` is enabled on both `ReportServer` and `ReportServerTempDB` (which automatically encrypts SQL `tempdb` too) and BitLocker `AES-256-XTS` is enabled on the Report Server host disks, all data at rest meets NIST PQC & CNSA 2.0 symmetric strength (`PQC-R1`).

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Microsoft SQL Server (On-Premises & IaaS)](sql-server.md)
- [SOP: SQL Server Integration Services (SSIS)](ssis.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](../azure/azure-sql.md)
- [SOP: Azure Data Factory (ADF & SHIR)](../azure/data-factory.md)
