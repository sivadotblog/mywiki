---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) for Microsoft Fabric & Azure Synapse Analytics"
description: "As of December 2026, Microsoft's Quantum Safe Program (QSP) targets full Azure and Microsoft 365 portfolio PQC transition by 2029 (accelerated from 2033). Underneath Azure, Microsoft's SymCrypt library implements."
tags: [pqc, security, cryptography, sop, azure, microsoft-fabric, azure-synapse, onelake, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) for Microsoft Fabric & Azure Synapse Analytics

> **SOP ID:** `SOP-PQC-AZ-FABRIC-SYNAPSE-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Platform Scope:** Microsoft Fabric (OneLake, Fabric Data Warehouse, Lakehouse, Spark, SQL Analytics Endpoint, Power BI Direct Lake / Semantic Models, OneLake Shortcuts) and Azure Synapse Analytics (Workspaces, Dedicated SQL Pools, Serverless SQL Pools, Apache Spark Pools, Synapse Pipelines).  
> **Target Audience:** Analytics Platform Engineers, Data Platform Architects, Fabric/Synapse Capacity Admins, Security Engineers, and BI/App Owners.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

### 1.1 Microsoft Quantum Safe Program (QSP 2029) & Current Reality

As of **December 2026**, Microsoft's **Quantum Safe Program (QSP)** targets full Azure and Microsoft 365 portfolio PQC transition by **2029** (accelerated from 2033). Underneath Azure, Microsoft's **SymCrypt** library implements NIST FIPS 203 (`ML-KEM`) and FIPS 204 (`ML-DSA`), and Windows Server 2025 Schannel supports hybrid `X25519MLKEM768` for TLS 1.3. However, Fabric and Synapse PaaS/SaaS data-plane endpoints have specific 2026 boundaries that platform teams must track honestly:

1. **TLS 1.3 & TDS 8.0 Support (No Native PaaS ML-KEM GA Yet):**
   - **Microsoft Fabric & OneLake:** Enforces a **minimum of TLS 1.2** on inbound and outbound HTTPS/REST/DFS endpoints (`onelake.dfs.fabric.microsoft.com`, `api.fabric.microsoft.com`) and automatically negotiates **TLS 1.3** when clients support it. Fabric Data Warehouse and Lakehouse SQL Analytics Endpoints support **TDS 8.0 (`Encrypt=strict`)** over TLS 1.3 with ODBC Driver 18+, JDBC 12.6+, and `Microsoft.Data.SqlClient` 5.1+. However, Fabric does **not** yet expose a tenant-level toggle to reject TLS 1.2 or mandate hybrid `X25519MLKEM768` on its SaaS front door. Transit is therefore **`TRANSITIONAL`** today and requires **Private Link / Managed Private Endpoints** plus client-side `Encrypt=strict` and TLS 1.3-capable drivers.
   - **Azure Synapse Analytics:** Serverless SQL pools, Dedicated SQL pools, and Workspace dev endpoints enforce **TLS 1.2 minimum** (`minimalTlsVersion` configurable up to `1.2`; modern gateways negotiate TLS 1.3 where the TDS/HTTPS client supports it). Native hybrid `ML-KEM` on Synapse SQL/Spark endpoints is pending QSP 2029 rollout.
2. **Data at Rest (AES-256 Quantum-Resilient, RSA-HSM CMK Bridge):**
   - Both OneLake (Fabric) and Synapse underlying ADLS Gen2 / Dedicated SQL storage encrypt all data blocks with **AES-256**, which is already **`COMPLIANT`** under `PQC-R1`.
   - **Customer-Managed Keys (CMK):** Fabric supports **workspace-level CMK** (covering Lakehouses, Warehouses, Notebooks, Spark, SQL Analytics Endpoints, and Eventhouses) using **Azure Key Vault or Managed HSM**. Synapse supports **Workspace Double Encryption (CMK + Microsoft-managed infrastructure key)** and **Dedicated SQL Pool TDE CMK**.
   - **Critical 2026 CMK Caveat:** Neither Fabric CMK nor Synapse CMK accepts symmetric `oct-HSM` or `ML-KEM` keys yet; both require **RSA / RSA-HSM** (2048, 3072, or 4096 bits) in Key Vault / Managed HSM to wrap internal DEKs. Using **RSA-HSM 3072/4096 inside Azure Managed HSM (FIPS 140-3 Level 3)** with versionless key URIs (auto-rotation) satisfies **`TRANSITIONAL`** under `PQC-K1`/`PQC-K2` until Microsoft ships `ML-KEM` KEK wrapping under QSP 2029.
3. **OneLake Shortcuts & Cross-Cloud Egress Risk:**
   - OneLake Shortcuts allow zero-copy virtualized reads from **ADLS Gen2, Amazon S3, Google Cloud Storage (GCS), and Dataverse**. Every cross-cloud shortcut creates an outbound TLS data path subject to Harvest Now, Decrypt Later (HNDL) if routed over public internet without TLS 1.3/PQC-capable endpoints or private connectivity (AWS/GCP interconnects, Azure ExpressRoute, or Managed Private Endpoints).

### 1.2 Shared Responsibility Matrix

| Cryptographic Layer | Microsoft Owns (SaaS / PaaS) | Customer Platform Team Owns |
| :--- | :--- | :--- |
| **Storage Media Encryption (AES-256)** | Underlying OneLake/ADLS Gen2 block encryption, Dedicated SQL TDE AES-256 engine, Synapse infrastructure encryption layer | Enabling Fabric Workspace CMK, Synapse Workspace Double Encryption, Dedicated SQL TDE CMK, and ADLS Gen2 infrastructure encryption on linked storage |
| **Key Management (KEK / HSM)** | Key Vault / Managed HSM hardware FIPS 140-3 compliance, internal DEK generation, QSP 2029 `ML-KEM` CMK roadmap | Provisioning Managed HSM `RSA-HSM` 3072/4096 keys, configuring versionless URIs, automated rotation ($\le$ 90/365 days), purge protection, and revocation DR tests |
| **Inbound Transit (SQL / REST / OneLake)** | SaaS/PaaS gateway TLS 1.2/1.3 termination, Microsoft backbone encryption between Azure regions, QSP 2029 gateway `ML-KEM` upgrade | Disabling public network access (`publicNetworkAccess=Disabled`), deploying Private Link / Managed VNet, upgrading all BI/ETL/app drivers to ODBC 18+ / JDBC 12.6+ / TDS 8.0 `Encrypt=strict` |
| **East-West & Cross-Cloud Shortcuts** | Internal Fabric compute-to-OneLake encrypted fabric; Synapse Managed VNet isolation | Configuring Managed Private Endpoints, Synapse Data Exfiltration Protection (DEP), Fabric Outbound Access Protection, and auditing S3/GCS shortcut endpoints |
| **Identity & Access Control** | Entra ID OIDC/JWT signing (on QSP 2029 `ML-DSA` roadmap) | Disabling Synapse SQL local auth (`azureADOnlyAuthentication=true`), eliminating static Service Principal secrets/SAS tokens in favor of Managed Identities & Workload Identity Federation |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC) | TRANSITIONAL (Approved 2026 Bridge) | NON-COMPLIANT (Remediate per Mosca Tier) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | TLS 1.3 mandatory with hybrid `X25519MLKEM768` on Fabric/Synapse endpoints (pending QSP 2029 GA) or Azure Front Door PQC proxy for custom APIs. | Minimum TLS 1.2 enforced on service (platform ceiling), **TLS 1.3 negotiated** by upgraded clients, TDS 8.0 (`Encrypt=strict`) on SQL endpoints, routed strictly over Private Link / Managed VNet. | TLS 1.0/1.1 permitted, public internet exposure without Private Link on Tier-0/1, `Encrypt=false` or `Encrypt=optional`, or clients downgrading to TLS 1.2. |
| **PQC-T2** | **Certificate Validation** | Full chain & hostname verification (`Encrypt=strict`, `TrustServerCertificate=false`) enforced on all SQL, Spark, and OneLake clients. | Same as Compliant (no transitional waiver). | `TrustServerCertificate=true`, `sslVerify=false` in Python/Spark notebooks, or bypassed CA validation in Power BI / Gateway configs. |
| **PQC-T3** | **Client Drivers & SDKs** | PQC-capable drivers (ODBC 18.4+ on WS2025 SymCrypt / OpenSSL 3.5+, JDBC on JDK 24+, Python `azure-storage-file-datalake` on OpenSSL 3.5+). | ODBC 18+, OLE DB 19+, `Microsoft.Data.SqlClient` 5.1+, JDBC 12.6+ on JDK 21+, Power BI Desktop & On-Premises Data Gateway (latest 2026 release) negotiating TLS 1.3. | ODBC 17 or older, SQLNCLI, JTDS, legacy `pyodbc` on OpenSSL 1.1.1, EOL On-Premises Data Gateways, or Spark 3.2/older runtimes. |
| **PQC-T4** | **East-West & Shortcuts** | Hybrid PQC TLS 1.3 across all Spark executors, Managed Private Endpoints, and cross-cloud OneLake Shortcuts. | Synapse Managed VNet + Data Exfiltration Protection (DEP) enabled; Fabric Outbound Access Protection + Managed Private Endpoints; internal Spark RPC AES-256 encryption enabled. | Synapse workspace without Managed VNet; Fabric workspaces with unrestricted public outbound shortcuts to unverified external endpoints. |
| **PQC-T5** | **External B2B Feeds** | Direct cloud-to-cloud Delta Sharing / OneLake Sharing over hybrid PQC TLS 1.3; SFTP on OpenSSH 9.9+ `mlkem768x25519-sha256`. | Delta Sharing / OneLake external data sharing over TLS 1.3 with short-lived Entra B2B tokens and Private Link ingress. | Plaintext/RSA-2048 PGP drops into Synapse/OneLake landing zones; FTPS on TLS 1.2; unencrypted external tables (`OPENROWSET` over public HTTP). |
| **PQC-R1** | **Storage & TDE Cipher** | **AES-256** on OneLake, ADLS Gen2 (with Infrastructure Encryption), Synapse Dedicated SQL TDE, and Spark spill disks. | None — AES-256 is mandatory today. | Synapse Dedicated SQL Pool with **TDE disabled**, or unencrypted staging storage. |
| **PQC-R2** | **Hashing & Integrity** | SHA-384 / SHA-512 in T-SQL (`HASHBYTES('SHA2_512', ...)`) and Spark (`sha2(col, 512)`); Entra ID auth (no MD5/SQL password hashes). | SHA-256 (`SHA2_256`) where downstream BI/dedup keys require 256-bit digest compatibility. | `HASHBYTES('MD5', ...)` or `SHA1` used for PII pseudonymization, surrogate keys on sensitive fields, or integrity checks. |
| **PQC-R3** | **Backups & Snapshots** | AES-256 snapshots/restore points wrapped by CMK/symmetric KMS + Immutable WORM retention on archive storage. | Synapse Dedicated SQL geo-backups & restore points encrypted via TDE CMK (RSA-HSM 3072/4096) + Fabric OneLake soft-delete & immutable archive exports. | Unencrypted `.bacpac` / Parquet dumps exported to non-WORM storage or wrapped with static RSA-2048 keys. |
| **PQC-R4** | **Column / App Encryption** | AES-256-GCM column encryption / Fabric Lakehouse/Warehouse sensitivity-labeled CLE with symmetric or `ML-KEM` KEK for Tier-0 secrets. | Dynamic Data Masking + Row/Column-Level Security (RLS/CLS) + Purview MIP labels + AES-256 CLE with RSA-3072+ HSM KEK where required. | Plaintext Tier-0 secrets (SSNs, PANs, clinical IDs) stored without CLE where mandated, or custom T-SQL/UDF `ENCRYPTBYCERT` with RSA-1024/2048. |
| **PQC-K1** | **KEK Wrapping (CMK)** | `ML-KEM` or symmetric AES-256 `oct-HSM` CMK wrapping once GA under QSP 2029. | **RSA-HSM 3072 or 4096** inside Azure Managed HSM (or Key Vault Premium HSM) configured on Fabric Workspaces & Synapse Workspaces/SQL Pools with versionless URI. | Platform-managed keys only on Tier-0 regulated workspaces where CMK is mandated, software-only RSA-2048 keys, or pinned key versions blocking rotation. |
| **PQC-K2** | **KMS / HSM Readiness** | FIPS 140-3 Level 3 Azure Managed HSM with `ML-KEM`/`ML-DSA` firmware GA. | Azure Managed HSM (FIPS 140-3 Level 3) or Key Vault Premium (HSM-backed) with soft-delete + purge protection enabled and tracked QSP 2029 roadmap. | Key Vault Standard (software-backed keys) for Tier-0 CMK, or Key Vault without purge protection. |
| **PQC-K3** | **Automated Key Rotation** | Automated rotation ($\le$ 90 days Tier-0, $\le$ 365 days Tier-1) via Key Vault auto-rotation policy + versionless CMK URI; quarterly DR restore tested. | Annual rotation with documented runbook and tested key revocation/restore drill. | Never-rotated CMK keys, hardcoded key version GUIDs in Synapse/Fabric CMK config, or untested key-loss recovery. |
| **PQC-K4** | **BYOK Key Import** | BYOK import via `ML-KEM` / AES-KWP / Managed HSM offline ceremony. | BYOK import via RSA-4096 HSM key-exchange key (KEK) into Managed HSM with environment isolation (Prod vs. Non-Prod vaults). | Shared CMK across Prod and Dev/Test; key material imported over TLS 1.2 or RSA-2048 wrapper. |
| **PQC-I1** | **Platform Auth** | Entra ID Managed Identities, Workload Identity Federation, and Entra-only SQL authentication (`azureADOnlyAuthentication=true`). | Short-lived Entra ID OAuth tokens (1-hour TTL) signed by Entra IdP on QSP 2029 roadmap. | SQL local admin accounts enabled in Synapse, long-lived Service Principal client secrets (> 90 days), or ADLS Gen2 Shared Keys/SAS tokens in Spark notebooks. |
| **PQC-I2** | **PKI & Certificates** | Automated `ML-DSA` / hybrid certs for custom APIs & On-Premises Data Gateways. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 internal CA certs for gateways & private endpoints. | Manual multi-year static certs on On-Premises Data Gateways or custom self-signed certs in Spark truststores. |
| **PQC-I3** | **Pipeline & Artifact Signing** | Spark JARs, Python wheels (`.whl`), Fabric Environments, and dbt/CI bundles signed with `ML-DSA` / Sigstore. | Signed with ECDSA P-384 / RSA-3072 via CI/CD (Azure DevOps / GitHub Actions) with verified wheel/JAR allowlist. | Unsigned third-party JARs/PyPI packages pulled directly from public internet into Tier-0 Spark pools. |
| **PQC-I4** | **Audit Logs** | Purview / Fabric Activity Logs & Synapse Diagnostic Logs exported to Immutable WORM ADLS Gen2 / Sentinel with SHA-384/512 digest. | Diagnostic logs shipped to Log Analytics + Immutable WORM Blob archive with SHA-256/384 integrity. | Diagnostic logging disabled, or logs stored in mutable containers with < 1-year retention on regulated workspaces. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All Spark/T-SQL crypto settings, Key Vault URIs, and TLS configs externalized; automated CBOM in CI/CD. | Externalized Key Vault references (`mssparkutils.credentials.getSecret` / `notebookutils`); quarterly CBOM scan. | Hard-coded SAS tokens, RSA keys, cipher lists, or custom crypto UDFs inside Fabric/Synapse notebooks or stored procedures. |
| **PQC-A2** | **Schema & Buffer Sizing** | Columns storing X.509 certs, public keys, JWTs, or signatures sized `VARBINARY(MAX)` / `VARCHAR(MAX)` ($\ge$ 16 KB) in Warehouses & Delta tables. | Audited and ticketed for expansion before `ML-DSA` cert/token rollout. | Fixed `VARCHAR(1024)` / `VARBINARY(2048)` columns in audit/identity tables that truncate larger PQC JWTs or `ML-DSA` cert chains. |
| **PQC-A3** | **Vendor Governance** | Microsoft QSP 2029 milestones and third-party BI connector (Tableau, Qlik, dbt, Informatica) PQC roadmaps tracked quarterly. | Key BI/ETL connector vendors queried for ODBC 18 / OpenSSL 3.5 / ML-KEM timelines. | Onboarding third-party BI tools or JDBC connectors with no TLS 1.3 or PQC upgrade commitment. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Azure Resource Graph (KQL) — Fleet-Wide Synapse & Fabric Capacity Inventory

Run in Azure CLI (`az graph query`) to inventory every Synapse Workspace, Dedicated SQL Pool, and Fabric Capacity across all subscriptions:

```bash
# 1. Audit all Azure Synapse Workspaces for CMK, Managed VNet, DEP, Public Access, and Entra-only Auth
az graph query -q "
Resources
| where type =~ 'microsoft.synapse/workspaces'
| extend cmkStatus = tostring(properties.encryption.cmk.status),
         cmkKeyUrl = tostring(properties.encryption.cmk.key.keyVaultUrl),
         doubleEncryption = tobool(properties.encryption.doubleEncryptionEnabled),
         managedVnet = tostring(properties.managedVirtualNetwork),
         depEnabled = tobool(properties.managedVirtualNetworkSettings.preventDataExfiltration),
         publicAccess = tostring(properties.publicNetworkAccess),
         entraOnly = tobool(properties.azureADOnlyAuthentication),
         minTls = tostring(properties.minimalTlsVersion)
