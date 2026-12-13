---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) for Azure Storage (Blob Storage & ADLS Gen2)"
description: "Azure Storage (Blob & ADLS Gen2) is the physical persistence layer beneath virtually every Azure data lake, backup archive, Databricks Unity Catalog external location, and Synapse/Fabric staging area. Under."
tags: [pqc, security, cryptography, sop, azure, azure-storage, adls-gen2, blob-storage, worm, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) for Azure Storage (Blob Storage & ADLS Gen2)

> **SOP ID:** `SOP-PQC-AZ-STORAGE-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Platform Scope:** Azure Blob Storage, Azure Data Lake Storage Gen2 (ADLS Gen2 / Hierarchical Namespace), Immutable WORM Blob Storage, Azure Blob SFTP, AzCopy, Azure Storage SDKs, and Hadoop/Spark ABFS (`abfss://`) Connectors (Databricks, Fabric, Synapse, AKS Spark).  
> **Target Audience:** Cloud Storage Engineers, Lakehouse/Data Platform Engineers, Security Architects, DevOps/SRE Teams, and Application Developers.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

### 1.1 Exact Dec 2026 Azure Storage Reality (Honesty Check!)

Azure Storage (Blob & ADLS Gen2) is the physical persistence layer beneath virtually every Azure data lake, backup archive, Databricks Unity Catalog external location, and Synapse/Fabric staging area. Under **Microsoft's Quantum Safe Program (QSP 2029)**, several critical cryptographic realities govern how storage accounts are scored in December 2026:

1. **Data at Rest is Already Quantum-Resilient (`AES-256`) — Plus Double Encryption:**
   - Every Azure Storage account encrypts all blobs, ADLS Gen2 files, and snapshots at rest using **256-bit AES** (FIPS 140-2/3 validated), satisfying `PQC-R1` (`COMPLIANT`) without rewriting a single byte of data.
   - **Infrastructure Encryption (Double Encryption):** Adds a second, independent AES-256 encryption layer at the storage hardware/infrastructure level (using a separate Microsoft-managed key) underneath service-level encryption (CMK or PMK). **CRITICAL CAVEAT:** `--require-infrastructure-encryption` is **immutable after account creation**—it can **only** be enabled when creating a new storage account!
2. **TLS 1.3 vs. `minimumTlsVersion` Platform Ceiling (`TRANSITIONAL`):**
   - **Critical Azure Truth (Dec 2026):** Although Azure Storage front-ends automatically **negotiate TLS 1.3** whenever a client offers it, the ARM `minimumTlsVersion` property **ONLY accepts up to `TLS1_2` today** (`az storage account update --min-tls-version TLS1_3` is rejected by the Azure Storage Resource Provider!).
   - Furthermore, native hybrid PQC key exchange (`X25519MLKEM768`) on direct `*.blob.core.windows.net` / `*.dfs.core.windows.net` endpoints is still rolling out under **QSP 2029**.
   - Therefore, direct Azure Storage transit is formally **`TRANSITIONAL`** today. To qualify for approved `TRANSITIONAL` status, Tier-0/1 accounts **must** combine: (a) `minimumTlsVersion=TLS1_2` + `supportsHttpsTrafficOnly=true`, (b) **Private Endpoints** (`publicNetworkAccess=Disabled`), (c) **TLS 1.3-capable clients/SDKs/AzCopy/Spark runtimes**, and (d) for public/external HTTPS distribution, **Azure Front Door** enforcing TLS 1.3 + hybrid **`X25519MLKEM768`** over a Private Link origin!
3. **Customer-Managed Keys (CMK) & Managed HSM Caveat (`TRANSITIONAL`):**
   - Azure Storage supports CMK via **Azure Key Vault** or **Azure Managed HSM** (FIPS 140-3 Level 3) with automatic key rotation (using a versionless key URI).
   - However, Azure Storage CMK requires **`RSA` / `RSA-HSM` (2048, 3072, or 4096 bits)** — it does **not** yet accept symmetric `oct-HSM` or `ML-KEM` keys. Enforcing **Managed HSM `RSA-HSM` 3072/4096** with automatic rotation + **Infrastructure Double Encryption** is the approved **`TRANSITIONAL`** bridge under `PQC-K1`/`PQC-K2`.
4. **Azure Blob SFTP Cryptographic Limitations:**
   - Azure Blob SFTP supports RSA (`rsa-sha2-256`, `rsa-sha2-512`, $\ge$ 2048-bit) and ECDSA (`ecdsa-sha2-nistp256/384/521`) authentication keys (note: **`ssh-ed25519` is NOT supported** at runtime!).
   - More importantly for PQC, Azure Blob SFTP does **not** yet negotiate OpenSSH 9.9+/10.0+ hybrid PQC key exchange (`mlkem768x25519-sha256`). Consequently, Azure Blob SFTP is **`TRANSITIONAL` at best** (never `COMPLIANT` for Tier-0 long-lived B2B feeds over public internet). Restrict Blob SFTP to Private Link/IP-allowlisted short-lived staging or migrate B2B drops to Entra ID HTTPS / OpenSSH 10.0 PQC bastion.

### 1.2 Shared Responsibility Matrix

