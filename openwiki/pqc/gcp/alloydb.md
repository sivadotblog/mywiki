---
type: Runbook
title: "SOP: GCP AlloyDB for PostgreSQL — Post-Quantum Cryptography (PQC) Migration"
description: "Managed Google Cloud AlloyDB for PostgreSQL (primary instances, read pools, cross-region secondary clusters, continuous & on-demand backups, AlloyDB Auth Proxy, AlloyDB Language Connectors, Private Service Connect)."
tags: [pqc, gcp, alloydb, postgresql, sop, security, cryptography, tls, cmek, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: GCP AlloyDB for PostgreSQL — Post-Quantum Cryptography (PQC) Migration

> **SOP ID:** `SOP-GCP-ALLOYDB-PQC-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Scope:** Managed **Google Cloud AlloyDB for PostgreSQL** (primary instances, read pools, cross-region secondary clusters, continuous & on-demand backups, AlloyDB Auth Proxy, AlloyDB Language Connectors, Private Service Connect) and self-managed **AlloyDB Omni** (Kubernetes Operator / container / Linux deployments).  
> **Owners:** Database Reliability Engineering (DBRE), Cloud Platform Security, Application Owners.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

AlloyDB for PostgreSQL decouples compute nodes from its intelligent, distributed storage layer (Colossus-backed log-structured storage). Every network hop, storage chunk, and control-plane call sits on a distinct cryptographic boundary.

### Shared Responsibility Matrix (Managed AlloyDB vs. AlloyDB Omni)

| Cryptographic Layer | Managed AlloyDB (GCP PaaS) | AlloyDB Omni (Self-Managed / GKE / On-Prem) |
| :--- | :--- | :--- |
| **Storage Engine Encryption (At Rest)** | **Google Cloud** encrypts all storage blocks, WAL logs, and backups with AES-256. **Customer** optionally configures CMEK (Cloud KMS AES-256 symmetric keys) at cluster & continuous-backup creation. | **Customer** owns disk/PV encryption (LUKS2/dm-crypt AES-256-XTS, CSI KMS encryption) and backup storage encryption. |
| **Compute-to-Storage & Cross-Region Replication** | **Google Cloud** protects internal RPCs and cross-region replication over Google's backbone using **quantum-confidential ALTS** (achieved 2025). | **Customer** owns PostgreSQL streaming replication TLS (`sslmode=verify-full`, TLS 1.3 + hybrid `X25519MLKEM768` via OpenSSL 3.5+). |
| **Client-to-Database Transport (TLS)** | **Shared:** Google terminates TLS 1.3 on managed endpoints & Auth Proxy tunnels; **Customer** enforces `--ssl-mode=ENCRYPTED_ONLY`, `ssl_min_protocol_version=TLSv1.3`, Private Service Connect (PSC), Auth Proxy/Connector upgrades, and `verify-full` in client drivers. | **Customer** owns server `postgresql.conf` TLS 1.3 / `ssl_groups` (`X25519MLKEM768`), OpenSSL runtime upgrades, and server certificates. |
| **Authentication & PKI** | **Shared:** Google issues short-lived ephemeral X.509 certs via AlloyDB Auth Proxy/Connectors and manages Cloud IAM; **Customer** enforces `alloydb.iam_authentication=on`, `password_encryption=scram-sha-256`, and eliminates `md5`/static credentials. | **Customer** owns `pg_hba.conf`, SCRAM-SHA-256, OIDC/Kerberos/mTLS, and internal PKI / cert-manager (`ML-DSA` / short-lived ECDSA P-384). |
| **Application / Column-Level Encryption** | **Customer** owns `pgcrypto` or application-side Tink / Cloud KMS envelope encryption (AES-256-GCM + symmetric KMS / `ML-KEM`). | **Customer** owns all CLE/application-layer encryption and KMS integration. |

### Google Cloud 2026–2029 PQC Roadmap Context (December 2026 Snapshot)

- **Cloud KMS PQC (GA in 2026):** NIST FIPS 203 (`ML-KEM-768`/`1024`), FIPS 204 (`ML-DSA`), and FIPS 205 (`SLH-DSA`) are Generally Available in Cloud KMS. AlloyDB CMEK continues to use **256-bit symmetric AES keys** (`GOOGLE_SYMMETRIC_ENCRYPTION`) inside Cloud KMS / Cloud HSM, which already satisfies `PQC-K1` and `PQC-R1` under NIST and NSA CNSA 2.0.
- **Quantum-Confidential ALTS (Completed 2025):** Internal RPC traffic between AlloyDB compute instances, Colossus storage, and cross-region replicas already uses quantum-confidential ALTS (`PQC-T4` **COMPLIANT** for managed AlloyDB).
- **Domain 1 — Store Now, Decrypt Later (Target: End of 2027):** Google Cloud is rolling out hybrid post-quantum TLS 1.3 (`X25519MLKEM768`) across `*.googleapis.com` control-plane APIs, Cloud Load Balancers, AlloyDB Auth Proxy (Go 1.24+ `crypto/tls` enables `X25519MLKEM768` by default), and managed database frontends.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** Cloud IAM signatures, Private CA (`ML-DSA`/Merkle Tree Certificates), Binary Authorization, and control-plane attestations transition to NIST PQC signatures ahead of Google's 2029 full-stack deadline.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | AlloyDB Implementation Area | COMPLIANT | TRANSITIONAL (Approved Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | Transport Protocol | Direct & Auth Proxy connections enforce `ssl_mode=ENCRYPTED_ONLY`, `ssl_min_protocol_version=TLSv1.3`, and negotiate hybrid `X25519MLKEM768` (AlloyDB Auth Proxy v1.12+ built on Go 1.24+ or AlloyDB Omni on OpenSSL 3.5+). | Managed AlloyDB enforcing `ssl_mode=ENCRYPTED_ONLY` + `ssl_min_protocol_version=TLSv1.3` over Private Service Connect (PSC) / Private IP while awaiting managed PostgreSQL frontend hybrid `ML-KEM` GA (Domain 1, end-2027). | `ALLOW_UNENCRYPTED_AND_ENCRYPTED`, `ssl_min_protocol_version=TLSv1.2` or lower, plaintext connections, or public IP without Auth Proxy. |
| **PQC-T2** | Certificate Validation | AlloyDB Auth Proxy / Language Connectors (automatic mTLS + identity pinning) OR direct connections using `sslmode=verify-full` with Google-managed / PSC CA bundle. | None — `verify-full` or Auth Proxy/Connector mTLS is mandatory immediately. | Direct `libpq`/`JDBC` connections using `sslmode=disable`, `allow`, `prefer`, `require`, or `verify-ca` without hostname verification. |
| **PQC-T3** | Client Drivers & Connectors | AlloyDB Auth Proxy v1.12+ (Go 1.24+ PQC TLS 1.3), AlloyDB Language Connectors (Java/Go/Python/Node 2026+ releases), `libpq` 17+ / `psycopg3` linked to OpenSSL 3.5+, JDBC 42.7+ on JDK 24+. | `libpq` 16+, `pgjdbc` 42.7+ on JDK 21, `pgx` v5+, `psycopg` 3.2+ enforcing TLS 1.3 + `verify-full` (ready to flip to hybrid PQC when server/runtime updates). | Legacy `psycopg2` on OpenSSL 1.1.1, EOL `libpq` < 14, Auth Proxy v1.0–v1.9 (older Go runtimes), or legacy `pgjdbc` on JDK 8/11 without TLS 1.3. |
| **PQC-T4** | Inter-Node & Replication | Managed AlloyDB: Google-managed **quantum-confidential ALTS** across compute, storage, and cross-region secondary clusters. AlloyDB Omni: TLS 1.3 hybrid `X25519MLKEM768` streaming replication. | AlloyDB Omni: classical TLS 1.3 (`verify-full`) replication inside isolated private VPC/K8s network policy with OpenSSL 3.5 upgrade scheduled. | AlloyDB Omni unencrypted WAL streaming replication or TLS 1.2 logical replication (`pglogical` / DMS without TLS 1.3). |
| **PQC-T5** | External Data Feeds | Cloud-to-cloud imports/exports via GCS with TLS 1.3 hybrid endpoints or BigQuery federated queries; external SFTP feeds using OpenSSH 9.9+ (`mlkem768x25519-sha256`). | SFTP with modern ECDH + AES-256-GCM landing into CMEK-protected GCS staging bucket with scheduled OpenSSH PQC cutover. | Unencrypted `psql \copy` over public networks, RSA-2048 PGP dumps, or plaintext DMS migration pipelines. |
| **PQC-R1** | Storage Symmetric Cipher | AES-256 across all cluster storage, read pool caches, and AlloyDB Omni LUKS2/CSI volumes. | None — AES-256 is default in managed AlloyDB and required immediately for Omni. | AlloyDB Omni running on unencrypted PVs, AES-128 block encryption, or unencrypted `/tmp` / `pg_stat_tmp` spill mounts. |
| **PQC-R2** | Hashing & Password Auth | `password_encryption = 'scram-sha-256'` enforced; zero `md5` entries in `pg_authid`; SHA-384/512 used for application/audit integrity digests. | `scram-sha-256` (PostgreSQL native standard, uses SHA-256) where IAM auth cannot yet be adopted. | `password_encryption = 'md5'`, legacy `md5` hashes in `pg_authid`, or `pgcrypto` using `md5`/`sha1`/`crypt-des`. |
| **PQC-R3** | Backups, PITR & Exports | Cluster CMEK + Continuous Backup CMEK (`--continuous-backup-encryption-key`) using Cloud KMS AES-256 symmetric keys; GCS SQL/CSV exports stored in CMEK + Bucket Lock WORM buckets. | Google-managed AES-256 encryption on Tier 2 non-regulated clusters; CMEK + continuous backup CMEK scheduled for Tier 0/1 clusters. | Unencrypted `pg_dump` files on GCE/local disks, backups missing CMEK on Tier 0/1, or GCS export buckets without CMEK/retention lock. |
| **PQC-R4** | Column / App-Layer Encryption | Tier-0 PII/PHI encrypted client-side using Google Tink HPKE / AES-256-GCM wrapped by Cloud KMS symmetric AES-256 or `ML-KEM-1024` KEKs. | AES-256 `pgcrypto` (`pgp_sym_encrypt` with `cipher-algo=aes256`) or KMS RSA-3072+ wrapped DEKs queued for symmetric/`ML-KEM` re-wrap. | `pgcrypto` with AES-128/Blowfish/3DES, direct RSA encryption of column data, or hard-coded encryption keys in SQL functions. |
| **PQC-K1** | KEK Wrapping Mechanism | Cloud KMS `GOOGLE_SYMMETRIC_ENCRYPTION` (256-bit AES) CMEK on clusters, continuous backups, and on-demand backups; Cloud KMS `ML-KEM` for app-layer DEKs. | None required for managed AlloyDB (Cloud KMS symmetric AES-256 is GA today). | AlloyDB Omni local key files on disk, unencrypted keystore mounts, or RSA-2048 wrapped master keys. |
| **PQC-K2** | KMS / HSM Hardware Readiness | Cloud KMS Software or FIPS 140-3 Level 3 Cloud HSM (`--protection-level=hsm`) with Cloud KMS PQC GA capability. | Cloud KMS Software AES-256 keys on Tier 1/2 while migrating Tier 0 to Cloud HSM (`hsm` protection level). | EOL on-prem HSMs for AlloyDB Omni or unmanaged OS keyrings without FIPS validation. |
| **PQC-K3** | Automated Key Rotation | Cloud KMS rotation period $\le$ 90 days (Tier 0) or $\le$ 365 days (Tier 1/2); quarterly restore test from CMEK backup into isolated cluster. | Annual rotation configured with documented restore test runbook. | No rotation schedule (`rotationPeriod` unset), unverified KMS IAM bindings, or untested CMEK backup restore. |
| **PQC-K4** | BYOK / HYOK Key Import | Imported KMS keys wrapped using Cloud KMS quantum-safe import job (`RSA_OAEP_4096_SHA256_AES_256` transitional or `ML-KEM` import when GA) or Cloud EKM over VPC with TLS 1.3. | `RSA_OAEP_4096_SHA256_AES_256` import inside isolated ceremony with documented re-key plan. | `RSA_OAEP_3072_SHA1` import jobs, key material shared between prod and non-prod, or Cloud EKM over unauthenticated public paths. |
| **PQC-I1** | Database & Platform Auth | `alloydb.iam_authentication=on` using short-lived Workload Identity / IAM OAuth2 tokens via Auth Proxy (`--auto-iam-authn`) or Language Connectors; zero static DB passwords for services. | IAM auth enabled for all services; `scram-sha-256` break-glass DBA account rotated $\le$ 90 days in Secret Manager. | Static shared DB passwords, `md5` passwords, long-lived JSON service account keys (`GOOGLE_APPLICATION_CREDENTIALS`) used by proxies. |
| **PQC-I2** | PKI & Certificate Hierarchy | Managed AlloyDB: Google-managed short-lived ephemeral Auth Proxy certificates (1-hour TTL) backed by Google PKI on Domain 2 PQC track. Omni: cert-manager issuing $\le$ 90-day certs from Private CA / Vault (`ML-DSA` ready). | Managed AlloyDB direct-IP server certs managed by Google (Domain 2 end-2028) or Omni automated ECDSA P-384 ($\le$ 90-day leaf TTL). | Multi-year static self-signed certs on AlloyDB Omni, SHA-1/RSA-2048 CAs, or undocumented CA bundles baked into app images. |
| **PQC-I3** | Artifact & Code Signing | AlloyDB Auth Proxy binaries, Omni container images, and custom extensions verified via Binary Authorization / Sigstore (`ML-DSA` track). | Container images & Auth Proxy binaries verified via SHA-256 digests and Cosign ECDSA P-384 in CI/CD. | Unverified third-party Proxy binaries, `:latest` Omni tags without digest pinning, or unsigned JDBC/driver downloads. |
| **PQC-I4** | Audit Logs & Non-Repudiation | Cloud Audit Logs (Admin + Data Access) + `pgaudit` routed via Cloud Logging sink to CMEK-encrypted GCS Bucket Lock (WORM) archive with SHA-384/512 log integrity digests. | Cloud Audit Logs + `pgaudit` exported to WORM GCS bucket with Bucket Lock enforced. | `pgaudit` disabled on Tier 0/1, Data Access logs disabled, or mutable log buckets without retention lock. |
| **PQC-A1** | Zero Hard-Coded Crypto | Terraform/IaC controls all AlloyDB flags, SSL modes, and KMS keys; zero hard-coded TLS ciphers in app code; automated CBOM generated per release. | IaC manages infrastructure; quarterly script-generated CBOM. | Hard-coded `sslmode=require` or pinned classical cipher strings in application connection factories or `pgbouncer.ini`. |
| **PQC-A2** | Schema & Buffer Sizing | Application tables storing X.509 certs, JWTs, WebAuthn keys, or digital signatures use `TEXT` or `BYTEA` (no restrictive length caps; supports $\ge$ 16 KB–64 KB PQC artifacts). | Columns audited via `information_schema.columns` and ticketed for `ALTER TABLE ... TYPE TEXT/BYTEA`. | Fixed `VARCHAR(256..2048)` columns storing public keys, client certs, SAML/OIDC tokens, or detached signatures. |
| **PQC-A3** | Vendor & Extension Governance | GCP PQC roadmap milestones tracked quarterly; third-party PostgreSQL extensions (`pgbouncer`, CDC connectors, BI tools) require FIPS 203/204 compatibility clauses. | Tier-0 BI/ETL vendors queried for `libpq`/OpenSSL 3.5 PQC timelines. | Deploying unsupported proxy/pooling middleware or legacy BI connectors with no TLS 1.3 / PQC roadmap. |

---

## 3. Phase 1: Discovery (How to Identify)

Run these read-only discovery commands across every GCP project hosting AlloyDB clusters to populate your Cryptographic Bill of Materials (CBOM).

### 3.1 Inventory Managed AlloyDB Clusters, CMEK, Backups & Networking

```bash
PROJECT_ID="your-gcp-project"

# 1. List all AlloyDB clusters with CMEK, continuous backup CMEK, PSC, and version
gcloud alloydb clusters list \
  --project="${PROJECT_ID}" \
  --region="-" \
  --format="table(
    name.basename():label=CLUSTER,
    name.segment(3):label=REGION,
    databaseVersion:label=PG_VER,
    encryptionConfig.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=CLUSTER_ENC,
    continuousBackupConfig.enabled:label=PITR,
    continuousBackupConfig.encryptionConfig.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=PITR_ENC,
    pscConfig.pscEnabled:label=PSC
  )"