| project subscriptionId, resourceGroup, name, location,
          minTls, publicAccess, managedVnet, depEnabled,
          doubleEncryption, cmkStatus, cmkKeyUrl, entraOnly
| order by cmkStatus asc, publicAccess desc
" --first 1000 -o table

# 2. Audit all Synapse Dedicated SQL Pools for Transparent Data Encryption (TDE)
az graph query -q "
Resources
| where type =~ 'microsoft.synapse/workspaces/sqlpools'
| project subscriptionId, resourceGroup, workspace=split(id, '/')[8], poolName=name, sku=sku.name, status=properties.status
" --first 1000 -o table

# 3. Inventory all Microsoft Fabric Capacities across subscriptions
az graph query -q "
Resources
| where type =~ 'microsoft.fabric/capacities'
| project subscriptionId, resourceGroup, name, location, sku=sku.name, state=properties.state
" --first 1000 -o table
```

### 3.2 Azure CLI & Fabric REST API Inspection

```bash
# Inspect Synapse Workspace TDE, CMK, and Entra-only auth per workspace
WS_NAME="<synapse-workspace-name>"
RG_NAME="<resource-group>"

az synapse workspace show --name "$WS_NAME" --resource-group "$RG_NAME" \
  --query "{Name:name, DoubleEncryption:encryption.doubleEncryptionEnabled, CMK:encryption.cmk, ManagedVNet:managedVirtualNetwork, DEP:managedVirtualNetworkSettings.preventDataExfiltration, PublicAccess:publicNetworkAccess}" -o json

