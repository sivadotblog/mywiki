---
type: Runbook
title: "SOP: Azure Database for PostgreSQL (Flexible Server) — Post-Quantum Cryptography (PQC) Migration"
description: "All Azure Database for PostgreSQL – Flexible Server instances (Burstable, General Purpose, Memory Optimized, and Elastic Clusters / Citus workloads) across Dev, QA, Staging, and Production subscriptions. *(Note."
tags: [pqc, security, cryptography, sop, azure, postgresql, flexible-server, tls-1.3, key-vault, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Azure Database for PostgreSQL (Flexible Server) — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-DATA-PQC-AZ-PG-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** All Azure Database for PostgreSQL – Flexible Server instances (Burstable, General Purpose, Memory Optimized, and Elastic Clusters / Citus workloads) across Dev, QA, Staging, and Production subscriptions. *(Note: Azure Database for PostgreSQL – Single Server is retired; any residual Single Server workloads are automatically `NON-COMPLIANT` and must migrate to Flexible Server immediately.)*

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Azure Database for PostgreSQL Flexible Server runs managed PostgreSQL engines (PostgreSQL 14–17+) on Azure Linux compute backed by Azure Premium SSD / Premium SSD v2 storage and Azure Key Vault / Managed HSM integration.

### Shared Responsibility Matrix (PQC Scope)

| Layer | Cryptographic Mechanism | Microsoft (Azure) Owns | Customer (Data Platform Team) Owns |
| :--- | :--- | :--- | :--- |
| **Client-to-Server Transit** | TLS 1.3 (`ssl_min_protocol_version=TLSv1.3`), DigiCert / Microsoft Root CA server certs | Server-side TLS stack (OpenSSL / SymCrypt-OpenSSL), server cert rotation, future hybrid `X25519MLKEM768` rollout under QSP | Setting `require_secure_transport=on` & `ssl_min_protocol_version=TLSv1.3`, Private Endpoint / VNet injection, client driver upgrades (`libpq`, JDBC, Npgsql), enforcing `sslmode=verify-full` |
| **East-West / Replication** | HA standby sync, Read Replicas, Logical Replication | Managed HA standby & managed read-replica encrypted transport inside Azure backbone | Securing customer-managed logical replication slots/subscriptions (`sslmode=verify-full` + TLS 1.3) and cross-region Private Link / VNet peering |
| **Data at Rest & Backups** | AES-256 storage & backup encryption (FIPS 140-2/3 validated) | Underlying Azure Storage AES-256 encryption (SMK) and double encryption infrastructure | Provisioning CMK at server creation time (`RSA-HSM` 4096-bit in Key Vault Premium / Managed HSM), auto-rotation via versionless URI, encrypting `pg_dump` / custom exports |
| **Authentication & Identity** | Microsoft Entra ID (OIDC/OAuth2) & `scram-sha-256` | Entra ID token issuance, QSP migration of Entra signing keys to `ML-DSA` | Disabling legacy `md5` password hashing, enforcing `password_encryption=scram-sha-256`, migrating to Entra-only auth (`--password-auth Disabled`), eliminating shared static roles |
| **Column / App Encryption** | Client-side AEAD / `pgcrypto` | N/A | Application-layer AES-256-GCM encryption for Tier-0 multi-decade secrets; removing any legacy RSA/PGP `pgcrypto` usage |

### December 2026 Microsoft PQC Readiness Snapshot
- **Microsoft Quantum Safe Program (QSP 2029):** Microsoft accelerated its corporate QSP deadline from 2033 to **2029** under the Secure Future Initiative (SFI). Core crypto library **SymCrypt** (and **SymCrypt-OpenSSL** on Azure Linux) already implements NIST FIPS 203 (`ML-KEM`) and FIPS 204 (`ML-DSA`) with hybrid TLS 1.3 (`X25519MLKEM768`) rolling out progressively across Azure endpoints.
- **PostgreSQL Flexible Server TLS 1.3:** **Natively enforceable today** via `ssl_min_protocol_version=TLSv1.3`. However, server-side hybrid `ML-KEM` key exchange on the PostgreSQL gateway/endpoint is pending Azure PaaS rollout; enforcing TLS 1.3 + Private Endpoint/VNet Injection places `PQC-T1` in approved **`TRANSITIONAL`** status until Microsoft enables hybrid `ML-KEM` on the endpoint.
- **Key Vault CMK Reality (`oct-HSM` vs. `RSA-HSM`):** Unlike Azure SQL Database (which supports GA symmetric `oct-HSM` AES-256 CMK for TDE), **Azure Database for PostgreSQL Flexible Server currently accepts only asymmetric `RSA` / `RSA-HSM` keys (2048, 3072, or 4096-bit)** in Azure Key Vault / Managed HSM (`oct-HSM` is not supported). Additionally, **CMK can only be enabled at server creation time** (cannot be toggled in-place on an existing service-managed server). Configuring `RSA-HSM` 4096-bit with versionless auto-rotation achieves approved **`TRANSITIONAL`** status for `PQC-K1` pending Microsoft QSP symmetric/`ML-KEM` KEK support.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC State) | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT (Remediation Required) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | `require_secure_transport=on`, `ssl_min_protocol_version=TLSv1.3` **AND** hybrid `X25519MLKEM768` negotiated (once Azure PaaS enables QSP hybrid KEX). | `require_secure_transport=on` + `ssl_min_protocol_version=TLSv1.3` enforced + Private Access (VNet injection) or Private Endpoint (`publicNetworkAccess=Disabled`) + QSP 2029 milestone tracked. | `require_secure_transport=off`, `ssl_min_protocol_version=TLSv1.2`, or public internet access with TLS 1.2 clients. |
| **PQC-T2** | **Certificate Validation** | All clients/drivers enforce `sslmode=verify-full` with pinned DigiCert Global Root G2 / Microsoft RSA Root CA 2017 bundle. | Same as Compliant (no transitional exception for MitM bypass). | `sslmode=disable`, `allow`, `prefer`, `require`, or `verify-ca` (skips hostname check); JDBC `sslmode=require` or `NonValidatingFactory`. |
| **PQC-T3** | **Client Drivers & SDKs** | `libpq` 17+ / OpenSSL 3.5+, Npgsql 9+ (.NET 9/10 on WS2025/OpenSSL 3.5), pgJDBC 42.7+ on JDK 24+ negotiating hybrid `ML-KEM`. | `libpq` 16+, pgJDBC 42.7+ on JDK 21+, Npgsql 8+, `psycopg` 3.2+ (`OpenSSL 3.x`) verified negotiating TLS 1.3 with `verify-full`. | Legacy `libpq` < 14 (OpenSSL 1.1.1 EOL), old `psycopg2` static wheels, JDBC < 42.3 on JDK 8/11 without TLS 1.3, EOL ODBC drivers. |
| **PQC-T4** | **East-West & Replication** | Managed HA/Read Replicas + Logical Replication over hybrid PQC TLS 1.3 on private VNet/Private Link. | Managed HA/Read Replicas + Logical Replication enforcing `TLSv1.3` + `sslmode=verify-full` across private VNet peering / Private Link (zero public ingress). | Logical replication (`pglogical` / native publication-subscription) running over plaintext or TLS 1.2 over public endpoints. |
| **PQC-T5** | **External B2B Feeds** | SFTP (`mlkem768x25519-sha256`) or direct Azure Storage/Private Link ingestion with TLS 1.3; zero RSA PGP files. | Modern ECDH SFTP / Azure Data Factory TLS 1.3 staging with short TTL and migration plan away from PGP. | `COPY` / ETL pipelines ingesting RSA-2048 PGP-encrypted flat files or FTPS over TLS 1.2. |
| **PQC-R1** | **Storage & Disk Cipher** | Azure Storage AES-256 (FIPS 140-3) across data volumes, WAL, temp/spill space, and geo-redundant backups. | None — AES-256 is natively enabled on all Flexible Servers. | Any legacy self-hosted/unencrypted disk mounts or unencrypted external temp exports. |
| **PQC-R2** | **Hashing & Passwords** | `password_encryption=scram-sha-256` (or passwordless Entra ID only); zero `md5` hashes in `pg_authid`; SHA-384/512 for application integrity digests. | `scram-sha-256` for remaining local break-glass/service roles while migrating to Entra ID. | `password_encryption=md5`, any active role in `pg_authid` starting with `md5`, or `pgcrypto` using `md5()`/`sha1()`. |
| **PQC-R3** | **Backups & Archives** | Managed AES-256 automated backups + CMK; long-term logical dumps (`pg_dump`) encrypted with AES-256 + symmetric KMS / `ML-KEM` in Immutable Blob WORM storage. | Managed AES-256 backups with `RSA-HSM` 4096 CMK inside Azure Key Vault / Managed HSM + Immutable Blob archive with re-wrap plan. | Unencrypted `.sql`/`.dump` files in Blob Storage, RSA-2048-wrapped cold archives, or mutable backup containers. |
| **PQC-R4** | **Column / App Encryption** | Tier-0 PII/PHI encrypted client-side with AES-256-GCM wrapped by Managed HSM `oct-HSM` AES-256 KEK or `ML-KEM`. | Client-side AES-256-GCM with `RSA-HSM` 4096 KEK inside Key Vault Managed HSM queued for KEK swap. | Direct `pgp_pub_encrypt()` (RSA/ElGamal) inside `pgcrypto`, AES-128 column encryption, or plaintext Tier-0 regulated data where CLE is mandated. |
| **PQC-K1** | **KEK Wrapping (CMK)** | Symmetric 256-bit AES (`oct-HSM`) or `ML-KEM` CMK wrapping (pending Azure PostgreSQL Flexible Server support). | **Tier 0/1:** `RSA-HSM` **4096-bit** (or 3072-bit min) CMK in Azure Key Vault Premium / Managed HSM with versionless URI + UAMI. **Tier 2:** Azure Service-Managed Key (SMK). | `RSA` 2048-bit CMK, software-only RSA keys for Tier 0, shared keys across Prod/Non-Prod, or Key Vault without purge protection. |
| **PQC-K2** | **KMS / HSM Readiness** | Azure Key Vault Managed HSM (FIPS 140-3 Level 3) with PQC firmware roadmap (Microsoft QSP 2029). | Azure Key Vault Premium (`RSA-HSM`, FIPS 140-3 Level 2/3) with documented QSP 2029 migration track. | Standard software Key Vault for Tier-0 CMK, or exported PEM key material stored on app VMs. |
| **PQC-K3** | **Key Rotation & Re-Wrap** | Automated Key Vault rotation policy ($\le$ 365 days; $\le$ 90 days Tier-0) + versionless CMK URI auto-picked up by Flexible Server; tested PITR restore. | Semi-automated annual rotation via `az postgres flexible-server update` with tested restore runbook. | Never-rotated CMKs, pinned versioned key URI without rotation workflow, or untested DR restore. |
| **PQC-K4** | **BYOK Import Path** | HSM-to-HSM AES-KWP or `ML-KEM` key transfer into Managed HSM. | Offline RSA-4096 OAEP-SHA256 BYOK ceremony into Azure Key Vault Premium / Managed HSM. | Key material transferred over TLS 1.2/email, RSA-2048 BYOK wrapper, or reused across environments. |
| **PQC-I1** | **Database Authentication** | Microsoft Entra ID authentication enabled (`--active-directory-auth Enabled`, `--password-auth Disabled`) using Managed Identities (UAMI/SAMI) for apps. | Entra ID enabled alongside `scram-sha-256` local break-glass admin with strict Key Vault rotation ($\le$ 90 days). | Local password-only auth with static credentials, `md5` passwords, or shared DBA accounts. |
| **PQC-I2** | **PKI & Certificates** | Automated short-lived certs ($\le$ 90 days) and client trust bundles updated via OS/container base images; ready for `ML-DSA` root/leaf certs. | Automated CA trust-store refresh pipelines (`ca-certificates` / Java `cacerts`) verified against DigiCert G2 & Microsoft RSA Root CA 2017. | Hard-coded pinned leaf certs in apps or static 5-year self-signed CA bundles. |
| **PQC-I3** | **Artifacts & Drivers** | Verified signed container images, Helm charts, Flyway/Liquibase migrations, and verified `libpq`/JDBC driver checksums. | Automated CI/CD container signing (ECDSA P-384 / Notation) ready for `ML-DSA` swap. | Unverified third-party JDBC/ODBC binaries or unsigned database migration containers. |
| **PQC-I4** | **Audit Logs** | `pgaudit` + PostgreSQL diagnostic logs streamed to Azure Monitor / Immutable Blob Storage (WORM) with SHA-256/384 integrity. | Diagnostic logs exported to WORM-locked Blob Storage with retention matching compliance SLA. | Audit logging disabled (`pgaudit` off) or logs stored only on ephemeral local server storage. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | Connection strings externalized in Key Vault / App Configuration; automated CBOM via Azure Resource Graph + CI. | Quarterly Resource Graph CBOM export; partial config externalization. | Hard-coded `sslmode=prefer` or legacy cipher strings in app code/ORMs. |
| **PQC-A2** | **Schema & Buffer Sizing** | Columns storing public keys, X.509 certs, JWK/JWTs, or digital signatures sized as `TEXT` or `BYTEA` ($\ge$ 16 KB capacity). | Schema audited and ticketed for expansion before `ML-DSA`/`SLH-DSA` rollout. | Fixed `VARCHAR(512)` / `VARCHAR(2048)` columns storing certs or signatures (will truncate 3.3 KB `ML-DSA-65` sigs and 15+ KB cert chains). |
| **PQC-A3** | **Vendor Governance** | Microsoft QSP 2029 milestones tracked quarterly; third-party PG extensions & BI connectors vetted for TLS 1.3 + PQC roadmap. | Key BI/ETL connector vendors queried on OpenSSL 3.5 / PQC timelines. | Deploying EOL BI connectors or unmaintained PG extensions blocking TLS 1.3. |

