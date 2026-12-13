---
type: Runbook
title: "SOP: Azure Cosmos DB — Post-Quantum Cryptography (PQC) Migration"
description: "All Azure Cosmos DB APIs and deployment models: API for NoSQL (Core), API for MongoDB (RU & vCore), API for Apache Cassandra, API for Apache Gremlin, API for Table, and Azure Cosmos DB for PostgreSQL (Citus). *(Note."
tags: [pqc, security, cryptography, sop, azure, cosmos-db, nosql, mongodb-vcore, tls-1.3, key-vault, always-encrypted, entra-id]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Azure Cosmos DB — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-AZ-COSMOS-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Azure Cosmos DB APIs and deployment models: **API for NoSQL (Core)**, **API for MongoDB (RU & vCore)**, **API for Apache Cassandra**, **API for Apache Gremlin**, **API for Table**, and **Azure Cosmos DB for PostgreSQL (Citus)**. *(Note: Azure Cosmos DB for PostgreSQL is on a retirement path for new projects in favor of Azure Database for PostgreSQL Elastic Clusters; see [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md) for PostgreSQL engine parameters.)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Azure Cosmos DB is a globally distributed, multi-model database platform spanning Request-Unit (RU) serverless/provisioned accounts (`Microsoft.DocumentDB/databaseAccounts`), MongoDB vCore clusters (`Microsoft.DocumentDB/mongoClusters`), and Citus PostgreSQL clusters. All models encrypt data at rest with **AES-256** by default and expose HTTPS/wire-protocol TLS endpoints across Azure global regions.

### Shared Responsibility Matrix (PQC Scope)

| Layer | Cryptographic Mechanism | Microsoft (Azure) Owns | Customer (Data Platform Team) Owns |
| :--- | :--- | :--- | :--- |
| **Client-to-Server Transit** | TLS 1.3 / TLS 1.2 over Gateway (HTTPS 443) and Direct Mode (TCP 10250–20000), wire protocols (MongoDB, CQL, Bolt/Gremlin, PostgreSQL) | Gateway & Direct-mode TLS termination, DigiCert / Microsoft Root CA cert rotation, SymCrypt hybrid `X25519MLKEM768` rollout under QSP 2029 | Setting `minimalTlsVersion` (`Tls13` where supported; `Tls12` strict floor otherwise), deploying Private Endpoints (`publicNetworkAccess=Disabled`), upgrading SDKs/drivers, enforcing strict cert validation |
| **Geo-Replication & East-West** | Multi-region write/read replication, Change Feed, Synapse Link | Encrypted inter-region replication over Microsoft's private global WAN | Securing customer-managed Change Feed consumers, Mirroring / Fabric pipelines, and Private Link across regions |
| **Data at Rest & Backups** | AES-256 storage + Continuous Backup (7/30-day PITR) + CMK secondary encryption layer | Service-managed AES-256 primary encryption (FIPS 140-2/3) & continuous backup infrastructure | Enabling **CMK (`RSA-HSM` 4096-bit)** via Key Vault Premium / Managed HSM + Managed Identity + auto-rotation; enabling Continuous Backup & WORM archival for long-retention compliance |
| **Client-Side Field Encryption** | **Always Encrypted in Azure Cosmos DB** (`AEAD_AES_256_CBC_HMAC_SHA256`) | Provides client encryption SDK extensions (`.NET` / `Java`) | Encrypting Tier-0 PII/PHI JSON paths client-side before serialization, protecting DEKs via Key Vault / Managed HSM |
| **Authentication & Identity** | **Microsoft Entra ID Data Plane RBAC** vs. Legacy Primary/Secondary Master Keys | Entra ID token issuance & QSP `ML-DSA` signing transition | Disabling local master-key auth (`--disable-local-auth true`), assigning least-privilege Cosmos DB Data Plane RBAC roles, eliminating static connection strings |

