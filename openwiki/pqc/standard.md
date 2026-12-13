---
type: Standard
title: "Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms"
description: "Normative enterprise PQC standard (STD-DATA-PQC-001) defining Compliant vs. Transitional vs. Non-Compliant criteria across 20 controls (PQC-T/R/K/I/A) and Mosca priority tiers for all data platforms."
tags: [pqc, security, cryptography, standard, data-platforms, compliance, nist, cnsa-2.0]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms

> **Document ID:** `STD-DATA-PQC-001`  
> **Effective Date:** December 5, 2026  
> **Normative References:** NIST FIPS 203 (`ML-KEM`), FIPS 204 (`ML-DSA`), FIPS 205 (`SLH-DSA`), NISTIR 8547, NSA CNSA 2.0, NSA Advisory PP-26-4956 (*Immediate Actions to Push Toward Post-Quantum*, Dec 2026), NIST Dec 3, 2026 Statement on Cryptographic Security.  
> **Scope:** All enterprise relational databases, NoSQL/document/key-value stores, in-memory caches, data warehouses, lakehouses, object storage buckets, ETL/ELT orchestrators, streaming buses, and BI/reporting engines across **Google Cloud (GCP)**, **Microsoft Azure**, **SaaS**, and **On-Premises / Self-Managed** environments.

---

## 1. Purpose & Regulatory Context (December 2026)

In early December 2026, NIST, NSA, CISA, and the Office of the National Cyber Director (ONCD)—backed by a joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle—urged immediate acceleration of Post-Quantum Cryptography (PQC) migration. Two converging drivers make data platforms top priority:

1. **Harvest Now, Decrypt Later (HNDL / SNDL):** Adversaries already capture encrypted network traffic, replicated database streams, backups, and external file drops today to decrypt them once Cryptographically Relevant Quantum Computers (CRQCs) or advanced analytic breakthroughs mature. Data warehouses and lakehouses hold multi-decade regulated data (PII, PHI, financial ledgers, IP) that cannot wait until the 2030s.
2. **Accelerated Deprecation & AI-Assisted Cryptanalysis:** While NIST reaffirmed full confidence in `ML-KEM`, `ML-DSA`, and `SLH-DSA`, NIST announced on December 3, 2026 that it is actively tightening deprecation timelines for legacy RSA and ECC. Meanwhile, AI-assisted mathematical research has underscored that **crypto-agility** (rapid algorithm swap without code/schema rewrites) is mandatory.

This standard defines **exact, objective criteria for Compliant vs. Transitional vs. Non-Compliant** states across every data platform, establishes risk-based prioritization, and sets the uniform 5-phase SOP methodology used across all platform-specific SOPs in this wiki.

---

## 2. Core Cryptographic Truths for Data Platform Owners

Before modifying petabyte-scale data estates, platform owners must apply four foundational principles:

1. **AES-256 Data at Rest is Already Quantum-Resilient:** Grover's quantum algorithm provides only a quadratic speedup, reducing AES-256 to ~128 bits of effective security—approved under both NIST PQC guidance and NSA CNSA 2.0. **Do not rewrite petabytes of AES-256 Parquet, Iceberg, Delta, or TDE blocks.** Focus instead on eliminating **AES-128** and upgrading **asymmetric key wrappers**.
2. **Data in Transit & Asymmetric Key Wrapping are P0 (HNDL Exposure Today):** Any TLS session using classical ECDHE/RSA key exchange—and any Data Encryption Key (DEK), backup, or PGP file wrapped with RSA/ECC—is vulnerable to HNDL collection right now.
3. **TLS 1.3 is "Step Zero":** TLS 1.2 cannot negotiate NIST hybrid PQC key exchange (`X25519MLKEM768` / `SecP256r1MLKEM768`). Every database listener, driver, proxy, cluster inter-node channel, and API endpoint must first enforce **TLS 1.3**.
4. **Cloud Shared Responsibility Applies:** For PaaS/SaaS services (e.g., BigQuery, AlloyDB, Azure SQL, Snowflake, Databricks), the cloud provider owns underlying storage media encryption and server-side TLS termination, while the **data platform owner** owns: client drivers/SDKs, TLS version/enforcement policies, CMEK/BYOK key types and rotation, external B2B feeds (SFTP/PGP), authentication mechanisms (eliminating static RSA keys), and application/column-level encryption for Tier-0 secrets.

---

## 3. Compliance Definitions: Compliant vs. Transitional vs. Non-Compliant