| Cryptographic Layer | Microsoft Owns (Azure Storage PaaS) | Customer Platform Team Owns |
| :--- | :--- | :--- |
| **At-Rest AES-256 & Infrastructure Encryption** | Service-level AES-256 encryption, optional hardware/infrastructure-level AES-256 second layer, FIPS 140-3 Managed HSM hardware | Provisioning Tier-0/1 accounts with `--require-infrastructure-encryption`, configuring CMK (`RSA-HSM` 3072/4096) with auto-rotation, and configuring Immutable WORM retention |
| **Transport Encryption (HTTPS / DFS / SFTP)** | Storage gateway TLS 1.2/1.3 negotiation, Microsoft global backbone encryption, QSP 2029 `ML-KEM` & `TLS1_3` minimum enforcement roadmap | Setting `supportsHttpsTrafficOnly=true`, `minimumTlsVersion=TLS1_2`, disabling `publicNetworkAccess`, deploying Private Endpoints, upgrading AzCopy/SDKs/Spark connectors to TLS 1.3, and fronting external HTTPS with Azure Front Door PQC |
| **Authentication & Authorization** | Entra ID RBAC token validation, User Delegation SAS issuance | Setting `allowSharedKeyAccess=false` (killing Account Keys & Account/Service SAS), enforcing `--sas-exp` $\le$ 24h (`Block`) where SAS temporarily remains, disabling anonymous blob access |
| **Client-Side Encryption (CSE v2)** | Azure Storage SDK Client-Side Encryption v2 library (AES-256-GCM) | Enabling CSE v2 / application-layer envelope encryption for Tier-0 multi-decade files requiring zero-trust cloud provider separation |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC) | TRANSITIONAL (Approved 2026 Bridge) | NON-COMPLIANT (Remediate per Mosca Tier) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | Direct TLS 1.3 mandatory + hybrid `X25519MLKEM768` (once Azure Storage QSP 2029 GA lands) OR external HTTPS fronted by **Azure Front Door hybrid `X25519MLKEM768` + Private Link origin**. | `supportsHttpsTrafficOnly=true`, `minimumTlsVersion=TLS1_2` (current platform max), **clients verified negotiating TLS 1.3**, `publicNetworkAccess=Disabled` + **Private Endpoints** (`blob`/`dfs`), and QSP roadmap tracked. | `supportsHttpsTrafficOnly=false` (HTTP allowed), `minimumTlsVersion=TLS1_0` or `TLS1_1`, public internet access on Tier-0/1 without Front Door PQC, or clients pinning TLS 1.2. |
| **PQC-T2** | **Certificate Validation** | Strict TLS certificate & hostname verification on all AzCopy, SDK, Spark ABFS, and CLI clients. | Same as Compliant (no transitional exception). | `AZCOPY_DISABLE_SYMLINK_CHECK` abuse, Python `connection_verify=False`, Java `TrustAll` SSL managers, or `curl -k` in ingestion scripts. |
| **PQC-T3** | **Client Drivers, SDKs & AzCopy** | AzCopy v10.28+ (Go 1.24+ native `X25519MLKEM768` TLS 1.3!), Azure SDKs (.NET 8/9, Python `azure-storage-blob` 12.24+ on OpenSSL 3.5+, Java SDK on JDK 24+), Hadoop ABFS on JDK 21+/24+. | Current-gen AzCopy v10.25+, Azure SDKs on .NET 8 / JDK 21 / Python 3.12+ (OpenSSL 3.0+), Databricks Runtime 15.4+ LTS / Fabric Spark negotiating TLS 1.3. | AzCopy v8 or old v10 (< 10.20), EOL `wasbs://` (WASB driver deprecated in favor of `abfss://`), OpenSSL 1.1.1 / JDK 8/11 Spark workers. |
| **PQC-T4** | **East-West & Cross-Region Replication** | Azure GRS/GZRS/Object Replication over encrypted Microsoft backbone + Private Endpoints for all compute-to-ADLS Gen2 traffic. | Private Endpoints (`blob` + `dfs`) across Databricks/Synapse/Fabric/AKS VNets with zero public ingress (`defaultAction=Deny`). | Storage accounts with `publicNetworkAccess=Enabled` and `defaultAction=Allow` serving Tier-0/1 data lakes. |
| **PQC-T5** | **Azure Blob SFTP & External Drops** | External feeds via Entra ID B2B HTTPS / Delta Sharing over hybrid PQC TLS 1.3, or OpenSSH 9.9+/10.0+ (`mlkem768x25519-sha256`) bastion writing via Private Endpoint. | Azure Blob SFTP restricted to Private Endpoint / strict IP allowlist using `ecdsa-sha2-nistp384` / `rsa-sha2-512` keys (short-lived landing zone < 24h) with migration plan. | Publicly exposed Azure Blob SFTP on Tier-0, password-authenticated SFTP local users, or RSA-2048 PGP archives dumped without PQC migration plan. |
| **PQC-R1** | **Storage Symmetric Cipher** | **AES-256** service encryption + **Infrastructure Encryption (`requireInfrastructureEncryption=true`)** (double AES-256) on all Tier-0/1 accounts. | Single-layer AES-256 on legacy existing Tier-1/2 accounts queued for migration to double-encrypted accounts. | Any unencrypted off-platform staging or legacy client-side encryption v1 (AES-256-CBC without authenticated GCM tag — migrate to **CSE v2 AES-256-GCM**!). |
| **PQC-R2** | **Hashing & Integrity** | SHA-384 / SHA-512 integrity manifests for regulated archives; SHA-256/CRC64 for blob transport checks. | Azure native transactional CRC64 / SHA-256 for upload verification. | Relying on legacy `Content-MD5` as a cryptographic tamper-resistance control for regulated records. |
| **PQC-R3** | **Backups, Snapshots & WORM** | **Immutable Blob Storage (WORM)** locked time-based retention (`immutabilityPolicy.state=Locked`) + AES-256 double encryption + Soft Delete + GZRS/RA-GZRS. | Container-level locked WORM immutability + CMK (`RSA-HSM-4096`) + blob versioning & point-in-time restore. | Mutable backup/archive containers without WORM lock, or backups lacking versioning/soft-delete protection. |
| **PQC-R4** | **Client-Side Encryption (CSE)** | Azure Storage **Client-Side Encryption v2 (AES-256-GCM)** wrapping content encryption keys via Managed HSM symmetric `oct-HSM` or `ML-KEM` for Tier-0 crown jewels. | CSE v2 (AES-256-GCM) with Managed HSM `RSA-HSM-4096` KEK where zero-trust storage encryption is required. | **CSE v1 (deprecated AES-256-CBC)** — vulnerable to padding/malleability attacks; must migrate to CSE v2! |
| **PQC-K1** | **KEK Wrapping (CMK)** | `ML-KEM` or symmetric `oct-HSM` CMK wrapping once GA under QSP 2029. | **Azure Managed HSM `RSA-HSM` 3072/4096** (or Key Vault Premium HSM) configured on Storage Account with versionless key URI (`keyVersion` omitted). | Microsoft-managed keys only on Tier-0 regulated accounts where CMK is required, software-only `RSA-2048` keys, or pinned key version GUIDs. |
| **PQC-K2** | **KMS / HSM Readiness** | FIPS 140-3 Level 3 Azure Managed HSM with `ML-KEM`/`ML-DSA` GA. | Azure Managed HSM / Key Vault Premium (HSM-backed) with Soft-Delete + Purge Protection enabled. | Key Vault Standard (software keys) for Tier-0 CMK, or Key Vault without purge protection. |
| **PQC-K3** | **Automated Key Rotation** | Automated CMK rotation ($\le$ 90d Tier-0, $\le$ 365d Tier-1) via Key Vault rotation policy + versionless Storage CMK URI (auto-detected within 24h). | Annual CMK rotation with documented test of key version update & read verification. | Hardcoded CMK key version preventing rotation, or never-rotated Account Shared Keys (where shared keys are not yet disabled). |
| **PQC-K4** | **BYOK Key Import** | BYOK key import via `ML-KEM` / AES-KWP / offline Managed HSM ceremony. | RSA-4096 HSM KEK import with Prod/Non-Prod vault isolation. | Shared CMK across Prod and Non-Prod storage accounts. |
| **PQC-I1** | **Storage Authentication** | **`allowSharedKeyAccess=false`** + **`allowBlobPublicAccess=false`** — 100% **Microsoft Entra ID RBAC** (Managed Identities / Workload Identity) + optional **User Delegation SAS** ($\le$ 1h TTL). | Entra ID RBAC primary + temporary `sasPolicy` (`sasExpirationPeriod <= 00.24:00:00`, `expirationAction=Block`) while retiring remaining legacy SAS consumers. | `allowSharedKeyAccess=true` with static Account Keys in apps/configs, **Account/Service SAS tokens with > 24h TTL** (e.g., 1-year SAS), or anonymous public blob access enabled! |
| **PQC-I2** | **PKI & Custom Domains** | Custom domain HTTPS fronted by Azure Front Door with automated managed certs (on QSP 2029 `ML-DSA` track). | Automated Key Vault-managed $\le$ 90-day ECDSA P-384 / RSA-3072 certs on Front Door / App Gateway. | Static multi-year custom domain certificates or direct HTTP custom domains on Blob Storage. |
| **PQC-I3** | **Artifact & Pipeline Signing** | Data lake deployment scripts, Terraform/Bicep modules, and AzCopy binaries verified via SHA-512 / `ML-DSA` signatures. | Signed CI/CD IaC artifacts (ECDSA P-384 / RSA-3072) + Azure Policy enforcement. | Unverified third-party storage scripts or unapproved binary downloads. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | Storage Diagnostic Logs (`StorageRead`, `StorageWrite`, `StorageDelete`) exported to separate **Immutable WORM** audit storage account + Microsoft Sentinel with SHA-384/512 digest. | Diagnostic logs enabled on `blob`/`dfs` endpoints shipped to Log Analytics + Immutable WORM container. | Storage diagnostic logging disabled (cannot prove TLS version or SAS usage during audit!). |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All storage endpoints, auth modes (`DefaultAzureCredential`), and TLS policies driven by IaC/policy; automated CBOM via Azure Resource Graph. | Quarterly Azure Resource Graph CBOM export + Azure Policy audit mode. | Hardcoded Storage Account Keys, SAS URLs, or `wasbs://` configs embedded in Spark/Python/Java repos. |
| **PQC-A2** | **Metadata & Schema Sizing** | Blob index tags, custom metadata headers, and Parquet/Delta catalog tables storing certs/keys verified for PQC sizing ($\ge$ 16 KB — note: Blob metadata total cap is **8 KB** per blob, so **do NOT store PQC cert chains or SLH-DSA signatures in HTTP blob metadata headers**; store them inside the blob payload or companion JSON!). | Audited applications writing signatures/certs into blob metadata headers. | Applications writing X.509 cert chains or PQC signatures into Azure Blob `x-ms-meta-*` headers (which fail with HTTP 400 once > 8 KB!). |
| **PQC-A3** | **Vendor Governance** | Track Microsoft QSP 2029 for Azure Storage `minimumTlsVersion=TLS1_3`, hybrid `ML-KEM`, and `ML-KEM` CMK; track Databricks/Snowflake/Spark connector upgrades. | Vendor roadmap logged in quarterly PQC steering review. | Adopting backup appliances or legacy ETL tools that require Shared Keys or TLS 1.2-only access. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Azure Resource Graph (KQL) — Complete Storage Fleet Cryptographic Audit