# 2. Inspect every instance's SSL mode, public IP exposure, and database flags
for cluster_path in $(gcloud alloydb clusters list --project="${PROJECT_ID}" --region="-" --format="value(name)"); do
  region=$(echo "${cluster_path}" | awk -F'/' '{print $4}')
  cluster=$(echo "${cluster_path}" | awk -F'/' '{print $6}')
  echo "=== Cluster: ${cluster} (${region}) ==="
  gcloud alloydb instances list \
    --project="${PROJECT_ID}" \
    --region="${region}" \
    --cluster="${cluster}" \
    --format="json(name,instanceType,networkConfig.enablePublicIp,clientConnectionConfig.sslConfig.sslMode,clientConnectionConfig.requireConnectors,databaseFlags)"
done

# 3. Audit on-demand & automated backups for CMEK protection
gcloud alloydb backups list \
  --project="${PROJECT_ID}" \
  --region="-" \
  --format="table(name.basename(),state,type,encryptionConfig.kmsKeyName.yesno(yes='CMEK',no='GOOGLE_MANAGED'):label=BACKUP_ENC,createTime)"

# 4. Audit Cloud KMS key protection level and rotation period for discovered CMEKs
gcloud kms keys list \
  --project="${PROJECT_ID}" \
  --location="us-central1" \
  --keyring="alloydb-keyring" \
  --format="table(name.basename(),purpose,versionTemplate.algorithm,versionTemplate.protectionLevel,rotationPeriod,nextRotationTime)"