# Check Dedicated SQL Pool TDE status
for POOL in $(az synapse sql pool list --workspace-name "$WS_NAME" --resource-group "$RG_NAME" --query "[].name" -o tsv); do
  echo "=== Dedicated SQL Pool: $POOL ==="
  az synapse sql pool tde show --workspace-name "$WS_NAME" --resource-group "$RG_NAME" --name "$POOL" -o json
done

# Check Synapse Entra-only authentication status
az synapse workspace show --name "$WS_NAME" --resource-group "$RG_NAME" \
  --query "azureADOnlyAuthentication" -o tsv

# Query Microsoft Fabric REST API for Workspaces & Workspace Encryption (CMK) status
FABRIC_TOKEN=$(az account get-access-token --resource "https://api.fabric.microsoft.com" --query accessToken -o tsv)

# List all Fabric Workspaces
curl -s -H "Authorization: Bearer $FABRIC_TOKEN" \
  "https://api.fabric.microsoft.com/v1/workspaces" | jq '.value[] | {id, displayName, capacityId}'

# Inspect Workspace-level CMK Encryption & OneLake Shortcuts for a specific Workspace ID
WS_ID="<fabric-workspace-guid>"
curl -s -H "Authorization: Bearer $FABRIC_TOKEN" \
  "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}" | jq '.'