---

## 3. Phase 1: Discovery (How to Identify)

### Step 1.1: Fleet-Wide Discovery via Azure Resource Graph (KQL)
Run this query across all subscriptions to inventory every PostgreSQL Flexible Server (and flag any retired Single Servers), checking networking, CMK, authentication, and high availability:

```bash
az graph query -q "
Resources
| where type in~ ('microsoft.dbforpostgresql/flexibleservers', 'microsoft.dbforpostgresql/servers')
| extend
    engineType = iff(type =~ 'microsoft.dbforpostgresql/servers', 'SINGLE_SERVER_RETIRED', 'FLEXIBLE_SERVER'),
    pgVersion = tostring(properties.version),
    publicAccess = tostring(properties.network.publicNetworkAccess),
    delegatedSubnet = tostring(properties.network.delegatedSubnetResourceId),
    cmkType = tostring(properties.dataEncryption.type),
    cmkKeyUri = tostring(properties.dataEncryption.primaryKeyURI),
    entraAuth = tostring(properties.authConfig.activeDirectoryAuth),
    passwordAuth = tostring(properties.authConfig.passwordAuth)
| project subscriptionId, resourceGroup, name, location, engineType, pgVersion, publicAccess, delegatedSubnet, cmkType, cmkKeyUri, entraAuth, passwordAuth
| order by engineType desc, subscriptionId asc
" --first 1000 -o table
```