### December 2026 Microsoft PQC Readiness Snapshot
- **Microsoft Quantum Safe Program (QSP 2029) & SymCrypt:** Microsoft accelerated QSP completion to **2029**. **SymCrypt** implements NIST FIPS 203 (`ML-KEM`) and FIPS 204 (`ML-DSA`) and is rolling out hybrid TLS 1.3 (`X25519MLKEM768`) across Azure frontends and gateways.
- **TLS 1.3 Support Across Cosmos DB APIs (Critical Nuance):**
  - **RU-based accounts (NoSQL, Table, Gremlin, Cassandra, MongoDB RU):** Support `minimalTlsVersion` via ARM/CLI (`Tls12` mandatory floor; `Tls13` enforceable where client SDKs & regional gateways support it—verify Direct Mode TCP + SDK TLS 1.3 negotiation in Canary before setting `Tls13`!). Note that legacy MongoDB RU or older Cassandra/Gremlin wire drivers may require `Tls12` temporarily until upgraded.
  - **MongoDB vCore (`Microsoft.DocumentDB/mongoClusters`):** Negotiates TLS 1.2 and TLS 1.3 natively with modern MongoDB drivers (v5+/v6+); enforce TLS 1.3 on clients + Private Endpoint.
  - **PostgreSQL (Citus):** Enforces `ssl_min_protocol_version=TLSv1.3` via coordinator/worker parameters (plan migration to Azure Database for PostgreSQL Elastic Clusters).
  - Until Microsoft enables hybrid `ML-KEM` on Cosmos DB gateways/direct endpoints, enforcing TLS 1.3 (or TLS 1.2 floor + TLS 1.3 client negotiation where API-limited) over **Private Endpoint** achieves approved **`TRANSITIONAL`** status for `PQC-T1`.