Every data platform asset is evaluated against **five control domains** (`T` = Transit, `R` = At Rest, `K` = Key Management, `I` = Identity & Signing, `A` = Crypto-Agility) and assigned one of three formal statuses:

| Status | Definition | Governance Action |
| :--- | :--- | :--- |
| **COMPLIANT (Target PQC State)** | Meets all NIST FIPS 203/204/205 & CNSA 2.0 requirements for the control domain (or inherits verified cloud-native PQC compliance with documented evidence). | Maintain via automated posture scanning & annual key/cert review. |
| **TRANSITIONAL (Partially Compliant / Bridge State)** | Enforces TLS 1.3, AES-256, SHA-384/512, and strong symmetric key wrapping, *and* has an approved vendor PQC roadmap where native PQC (e.g., hybrid `ML-KEM` on a PaaS endpoint or `ML-DSA` certificates) is not yet GA from the vendor. | Permitted **only** with a tracked vendor milestone, active compensating controls (Private Link/mTLS/network isolation), and quarterly review. |
| **NON-COMPLIANT (Remediation Required)** | Violates baseline hygiene or exposes long-lived data to HNDL via deprecated protocols, weak ciphers, unencrypted paths, static RSA key wrapping without mitigation, or lack of upgrade path. | **Mandatory remediation ticket** governed by Tier SLA (Section 5). Blocks new Tier-0 data onboarding. |

---

## 4. Normative Control Matrix (Compliant vs. Non-Compliant)

### Domain T: Data in Transit (Network, Drivers, Replication, Streaming)

| Control ID | Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | **TLS 1.3 mandatory** with hybrid PQC key exchange (`X25519MLKEM768` or `SecP256r1MLKEM768`) or pure `ML-KEM-768/1024`. | **TLS 1.3 mandatory** with classical `X25519` / `P-256/P-384` (where PaaS/driver PQC is pending vendor GA) over private network (PSC/Private Link) + vendor PQC roadmap tracked. | TLS 1.0, TLS 1.1, **TLS 1.2**, unencrypted plaintext connections, or `Encrypt=optional` / SSL disabled. |
| **PQC-T2** | **Certificate Validation** | Full chain & hostname verification (`verify-full` / `Encrypt=strict`) enforced on all clients/drivers. | Same as Compliant (no transitional exception for MitM bypass). | `TrustServerCertificate=true`, `sslmode=require/prefer/disable`, `InsecureSkipVerify=true`, or self-signed certs without pinned CA. |
| **PQC-T3** | **Client Drivers & SDKs** | Drivers/SDKs linked against PQC-capable crypto providers (OpenSSL 3.5+, AWS-LC, BoringSSL, Windows SymCrypt/Schannel on WS2025, Oracle 23ai/26ai client) negotiating hybrid `ML-KEM`. | Current-generation drivers supporting TLS 1.3 + strict cert verification (e.g., ODBC 18+, OLE DB 19+, libpq 16+, JDBC 4.3+ on JDK 21/24+) ready for flag-flip when server enables PQC. | Legacy/EOL drivers (ODBC 17-, SQLNCLI, older JDBC/libpq/Python connectors) incapable of TLS 1.3 or strict validation. |
| **PQC-T4** | **East-West / Inter-Node & Replication** | Hybrid PQC TLS 1.3 (or cloud quantum-confidential transport such as GCP ALTS / private encrypted fabric) across cluster nodes, DB replicas, CDC streams, and Spark/Trino executors. | Classical TLS 1.3 over isolated private VNet/VPC peering with verified zero public ingress. | Unencrypted inter-node traffic (e.g., plaintext Valkey/Spark/Kafka/DB replication) or TLS 1.2 only. |
| **PQC-T5** | **External B2B Feeds (SFTP, PGP, API)** | SFTP using `mlkem768x25519-sha256` (OpenSSH 9.9+/10.0+); file encryption using AES-256 with PQC KEM / OpenPGP PQC (RFC 9580 + PQC draft) or direct cloud-to-cloud TLS 1.3 hybrid transfer. | SFTP over modern ECDH + AES-256-GCM with short-lived staging and planned migration to OpenSSH PQC / cloud-native sharing (e.g., Delta Sharing, Analytics Hub). | Legacy RSA-2048/1024 PGP file drops, FTP/FTPS on TLS 1.2, SSH with RSA/DSA/SHA-1 KEX, or plaintext file transfers. |

### Domain R: Data at Rest (Storage, TDE, Backups, Column/Field Encryption)