### Step 1.2: Audit Server-Level TLS & Password Parameters (`az` CLI)
Azure Resource Graph does not store nested PostgreSQL configuration parameters. Iterate across all Flexible Servers to pull `require_secure_transport`, `ssl_min_protocol_version`, `password_encryption`, and `pgaudit.log`:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Subscription,ResourceGroup,Server,require_secure_transport,ssl_min_protocol_version,password_encryption,pgaudit_log" > pg_cbom_params.csv

az postgres flexible-server list --query "[].{rg:resourceGroup,name:name}" -o tsv | while read -r RG SRV; do
  REQ_TLS=$(az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name require_secure_transport --query value -o tsv)
  MIN_TLS=$(az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name ssl_min_protocol_version --query value -o tsv)
  PWD_ENC=$(az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name password_encryption --query value -o tsv)
  PGAUDIT=$(az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name pgaudit.log --query value -o tsv 2>/dev/null || echo "unset")
  SUB=$(az account show --query id -o tsv)
  echo "$SUB,$RG,$SRV,$REQ_TLS,$MIN_TLS,$PWD_ENC,$PGAUDIT" >> pg_cbom_params.csv
done

column -t -s, pg_cbom_params.csv
```

### Step 1.3: Inspect Key Vault CMK Key Type & Size
For every server where `cmkType == "AzureKeyVault"`, verify the Key Vault key is `RSA-HSM` and $\ge$ 3072 bits (target 4096-bit) with auto-rotation enabled:

```bash
az keyvault key show --id "<CMK_KEY_URI>" \
  --query "{kty:key.kty, keySize:key.n, enabled:attributes.enabled, expires:attributes.exp}" -o json