- **Key Vault CMK Reality (`RSA-HSM` vs. `oct-HSM`):** Azure Cosmos DB CMK adds a **double-encryption** layer on top of service-managed AES-256, but currently accepts only **`RSA` / `RSA-HSM` (2048, 3072, or 4096-bit)** keys (`oct-HSM` symmetric AES-256 is **not** supported for Cosmos DB CMK). Using **`RSA-HSM` 4096-bit** in Key Vault Premium / Managed HSM with versionless auto-rotation places `PQC-K1` in approved **`TRANSITIONAL`** status pending Microsoft QSP symmetric/`ML-KEM` CMK support.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | `minimalTlsVersion=Tls13` (and `TLSv1.3` for PostgreSQL/Citus) **AND** hybrid `X25519MLKEM768` negotiated (post-QSP Azure rollout). | **NoSQL/Table/Gremlin:** `minimalTlsVersion=Tls13` (or `Tls12` floor with 100% TLS 1.3-negotiating SDKs where Direct Mode/wire API requires) + **Private Endpoint** (`publicNetworkAccess=Disabled`) + QSP 2029 roadmap tracked.<br>**MongoDB vCore:** Private Endpoint + TLS 1.3-capable MongoDB drivers. | `minimalTlsVersion` set to `Tls` (1.0) or `Tls11`; public network access open to internet/all Azure networks; unencrypted local emulator configs leaked into non-dev environments. |
| **PQC-T2** | **Certificate Validation** | Strict TLS certificate chain & hostname verification enabled across all Cosmos, MongoDB, Cassandra, Gremlin, and PG SDKs. | Same as Compliant (no transitional exception). | `tlsInsecure=true`, `tlsAllowInvalidCertificates=true`, custom `ServerCertificateCustomValidationCallback => true`, or disabled SSL verification in Python/Node SDKs. |
| **PQC-T3** | **Client Drivers & SDKs** | Cosmos .NET SDK v3.45+/v4 (.NET 9+/WS2025), Java SDK v4.65+ (JDK 24+), Python SDK v4.8+ (OpenSSL 3.5+), MongoDB drivers v6+/v7+ negotiating hybrid `ML-KEM`. | Current-gen Cosmos SDKs (.NET v3.40+ on .NET 8+, Java v4.60+ on JDK 21+, Python v4.7+ / Node v4+ on OpenSSL 3.x), MongoDB 5+/6+ drivers, DataStax Cassandra 4.x drivers negotiating TLS 1.3. | Deprecated Cosmos .NET SDK v2 (`DocumentClient`), Java SDK v2/v3, Python SDK v3, legacy MongoDB 3.x/4.0 drivers, or JDK 8 runtimes. |
| **PQC-T4** | **East-West & Replication** | Multi-region replication + Change Feed + Mirroring over Azure quantum-confidential backbone & hybrid PQC TLS 1.3 Private Link. | Managed multi-region replication over Azure backbone + Private Endpoints for all Change Feed / Azure Functions / Spark connectors. | Public-endpoint Change Feed polling, unencrypted proxy hops, or cross-region ETL over TLS 1.2 public internet. |
| **PQC-T5** | **External B2B Feeds** | ADF / Fabric / SFTP (`mlkem768x25519-sha256`) or Private Link Event Hubs/Blob ingestion over TLS 1.3; zero RSA PGP feeds. | Modern ECDH SFTP / ADF TLS 1.3 staging with short TTL and PGP retirement plan. | Batch pipelines loading RSA-2048 PGP-encrypted JSON/CSV drops or TLS 1.2 FTPS feeds into Cosmos DB. |
| **PQC-R1** | **Storage & Disk Cipher** | Service-managed **AES-256** encryption across all partitions, SSDs, index files, and analytical store (Microsoft Fabric Mirroring). | None — AES-256 is natively enforced on 100% of Cosmos DB accounts. | Unencrypted local data exports or unencrypted staging disks used by Data Migration Tool (`dmt`). |
| **PQC-R2** | **Hashing & Integrity** | Entra ID RBAC (zero password hashes); MongoDB vCore using `SCRAM-SHA-256` or Entra ID; SHA-384/512 for application checksums. | `SCRAM-SHA-256` for MongoDB vCore service accounts while migrating to Entra ID. | Legacy `SCRAM-SHA-1` (older MongoDB RU/vCore clients), MD5/SHA-1 document integrity hashes, or static master keys. |
| **PQC-R3** | **Backups & Archives** | **Continuous Backup** (7/30-day PITR) protected with AES-256 + CMK; long-term archives exported via ADF/Backup to **Immutable Blob Storage (WORM)** encrypted with AES-256 + symmetric KMS/`ML-KEM`. | Continuous Backup + `RSA-HSM` 4096 CMK inside Key Vault / Managed HSM + WORM Blob archives with re-wrap plan. | Periodic backup without CMK on Tier-0 accounts, unencrypted JSON exports in mutable Blob Storage, or RSA-2048-wrapped cold archives. |
| **PQC-R4** | **Column / Field Encryption (Always Encrypted)** | **Always Encrypted in Azure Cosmos DB** (`AEAD_AES_256_CBC_HMAC_SHA256`) protecting Tier-0 PII/PHI JSON properties with DEKs wrapped by Managed HSM `oct-HSM` / `ML-KEM`. | Always Encrypted in Cosmos DB (NoSQL) or MongoDB CSFLE using `RSA-HSM` 4096 CMK in Key Vault Managed HSM queued for KEK upgrade. | Direct RSA encryption of JSON fields, AES-128 custom app crypto, hard-coded client encryption keys, or plaintext Tier-0 PII/PHI where field encryption is mandated. |
| **PQC-K1** | **KEK Wrapping (CMK)** | Symmetric 256-bit AES (`oct-HSM`) or `ML-KEM` CMK wrapping (pending Cosmos DB PaaS support). | **Tier 0/1:** `RSA-HSM` **4096-bit** (3072 min) CMK in Key Vault Premium / Managed HSM with versionless URI + Managed Identity. **Tier 2:** Service-Managed AES-256. | `RSA` 2048-bit CMK, software-only RSA keys for Tier 0, Key Vault lacking purge protection, or shared CMK across Prod/Non-Prod. |
| **PQC-K2** | **KMS / HSM Readiness** | Azure Key Vault Managed HSM (FIPS 140-3 Level 3) on QSP 2029 PQC roadmap. | Azure Key Vault Premium (`RSA-HSM`, FIPS 140-3 Level 2/3) with tracked QSP 2029 migration plan. | Standard software Key Vault for Tier-0 CMK or keys stored in app config files. |
| **PQC-K3** | **Automated Key Rotation** | Automated Key Vault rotation ($\le$ 365 days; $\le$ 90 days Tier-0) + versionless CMK URI auto-adopted by Cosmos DB; tested Continuous Backup PITR restore. | Semi-automated annual rotation via `az cosmosdb update --key-vault-key-uri` with tested PITR restore runbook. | Never-rotated CMKs, pinned versioned URI without rotation process, or untested PITR restore with CMK. |
| **PQC-K4** | **BYOK Import Path** | HSM-to-HSM AES-KWP or `ML-KEM` key transfer into Managed HSM. | Offline RSA-4096 OAEP-SHA256 BYOK ceremony into Key Vault Premium / Managed HSM. | Key material imported via RSA-2048 wrapper, over TLS 1.2, or shared across environments. |
| **PQC-I1** | **Database Authentication** | **Local auth disabled (`--disable-local-auth true`)**; 100% Microsoft Entra ID Data Plane RBAC using Managed Identities (NoSQL, MongoDB vCore, Cassandra/Table where supported). | Entra ID Data Plane RBAC enabled for all apps; local master keys rotated $\le$ 30 days only for APIs pending full Entra Data Plane GA (e.g., legacy Gremlin/Table workloads) with Private Endpoint isolation. | Active primary/secondary master keys (`disableLocalAuth=false`) shared in app settings or never rotated, or SAS/resource tokens with > 24h TTL. |
| **PQC-I2** | **PKI & Certificates** | Automated OS/container CA trust store pipelines ready for `ML-DSA` CA roots/leaf certs. | Automated CA trust store updates (DigiCert Global Root G2 + Microsoft RSA Root CA 2017) across all compute nodes. | Pinned leaf certificates or stale container base images failing cert rotation. |
| **PQC-I3** | **Artifacts & Pipelines** | Signed container images, Azure Functions/Spark jobs, and verified Cosmos/MongoDB/Cassandra SDK packages. | Signed via ECDSA P-384 / Notation CI/CD pipeline ready for `ML-DSA` swap. | Unsigned container workloads or unverified third-party wire-protocol drivers. |
| **PQC-I4** | **Audit Logs** | Azure Monitor Diagnostic Settings (`DataPlaneRequests`, `ControlPlaneRequests`, `QueryRuntimeStatistics`) streamed to Immutable Blob Storage (WORM) + Sentinel. | Diagnostic logs exported to WORM-locked Blob Storage with retention meeting compliance SLA. | Data plane diagnostic logging disabled or mutable log storage. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | SDK endpoints, TLS settings, and Entra Managed Identities externalized; automated Resource Graph CBOM. | Quarterly Resource Graph CBOM export; partial externalization. | Hard-coded master keys, `tlsAllowInvalidCertificates`, or pinned TLS 1.2 cipher suites in SDK HTTP handlers. |
| **PQC-A2** | **Schema & Document Sizing** | JSON fields & payload size limits audited for PQC artifacts (2 MB Cosmos item limit comfortably fits 15–25 KB `ML-DSA`/`SLH-DSA` cert chains, but indexed string paths & RU budgets must account for larger payloads). | Audited and RU/indexing policies tuned prior to PQC cert/signature ingestion. | Indexing large PQC signature/cert JSON paths (causes massive RU spikes & index size bloat!) or truncating base64 sigs in middleware DTOs. |
| **PQC-A3** | **Vendor Governance** | QSP 2029 roadmap tracked quarterly; MongoDB/Cassandra/Gremlin driver ecosystems vetted for OpenSSL 3.5 / hybrid `ML-KEM`. | Key third-party driver vendors queried on PQC timelines. | Remaining on EOL Cosmos DB SDK v2 or retired Cosmos DB for PostgreSQL without migration plan. |