Run this single KQL query across all Azure subscriptions to uncover every storage account's TLS ceiling, HTTPS enforcement, Double Encryption, CMK status, Shared Key exposure, SAS policy, SFTP state, and Public Network exposure:

```bash
az graph query -q "
Resources
| where type =~ 'microsoft.storage/storageaccounts'
| extend minTls = tostring(properties.minimumTlsVersion),
         httpsOnly = tobool(properties.supportsHttpsTrafficOnly),
         infraEnc = tobool(properties.encryption.requireInfrastructureEncryption),
         keySource = tostring(properties.encryption.keySource),
         keyVaultUri = tostring(properties.encryption.keyvaultproperties.keyvaulturi),
         keyVersion = tostring(properties.encryption.keyvaultproperties.keyversion),
         sharedKeyAllowed = coalesce(tobool(properties.allowSharedKeyAccess), true),
         publicBlobAllowed = coalesce(tobool(properties.allowBlobPublicAccess), true),
         publicNetAccess = tostring(properties.publicNetworkAccess),
         defaultNetAction = tostring(properties.networkAcls.defaultAction),
         sftpEnabled = coalesce(tobool(properties.isSftpEnabled), false),
         hnsEnabled = coalesce(tobool(properties.isHnsEnabled), false),
         sasExpPeriod = tostring(properties.sasPolicy.sasExpirationPeriod),
         sasAction = tostring(properties.sasPolicy.expirationAction)
| extend pqcStatus = case(
    httpsOnly == false or minTls in ('TLS1_0', 'TLS1_1', '') or publicBlobAllowed == true, 'NON-COMPLIANT (Critical)',
    sharedKeyAllowed == true or publicNetAccess != 'Disabled', 'NON-COMPLIANT (Auth/Net)',
    infraEnc == false or keySource != 'Microsoft.Keyvault', 'GAP (At-Rest/CMK)',
    'TRANSITIONAL-READY'
  )
| project subscriptionId, resourceGroup, name, kind, hnsEnabled,
          pqcStatus, minTls, httpsOnly, infraEnc, keySource, keyVersion,
          sharedKeyAllowed, sasExpPeriod, sasAction, sftpEnabled,
          publicNetAccess, defaultNetAction
| order by pqcStatus asc, name asc
" --first 1000 -o table
```