```

### 3.2 In-Database Cryptographic Inspection (SQL)

Connect to each primary and read-pool instance as a privileged read-only audit role (`psql`) and execute:

```sql
-- 1. Verify active TLS/SSL, password encryption, IAM auth, and audit flags
SELECT name, setting, source, pending_restart
FROM pg_settings
WHERE name IN (
  'ssl',
  'ssl_min_protocol_version',
  'ssl_max_protocol_version',
  'ssl_ciphers',
  'password_encryption',
  'alloydb.iam_authentication',
  'alloydb.enable_pgaudit',
  'pgaudit.log'
)
ORDER BY name;

-- 2. Inspect live client sessions: detect plaintext or TLS < 1.3 connections
SELECT
  a.usename,
  a.application_name,
  a.client_addr,
  s.ssl,
  s.version AS tls_version,
  s.cipher,
  s.bits,
  COUNT(*) AS session_count
FROM pg_stat_activity a
LEFT JOIN pg_stat_ssl s ON a.pid = s.pid
WHERE a.backend_type = 'client backend'
GROUP BY 1,2,3,4,5,6,7
ORDER BY s.ssl ASC NULLS FIRST, s.version ASC;

-- 3. Detect legacy MD5 password hashes (PQC-R2 / PQC-I1 Non-Compliant)
SELECT
  rolname,
  rolcanlogin,
  CASE
    WHEN rolpassword IS NULL THEN 'NO_PASSWORD_OR_IAM'
    WHEN rolpassword LIKE 'SCRAM-SHA-256$%' THEN 'SCRAM-SHA-256 (OK)'
    WHEN rolpassword LIKE 'md5%' THEN 'MD5 (NON-COMPLIANT)'
    ELSE 'UNKNOWN/PLAINTEXT (NON-COMPLIANT)'
  END AS auth_hash_type