---

## 3. Phase 1: Discovery (How to Identify)

### Step 1.1: Fleet-Wide Inventory via Azure Resource Graph (KQL)
Inspect all RU-based Cosmos DB accounts (`Microsoft.DocumentDB/databaseAccounts`), MongoDB vCore clusters (`Microsoft.DocumentDB/mongoClusters`), and PostgreSQL/Citus clusters (`Microsoft.DBforPostgreSQL/serverGroupsv2`):

```bash
az graph query -q "
Resources
| where type in~ (
    'microsoft.documentdb/databaseaccounts',
    'microsoft.documentdb/mongoclusters',
    'microsoft.dbforpostgresql/servergroupsv2'
  )
| extend
    apiKind = case(
        type =~ 'microsoft.documentdb/mongoclusters', 'MongoDB_vCore',
        type =~ 'microsoft.dbforpostgresql/servergroupsv2', 'PostgreSQL_Citus_Retiring',
        tostring(kind)
    ),
    capabilities = tostring(properties.capabilities),
    minTls = tostring(properties.minimalTlsVersion),
    publicAccess = tostring(properties.publicNetworkAccess),
    disableLocalAuth = tobool(properties.disableLocalAuth),
    cmkKeyUri = tostring(properties.keyVaultKeyUri),
    backupType = tostring(properties.backupPolicy.type),
    identityType = tostring(identity.type)
| project subscriptionId, resourceGroup, name, location, apiKind, minTls, publicAccess, disableLocalAuth, cmkKeyUri, backupType, identityType
| order by apiKind asc, subscriptionId asc
" --first 1000 -o table
```

### Step 1.2: Detailed Per-Account Cryptographic Audit (`az` CLI)
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "RG,Account,Kind,MinTLS,PublicAccess,DisableLocalAuth,BackupType,CMK_URI,PrivateEndpoints" > cosmos_cbom.csv