### 3.2 Log Analytics (KQL) — Discover Legacy TLS 1.0/1.1/1.2 Clients, Shared Keys & Long-Lived SAS Tokens

Before flipping `allowSharedKeyAccess=false` or `minimumTlsVersion=TLS1_2`, query `StorageBlobLogs` over the past 30 days to identify **every exact client IP, User-Agent (SDK/AzCopy/Spark driver), TLS version, and Auth Type**:

```kql
// 1. Identify all clients still using TLS 1.0, TLS 1.1, or TLS 1.2 (vs TLS 1.3)
StorageBlobLogs
| where TimeGenerated > ago(30d)
| summarize RequestCount = count(), LastSeen = max(TimeGenerated)
    by AccountName, TlsVersion, AuthenticationType, UserAgentHeader, CallerIpAddress
| order by TlsVersion asc, RequestCount desc

// 2. Find every workload still authenticating with AccountKey or SAS (blocking allowSharedKeyAccess=false)
StorageBlobLogs
| where TimeGenerated > ago(30d)
| where AuthenticationType in ("AccountKey", "SAS")
| summarize RequestCount = count(), SampleUri = any(Uri)
    by AccountName, AuthenticationType, UserAgentHeader, CallerIpAddress
| order by RequestCount desc
```

### 3.3 Azure CLI — Inspect Immutable WORM Policies, SFTP Local Users & CMK Key Sizes

