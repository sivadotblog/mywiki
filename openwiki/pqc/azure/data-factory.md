---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) for Azure Data Factory (ADF & SHIR)"
description: "Azure Data Factory sits directly in the highest Harvest Now, Decrypt Later (HNDL) risk path of an enterprise data estate because it extracts bulk sensitive datasets across trust boundaries (on-premises ↔ Azure, SaaS."
tags: [pqc, security, cryptography, sop, azure, azure-data-factory, adf, shir, etl, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) for Azure Data Factory (ADF & SHIR)

> **SOP ID:** `SOP-PQC-AZ-ADF-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Platform Scope:** Azure Data Factory (ADF v2 Control Plane, Azure Integration Runtime, Managed Virtual Network IR, Self-Hosted Integration Runtime [SHIR], Key Vault-backed Linked Services, Custom/Batch/SFTP/PGP Activities, and Azure-SSIS IR).  
> **Target Audience:** Data Integration Engineers, ADF Platform Admins, Windows Server Infrastructure Engineers, Network/Firewall Engineers, and Security Architects.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

### 1.1 Microsoft QSP 2029 & ADF/SHIR Cryptographic Realities

Azure Data Factory sits directly in the **highest Harvest Now, Decrypt Later (HNDL) risk path** of an enterprise data estate because it extracts bulk sensitive datasets across trust boundaries (on-premises ↔ Azure, SaaS ↔ ADLS Gen2, B2B SFTP ↔ Lakehouse). As of **December 2026**, ADF's PQC readiness splits sharply across its three runtime planes:

1. **Self-Hosted Integration Runtime (SHIR) on Windows Server 2025 — Native Hybrid PQC Ready!**
   - **Major 2026 Advantage:** Windows Server 2025 ships with Microsoft **SymCrypt** integrated into **Schannel**, natively supporting NIST FIPS 203 hybrid post-quantum TLS 1.3 key exchange (**`X25519MLKEM768`**). Note that hybrid PQC curves are **disabled by default** in Windows Server 2025 and must be explicitly enabled via Group Policy (`ECC Curve Order`) or PowerShell.
   - Once enabled on Windows Server 2025 SHIR nodes (with .NET 4.8.1 and current SHIR MSI + ODBC 18+ / JDBC 12.6+ on JDK 21+/24+), SHIR can negotiate **hybrid `X25519MLKEM768` TLS 1.3** with any PQC-enabled endpoint (including WS2025 SQL Server 2025/2022 targets, Azure Front Door PQC proxies, and future QSP 2029 Azure endpoints).
   - **Critical SHIR Caveats:**
     - SHIR running on **Windows Server 2016/2019** lacks TLS 1.3 Schannel support entirely (`NON-COMPLIANT`); **Windows Server 2022** supports classical TLS 1.3 (`TRANSITIONAL` only). Upgrade all Tier-0/1 SHIR fleets to **Windows Server 2025**.
     - SHIR multi-node intranet TLS/SSL encryption traditionally requires legacy **CSP (Cryptographic Service Provider)** certificates rather than CNG/KSP keys — verify certificate provider compatibility before swapping internal node certs.
     - SHIR relies on **Azure Relay** and ADF control plane endpoints over port 443 (`TLS 1.2/1.3`). Disabling TLS 1.2 completely on a SHIR host can break legacy on-premises data sources (older Oracle, DB2, SAP, or SQL Server instances) — use staged protocol hardening.
2. **ADF Control Plane & Managed Virtual Network IR (`TRANSITIONAL`):**
   - ADF control plane and Azure Managed VNet IR enforce **TLS 1.2 minimum** and negotiate **TLS 1.3** with modern sinks/sources, but do **not** yet expose a toggle to enforce TLS 1.3-only or native `ML-KEM` on Microsoft-managed Azure IR compute (tracked under **Microsoft QSP 2029**).
   - **Customer-Managed Keys (CMK):** ADF encrypts all pipeline metadata, stored credentials, and linked service connection strings at rest using **AES-256**, optionally double-encrypted via **CMK in Azure Key Vault** (`RSA` / `RSA-HSM` 2048/3072/4096; Managed HSM / Key Vault Premium `RSA-HSM` 3072/4096 is the approved `TRANSITIONAL` bridge under `PQC-K1`).
   - **Zero Stored Credentials:** Best practice under `STD-DATA-PQC-001` is storing **zero** passwords or keys inside ADF itself—route all secrets to **Azure Key Vault Linked Services** accessed via **Managed Identity**, or eliminate secrets altogether with Entra ID RBAC.
3. **SFTP, PGP & Custom Activities (High HNDL Exposure):**
   - ADF's built-in SFTP connector (based on SSH.NET) does **not** yet support OpenSSH 9.9+/10.0+ hybrid PQC key exchange (`mlkem768x25519-sha256`). Likewise, legacy RSA-2048 PGP encryption/decryption run in Azure Functions/Batch custom activities is `NON-COMPLIANT` for multi-year confidential payloads.
4. **Azure-SSIS Integration Runtime:**
   - Workloads running SSIS packages on Azure-SSIS IR inherit SSIS package encryption (`ProtectionLevel`), ODBC/OLE DB driver, and SSISDB TDE requirements. Follow **[SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)** in tandem with this SOP for all Azure-SSIS IR nodes.

### 1.2 Shared Responsibility Matrix

| Cryptographic Layer | Microsoft Owns (ADF PaaS) | Customer Platform Team Owns |
| :--- | :--- | :--- |
| **ADF Control Plane & Metadata Encryption** | AES-256 platform encryption of factory definitions & runtime state; Azure Relay TLS 1.2/1.3 gateway | Enabling ADF CMK (Key Vault Premium / Managed HSM `RSA-HSM` 3072/4096), disabling `publicNetworkAccess`, and configuring Managed Identities |
| **Managed VNet IR & Data Flows** | Ephemeral Spark/IR compute patching, TLS 1.2/1.3 negotiation, QSP 2029 `ML-KEM` upgrade | Provisioning Managed VNet IR (`default`), approving Managed Private Endpoints to all sources/sinks, enforcing strict SSL/TLS on every Linked Service |
| **Self-Hosted IR (SHIR) Hosts** | SHIR MSI binary updates and built-in connector updates | **Full OS & Crypto Stack:** Windows Server 2025 upgrade, SymCrypt/Schannel `X25519MLKEM768` enablement, ODBC 18+ / OLE DB 19+ / JDK 21+ driver lifecycle, VBS/Credential Guard, DPAPI/cert store hardening |
| **Linked Service Auth & Secrets** | Managed Identity token issuance (Entra ID) | Eliminating inline connection-string passwords/SAS keys, enforcing Azure Key Vault Linked Services, migrating to Managed Identity / OIDC auth |
| **SFTP / PGP / Custom Activities** | Azure Batch / Container Apps / Functions runtime hosting | Upgrading B2B SFTP transfers to OpenSSH 9.9+/10.0+ PQC containers or cloud-native sharing; replacing RSA-2048 PGP with AES-256 + PQC KEM / OpenPGP RFC 9580 PQC |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC) | TRANSITIONAL (Approved 2026 Bridge) | NON-COMPLIANT (Remediate per Mosca Tier) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | SHIR on WS2025 with Schannel `X25519MLKEM768` TLS 1.3 enabled to PQC-capable sources/sinks; Managed VNet IR on QSP 2029 hybrid TLS 1.3. | Managed VNet IR / SHIR negotiating **TLS 1.3** over Private Link / Managed Private Endpoints / ExpressRoute (with TLS 1.2 temporarily allowed *only* for documented legacy on-prem sources). | SHIR on Windows Server 2016/2019 (TLS 1.2 max), public internet data movement for Tier-0/1, `Encrypt=false`, or Linked Services permitting TLS 1.0/1.1. |
| **PQC-T2** | **Certificate Validation** | `TrustServerCertificate=false`, `enableServerCertificateValidation=true`, and `Encrypt=strict` across all SQL, REST, HTTP, and SFTP Linked Services. | Same as Compliant (no transitional exception for MitM bypass). | `TrustServerCertificate=true`, `enableServerCertificateValidation=false`, `skipHostKeyValidation=true` on SFTP, or disabled SSL verification in Web/REST activities. |
| **PQC-T3** | **Client Drivers & SDKs** | SHIR on WS2025 + latest SHIR MSI + ODBC 18.4+ / OLE DB 19+ / JDK 24+ / Oracle 23ai+ Client linked against SymCrypt/OpenSSL 3.5+. | SHIR on WS2022/2025 + auto-updated SHIR MSI + ODBC 18+ / JDBC 12.6+ (JDK 21+) + Managed VNet IR latest connectors. | EOL SHIR MSI (> 6 months old), ODBC 17-, SQLNCLI, JDK 8/11 on SHIR hosts, or legacy Oracle/DB2/SAP drivers incapable of TLS 1.3. |
| **PQC-T4** | **East-West & Multi-Node SHIR** | Hybrid PQC TLS 1.3 across Managed VNet IR private endpoints, SHIR HA node-to-node communication, and ExpressRoute MACsec/IPsec PQC tunnels. | Managed VNet IR with Managed Private Endpoints to all Azure targets; SHIR HA intranet encryption enabled with automated cert rotation over isolated VNet. | Standard Azure IR (non-Managed VNet) traversing public Azure IPs for Tier-0/1; unencrypted SHIR multi-node intranet comms. |
| **PQC-T5** | **SFTP, PGP & B2B Feeds** | Containerized OpenSSH 9.9+/10.0+ (`mlkem768x25519-sha256`) custom activity or direct cloud-to-cloud TLS 1.3 hybrid transfer; PQC OpenPGP (RFC 9580 + ML-KEM) or AES-256 KMS envelope. | ADF SFTP connector using modern ECDH (`curve25519-sha256`) + `rsa-sha2-512`/`ecdsa` host keys with strict host-key verification and migration plan off SFTP/PGP. | Built-in SFTP with `skipHostKeyValidation=true`, SSH-RSA/SHA-1 KEX, FTP/FTPS on TLS 1.2, or Custom/Batch activities encrypting long-lived Tier-0 files with RSA-2048 PGP. |
| **PQC-R1** | **Staging & Temp Storage** | **AES-256** on ADF metadata, staging ADLS Gen2 accounts (with infrastructure encryption), and SHIR OS/temp disks (BitLocker AES-256 / Azure Disk Encryption CMK). | None — AES-256 is mandatory today. | Unencrypted SHIR VM temp/pagefile disks (where Copy activity buffers sensitive rows) or unencrypted staging storage. |
| **PQC-R2** | **Hashing & Integrity** | SHA-384 / SHA-512 in Mapping Data Flows (`sha2(512, ...)`) and file checksum validation activities. | SHA-256 (`sha2(256, ...)`) where external B2B manifest checksums require SHA-256. | MD5 or SHA-1 used for sensitive data hashing, PII tokenization, or tamper detection inside Data Flows/Expressions. |
| **PQC-R3** | **Pipeline & Key Backups** | Git-integrated ARM/Bicep repos with **zero secrets**; Key Vault Managed HSM backups encrypted with AES-256 / HSM wrapping; SHIR config backup encrypted via AES-256 KMS. | Automated Git CI/CD without credentials + SHIR registration keys rotated immediately after backup/recovery. | Hardcoded credentials committed to ADF Git repos or unencrypted SHIR local credential exports (`dmgcmd -Backup`). |
| **PQC-R4** | **Payload / Field Encryption** | Pipeline-level AES-256-GCM field encryption via Key Vault symmetric/`ML-KEM` KEK when moving Tier-0 data through untrusted zones. | AES-256 payload encryption via Key Vault HSM RSA-3072/4096 envelope in Custom/Databricks/Fabric activities. | Custom ADF activities implementing homegrown crypto or RSA-2048 direct payload encryption. |
| **PQC-K1** | **CMK & Secret Wrapping** | ADF CMK using `ML-KEM` or symmetric `oct-HSM` once GA under QSP 2029. | ADF CMK configured with **Key Vault Premium / Managed HSM `RSA-HSM` 3072/4096** (versionless URI) + all runtime credentials externalized to Azure Key Vault Linked Services. | Inline passwords/keys stored directly in ADF Linked Services without CMK, or software-only `RSA-2048` CMK on Tier-0 factories. |
| **PQC-K2** | **KMS / HSM Readiness** | FIPS 140-3 Level 3 HSM / Key Vault PQC GA; WS2025 VBS + Credential Guard protecting SHIR local DPAPI store. | Key Vault Premium (HSM-backed) / Managed HSM with purge protection + WS2025 SHIR with BitLocker AES-256 & VBS. | Key Vault Standard for Tier-0 CMK, or SHIR running on unhardened VMs with local admin credential reuse. |
| **PQC-K3** | **Key & Credential Rotation** | Automated CMK rotation ($\le$ 90d Tier-0 / $\le$ 365d Tier-1); SHIR auth keys rotated post-registration; Key Vault secret rotation via Event Grid. | Annual CMK rotation + automated 90-day rotation of any remaining non-MI secrets in Key Vault. | Never-rotated SHIR auth keys, static Service Principal secrets, or pinned CMK key versions. |
| **PQC-K4** | **BYOK Key Import** | Key Vault BYOK imported via `ML-KEM` / AES-KWP / isolated HSM ceremony. | RSA-4096 HSM KEK import with strict Prod/Non-Prod Key Vault isolation. | Shared Key Vault or CMK across Prod and Dev/Test Data Factories. |
| **PQC-I1** | **Factory & Linked Auth** | System/User-Assigned **Managed Identity** across 100% of Azure Linked Services; Entra ID / Workload Identity Federation for cross-cloud. | Managed Identity for Azure targets + Key Vault-backed short-lived rotated secrets ($\le$ 90d) for legacy on-prem DBs. | Shared Account Keys, SAS tokens with > 24h TTL, SQL `sa` logins, or long-lived static RSA key-pairs (e.g., unrotated Snowflake/SFTP keys). |
| **PQC-I2** | **PKI & Certificates** | Automated `ML-DSA` / hybrid certs for SHIR intranet & mTLS REST Linked Services. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs via Key Vault / internal ACME/EST PKI. | Manual multi-year static client certs uploaded into ADF Linked Services or SHIR hosts. |
| **PQC-I3** | **Code & Package Signing** | Custom Activity binaries, container images, PowerShell scripts, and SSIS `.ispac` packages signed with `ML-DSA` / Sigstore. | Signed with ECDSA P-384 / RSA-3072 via CI/CD pipeline before deployment to Azure Batch / Container Apps / SHIR. | Unsigned custom scripts/DLLs executed on SHIR hosts or unverified third-party drivers installed manually. |
| **PQC-I4** | **Audit & Run Logs** | ADF `ActivityRuns`, `PipelineRuns`, and `TriggerRuns` shipped to Immutable WORM Storage + Sentinel with SHA-384/512 digest. | Diagnostic Settings enabled to Log Analytics + Immutable WORM Blob Archive. | Diagnostic logging disabled (ADF native monitor retains only 45 days!). |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Zero cipher/key strings in Linked Services, Data Flows, or Custom Activities; CI/CD static scan checks ARM templates for PQC violations. | Quarterly automated ARM template & Linked Service JSON scan updating the CBOM. | Hardcoded `TrustServerCertificate=true`, static keys, or custom crypto inside ADF pipelines/expressions. |
| **PQC-A2** | **Schema & Buffer Sizing** | Staging schemas and ADF Variable/Parameter payloads handling certs/tokens verified for PQC artifact sizes ($\ge$ 16 KB; ADF string variables support up to 4 MB). | Audited pipelines that move certificate/signature columns to verify sink column widths ($\ge$ 16 KB). | Pipelines truncating `VARBINARY`/`VARCHAR` cert/signature columns during Copy Activity schema mapping. |
| **PQC-A3** | **Vendor Governance** | QSP 2029 roadmap tracked for ADF Managed IR & third-party connectors (SAP, Oracle, Snowflake, Salesforce). | Connector vendor PQC roadmaps documented for Tier-0 feeds. | Purchasing legacy on-prem connectors or B2B appliances incapable of TLS 1.3 or OpenSSH PQC. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Azure Resource Graph (KQL) — Fleet-Wide ADF Posture Audit

```bash
# Audit every Azure Data Factory for Public Network Access, CMK Encryption, and Managed Identity
az graph query -q "
Resources
| where type =~ 'microsoft.datafactory/factories'
| extend publicAccess = tostring(properties.publicNetworkAccess),
         cmkVault = tostring(properties.encryption.vaultBaseUrl),
         cmkKey = tostring(properties.encryption.keyName),
         cmkVersion = tostring(properties.encryption.keyVersion),
         identityType = tostring(identity.type)