# List Lakehouse OneLake Shortcuts to detect cross-cloud (S3/GCS/ADLS) egress paths
ITEM_ID="<lakehouse-item-guid>"
curl -s -H "Authorization: Bearer $FABRIC_TOKEN" \
  "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/items/${ITEM_ID}/shortcuts" \
  | jq '.value[] | {name, path, targetType: (.target | keys[0]), target: .target}'
```

### 3.3 SQL & Notebook Cryptographic Discovery Queries

Run against Synapse Dedicated SQL Pools and Fabric Data Warehouses to locate legacy hashes, SQL local logins, weak TLS client drivers, and undersized key/certificate columns (`PQC-A2`):

```sql
-- 1. Check active client connections, protocol/encryption state, and legacy drivers (Synapse Dedicated SQL / Fabric DW)
SELECT
    s.session_id,
    s.login_name,
    s.program_name,
    s.client_interface_name,
    c.encrypt_option,
    c.auth_scheme,
    c.client_net_address
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON s.session_id = c.session_id
WHERE s.is_user_process = 1;

-- 2. Find SQL-authenticated users (Non-Compliant under PQC-I1 where Entra ID is mandated)
SELECT name, type_desc, authentication_type_desc, create_date
FROM sys.database_principals
WHERE type = 'S' AND authentication_type_desc = 'DATABASE'
  AND name NOT IN ('dbo', 'guest', 'INFORMATION_SCHEMA', 'sys');