```bash
ST_NAME="<storage-account-name>"
RG_NAME="<resource-group>"

# 1. Inspect Storage Account encryption, SAS policy, and network posture
az storage account show --name "$ST_NAME" --resource-group "$RG_NAME" \
  --query "{MinTLS:minimumTlsVersion, HttpsOnly:enableHttpsTrafficOnly, InfraEnc:encryption.requireInfrastructureEncryption, KeySource:encryption.keySource, KeyProps:encryption.keyVaultProperties, SharedKey:allowSharedKeyAccess, SasPolicy:sasPolicy, Sftp:isSftpEnabled, PublicNet:publicNetworkAccess}" -o json

# 2. Audit Immutable WORM policies across all containers
for CONTAINER in $(az storage container list --account-name "$ST_NAME" --auth-mode login --query "[].name" -o tsv); do
  POLICY=$(az storage container immutability-policy show --account-name "$ST_NAME" --container-name "$CONTAINER" -o json 2>/dev/null || echo '{"state":"None"}')
  echo "$CONTAINER => $(echo "$POLICY" | jq -c '{state, immutabilityPeriodSinceCreationInDays}')"
done

# 3. Audit SFTP Local Users (check if password auth is enabled — Non-Compliant!)
az storage account local-user list --account-name "$ST_NAME" --resource-group "$RG_NAME" \
  --query "[].{User:name, HasPassword:hasSharedKey, HasSshPassword:hasSshPassword, HasSshKey:hasSshKey}" -o table

# 4. Check AzCopy version on jumpboxes/ETL servers (require >= 10.28 for Go 1.24 ML-KEM TLS 1.3)
azcopy --version
```

### 3.4 CBOM Checklist for Azure Storage & ADLS Gen2

- [ ] Every storage account classified by Mosca Tier (`Tier 0/1/2`) and HNS status (ADLS Gen2 vs. Blob).
- [ ] `requireInfrastructureEncryption` (`true` vs. `false` — accounts with `false` on Tier-0/1 flagged for migration!).
- [ ] CMK Vault/Managed HSM URI, key type (`RSA-HSM`), key size (`3072/4096`), and versionless rotation status.
- [ ] 30-day `StorageBlobLogs` breakdown showing exact `% TLS 1.3` vs. `% TLS 1.2` vs. `% TLS 1.0/1.1` and every `AccountKey`/`SAS` caller.
- [ ] All Databricks Unity Catalog external locations, Fabric shortcuts, Synapse linked storage, and Spark clusters using `wasbs://` vs. `abfss://` and Shared Key vs. Entra ID / Managed Identity.
- [ ] Container WORM lock states and any SFTP local users or Client-Side Encryption v1 (`encryptiondata` metadata) blobs.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovery Finding | Control Violated | Risk / Mosca Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `minimumTlsVersion` is `TLS1_0`/`TLS1_1` or `supportsHttpsTrafficOnly=false` | `PQC-T1` | **Critical (Immediate)** | Immediately upgrade offending clients, then enforce `--min-tls-version TLS1_2 --https-only true`. |
| Tier-0/1 account has `requireInfrastructureEncryption=false` | `PQC-R1` | **High (Immutable property!)** | Provision a new storage account with `--require-infrastructure-encryption` + CMK + Private Endpoints, replicate data via Azure Object Replication or AzCopy v10.28+ (Entra ID), and cut over. |
| `allowSharedKeyAccess=true` or active `AccountKey`/long-lived `SAS` traffic | `PQC-I1` | **Critical** — static symmetric master keys & unrevocable SAS | Migrate apps/Spark/Databricks to Entra ID RBAC (Managed Identity / Access Connector); temporarily enforce `--sas-exp 00.24:00:00 --sas-expiration-action Block`; then set `--allow-shared-key-access false`. |
| Clients negotiating TLS 1.2 in `StorageBlobLogs` (old AzCopy, `wasbs://`, JDK 8/11, OpenSSL 1.1.1) | `PQC-T1`, `PQC-T3` | **High (HNDL)** | Upgrade to AzCopy v10.28+, migrate `wasbs://` to `abfss://` (Entra OAuth), upgrade Spark/SDK runtimes to JDK 21+/OpenSSL 3.5+/DBR 15.4+ LTS so clients negotiate **TLS 1.3**. |
| Storage CMK missing, software-only (`Key Vault Standard`), `RSA-2048`, or pinned version | `PQC-K1`, `PQC-K2`, `PQC-K3` | **High** | Migrate CMK to **Azure Managed HSM `RSA-HSM-4096`** with 90/365-day auto-rotation and versionless URI. |
| External HTTPS blob downloads over public internet | `PQC-T1` | **Critical (HNDL)** | Place **Azure Front Door Premium** (enforcing TLS 1.3 + hybrid `X25519MLKEM768`) in front of the storage account via **Private Link Origin**, and set storage `publicNetworkAccess=Disabled`. |
| Azure Blob SFTP enabled publicly or using password auth | `PQC-T5`, `PQC-I1` | **High (HNDL)** | Disable SSH passwords (`--has-ssh-password false`), move SFTP behind Private Endpoint, or replace with OpenSSH 10.0 PQC bastion / Entra B2B HTTPS. |
| Legacy Client-Side Encryption v1 (`AES-CBC`) blobs found | `PQC-R4` | **High** | Re-encrypt blobs with **Azure Storage CSE v2 (`AES-256-GCM`)** wrapped by Managed HSM key. |
| Backup/Archive containers lack locked WORM policy | `PQC-R3`, `PQC-I4` | **High** | Enable Container or Version-level Immutability Policy (`Unlocked` during test, then `Locked` irreversibly). |

### 4.2 Blast Radius & Connector Compatibility Warnings