FROM pg_authid
WHERE rolcanlogin = true
ORDER BY auth_hash_type, rolname;

-- 4. Inspect pg_hba rules (especially critical for AlloyDB Omni)
SELECT line_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules
ORDER BY line_number;

-- 5. Schema crypto-agility audit (PQC-A2): find undersized key/cert/signature columns
SELECT table_schema, table_name, column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
  AND (
    column_name ~* '(cert|pubkey|public_key|signature|sig|jwks|token|x509|pem|key_material)'
  )
  AND data_type IN ('character varying', 'character')
  AND (character_maximum_length IS NOT NULL AND character_maximum_length < 16384)
ORDER BY table_schema, table_name;
```

### 3.3 Client Driver, Auth Proxy & AlloyDB Omni Discovery

```bash
# Check AlloyDB Auth Proxy binary & Go toolchain version (need Go 1.24+ for X25519MLKEM768)
alloydb-auth-proxy --version
go version -m "$(which alloydb-auth-proxy)" | grep -E '^(go|mod\s+cloud.google.com/go/alloydbconn)'

# Audit AlloyDB Omni pods in GKE / Kubernetes for OpenSSL & container versions
kubectl get pods -A -l app.kubernetes.io/managed-by=alloydbomni-operator \
  -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,IMAGE:.spec.containers[*].image