| project subscriptionId, resourceGroup, name, location,
          publicAccess, cmkVault, cmkKey, cmkVersion, identityType
| order by cmkVault asc, publicAccess desc
" --first 1000 -o table
```

### 3.2 Azure CLI — Inspect Integration Runtimes & Linked Service Cryptographic Hygiene

Run this audit script per Data Factory to flag: (a) non-Managed VNet IRs, (b) SHIR nodes, (c) Linked Services using `TrustServerCertificate=true`, `Encrypt=false`, `skipHostKeyValidation=true`, inline passwords, SAS tokens, or missing Key Vault references:

```bash
RG_NAME="<resource-group>"
ADF_NAME="<data-factory-name>"

# 1. List all Integration Runtimes (check Managed VNet vs Standard Azure IR vs SHIR vs Azure-SSIS)
az datafactory integration-runtime list \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --query "[].{Name:name, Type:properties.type, ManagedVNet:properties.managedVirtualNetwork.referenceName, Compute:properties.computeProperties.location}" \
  -o table

# 2. Export all Linked Services and scan for PQC/TLS/Auth Non-Compliance
az datafactory linked-service list \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  -o json > /tmp/adf-linked-services.json

jq -r '.[] | {
  name: .name,
  type: .properties.type,
  ir: (.properties.connectVia.referenceName // "AutoResolveIntegrationRuntime"),
  hasKeyVaultSecret: ((tostring) | test("AzureKeyVaultSecret")),
  trustServerCertTrue: ((tostring) | test("TrustServerCertificate\\s*=\\s*(true|yes|1)"; "i")),
  encryptFalse: ((tostring) | test("Encrypt\\s*=\\s*(false|no|0|optional)"; "i")),
  skipCertOrHostCheck: ((tostring) | test("enableServerCertificateValidation\\s*\":\\s*false|skipHostKeyValidation\\s*\":\\s*true"; "i")),
  usesSasOrAccountKey: ((tostring) | test("sasUri|sasToken|accountKey|SharedAccessKey"; "i")),
  usesManagedIdentity: ((tostring) | test("ManagedIdentity|MSI|SystemAssignedManagedIdentity|UserAssignedManagedIdentity"; "i"))
} | select(.trustServerCertTrue or .encryptFalse or .skipCertOrHostCheck or .usesSasOrAccountKey or (.usesManagedIdentity | not))' \
  /tmp/adf-linked-services.json
