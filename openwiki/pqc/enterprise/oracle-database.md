---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration for Oracle Database"
description: "Oracle Database 19c (LTS, RU 19.32+), 23ai, and Oracle AI Database 26ai deployed On-Premises, on Exadata (Exadata Database Machine / ExaCC), OCI (Base Database Service, ExaDB-D, Autonomous Database."
tags: [pqc, security, cryptography, sop, oracle-database, oracle-26ai, oracle-23ai, oracle-19c, goldengate, data-guard, exadata, autonomous-db, okv, tde, ml-kem, ml-dsa, data-safe, tls-1.3]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration for Oracle Database

> **SOP ID:** `SOP-PQC-ORACLE-001`  
> **Parent Standard:** [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 13, 2026 (Expanded for Oracle 19c RU 19.32+ Next-Gen Crypto Provider, `ML-DSA` / JDK 24 `orapki`, GoldenGate, Data Guard, Exadata, Autonomous DB & DB@AWS)  
> **Applies To:** Oracle Database **19c (LTS, RU 19.32+)**, **23ai**, and **Oracle AI Database 26ai** deployed On-Premises, on Exadata (Exadata Database Machine / ExaCC), OCI (Base Database Service, ExaDB-D, Autonomous Database Serverless/Dedicated), **Oracle Database@Azure**, **Oracle Database@Google Cloud**, and **Oracle Database@AWS**; plus **Oracle Data Guard**, **Oracle GoldenGate (21c/23ai Microservices)**, RMAN, Data Pump, **Oracle Key Vault (OKV)**, **Oracle Data Safe**, and all Oracle Client Drivers (JDBC Thin, ODP.NET, OCI, Oracle Instant Client, Python `python-oracledb`).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Oracle Database is one of the first major enterprise RDBMS platforms to ship **native NIST Post-Quantum Cryptography** directly in its database kernel and client networking stack.

### Shared Responsibility Boundary

| Cryptographic Layer | On-Premises & Exadata | OCI BaseDB / ExaDB-D / Oracle DB@Azure / DB@GCP | Oracle Autonomous Database (Serverless / Dedicated) |
| :--- | :--- | :--- | :--- |
| **SQL*Net Transport (`TCPS` TLS 1.3 & Hybrid `ML-KEM`)** | **Customer:** Owns DB/client RU patching, `sqlnet.ora`/`listener.ora` (`TLS_VERSION=1.3`, `TLS_KEY_EXCHANGE_GROUPS=hybrid`), and X.509 wallets. | **Shared:** Oracle supplies RU/23ai/26ai binaries & private cloud interconnect; **Customer** configures `sqlnet.ora`, enforces TCPS TLS 1.3, and upgrades app drivers. | **Shared:** Oracle enforces mTLS/TLS 1.3 on the server listener (and rolls out PQC groups); **Customer** disables 1-way non-TLS access where required and upgrades clients. |
| **Transparent Data Encryption (TDE) & Disks** | **Customer:** Enforces `AES256` (or `AES256-XTS` in 26ai) tablespace encryption, `WALLET_ROOT`/`TDE_CONFIGURATION`, and OKV/HSM integration. | **Shared:** TDE is mandatory by default on cloud DBs; **Customer** verifies `AES256` (no legacy `AES128` migrated tablespaces) and attaches **OCI Vault / Azure Key Vault / GCP Cloud KMS / OKV**. | **Oracle** manages TDE `AES256`; **Customer** enables Customer-Managed Keys (CMK) via OCI Vault, Azure Key Vault, or GCP Cloud KMS on Dedicated/Serverless tiers. |
| **FIPS 140-3 Enforcement (`fips.ora`)** | **Customer:** Enables FIPS 140-3 mode (`SSLFIPS_140=TRUE` / 26ai unified `FIPS_140`) across DB server and clients. | **Customer:** Enables FIPS mode inside DB homes and validates compliance via Oracle Data Safe. | **Oracle:** Operates FIPS-validated cryptographic modules at the service tier. |
| **Backups (RMAN) & Data Guard Replication** | **Customer:** Configures `AES256` RMAN encryption and TCPS TLS 1.3 hybrid redo transport (`LOG_ARCHIVE_DEST_n`). | **Shared:** Cloud Object Storage backups use AES-256; **Customer** enforces TCPS TLS 1.3 for cross-region Data Guard and RMAN `AES256`. | **Oracle:** Manages encrypted autonomous backups and Autonomous Data Guard. |
| **Posture Auditing & Identity** | **Customer:** Registers targets in **Oracle Data Safe** (Cryptographic Posture Assessment), migrates from DB passwords to Entra ID / OCI IAM / Kerberos / mTLS. | **Customer:** Enables Data Safe across OCI/Azure/GCP targets; federates auth via Entra ID (DB@Azure), Cloud IAM (DB@GCP/OCI), or OKV/mTLS. | **Customer:** Configures IAM/Entra ID auth and Data Safe posture monitoring. |

### December 2026 Vendor PQC Readiness Snapshot

* **Oracle AI Database 26ai & Oracle Database 23ai (Native PQC Enabled by Default):**
  * Ships the **Next-Generation Cryptographic Provider** enabled out of the box, with native support for **NIST FIPS 203 (`ML-KEM`)**, **FIPS 204 (`ML-DSA`)**, and **FIPS 205 (`SLH-DSA`)** plus **FIPS 140-3** compliance.
  * **Hybrid & Pure `ML-KEM` TLS 1.3 Key Exchange:** Controlled via `TLS_KEY_EXCHANGE_GROUPS` in `sqlnet.ora`/`listener.ora` (`(hybrid, ml-kem, ec)`), supporting hybrid groups (`X25519MLKEM768`, `SecP256r1MLKEM768`) and pure groups (`MLKEM512`, `MLKEM768`, `MLKEM1024`) exclusively over **TLS 1.3**.
  * **Post-Quantum Digital Signatures (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`):** Supported for TLS 1.3 server/client certificate authentication. Creating and managing `ML-DSA` certificates requires **`orapki` bundled with JDK 24 or later**. Expect larger wallet footprints (~2.4 KB+ per `ML-DSA` signature) and minor handshake latency (~2–30 ms depending on network RTT/cert chain).
  * **Default TDE Algorithm Upgrade:** Oracle 26ai sets **`AES256`** as the default TDE tablespace and column algorithm (replacing legacy `AES128`/`AES192`) and introduces **`AES256-XTS`** tablespace mode, alongside *Deep Data Security* identity-aware controls for AI workloads.
  * **Parameter & Utility Modernization:** Oracle transitions `SSL_*` parameters to `TLS_*` (`TLS_VERSION`, `TLS_CIPHER_SUITES`, `TLS_KEY_EXCHANGE_GROUPS`), deprecates `SQLNET.ENCRYPTION_WALLET_LOCATION` in favor of `WALLET_ROOT` + `TDE_CONFIGURATION`, and absorbs legacy `mkstore` into **`orapki`**.
* **Oracle Database 19c LTS — RU 19.32+ Backported Next-Generation Cryptographic Provider (Major 2026 Update!):**
  * Earlier 19c installations use Oracle's *Legacy* cryptographic provider (supporting classical TLS 1.3 on 19.15+ RUs, no PQC).
  * Starting with **Release Update `19.32` (mid-2026) and later**, Oracle backported the **Next-Generation Cryptographic Provider** to 19c LTS—unlocking **FIPS 140-3**, **TLS 1.3 hybrid `ML-KEM`**, and **`ML-DSA`** directly on 19c without waiting for a 26ai major upgrade!
  * **Activation Prerequisite:** On 19.32+, the Next-Gen provider is *opt-in*: DBAs switch providers via Oracle's utility script (`set_crypto_provider.py` / `crypto_provider.py next-generation`), which **requires a binary relink and planned instance downtime** (and automatically disables TLS 1.0/1.1 and weak legacy ciphers).
* **Replication, High Availability & Cloud Ecosystem:**
  * **Oracle Data Guard & Exadata:** Redo transport (`LOG_ARCHIVE_DEST_n`) runs over TCPS TLS 1.3 hybrid `ML-KEM`; Exadata hardware accelerates hybrid crypto while preserving Platinum/Diamond sub-30s / sub-3s failover SLAs.
  * **Oracle GoldenGate (21c/23ai Microservices):** Distribution Service and Receiver Service encrypt cross-cloud logical replication trails over TLS 1.3 using updated OS/Java/OCI crypto stacks (`oggca`/AdminClient TLS profiles)—eliminating HNDL interception of live CDC streams.
  * **Oracle Autonomous Database (ADB-S / ADB-D):** Automatically inherits Oracle-managed TLS 1.3 hybrid PQC, FIPS 140-3, and TDE `AES256` with zero manual DB patching (customers attach CMKs via OCI Vault, Azure Key Vault, GCP Cloud KMS, or AWS KMS).
  * **Oracle Key Vault (OKV):** Centralizes lifecycle, wallet, and TDE master key management across classical and post-quantum hybrid keys for On-Premises, Exadata, OCI, DB@Azure, DB@GCP, and DB@AWS fleets.
* **Oracle Native Network Encryption (NNE) Deprecation Warning:**
  * Legacy Oracle NNE (`SQLNET.ENCRYPTION_SERVER = REQUIRED`) relies on classical Diffie-Hellman key exchange without X.509 server authentication and **cannot negotiate NIST hybrid `ML-KEM`**. Under `STD-DATA-PQC-001`, **NNE is `NON-COMPLIANT` for `PQC-T1`/`PQC-T2`** and must be migrated to **TCPS TLS 1.3** (`TLS_VERSION=1.3` + `TLS_KEY_EXCHANGE_GROUPS=(hybrid, ml-kem, ec)`).
* **Oracle Data Safe — Cryptographic Posture Assessment:**
  * Provides automated fleet-wide CBOM discovery across on-prem, Exadata, OCI, DB@Azure, DB@GCP, and DB@AWS targets—flagging TLS < 1.3, legacy 3DES wallets, expiring certs, AES-128 tablespaces, and missing `TLS_KEY_EXCHANGE_GROUPS` quantum-readiness settings.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Oracle Database Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol (SQL*Net)** | **TCPS with TLS 1.3 mandatory** (`TLS_VERSION=1.3`) AND hybrid PQC (`TLS_KEY_EXCHANGE_GROUPS=(hybrid)` on 23ai/26ai); plaintext TCP port `1521` closed/disabled. | **TCPS with TLS 1.3 mandatory** (`SQLNET.SSL_VERSION=1.3`) on Oracle 19c LTS over private VNet/VPC/Exadata network with documented upgrade plan to 23ai/26ai. | Plaintext TCP `1521`, **Oracle NNE only** without TCPS TLS 1.3, TLS 1.2/1.1/1.0, or `SQLNET.ALLOW_WEAK_CRYPTO_CLIENTS=TRUE`. |
| **PQC-T2** | **Certificate & DN Verification** | `SSL_SERVER_DN_MATCH=ON` (or `TLS_SERVER_DN_MATCH=ON`) and full CA validation on all clients/DB links. | Same as Compliant (no transitional exception). | `SSL_SERVER_DN_MATCH=OFF`, `ezTLS` (encryption-only without cert verification) on production Tier-0/1, or unverified server certs. |
| **PQC-T3** | **Oracle Client Drivers** | **Oracle Instant Client / OCI / ODP.NET / JDBC Thin 23ai or 26ai** (on JDK 24+ or native 26ai crypto) & `python-oracledb` 2.5+ (Thin/Thick) negotiating hybrid `ML-KEM`. | Oracle Client 19c (latest RU) / JDBC 21c+ on JDK 21 enforcing TCPS TLS 1.3 + `SSL_SERVER_DN_MATCH=ON` awaiting 26ai upgrade. | Legacy 11g/12c/18c Oracle Clients, `cx_Oracle` (EOL), `ojdbc8` on JDK 8 incapable of TLS 1.3. |
| **PQC-T4** | **Data Guard, RAC & DB Links** | Data Guard redo transport, GoldenGate, and Database Links all run over **TCPS TLS 1.3 + hybrid `ML-KEM`**. | TCPS TLS 1.3 classical over isolated private peering/FastConnect/ExpressRoute (19c LTS). | Unencrypted Data Guard redo shipping, plaintext `DATABASE LINK` connections, or NNE-only replication. |
| **PQC-T5** | **Data Pump & External Feeds** | Data Pump (`expdp`) encrypted with `ENCRYPTION_ALGORITHM=AES256` transferred via OpenSSH 9.9+ PQC SFTP or cloud Object Storage TLS 1.3 hybrid. | `AES256` Data Pump dumpfiles moved over TLS 1.3 / modern ECDH SFTP. | Unencrypted `.dmp` files, `AES128` Data Pump exports, or RSA-2048 PGP encrypted extracts. |
| **PQC-R1** | **TDE Storage Cipher** | All user, SYSTEM, SYSAUX, UNDO, and TEMP tablespaces encrypted with **TDE `AES256`** (or `AES256-XTS` in 26ai); `ENCRYPT_NEW_TABLESPACES=ALWAYS`. | None — `AES256` TDE is universally supported on 19c/23ai/26ai today. | Unencrypted tablespaces, **`AES128`** / `AES192` / `3DES168` tablespaces or columns, or unencrypted TEMP/UNDO/spill disks. |
| **PQC-R2** | **Hashing, Checksums & Auth Verifiers** | `SQLNET.ALLOWED_LOGON_VERSION_SERVER=12a` (`12C` PBKDF2-SHA512 password verifiers only); SHA-384/512 cert & `DBMS_CRYPTO` digests. | `12C` verifiers with SHA-256 certs during PKI migration. | `10G` or `11G` password verifiers in `DBA_USERS.PASSWORD_VERSIONS`, MD5/SHA-1 in `DBMS_CRYPTO`, or legacy 3DES wallets. |
| **PQC-R3** | **RMAN Backups & Archives** | `CONFIGURE ENCRYPTION FOR DATABASE ON`, `CONFIGURE ENCRYPTION ALGORITHM 'AES256'`, backed by OKV/Cloud KMS + immutable Object Storage retention lock. | `AES256` RMAN backups with RSA-4096 cloud KMS master key wrapping + rotation plan. | Unencrypted RMAN backups, `AES128` RMAN encryption, or password-only RMAN backups with weak/static passphrases. |
| **PQC-R4** | **Column Encryption & Data Redaction** | TDE Column Encryption using `AES256` + `NOMAC`/`SHA512` (or `DBMS_CRYPTO.ENCRYPT_AES256` with KMS-managed keys) for Tier-0 columns. | TDE `AES256` column encryption backed by OKV/HSM with RSA-4096 cloud KMS wrapper queued for re-key. | `3DES168` / `AES128` TDE columns or homegrown RSA/DES PL/SQL encryption functions. |
| **PQC-K1** | **TDE Master Keystore & Wrapping** | **Oracle Key Vault (OKV)**, **OCI Vault**, or **GCP Cloud KMS** (symmetric AES-256 KEK) via `WALLET_ROOT` + `TDE_CONFIGURATION` (`KEYSTORE_CONFIGURATION=OKV|OCI|GCP`). | **Azure Key Vault Managed HSM** (RSA-4096 wrapping for DB@Azure) or FIPS-hardened local auto-login PKCS#12 AES-256 wallet only on standalone dev/test. | Deprecated `SQLNET.ENCRYPTION_WALLET_LOCATION`, legacy 3DES `.p12` wallet, or unprotected local wallet files on Tier-0/1 Prod without OKV/KMS. |
| **PQC-K2** | **KMS / HSM & FIPS 140-3** | FIPS 140-3 enabled (`SSLFIPS_140=TRUE` / 26ai `FIPS_140`) backed by FIPS 140-3 HSM (OKV + HSM, OCI Vault HSM, Cloud KMS). | FIPS 140-2/3 KMS (e.g., Azure Key Vault Managed HSM) on verified PQC roadmap. | FIPS disabled on regulated workloads, EOL HSM appliances, or unbacked-up TDE wallets. |
| **PQC-K3** | **TDE Master Key Rotation** | Automated annual ($\le$ 90d Tier-0) online master key re-key (`ADMINISTER KEY MANAGEMENT SET KEY ... FORCE KEYSTORE ... WITH BACKUP`) + tested RMAN restore. | Annual manual re-key runbook with verified backup/restore drill. | Never-rotated TDE master keys or missing wallet backups (permanent data loss risk). |
| **PQC-K4** | **Key Migration & Export** | Wallet-to-OKV/KMS migration over TCPS TLS 1.3; key exports protected with AES-256/PQC ceremony. | Isolated HSM/OKV enrollment over TLS 1.3 with audited ceremony. | Copying `ewallet.p12` / `cwallet.sso` across hosts over unencrypted channels or sharing keys across Prod/Non-Prod. |
| **PQC-I1** | **Database Authentication** | Centrally Managed Users (CMU) with **Microsoft Entra ID**, **OCI IAM**, **GCP IAM / OIDC**, Kerberos, or short-lived `ML-DSA`/ECDSA mTLS certs. | Short-lived federated OAuth2/IAM tokens or `12C` SHA-512 verifier passwords rotated $\le$ 30d via Vault/CyberArk. | Shared DBA accounts, static application passwords never rotated, `10G`/`11G` verifiers, or `REMOTE_OS_AUTHENT=TRUE`. |
| **PQC-I2** | **Wallet PKI & Certificates** | Automated $\le$ 90-day leaf cert enrollment into Oracle wallets via `orapki` + ACME/Vault PKI; ready for `ML-DSA` (26ai) certs. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certs in PKCS#12 AES-256 wallets. | 5–10 year self-signed wallets, legacy 3DES PKCS#12 wallets, or legacy `mkstore` unmanaged stores. |
| **PQC-I3** | **Patch & Driver Verification** | Quarterly Oracle Release Updates (RUs), Instant Client, and JDBC JARs verified via Oracle cryptographic digests/signatures. | Verified SHA-256 digests in internal Nexus/Artifactory mirror. | Unpatched DBs (> 2 quarters behind RU) or unverified third-party JDBC drivers. |
| **PQC-I4** | **Unified Auditing & Data Safe** | **Unified Auditing** enabled (`PURE_UNIFIED_AUDITING`) streaming to **Oracle Data Safe** + immutable WORM Object Storage archival. | Unified Auditing exported to SIEM with immutable storage retention. | Traditional mutable `AUD$` table only, auditing disabled, or Data Safe posture assessment not onboarded. |
| **PQC-A1** | **Externalized Crypto Config** | `sqlnet.ora`, `listener.ora`, `tnsnames.ora`, and `fips.ora` managed via Ansible/Terraform/OCI Fleet; Data Safe automated CBOM. | Version-controlled `TNS_ADMIN` configs; quarterly Data Safe CBOM export. | Ad-hoc manual `sqlnet.ora` edits, hard-coded JDBC cipher strings, or custom crypto in PL/SQL packages. |
| **PQC-A2** | **Column & Buffer Sizing** | Custom tables storing public keys, X.509 certs, or digital signatures use `CLOB`/`BLOB` or `VARCHAR2(32767)`/`RAW(32767)` (`MAX_STRING_SIZE=EXTENDED`). | Audited and scheduled for `CLOB`/`BLOB` expansion before `ML-DSA`/`SLH-DSA` rollout. | `VARCHAR2(4000)` or `RAW(2000)` columns storing certs/signatures (will fail with `ORA-12899` on 10–49 KB PQC artifacts). |
| **PQC-A3** | **Lifecycle & Vendor Governance** | Active upgrade plan from 19c LTS to **Oracle AI Database 26ai** for Tier-0/1 estates; Data Safe licensed/enabled. | 19c RU cadence current with 26ai upgrade budgeted for 2027. | Running EOL Oracle 11g/12c/18c/21c databases in production. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Database-Level SQL Cryptographic Posture Discovery

Run as `SYSDBA` (or a read-only security auditor role) across every CDB and PDB:

```sql
-- 1. Database version, FIPS mode, and TDE keystore configuration parameters
SELECT banner_full FROM v$version;
SELECT name, value FROM v$parameter
WHERE name IN ('wallet_root', 'tde_configuration', 'encrypt_new_tablespaces',
               'sec_case_sensitive_logon', 'max_string_size');

-- 2. Inspect active client connections: detect plaintext TCP, legacy NNE, TLS 1.2 vs TLS 1.3!
SELECT s.username,
       s.machine,
       s.program,
       sci.authentication_type,
       sci.client_version,
       sci.client_driver,
       sci.network_service_banner
FROM   v$session s
JOIN   v$session_connect_info sci ON s.sid = sci.sid AND s.serial# = sci.serial#
WHERE  s.type = 'USER'
  AND (sci.network_service_banner LIKE '%Encryption%'
    OR sci.network_service_banner LIKE '%TLS%'
    OR sci.network_service_banner LIKE '%TCP%'
    OR sci.network_service_banner LIKE '%Crypto%')
ORDER BY s.machine, s.program;

-- 3. Audit TDE Wallet Status & Keystore Type (FLAG FILE wallets on Tier-0/1 Prod; target OKV/OCI/AZURE/GCP)
SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, keystore_mode
FROM   v$encryption_wallet;

-- 4. Audit Tablespace Encryption Algorithms (FLAG any NO or AES128/AES192/3DES168!)
SELECT ts.con_id,
       ts.name AS tablespace_name,
       NVL(ets.encryptionalg, 'UNENCRYPTED') AS algorithm,
       ets.status,
       ets.masterkey_activated
FROM   v$tablespace ts
LEFT JOIN v$encrypted_tablespaces ets
  ON ts.ts# = ets.ts# AND ts.con_id = ets.con_id
ORDER BY ts.con_id, algorithm;

-- 5. Audit TDE Master Key Age (flag keys older than 365 days / 90 days for Tier-0)
SELECT con_id, key_id, key_use, keystore_type, creation_time, activation_time,
       TRUNC(SYSDATE - CAST(activation_time AS DATE)) AS key_age_days
FROM   v$encryption_keys
ORDER BY key_age_days DESC;

-- 6. Audit TDE Column Encryption Algorithms & Legacy Password Hashes (10G/11G)
SELECT owner, table_name, column_name, encryption_alg, integrity_alg
FROM   dba_encrypted_columns;

SELECT username, account_status, authentication_type, password_versions
FROM   dba_users
WHERE  account_status = 'OPEN'
  AND  (password_versions LIKE '%10G%' OR password_versions LIKE '%11G%');

-- 7. Check Schema Columns Storing Certs/Keys/Signatures That Could Truncate PQC Artifacts (PQC-A2)
SELECT owner, table_name, column_name, data_type, data_length
FROM   dba_tab_columns
WHERE  owner NOT IN ('SYS','SYSTEM','XDB','MDSYS','CTXSYS','ORDSYS','WMSYS','DBSNMP')
  AND  REGEXP_LIKE(column_name, '(CERT|PUBKEY|PUBLIC_KEY|SIGNATURE|X509|JWT|TOKEN)', 'i')
  AND  data_type IN ('VARCHAR2', 'RAW', 'CHAR')
  AND  data_length < 16384;
```

### 3.2 Host Config, Wallet & Live TCPS Probe

```bash
# 1. Inspect sqlnet.ora, listener.ora, and fips.ora on DB server
TNS_DIR="${TNS_ADMIN:-$ORACLE_HOME/network/admin}"
grep -iE "TLS_|SSL_|ENCRYPTION_|CRYPTO_|LOGON_VERSION|FIPS" \
  "$TNS_DIR/sqlnet.ora" "$TNS_DIR/listener.ora" "$TNS_DIR/fips.ora" 2>/dev/null

# 2. Inspect Oracle Wallet cipher & certificate expiration/key algorithm via orapki
orapki wallet display -wallet "$WALLET_ROOT/tls" -summary

# 3. Check RMAN default encryption settings
rman target / <<'EOF'
SHOW ENCRYPTION FOR DATABASE;
SHOW ENCRYPTION ALGORITHM;
EOF

# 4. Probe TCPS listener (port 2484) for TLS 1.3 & hybrid ML-KEM support using OpenSSL 3.5+
openssl s_client -connect "${ORACLE_HOST}:2484" \
  -servername "$ORACLE_HOST" \
  -tls1_3 \
  -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Peer signature|Verify return code"

# 5. Check Oracle 19c RU level & active Cryptographic Provider (Legacy vs Next-Generation on 19.32+)
"$ORACLE_HOME/OPatch/opatch" lspatches | grep -iE "Database Release Update|19\.3[2-9]|23\.|26\."
ls -la "$ORACLE_HOME/lib/libnnz*" 2>/dev/null

# 6. Audit Oracle GoldenGate Microservices (21c/23ai) Distribution & Receiver Paths for TLS 1.3 (run on OGG host)
curl -sk -u "$OGG_USER:$OGG_PASS" "https://${OGG_HOST}:443/services/v2/config/files" | grep -iE "tls|ssl|cipher|wallet"
# Also check Data Guard redo transport aliases & Database Links for plaintext TCP 1521!
sqlplus -s / as sysdba <<'EOF'
SELECT dest_id, status, destination, target FROM v$archive_dest WHERE destination IS NOT NULL;
SELECT owner, db_link, host FROM dba_db_links;
EOF
```

### 3.3 Oracle Data Safe Cryptographic Posture Assessment (Fleet CBOM)

For OCI, DB@Azure, DB@GCP, and registered on-prem/Exadata fleets, trigger an automated **Data Safe Security / Cryptographic Posture Assessment** via OCI CLI:

```bash
# Run on-demand Security Assessment (includes Cryptographic Posture findings & CBOM)
oci data-safe security-assessment create \
  --compartment-id "$COMPARTMENT_OCID" \
  --target-id "$TARGET_DB_OCID" \
  --display-name "PQC-Crypto-Posture-$(date +%Y%m%d)"

# Export cryptographic posture findings (TLS version, weak wallets, expiring certs, PQC readiness)
oci data-safe finding list \
  --security-assessment-id "$ASSESSMENT_OCID" \
  --severity HIGH \
  --query 'data[].{key:key, title:title, category:category, status:severity, details:summary}' \
  --output table
```

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Finding | Control Violated | Remediation Action | Target Compliance State |
| :--- | :--- | :--- | :--- |
| Active sessions on TCP `1521` or using NNE (`AES256 Encryption service adapter`) without TCPS | `PQC-T1`, `PQC-T2` | Enable TCPS listener on `2484` with `TLS_VERSION=1.3`, migrate TNS aliases & JDBC URLs to `PROTOCOL=TCPS`, then close port `1521`. | `COMPLIANT` (23ai/26ai hybrid) or `TRANSITIONAL` (19c TLS 1.3) |
| Oracle 23ai/26ai listener negotiating classical ECDHE only | `PQC-T1` | Set `TLS_KEY_EXCHANGE_GROUPS = (hybrid)` in `sqlnet.ora` & `listener.ora`; upgrade clients to 23ai/26ai. | `COMPLIANT` |
| Tablespaces showing `UNENCRYPTED` or `AES128` in `V$ENCRYPTED_TABLESPACES` | `PQC-R1` | Run online tablespace encryption/re-key (`ALTER TABLESPACE ... ENCRYPTION ONLINE USING 'AES256' ENCRYPT/REKEY`). | `COMPLIANT` |
| `V$ENCRYPTION_WALLET` shows local `FILE` wallet on Tier-0/1 Prod | `PQC-K1`, `PQC-K2` | Migrate TDE master key to **Oracle Key Vault (OKV)**, **OCI Vault**, **Azure Key Vault** (DB@Azure), or **GCP Cloud KMS** (DB@GCP). | `COMPLIANT` (OKV/OCI/GCP) or `TRANSITIONAL` (Azure HSM RSA-4096) |
| `DBA_USERS.PASSWORD_VERSIONS` includes `10G` or `11G` | `PQC-R2`, `PQC-I1` | Set `SQLNET.ALLOWED_LOGON_VERSION_SERVER=12a`, reset affected user passwords to drop legacy hashes, or migrate users to Entra ID/IAM. | `COMPLIANT` |
| RMAN `ENCRYPTION ALGORITHM` is `AES128` or `OFF` | `PQC-R3` | Execute `CONFIGURE ENCRYPTION FOR DATABASE ON;` and `CONFIGURE ENCRYPTION ALGORITHM 'AES256';`. | `COMPLIANT` |

### Blast Radius & Migration Risk Analysis

1. **NNE → TCPS Migration Impact (Biggest Operational Change in Oracle Estates):**
   * Unlike NNE (which encrypts silently over port `1521` without certificates), **TCPS requires**: (a) a server wallet on every RAC/Data Guard node, (b) updating every client `tnsnames.ora` / EZConnect string (`tcps://host:2484/svc?ssl_server_dn_match=true`) / JDBC URL, and (c) distributing the enterprise Root CA to every client truststore (OS store, Java `cacerts`, or client wallet).
   * **Mitigation:** Run **dual-protocol listeners** (existing TCP `1521` with NNE `AES256` + new TCPS `2484` with TLS 1.3) during the migration window. Track `V$SESSION_CONNECT_INFO` daily until 100% of applications move to `2484`, then disable `1521` via firewall/listener removal.
2. **Legacy Driver & `10G`/`11G` Auth Breakage:**
   * Clients using Oracle Instant Client 11g/12c or `ojdbc8` on JDK 8 cannot negotiate TLS 1.3 or `12a` logon verifiers (`ORA-28040` / `ORA-29024`). Inventory `V$SESSION_CONNECT_INFO.CLIENT_VERSION` and `CLIENT_DRIVER` for at least 30 days (including quarterly batch jobs) before restricting protocols.
3. **Online Tablespace Re-Key I/O Overhead (`AES128` → `AES256`):**
   * Re-keying a multi-terabyte tablespace from `AES128` to `AES256` performs full datafile rewrite I/O (unlike rotating the TDE *master* key, which is near-instant!). Schedule `ENCRYPTION ONLINE REKEY` during off-peak I/O windows and monitor Exadata/ASM/Data Guard redo apply lag.
4. **Hybrid `ML-KEM` Handshake Size & Oracle Connection Manager (CMAN) / Load Balancers:**
   * Hybrid `ECDHE+ML-KEM` ClientHello (~1.6 KB) traverses two Ethernet frames. Validate Oracle Connection Manager (CMAN), F5/NetScaler VIPs, and Azure/GCP cross-cloud private interconnects in Wave 0 so TCP segmentation does not stall `TCPS` handshakes.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Key Deliverables | Gate Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Dev/QA CDBs & Sandbox 26ai instances | Tier 2 | Deploy 26ai clients + TCPS `2484` + `TLS_VERSION=1.3` + `TLS_KEY_EXCHANGE_GROUPS=(hybrid)` + `fips.ora` + Data Safe onboarding. | `V$SESSION_CONNECT_INFO` shows TLS 1.3 + hybrid PQC; zero `ORA-29024` / `ORA-28759` errors. |
| **Wave 1: Reporting & Tier-2 Prod** | Non-critical operational & analytics DBs | Tier 2 | Dual-port TCPS `2484` cutover, `AES256` RMAN & new tablespaces, drop `10G`/`11G` verifiers. | 0 sessions on port `1521` for 14 days; port `1521` closed. |
| **Wave 2: High Prod (ERP/CRM)** | Tier-1 RAC & Data Guard clusters (On-Prem, OCI, @Azure, @GCP) | Tier 1 | Upgrade to 23ai/26ai (or 19c latest RU bridge), migrate local wallets to OKV/Cloud KMS, migrate Data Guard & DB Links to TCPS TLS 1.3, re-key any `AES128` tablespaces. | Data Guard redo lag normal over TCPS TLS 1.3; RMAN restore drill passed with rotated master key. |
| **Wave 3: Critical Prod (Core Banking/PHI)** | Tier-0 Exadata / Autonomous / Financial ledgers | Tier 0 | Mandatory **Oracle 26ai** upgrade for native `TLS_KEY_EXCHANGE_GROUPS=(hybrid)`, FIPS 140-3, OKV/OCI Vault/GCP KMS HSM, 90-day master key rotation, WORM RMAN backups, Unified Auditing + Data Safe. | 100% Data Safe Cryptographic Posture pass; executive & compliance sign-off. |

### Maintenance Windows & Rollback Strategy

* **TCPS Listener Addition:** Zero downtime (add `2484` endpoint alongside `1521` and run `lsnrctl reload`).
* **Closing Port `1521` / Enforcing `TLS_VERSION=1.3`:** Perform during a 1-hour low-traffic change window; keep the prior `sqlnet.ora` and `listener.ora` backed up with timestamp so rollback takes **< 2 minutes** (`cp sqlnet.ora.bak sqlnet.ora && lsnrctl reload`).
* **26ai Upgrade & `AES128`→`AES256` Re-Key:** Use **Oracle AutoUpgrade** with Guaranteed Restore Points (`CREATE RESTORE POINT pre_pqc_26ai GUARANTEE FLASHBACK DATABASE`) or Data Guard Transient Logical Standby rolling upgrades for near-zero downtime.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 0 (Oracle 19c RU 19.32+ Only): Switch to the Next-Generation Cryptographic Provider

On **Oracle Database 19c (RU 19.32+)**, enable the Next-Generation provider during a planned downtime window (requires stopping instances/listeners and relinking binaries; **skip on 23ai/26ai**, where it is enabled by default):

```bash
# 1. Stop DB instance(s) and listener cleanly (or perform rolling node-by-node on RAC)
srvctl stop database -db "$ORACLE_UNQNAME"
lsnrctl stop

# 2. Switch Oracle Home to the Next-Generation Cryptographic Provider (enables ML-KEM, ML-DSA, TLS 1.3 & FIPS 140-3)
python3 "$ORACLE_HOME/rdbms/admin/set_crypto_provider.py" next-generation
# (Note: automatically relinks Oracle binaries and disables TLS 1.0/1.1 & weak legacy ciphers)

# 3. Restart listener and database
lsnrctl start
srvctl start database -db "$ORACLE_UNQNAME"
```

### Task 1: Configure `sqlnet.ora`, `listener.ora` & `fips.ora` for TLS 1.3 Hybrid `ML-KEM` & `ML-DSA` (`PQC-T1`, `PQC-T2`, `PQC-K2`)

**`$TNS_ADMIN/sqlnet.ora` (Oracle 19c RU 19.32+ Next-Gen / 23ai / 26ai):**
```ini
# Enforce TLS 1.3 and NIST Hybrid + ML-KEM Key Exchange Groups
TLS_VERSION = 1.3
TLS_KEY_EXCHANGE_GROUPS = (hybrid, ml-kem, ec)
TLS_CIPHER_SUITES = (TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256)
TLS_SERVER_DN_MATCH = ON
SSL_ENABLE_WEAK_CIPHERS = FALSE
SSL_CLIENT_AUTHENTICATION = FALSE   # Set TRUE when mTLS client wallets are rolled out

# Eliminate legacy 10g/11g password auth and weak crypto clients
SQLNET.ALLOWED_LOGON_VERSION_SERVER = 12a
SQLNET.ALLOWED_LOGON_VERSION_CLIENT = 12a
SQLNET.ALLOW_WEAK_CRYPTO_CLIENTS = FALSE

# Temporary bridge ONLY while retiring port 1521 (remove once port 1521 is closed):
# SQLNET.ENCRYPTION_SERVER = REQUIRED
# SQLNET.ENCRYPTION_TYPES_SERVER = (AES256)
# SQLNET.CRYPTO_CHECKSUM_SERVER = REQUIRED
# SQLNET.CRYPTO_CHECKSUM_TYPES_SERVER = (SHA512, SHA384, SHA256)
```
*(For Oracle 19c nodes below RU 19.32 on the Legacy provider, use `SSL_VERSION = 1.3`, `SSL_CIPHER_SUITES = (TLS_AES_256_GCM_SHA384)`, and `SSL_SERVER_DN_MATCH = ON` as a `TRANSITIONAL` bridge until RU 19.32+ or 26ai.)*

**Provisioning `ML-DSA` Post-Quantum Certificates with `orapki` (Requires JDK 24+):**
```bash
# Ensure JAVA_HOME points to JDK 24+ before generating ML-DSA-65/87 certificate requests
export JAVA_HOME=/usr/lib/jvm/jdk-24
orapki wallet create -wallet "$WALLET_ROOT/tls" -auto_login
orapki wallet add -wallet "$WALLET_ROOT/tls" \
  -dn "CN=db01.internal.corp,O=Corp,C=US" \
  -keysize ML-DSA-65 \
  -sign_alg ML-DSA-65 \
  -addext_san "DNS:db01.internal.corp,DNS:scan-prod.internal.corp"
```

**`$TNS_ADMIN/listener.ora` (TCPS-only production target):**
```ini
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCPS)(HOST = db01.internal.corp)(PORT = 2484))
    )
  )

TLS_VERSION = 1.3
TLS_KEY_EXCHANGE_GROUPS = (hybrid)
SSL_CLIENT_AUTHENTICATION = FALSE
WALLET_LOCATION =
  (SOURCE = (METHOD = FILE)
    (METHOD_DATA = (DIRECTORY = /u01/app/oracle/admin/ORCL/wallet/tls)))
```

**`$TNS_ADMIN/fips.ora` (FIPS 140-3 Enforcement):**
```ini
SSLFIPS_140 = TRUE
```

Reload listener cleanly:
```bash
lsnrctl reload
lsnrctl status | grep -E "PROTOCOL=TCPS|PORT=2484"
```

### Task 2: Standardize TDE on `AES256` & Centralized Keystore (OKV / OCI Vault / Cloud KMS) (`PQC-R1`, `PQC-K1`, `PQC-K3`)

```sql
-- 1. Enforce AES-256 on all newly created tablespaces (CDB root & PDBs)
ALTER SYSTEM SET encrypt_new_tablespaces = 'ALWAYS' SCOPE = BOTH;

-- 2. Configure modern WALLET_ROOT + TDE_CONFIGURATION (Example: Oracle Key Vault / OKV)
-- (For OCI Vault use 'KEYSTORE_CONFIGURATION=OCI'; for Azure Key Vault on DB@Azure use 'KEYSTORE_CONFIGURATION=AZURE')
ALTER SYSTEM SET wallet_root = '/u01/app/oracle/admin/ORCL/wallet' SCOPE = SPFILE;
-- Restart DB, then bind external OKV/KMS keystore:
ALTER SYSTEM SET tde_configuration = 'KEYSTORE_CONFIGURATION=OKV|FILE' SCOPE = BOTH;

-- 3. Online encrypt an unencrypted tablespace OR re-key a legacy AES128 tablespace to AES256
ALTER TABLESPACE app_data ENCRYPTION ONLINE USING 'AES256' ENCRYPT;
-- If already encrypted with AES128:
ALTER TABLESPACE legacy_ts ENCRYPTION ONLINE USING 'AES256' REKEY;

-- 4. Rotate TDE Master Encryption Key (envelope re-wrap — fast, no datafile rewrite!)
ADMINISTER KEY MANAGEMENT SET KEY
  FORCE KEYSTORE
  IDENTIFIED BY EXTERNAL STORE
  USING ALGORITHM 'AES256'
  WITH BACKUP USING 'pre_pqc_rekey_20261205';
```

### Task 3: Harden RMAN Backups & Data Guard Redo Transport (`PQC-R3`, `PQC-T4`)

```bash
# Configure mandatory AES-256 RMAN backup encryption
rman target / <<'EOF'
CONFIGURE ENCRYPTION FOR DATABASE ON;
CONFIGURE ENCRYPTION ALGORITHM 'AES256';
SHOW ENCRYPTION FOR DATABASE;
SHOW ENCRYPTION ALGORITHM;
EOF
```

Update Data Guard `LOG_ARCHIVE_DEST_2` to use a **TCPS TLS 1.3** TNS alias, and enforce **AES-256** on Data Pump (`expdp`) and **TLS 1.3** on GoldenGate Distribution Paths:
```sql
ALTER SYSTEM SET log_archive_dest_2 =
  'SERVICE=ORCL_STBY_TCPS ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_STBY'
  SCOPE = BOTH;
```

```bash
# Enforce AES-256 encryption on all Data Pump exports (never export plaintext .dmp files!)
expdp system@ORCL_TCPS directory=DATA_PUMP_DIR dumpfile=app_export_%U.dmp \
  encryption=ALL encryption_algorithm=AES256 encryption_mode=TRANSPARENT

# Oracle GoldenGate 23ai Microservices: enforce wss:// (TLS 1.3) on Distribution Service paths
# Verify in Service Manager / AdminClient that every distpath targets wss:// (never ws:// or plaintext ogg://)
```

### Task 4: Upgrade Client Connection Strings (JDBC Thin 23ai/26ai & `python-oracledb`) (`PQC-T2`, `PQC-T3`)

**JDBC Thin 23ai/26ai (JDK 21/24+ — zero wallet needed when server cert is signed by trusted CA):**
```properties
jdbc.url=jdbc:oracle:thin:@tcps://db01.internal.corp:2484/app_pdb.internal.corp?ssl_server_dn_match=true&oracle.net.ssl_version=1.3&oracle.net.tls_key_exchange_groups=hybrid
```

**Python (`python-oracledb` 2.5+ Thin mode on OpenSSL 3.5+):**
```python
import oracledb

conn = oracledb.connect(
    user="app_svc",
    password=os.environ["ORA_PASS"],  # Or token=entra_jwt for Entra ID / OCI IAM
    dsn="tcps://db01.internal.corp:2484/app_pdb.internal.corp",
    ssl_server_dn_match=True,
    ssl_version=oracledb.SSL_VERSION_1_3,
)
```

### Task 5: Post-Change Verification Suite

```bash
# 1. Verify TCPS listener negotiates TLS 1.3 + Hybrid ML-KEM (OpenSSL 3.5+ client)
openssl s_client -connect db01.internal.corp:2484 \
  -servername db01.internal.corp \
  -tls1_3 -groups X25519MLKEM768:SecP256r1MLKEM768 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"

# 2. Verify TLS 1.2 is rejected on port 2484 and plaintext port 1521 is closed
openssl s_client -connect db01.internal.corp:2484 -tls1_2 </dev/null 2>&1 | grep -i "protocol version"
nc -zv -w 2 db01.internal.corp 1521 || echo "PASS: Plaintext port 1521 closed"
```

```sql
-- 3. Verify live session negotiated TLS 1.3 + hybrid group inside the database
SELECT network_service_banner
FROM   v$session_connect_info
WHERE  sid = SYS_CONTEXT('USERENV', 'SID');

-- 4. Verify zero unencrypted or AES128 tablespaces remain
SELECT COUNT(*) AS non_compliant_ts
FROM   v$tablespace ts
LEFT JOIN v$encrypted_tablespaces ets ON ts.ts# = ets.ts# AND ts.con_id = ets.con_id
WHERE  NVL(ets.encryptionalg, 'NONE') NOT LIKE 'AES256%';
-- Expected: 0
```

---

## 7. Database User & Application Team FAQ

**Q1: We already use Oracle Native Network Encryption (NNE) with `AES256`. Why do we have to migrate to TCPS TLS 1.3?**  
NNE uses classical Diffie-Hellman key exchange without X.509 certificate authentication and cannot negotiate NIST hybrid `ML-KEM`. An adversary capturing NNE traffic today can decrypt it once CRQCs arrive (HNDL). Only **TCPS over TLS 1.3** supports `TLS_KEY_EXCHANGE_GROUPS=(hybrid)` and strict endpoint identity verification (`PQC-T1`, `PQC-T2`).

**Q2: We are on Oracle Database 19c LTS. Do we have to upgrade to Oracle AI Database 26ai immediately to get PQC?**  
No! Starting with **Oracle 19c Release Update `19.32` (mid-2026)**, Oracle backported its **Next-Generation Cryptographic Provider** directly into 19c LTS. Applying RU 19.32+ and running `set_crypto_provider.py next-generation` (requires binary relink & brief maintenance window) unlocks **TLS 1.3 hybrid `ML-KEM`**, **`ML-DSA`**, and **FIPS 140-3** right on 19c. If you are on an older 19c RU, enforce classical TCPS TLS 1.3 + TDE `AES256` as a `TRANSITIONAL` bridge until you patch to 19.32+ or upgrade to 26ai.

**Q3: Do application servers need Oracle Wallets (`cwallet.sso`) to connect over TCPS TLS 1.3?**  
Not for standard 1-way TLS! Starting in Oracle Client/JDBC 21c/23ai/26ai, clients validate the database server's certificate directly against the **OS certificate store** or Java `cacerts` (just like HTTPS)—no client-side Oracle Wallet is required unless you enable **mutual TLS (`SSL_CLIENT_AUTHENTICATION=TRUE`)**.

**Q4: What happens to our performance when switching from TCP/NNE to TCPS TLS 1.3 with hybrid `ML-KEM`?**  
Steady-state SQL execution latency is virtually identical because both use AES-256 symmetric encryption with CPU AES-NI acceleration. The hybrid `ML-KEM` overhead (~0.3–0.6 ms) occurs **only during initial TCP/TLS connection establishment**, which is amortized to near-zero by UCP / HikariCP / OCI session pools.

**Q5: Does rotating the TDE Master Key rewrite our multi-terabyte tablespaces?**  
No. `ADMINISTER KEY MANAGEMENT SET KEY ...` only re-encrypts the small tablespace encryption keys (envelope re-wrapping) and completes in seconds online. By contrast, converting a legacy **`AES128`** tablespace to **`AES256`** (`ENCRYPTION ONLINE USING 'AES256' REKEY`) *does* rewrite blocks online and should be scheduled during off-peak I/O windows.

**Q6: We run Oracle Database@Azure or Oracle Database@Google Cloud. How do we make TDE key management PQC-compliant?**  
Bind your cloud database's TDE keystore directly to **GCP Cloud KMS** (symmetric AES-256 KEK → `COMPLIANT`) or **Azure Key Vault Managed HSM** (RSA-4096 → `TRANSITIONAL` until symmetric/PQC wrapping GA) rather than leaving keys in a local VM wallet, and connect applications exclusively over private VNet/VPC peering using TCPS TLS 1.3.

**Q7: Our legacy ETL job failed with `ORA-28040: No matching authentication protocol` or `ORA-29024: Certificate validation failure`. How do we fix it?**  
`ORA-28040` means the client is running an EOL Oracle Instant Client/JDBC driver incapable of `12a` verifiers; upgrade to **Oracle Instant Client / JDBC 23ai or 26ai**. `ORA-29024` means the client truststore is missing the enterprise Root/Intermediate CA or the server cert SAN does not match the connection hostname (`SSL_SERVER_DN_MATCH=ON`).

**Q8: How do DBAs track compliance across dozens of hybrid Oracle databases without manual scripts?**  
Register all On-Premises, Exadata, OCI, DB@Azure, and DB@GCP targets in **Oracle Data Safe** and run **Cryptographic Posture Assessment**. It continuously generates a fleet-wide CBOM flagging TLS versions, hybrid PQC readiness, wallet ciphers, expiring certificates, and `AES128` tablespaces.

---

## See Also
* [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)
* [SOP: MongoDB Atlas (and MongoDB Enterprise)](mongodb-atlas.md)
* [SOP: Valkey (Self-Managed / Open-Source)](valkey.md)
* [SOP: Databricks & Unity Catalog](databricks-uc.md)
* [SOP: Snowflake](snowflake.md)
* [SOP: Microsoft SQL Server (On-Premises & IaaS)](sql-server.md)
* [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](../azure/azure-sql.md)
* [SOP: GCP AlloyDB for PostgreSQL](../gcp/alloydb.md)