kubectl exec -n alloydb-system <omni-pod> -- openssl version
kubectl exec -n alloydb-system <omni-pod> -- openssl list -kem-algorithms | grep -i mlkem

# Probe TLS 1.3 and hybrid key-share support on AlloyDB Omni or direct endpoint
openssl s_client -connect <HOST>:5432 -starttls postgres -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>&1 \
  | grep -E 'Protocol|Cipher|Server Temp Key|Peer signature|Verify return code'
```

### 3.4 Required CBOM Output Fields

Export findings to your central CMDB / CBOM ledger with the following schema per instance:
`asset_id`, `gcp_project`, `region`, `edition` (`MANAGED` | `OMNI`), `mosca_tier` (`0` | `1` | `2`), `pg_version`, `ssl_mode`, `require_connectors`, `ssl_min_protocol_version`, `tls_sessions_below_1_3_count`, `md5_user_count`, `iam_auth_enabled`, `cluster_cmek_key`, `pitr_cmek_key`, `kms_protection_level`, `kms_rotation_days`, `auth_proxy_version`, `undersized_crypto_columns`, `compliance_status` (`COMPLIANT` | `TRANSITIONAL` | `NON-COMPLIANT`), `open_controls`.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovered Finding | Failed Control | Risk Severity | Required Remediation Action | Blast Radius & Compatibility Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| `sslMode = ALLOW_UNENCRYPTED_AND_ENCRYPTED` | `PQC-T1` | **Critical (P0)** | Set `--ssl-mode=ENCRYPTED_ONLY` or `--require-connectors`. | Breaks any client explicitly passing `sslmode=disable` or old connection poolers without TLS enabled. |
| `ssl_min_protocol_version` is `TLSv1.2` or unset | `PQC-T1` | **High (P0)** | Set database flag `ssl_min_protocol_version=TLSv1.3`. | **Breaks legacy drivers:** OpenSSL < 1.1.1, Java 8u251 and earlier, old `psycopg2` wheel builds, legacy Informatica/SSIS/ODBC connectors. |
| Direct connections using `sslmode=require` / `prefer` | `PQC-T2` | **High (P1)** | Migrate apps to **AlloyDB Auth Proxy / Language Connectors** (`--require-connectors`) OR enforce `sslmode=verify-full` with CA root cert. | `verify-full` rejects IP-based connections if server cert SAN lacks the IP; use PSC DNS name or Auth Proxy. |
| Auth Proxy < v1.12 or Go < 1.24 | `PQC-T3` | **High (P1)** | Upgrade Auth Proxy sidecars/daemons to latest v1.12+ (Go 1.24+ enabling `X25519MLKEM768`) and Language Connectors to 2026+ releases. | **MTU / ClientHello fragmentation:** Hybrid `ML-KEM-768` ClientHello is ~1.5–1.8 KB (spans 2 TCP segments). Inspect NGFWs, IDS/IPS, and custom Envoy/HAProxy middleboxes before production cutover. |
| Cluster or Continuous Backup uses Google-managed key on Tier 0/1 | `PQC-R3`, `PQC-K1` | **High (P1)** | **Caveat:** Cluster CMEK is **creation-time only**. Provision new CMEK-enabled cluster (with `--encryption-key` + `--continuous-backup-encryption-key`) and cut over via Cross-Region Replication or DMS. | Requires blue/green cluster cutover and brief write freeze (seconds to minutes) for Tier 0/1 clusters not initially built with CMEK. |
| Users with `md5` hashes in `pg_authid` or static passwords | `PQC-R2`, `PQC-I1` | **High (P1)** | Enable `alloydb.iam_authentication=on`, migrate service principals to IAM Auth, set `password_encryption=scram-sha-256`, and rotate remaining native passwords. | Old `libpq` < 10 / `pgjdbc` < 42.2 cannot speak SCRAM-SHA-256; resetting `password_encryption` does **not** re-hash existing passwords until `ALTER ROLE ... PASSWORD` is run. |
| Undersized `VARCHAR` columns holding certs/signatures | `PQC-A2` | **Medium (P2)** | `ALTER TABLE ... ALTER COLUMN ... TYPE TEXT` (or `BYTEA`). | In PostgreSQL, widening `VARCHAR(n)` to `TEXT` is a **metadata-only** operation (no table rewrite), but requires brief `ACCESS EXCLUSIVE` lock — schedule with `lock_timeout`. |
| AlloyDB Omni running OpenSSL < 3.5 | `PQC-T1`, `PQC-T4` | **High (P1)** | Upgrade AlloyDB Omni image to OpenSSL 3.5+ release and set `ssl_groups = 'X25519MLKEM768:X25519'` in `postgresql.conf`. | Rolling pod restart required across Omni HA cluster. |

### 4.2 Compensating Controls for Approved `TRANSITIONAL` States

Where managed AlloyDB's direct PostgreSQL endpoint has not yet enabled hybrid `X25519MLKEM768` ahead of Google's Domain 1 (end-2027) completion:
1. **Mandate AlloyDB Auth Proxy / Language Connectors (`--require-connectors`)** so every client traverses an IAM-authenticated mTLS 1.3 tunnel upgraded automatically as Google rolls out PQC proxies.
2. **Enforce Private Service Connect (PSC) + VPC Service Controls (VPC-SC)** with **zero Public IP** (`--no-assign-inbound-public-ip`), eliminating internet exposure to HNDL passive collection.
3. **Track GCP Domain 1 & Domain 2 milestones quarterly** in the enterprise PQC register and re-verify `openssl s_client` / proxy telemetry upon vendor GA announcement.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Target Scope | Target Window | Gate Criteria to Advance |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/Sandbox AlloyDB clusters + AlloyDB Omni lab | Weeks 1–2 | Zero TLS 1.3 handshake failures; MTU/firewall validated with Go 1.24+ Auth Proxy; CMEK backup & restore verified. |
| **Wave 1: Tier 2 (Staging/QA)** | Staging, QA, non-sensitive analytics clusters | Weeks 3–4 | 100% of `pg_stat_ssl` sessions at `TLSv1.3`; zero `md5` logins; load test shows < 1 ms P99 handshake delta. |
| **Wave 2: Tier 1 (High)** | Enterprise operational DBs (3–10 yr shelf-life) | Q1–Q2 2027 | All app drivers & proxies upgraded prior to DB flag enforcement; CMEK cutover complete for non-CMEK clusters. |
| **Wave 3: Tier 0 (Critical)** | Regulated PII/PHI/Financial crown jewels ($\ge$ 10 yr) | Q1–Q3 2027 | Dual-approval CAB sign-off; Cloud HSM CMEK active; `pgaudit` WORM sink live; DR restore from rotated CMEK tested. |

### 5.2 Downtime & Restart Matrix

| Change Operation | Restart / Downtime Impact | Recommended Window |
| :--- | :--- | :--- |
| Upgrading AlloyDB Auth Proxy / Language Connectors | **Zero DB downtime** (rolling app pod/VM restart) | Standard deployment window |
| Setting `password_encryption=scram-sha-256` & `alloydb.iam_authentication=on` | **Zero downtime** (dynamic reload; IAM flag may require reload/brief blip — verify `pending_restart`) | Low-traffic window |
| Setting `--ssl-mode=ENCRYPTED_ONLY` or `--require-connectors` | **No DB restart**, but drops new non-compliant connections immediately | Maintenance window after 100% client readiness |
| Setting `ssl_min_protocol_version=TLSv1.3` | **Instance reload/restart** (~30–90 seconds failover on HA instances) | Approved maintenance window |
| Migrating non-CMEK cluster to CMEK cluster | **Brief write freeze** (1–5 minutes during DMS/logical replication cutover) | Scheduled release weekend |

### 5.3 Rollback Procedure

1. **TLS 1.3 Driver Regression:** Immediately revert `ssl_min_protocol_version` to `TLSv1.2` only for the impacted instance (log an emergency P1 exception ticket expiring in 72 hours):
   ```bash
   gcloud alloydb instances update INSTANCE_ID \
     --cluster=CLUSTER_ID --region=REGION \
     --database-flags=ssl_min_protocol_version=TLSv1.2,password_encryption=scram-sha-256,alloydb.iam_authentication=on
   ```
2. **Auth Proxy Enforcement Breakage:** Temporarily relax `--no-require-connectors` while keeping `--ssl-mode=ENCRYPTED_ONLY` (never roll back to unencrypted).
3. **CMEK Cutover Abort:** Because CMEK migration uses a parallel target cluster, abort by keeping writes pointed at the source cluster until replication lag and smoke tests pass.

### 5.4 Pre-Change Window Checklist

- [ ] `pg_stat_ssl` shows **0 sessions** with `ssl = false` or `version != 'TLSv1.3'` over the last 7 days.
- [ ] All Auth Proxy sidecars / Language Connectors are updated to 2026+ releases (Go 1.24+ / OpenSSL 3.5+).
- [ ] Zero `md5` hashes remain in `pg_authid` for active application accounts.
- [ ] Cloud KMS service agent (`service-<PROJECT_NUMBER>@gcp-sa-alloydb.iam.gserviceaccount.com`) has `roles/cloudkms.cryptoKeyEncrypterDecrypter` on both cluster and continuous-backup keys.
- [ ] Firewall / NGFW teams confirmed large TLS 1.3 hybrid ClientHello packets (~1.8 KB) pass without drops.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Provision Cloud KMS HSM Symmetric CMEK with Automated Rotation (`PQC-K1`, `PQC-K2`, `PQC-K3`)

```bash
PROJECT_ID="your-gcp-project"
PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format="value(projectNumber)")
REGION="us-central1"
KEYRING="alloydb-pqc-kr"
KEY_NAME="alloydb-tier0-cmek"