1. **Disabling Shared Key Access (`allowSharedKeyAccess=false`) Breakage:**
   - Setting `allowSharedKeyAccess=false` **immediately invalidates** all Account Access Keys, Account SAS tokens, and Service SAS tokens! Legacy Azure Functions (`AzureWebJobsStorage` using connection strings instead of `__accountName` Managed Identity), older Databricks mounts (`dbutils.fs.mount` with SAS/account key instead of Unity Catalog Managed Identity Access Connector), and legacy AzCopy scripts **will break immediately**. Always audit 30 days of `StorageBlobLogs` and drain `AuthenticationType in ("AccountKey", "SAS")` to **zero** before flipping the flag.
2. **ADLS Gen2 + Spark / Databricks ABFS Connector Impact:**
   - Legacy `wasbs://` (Azure Storage Blob driver) uses account keys and older HTTP stacks—migrate 100% of Spark jobs to `abfss://` using OAuth/Managed Identity (`fs.azure.account.auth.type.<acct>.dfs.core.windows.net=OAuth`) on Databricks Runtime 15.4+ LTS / Fabric Spark / HDInsight on AKS (see [SOP: Databricks & Unity Catalog](../enterprise/databricks-uc.md)).
3. **Immutable WORM Lock Warning:**
   - Once an immutability policy is **Locked** (`az storage container immutability-policy lock`), **neither you nor Microsoft Support can shorten the retention period or delete the blobs/storage account until the timer expires**. Test with a 1-day `Unlocked` policy in Wave 0 before locking production compliance archives!
4. **Azure Front Door Hybrid PQC Fronting Pattern:**
   - For external data consumers downloading large Parquet/CSV/model artifacts over the internet, placing **Azure Front Door Premium** (configured with TLS 1.3 + hybrid `X25519MLKEM768` policy) with a **Private Link origin** to Blob Storage upgrades the external HNDL perimeter from `TRANSITIONAL` to **`COMPLIANT`** today—without waiting for direct Blob endpoint PQC GA!

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Target Window | Key Activities & Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary (Dev/Test)** | 2–3 Dev Blob & ADLS Gen2 accounts + Canary Databricks/Synapse/AzCopy clients | Q1 2027 (Weeks 1–2) | Provision new double-encrypted ADLS Gen2 account with Managed HSM `RSA-HSM-4096` CMK, `allowSharedKeyAccess=false`, Private Endpoints, and test `StorageBlobLogs` verifying 100% TLS 1.3 + OAuth. Test Front Door `X25519MLKEM768` fronting. |
| **Wave 1: Tier 2 (Standard)** | Sandbox, dev/test, ephemeral staging accounts | Q1–Q2 2027 | Enforce `httpsOnly=true`, `minTls=TLS1_2`, `allowBlobPublicAccess=false`; enable `StorageBlobLogs` across 100% of fleet; set SAS expiration policy to `Log` then `Block` ($\le$ 24h). |
| **Wave 2: Tier 1 (High)** | Enterprise analytics lakes, ERP/CRM landing zones, operational blob stores | Q2 2027 | Migrate all Spark/Databricks/ADF/Functions workloads off Shared Keys/SAS to Entra ID Managed Identity; flip `allowSharedKeyAccess=false`; deploy Private Endpoints; enable Managed HSM CMK. |
| **Wave 3: Tier 0 (Critical)** | PII/PHI/Financial ADLS Gen2 lakes, regulatory backup & audit archives | Q2–Q4 2027 | Migrate Tier-0 accounts lacking `requireInfrastructureEncryption` to new double-encrypted ADLS Gen2 accounts via Object Replication/AzCopy v10.28+; lock WORM policies; enforce `publicNetworkAccess=Disabled`; deploy Azure Front Door PQC for any external HTTPS feeds. |

### 5.2 Maintenance Windows & Rollback Procedure

- **Zero-Downtime Operations:** Enabling `StorageBlobLogs`, configuring Managed HSM CMK (key-wrap only, no blob rewrite), upgrading clients to AzCopy v10.28+ / Entra ID RBAC, and setting SAS policy to `Log` mode require **zero downtime**.
- **Cutover Windows:** Flipping `allowSharedKeyAccess=false` and `publicNetworkAccess=Disabled`: **1-hour low-traffic change window** after 14 consecutive days of zero `AccountKey`/`SAS` and zero public-IP requests in `StorageBlobLogs`.
- **Rollback Steps:**
  1. *Unexpected Legacy App Auth Failure:* Re-enable `--allow-shared-key-access true` immediately (< 30 sec ARM propagation) and set `--sas-expiration-action Log` while logging an emergency ticket to migrate the missed app to Entra ID Managed Identity.
  2. *Private Endpoint DNS Failure:* Verify Private DNS Zones (`privatelink.blob.core.windows.net`, `privatelink.dfs.core.windows.net`) are linked to caller VNets; if needed for emergency P1 recovery, temporarily restrict `networkAcls.defaultAction=Deny` with the specific corporate NAT IP allowlisted instead of opening unrestricted public access.
  3. *Double-Encryption Account Cutover:* Keep the source storage account in read-only mode for 14 days post-cutover so DNS/app config can be repointed back instantaneously if any consumer misses the new account name.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision a PQC-Ready Tier-0 ADLS Gen2 Account (Double Encryption + Managed HSM CMK + Zero Shared Keys)