```

### 3.3 PowerShell — Inspect SHIR Host OS, TLS 1.3, Hybrid ML-KEM Curves, and Drivers

Run on every **Self-Hosted Integration Runtime (SHIR)** Windows VM (via Azure Run Command, WinRM, or Intune/SCCM):

```powershell
# 1. OS Version & Build (Verify Windows Server 2025 = Build 26100+)
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber

# 2. Installed SHIR Version & .NET Framework Release (4.8.1 = 533320+)
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\DataTransfer\DataManagementGateway\ConfigurationManager" -ErrorAction SilentlyContinue |
  Select-Object GatewayVersion
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full" | Select-Object Release, Version

# 3. Check Schannel TLS 1.3 Server/Client state & ECC/PQC Curve Order (Look for X25519MLKEM768)
Get-TlsEccCurve
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\Client" -ErrorAction SilentlyContinue
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client" -ErrorAction SilentlyContinue

# 4. Audit Installed Database Drivers (Flag ODBC < 18, SQLNCLI, old OLE DB, old Java/OpenSSL)
Get-OdbcDriver | Select-Object Name, Platform, @{N='Version';E={$_.Attribute.Driver}}
java -version 2>&1

# 5. Check BitLocker AES-256 status on OS & Temp disks + Virtualization-Based Security (VBS)
Get-BitLockerVolume | Select-Object MountPoint, EncryptionMethod, VolumeStatus
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard |
  Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