| Control ID | Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-R1** | **Storage & TDE Symmetric Cipher** | **AES-256** (AES-256-GCM, AES-256-XTS, AES-256-CBC with HMAC-SHA-384/512) across all disks, object buckets, TDE tablespaces, and temp/swap/spill storage. | None — AES-256 is universally available today. | Unencrypted storage, **AES-128**, 3DES, RC4, Blowfish, or unencrypted tempdb/spill disks. |
| **PQC-R2** | **Hashing & Integrity** | **SHA-384** or **SHA-512** (CNSA 2.0) or **SHA-256** (minimum NIST SP 800-107 for non-CNSA workloads) for checksums, HMACs, and password derivation (Argon2id / PBKDF2-SHA256+ / SCRAM-SHA-256). | SHA-256 where SHA-384/512 is not yet configurable by the engine. | **MD5**, **SHA-1**, legacy `md5` pg_hba auth, `mysql_native_password`, or unsalted hashes. |
| **PQC-R3** | **Backups, Snapshots & Archives** | Encrypted with **AES-256**; backup encryption keys wrapped via symmetric AES-256 KMS or `ML-KEM` (no RSA-wrapped long-retention backups). Immutable/WORM retention policy enforced. | AES-256 backups with RSA-3072/4096 KEK wrapping strictly inside cloud-managed KMS with active re-wrap migration plan before retention expiry. | Unencrypted backups/dumps (`pg_dump`, `mysqldump`, RMAN, `.bak`), AES-128 backups, or RSA-2048-wrapped multi-year cold archives stored off-platform. |
| **PQC-R4** | **Column / Application-Layer Encryption (CLE/CSFLE/AE)** | AES-256-GCM / AES-256-CBC-HMAC with KEKs protected by symmetric AES-256 KMS or `ML-KEM` (for Tier-0 multi-decade secrets). | AES-256 CLE/Always Encrypted/CSFLE with RSA-3072+ CMK inside HSM/KMS, queued for key-wrapper rotation. | Asymmetric RSA encryption applied directly to column data, AES-128 CLE, static hard-coded keys, or plaintext Tier-0 PII/PHI where CLE is mandated. |

### Domain K: Key Management, KMS, HSM & Envelope Encryption

| Control ID | Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-K1** | **KEK Wrapping Mechanism (Envelope Encryption)** | DEKs wrapped by **256-bit symmetric AES KEKs** (e.g., Cloud KMS symmetric / Azure Key Vault `oct-HSM` AES-256 / AWS KMS symmetric) OR **NIST FIPS 203 `ML-KEM`** asymmetric wrapping. | RSA-3072/4096 wrapping strictly inside FIPS 140-3 cloud KMS where the PaaS service does not yet accept symmetric or `ML-KEM` CMEKs (with tracked vendor roadmap). | RSA-2048 or ECC KEK wrapping exported outside HSM, manual key files on disk, or non-rotatable master keys. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | FIPS 140-3 Level 2/3 KMS or HSM supporting NIST `ML-KEM` / `ML-DSA` (e.g., GCP Cloud KMS PQC, AWS KMS PQC) or verified firmware-upgradeable HSM. | FIPS 140-2/3 KMS using AES-256 symmetric keys (e.g., Azure Key Vault Managed HSM `oct-HSM`) with vendor-confirmed PQC roadmap (e.g., Microsoft QSP 2029). | EOL on-prem HSMs incapable of firmware PQC upgrades, software-only keystores on DB hosts without OS-level protection, or unpatched Oracle Wallets/DPAPI keys. |
| **PQC-K3** | **Automated Key Rotation & Re-Wrap** | Automated KEK rotation ($\le$ 365 days; $\le$ 90 days for Tier-0) using envelope re-wrapping without rewriting bulk data; tested DR/restore with rotated keys. | Semi-automated annual rotation with documented runbook and tested restore. | Never-rotated keys, missing key backups (risk of permanent data loss), or inability to rotate without full table rewrite. |
| **PQC-K4** | **BYOK / HYOK Key Import Path** | Key material imported via `ML-KEM` wrapping, symmetric AES-KWP, or out-of-band HSM ceremony. | Key material imported via RSA-4096 OAEP-SHA256 inside isolated ceremony with planned re-key on PQC availability. | Key material transferred over plaintext/TLS 1.2, RSA-2048 import wrappers, or shared across environments (Prod/Non-Prod). |

### Domain I: Identity, Authentication, PKI & Integrity Signing