# Create regional keyring
gcloud kms keyrings create "${KEYRING}" \
  --project="${PROJECT_ID}" --location="${REGION}"

# Create FIPS 140-3 Level 3 Cloud HSM AES-256 symmetric key with 90-day rotation (Tier 0)
gcloud kms keys create "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --purpose="encryption" \
  --protection-level="hsm" \
  --rotation-period="90d" \
  --next-rotation-time="$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)"

# Grant AlloyDB Service Agent encrypt/decrypt access
gcloud kms keys add-iam-policy-binding "${KEY_NAME}" \
  --project="${PROJECT_ID}" \
  --location="${REGION}" \
  --keyring="${KEYRING}" \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-alloydb.iam.gserviceaccount.com" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

### Task 2: Create / Provision PQC-Hardened CMEK AlloyDB Cluster with PSC & Continuous Backup CMEK (`PQC-R1`, `PQC-R3`, `PQC-K1`)

```bash
KMS_KEY="projects/${PROJECT_ID}/locations/${REGION}/keyRings/${KEYRING}/cryptoKeys/${KEY_NAME}"

gcloud alloydb clusters create prod-tier0-cluster \
  --project="${PROJECT_ID}" \
  --region="${REGION}" \
  --database-version="POSTGRES_16" \
  --password="$(gcloud secrets versions access latest --secret=alloydb-breakglass-pw)" \
  --enable-private-service-connect \
  --encryption-key="${KMS_KEY}" \
  --enable-continuous-backup \
  --continuous-backup-recovery-window-days=14 \
  --continuous-backup-encryption-key="${KMS_KEY}"
```

