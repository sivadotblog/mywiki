---
type: Runbook
title: "SOP: Azure Managed Redis & Azure Cache for Redis — Post-Quantum Cryptography (PQC) Migration"
description: "All Azure Managed Redis (AMR) clusters (Microsoft.Cache/redisEnterprise — Balanced, MemoryOptimized, ComputeOptimized, FlashOptimized SKUs) and all legacy Azure Cache for Redis instances (Microsoft.Cache/redis —."
tags: [pqc, security, cryptography, sop, azure, redis, azure-managed-redis, tls-1.3, entra-id, key-vault, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Azure Managed Redis & Azure Cache for Redis — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-AZ-REDIS-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All **Azure Managed Redis (AMR)** clusters (`Microsoft.Cache/redisEnterprise` — `Balanced`, `MemoryOptimized`, `ComputeOptimized`, `FlashOptimized` SKUs) and all legacy **Azure Cache for Redis** instances (`Microsoft.Cache/redis` — Basic, Standard, Premium; and legacy Enterprise / Enterprise Flash tiers). *(For open-source self-managed Valkey clusters on Kubernetes/VMs, see [SOP: Valkey (Self-Managed / Open-Source)](../enterprise/valkey.md).)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

### Mandatory Platform Retirement Context (2027–2028)
Microsoft has formally scheduled the retirement of all legacy **Azure Cache for Redis** tiers in favor of **Azure Managed Redis (AMR)** (powered by the Redis Enterprise stack):
- **Legacy Enterprise & Enterprise Flash tiers:** Retire **March 31, 2027** (disablement / forced migration begins April 1, 2027).
- **Legacy Basic, Standard, and Premium tiers:** Retire **September 30, 2028** (remaining instances disabled starting October 1, 2028).
- **PQC Implication:** Legacy Basic/Standard/Premium (`az redis`) instances **do not support TLS 1.3** (capped at TLS 1.2) and lack modern Redis Enterprise CMK/persistence architecture. Therefore, **migrating to Azure Managed Redis (`az redisenterprise`) is a hard prerequisite** for achieving TLS 1.3 and PQC readiness!

### Shared Responsibility Matrix (PQC Scope)

| Layer | Cryptographic Mechanism | Microsoft (Azure) Owns | Customer (Data Platform Team) Owns |
| :--- | :--- | :--- | :--- |
| **Client-to-Server Transit** | TLS 1.3 / TLS 1.2 on port 10000 (AMR) or port 6380 (Legacy); zero plaintext port 6379 | Server-side OpenSSL / SymCrypt TLS termination, cert rotation, future QSP hybrid `X25519MLKEM768` rollout | Migrating to AMR, enforcing `--client-protocol Encrypted` (disabling plaintext/port 6379), deploying Private Endpoints, upgrading Redis clients to negotiate TLS 1.3 + strict cert validation |
| **East-West & Geo-Replication** | Active Geo-Replication (CRDTs) & HA cluster intra-node replication | Encrypted cluster intra-node replication and managed Active Geo-Replication over Azure private backbone | Enforcing Private Endpoints across all geo-replicated regions; never exposing public endpoints |
| **Data at Rest & Persistence** | In-memory RAM (volatile) + optional RDB / AOF persistence on AES-256 disks + CMK | Underlying Azure OS/disk AES-256 encryption (FIPS 140-2/3) | Disabling persistence for pure ephemeral caches (minimizing at-rest blast radius), OR configuring **CMK (`RSA-HSM` 4096-bit)** at AMR cluster creation for persisted caches |
| **Authentication & Identity** | **Microsoft Entra ID RBAC** (`--access-keys-auth Disabled`) vs. Legacy Access Keys | Entra ID token issuance & QSP `ML-DSA` roadmap | Disabling static access keys (`--access-keys-auth Disabled`), assigning Entra Redis Access Policies (`Data Contributor` / `Data Reader`), integrating Entra token refresh in clients |
| **Application-Layer Encryption** | Client-side AEAD AES-256-GCM before `SET` / `HSET` | N/A | Encrypting any Tier-0/1 sensitive payloads (session tokens, PII) client-side before caching so memory dumps / snapshots never contain plaintext secrets |

### December 2026 Microsoft PQC Readiness Snapshot
- **Microsoft Quantum Safe Program (QSP 2029) & SymCrypt:** Microsoft accelerated QSP to **2029**, with **SymCrypt** implementing NIST `ML-KEM` (FIPS 203) and `ML-DSA` (FIPS 204) and progressive rollout of hybrid TLS 1.3 (`X25519MLKEM768`) across Azure infrastructure.
- **TLS 1.3 Nuance on Azure Managed Redis:** **Azure Managed Redis natively supports both TLS 1.2 and TLS 1.3** (clients automatically negotiate TLS 1.3 using `TLS_AES_256_GCM_SHA384` / `TLS_AES_128_GCM_SHA256` when running modern TLS stacks). **Important Platform Caveat:** The ARM/CLI `--minimum-tls-version` control-plane floor on `az redisenterprise` currently caps at **`"1.2"`** (there is no server-side `"1.3"`-only enforcement toggle yet). Therefore, `PQC-T1` achieves approved **`TRANSITIONAL`** status on Azure Managed Redis when combining: (a) `--minimum-tls-version 1.2` + `--client-protocol Encrypted`, (b) **100% client-side TLS 1.3 enforcement** (e.g., `SslProtocols = SslProtocols.Tls13`), and (c) **Private Endpoint** (`publicNetworkAccess=Disabled`) while tracking Microsoft QSP 2029 for server-side TLS 1.3 / hybrid `ML-KEM` enforcement.
- **Key Vault CMK Reality (`RSA-HSM` vs. `oct-HSM`):** Azure Managed Redis supports Customer-Managed Keys for OS and persistence (RDB/AOF) disk encryption using **`RSA` / `RSA-HSM` (2048, 3072, or 4096-bit)** keys in Azure Key Vault / Managed HSM (`oct-HSM` symmetric AES-256 is **not** supported). CMK requires a **User-Assigned Managed Identity (UAMI)** and Key Vault soft-delete + purge protection.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | Azure Managed Redis enforcing TLS 1.3 **AND** hybrid `X25519MLKEM768` (post-QSP Azure rollout) with `--client-protocol Encrypted`. | **Azure Managed Redis:** `--client-protocol Encrypted`, `--minimum-tls-version 1.2` floor, **client-side TLS 1.3 enforced**, and **Private Endpoint** (`publicNetworkAccess=Disabled`) + QSP 2029 tracked. | Legacy Azure Cache for Redis (Basic/Standard/Premium — max TLS 1.2, retiring), `--enable-non-ssl-port true` (plaintext port 6379), AMR `--client-protocol Plaintext`, or `minimumTlsVersion` < `1.2`. |
| **PQC-T2** | **Certificate Validation** | Strict TLS certificate & hostname verification enabled across all Redis clients (`StackExchange.Redis`, `redis-py`, `Lettuce`/`Jedis`, `ioredis`, `go-redis`). | Same as Compliant (no transitional exception). | `ssl_cert_reqs="none"`, `rejectUnauthorized: false`, `InsecureSkipVerify: true`, or bypassing `CertificateValidation` callbacks. |
| **PQC-T3** | **Client Drivers & SDKs** | `StackExchange.Redis` 2.8+ (.NET 9+/WS2025), `redis-py` 5.2+ (OpenSSL 3.5+), `Lettuce` 6.5+ (JDK 24+), `go-redis` v9.7+ (Go 1.24+ native `X25519MLKEM768`!). | `StackExchange.Redis` 2.7+ (`.NET 8+` + `Microsoft.Azure.StackExchangeRedis`), `redis-py` 5.x (`OpenSSL 3.x`), `Lettuce` 6.3+ / `Jedis` 5.x (JDK 21+), `ioredis` 5.4+ (Node 20/22) negotiating TLS 1.3. | Legacy `ServiceStack.Redis`, old `StackExchange.Redis` < 2.2 on .NET Framework 4.x, `redis-py` 3.x on OpenSSL 1.1.1, or `Jedis` 3.x on JDK 8. |
| **PQC-T4** | **East-West & Replication** | AMR Active Geo-Replication & HA shard sync over Azure quantum-confidential fabric + Private Endpoints. | Managed AMR Active Geo-Replication & HA inside Azure private fabric with zero public network access. | Self-managed plaintext Redis replication or public-endpoint cross-region sync. |
| **PQC-T5** | **External B2B Feeds** | N/A for direct B2B (caches must never face external B2B ingress directly); upstream ingestion via TLS 1.3 Private Link. | Upstream ETL/event loaders communicating via Private Endpoint + TLS 1.3. | Exposing Redis directly to external/partner networks or public internet. |
| **PQC-R1** | **Storage & Persistence Cipher** | Pure ephemeral RAM (persistence disabled) OR AMR RDB/AOF persistence encrypted with **AES-256** (Azure managed disks + CMK). | None — AES-256 disk encryption is native on AMR. | Legacy Premium RDB export to unencrypted/public Blob Storage, or unencrypted disk swaps on self-hosted caches. |
| **PQC-R2** | **Hashing & Integrity** | Entra ID OAuth2 token auth (zero password hashes); SHA-384/512 for application-computed cache keys/HMACs. | SHA-256 for cache integrity HMACs where SHA-384/512 is not configurable. | MD5/SHA-1 used for security-sensitive cache keys or token validation, or static access keys. |
| **PQC-R3** | **Backups & RDB/AOF Snapshots** | Persistence disabled for ephemeral caches (recommended), OR RDB/AOF stored on AES-256 CMK-encrypted AMR disks + encrypted WORM Blob exports if archived. | AMR RDB/AOF persistence protected by `RSA-HSM` 4096 CMK inside Key Vault / Managed HSM. | Unencrypted `.rdb` exports in Blob Storage, or Tier-0 persistent caches running on legacy Basic/Standard/Premium without CMK. |
| **PQC-R4** | **Payload / App-Layer Encryption** | Tier-0 cached secrets/PII encrypted client-side with **AES-256-GCM** (DEKs wrapped by Managed HSM `oct-HSM` / `ML-KEM`) before `SET`. | Client-side AES-256-GCM with `RSA-HSM` 4096 KEK inside Managed HSM for Tier-0 cached values. | Caching plaintext Tier-0 PII/PHI, OAuth refresh tokens, or raw credit card/financial records without client-side encryption. |
| **PQC-K1** | **KEK Wrapping (CMK)** | Symmetric 256-bit AES (`oct-HSM`) or `ML-KEM` CMK wrapping (pending AMR PaaS support). | **Persisted Tier 0/1 AMR:** `RSA-HSM` **4096-bit** (3072 min) CMK in Key Vault Premium / Managed HSM + UAMI.<br>**Ephemeral Tier 2 AMR:** Service-Managed AES-256. | `RSA` 2048-bit CMK, software-only RSA keys for Tier-0 persisted caches, or Key Vault lacking purge protection. |
| **PQC-K2** | **KMS / HSM Readiness** | Azure Key Vault Managed HSM (FIPS 140-3 Level 3) on QSP 2029 PQC roadmap. | Azure Key Vault Premium (`RSA-HSM`, FIPS 140-3 Level 2/3) with tracked QSP 2029 roadmap. | Standard software Key Vault for Tier-0 CMK or keys hardcoded in app settings. |
| **PQC-K3** | **Automated Key Rotation** | Automated Key Vault rotation ($\le$ 365 days; $\le$ 90 days Tier-0) + AMR key URI update automation; tested failover/restart. | Semi-automated annual rotation via `az redisenterprise update` with tested failover runbook. | Never-rotated CMKs or revoked Key Vault access causing cluster lockout. |
| **PQC-K4** | **BYOK Import Path** | HSM-to-HSM AES-KWP or `ML-KEM` key transfer into Managed HSM. | Offline RSA-4096 OAEP-SHA256 BYOK ceremony into Key Vault Premium / Managed HSM. | Keys imported via RSA-2048 wrapper, over TLS 1.2, or shared across Prod/Non-Prod. |
| **PQC-I1** | **Authentication** | **Access keys disabled (`--access-keys-auth Disabled`)**; 100% Microsoft Entra ID Managed Identity RBAC (`Data Owner`/`Data Contributor`/`Data Reader`). | Entra ID enabled during cutover; access keys disabled before Wave exit. *(Legacy `az redis`: `--disable-access-keys true` while migrating to AMR.)* | Active static primary/secondary access keys (`--access-keys-auth Enabled`), shared access keys across microservices, or unauthenticated plaintext port 6379. |
| **PQC-I2** | **PKI & Certificates** | Automated OS/container trust-store pipelines ready for `ML-DSA` CA roots/leaf certs. | Automated CA trust-store refresh (DigiCert Global Root G2 + Microsoft RSA Root CA 2017) across all app hosts. | Pinned leaf certificates or stale container CA bundles. |
| **PQC-I3** | **Artifacts & Drivers** | Signed app container images & verified Redis client libraries (`StackExchange.Redis`, `redis-py`, `Lettuce`, `go-redis`). | Signed via ECDSA P-384 / Notation CI/CD pipeline ready for `ML-DSA` swap. | Unverified third-party Redis clients or unsigned migration scripts. |
| **PQC-I4** | **Audit Logs** | Azure Monitor Diagnostic Settings (`ConnectedClientList` / Activity Logs / Entra Audit Logs) streamed to Immutable Blob Storage (WORM) + Sentinel. | Diagnostic & Entra token audit logs exported to WORM-locked Blob Storage. | Diagnostics disabled or no visibility into client auth/TLS failures. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Redis hostnames, TLS policies, and Entra Managed Identity config externalized; automated Resource Graph CBOM. | Quarterly Resource Graph CBOM refresh; partial externalization. | Hard-coded access keys, `:6379` plaintext ports, or `SslProtocols.Tls12` pinned in code. |
| **PQC-A2** | **Memory & Buffer Sizing** | Cache memory/value limits & Redis client buffers sized for larger PQC tokens/certs/JWKS payloads (15–30 KB per cached cert/JWKS vs. 1–2 KB classical). | Audited and AMR SKU memory headroom verified prior to `ML-DSA` token/cert caching. | Undersized `Balanced_B0`/Basic caches suffering OOM evictions when JWT/cert payloads grow 5x–15x under PQC. |
| **PQC-A3** | **Vendor Governance** | Legacy Azure Cache for Redis migration to AMR completed **well ahead of March 2027 (Enterprise) / Sept 2028 (Basic/Std/Prem) retirements**; QSP 2029 tracked quarterly. | Migration plan funded and scheduled for all legacy `Microsoft.Cache/redis` instances. | Renewing or provisioning new workloads on retiring Basic/Standard/Premium Azure Cache for Redis. |

---

## 3. Phase 1: Discovery (How to Identify)

### Step 1.1: Fleet-Wide Discovery Across Legacy Redis & Azure Managed Redis (KQL)
Run this Azure Resource Graph query to find **both** retiring `Microsoft.Cache/redis` instances and modern `Microsoft.Cache/redisEnterprise` (Azure Managed Redis) clusters:

```bash
az graph query -q "
Resources
| where type in~ ('microsoft.cache/redis', 'microsoft.cache/redisenterprise', 'microsoft.cache/redisenterprise/databases')
| extend
    tier = case(
        type =~ 'microsoft.cache/redis', strcat('LEGACY_', tostring(properties.sku.name), '_RETIRE_2028'),
        type =~ 'microsoft.cache/redisenterprise', strcat('AMR_OR_ENT_', tostring(sku.name)),
        'AMR_DATABASE'
    ),
    minTls = tostring(properties.minimumTlsVersion),
    nonSslPort = tobool(properties.enableNonSslPort),
    clientProtocol = tostring(properties.clientProtocol),
    accessKeysDisabledLegacy = tobool(properties.disableAccessKeyAuthentication),
    accessKeysAuthAmr = tostring(properties.accessKeysAuthentication),
    publicAccess = tostring(properties.publicNetworkAccess),
    cmkUri = tostring(properties.encryption.customerManagedKeyEncryption.keyEncryptionKeyUrl)
| project subscriptionId, resourceGroup, type, name, location, tier, minTls, nonSslPort, clientProtocol, accessKeysDisabledLegacy, accessKeysAuthAmr, publicAccess, cmkUri
| order by type asc, subscriptionId asc
" --first 1000 -o table
```

### Step 1.2: Deep CLI Inspection of Legacy `az redis` & Modern `az redisenterprise`
```bash
#!/usr/bin/env bash
set -euo pipefail

# Ensure redisenterprise CLI extension is installed
az extension add --name redisenterprise --upgrade -y 2>/dev/null || true

echo "=== LEGACY AZURE CACHE FOR REDIS (RETIRING) ==="
az redis list --query "[].{
  RG:resourceGroup,
  Name:name,
  SKU:sku.name,
  MinTLS:minimumTlsVersion,
  NonSslPort6379:enableNonSslPort,
  DisableKeys:disableAccessKeyAuthentication,
  PublicAccess:publicNetworkAccess
}" -o table

echo "=== AZURE MANAGED REDIS / ENTERPRISE CLUSTERS ==="
az redisenterprise list --query "[].{
  RG:resourceGroup,
  Cluster:name,
  SKU:sku.name,
  MinTLS:minimumTlsVersion,
  CMK:encryption.customerManagedKeyEncryption.keyEncryptionKeyUrl || 'SMK',
  PublicAccess:publicNetworkAccess
}" -o table

echo "=== AZURE MANAGED REDIS DATABASES (PROTOCOL, ACCESS KEYS, PERSISTENCE) ==="
az redisenterprise list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG CL; do
  az redisenterprise database list -g "$RG" --cluster-name "$CL" --query "[].{
    Cluster:'$CL',
    DB:name,
    Protocol:clientProtocol,
    AccessKeysAuth:accessKeysAuthentication,
    RDB:persistence.rdbEnabled,
    AOF:persistence.aofEnabled,
    Port:port
  }" -o table
done
```

### Step 1.3: Probe Negotiated TLS Version & Test Entra Auth (`openssl` & `az`)
```bash
# 1. Test whether the endpoint negotiates TLS 1.3 (AMR port 10000; Legacy port 6380)
openssl s_client -connect "<cache-name>.eastus2.redis.azure.net:10000" -tls1_3 </dev/null \
  | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"

# 2. Test end-to-end Microsoft Entra ID connectivity on Azure Managed Redis
az redisenterprise test-connection \
  --resource-group "<RG>" \
  --name "<CLUSTER_NAME>" \
  --auth entra
```

### Step 1.4: CBOM Checklist
- [ ] Subscription, RG, Cache Name, Type (Retiring `Microsoft.Cache/redis` vs. `Azure Managed Redis`), SKU, Mosca Tier
- [ ] Retirement deadline flag (`March 31, 2027` for Enterprise/Flash; `September 30, 2028` for Basic/Std/Prem)
- [ ] Plaintext exposure (`enableNonSslPort=true` on legacy, or `clientProtocol=Plaintext` on AMR)
- [ ] `minimumTlsVersion` and client SDK TLS 1.3 capability
- [ ] Authentication state (`accessKeysAuthentication=Enabled/Disabled` or `disableAccessKeyAuthentication`)
- [ ] Public network access vs. Private Endpoint
- [ ] Persistence (`rdbEnabled` / `aofEnabled`) and CMK key type (`RSA-HSM` 4096 vs. `RSA` 2048 vs. SMK)
- [ ] Whether Tier-0 PII/tokens are cached in plaintext vs. client-side AES-256-GCM

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Gap | Failed Control | Severity | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| Running legacy Azure Cache for Redis (Basic/Standard/Premium/Enterprise) | `PQC-T1`, `PQC-A3` | **Critical (P0)** | Immediately harden legacy cache (`--enable-non-ssl-port false`, `--minimum-tls-version 1.2`, `--disable-access-keys true`, Private Endpoint), then **migrate to Azure Managed Redis (`Balanced`/`MemoryOptimized`)** before retirement (and for TLS 1.3 support). |
| Non-SSL port `6379` enabled or AMR `clientProtocol=Plaintext` | `PQC-T1` | **Critical (P0)** | Switch all clients to TLS port (`10000` on AMR; `6380` on legacy), then disable plaintext immediately. |
| Static access keys enabled (`--access-keys-auth Enabled`) | `PQC-I1` | **High (P1)** | Assign Entra ID Redis Access Policies to application Managed Identities, add Microsoft Entra token-refresh middleware (`Microsoft.Azure.StackExchangeRedis`, `redis-entraid` for Python/Java/Node), then set `--access-keys-auth Disabled`. |
| Persisted Tier-0/1 AMR cluster lacks CMK or uses `RSA` 2048 | `PQC-K1`, `PQC-R3` | **High (P1)** | Evaluate if persistence is actually needed (disable RDB/AOF for pure ephemeral caches!). If persistence is required, deploy AMR with `RSA-HSM` 4096-bit CMK + UAMI in Key Vault Premium / Managed HSM. |
| Public network access enabled | `PQC-T1`, `PQC-T4` | **Critical (P0)** | Deploy Private Endpoint (`privatelink.redis.azure.net` / `privatelink.redisenterprise.cache.azure.net`) and set `--public-network-access Disabled`. |
| Tier-0 PII/PHI cached in plaintext | `PQC-R4` | **High (P1)** | Wrap sensitive cache values in client-side **AES-256-GCM** envelope encryption prior to Redis `SET`. |

### Blast Radius & Compatibility Analysis
1. **Entra ID Token Expiration & Automatic Re-Authentication:**
   - Entra ID tokens expire every ~60 minutes. Unlike static passwords, standard Redis clients will disconnect or fail `AUTH` after 1 hour unless they use Microsoft's official Entra token-refresh extensions:
     - **.NET:** `Microsoft.Azure.StackExchangeRedis` (`ConfigureForAzureWithTokenCredentialAsync(new DefaultAzureCredential())`)
     - **Python:** `redis-entraid` (`create_from_default_azure_credential`) with `redis-py` 5.2+
     - **Java:** `azure-identity` + `Lettuce` / `Jedis` `EntraID` credential provider
     - **Node.js:** `@redis/entraid` with `node-redis` v4.7+
2. **Clustering Policy Shift When Migrating Basic/Standard to AMR:**
   - Azure Managed Redis defaults to **`OSSCluster`** or **`EnterpriseCluster`** policy (on port **10000**, not 6380!). Note that `EnterpriseCluster` simplifies migration for apps that cannot handle cluster-slot redirects or multi-key commands (`MGET`/`MSET` without hash tags `{key}`), while `OSSCluster` delivers maximum throughput. Test multi-key commands in Canary!
3. **CMK Configuration Constraint on AMR:**
   - CMK (`--key-encryption-key-url` + `--identity-type UserAssigned`) must be configured **at AMR cluster creation** (or via migration to a CMK-enabled cluster) and requires a **User-Assigned Managed Identity (UAMI)**—System-Assigned Managed Identity is not supported for AMR CMK.
4. **Go 1.24+ & OpenSSL 3.5+ Client PQC Bonus:**
   - Go 1.24+ (`go-redis`) and OpenSSL 3.5+ clients automatically advertise hybrid `X25519MLKEM768` in TLS 1.3 ClientHello; verify any intermediate Azure Firewall / NVA does not drop fragmented ~1.5 KB ClientHello packets (`PQC-T1`).

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Target Scope | Target Window | Key Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test Caches (Tier 2) | Weeks 1–2 | Provision canary Azure Managed Redis (`Balanced_B0`) with `--client-protocol Encrypted`, `--access-keys-auth Disabled`, Private Endpoint, and `RSA-HSM` 4096 CMK; test Entra token-refresh libraries and client-enforced TLS 1.3 (`SslProtocols.Tls13`). | 7-day soak test passing 60-min Entra token auto-refresh with zero disconnects; 100% TLS 1.3 verified. |
| **Wave 1 (Legacy Emergency Hardening)** | All Legacy `az redis` (Basic/Std/Prem) & Enterprise Tiers | Weeks 3–6 | Disable port 6379 (`--enable-non-ssl-port false`), enforce `--minimum-tls-version 1.2`, attach Private Endpoints, and schedule AMR migration well before **March 2027 (Enterprise)** and **Sept 2028 (Basic/Std/Prem)** retirements. | Zero plaintext port 6379 caches across entire Azure estate. |
| **Wave 2 (Tier 1 & 2 Prod Migration)** | Session stores, API/query caches, pub/sub brokers | Weeks 7–14 | Cut over workloads to Azure Managed Redis (`Balanced` / `MemoryOptimized`) with Entra ID RBAC (`--access-keys-auth Disabled`), Private Endpoint, client-enforced TLS 1.3, and persistence disabled (if ephemeral). | 100% migrated off retiring Enterprise tiers; zero static access keys. |
| **Wave 3 (Tier 0 Prod)** | Persisted / High-Sensitivity Caches (Financial/PHI/Auth sessions) | Weeks 15–20 (Q1 2027 baseline; Q2–Q4 2027 CMK & CLE) | Deploy Zone-Redundant AMR with `RSA-HSM` 4096 CMK (Key Vault Premium / Managed HSM), Entra-only auth, Private Endpoint, client-side AES-256-GCM payload encryption for Tier-0 values, and Azure Policy Deny. | Failover & key rotation tested; executive sign-off. |

### Maintenance Windows & Rollback Plan
- **Cache Migration Strategy (Cache-Aside / Warm-Up):** Most Redis workloads are ephemeral caches and can switch cleanly via blue/green endpoint cutover in App Config / Key Vault (expect a brief 2–5 minute cache cold-start spike on origin databases—pre-warm hot keys or shift traffic gradually via canary pods). For persisted caches, export/import RDB or use Active Geo-Replication where applicable.
- **Instant Rollback:**
  - **Access Keys:** If an unmapped microservice fails after disabling access keys on AMR:
    ```bash
    az redisenterprise database update \
      -g "<RG>" --cluster-name "<CLUSTER>" \
      --access-keys-auth Enabled
    ```
  - **AMR Cutover:** Keep the legacy cache read-ready for 24 hours; revert the connection endpoint string if critical regressions surface.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Provision Hardened Azure Managed Redis (`az redisenterprise`) with CMK & Entra-Only Auth
```bash
az extension add --name redisenterprise --upgrade -y

RG="rg-data-prod"
LOC="eastus2"
KV="kv-pqc-prod-01"
KEY_NAME="amr-cmk-rsa4096"
UAMI="uami-amr-cmk-prod"
CLUSTER="amr-prod-core-01"

# 1. Create HSM-backed RSA-4096 key in Key Vault Premium / Managed HSM
az keyvault key create --vault-name "$KV" --name "$KEY_NAME" \
  --kty RSA-HSM --size 4096 --ops wrapKey unwrapKey

KID=$(az keyvault key show --vault-name "$KV" --name "$KEY_NAME" --query "key.kid" -o tsv)

# 2. Create User-Assigned Managed Identity (required for AMR CMK) & grant Key Vault RBAC
UAMI_ID=$(az identity create -g "$RG" -n "$UAMI" --query id -o tsv)
UAMI_PRINCIPAL=$(az identity show -g "$RG" -n "$UAMI" --query principalId -o tsv)
KV_ID=$(az keyvault show -g "$RG" -n "$KV" --query id -o tsv)

az role assignment create \
  --assignee-object-id "$UAMI_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Crypto Service Encryption User" \
  --scope "$KV_ID"

# 3. Create Azure Managed Redis cluster (Balanced_B5, TLS 1.2 floor + native TLS 1.3, CMK, HA)
az redisenterprise create \
  --resource-group "$RG" \
  --cluster-name "$CLUSTER" \
  --location "$LOC" \
  --sku "Balanced_B5" \
  --high-availability Enabled \
  --minimum-tls-version "1.2" \
  --identity-type UserAssigned \
  --assigned-identities "$UAMI_ID" \
  --key-encryption-key-url "$KID" \
  --key-encryption-identity-type userAssignedIdentity \
  --user-assigned-identity-resource-id "$UAMI_ID" \
  --no-database

# 4. Create the Encrypted, Entra-Only Database (NO plaintext, NO static access keys!)
#    Omit --persistence for pure ephemeral caches; enable RDB/AOF ONLY when required
az redisenterprise database create \
  --resource-group "$RG" \
  --cluster-name "$CLUSTER" \
  --client-protocol Encrypted \
  --clustering-policy EnterpriseCluster \
  --eviction-policy VolatileLRU \
  --access-keys-auth Disabled \
  --persistence rdb-enabled=false aof-enabled=false

# 5. Disable Public Network Access (after attaching Private Endpoint)
az redisenterprise update -g "$RG" --cluster-name "$CLUSTER" \
  --public-network-access Disabled
```

### Task 4.2: Assign Microsoft Entra ID Access Policy to Application Managed Identity (`PQC-I1`)
```bash
APP_MI_OBJECT_ID="<APP_MANAGED_IDENTITY_OBJECT_ID>"

# Grant least-privilege Data Contributor (or Data Reader / Data Owner) policy on AMR database
az redisenterprise database access-policy-assignment create \
  --resource-group "$RG" \
  --cluster-name "$CLUSTER" \
  --access-policy-assignment-name "app-core-mi-contrib" \
  --access-policy-name "default" \
  --object-id "$APP_MI_OBJECT_ID"
```

### Task 4.3: Emergency Hardening for Legacy Azure Cache for Redis (While Migrating to AMR)
```bash
LEGACY_CACHE="redis-legacy-prod-01"

# Immediately block plaintext port 6379, enforce TLS 1.2 floor, disable public access & access keys
az redis update \
  --resource-group "$RG" \
  --name "$LEGACY_CACHE" \
  --set enableNonSslPort=false minimumTlsVersion=1.2 publicNetworkAccess=Disabled disableAccessKeyAuthentication=true
```

### Task 4.4: Enforce Client-Side TLS 1.3 & Entra Token Refresh (`PQC-T1`, `PQC-T2`, `PQC-I1`)
- **.NET (`StackExchange.Redis` 2.8+ + `Microsoft.Azure.StackExchangeRedis`):**
  ```csharp
  var options = ConfigurationOptions.Parse("amr-prod-core-01.eastus2.redis.azure.net:10000");
  options.Ssl = true;
  options.SslProtocols = System.Security.Authentication.SslProtocols.Tls13; // Enforces TLS 1.3 client-side!
  options.AbortOnConnectFail = true;
  await options.ConfigureForAzureWithTokenCredentialAsync(new DefaultAzureCredential());
  var muxer = await ConnectionMultiplexer.ConnectAsync(options);
  ```
- **Python (`redis-py` 5.2+ + `redis-entraid`):**
  ```python
  import ssl, redis
  from redis_entraid.cred_provider import create_from_default_azure_credential

  cred_provider = create_from_default_azure_credential(
      ("https://redis.azure.com/.default",)
  )
  client = redis.Redis(
      host="amr-prod-core-01.eastus2.redis.azure.net",
      port=10000,
      ssl=True,
      ssl_min_version=ssl.TLSVersion.TLSv1_3,  # Enforces TLS 1.3!
      ssl_cert_reqs="required",
      credential_provider=cred_provider,
  )
  ```

### Task 4.5: Azure Policy Enforcement (Bicep Snippet)
```bicep
resource amrDisableAccessKeys 'Microsoft.Authorization/policyDefinitions@2023-04-01' = {
  name: 'deny-amr-plaintext-or-access-keys-pqc'
  properties: {
    displayName: 'PQC-T1/I1: Deny Azure Managed Redis databases with Plaintext protocol or Access Keys enabled'
    policyType: 'Custom'
    mode: 'All'
    policyRule: {
      if: {
        allOf: [
          { field: 'type', equals: 'Microsoft.Cache/redisEnterprise/databases' }
          {
            anyOf: [
              { field: 'Microsoft.Cache/redisEnterprise/databases/clientProtocol', notEquals: 'Encrypted' }
              { field: 'Microsoft.Cache/redisEnterprise/databases/accessKeysAuthentication', notEquals: 'Disabled' }
            ]
          }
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
# 1. Verify AMR cluster & database posture
az redisenterprise show -g "$RG" --cluster-name "$CLUSTER" \
  --query "{sku:sku.name, minTls:minimumTlsVersion, publicAccess:publicNetworkAccess, cmk:encryption.customerManagedKeyEncryption.keyEncryptionKeyUrl}" -o table

az redisenterprise database show -g "$RG" --cluster-name "$CLUSTER" \
  --query "{protocol:clientProtocol, accessKeys:accessKeysAuthentication, rdb:persistence.rdbEnabled, aof:persistence.aofEnabled, port:port}" -o table

# 2. Verify Entra ID connectivity end-to-end
az redisenterprise test-connection -g "$RG" --name "$CLUSTER" --auth entra

# 3. Verify TLS 1.3 handshake and strict certificate validation (from inside VNet)
openssl s_client -connect "${CLUSTER}.eastus2.redis.azure.net:10000" -tls1_3 </dev/null \
  | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"
# Expected: Protocol: TLSv1.3, Cipher: TLS_AES_256_GCM_SHA384 (or TLS_AES_128_GCM_SHA256), Verify return code: 0 (ok)
```

---

## 7. Database User & Application Team FAQ

1. **Why do we have to migrate from Azure Cache for Redis (Basic/Standard/Premium) to Azure Managed Redis?**  
   Two mandatory drivers: (a) Microsoft is **retiring** legacy Enterprise/Flash tiers on **March 31, 2027** and Basic/Standard/Premium tiers on **September 30, 2028**, and (b) legacy Basic/Standard/Premium tiers **cannot negotiate TLS 1.3** (`NON-COMPLIANT` under `PQC-T1`), whereas Azure Managed Redis natively supports TLS 1.3, Entra ID RBAC, and Key Vault CMK.
2. **Why is `--minimum-tls-version` set to `"1.2"` on Azure Managed Redis if we require TLS 1.3?**  
   Azure Managed Redis natively supports TLS 1.3 today, but Azure's ARM control-plane `--minimum-tls-version` toggle currently accepts `"1.2"` as its highest value. To meet `PQC-T1` (`TRANSITIONAL` bridge), we enforce **TLS 1.3 on the client side** (`SslProtocols.Tls13` / `ssl.TLSVersion.TLSv1_3`) and isolate the cluster behind a **Private Endpoint**.
3. **Our legacy app connects on port `6379`—what changes when we move to Azure Managed Redis?**  
   Port `6379` is unencrypted plaintext and strictly banned (`PQC-T1`). Azure Managed Redis listens on **port `10000`** with mandatory TLS (`--client-protocol Encrypted`). Update both the hostname (`*.redis.azure.net`), port (`10000`), and `ssl=true` in your application configuration.
4. **Will disabling Access Keys (`--access-keys-auth Disabled`) break our app every hour when Entra tokens expire?**  
   Only if you pass a one-time static token manually! Use Microsoft's official token-refresh packages (`Microsoft.Azure.StackExchangeRedis`, `redis-entraid`, `@redis/entraid`), which proactively refresh Entra OAuth2 tokens in the background and re-authenticate connections seamlessly before the 60-minute expiry.
5. **Do we need CMK if our Redis cache only stores ephemeral 5-minute API responses?**  
   If RDB and AOF persistence are **disabled** (`rdb-enabled=false aof-enabled=false`) and the cache holds Tier-2 ephemeral data, zero cache data is written to disk and Service-Managed AES-256 disk encryption is sufficient. Enable `RSA-HSM` 4096 CMK for **persisted** Tier-0/1 caches—and encrypt any Tier-0 PII client-side with AES-256-GCM before caching (`PQC-R4`).
6. **What happens to Redis memory usage when we start caching PQC certificates, JWKS, or `ML-DSA` tokens?**  
   PQC signatures and certificate chains are 5x–15x larger than classical ECDSA/RSA equivalents (`PQC-A2`). Before caching PQC tokens or cert chains, audit peak key value sizes and confirm your AMR SKU (`Balanced_B*` / `MemoryOptimized_M*`) has $\ge$ 30% memory headroom to prevent premature LRU evictions.
7. **Should we consider self-managed Valkey on AKS instead of Azure Managed Redis for immediate hybrid `ML-KEM`?**  
   For Tier-0 workloads requiring immediate hybrid `X25519MLKEM768` TLS 1.3 termination today (OpenSSL 3.5+ before Microsoft QSP enables it on AMR), self-managed **Valkey 8.1+** on AKS/Linux is an approved option—provided your team accepts full OS/patching/HA operational ownership. See [SOP: Valkey (Self-Managed / Open-Source)](../enterprise/valkey.md) for details.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Valkey (Self-Managed / Open-Source)](../enterprise/valkey.md)
- [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](../gcp/memorystore.md)
- [SOP: Azure Database for PostgreSQL (Flexible Server)](postgresql.md)
- [SOP: Azure Database for MySQL (Flexible Server)](mysql.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Azure Cosmos DB](cosmos-db.md)