```

### 3.4 CBOM Checklist for ADF & SHIR

- [ ] Every ADF instance mapped to Mosca Tier, CMK Vault/Key URI, `publicNetworkAccess`, and Managed VNet IR coverage.
- [ ] Full SHIR VM inventory: OS build (`WS2016/2019/2022/2025`), SHIR MSI version, Schannel `X25519MLKEM768` status, ODBC/JDBC/Oracle/SAP driver versions, and BitLocker AES-256 state.
- [ ] Complete Linked Service matrix flagging: `TrustServerCertificate=true`, `Encrypt=false/optional`, `skipHostKeyValidation=true`, inline passwords, SAS tokens, and static RSA key-pairs.
- [ ] Inventory of all **SFTP**, **PGP**, **Custom/Azure Batch**, and **Azure-SSIS IR** pipelines (cross-referenced to `pqc-sop-ssis.md`).

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovery Finding | Control Violated | Risk / Mosca Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| SHIR running on Windows Server 2016/2019 (or WS2022 without upgrade plan) | `PQC-T1`, `PQC-T3` | **Critical (HNDL)** — no SymCrypt hybrid `ML-KEM` (or no TLS 1.3 on WS2016/2019) | Provision fresh **Windows Server 2025** SHIR VMs in parallel HA cluster, enable `X25519MLKEM768` in Schannel, migrate pipelines, decommission legacy nodes. |
| Pipelines running on default `AutoResolveIntegrationRuntime` (non-Managed VNet) for Tier-0/1 | `PQC-T1`, `PQC-T4` | **High (HNDL)** — traverses public Azure endpoints | Create **Managed VNet IR**, approve Managed Private Endpoints to all Azure targets, repoint Linked Services `connectVia`. |
| Linked Services with `TrustServerCertificate=true` or `Encrypt=optional` | `PQC-T2`, `PQC-T1` | **Critical (MitM)** — silently allows downgrade/spoofing | Install enterprise root CA on SHIR hosts; switch SQL Linked Services to `Encrypt=strict;TrustServerCertificate=false` (ODBC 18+/TDS 8.0). |
| ADF missing CMK or using pinned Key Version / Key Vault Standard | `PQC-K1`, `PQC-K3` | **High** — blocks auto-rotation / software-backed keys | Configure ADF CMK pointing to Key Vault Premium / Managed HSM `RSA-HSM` 3072/4096 with **omitted `keyVersion`** for auto-rotation. |
| Linked Services using SAS tokens, Storage Account Keys, or inline passwords | `PQC-I1`, `PQC-K1` | **High** — static long-lived secrets | Convert Azure targets to **Managed Identity**; move remaining on-prem/SaaS credentials into **Azure Key Vault Linked Services** with 90-day rotation. |
| SFTP / PGP B2B feeds using legacy SSH KEX or RSA-2048 PGP | `PQC-T5`, `PQC-R3` | **Critical (HNDL)** — external internet traffic & multi-year archives | Migrate B2B drops to cloud-native sharing (Delta Sharing / Entra B2B ADLS over TLS 1.3) or Azure Container Apps running **OpenSSH 10.0 (`mlkem768x25519-sha256`)** & RFC 9580 PQC OpenPGP. |
| Azure-SSIS IR running legacy packages/drivers | `PQC-T3`, `PQC-I3` | **High** — legacy OLE DB / unprotected `.ispac` | Execute full remediation per [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md). |

### 4.2 Blast Radius & Compensating Controls

1. **SHIR Windows Server 2025 & Schannel Hardening Blast Radius:**
   - Enabling `X25519MLKEM768` at the top of `ECC Curve Order` on WS2025 sends a larger TLS 1.3 `ClientHello` (~1.5 KB vs. ~300 bytes). Legacy on-premises IDS/IPS appliances, WAN accelerators, or stateful firewalls with broken TCP reassembly may drop hybrid handshakes! **Always test on a Wave 0 Canary SHIR node** across every on-premises firewall path first.
   - **Do NOT disable TLS 1.2 globally on SHIR** until *every* on-premises target database (SQL Server, Oracle, DB2, SAP, REST API) has been verified on TLS 1.3. Keep TLS 1.3 preferred + TLS 1.2 fallback during migration, and enforce TLS 1.3 strictly on target servers as they upgrade.
2. **SHIR Intranet Certificate Caveat (CSP vs. CNG):**
   - If you configure custom TLS certificates for SHIR multi-node intranet communication (`dmgcmd -SetIntranetCert`), confirm whether your SHIR version requires a legacy **CSP** key container before migrating to CNG/ECDSA certs; otherwise node-to-node HA sync will fail on restart.
3. **Managed VNet IR Startup Latency & Cost:**
   - Managed VNet IR incurs a cold-start spin-up delay (~1–2 minutes for Copy Activity unless TTL/warm pool is configured). Factor this into SLA-sensitive micro-batch pipelines (or move sub-minute streaming to Event Hubs / Fabric Eventstream).
4. **Compensating Controls (Approved 2026 Bridge):**
   - For ADF **Managed VNet IR** (where Microsoft controls the TLS stack until QSP 2029): enforce **Managed Private Endpoints** + `publicNetworkAccess=Disabled` + **Azure Key Vault Premium/Managed HSM CMK** + **Managed Identity auth** to achieve approved `TRANSITIONAL` status.
   - For **External Webhook / REST API** ingestion into ADF: front external APIs with **Azure Front Door** enforcing TLS 1.3 + hybrid `X25519MLKEM768`, routing over Private Link to Azure backend targets.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Target Window | Key Activities & Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary (Dev/Test)** | Non-prod ADF, 2-node WS2025 Canary SHIR cluster, 5 representative Linked Services (SQL, ADLS, REST, SFTP, Key Vault) | Q1 2027 (Weeks 1–3) | Enable WS2025 `X25519MLKEM768`, test firewall MTU/ClientHello handling, enable ADF CMK + Managed VNet IR, validate `Encrypt=strict` & Managed Identity cutover. **Exit Gate:** Zero handshake drops across 500+ canary pipeline runs. |
| **Wave 1: Tier 2 (Standard)** | Dev/QA/Sandbox factories & ephemeral ETL pipelines | Q1–Q2 2027 | Eliminate all `TrustServerCertificate=true` and inline secrets; migrate standard IRs to Managed VNet IR; add CI/CD ARM template PQC linter gate. |
| **Wave 2: Tier 1 (High)** | Enterprise ERP/CRM/HR batch pipelines & Production SHIR clusters | Q2 2027 | Side-by-side blue/green SHIR migration to Windows Server 2025 HA pools; install ODBC 18.4+ / JDK 21+; enable ADF CMK (`RSA-HSM-4096`) and Managed Private Endpoints. |
| **Wave 3: Tier 0 (Critical)** | Regulated PII/PHI/Financial ingestion factories, B2B SFTP/PGP feeds, Azure-SSIS IR | Q2–Q4 2027 | Disable `publicNetworkAccess` on ADF; migrate B2B SFTP/PGP off legacy connectors to OpenSSH 10.0 PQC / cloud-native sharing; lock WORM diagnostic log archives; complete `pqc-sop-ssis.md` checklist. |

### 5.2 Maintenance Windows & Rollback Procedure

- **Blue/Green SHIR Cutover (Zero Downtime):** Stand up the new Windows Server 2025 SHIR cluster as a separate IR (e.g., `shir-prod-ws2025`) or add WS2025 nodes into the existing HA SHIR pool (note: all nodes in one SHIR pool should share consistent driver versions during cutover!). For maximum safety, use a new SHIR name and swap `connectVia` per Linked Service in Git/CI-CD during a **1-hour pipeline pause window**.
- **Rollback Steps:**
  1. *Hybrid ML-KEM Firewall Drops on WS2025 SHIR:* Remove `X25519MLKEM768` from the top of `ECC Curve Order` via PowerShell (`Disable-TlsEccCurve -Name X25519MLKEM768`) and reboot the canary SHIR node—falls back cleanly to classical `X25519` TLS 1.3 without touching pipelines.
  2. *Driver/TDS 8.0 Failure:* Repoint the affected Linked Service `connectVia` back to the standby SHIR pool via Git PR revert (< 5 min RTO) while updating the target database's TLS certificate/driver.
  3. *Managed Private Endpoint DNS Failure:* Verify Private Endpoint approval on the target resource; if needed, pause trigger execution rather than re-opening public internet access on Tier-0 storage.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Harden Windows Server 2025 SHIR Nodes with SymCrypt Hybrid `X25519MLKEM768`

Run elevated PowerShell on every new Windows Server 2025 SHIR VM:

```powershell
# 1. Verify OS is Windows Server 2025 (Build >= 26100)
$build = (Get-CimInstance Win32_OperatingSystem).BuildNumber
if ([int]$build -lt 26100) { throw "Windows Server 2025 (Build 26100+) required for native Schannel ML-KEM!" }