-- 3. Detect legacy MD5/SHA1 HASHBYTES or asymmetric key calls in views/stored procedures
SELECT
    OBJECT_SCHEMA_NAME(object_id) AS schema_name,
    OBJECT_NAME(object_id) AS object_name,
    type_desc
FROM sys.sql_modules m
JOIN sys.objects o ON m.object_id = o.object_id
WHERE m.definition LIKE '%MD5%'
   OR m.definition LIKE '%SHA1%'
   OR m.definition LIKE '%ENCRYPTBYCERT%'
   OR m.definition LIKE '%ENCRYPTBYASYMKEY%';

-- 4. Identify small columns storing certificates, public keys, tokens, or signatures (PQC-A2 < 16 KB)
SELECT
    TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE (COLUMN_NAME LIKE '%cert%' OR COLUMN_NAME LIKE '%pubkey%'
    OR COLUMN_NAME LIKE '%public_key%' OR COLUMN_NAME LIKE '%signature%'
    OR COLUMN_NAME LIKE '%token%' OR COLUMN_NAME LIKE '%jwt%')
  AND CHARACTER_MAXIMUM_LENGTH BETWEEN 1 AND 16384;
```

### 3.4 CBOM Checklist for Fabric & Synapse

Record every item below into the enterprise Cryptographic Bill of Materials (CBOM):
- [ ] All Fabric Capacities (SKU, region) and Workspaces mapped to Mosca Tiers (`Tier 0/1/2`).
- [ ] Workspace CMK status, backing Key Vault / Managed HSM URI, key type (`RSA-HSM`), key size (`2048` vs `3072/4096`), and auto-rotation policy.
- [ ] All OneLake Shortcuts (target cloud: ADLS Gen2 / S3 / GCS / Dataverse, authentication type, network path).
- [ ] All Synapse Workspaces (Managed VNet, DEP, Double Encryption, TDE CMK, Entra-only auth, Private Endpoints).
- [ ] Every downstream client connecting to SQL endpoints / OneLake: Power BI Gateways (versions & host OS), ODBC/JDBC/OLE DB driver versions, dbt adapters, Python/Spark SDK versions, and third-party BI tools.
- [ ] Any stored procedures, Spark notebooks, or pipelines using `MD5`/`SHA1`, hardcoded SAS tokens, or `TrustServerCertificate=true`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovery Finding | Control Violated | Risk / Mosca Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| Synapse Workspace created **without** Managed VNet or Double Encryption | `PQC-T4`, `PQC-R1`, `PQC-K1` | **Critical (Tier 0)** — both settings are immutable after creation! | Provision a new compliant Synapse Workspace (or migrate workload to Microsoft Fabric Workspace with CMK + Managed Private Endpoints) and cut over. |
| Fabric Workspace lacks CMK on Tier-0/1 data | `PQC-K1`, `PQC-K2` | **High** — relies solely on platform-managed keys | Enable Fabric Workspace CMK backed by Azure Managed HSM `RSA-HSM` 3072/4096 with versionless URI. |
| CMK uses Key Vault Standard `RSA-2048` or pinned key version | `PQC-K1`, `PQC-K2`, `PQC-K3` | **High** — software-backed & below 3072-bit transitional floor | Migrate key to Azure Managed HSM (`RSA-HSM` 3072/4096), enable auto-rotation ($\le$ 90d Tier-0), and strip key version GUID from CMK URI. |
| Public Network Access enabled (`Enabled`) on Synapse / Fabric Tenant | `PQC-T1`, `PQC-T4` | **Critical (HNDL)** — classical TLS 1.2/1.3 exposed to internet capture | Disable public network access; enforce Azure Private Link + Fabric Tenant/Workspace Private Links + Managed Private Endpoints. |
| Clients using ODBC 17-, SQLNCLI, JDBC < 12.6, or `TrustServerCertificate=true` | `PQC-T2`, `PQC-T3` | **High** — cannot enforce TDS 8.0 / TLS 1.3 strict validation | Upgrade drivers to ODBC 18.4+ / JDBC 12.6+ (JDK 21+) / `Microsoft.Data.SqlClient` 5.1+; set `Encrypt=strict;TrustServerCertificate=no`. |
| OneLake Shortcuts pointing to public S3/GCS or ADLS Gen2 with SAS keys | `PQC-T4`, `PQC-I1` | **High (HNDL & Auth)** — cross-cloud unpinned traffic or static secrets | Replace SAS auth with Managed Identity / OIDC federation; enable Fabric Outbound Access Protection + Managed Private Endpoints (or private interconnect for S3/GCS). |
| Synapse SQL local admin / SQL logins enabled | `PQC-I1` | **High** — password auth outside federated IdP | Migrate all users/apps to Entra ID Managed Identities/Groups and enable `azureADOnlyAuthentication=true`. |
| Notebooks/SQL using `MD5`/`SHA1` or `VARCHAR(<16384)` cert/token columns | `PQC-R2`, `PQC-A2` | **Medium** — weak digest / future PQC cert truncation | Migrate hashes to `SHA2_512`/`SHA2_384`; widen cert/key/JWT columns to `VARCHAR(MAX)`/`VARBINARY(MAX)`. |

### 4.2 Blast Radius & Operational Risk Analysis

1. **Immutable Synapse Creation Properties:** Enabling **Managed Virtual Network** and **Workspace Double Encryption** on Azure Synapse requires workspace recreation. Do **not** attempt in-place toggles; plan a greenfield workspace or direct migration to Microsoft Fabric for Tier-0 workloads.
2. **Fabric Workspace CMK Activation Behavior:** Enabling CMK on a populated Fabric workspace triggers background re-encryption of workspace metadata and DEK re-wrapping. Revoking the Managed HSM key blocks all Lakehouse/Warehouse/Notebook access within **~60 minutes** — accidental RBAC deletion on the Managed HSM causes a total workspace outage! Always deploy a dedicated, purge-protected Managed HSM with break-glass locks.
3. **TDS 8.0 (`Encrypt=strict`) & Firewall Inspection:** TDS 8.0 wraps the entire connection in TLS *before* the TDS pre-login packet. Legacy network firewalls or deep-packet inspection (DPI) proxies expecting cleartext TDS pre-login headers will drop TDS 8.0 sessions. Whitelist/bypass TLS inspection for Private Endpoint SQL traffic and verify MTU ($\ge$ 1500) to avoid future hybrid ML-KEM ClientHello fragmentation.
4. **Power BI & On-Premises Data Gateway Breakage:** Switching Fabric/Synapse to Private Link + `Encrypt=strict` will break older On-Premises Data Gateways (pre-2025) and desktop BI users outside the VNet/VPN. Always upgrade gateways to Windows Server 2025 + latest Gateway release before enforcing Private Link.
5. **Compensating Controls (Approved 2026 Bridge):** Because Fabric and Synapse PaaS gateways do not yet negotiate native `X25519MLKEM768` as of December 2026, **`TRANSITIONAL`** approval strictly requires: (a) **Private Link / Managed Private Endpoints** with `publicNetworkAccess=Disabled`, (b) **TLS 1.3-capable clients with `Encrypt=strict`**, (c) **Azure Managed HSM `RSA-HSM` 3072/4096 CMK**, and (d) **Azure Front Door (with hybrid `X25519MLKEM768` TLS 1.3)** fronting any custom external REST/GraphQL APIs sitting in front of Fabric/Synapse.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Target Window | Key Activities & Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary (Dev/Test)** | Non-prod Fabric Workspaces, Dev Synapse Workspace, Canary On-Premises Data Gateway | Q1 2027 (Weeks 1–3) | Deploy Managed HSM `RSA-HSM-4096`, enable Fabric Workspace CMK, enforce Private Link + `Encrypt=strict` on ODBC 18 / JDBC 12.6, test CMK revocation/restore drill. **Exit Gate:** 100% pipeline & Power BI refresh green for 5 business days. |
| **Wave 1: Tier 2 (Standard)** | Sandboxes, clickstreams, ephemeral analytics workspaces | Q1–Q2 2027 | Upgrade Spark runtimes, eliminate SQL local auth & SAS tokens, enforce Azure Policy audit mode across subscriptions. |
| **Wave 2: Tier 1 (High)** | ERP/CRM analytics, enterprise BI semantic models, HR Lakehouses | Q2 2027 | Upgrade all On-Premises Data Gateways to WS2025 + latest build; enable Workspace CMK, Managed Private Endpoints, and Outbound Access Protection; migrate non-compliant Synapse workspaces. |
| **Wave 3: Tier 0 (Critical)** | PII/PHI Lakehouses, financial ledger Data Warehouses, regulated Synapse Dedicated SQL Pools | Q2–Q3 2027 (Baseline) / Q4 2027 (Full Bridge) | Zero public ingress (`publicNetworkAccess=Disabled`), Managed HSM `RSA-HSM-4096` CMK with 90-day auto-rotation, DEP + Outbound Access Protection enforced, WORM audit archive locked. Track Microsoft QSP 2029 `ML-KEM` flip. |

### 5.2 Maintenance Windows & Rollback Procedure

- **Maintenance Windows:**
  - Driver upgrades, Entra ID migration, and Fabric CMK enablement: **Zero-downtime** (perform during low-load windows to avoid Spark/SQL pool contention during background re-wrapping).
  - Disabling `publicNetworkAccess` and enforcing Private Link / `azureADOnlyAuthentication`: **2-hour weekend maintenance window** with BI & ETL teams on standby.
  - Synapse greenfield workspace migration (for Double Encryption / Managed VNet): **4–8 hour cutover window** with pre-seeded ADLS Gen2 / OneLake replication.
- **Rollback Triggers & Steps:**
  1. *Trigger:* > 1% pipeline/BI connection failure rate after enforcing Private Link or Entra-only auth, or unexpected firewall drops on TDS 8.0.
  2. *Network Rollback:* Temporarily set `--public-network-access Enabled` on Synapse (with IP firewall restricted strictly to corporate egress CIDRs) or re-enable fallback gateway routing while misconfigured DNS private zones (`privatelink.sql.azuresynapse.net`, `privatelink.analysis.windows.net`) are corrected.
  3. *Driver Rollback:* Revert connection string from `Encrypt=strict` to `Encrypt=mandatory;TrustServerCertificate=no` (never `TrustServerCertificate=true`) for broken legacy clients while patching the client runtime.
  4. *CMK Rollback Warning:* Do **not** disable or delete the Managed HSM key to "roll back" CMK; doing so locks the workspace. To revert Fabric CMK cleanly, use the Fabric Admin Portal / REST API `disable` encryption flow only after verifying all workspace data is decrypted back to Microsoft-managed keys.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision FIPS 140-3 Managed HSM Key (`RSA-HSM` 4096) with Auto-Rotation

```bash
HSM_NAME="mhsm-analytics-prod-01"
KEY_NAME="cmk-fabric-synapse-tier0"