| Control ID | Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-I1** | **Database & Platform Auth** | Short-lived federated identity (Entra ID / Cloud IAM / OIDC Workload Identity) OR `ML-DSA` / hybrid mTLS certificates; SCRAM-SHA-256+ where passwords remain necessary. | Short-lived OIDC/IAM tokens (signed by IdP on PQC roadmap) or mTLS with automated short-lived cert rotation ($\le$ 90 days). | Static long-lived RSA key-pair auth without rotation, MD5/plaintext passwords, shared DBA credentials, or SAS tokens with > 24h TTL. |
| **PQC-I2** | **PKI & Certificate Hierarchy** | Internal CAs issuing `ML-DSA` (FIPS 204) or `SLH-DSA` (FIPS 205) / composite hybrid certs via automated ACME/EST/Vault PKI. | Internal PKI automated for rapid re-issuance ($\le$ 90-day leaf certs) with **`ECDSA P-384` or `RSA-3072+`** (phasing out `ECDSA P-256` and `RSA-2048` per tighter 2026 security-margin guidance) while awaiting engine `ML-DSA` support. | Manual multi-year static certs (3–10 year validity), SHA-1/RSA-1024 CAs, or undocumented cert trust stores embedded in apps/BI servers. |
| **PQC-I3** | **Artifact, Pipeline & Code Signing** | ETL packages, container images, Spark JARs, dbt bundles, and firmware signed with `ML-DSA` / `SLH-DSA` (or Sigstore/Binary Authorization on PQC track). | Signed with ECDSA P-384 / RSA-3072 via automated CI/CD signing pipeline capable of immediate algorithm swap. | Unsigned binaries/containers/SSIS packages, SHA-1 Authenticode signatures, or unchecked third-party JDBC/ODBC driver downloads. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | Tamper-evident audit logs hashed with SHA-384/512 and signed with `ML-DSA` / `SLH-DSA` (or immutable WORM cloud audit trail). | Immutable WORM storage (GCS Bucket Lock / Azure Immutable Blob) with SHA-256/384 log digests. | Mutable logs, unencrypted audit streams, or logs relying solely on classical RSA signatures for multi-decade legal non-repudiation. |

### Domain A: Crypto-Agility & Operational Readiness

| Control ID | Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All cipher suites, TLS groups, and key algorithms driven by externalized policy/config/KMS; automated CBOM updated in CI/CD. | Partial config externalization; manual CBOM refreshed quarterly. | Hard-coded cipher strings, pinned classical curves, or custom/homegrown crypto in UDFs/ETL jobs. |
| **PQC-A2** | **Schema & Buffer Sizing** | Database columns, metadata tables, and middleware buffers storing public keys, certificates, or signatures sized for PQC artifacts (**$\ge$ 16 KB** / `TEXT` / `VARBINARY(MAX)` / `BYTEA`). | Audited and ticketed for expansion prior to `ML-DSA`/`SLH-DSA` cert rollout. | Fixed small columns (e.g., `VARCHAR(512)` or `VARBINARY(2048)`) that truncate PQC certs/keys (ML-DSA-65 sig $\approx$ 3.3 KB; SLH-DSA sig up to 49 KB; cert chains 10–25 KB). |
| **PQC-A3** | **Procurement & Vendor Governance** | Active vendor PQC roadmap tracked; all new DB/ETL/BI/HSM contracts include NIST FIPS 203/204/205 & crypto-agility clauses. | Procurement template drafted; key Tier-0 vendors queried. | Buying/renewing legacy DB appliances, drivers, or HSMs without PQC upgrade guarantees. |

---

## 5. Risk Prioritization & Remediation SLAs (Mosca Tiers)

Use **Mosca's Theorem** ($X + Y > Z$, where $X$ = data confidentiality shelf-life, $Y$ = migration duration, $Z$ = time until quantum/analytic break) to sequence work:

| Tier | Data Profile | Examples | TLS 1.3 & AES-256 Baseline | Hybrid PQC Transit & KEK Hardening | Full PQC Target (NIST / Cloud GA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0 (Critical)** | Confidentiality shelf-life **$\ge$ 10 years** or regulated crown jewels | PII/PHI lakes, core banking/financial ledgers, IP/R&D warehouses, defense/gov datasets, root KMS/HSM | **Immediate (Q1 2027)** | **Q2–Q4 2027** (enable immediately as vendor GA lands; compensating controls if pending) | **2028** (ahead of cloud 2029 deadlines) |
| **Tier 1 (High)** | Confidentiality shelf-life **3–10 years** | Enterprise CRM/ERP DBs, HR analytics, customer operational DBs, BI reporting platforms | **Q1–Q2 2027** | **2027–2028** | **2028–2029** |
| **Tier 2 (Standard)** | Confidentiality shelf-life **< 3 years** or non-sensitive | Ephemeral caches, clickstreams, dev/test sandboxes, public reference tables | **Q2 2027** (dev/test first for testing!) | **2028** | **2029** |

> **Operational Tip:** Always upgrade **Dev/Test (Tier 2)** environments *first* as canaries to catch driver breakage, TLS ClientHello MTU fragmentation, and certificate validation failures before touching Tier 0 production!

---

## 6. Standard 5-Phase SOP Structure

Every platform-specific SOP in this repository follows the exact same operational blueprint so engineering, DBA, security, and application teams share one language:

1. **Platform Cryptographic Architecture & 2026 PQC Readiness Snapshot** — Exact shared-responsibility boundary and current vendor PQC status (GCP/Azure/Vendor).
2. **Phase 1: Discovery (How to Identify)** — Exact CLI commands, SQL queries, API calls, and config inspections to build the platform CBOM and flag Non-Compliant assets.
3. **Phase 2: Analysis (How to Remediate & Gap Assessment)** — Mapping discovered findings against `PQC-T/R/K/I/A` controls, risk scoring, and dependency/blast-radius analysis (drivers, downstream BI/ETL, MTU/firewall impacts).
4. **Phase 3: Planning (What to Fix & Rollout Blueprint)** — Sequenced wave plan, maintenance windows, rollback criteria, and stakeholder comms.
5. **Phase 4: Implementation & Verification (Tasks Required to Fix)** — Step-by-step actionable runbook tasks with exact commands/configs, plus post-change validation tests confirming `COMPLIANT` or approved `TRANSITIONAL` state.
6. **Database User & Application Team FAQ** — Plain-English answers on downtime, driver upgrades, connection string changes, performance/latency impacts, and troubleshooting.

---

## 7. Master Catalog of Platform PQC SOPs

### Google Cloud (GCP) Data Platforms
- [SOP: GCP AlloyDB for PostgreSQL](gcp/alloydb.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](gcp/cloud-sql.md)
- [SOP: GCP Cloud Spanner](gcp/spanner.md)
- [SOP: GCP BigQuery & BigLake](gcp/bigquery.md)
- [SOP: GCP Cloud Bigtable](gcp/bigtable.md)
- [SOP: GCP Cloud Firestore](gcp/firestore.md)
- [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](gcp/memorystore.md)
- [SOP: GCP Cloud Storage (GCS Buckets)](gcp/cloud-storage.md)
- [SOP: GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)](gcp/analytics-streaming.md)

### Microsoft Azure Data Platforms
- [SOP: Azure Database for PostgreSQL (Flexible Server)](azure/postgresql.md)
- [SOP: Azure Database for MySQL (Flexible Server)](azure/mysql.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure/azure-sql.md)
- [SOP: Azure Cosmos DB](azure/cosmos-db.md)
- [SOP: Microsoft Fabric & Azure Synapse Analytics](azure/fabric-synapse.md)
- [SOP: Azure Data Factory (ADF & SHIR)](azure/data-factory.md)
- [SOP: Azure Managed Redis & Azure Cache for Redis](azure/managed-redis.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](azure/storage.md)
- [SOP: Azure Data Explorer (Kusto) & Azure Event Hubs](azure/data-explorer-eventhubs.md)

### Cross-Cloud, Open-Source & Enterprise Data Platforms
- [SOP: Snowflake](enterprise/snowflake.md)
- [SOP: Databricks & Unity Catalog](enterprise/databricks-uc.md)
- [SOP: Oracle Database (On-Prem, Exadata, OCI, @Azure, @GCP, @AWS)](enterprise/oracle-database.md)
- [SOP: Microsoft SQL Server (On-Premises & IaaS)](enterprise/sql-server.md)
- [SOP: SQL Server Integration Services (SSIS)](enterprise/ssis.md)
- [SOP: SQL Server Reporting Services (SSRS & PBIRS)](enterprise/ssrs.md)
- [SOP: MongoDB Atlas (and MongoDB Enterprise)](enterprise/mongodb-atlas.md)
- [SOP: Valkey (Self-Managed / Open-Source)](enterprise/valkey.md)

---

## See Also
- [Wiki Index](../index.md)
- [Overview](../quickstart.md)