**Equivalent Terraform Snippet (`google_alloydb_cluster` + `google_alloydb_instance`):**

```hcl
resource "google_alloydb_cluster" "tier0" {
  cluster_id       = "prod-tier0-cluster"
  location         = var.region
  database_version = "POSTGRES_16"

  psc_config {
    psc_enabled = true
  }

  encryption_config {
    kms_key_name = google_kms_crypto_key.alloydb_cmek.id
  }

  continuous_backup_config {
    enabled              = true
    recovery_window_days = 14
    encryption_config {
      kms_key_name = google_kms_crypto_key.alloydb_cmek.id
    }
  }
}

resource "google_alloydb_instance" "primary" {
  cluster       = google_alloydb_cluster.tier0.name
  instance_id   = "prod-tier0-primary"
  instance_type = "PRIMARY"

  machine_config {
    cpu_count = 8
  }

  client_connection_config {
    require_connectors = true
    ssl_config {
      ssl_mode = "ENCRYPTED_ONLY"
    }
  }

  database_flags = {
    "ssl_min_protocol_version"   = "TLSv1.3"
    "password_encryption"        = "scram-sha-256"
    "alloydb.iam_authentication" = "on"
    "alloydb.enable_pgaudit"     = "on"
    "pgaudit.log"                = "ddl,role,write"
  }
}
```

### Task 3: Harden Existing AlloyDB Instances (TLS 1.3, Connector Enforcement, IAM Auth & `pgaudit`) (`PQC-T1`, `PQC-T2`, `PQC-I1`, `PQC-I4`)

```bash
# Enforce ENCRYPTED_ONLY, require Auth Proxy/Language Connectors, TLS 1.3, SCRAM-SHA-256, IAM & pgaudit
gcloud alloydb instances update prod-tier0-primary \
  --project="${PROJECT_ID}" \
  --region="${REGION}" \
  --cluster="prod-tier0-cluster" \
  --ssl-mode="ENCRYPTED_ONLY" \
  --require-connectors \
  --database-flags="ssl_min_protocol_version=TLSv1.3,password_encryption=scram-sha-256,alloydb.iam_authentication=on,alloydb.enable_pgaudit=on,pgaudit.log=ddl,role"
```

### Task 4: Migrate Application Authentication to IAM + Upgrade Auth Proxy (`PQC-T3`, `PQC-I1`)

```bash
# 1. Create IAM database user bound to GKE/Cloud Run Workload Identity Service Account
gcloud alloydb users create "app-workload@${PROJECT_ID}.iam" \
  --project="${PROJECT_ID}" \
  --region="${REGION}" \
  --cluster="prod-tier0-cluster" \
  --type="IAM_BASED" \
  --superuser="false"

# 2. Run latest AlloyDB Auth Proxy (v1.12+, Go 1.24+) with PSC & Auto IAM Auth
alloydb-auth-proxy \
  "projects/${PROJECT_ID}/locations/${REGION}/clusters/prod-tier0-cluster/instances/prod-tier0-primary" \
  --psc \
  --auto-iam-authn \
  --address=127.0.0.1 \
  --port=5432
```

For any remaining break-glass native PostgreSQL accounts, rotate passwords so PostgreSQL re-hashes them using `SCRAM-SHA-256`:

```sql
SET password_encryption = 'scram-sha-256';
ALTER ROLE breakglass_dba WITH PASSWORD '<new-high-entropy-secret>';
```

### Task 5: Harden AlloyDB Omni (Self-Managed Only) (`PQC-T1`, `PQC-T4`, `PQC-I2`)

In your AlloyDB Omni `postgresql.conf` / `DBCluster` manifest (OpenSSL 3.5+ image):

```ini
ssl = on
ssl_min_protocol_version = 'TLSv1.3'
ssl_groups = 'X25519MLKEM768:X25519:prime256v1'
password_encryption = 'scram-sha-256'
```

### Task 6: Widen Undersized Certificate/Signature Columns (`PQC-A2`)

```sql
SET lock_timeout = '3s';
ALTER TABLE security_schema.client_certificates
  ALTER COLUMN pem_certificate TYPE TEXT,
  ALTER COLUMN detached_signature TYPE BYTEA;
```

### Task 7: Verification & Compliance Sign-Off Commands