# Check exact key size and rotation policy
az keyvault key show --vault-name "<VAULT_NAME>" --name "<KEY_NAME>" \
  --query "{name:name, kty:key.kty, ops:key.keyOps}" -o table

az keyvault key rotation-policy show --vault-name "<VAULT_NAME>" --name "<KEY_NAME>" -o json
```

### Step 1.4: In-Database Telemetry (Live Sessions, Password Hashes & PQC Schema Sizing)
Connect to each database as an admin and run these three discovery queries:

```sql
-- 1. Identify active clients using plaintext or TLS 1.2 (Non-Compliant)
SELECT
    a.usename,
    a.application_name,
    a.client_addr,
    s.ssl,
    s.version AS tls_version,
    s.cipher,
    s.bits,
    count(*) AS session_count
FROM pg_stat_ssl s
JOIN pg_stat_activity a ON s.pid = a.pid
WHERE a.backend_type = 'client backend'
GROUP BY 1, 2, 3, 4, 5, 6, 7
ORDER BY s.ssl ASC, s.version ASC, session_count DESC;

-- 2. Flag legacy MD5 password hashes (PQC-R2 / PQC-I1 Non-Compliant)
SELECT
    rolname,
    CASE
        WHEN rolpassword IS NULL THEN 'NO_PASSWORD_OR_ENTRA'
        WHEN rolpassword LIKE 'SCRAM-SHA-256$%' THEN 'COMPLIANT_SCRAM_SHA256'
        WHEN rolpassword LIKE 'md5%' THEN 'NON_COMPLIANT_MD5'
        ELSE 'UNKNOWN_REVIEW'
    END AS password_hash_status
FROM pg_authid
WHERE rolcanlogin = true
ORDER BY password_hash_status, rolname;

-- 3. Schema Audit for PQC-A2: Find small columns likely storing certs, keys, or signatures
SELECT
    table_schema,
    table_name,
    column_name,
    data_type,
    character_maximum_length
FROM information_schema.columns
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
  AND (
      column_name ~* '(cert|pubkey|public_key|signature|sig|jwks|x509|pem|token_sig)'
  )
  AND data_type IN ('character varying', 'character')
  AND (character_maximum_length IS NOT NULL AND character_maximum_length < 16384)