# Create FIPS 140-3 Level 3 RSA-HSM 4096 key with wrap/unwrap ops only
az keyvault key create \
  --hsm-name "$HSM_NAME" \
  --name "$KEY_NAME" \
  --kty RSA-HSM \
  --size 4096 \
  --ops wrapKey unwrapKey

# Apply 90-day automated rotation policy (Tier-0 requirement per PQC-K3)
cat << 'EOF' > rotation-policy.json
{
  "lifetimeActions": [
    { "trigger": { "timeAfterCreate": "P75D" }, "action": { "type": "Rotate" } },
    { "trigger": { "timeBeforeExpiry": "P15D" }, "action": { "type": "Notify" } }
  ],
  "attributes": { "expiryTime": "P90D" }
}
EOF

az keyvault key rotation-policy update \
  --hsm-name "$HSM_NAME" \
  --name "$KEY_NAME" \
  --value rotation-policy.json
```

### Task 2: Enable Microsoft Fabric Workspace CMK (Versionless URI) & Private Connectivity

```bash
# 1. Grant the Microsoft Fabric Enterprise App / Workspace Identity "Managed HSM Crypto Service Encryption User"
# Retrieve versionless Key URI (NO version GUID at the end so auto-rotation works!)
VERSIONLESS_KEY_URI="https://${HSM_NAME}.managedhsm.azure.net/keys/${KEY_NAME}"