```bash
RG_NAME="rg-datalake-prod"
ST_NAME="stadlsprodcore01"
LOCATION="eastus2"
HSM_NAME="mhsm-storage-prod-01"
KEY_NAME="cmk-adls-tier0-rsa4096"

# 1. Create FIPS 140-3 Managed HSM RSA-HSM 4096 key with 90-day auto-rotation
az keyvault key create \
  --hsm-name "$HSM_NAME" \
  --name "$KEY_NAME" \
  --kty RSA-HSM \
  --size 4096 \
  --ops wrapKey unwrapKey

# 2. Create ADLS Gen2 account with IMMUTABLE Infrastructure Double Encryption + Hardened Baselines
az storage account create \
  --name "$ST_NAME" \
  --resource-group "$RG_NAME" \
  --location "$LOCATION" \
  --sku Standard_GZRS \
  --kind StorageV2 \
  --hns true \
  --require-infrastructure-encryption \
  --https-only true \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false \
  --allow-shared-key-access false \
  --public-network-access Disabled \
  --default-action Deny \
  --assign-identity

# 3. Grant the Storage Account Managed Identity "Managed HSM Crypto Service Encryption User" on the key
ST_PRINCIPAL_ID=$(az storage account show --name "$ST_NAME" --resource-group "$RG_NAME" --query "identity.principalId" -o tsv)

az keyvault role assignment create \
  --hsm-name "$HSM_NAME" \
  --role "Managed HSM Crypto Service Encryption User" \
  --assignee "$ST_PRINCIPAL_ID" \
  --scope "/keys/${KEY_NAME}"

# 4. Bind Managed HSM CMK using a VERSIONLESS URI (omits --encryption-key-version for automatic rotation!)
az storage account update \
  --name "$ST_NAME" \
  --resource-group "$RG_NAME" \
  --encryption-key-source Microsoft.Keyvault \
  --encryption-key-vault "https://${HSM_NAME}.managedhsm.azure.net" \
  --encryption-key-name "$KEY_NAME" \
  --encryption-services blob file table queue
```

### Task 2: Harden Existing Accounts (Interim SAS Cap, Disable Shared Keys, Lock WORM Archive)

```bash
# 1. Interim Step (before allowSharedKeyAccess=false): Cap SAS TTL at 24h and Block violations
az storage account update \
  --name "$ST_NAME" \
  --resource-group "$RG_NAME" \
  --min-tls-version TLS1_2 \
  --https-only true \
  --allow-blob-public-access false \
  --sas-exp 00.24:00:00 \
  --sas-expiration-action Block

# 2. Final Step (once StorageBlobLogs confirms zero AccountKey/SAS calls): Kill Shared Key Access
az storage account update \
  --name "$ST_NAME" \
  --resource-group "$RG_NAME" \
  --allow-shared-key-access false

# 3. Configure Locked Immutable WORM Retention on Backup / Audit Container (e.g., 7 years = 2555 days)
CONTAINER="pqc-audit-worm"
az storage container create --account-name "$ST_NAME" --name "$CONTAINER" --auth-mode login

az storage container immutability-policy create \
  --account-name "$ST_NAME" \
  --container-name "$CONTAINER" \
  --period 2555

# Verify policy before irreversible lock, then lock:
ETAG=$(az storage container immutability-policy show \
  --account-name "$ST_NAME" \
  --container-name "$CONTAINER" \
  --query "etag" -o tsv)

az storage container immutability-policy lock \
  --account-name "$ST_NAME" \
  --container-name "$CONTAINER" \
  --if-match "$ETAG"
```

### Task 3: Deploy Private Endpoints (`blob` + `dfs`) & Azure Policy Guardrails

```bash
VNET_SUBNET_ID="/subscriptions/<sub-id>/resourceGroups/rg-net-prod/providers/Microsoft.Network/virtualNetworks/vnet-prod/subnets/snet-pe"
ST_ID=$(az storage account show --name "$ST_NAME" --resource-group "$RG_NAME" --query id -o tsv)

# Create Private Endpoints for both Blob and ADLS Gen2 (DFS) endpoints
for GROUP in blob dfs; do
  az network private-endpoint create \
    --name "pe-${ST_NAME}-${GROUP}" \
    --resource-group "$RG_NAME" \
    --subnet "$VNET_SUBNET_ID" \
    --private-connection-resource-id "$ST_ID" \
    --group-id "$GROUP" \
    --connection-name "conn-${ST_NAME}-${GROUP}"
done

# Assign Azure Policies to prevent drift (Deny HTTP, Deny < TLS 1.2, Deny Shared Key Access)
# Built-in Policy: Storage accounts should prevent shared key access (8c6a50c6-9ffd-4ae7-986f-5fa6111f9a54)
az policy assignment create \
  --name "deny-storage-shared-keys" \
  --scope "/subscriptions/<sub-id>" \
  --policy "/providers/Microsoft.Authorization/policyDefinitions/8c6a50c6-9ffd-4ae7-986f-5fa6111f9a54" \
  --enforcement-mode Default
```

### Task 4: Upgrade AzCopy, Python SDK (CSE v2), and Verification Tests