ORDER BY table_schema, table_name;
```

### Step 1.5: CBOM Checklist
Record the following per server in the enterprise Cryptographic Bill of Materials (CBOM):
- [ ] Subscription, RG, Server Name, Mosca Tier (Tier 0 / 1 / 2), PostgreSQL Major Version
- [ ] Network exposure (`publicNetworkAccess`, VNet Injection vs. Private Endpoint)
- [ ] `require_secure_transport` & `ssl_min_protocol_version` values
- [ ] Distinct client `application_name` + driver version + observed `pg_stat_ssl.version`
- [ ] CMK status (`ServiceManaged` vs. `AzureKeyVault`), Key Vault SKU (Standard/Premium/Managed HSM), key type (`RSA` vs. `RSA-HSM`), key size (2048/3072/4096), versionless URI usage
- [ ] Auth posture (`activeDirectoryAuth`, `passwordAuth`, count of `md5` roles)
- [ ] Any `pgcrypto` asymmetric calls or small cert/signature columns (`PQC-A2`)

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Gap | Failed Control | Severity | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| `require_secure_transport=off` or `ssl_min_protocol_version=TLSv1.2` | `PQC-T1` | **Critical (P0)** | Upgrade TLS 1.2 clients first (using `pg_stat_ssl` audit), then enforce `require_secure_transport=on` and `ssl_min_protocol_version=TLSv1.3`. |
| Clients connecting with `sslmode=require` or `prefer` | `PQC-T2` | **High (P1)** | Update connection strings to `sslmode=verify-full` and deploy trusted CA bundle (`DigiCertGlobalRootG2.crt.pem` + `MicrosoftRSARootCertificateAuthority2017.crt.pem`). |
| Existing Tier-0/1 server on `ServiceManaged` keys (no CMK) | `PQC-K1` | **High (P1)** | **Architectural Caveat:** CMK cannot be added in-place on Flexible Server. Provision a new CMK-enabled Flexible Server (`RSA-HSM` 4096-bit, UAMI, versionless URI) and migrate via Azure Database Migration Service (DMS) / Logical Replication or PITR-to-new-server (if supported for CMK) with minimal cutover downtime. |
| Existing CMK using `RSA` 2048-bit or pinned versioned key URI | `PQC-K1`, `PQC-K3` | **High (P1)** | Create a new `RSA-HSM` 4096-bit key in Key Vault Premium / Managed HSM with auto-rotation policy and run `az postgres flexible-server update --identity <uami> --key <versionless-uri>`. |
| Active roles with `md5` hashes in `pg_authid` | `PQC-R2`, `PQC-I1` | **High (P1)** | Set `password_encryption=scram-sha-256`, rotate all `md5` passwords (`ALTER ROLE ... WITH PASSWORD ...`), and migrate workloads to Microsoft Entra ID Managed Identities. |
| Public network access enabled (`publicNetworkAccess=Enabled`) | `PQC-T1`, `PQC-T4` | **Critical (P0)** | Deploy Private Endpoint (or migrate to VNet-Injected Flexible Server) and disable public network access. |

### Blast Radius & Compatibility Analysis
1. **Driver Breakage on `TLSv1.3` Cutover:**
   - **Python (`psycopg2-binary` < 2.9.9):** Older precompiled wheels bundle OpenSSL 1.1.1 or older `libpq` that may fail TLS 1.3 or `scram-sha-256`. Migrate to **`psycopg` 3.2+** or rebuild against OpenSSL 3.0+/3.5+.
   - **Java (pgJDBC < 42.3 / JDK 8):** JDK 8 builds before `8u261` lack TLS 1.3. Require **JDK 21 LTS (or 24+)** + **pgJDBC 42.7.4+** with `sslmode=verify-full`.
   - **.NET (Npgsql < 7.0 on .NET Framework 4.x):** Windows Server 2019 Schannel does not support TLS 1.3; workloads must run on **Windows Server 2022/2025** or **Azure Linux** with **.NET 8/9 + Npgsql 8+/9+**.
   - **Power BI / ADF / Informatica / Tableau:** Confirm Integration Runtime (SHIR) OS is Windows Server 2022+ (TLS 1.3 enabled in Schannel) and PostgreSQL ODBC driver is `psqlODBC` 16+.
2. **Hostname Verification Breakage (`sslmode=verify-full`):**
   - Apps connecting via **IP address** or **custom CNAME DNS alias** (e.g., `db.corp.internal` pointing to `myserver.postgres.database.azure.com`) will **fail `verify-full`** because the Azure server certificate SAN only matches `*.postgres.database.azure.com`! Fix: always connect via the Azure FQDN (resolved privately via `privatelink.postgres.database.azure.com` Private DNS Zone).
3. **CMK Availability Risk:**
   - Revoking Key Vault permissions or deleting the CMK renders the Flexible Server **inaccessible** within ~15 minutes. Always enable Key Vault **soft-delete** and **purge protection** (`--enable-purge-protection true`), and implement Azure Resource Locks (`CanNotDelete`) on the Key Vault and UAMI.
4. **Compensating Controls (for `TRANSITIONAL` Bridge State):**
   - While awaiting Azure PaaS hybrid `X25519MLKEM768` and symmetric/`ML-KEM` CMK GA: mandate **Private Endpoint / VNet Injection** (eliminating internet HNDL interception), **TLS 1.3 strict**, **Entra ID passwordless auth**, and **client-side AES-256-GCM encryption** for Tier-0 columns with >10-year sensitivity.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan (Aligned to Mosca Tiers)

| Wave | Target Scope | Target Window | Key Changes | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/Test Flexible Servers (Tier 2) | Weeks 1–2 | Enforce `TLSv1.3`, `scram-sha-256`, `sslmode=verify-full`, test `RSA-HSM` 4096 CMK + UAMI + Private Endpoint; test all app drivers & BI tools. | 0 TLS 1.2 sessions in `pg_stat_ssl` for 7 days; automated integration tests green. |
| **Wave 1 (Pre-Prod)** | Staging / UAT & Tier-2 Prod | Weeks 3–6 | Roll out driver updates, Entra ID Managed Identity auth, `TLSv1.3` enforcement, and Azure Policy audit mode. | 100% driver inventory verified on TLS 1.3; zero `md5` logins. |
| **Wave 2 (Tier 1 Prod)** | Enterprise CRM/ERP/Operational DBs (3–10 yr shelf life) | Weeks 7–14 | Enforce `TLSv1.3` + Private Endpoint; rotate CMKs to `RSA-HSM` 4096; schedule blue/green migration for any non-CMK servers. | All Tier-1 servers verified `TRANSITIONAL` (bridge-compliant) with zero findings. |
| **Wave 3 (Tier 0 Prod)** | Regulated PII/PHI/Financial Crown Jewels ($\ge$ 10 yr shelf life) | Weeks 15–20 (Complete by Q1 2027 baseline; Q2–Q4 2027 KEK hardening) | Blue/green migration to CMK (`RSA-HSM` 4096 Managed HSM) + Private Endpoint + `TLSv1.3` + Entra-only auth + CLE for Tier-0 fields; Azure Policy Deny mode. | Executive sign-off; DR PITR restore verified with rotated CMK. |

### Maintenance Windows & Rollback Plan
- **Parameter Changes (`ssl_min_protocol_version`, `require_secure_transport`, `password_encryption`):** `ssl_min_protocol_version` and `require_secure_transport` are **dynamic** in Azure PostgreSQL Flexible Server (no server restart required; applies to all *new* connections immediately, while existing pooled connections remain unaffected until recycled). Schedule a 30-minute maintenance window to recycle app connection pools and validate.
- **Instant Rollback (TLS 1.3 Cutover):** If an undetected legacy client fails immediately after setting `TLSv1.3`:
  ```bash
  az postgres flexible-server parameter set \
    --resource-group "<RG>" \
    --server-name "<SERVER>" \
    --name ssl_min_protocol_version \
    --value TLSv1.2
  ```
  Log an exception ticket with a hard 14-day remediation SLA for the offending client.
- **CMK Blue/Green Rollback:** Keep the source (non-CMK) Flexible Server running in read-only mode during cutover for 24 hours; revert Private DNS / app connection string if critical regressions occur before retiring source.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Enforce TLS 1.3, Secure Transport & SCRAM-SHA-256
```bash
RG="rg-data-prod"
SRV="pg-prod-core-01"