# 2. Enforce TLS 1.3 Client/Server and disable legacy TLS 1.0 / 1.1 in Schannel
$legacyProtocols = @("SSL 2.0", "SSL 3.0", "TLS 1.0", "TLS 1.1")
foreach ($proto in $legacyProtocols) {
    foreach ($side in @("Client", "Server")) {
        $path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\$proto\$side"
        New-Item -Path $path -Force | Out-Null
        Set-ItemProperty -Path $path -Name "Enabled" -Value 0 -Type DWord
        Set-ItemProperty -Path $path -Name "DisabledByDefault" -Value 1 -Type DWord
    }
}

foreach ($side in @("Client", "Server")) {
    $path13 = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3\$side"
    New-Item -Path $path13 -Force | Out-Null
    Set-ItemProperty -Path $path13 -Name "Enabled" -Value 1 -Type DWord
    Set-ItemProperty -Path $path13 -Name "DisabledByDefault" -Value 0 -Type DWord
}

# 3. Enable Hybrid Post-Quantum X25519MLKEM768 at the TOP of Schannel ECC Curve Order
# (Alternatively manage fleet-wide via GPO: Computer Config > Admin Templates > Network > SSL Config Settings > ECC Curve Order)
$eccPolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Cryptography\Configuration\SSL\00010002"
New-Item -Path $eccPolicyPath -Force | Out-Null
Set-ItemProperty -Path $eccPolicyPath -Name "EccCurves" -Type MultiString -Value @(
    "X25519MLKEM768",
    "X25519",
    "NistP384",
    "NistP256"
)