```bash
# 1. Verify GCP control-plane configuration (expect ENCRYPTED_ONLY, requireConnectors=True, TLSv1.3, CMEK)
gcloud alloydb instances describe prod-tier0-primary \
  --project="${PROJECT_ID}" --region="${REGION}" --cluster="prod-tier0-cluster" \
  --format="yaml(clientConnectionConfig,databaseFlags,networkConfig)"

gcloud alloydb clusters describe prod-tier0-cluster \
  --project="${PROJECT_ID}" --region="${REGION}" \
  --format="yaml(encryptionConfig,continuousBackupConfig.encryptionConfig,pscConfig)"

# 2. Verify zero non-TLS-1.3 sessions and zero MD5 hashes inside PostgreSQL
psql "host=127.0.0.1 port=5432 dbname=appdb user=app-workload@${PROJECT_ID}.iam" -c "
  SELECT version, COUNT(*) FROM pg_stat_ssl GROUP BY version;
  SELECT COUNT(*) AS md5_users FROM pg_authid WHERE rolpassword LIKE 'md5%';
"
# Expected: only 'TLSv1.3' rows; md5_users = 0.

# 3. Verify CMEK backup creation & restore drill (isolated test cluster)
gcloud alloydb backups create "pqc-verify-$(date +%Y%m%d)" \
  --project="${PROJECT_ID}" --region="${REGION}" \
  --cluster="prod-tier0-cluster" \
  --encryption-key="${KMS_KEY}"
```

---

## 7. Database User & Application Team FAQ

**Q1: Will enforcing TLS 1.3 and PQC break our application or cause downtime?**  
If your application connects through an up-to-date **AlloyDB Auth Proxy (v1.12+)** or **AlloyDB Language Connector**, there is zero code rewrite required. Enforcing `ssl_min_protocol_version=TLSv1.3` triggers a short instance reload/failover (30–90 seconds on HA instances) scheduled during your maintenance window, and only breaks outdated drivers (e.g., OpenSSL < 1.1.1, Java 8 early builds, legacy `psycopg2` wheels).

**Q2: Do we need to change our connection strings?**  
If you already connect to `127.0.0.1:5432` via the AlloyDB Auth Proxy sidecar, your connection string stays unchanged (switching to `--auto-iam-authn` lets you remove static passwords from your app config). If you connect directly to the AlloyDB IP/PSC endpoint, you must update `sslmode=require` to `sslmode=verify-full` and supply `sslrootcert=<ca-bundle.pem>`—or better yet, adopt the AlloyDB Auth Proxy or Language Connector.

**Q3: Why do we have to upgrade the AlloyDB Auth Proxy if AlloyDB already uses TLS 1.3?**  
Older Auth Proxy binaries were compiled with older Go standard libraries that only perform classical ECDHE (`X25519`). Upgrading to Auth Proxy v1.12+ (Go 1.24+) automatically enables hybrid post-quantum key exchange (`X25519MLKEM768`) as Google's Domain 1 endpoints negotiate it—giving you PQC transit protection with zero app changes.

**Q4: What is the performance or latency impact of TLS 1.3 and hybrid `ML-KEM`?**  
TLS 1.3 actually *reduces* handshake round trips from 2-RTT (TLS 1.2) to 1-RTT. Hybrid `X25519MLKEM768` adds roughly **0.2–0.5 ms** to *initial connection setup* and ~1.2 KB to the handshake payload, with **zero impact on query execution throughput** once a pooled connection is established. Always use connection pooling (PgBouncer / HikariCP / `pgxpool`).

**Q5: Do we need to re-encrypt or rewrite our existing AlloyDB tables for PQC?**  
No. AlloyDB already encrypts all storage blocks with **AES-256**, which is quantum-resilient under NIST and NSA CNSA 2.0. You only need a cluster migration if a Tier 0/1 cluster was originally created with Google-managed keys and your compliance policy now requires Customer-Managed Encryption Keys (CMEK).

**Q6: We get `SSL error: unsupported protocol` or `TLS handshake timeout` after Wave 0 cutover — how do we troubleshoot?**  
- `unsupported protocol` / `no protocols available`: Your client driver/OpenSSL is stuck on TLS 1.2. Check `python -c "import ssl; print(ssl.OPENSSL_VERSION)"` or `java -version`, and upgrade to OpenSSL 3.x / JDK 21+ / latest Auth Proxy.
- `TLS handshake timeout` (hanging after ClientHello): An intermediate firewall or packet inspector is dropping multi-packet (> 1500 byte) hybrid `ML-KEM` ClientHello frames. Engage Network Security to inspect MTU/PMTUD and stateful TLS inspection policies.
- `FATAL: connection requires a valid client certificate` or `connector required`: `--require-connectors` is enabled; route the client through AlloyDB Auth Proxy or a Language Connector.

**Q7: Does `SCRAM-SHA-256` require users to reset their passwords?**  
Yes—changing `password_encryption = 'scram-sha-256'` only affects *newly set* passwords. Any existing account still hashed with `md5` must either migrate to **IAM Database Authentication** (strongly preferred) or run `ALTER ROLE ... PASSWORD` once to store a `SCRAM-SHA-256` verifier.

---

## See Also

- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP Cloud SQL (PostgreSQL, MySQL, SQL Server)](cloud-sql.md)
- [SOP: GCP Cloud Spanner](spanner.md)
- [SOP: GCP Cloud Bigtable](bigtable.md)
- [SOP: GCP Cloud Firestore](firestore.md)