# 1. Enforce mandatory TLS and TLS 1.3 minimum
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name require_secure_transport --value on
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name ssl_min_protocol_version --value TLSv1.3

# 2. Enforce SCRAM-SHA-256 for all new/rotated local passwords
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name password_encryption --value scram-sha-256

# 3. Enable pgaudit for PQC-I4 tamper-evident audit trails
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name azure.extensions --value pgaudit
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name shared_preload_libraries --value pgaudit
az postgres flexible-server parameter set -g "$RG" -s "$SRV" --name pgaudit.log --value "DDL,ROLE,WRITE"
```
*(Note: Modifying `shared_preload_libraries` requires a planned server restart.)*

### Task 4.2: Provision Key Vault Premium / Managed HSM `RSA-HSM` 4096 CMK & Flexible Server
```bash
RG="rg-data-prod"
LOC="eastus2"
KV="kv-pqc-prod-01"
KEY_NAME="pg-cmk-rsa4096"
UAMI="uami-pg-cmk-prod"
SRV="pg-prod-core-cmk-01"

# 1. Create Key Vault Premium with Soft Delete & Purge Protection (or use Managed HSM)
az keyvault create -g "$RG" -n "$KV" -l "$LOC" \
  --sku premium \
  --enable-rbac-authorization true \
  --enable-purge-protection true \
  --retention-days 90

# 2. Create HSM-backed RSA-4096 key
az keyvault key create --vault-name "$KV" --name "$KEY_NAME" \
  --kty RSA-HSM --size 4096 --ops wrapKey unwrapKey