```bash
# 1. Verify TLS 1.3 handshake to ADLS Gen2 Private Endpoint from inside VNet
openssl s_client -connect "${ST_NAME}.dfs.core.windows.net:443" -tls1_3 -brief </dev/null
# Expected: Protocol version: TLSv1.3

# 2. Verify TLS 1.1 is rejected (should fail handshake!)
openssl s_client -connect "${ST_NAME}.dfs.core.windows.net:443" -tls1_1 </dev/null

# 3. Verify Shared Key access is blocked (must return HTTP 403 KeyBasedAuthenticationNotPermitted)
az storage container list --account-name "$ST_NAME" --account-key "dummykey==" 2>&1 | grep -i "KeyBasedAuthenticationNotPermitted"

# 4. Verify Entra ID RBAC + TLS 1.3 transfer with AzCopy v10.28+ (Go 1.24+ ML-KEM ready)
azcopy login --identity
azcopy copy "./canary-test.parquet" "https://${ST_NAME}.dfs.core.windows.net/landing/canary-test.parquet"

# 5. Re-run KQL StorageBlobLogs query (Section 3.2) after 24h:
#    Confirm TlsVersion == "TLS 1.3" and AuthenticationType == "OAuth" on 100% of production traffic!
```

---

## 7. Database User & Application Team FAQ

**Q1: Why didn't you set `minimumTlsVersion` to `TLS1_3` on our Azure Storage accounts?**  
Because as of December 2026, Azure Storage's management plane only accepts `TLS1_0`, `TLS1_1`, and `TLS1_2` as configurable minimums—setting `TLS1_3` fails in ARM/CLI. However, Azure Storage **automatically negotiates TLS 1.3** whenever clients support it. By setting `TLS1_2` minimum, upgrading all SDKs/AzCopy/Spark clients to TLS 1.3, and locking traffic behind Private Endpoints (or Azure Front Door hybrid `X25519MLKEM768`), we achieve approved `TRANSITIONAL` compliance today and are ready for instant enforcement once Microsoft enables `TLS1_3` minimum under QSP 2029.

**Q2: My script uses a Storage Account Connection String or 1-year SAS URL. Will it break?**  
**Yes.** Once `allowSharedKeyAccess=false` is enabled, Account Keys and Account/Service SAS tokens return HTTP `403 KeyBasedAuthenticationNotPermitted`. Switch your code to **`DefaultAzureCredential`** (Managed Identity / Entra ID RBAC with `Storage Blob Data Contributor` or `Reader`), or—if external short-lived links are strictly required—generate a **User Delegation SAS** (signed by Entra ID) with a TTL $\le$ 1 hour.

**Q3: Do we have to recreate our petabyte ADLS Gen2 data lake just to turn on Infrastructure Double Encryption?**  
For **Tier-0** regulated accounts, yes—`requireInfrastructureEncryption` cannot be enabled after account creation. Use **Azure Storage Object Replication** (asynchronous background sync) or **AzCopy v10.28+** over Private Endpoints to migrate smoothly during Wave 3 without application downtime. For **Tier-1/2** accounts already on AES-256, you may keep existing accounts as `TRANSITIONAL` until natural lifecycle refresh.

**Q4: We use Azure Blob SFTP for B2B partner file drops. Is it PQC-compliant?**  
Not yet for Tier-0. Azure Blob SFTP does not currently negotiate OpenSSH 9.9+/10.0+ hybrid `mlkem768x25519-sha256` (and does not support `ssh-ed25519` keys). For Tier-1/2 short-lived staging, lock Blob SFTP to Private Endpoint/IP allowlists with `ecdsa-sha2-nistp384` or `rsa-sha2-512` keys only (no passwords). For Tier-0 long-lived drops, migrate to Entra ID HTTPS, Delta Sharing, or an OpenSSH 10.0 PQC bastion.

**Q5: What happens to our Databricks / Spark jobs using `wasbs://`?**  
`wasbs://` is deprecated and typically paired with Account Keys. Migrate all paths to **`abfss://`** using Entra ID OAuth / Unity Catalog Managed Identity Access Connector on Databricks Runtime 15.4+ LTS (JDK 17/21+, TLS 1.3).

**Q6: Why does `PQC-A2` warn against storing certificates or signatures in Blob metadata?**  
Azure Blob Storage enforces a strict **8 KB total limit** across all `x-ms-meta-*` metadata headers on a blob. Post-quantum `ML-DSA` certificate chains (10–15 KB) or `SLH-DSA` signatures (up to 49 KB) will immediately fail with HTTP `400 MetadataTooLarge`. Store cryptographic metadata inside the blob payload or a sidecar `.sig.json` object instead.

**Q7: We use Azure Storage Client-Side Encryption (CSE) in our .NET/Python apps. Do we need to change anything?**  
Check your CSE version! **CSE v1** (AES-256-CBC) is deprecated and `NON-COMPLIANT`. Upgrade immediately to **CSE v2** (authenticated **AES-256-GCM**) wrapped by an Azure Managed HSM `RSA-HSM-4096` key (ready to rotate to `ML-KEM` / symmetric `oct-HSM` when supported).

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Microsoft Fabric & Azure Synapse Analytics](fabric-synapse.md)
- [SOP: Azure Data Factory (ADF & SHIR)](data-factory.md)
- [SOP: Azure Data Explorer (Kusto) & Azure Event Hubs](data-explorer-eventhubs.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Databricks & Unity Catalog](../enterprise/databricks-uc.md)
- [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)