# 2. Enable CMK on the Fabric Workspace via Fabric REST API
FABRIC_TOKEN=$(az account get-access-token --resource "https://api.fabric.microsoft.com" --query accessToken -o tsv)
WS_ID="<fabric-workspace-guid>"

curl -i -X POST \
  -H "Authorization: Bearer $FABRIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"encryptionDetails\": {
      \"customerManagedKeyDetails\": {
        \"keyUri\": \"${VERSIONLESS_KEY_URI}\"
      }
    }
  }" \
  "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/assignEncryption"
```

*In the Microsoft Fabric Admin Portal (Tenant Settings):*
- Enable **Azure Private Link** and **Block Public Internet Access** for Tier-0/1 tenants (or Workspace-level Private Links).
- Enable **Workspace Outbound Access Protection** on Tier-0 workspaces and provision **Managed Private Endpoints** to every backing ADLS Gen2, Key Vault, and Azure SQL target.

### Task 3: Harden Azure Synapse Workspace (CMK Double Encryption, Managed VNet, Entra-Only, Zero Public Access)

```bash
RG_NAME="rg-synapse-prod"
WS_NAME="syn-analytics-prod-01"
ADLS_ACCOUNT="stsynapseprod01"
LOCATION="eastus2"
UAMI_ID="/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-synapse-prod"

# For greenfield / migrated Tier-0 Synapse Workspace (Managed VNet + DEP + Double Encryption CMK):
az synapse workspace create \
  --name "$WS_NAME" \
  --resource-group "$RG_NAME" \
  --location "$LOCATION" \
  --storage-account "$ADLS_ACCOUNT" \
  --file-system "synapse-fs" \
  --sql-admin-login-user "sqladmin-breakglass" \
  --sql-admin-login-password "<high-entropy-vault-secret>" \
  --enable-managed-vnet true \
  --prevent-data-exfiltration true \
  --key-name "$KEY_NAME" \
  --key-identifier "https://${HSM_NAME}.managedhsm.azure.net/keys/${KEY_NAME}" \
  --uami-id-in-encryption "$UAMI_ID"

# Activate Workspace CMK after granting UAMI "Managed HSM Crypto Service Encryption User"
az synapse workspace activate \
  --workspace-name "$WS_NAME" \
  --resource-group "$RG_NAME" \
  --name "$KEY_NAME" \
  --key-identifier "https://${HSM_NAME}.managedhsm.azure.net/keys/${KEY_NAME}"

# Enforce Entra ID-only authentication and disable public network access
az synapse workspace update \
  --name "$WS_NAME" \
  --resource-group "$RG_NAME" \
  --public-network-access Disabled

az rest --method PUT \
  --uri "https://management.azure.com/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.Synapse/workspaces/${WS_NAME}/azureADOnlyAuthentications/default?api-version=2021-06-01" \
  --body '{"properties":{"azureADOnlyAuthentication":true}}'

# Enforce TDE on every Dedicated SQL Pool
az synapse sql pool tde set \
  --workspace-name "$WS_NAME" \
  --resource-group "$RG_NAME" \
  --name "sqldw_core" \
  --status Enabled
```

### Task 4: Upgrade Client Connection Strings to TDS 8.0 (`Encrypt=strict`) & Spark TLS/Crypto

**ODBC Driver 18+ (Python `pyodbc` / ETL / BI):**
```text
Driver={ODBC Driver 18 for SQL Server};Server=tcp:<workspace>.datawarehouse.fabric.microsoft.com,1433;Database=<warehouse>;Authentication=ActiveDirectoryMsi;Encrypt=strict;TrustServerCertificate=no;HostNameInCertificate=*.datawarehouse.fabric.microsoft.com;
```

**JDBC 12.6+ (JDK 21+):**
```text
jdbc:sqlserver://<workspace>.datawarehouse.fabric.microsoft.com:1433;database=<warehouse>;authentication=ActiveDirectoryManagedIdentity;encrypt=strict;trustServerCertificate=false;
```

**Fabric / Synapse Spark Environment Properties (East-West RPC AES-256 + TLS 1.3):**
```properties
spark.network.crypto.enabled=true
spark.network.crypto.keyLength=256
spark.network.crypto.cipher=AES/CTR/NoPadding
spark.io.encryption.enabled=true
spark.io.encryption.keySizeBits=256
```

### Task 5: Azure Policy Guardrails & Post-Change Verification

```bash
# Assign built-in Azure Policy to deny Synapse Workspaces without CMK / Private Endpoints / Entra-only Auth
az policy assignment create \
  --name "deny-synapse-no-cmk" \
  --scope "/subscriptions/<sub-id>" \
  --policy "/providers/Microsoft.Authorization/policyDefinitions/3a003702-13d2-4679-941b-937e58c443f0" \
  --enforcement-mode Default