# 3. Configure automated 180-day rotation policy
cat <<'EOF' > rotation-policy.json
{
  "lifetimeActions": [
    {
      "trigger": { "timeAfterCreate": "P180D" },
      "action": { "type": "Rotate" }
    },
    {
      "trigger": { "timeBeforeExpiry": "P30D" },
      "action": { "type": "Notify" }
    }
  ],
  "attributes": { "expiryTime": "P365D" }
}
EOF
az keyvault key rotation-policy update --vault-name "$KV" --name "$KEY_NAME" --value rotation-policy.json

# 4. Create UAMI and assign Key Vault Crypto Service Encryption User role
UAMI_ID=$(az identity create -g "$RG" -n "$UAMI" --query id -o tsv)
UAMI_PRINCIPAL=$(az identity show -g "$RG" -n "$UAMI" --query principalId -o tsv)
KV_ID=$(az keyvault show -g "$RG" -n "$KV" --query id -o tsv)

az role assignment create \
  --assignee-object-id "$UAMI_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Crypto Service Encryption User" \
  --scope "$KV_ID"

# 5. Use VERSIONLESS Key URI so Flexible Server auto-adopts rotated key versions
VERSIONLESS_KID="https://${KV}.vault.azure.net/keys/${KEY_NAME}"

# 6. Create new CMK + Entra-only + Private Flexible Server (or update an existing CMK server)
az postgres flexible-server create \
  -g "$RG" -n "$SRV" -l "$LOC" \
  --version 16 \
  --tier GeneralPurpose --sku-name Standard_D4ds_v5 \
  --high-availability ZoneRedundant \
  --active-directory-auth Enabled \
  --password-auth Disabled \
  --identity "$UAMI_ID" \
  --key "$VERSIONLESS_KID" \
  --public-access None

# To upgrade an EXISTING CMK server from RSA-2048 to RSA-HSM 4096 versionless URI:
# az postgres flexible-server update -g "$RG" -n "$SRV" --identity "$UAMI_ID" --key "$VERSIONLESS_KID"
```

### Task 4.3: Enable Microsoft Entra ID Authentication & Eliminate `md5` Roles
```bash
# Enable Entra ID auth on an existing server and assign an Entra security group as admin
az postgres flexible-server update -g "$RG" -n "$SRV" --active-directory-auth Enabled

az postgres flexible-server ad-admin create \
  -g "$RG" -s "$SRV" \
  --display-name "sg-dba-postgres-admins" \
  --object-id "<ENTRA_GROUP_OBJECT_ID>" \
  --type Group