# 4. Enforce .NET Framework 4.8.1 Strong Crypto & System Default TLS Versions (allows TLS 1.3 via Schannel)
foreach ($netPath in @(
    "HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319",
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v4.0.30319"
)) {
    Set-ItemProperty -Path $netPath -Name "SchUseStrongCrypto" -Value 1 -Type DWord
    Set-ItemProperty -Path $netPath -Name "SystemDefaultTlsVersions" -Value 1 -Type DWord
}

# 5. Reboot required for Schannel & ECC Curve Order policy activation
Write-Host "Reboot SHIR host now to activate Schannel TLS 1.3 + X25519MLKEM768."
```

*Install modern drivers on the WS2025 SHIR host:*
- Latest **Microsoft Integration Runtime MSI** (enable auto-update with staggered schedule).
- **Microsoft ODBC Driver 18.4+ for SQL Server** and **OLE DB Driver 19+**.
- **Microsoft Build of OpenJDK 21 LTS (or 24+)** for Parquet/ORC/JDBC Copy activities.
- Enable **BitLocker AES-256** (or Azure Disk Encryption with CMK) on OS and temporary staging disks.

### Task 2: Configure ADF CMK (Versionless Key Vault URI), Managed VNet IR & Private Endpoints

```bash
RG_NAME="rg-adf-prod"
ADF_NAME="adf-enterprise-prod-01"
LOCATION="eastus2"
KV_URI="https://kv-adf-hsm-prod.vault.azure.net/"
KEY_NAME="cmk-adf-prod-rsa4096"
UAMI_ID="/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-adf-prod"