az cosmosdb list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG ACC; do
  az cosmosdb show -g "$RG" -n "$ACC" --query "[
    '$RG',
    name,
    kind,
    minimalTlsVersion,
    publicNetworkAccess,
    disableLocalAuth,
    backupPolicy.type,
    keyVaultKeyUri || 'NONE_SMK',
    length(privateEndpointConnections || \`[]\`)
  ]" -o tsv | tr '\t' ',' >> cosmos_cbom.csv
done

column -t -s, cosmos_cbom.csv
```

### Step 1.3: Discover Live Client TLS Versions & Master Key Usage via Log Analytics (KQL)
Run this KQL query in Azure Monitor / Log Analytics against `CDBDataPlaneRequests` and `CDBMongoRequests` (requires diagnostic logging enabled) to pinpoint clients still using TLS 1.2 or legacy Primary/Secondary Master Keys (`authMechanism == "PrimaryMasterKey"`):

```kql
// 1. Audit client TLS version & authentication mechanism on Cosmos DB NoSQL/Table/Gremlin
CDBDataPlaneRequests
| where TimeGenerated > ago(7d)
| summarize RequestCount = count(), SampleUserAgent = any(UserAgent)
    by AccountName, ClientIpAddress, TlsVersion = tostring(AdditionalDetails.tlsVersion), AuthType = tostring(OperationName), StatusCode
| order by RequestCount desc

// 2. Detect active Primary/Secondary Master Key usage (blockers before --disable-local-auth true)
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.DOCUMENTDB"
| where TimeGenerated > ago(7d)
| where Category in ("DataPlaneRequests", "MongoRequests", "CassandraRequests", "GremlinRequests")
| summarize Calls = count() by Resource, Category, authMechanism_s, userAgent_s, clientIpAddress_s
| where authMechanism_s has_any ("MasterKey", "PrimaryMasterKey", "SecondaryMasterKey")
| order by Calls desc
```

### Step 1.4: CBOM Checklist
- [ ] Subscription, RG, Account/Cluster Name, API type (NoSQL / MongoDB RU / MongoDB vCore / Cassandra / Gremlin / Table / Citus), Mosca Tier
- [ ] `minimalTlsVersion` (`Tls13` vs. `Tls12` vs. legacy) and client `userAgent_s` / SDK versions
- [ ] `publicNetworkAccess` and Private Endpoint connections
- [ ] `disableLocalAuth` status and count of callers still using `MasterKey`
- [ ] CMK URI (`RSA-HSM` 4096 vs. `RSA` 2048 vs. none), Managed Identity type, Key Vault purge protection
- [ ] Backup policy (`Continuous` 7d/30d vs. `Periodic`), Always Encrypted client encryption policies, and indexing policies for any PQC signature/cert fields

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Gap | Failed Control | Severity | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `minimalTlsVersion` is `Tls`/`Tls11` or `Tls12` on TLS 1.3-ready accounts | `PQC-T1` | **Critical (P0)** | Upgrade SDKs from `userAgent_s` audit; set `--minimal-tls-version Tls13` (where supported by API/region/SDKs; otherwise enforce `Tls12` floor + TLS 1.3 client SDKs + Private Endpoint as `TRANSITIONAL`). |
| `disableLocalAuth=false` (Master Keys active) | `PQC-I1` | **Critical (P0)** | Assign Entra ID Data Plane RBAC roles (`Cosmos DB Built-in Data Contributor/Reader`) to application Managed Identities, migrate SDKs to `DefaultAzureCredential`, then set `--disable-local-auth true`. |
| Tier-0/1 account lacks CMK or uses `RSA` 2048 | `PQC-K1` | **High (P1)** | Configure `RSA-HSM` 4096-bit CMK in Key Vault Premium / Managed HSM with versionless URI + UAMI/SAMI. **Note:** Verify if the existing account supports online CMK enablement (supported on accounts with continuous backup / eligible newer accounts); otherwise migrate via Azure Cosmos DB Live Data Migrator / Change Feed to a CMK-enabled account. |
| `publicNetworkAccess=Enabled` | `PQC-T1`, `PQC-T4` | **Critical (P0)** | Deploy Private Endpoint (with `privatelink.documents.azure.com` / `privatelink.mongo.cosmos.azure.com` DNS), validate traffic, and disable public network access. |
| Tier-0 PII/PHI stored without client-side field encryption | `PQC-R4` | **High (P1)** | Implement **Always Encrypted in Azure Cosmos DB** (`AEAD_AES_256_CBC_HMAC_SHA256`) on sensitive JSON paths using Key Vault Managed HSM. |
| Legacy Azure Cosmos DB for PostgreSQL (Citus) clusters | `PQC-A3` | **Medium (P2)** | Enforce `ssl_min_protocol_version=TLSv1.3` immediately and schedule migration to Azure Database for PostgreSQL Flexible Server Elastic Clusters. |

### Blast Radius & Compatibility Analysis
1. **Direct Mode (TCP) vs. Gateway Mode (HTTPS) on `Tls13`:**
   - Cosmos DB NoSQL SDKs default to **Direct Mode** (opening raw TCP TLS sessions directly to backend partition replicas on ports 10250–20000). Older OSes (**Windows Server 2019** Schannel, older Alpine/Ubuntu OpenSSL 1.1.1) fail TLS 1.3 handshakes in Direct Mode. Always validate both Gateway and Direct Mode in Canary before setting `--minimal-tls-version Tls13`.
2. **Disabling Local Auth (`--disable-local-auth true`) Breakage:**
   - Immediately blocks Azure Portal Data Explorer (unless the operator has Data Plane RBAC assigned), legacy Azure Functions Cosmos DB triggers using connection strings, Logic Apps, and ADF linked services still configured with Account Key! Audit `AzureDiagnostics` for `MasterKey` callers for 14 days *before* flipping `--disable-local-auth true`.
3. **CMK Constraints Across Cosmos DB APIs:**
   - Enabling CMK on an existing account has strict prerequisites (e.g., Continuous Backup compatibility, Key Vault soft-delete + purge protection, and Identity setup). Revoking the Key Vault key makes all data partitions inaccessible within minutes.
4. **Indexing Policy Impact of PQC Artifacts (`PQC-A2`):**
   - Storing base64-encoded `ML-DSA` signatures (4.4 KB+) or PQC cert chains (20 KB+) inside Cosmos DB JSON documents without excluding those paths from the automatic indexing policy (`/*`) inflates index storage and write RU consumption dramatically! Always add `/signatures/*` and `/certificates/*` to `excludedPaths` in the container indexing policy.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Target Scope | Target Window | Key Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test Cosmos Accounts & MongoDB vCore (Tier 2) | Weeks 1–2 | Upgrade SDKs (.NET v3.45+/Java v4.65+/Python v4.8+); test `Tls13` in Direct & Gateway modes; test Entra Data Plane RBAC + `--disable-local-auth true`; test `RSA-HSM` 4096 CMK + Continuous Backup PITR restore. | Zero `MasterKey` calls; 100% TLS 1.3 connections in canary logs. |
| **Wave 1 (Pre-Prod)** | Staging / UAT & Tier-2 Prod | Weeks 3–6 | Enable Diagnostic Logs to WORM Blob; migrate Functions/ADF/apps to Managed Identity RBAC; enforce Private Endpoints + `minimalTlsVersion` hardening. | 14 days zero `MasterKey` usage; all Private Endpoints validated. |
| **Wave 2 (Tier 1 Prod)** | Operational/Customer-facing NoSQL & MongoDB vCore (3–10 yr shelf life) | Weeks 7–14 | Enforce `--disable-local-auth true`, Private Endpoint, Continuous Backup (30d), `RSA-HSM` 4096 CMK, and `Tls13` (where API-supported). | All Tier-1 accounts verified `TRANSITIONAL` (bridge-compliant). |
| **Wave 3 (Tier 0 Prod)** | Regulated PII/PHI/Financial Stores ($\ge$ 10 yr shelf life) | Weeks 15–22 (Q1 2027 baseline; Q2–Q4 2027 CMK & Always Encrypted) | Enable **Always Encrypted in Cosmos DB** (`AEAD_AES_256_CBC_HMAC_SHA256`) for Tier-0 JSON fields + Managed HSM `RSA-HSM` 4096 CMK + `--disable-local-auth true` + Private Endpoint + Azure Policy Deny. | PITR restore tested with rotated CMK; executive sign-off. |

### Maintenance Windows & Rollback Plan
- **`minimalTlsVersion` & `disableLocalAuth` Updates:** Control-plane updates propagate globally across regions in 2–10 minutes without container downtime, though incompatible clients drop immediately. Execute during a 30-minute low-traffic change window.
- **Instant Rollback Commands:**
  ```bash
  # Revert TLS floor temporarily if an unmapped legacy wire driver breaks:
  az cosmosdb update -g "<RG>" -n "<ACCOUNT>" --minimal-tls-version Tls12

  # Re-enable local auth temporarily ONLY as emergency P1 mitigation (requires 7-day fix ticket):
  az cosmosdb update -g "<RG>" -n "<ACCOUNT>" --disable-local-auth false
  ```

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Enforce Minimal TLS Version, Private Access & Continuous Backup
```bash
RG="rg-data-prod"
ACC="cosmos-prod-core-01"

# 1. Enforce TLS 1.3 (verify regional/API SDK compatibility in Canary; fallback floor is Tls12)
az cosmosdb update -g "$RG" -n "$ACC" \
  --minimal-tls-version Tls13 \
  --public-network-access Disabled

# 2. Migrate Periodic backup to Continuous Backup (30-day PITR, AES-256 + CMK protected)
az cosmosdb update -g "$RG" -n "$ACC" \
  --backup-policy-type Continuous \
  --continuous-tier Continuous30Days
```

### Task 4.2: Configure `RSA-HSM` 4096 CMK via Azure Key Vault Premium / Managed HSM
```bash
RG="rg-data-prod"
KV="kv-pqc-prod-01"
KEY_NAME="cosmos-cmk-rsa4096"
UAMI="uami-cosmos-cmk-prod"
ACC="cosmos-prod-core-01"

# 1. Create HSM-backed RSA-4096 key with wrapKey/unwrapKey/get permissions
az keyvault key create --vault-name "$KV" --name "$KEY_NAME" \
  --kty RSA-HSM --size 4096 --ops wrapKey unwrapKey

# 2. Create UAMI and assign Key Vault Crypto Service Encryption User
UAMI_ID=$(az identity create -g "$RG" -n "$UAMI" --query id -o tsv)
UAMI_PRINCIPAL=$(az identity show -g "$RG" -n "$UAMI" --query principalId -o tsv)
KV_ID=$(az keyvault show -g "$RG" -n "$KV" --query id -o tsv)

az role assignment create \
  --assignee-object-id "$UAMI_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Crypto Service Encryption User" \
  --scope "$KV_ID"

# 3. Assign UAMI to Cosmos DB account and bind VERSIONLESS CMK URI (auto-picks up rotated key versions!)
VERSIONLESS_KID="https://${KV}.vault.azure.net/keys/${KEY_NAME}"

az cosmosdb identity assign -g "$RG" -n "$ACC" --identities "$UAMI_ID"

az cosmosdb update -g "$RG" -n "$ACC" \
  --default-identity "UserAssignedIdentity=${UAMI_ID}" \
  --key-vault-key-uri "$VERSIONLESS_KID"
```

### Task 4.3: Enforce Microsoft Entra ID Data Plane RBAC & Disable Master Keys (`PQC-I1`)
```bash
RG="rg-data-prod"
ACC="cosmos-prod-core-01"
APP_MI_OBJECT_ID="<APP_MANAGED_IDENTITY_OBJECT_ID>"

# 1. Assign Cosmos DB Built-in Data Contributor (00000000-0000-0000-0000-000000000002)
#    or Built-in Data Reader (00000000-0000-0000-0000-000000000001) at least-privilege scope
az cosmosdb sql role assignment create \
  -g "$RG" -a "$ACC" \
  --role-definition-id "00000000-0000-0000-0000-000000000002" \
  --principal-id "$APP_MI_OBJECT_ID" \
  --scope "/dbs/CoreAppDb/colls/Orders"

# 2. After verifying zero MasterKey traffic in Log Analytics, permanently disable local auth:
az cosmosdb update -g "$RG" -n "$ACC" --disable-local-auth true
```

### Task 4.4: Always Encrypted in Cosmos DB (.NET SDK Snippet for Tier-0 JSON Fields)
```csharp
// Requires: Microsoft.Azure.Cosmos (>= 3.45) + Microsoft.Azure.Cosmos.Encryption (>= 2.1) + Azure.Identity
var keyResolver = new AzureKeyVaultKeyResolver(new DefaultAzureCredential());
var cosmosClient = new CosmosClient(
    accountEndpoint: "https://cosmos-prod-core-01.documents.azure.com:443/",
    tokenCredential: new DefaultAzureCredential()
).WithEncryption(keyResolver, keyResolverName: KeyResolverName.AzureKeyVault);

// Define client encryption policy (AEAD_AES_256_CBC_HMAC_SHA256) on Tier-0 PII paths
var paths = new Collection<ClientEncryptionIncludedPath>
{
    new ClientEncryptionIncludedPath
    {
        Path = "/ssn",
        ClientEncryptionKeyId = "tier0-dek-v1",
        EncryptionType = DataEncryptionType.Randomized,
        EncryptionAlgorithm = DataEncryptionAlgorithm.AEAD_AES_256_CBC_HMAC_SHA256
    }
};
```

### Task 4.5: Harden Cosmos DB for MongoDB vCore (`az cosmosdb mongocluster`)
```bash
# Disable public network access & verify Entra ID / Private Endpoint posture on MongoDB vCore
az cosmosdb mongocluster update \
  --resource-group "$RG" \
  --cluster-name "mongo-vcore-prod-01" \
  --public-network-access Disabled

# Client connection string enforcing strict TLS validation (never tlsInsecure=true):
# mongodb+srv://<user>:<token>@mongo-vcore-prod-01.mongocluster.cosmos.azure.com/?tls=true&authMechanism=MONGODB-OIDC&retrywrites=false
```

### Task 4.6: Azure Policy Enforcement (Bicep Snippet)
```bicep
resource cosmosDisableLocalAuth 'Microsoft.Authorization/policyAssignments@2024-04-01' = {
  name: 'pqc-cosmos-disable-local-auth'
  properties: {
    displayName: 'PQC-I1: Azure Cosmos DB accounts should have local authentication methods disabled'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/5450f5bd-9c72-4390-a9c4-a7aba4edfdd2'
    enforcementMode: 'Default'
  }
}
```

### Task 4.7: Post-Implementation Verification
```bash
# 1. Verify control-plane security posture
az cosmosdb show -g "$RG" -n "$ACC" --query "{
  minTls:minimalTlsVersion,
  publicAccess:publicNetworkAccess,
  disableLocalAuth:disableLocalAuth,
  cmkUri:keyVaultKeyUri,
  backup:backupPolicy.type
}" -o table

# 2. Negative test: prove TLS 1.2 fails when Tls13 is enforced (run from inside VNet)
openssl s_client -connect "${ACC}.documents.azure.com:443" -tls1_2 </dev/null
# Expected: handshake failure / protocol version alert

# 3. Positive test: verify TLS 1.3 handshake & inspect negotiated cipher/group
openssl s_client -connect "${ACC}.documents.azure.com:443" -tls1_3 </dev/null | grep -E "Protocol|Cipher|Server Temp Key"
```

---

## 7. Database User & Application Team FAQ

1. **Will disabling Master Keys (`--disable-local-auth true`) break Azure Portal Data Explorer for developers?**  
   Only if developers lack a Cosmos DB Data Plane RBAC role. Assign your engineering Entra group the `Cosmos DB Built-in Data Reader` (Prod) or `Contributor` (Dev) role at the database scope, and Data Explorer works seamlessly via Entra ID without ever exposing master keys.
2. **Does `minimalTlsVersion=Tls13` work with every Cosmos DB API and SDK?**  
   Modern NoSQL SDKs (.NET v3.40+, Java v4.60+, Python v4.7+, Node v4+) on modern OSes (WS2022+/Linux OpenSSL 3.x) support TLS 1.3 cleanly. However, older MongoDB RU, Cassandra, or Gremlin third-party drivers may fail `Tls13` handshakes—always test in Dev/Canary first and upgrade drivers before switching from `Tls12` to `Tls13`.
3. **Why do we need both CMK and Always Encrypted in Cosmos DB for Tier-0 data?**  
   CMK (`PQC-K1`) protects data *at rest on Azure storage media* using your Key Vault key, while **Always Encrypted in Cosmos DB** (`PQC-R4`) encrypts sensitive JSON properties *inside the client SDK* (`AEAD_AES_256_CBC_HMAC_SHA256`) so neither Azure operators nor database admins with read access can ever view plaintext Tier-0 PII/PHI.
4. **Can we use Azure Key Vault Managed HSM `oct-HSM` AES-256 keys as our Cosmos DB CMK?**  
   Not yet—Cosmos DB currently accepts `RSA` / `RSA-HSM` (2048/3072/4096) keys for account-level CMK. Using **`RSA-HSM` 4096-bit** with a versionless key URI in Key Vault Premium or Managed HSM satisfies our approved **`TRANSITIONAL`** state under `STD-DATA-PQC-001` pending Microsoft QSP 2029 symmetric/`ML-KEM` CMK support.
5. **What happens to our RU/s consumption if we store PQC certificates or `ML-DSA` signatures inside JSON documents?**  
   PQC artifacts are 10x–40x larger than ECDSA (e.g., 3.3 KB `ML-DSA-65` signatures; 15–25 KB cert chains). If those JSON paths remain indexed by Cosmos DB's default `/*` indexing policy, write RUs and index size will spike. Add those fields to `excludedPaths` in your container's indexing policy (`PQC-A2`).
6. **How does Cosmos DB Continuous Backup interact with CMK rotation?**  
   When you bind a **versionless** Key Vault URI (`https://<vault>.vault.azure.net/keys/<name>`), Cosmos DB automatically picks up newly rotated key versions while Continuous Backup PITR retains metadata pointing to the historical key versions needed for point-in-time recovery. Never purge old key versions while backups remain within their 7/30-day retention window.
7. **We still run Azure Cosmos DB for PostgreSQL (Citus)—what should we do?**  
   Immediately enforce `require_secure_transport=on` and `ssl_min_protocol_version=TLSv1.3` on coordinator and worker nodes, and plan migration to **Azure Database for PostgreSQL Flexible Server Elastic Clusters** per Microsoft's roadmap and [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md).

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md)
- [SOP: Azure Database for MySQL (Flexible Server)](mysql.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Azure Managed Redis & Azure Cache for Redis](managed-redis.md)
- [SOP: MongoDB Atlas (and MongoDB Enterprise)](../enterprise/mongodb-atlas.md)
- [SOP: GCP Cloud Firestore](../gcp/firestore.md)