# Verification 1: Confirm TLS 1.3 negotiation to Fabric OneLake & Synapse endpoints from a VNet host
openssl s_client -connect onelake.dfs.fabric.microsoft.com:443 -tls1_3 -brief </dev/null
openssl s_client -connect "${WS_NAME}.sql.azuresynapse.net:1433" -tls1_3 -brief </dev/null

# Verification 2: Confirm Synapse Workspace CMK is Active, Double Encryption = true, PublicAccess = Disabled
az synapse workspace show --name "$WS_NAME" --resource-group "$RG_NAME" \
  --query "{CMKStatus:encryption.cmk.status, DoubleEnc:encryption.doubleEncryptionEnabled, PublicAccess:publicNetworkAccess, ManagedVNet:managedVirtualNetwork, DEP:managedVirtualNetworkSettings.preventDataExfiltration}" -o table

# Verification 3: Confirm Fabric Workspace CMK status via REST API
curl -s -H "Authorization: Bearer $FABRIC_TOKEN" \
  "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}" | jq '.encryptionDetails'

# Verification 4: Confirm zero unencrypted or legacy-driver sessions in SQL DMV
# Run SQL query from Section 3.3 #1 and confirm encrypt_option = 'TRUE' and auth_scheme = 'AAD' / 'TOKEN' on 100% of rows.
```

---

## 7. Database User & Application Team FAQ

**Q1: Do we need to rewrite our petabytes of Delta Parquet tables in OneLake or Synapse?**  
**No.** OneLake and ADLS Gen2 already encrypt all data at rest using **AES-256**, which is quantum-resilient under NIST and CNSA 2.0 (`PQC-R1`). Enabling Fabric Workspace CMK or rotating the Managed HSM KEK only re-wraps encryption keys via envelope encryption—zero data rewrite is required.

**Q2: Will enabling TDS 8.0 (`Encrypt=strict`) break Power BI, Excel, or dbt?**  
Only if your client runs an outdated driver. Power BI Desktop (2025/2026 builds), On-Premises Data Gateway (latest build), `dbt-fabric` / `dbt-synapse` (using ODBC Driver 18+), and `Microsoft.Data.SqlClient` 5.1+ all support `Encrypt=strict`. Legacy ODBC 17 or SQLNCLI drivers **will fail** and must be upgraded during Wave 0–2.

**Q3: Why is Fabric/Synapse marked `TRANSITIONAL` instead of `COMPLIANT` today?**  
Because as of December 2026, Microsoft's Fabric and Synapse PaaS gateways do not yet enforce TLS 1.3-only rejection or negotiate native hybrid `X25519MLKEM768`, and CMK still uses RSA-HSM wrapping instead of `ML-KEM`. Pairing Managed HSM `RSA-HSM-4096`, Private Link, and upgraded TDS 8.0 / TLS 1.3 clients gives you an approved, audit-ready `TRANSITIONAL` posture until Microsoft QSP 2029 GA flips the backend.

**Q4: What happens to our OneLake Shortcuts pointing to AWS S3 or Google Cloud Storage?**  
They continue working, but **all Tier-0/1 cross-cloud shortcuts must be audited**. Shortcuts over public internet using static AWS access keys are `NON-COMPLIANT`. Migrate to short-lived federated credentials, enable Fabric Outbound Access Protection, and route cross-cloud transfers over private interconnects or TLS 1.3-enforced endpoints.

**Q5: Can we still use SQL username/password accounts in Synapse Dedicated SQL Pools?**  
**No.** `PQC-I1` prohibits static SQL passwords where Entra ID is supported. Migrate ETL service accounts to **Managed Identities** and interactive analysts to **Entra ID Security Groups** before `azureADOnlyAuthentication=true` is enforced.

**Q6: Does `Encrypt=strict` or Workspace CMK add noticeable query latency?**  
No measurable analytical impact. TLS 1.3 actually *reduces* handshake latency (1-RTT vs. 2-RTT in TLS 1.2). Envelope CMK key unwrapping is cached in memory by the Fabric/Synapse engine, adding sub-millisecond overhead only on cache miss or pool cold start.

**Q7: What happens if someone accidentally disables or deletes the Managed HSM CMK?**  
Fabric and Synapse poll Key Vault/Managed HSM periodically; revoking key access renders the entire workspace inaccessible within **~60 minutes**. Never delete or disable a production CMK without an approved change ticket—always enable **Soft-Delete + Purge Protection** and Azure Resource Locks (`CanNotDelete`) on the Managed HSM.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](storage.md)
- [SOP: Azure Data Factory (ADF & SHIR)](data-factory.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Azure Data Explorer (Kusto) & Azure Event Hubs](data-explorer-eventhubs.md)
- [SOP: Databricks & Unity Catalog](../enterprise/databricks-uc.md)
- [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)