# 1. Disable Public Network Access and attach CMK (omit keyVersion for automatic rotation!)
az rest --method PATCH \
  --uri "https://management.azure.com/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.DataFactory/factories/${ADF_NAME}?api-version=2018-06-01" \
  --body "{
    \"properties\": {
      \"publicNetworkAccess\": \"Disabled\",
      \"encryption\": {
        \"vaultBaseUrl\": \"${KV_URI}\",
        \"keyName\": \"${KEY_NAME}\",
        \"identity\": {
          \"userAssignedIdentity\": \"${UAMI_ID}\"
        }
      }
    }
  }"

# 2. Provision Managed Virtual Network ("default") and Managed VNet Integration Runtime
az datafactory managed-virtual-network create \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --managed-virtual-network-name "default"

az rest --method PUT \
  --uri "https://management.azure.com/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.DataFactory/factories/${ADF_NAME}/integrationRuntimes/ir-managed-vnet-prod?api-version=2018-06-01" \
  --body '{
    "properties": {
      "type": "Managed",
      "managedVirtualNetwork": {
        "type": "ManagedVirtualNetworkReference",
        "referenceName": "default"
      },
      "typeProperties": {
        "computeProperties": {
          "location": "AutoResolve"
        }
      }
    }
  }'

# 3. Create Managed Private Endpoints to Key Vault and ADLS Gen2 (approve on target resources!)
az datafactory managed-private-endpoint create \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --managed-virtual-network-name "default" \
  --managed-private-endpoint-name "mpe-kv-prod" \
  --private-link-resource-id "/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.KeyVault/vaults/kv-adf-hsm-prod" \
  --group-id "vault"

az datafactory managed-private-endpoint create \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --managed-virtual-network-name "default" \
  --managed-private-endpoint-name "mpe-adls-prod" \
  --private-link-resource-id "/subscriptions/<sub-id>/resourceGroups/rg-storage-prod/providers/Microsoft.Storage/storageAccounts/stadlsprod01" \
  --group-id "dfs"
```

### Task 3: Remediate Linked Services (Managed Identity, Key Vault Secrets, TDS 8.0 Strict TLS)

```bash
# 1. Create Azure Key Vault Linked Service (accessed over Managed VNet IR + Managed Identity)
az datafactory linked-service create \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --linked-service-name "ls_akv_prod" \
  --properties '{
    "type": "AzureKeyVault",
    "typeProperties": {
      "baseUrl": "https://kv-adf-hsm-prod.vault.azure.net/"
    },
    "connectVia": {
      "referenceName": "ir-managed-vnet-prod",
      "type": "IntegrationRuntimeReference"
    }
  }'

# 2. Example Compliant Azure SQL Linked Service (Managed Identity + TDS 8.0 Encrypt=strict)
az datafactory linked-service create \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --linked-service-name "ls_azsql_core_prod" \
  --properties '{
    "type": "AzureSqlDatabase",
    "typeProperties": {
      "server": "sql-core-prod.database.windows.net",
      "database": "core_ledger",
      "encrypt": "strict",
      "trustServerCertificate": false,
      "authenticationType": "SystemAssignedManagedIdentity"
    },
    "connectVia": {
      "referenceName": "ir-managed-vnet-prod",
      "type": "IntegrationRuntimeReference"
    }
  }'