# Once all apps migrate to Managed Identity tokens, disable native passwords:
# az postgres flexible-server update -g "$RG" -n "$SRV" --password-auth Disabled
```

```sql
-- For any temporary local roles still required, force immediate SCRAM-SHA-256 re-hash:
SET password_encryption = 'scram-sha-256';
ALTER ROLE app_service_user WITH PASSWORD '<NEW_HIGH_ENTROPY_SECRET>';
```

### Task 4.4: Harden Client Connection Strings (`PQC-T2`)
- **libpq / `psql` / Python (`psycopg` 3):**
  ```text
  host=pg-prod-core-01.postgres.database.azure.com port=5432 dbname=appdb user=app_mi sslmode=verify-full sslrootcert=/etc/ssl/certs/ca-certificates.crt
  ```
- **Java (pgJDBC 42.7+ on JDK 21+):**
  ```text
  jdbc:postgresql://pg-prod-core-01.postgres.database.azure.com:5432/appdb?sslmode=verify-full&sslrootcert=/etc/ssl/certs/azure-pg-roots.pem
  ```
- **.NET (Npgsql 8+/9+):**
  ```text
  Host=pg-prod-core-01.postgres.database.azure.com;Database=appdb;Username=app_mi;SSL Mode=VerifyFull;Trust Server Certificate=false;
  ```

### Task 4.5: Enforce Continuous Governance via Azure Policy (Bicep Snippet)
```bicep
// Enforce TLS 1.3 & Private Access via custom/built-in Azure Policy assignment
resource pgTlsPolicy 'Microsoft.Authorization/policyDefinitions@2023-04-01' = {
  name: 'enforce-pg-flexible-tls13-pqc'
  properties: {
    displayName: 'PQC-T1: Audit/Deny PostgreSQL Flexible Server without TLSv1.3'
    policyType: 'Custom'
    mode: 'All'
    policyRule: {
      if: {
        allOf: [
          { field: 'type', equals: 'Microsoft.DBforPostgreSQL/flexibleServers/configurations' }
          { field: 'name', equals: 'ssl_min_protocol_version' }
          { field: 'Microsoft.DBforPostgreSQL/flexibleServers/configurations/value', notEquals: 'TLSv1.3' }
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
# 1. Verify server parameters
az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name require_secure_transport --query value -o tsv
# Expected: on
az postgres flexible-server parameter show -g "$RG" -s "$SRV" --name ssl_min_protocol_version --query value -o tsv
# Expected: TLSv1.3

# 2. Negative test: prove TLS 1.2 is rejected by server
openssl s_client -starttls postgres -connect "${SRV}.postgres.database.azure.com:5432" -tls1_2 </dev/null
# Expected: handshake failure / protocol version alert

# 3. Positive test: prove TLS 1.3 succeeds and inspect negotiated cipher/group
openssl s_client -starttls postgres -connect "${SRV}.postgres.database.azure.com:5432" -tls1_3 </dev/null | grep -E "Protocol|Cipher|Server Temp Key"
```

```sql
-- 4. Confirm 100% of live sessions use TLSv1.3 and zero MD5 hashes remain
SELECT count(*) AS non_tls13_sessions
FROM pg_stat_ssl s
JOIN pg_stat_activity a ON s.pid = a.pid
WHERE a.backend_type = 'client backend'
  AND (s.ssl = false OR s.version <> 'TLSv1.3');
-- Expected: 0

SELECT count(*) AS legacy_md5_roles
FROM pg_authid
WHERE rolcanlogin = true AND rolpassword LIKE 'md5%';
-- Expected: 0
```

---

## 7. Database User & Application Team FAQ

1. **Will enforcing `TLSv1.3` cause downtime for our running applications?**  
   No server restart is required; existing pooled connections stay alive until recycled. However, any application running an outdated driver (`libpq` < 14, JDK 8, Windows Server 2019 Schannel) will fail to open *new* connections once `ssl_min_protocol_version=TLSv1.3` is set. Check `pg_stat_ssl` in Dev/Staging first before production cutover.
2. **Do we need to re-encrypt or rewrite our multi-terabyte PostgreSQL tables for PQC?**  
   No. Azure Storage already encrypts all PostgreSQL Flexible Server data, WAL, and backups with **AES-256**, which is quantum-resilient under NIST and CNSA 2.0 (`PQC-R1`). The only case requiring a server migration is moving an existing Tier-0/1 server from Service-Managed Keys to Customer-Managed Keys (CMK), because Azure does not allow enabling CMK in-place after creation.
3. **Why does `sslmode=verify-full` break when we connect using our internal CNAME or IP address?**  
   `verify-full` validates that the hostname in your connection string matches the SAN on Azure's server certificate (`*.postgres.database.azure.com`). Always point apps to the official Azure FQDN and route it privately using Azure Private DNS (`privatelink.postgres.database.azure.com`).
4. **Why is our PostgreSQL CMK (`RSA-HSM` 4096) marked `TRANSITIONAL` instead of `COMPLIANT`?**  
   Under `STD-DATA-PQC-001` (`PQC-K1`), full compliance requires symmetric 256-bit (`oct-HSM`) or `ML-KEM` KEK wrapping. Azure Database for PostgreSQL Flexible Server currently only accepts `RSA`/`RSA-HSM` CMKs. Using `RSA-HSM` 4096 inside Key Vault Premium / Managed HSM with versionless auto-rotation is the approved bridge state until Microsoft QSP adds symmetric/`ML-KEM` support.
5. **What performance or latency impact should developers expect from TLS 1.3 and future hybrid `ML-KEM`?**  
   TLS 1.3 actually *reduces* connection setup latency from 2-RTT to 1-RTT compared to TLS 1.2. When hybrid `X25519MLKEM768` lands, ClientHello expands by ~1.2 KB—negligible for pooled connections (PgBouncer / HikariCP / Npgsql pooling), though apps opening thousands of unpooled short-lived connections per second should enable Built-in PgBouncer on Flexible Server.
6. **How do we authenticate with Microsoft Entra ID without static passwords?**  
   Use Azure Identity SDKs (`DefaultAzureCredential`) to request a short-lived OAuth2 access token for scope `https://ossrdbms-aad.database.windows.net/.default` and pass it as the PostgreSQL password (supported natively by Npgsql, `azure-identity` + pgJDBC, and `psycopg` token callbacks). Tokens expire every ~60 minutes and eliminate static credential leakage.
7. **Our application stores X.509 certificates or digital signatures in PostgreSQL—do we need schema changes?**  
   Yes (`PQC-A2`). NIST `ML-DSA-65` signatures are ~3.3 KB and full PQC certificate chains reach 12–25 KB. Audit columns matching `cert`, `pubkey`, or `signature` and convert fixed `VARCHAR(512)`/`VARCHAR(2048)` columns to unbounded `TEXT` or `BYTEA` (`ALTER TABLE ... ALTER COLUMN ... TYPE TEXT;`).
8. **Which root CA certificates must be in our container images for `sslmode=verify-full`?**  
   Include both **DigiCert Global Root G2** and **Microsoft RSA Root Certificate Authority 2017** (already included in current Ubuntu 24.04 / Debian 12 / RHEL 9 / Azure Linux `ca-certificates` packages). Never hard-code leaf certificates, as Azure rotates server leaf certificates automatically.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Azure Database for MySQL (Flexible Server)](mysql.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Azure Cosmos DB](cosmos-db.md)
- [SOP: Azure Managed Redis & Azure Cache for Redis](managed-redis.md)
- [SOP: GCP AlloyDB for PostgreSQL](../gcp/alloydb.md)