```

### Task 4: Replace Legacy B2B SFTP / RSA-2048 PGP Activities

For Tier-0 external B2B file feeds where partners require SFTP/PGP and cannot adopt cloud-native Delta Sharing / Entra B2B:
1. Deploy an **Azure Container Apps Job** (triggered by ADF Web Activity over Managed Identity + Private Endpoint) running a signed Linux container built with **OpenSSH 10.0+** (`KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512`) and **OpenSSL 3.5+**.
2. Replace legacy RSA-2048 PGP file encryption with **OpenPGP RFC 9580 PQC (`ML-KEM-768+X25519` / AES-256-OCB)** or envelope-encrypt files using **AES-256-GCM** wrapped by an Azure Managed HSM key before egress.

### Task 5: Verification & Automated Compliance Tests

```powershell
# Verification 1 (On WS2025 SHIR Host): Confirm X25519MLKEM768 is active and prioritized #1
Get-TlsEccCurve
# Expected first line: X25519MLKEM768

# Verification 2 (On WS2025 SHIR Host): Test live TLS 1.3 handshake to an endpoint (verify negotiated group via curl/OpenSSL 3.5 or packet capture)
Test-NetConnection -ComputerName "adf-enterprise-prod-01.eastus2.datafactory.azure.net" -Port 443
```

```bash
# Verification 3: Confirm ADF CMK active, Public Access disabled, and zero Non-Compliant Linked Services
az datafactory factory show \
  --resource-group "$RG_NAME" \
  --factory-name "$ADF_NAME" \
  --query "{Name:name, PublicAccess:publicNetworkAccess, CMK:encryption}" -o json

# Re-run the jq Linked Service scanner from Section 3.2 — MUST return 0 rows!
# Verification 4: Confirm Diagnostic Settings ship logs to WORM Archive + Log Analytics
az monitor diagnostic-settings list \
  --resource "/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.DataFactory/factories/${ADF_NAME}" \
  -o table
```

---

## 7. Database User & Application Team FAQ

**Q1: Why do we have to upgrade our Self-Hosted Integration Runtime (SHIR) servers to Windows Server 2025?**  
Windows Server 2016 and 2019 do not support TLS 1.3 at all (`NON-COMPLIANT`), and Windows Server 2022 only supports classical TLS 1.3. **Windows Server 2025** is the first Windows Server release with **SymCrypt/Schannel hybrid `X25519MLKEM768`**, letting your SHIR fleet immediately negotiate quantum-resistant TLS 1.3 with PQC-capable targets and future Azure QSP 2029 endpoints without another OS migration.

**Q2: Will enabling `X25519MLKEM768` on Windows Server 2025 SHIR break our older on-premises SQL Server or Oracle databases?**  
No—TLS negotiation is backward-compatible as long as you keep TLS 1.2 enabled alongside TLS 1.3 during the transition window. The SHIR client offers `X25519MLKEM768` in TLS 1.3; classical TLS 1.3 servers pick `X25519`, and legacy TLS 1.2 servers negotiate TLS 1.2. The only risk is legacy deep-packet inspection firewalls dropping larger ~1.5 KB hybrid `ClientHello` packets, which is why we test in Wave 0 Canary first.

**Q3: Can we keep using SAS tokens or Storage Account keys in ADF Linked Services?**  
**No.** Static Shared Keys and SAS tokens with > 24h TTL violate `PQC-I1`. Switch all Azure Storage, Synapse, SQL, and Key Vault Linked Services to **System-Assigned or User-Assigned Managed Identity**, which automatically uses short-lived Entra ID OAuth tokens.

**Q4: Why did my SQL Copy Activity start failing after we turned off `TrustServerCertificate=true`?**  
Because your target database is presenting an untrusted internal CA certificate or a certificate whose Subject Alternative Name (SAN) does not match the hostname in the Linked Service. Install your enterprise Root/Intermediate CA certificate into the SHIR Windows `LocalMachine\Root` certificate store and use the database's exact FQDN (never an IP address).

**Q5: Does switching from default Azure IR to Managed VNet IR slow down my pipelines?**  
Managed VNet IR adds ~1–2 minutes of cold-start provisioning time on Copy Activities unless you configure a warm Time-to-Live (TTL) on Data Flows or reuse active clusters. Data transfer throughput once running is identical—and all traffic stays off the public internet via Managed Private Endpoints.

**Q6: What about our Azure-SSIS Integration Runtime packages?**  
Azure-SSIS IR requires specific SSIS-level remediation (upgrading `ProtectionLevel`, ODBC 18+/OLE DB 19+ connection managers, SSISDB TDE CMK, and `.ispac` code signing). Follow **[SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)** alongside this document.

**Q7: Our external vendor insists on dropping RSA-2048 PGP-encrypted CSVs via SFTP. What do we do?**  
Log a documented `TRANSITIONAL` exception for Tier-1/2 (Tier-0 requires formal CISO sign-off), immediately eliminate `skipHostKeyValidation=true`, shorten staging retention to < 24 hours, and initiate a vendor migration to either cloud-native Entra B2B/Delta Sharing over TLS 1.3 or an OpenSSH 10.0 PQC + RFC 9580 PQC OpenPGP gateway.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)
- [SOP: Microsoft Fabric & Azure Synapse Analytics](fabric-synapse.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](storage.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Databricks & Unity Catalog](../enterprise/databricks-uc.md)
