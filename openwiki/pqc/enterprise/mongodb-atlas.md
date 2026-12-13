---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration for MongoDB Atlas & Enterprise"
description: "MongoDB Atlas (Dedicated M10+ Clusters on AWS, Azure, and GCP; Flex/Serverless instances where applicable), MongoDB Enterprise Advanced (Self-Managed on Linux/Kubernetes via Enterprise Operator), MongoDB Ops Manager."
tags: [pqc, security, cryptography, sop, mongodb, mongodb-atlas, csfle, queryable-encryption, tls-1.3, kms]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration for MongoDB Atlas & Enterprise

> **SOP ID:** `SOP-PQC-MONGO-001`  
> **Parent Standard:** [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Applies To:** MongoDB Atlas (Dedicated M10+ Clusters on AWS, Azure, and GCP; Flex/Serverless instances where applicable), MongoDB Enterprise Advanced (Self-Managed on Linux/Kubernetes via Enterprise Operator), MongoDB Ops Manager / Cloud Manager, `mongosh`, and all official MongoDB Drivers & BI/Atlas SQL Connectors.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

MongoDB deployments span two distinct operational models—**MongoDB Atlas (DBaaS)** and **Self-Managed MongoDB Enterprise Advanced**—with different cryptographic control boundaries.

### Shared Responsibility Boundary

| Cryptographic Layer | MongoDB Atlas (Dedicated M10+) | Self-Managed MongoDB Enterprise |
| :--- | :--- | :--- |
| **Client-to-Cluster TLS Termination** | **Shared:** Atlas manages server-side TLS binaries, Let's Encrypt/ISRG certificates, and inter-node cluster TLS. **Customer** sets `minimumEnabledTlsProtocol: TLS1_3`, enforces PrivateLink/PSC, and upgrades drivers/OS TLS stacks. | **Customer:** Owns `mongod`/`mongos` OpenSSL linkage (OpenSSL 3.5+), `net.tls.*` settings, `disabledProtocols`, and X.509 PKI lifecycle. |
| **Inter-Node / Replica Set & Sharded Cluster Transit** | **MongoDB:** Managed internal TLS across replica set members and `mongos`–shard links. | **Customer:** Must enforce `net.tls.clusterAuthMode: x509` and `net.tls.mode: requireTLS` with OpenSSL 3.5+ hybrid groups. |
| **Storage-Engine Encryption at Rest (WiredTiger)** | **Shared:** Atlas enforces AES-256 volume encryption by default. **Customer** enables Customer Key Management (CMK) via AWS KMS, Azure Key Vault, or GCP Cloud KMS for envelope key control. | **Customer:** Enables WiredTiger Encryption at Rest (`security.enableEncryption: true`, `AES256-CBC` / `AES256-GCM`) backed by KMIP HSM (`security.kmip.*`) and encrypted OS volumes (LUKS2 AES-256-XTS). |
| **Client-Side Field Level Encryption (CSFLE) & Queryable Encryption (QE)** | **Customer:** Owns `libmongocrypt` / `crypt_shared`, AES-256 DEKs in `encryption.__keyVault`, KMS CMK wrapping policies, and `rewrapManyDataKey` rotation. | **Customer:** Identical client-side architecture; customer also controls KMIP or Cloud KMS endpoints. |
| **Authentication & Identity** | **Shared:** Atlas supports OIDC Workforce & Workload Identity (`MONGODB-OIDC`), X.509 (`MONGODB-X509`), AWS IAM, and SCRAM-SHA-256. **Customer** disables static SCRAM-SHA-1 and long-lived DB passwords. | **Customer:** Configures `MONGODB-OIDC`, `MONGODB-X509`, or Kerberos/LDAP over TLS 1.3; removes `SCRAM-SHA-1`. |
| **Backups & Cloud Snapshots** | **Shared:** Atlas Cloud Backups use AES-256 (plus CMK when enabled). **Customer** configures immutable/backup compliance policies and secures `mongodump` exports. | **Customer:** Encrypts Ops Manager / Filesystem snapshots and `mongodump` archives with AES-256 and KMS/ML-KEM key wrapping. |

### December 2026 Vendor PQC Readiness Snapshot

* **TLS 1.3 & Hybrid `ML-KEM` Transit:**
  * **MongoDB Atlas:** Enforces TLS 1.2+ by default and supports `minimumEnabledTlsProtocol: TLS1_3` on all M10+ dedicated clusters (MongoDB 7.0 / 8.0+). Server-side TLS stack transitions to OpenSSL 3.5+ / hybrid `X25519MLKEM768` are rolling out across Atlas cloud regions; verify negotiated groups directly per cluster via `openssl s_client`. Where a cluster endpoint still negotiates classical `X25519` over TLS 1.3, clusters qualify as **TRANSITIONAL** only when paired with **AWS PrivateLink / Azure Private Link / GCP Private Service Connect (PSC)** (`PQC-T1`).
  * **Self-Managed MongoDB Enterprise (Linux / Kubernetes):** Deploying MongoDB 8.0+ on Linux hosts or containers built against **OpenSSL 3.5+ LTS** enables **immediate `COMPLIANT` hybrid `X25519MLKEM768` TLS 1.3 negotiation** for both client-to-`mongod` and inter-node replica set/shard traffic via host OpenSSL policy (`Groups = X25519MLKEM768:SecP256r1MLKEM768:X25519`).
* **Encryption at Rest & Key Wrapping (CMK / KMIP):**
  * WiredTiger and cloud storage volumes use **AES-256** (`PQC-R1` COMPLIANT).
  * **AWS KMS** and **GCP Cloud KMS** integrations use symmetric AES-256 KEKs (`PQC-K1` COMPLIANT).
  * **Azure Key Vault** CMK in Atlas historically uses **RSA-2048/3072/4096** keys for key wrapping; ensure **RSA-4096 inside Azure Key Vault Premium/Managed HSM** (status: `TRANSITIONAL`) until Atlas supports symmetric `oct-HSM` or `ML-KEM` wrapping on Azure.
* **CSFLE & Queryable Encryption:** Both encrypt fields with **AES-256-CBC + HMAC-SHA-512** (CSFLE) or **AES-256** authenticated schemes (Queryable Encryption) using 96-byte DEKs wrapped by external KMS CMKs (`PQC-R4` COMPLIANT when wrapped by AWS/GCP symmetric KMS or KMIP AES-256 KEKs).
* **Drivers & Runtimes:** Official MongoDB drivers rely on the host/runtime TLS provider:
  * **Go Driver (`go.mongodb.org/mongo-driver/v2`):** Built on Go 1.24+ natively negotiates `X25519MLKEM768` by default over TLS 1.3.
  * **Python (`pymongo` 4.10+), Node.js (`mongodb` 6.10+), C/C++ (`libmongoc` 1.28+):** Inherit OpenSSL 3.5+ from the OS/container runtime.
  * **Java (`mongodb-driver-sync` / `reactive` 5.2+):** Inherits JSSE from JDK 24+ (native `ML-KEM` / hybrid TLS 1.3) or OpenSSL 3.5+ via Netty `tcnative`.
  * **.NET (`MongoDB.Driver` 3.x):** Inherits Windows Server 2025 / Windows 11 SymCrypt Schannel or Linux OpenSSL 3.5+.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | MongoDB Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | Atlas `minimumEnabledTlsProtocol: TLS1_3` (or self-managed `disabledProtocols: TLS1_0,TLS1_1,TLS1_2`) negotiating hybrid `X25519MLKEM768`. | TLS 1.3 enforced (`TLS1_3`), classical `X25519`/`P-256` pending Atlas node OpenSSL 3.5 rollout, strictly over PrivateLink / PSC with public IP access list empty. | `minimumEnabledTlsProtocol: TLS1_2`, `net.tls.mode: allowTLS/preferTLS/disabled`, or plaintext connections. |
| **PQC-T2** | **Certificate Validation** | Strict TLS verification (`tls=true`, no invalid cert/hostname bypass) on all drivers and `mongosh`. | Same as Compliant (no transitional exception). | `tlsAllowInvalidCertificates=true`, `tlsAllowInvalidHostnames=true`, `tlsInsecure=true`, or `net.tls.allowInvalidCertificates: true`. |
| **PQC-T3** | **Drivers & Tooling** | Current MongoDB drivers on OpenSSL 3.5+ / Go 1.24+ / JDK 24+ / WS2025 negotiating hybrid `ML-KEM`; `mongosh` 2.3+. | Current drivers enforcing TLS 1.3 (`pymongo` 4.8+, `mongodb` Node 6+, Java 5+, .NET 2.28+) on OpenSSL 3.0–3.4 / JDK 21 awaiting runtime bump. | Legacy `mongo` shell (EOL), `pymongo` < 4.x, Node driver < 5.x, Java driver < 4.x, or OS on OpenSSL 1.1.1 (EOL). |
| **PQC-T4** | **Inter-Node & Cluster Transit** | Atlas managed cluster TLS 1.3 or self-managed `clusterAuthMode: x509` + `requireTLS` + OpenSSL 3.5+ hybrid groups across replica sets, shards, and config servers. | Self-managed TLS 1.3 with classical ECDHE on isolated private VPC/VNet + zero public routing. | `security.keyFile` over plaintext, `clusterAuthMode: keyFile` without `requireTLS`, or TLS 1.2 inter-node links. |
| **PQC-T5** | **Data Exports, Migrations & BI Feeds** | Live migration (`mongosync`) over TLS 1.3 hybrid; backups/exports moved via cloud-native S3/GCS/Blob TLS 1.3 + AES-256 KMS. | `mongosync` / Atlas Data Federation over TLS 1.3 private links; short-lived staging encrypted with AES-256. | Plaintext `mongodump`/`mongoexport` piped over unencrypted networks, RSA-2048 PGP encrypted JSON/BSON drops, or TLS 1.2 BI Connector. |
| **PQC-R1** | **Storage Engine & Disk Encryption** | WiredTiger Encryption at Rest (`AES256-CBC`/`AES256-GCM`) + cloud/LUKS2 AES-256 disks + encrypted temp/swap. | None (AES-256 is mandatory today). | Unencrypted WiredTiger on self-managed hosts, unencrypted EBS/PD/Managed Disks, or unencrypted OS swap. |
| **PQC-R2** | **Hashing & Auth Integrity** | `SCRAM-SHA-256` (minimum when passwords are required) or federated OIDC/X.509; SHA-384/512 cert signatures. | `SCRAM-SHA-256` with SHA-256 certs during PKI migration. | `SCRAM-SHA-1` enabled in `authenticationMechanisms` or MD5-based custom checksums/UDFs. |
| **PQC-R3** | **Backups & Snapshots** | Atlas Cloud Backup with CMK (AES-256) + Backup Compliance Policy (WORM/immutable); self-managed Ops Manager / encrypted snapshots with AES-256 KMS. | Atlas Cloud Backup with RSA-4096 Azure Key Vault CMK inside Managed HSM + active rotation plan. | Unencrypted `mongodump` archives on file shares, backups without Backup Compliance Policy on Tier-0, or RSA-2048 wrapped cold exports. |
| **PQC-R4** | **Field-Level Encryption (CSFLE / QE)** | CSFLE (`AEAD_AES_256_CBC_HMAC_SHA_512`) or Queryable Encryption for Tier-0 PII/PHI with DEKs wrapped by symmetric AES-256 AWS/GCP KMS or KMIP HSM. | CSFLE/QE with Azure Key Vault RSA-4096 CMK queued for symmetric/PQC key re-wrap via `rewrapManyDataKey`. | Local master key file (`local` KMS provider) in production, hard-coded keys in app code, or unencrypted Tier-0 regulated fields where CLE is mandated. |
| **PQC-K1** | **KEK Wrapping (CMK / KMIP)** | Atlas Encryption at Rest using symmetric AES-256 AWS KMS or GCP Cloud KMS; self-managed KMIP 1.2+ HSM with AES-256 master keys. | Atlas Encryption at Rest using Azure Key Vault Premium/Managed HSM RSA-4096 key (pending Azure symmetric/ML-KEM CMK support in Atlas). | Atlas default MongoDB-managed keys without CMK on Tier-0/Tier-1 regulated clusters; self-managed `security.encryptionKeyFile` static keyfile on disk; Azure RSA-2048 keys. |
| **PQC-K2** | **KMS / HSM Hardware** | FIPS 140-3 Level 2/3 Cloud KMS (AWS KMS, GCP Cloud KMS) or PQC-upgradeable KMIP HSM (Thales CipherTrust, Entrust nShield, HashiCorp Vault Enterprise KMIP). | Azure Key Vault Managed HSM on Microsoft QSP roadmap. | Unpatched local keyfiles, EOL KMIP appliances without PQC firmware path. |
| **PQC-K3** | **Key Rotation & Re-Wrap** | Automated annual KMS KEK rotation ($\le$ 90 days for Tier-0) + Atlas CMK key version rotation + CSFLE `rewrapManyDataKey` with verified restore drills. | Semi-automated annual CMK and `rewrapManyDataKey` runbook with tested restore. | Static non-rotated CMKs/KMIP keys, missing key backup, or untested CMK restore procedure. |
| **PQC-K4** | **BYOK / Key Import** | Cloud KMS BYOK imported via `ML-KEM`/AES-KWP or isolated HSM ceremony; PrivateLink-enabled KMS access (`requirePrivateNetworking: true` in Atlas). | RSA-4096 OAEP-SHA256 BYOK import in audited ceremony; public KMS access with strict IAM/IP conditions. | Key import over TLS 1.2/RSA-2048, or shared CMK across Prod and Dev/Test projects. |
| **PQC-I1** | **Database Authentication** | OIDC Workforce & Workload Identity (`MONGODB-OIDC`) or short-lived `MONGODB-X509` ($\le$ 90d) / AWS IAM (`MONGODB-AWS`). | Short-lived OIDC tokens or `SCRAM-SHA-256` with automated secret manager rotation ($\le$ 30d) for legacy services. | Shared static DB passwords, `SCRAM-SHA-1`, Atlas API keys without IP allowlist/rotation, or embedded credentials in Git. |
| **PQC-I2** | **PKI & Certificates** | Automated cert lifecycle ($\le$ 90-day X.509 client/member certs) via Vault PKI / cert-manager; ECDSA P-384 ready for `ML-DSA` swap. | Automated $\le$ 90-day ECDSA P-384 / RSA-3072 certificates for `MONGODB-X509` and self-managed `mongod`. | Manual multi-year static PEM bundles, SHA-1/RSA-1024 CAs, or unmonitored expiring member certs. |
| **PQC-I3** | **Driver & Package Signing** | Official MongoDB drivers, `mongosh`, `crypt_shared`, and container images verified via GPG/cosign/Sigstore in CI/CD. | Verified checksums + CI/CD SBOM pinning with automated upgrade path. | Unverified third-party drivers or unpinned `:latest` container tags. |
| **PQC-I4** | **Audit Logs** | Atlas Database Auditing + Log Forwarding to immutable WORM bucket (S3 Object Lock / GCS Bucket Lock / Azure Immutable Blob) with SHA-256/384 digests. | Atlas Activity Feed & Audit Logs exported to SIEM with immutable retention. | Database auditing disabled on Tier-0/1 clusters or local mutable `/var/log/mongodb/audit.json` only. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All TLS parameters, KMS ARNs/URIs, and auth mechanisms externalized via Terraform/Atlas Operator/Vault; automated CBOM. | Partial IaC externalization; quarterly CBOM refresh. | Hard-coded cipher strings, pinned classical TLS groups, or custom crypto inside `$function` JS UDFs. |
| **PQC-A2** | **Document & Field Sizing** | BSON schema validation (`$jsonSchema`) and metadata collections storing certs/signatures/keys allow $\ge$ 16 KB (BSON `string`/`binData` maxLength $\ge$ 32768 or unrestricted). | Audited and ticketed prior to `ML-DSA` X.509 adoption. | `$jsonSchema` rules capping certificate/signature fields at `maxLength: 2048` (breaks 10–25 KB PQC cert chains). |
| **PQC-A3** | **Vendor & Contract Governance** | MongoDB Atlas / Enterprise support roadmap tracked for native server-side OpenSSL 3.5+ & `ML-DSA` cert support. | Quarterly account review with MongoDB security engineering. | Running EOL MongoDB 4.4/5.0/6.0 clusters without upgrade funding. |

---

## 3. Phase 1: Discovery (How to Identify)

Execute these discovery commands across **every Atlas Project** and **every self-managed MongoDB replica set / sharded cluster** to populate your Cryptographic Bill of Materials (CBOM).

### 3.1 MongoDB Atlas CLI & Admin API Discovery

```bash
# 1. Authenticate Atlas CLI (prefer Service Account / OAuth over static keys)
atlas auth login

# 2. List all projects and enumerate every cluster with MongoDB version & tier
for PROJ_ID in $(atlas projects list --output json | jq -r '.results[].id'); do
  echo "=== Project: $PROJ_ID ==="
  atlas clusters list --projectId "$PROJ_ID" --output json \
    | jq -r '.results[] | [.name, .mongoDBVersion, .clusterType, .encryptionAtRestProvider, .backupEnabled] | @tsv'
done

# 3. Inspect minimumEnabledTlsProtocol & advanced TLS settings per dedicated cluster (M10+)
PROJECT_ID="<atlas-project-id>"
for CLUSTER in $(atlas clusters list --projectId "$PROJECT_ID" --output json | jq -r '.results[].name'); do
  echo "Cluster: $CLUSTER"
  atlas clusters advancedSettings describe "$CLUSTER" --projectId "$PROJECT_ID" --output json \
    | jq '{minimumEnabledTlsProtocol, tlsCipherConfigMode, customOpensslCipherConfigTls12, customOpensslCipherConfigTls13}'
done

# 4. Inspect Project-level Encryption at Rest (CMK) & Private Networking status via Atlas Admin API v2
atlas api encryptionAtRest getEncryptionAtRest --groupId "$PROJECT_ID" \
  | jq '{awsKms: {enabled: .awsKms.enabled, requirePrivateNetworking: .awsKms.requirePrivateNetworking, customerMasterKeyID: .awsKms.customerMasterKeyID},
         azureKeyVault: {enabled: .azureKeyVault.enabled, requirePrivateNetworking: .azureKeyVault.requirePrivateNetworking, keyIdentifier: .azureKeyVault.keyIdentifier},
         googleCloudKms: {enabled: .googleCloudKms.enabled, keyVersionResourceID: .googleCloudKms.keyVersionResourceID}}'

# 5. Audit IP Access Lists (flag 0.0.0.0/0 or public CIDRs on Tier-0/1 projects) and Private Endpoints
atlas accessLists list --projectId "$PROJECT_ID" --output json | jq '.results[] | {cidrBlock, ipAddress, comment}'
atlas privateEndpoints aws list --projectId "$PROJECT_ID" --output json
atlas privateEndpoints azure list --projectId "$PROJECT_ID" --output json
atlas privateEndpoints gcp list --projectId "$PROJECT_ID" --output json

# 6. Audit Database Users (flag static SCRAM users vs. OIDC/X.509/IAM)
atlas dbusers list --projectId "$PROJECT_ID" --output json \
  | jq '.results[] | {username, databaseName, awsIAMType, x509Type, oidcAuthType, roles: [.roles[].roleName]}'
```

### 3.2 Live TLS Handshake & Hybrid PQC Probe (Atlas & Self-Managed)

Run from a diagnostic host with **OpenSSL 3.5+** installed to test what protocol and key exchange group each MongoDB shard/replica host actually negotiates:

```bash
# Discover shard/replica hostnames from SRV record
dig +short SRV _mongodb._tcp.<cluster-endpoint>.mongodb.net

# Probe TLS 1.3 + Hybrid X25519MLKEM768 negotiation against each member on port 27017
TARGET_HOST="<shard-00-00.xxxxx.mongodb.net>"
openssl s_client -connect "${TARGET_HOST}:27017" \
  -servername "$TARGET_HOST" \
  -tls1_3 \
  -groups X25519MLKEM768:SecP256r1MLKEM768:X25519 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Peer signature|Verification"

# Verify TLS 1.2 is REJECTED (must fail handshake once TLS1_3 is enforced)
openssl s_client -connect "${TARGET_HOST}:27017" -servername "$TARGET_HOST" -tls1_2 </dev/null 2>&1 \
  | grep -E "alert protocol version|Protocol|Cipher"
```

### 3.3 Runtime Inspection via `mongosh` (Active Connections, TLS Versions, Drivers & CSFLE Key Vault)

```javascript
// Connect with strict TLS verification
// mongosh "mongodb+srv://<cluster>.mongodb.net/?tls=true&authMechanism=MONGODB-OIDC"

// 1. Inspect server TLS version counters (shows whether any TLS 1.2 clients are still connecting!)
db.adminCommand({ serverStatus: 1 }).transportSecurity;
// Look at: { "1.0": NumberLong(0), "1.1": NumberLong(0), "1.2": NumberLong(142), "1.3": NumberLong(8910) }

// 2. Identify active clients, driver versions, and authentication mechanisms
db.adminCommand({ currentOp: true, allUsers: true }).inprog
  .filter(op => op.clientMetadata)
  .map(op => ({
    client: op.client,
    driver: op.clientMetadata.driver,
    platform: op.clientMetadata.platform,
    appName: op.clientMetadata.application?.name,
    user: op.effectiveUsers
  }));

// 3. Check enabled authentication mechanisms and TLS parameters (self-managed / M10+ where permitted)
db.adminCommand({ getParameter: 1, authenticationMechanisms: 1, tlsMode: 1, clusterAuthMode: 1 });

// 4. Inspect CSFLE / Queryable Encryption Key Vault metadata (detect local KMS keys or unrotated DEKs)
db.getSiblingDB("encryption").getCollection("__keyVault").aggregate([
  { $project: {
      provider: "$masterKey.provider",
      keyRef: { $ifNull: ["$masterKey.key", "$masterKey.keyName"] },
      creationDate: 1,
      updateDate: 1,
      ageDays: { $dateDiff: { startDate: "$updateDate", endDate: "$$NOW", unit: "day" } }
  }}
]).toArray();
```

### 3.4 Self-Managed MongoDB Enterprise Host Discovery

```bash
# Check linked OpenSSL version on mongod binary
ldd "$(which mongod)" | grep -E "libssl|libcrypto"
openssl version

# Inspect mongod.conf TLS, WiredTiger encryption, and KMIP settings
grep -A 25 -E "^(net:|security:)" /etc/mongod.conf

# Check OS disk encryption (LUKS2) and swap status
lsblk -f | grep -E "crypto_LUKS|swap"
swapon --show
```

### 3.5 MongoDB CBOM Checklist

| CBOM Attribute | Source Command / Field | Flag as NON-COMPLIANT if... |
| :--- | :--- | :--- |
| MongoDB Server Version | `atlas clusters list` / `db.version()` | `< 7.0` (EOL or approaching EOL) |
| Minimum TLS Protocol | `minimumEnabledTlsProtocol` / `disabledProtocols` | `TLS1_2` or TLS 1.2 counter > 0 in `transportSecurity` |
| Hybrid PQC Group Support | `openssl s_client -groups X25519MLKEM768` | Classical ECDHE only **without** PrivateLink/PSC |
| Encryption at Rest CMK | `encryptionAtRest` API / `security.kmip` | Disabled on Tier-0/1, local `encryptionKeyFile`, or Azure RSA-2048 |
| Public Network Exposure | `atlas accessLists list` | `0.0.0.0/0` or public CIDRs on Tier-0/1 |
| Auth Mechanisms | `atlas dbusers list` / `authenticationMechanisms` | `SCRAM-SHA-1` enabled or unrotated static passwords |
| CSFLE / QE DEK Wrapping | `encryption.__keyVault` | `provider: "local"` in Prod or `ageDays > 365` |
| Client Driver Inventory | `currentOp` `clientMetadata` | Legacy `mongo` shell, OpenSSL 1.1.1 runtimes, EOL drivers |

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### Gap-to-Remediation Mapping

| Discovered Finding | Control Violated | Remediation Action | Target Compliance State |
| :--- | :--- | :--- | :--- |
| `minimumEnabledTlsProtocol: TLS1_2` (or `transportSecurity["1.2"] > 0`) | `PQC-T1` | Upgrade offending drivers/runtimes, then enforce `TLS1_3` via Atlas CLI or `mongod.conf` `disabledProtocols: TLS1_0,TLS1_1,TLS1_2`. | `COMPLIANT` (with OpenSSL 3.5+ hybrid) or `TRANSITIONAL` (with PrivateLink/PSC) |
| Client connection strings with `tlsAllowInvalidCertificates=true` | `PQC-T2` | Remove insecure flags; pin Atlas ISRG Root X1 / enterprise internal CA bundle in runtime truststore. | `COMPLIANT` |
| Atlas M10+ Tier-0/1 cluster without Customer Key Management (CMK) | `PQC-K1` | Provision symmetric AES-256 CMK in AWS KMS or GCP Cloud KMS (or RSA-4096 Managed HSM in Azure) with PrivateLink KMS routing; enable Encryption at Rest. | `COMPLIANT` (AWS/GCP) or `TRANSITIONAL` (Azure RSA-4096) |
| Self-managed `mongod` on OpenSSL 3.0 / RHEL 8 / Ubuntu 20.04 | `PQC-T1`, `PQC-T4` | Migrate to OpenSSL 3.5+ LTS base OS/container image and configure system `Groups = X25519MLKEM768:SecP256r1MLKEM768:X25519`. | `COMPLIANT` |
| Static `SCRAM-SHA-1` or unrotated DB user passwords | `PQC-I1`, `PQC-R2` | Migrate workforce users and workloads to `MONGODB-OIDC` (Entra ID / Okta / Cloud Workload Identity) or short-lived `MONGODB-X509`; disable `SCRAM-SHA-1`. | `COMPLIANT` |
| CSFLE/QE DEKs older than 365 days or using `local` KMS provider | `PQC-R4`, `PQC-K3` | Re-wrap DEKs to AWS/GCP symmetric KMS CMK via `keyVault.rewrapManyDataKey()`. | `COMPLIANT` |

### Blast Radius & Operational Risk Assessment

1. **Driver & Runtime Breakage on `TLS1_3` Cutover:**
   * Enforcing `TLS1_3` immediately rejects any client running Java 8 (pre-u261 without TLS 1.3 backport), Python linked to OpenSSL < 1.1.1, legacy BI tools (older Tableau/Power BI ODBC connectors), or older `.NET Framework 4.x` services on Windows Server 2019 (which lacks native Schannel TLS 1.3).
   * **Mitigation:** Monitor `serverStatus().transportSecurity["1.2"]` for 14 full business days (including month-end batch jobs) until the TLS 1.2 connection counter reaches **zero** before flipping `minimumEnabledTlsProtocol` to `TLS1_3`.
2. **TLS 1.3 Hybrid `X25519MLKEM768` Handshake Size & Firewall/MTU Impact:**
   * A hybrid `X25519MLKEM768` ClientHello grows from ~517 bytes to ~1,650 bytes, spanning two TCP segments over standard 1500-byte Ethernet MTU. Legacy stateful firewalls, DPI middleboxes, or misconfigured NAT gateways dropping fragmented/multi-segment ClientHello packets cause connection timeouts on port `27017`.
   * **Mitigation:** Always validate hybrid handshakes across corporate VPNs, PrivateLink endpoints, and egress proxies in Dev/Canary first; keep connection pooling (`maxPoolSize`, `minPoolSize`, `maxIdleTimeMS`) tuned so TLS handshakes occur rarely.
3. **Atlas Rolling Restart on Advanced Settings & CMK Enablement:**
   * Changing `minimumEnabledTlsProtocol` or enabling/rotating CMK triggers a **rolling restart** of replica set nodes and sharded cluster members (typically 5–15 minutes per shard, zero downtime if drivers use `retryWrites=true&retryReads=true` and `mongodb+srv://`).
4. **Azure Key Vault CMK Caveat & Compensating Controls:**
   * Because Azure Key Vault integration in MongoDB Atlas relies on asymmetric RSA wrapping (`RSA-4096` in Premium/Managed HSM), document `PQC-K1` as `TRANSITIONAL`, enable **`requirePrivateNetworking: true`** (Azure Private Link to Key Vault), enforce **90-day key rotation**, and apply **CSFLE/QE with an AWS/GCP symmetric KMS or KMIP HSM** for Tier-0 multi-decade fields if full non-RSA wrapping is mandated immediately.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### Sequenced Wave Plan

| Wave | Target Scope | Mosca Tier | Objective | Duration & Gate Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0: Canary / Dev** | Non-prod Atlas projects & self-managed Dev replica sets | Tier 2 | Upgrade drivers/runtimes, enforce `TLS1_3`, test OpenSSL 3.5 `X25519MLKEM768`, validate CMK & OIDC. | **2 Weeks.** Gate: 0 TLS 1.2 connections, 0 driver/MTU errors, successful restore drill. |
| **Wave 1: Standard Prod** | Internal tools, staging, ephemeral catalogs | Tier 2 | Roll out `TLS1_3`, PrivateLink/PSC, remove `0.0.0.0/0`, enable `MONGODB-OIDC`. | **3 Weeks.** Gate: `transportSecurity["1.2"] == 0` for 7 days. |
| **Wave 2: High Prod** | Customer operational DBs, CRM/ERP backends | Tier 1 | Enable CMK (AWS/GCP symmetric or Azure HSM RSA-4096), enforce `TLS1_3`, upgrade BI/ETL connectors. | **4–6 Weeks.** Gate: Month-end batch jobs verified on TLS 1.3; automated CMK rotation active. |
| **Wave 3: Critical Prod** | Regulated PII/PHI, financial ledgers, CSFLE/QE clusters | Tier 0 | Full `TLS1_3` + PrivateLink/PSC + CMK + Backup Compliance Policy (WORM) + CSFLE/QE `rewrapManyDataKey` + OpenSSL 3.5+ self-managed nodes. | **6–8 Weeks.** Gate: Security sign-off, immutable audit trail verified, DR restore tested. |

### Maintenance Windows & Rollback Strategy

* **Maintenance Window:** Schedule Atlas `minimumEnabledTlsProtocol: TLS1_3` and CMK enablement during low-traffic windows (rolling elections cause brief < 5-second primary stepdowns). For self-managed clusters, perform rolling node upgrades (secondaries first, `rs.stepDown()`, then former primary).
* **Rollback Criteria:** Any > 0.5% spike in `MongoNetworkError` / TLS handshake alert errors or critical batch job failure within 30 minutes of cutover.
* **Fast Rollback Command (Atlas):**
  ```bash
  atlas clusters advancedSettings update <clusterName> \
    --projectId <projectId> \
    --minimumEnabledTLSProtocol TLS1_2
  ```
  *(Note: Re-enabling `TLS1_2` triggers another rolling restart (~5–10 min); never disable Encryption at Rest CMK as a rollback—CMK changes are forward-only with key-version revert via KMS.)*

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Enforce PrivateLink / PSC & Remove Public Ingress (`PQC-T1`, `PQC-T4`)

```bash
# Example: Create AWS PrivateLink endpoint service in Atlas (repeat for Azure/GCP PSC as needed)
atlas privateEndpoints aws create \
  --projectId "$PROJECT_ID" \
  --region US_EAST_1

# After creating the VPC Endpoint in AWS/Azure/GCP, register the interface endpoint in Atlas
atlas privateEndpoints aws interfaces create <endpointServiceId> \
  --projectId "$PROJECT_ID" \
  --privateEndpointId vpce-0123456789abcdef0

# Remove overly broad public IP access list entries once PrivateLink traffic is verified
atlas accessLists delete 0.0.0.0/0 --projectId "$PROJECT_ID" --force
```

### Task 2: Enable Encryption at Rest with Symmetric Cloud KMS CMK (`PQC-R1`, `PQC-K1`, `PQC-K4`)

**AWS KMS (Symmetric AES-256 — `COMPLIANT`):**
```bash
# Enable AWS KMS Encryption at Rest with Private Networking via Atlas Admin API v2
atlas api encryptionAtRest updateEncryptionAtRest --groupId "$PROJECT_ID" --file - <<'EOF'
{
  "awsKms": {
    "enabled": true,
    "customerMasterKeyID": "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab",
    "region": "US_EAST_1",
    "roleId": "<atlas-cloud-provider-access-role-id>",
    "requirePrivateNetworking": true
  }
}
EOF

# Enable CMK on the specific cluster (triggers rolling restart)
atlas clusters update "$CLUSTER_NAME" \
  --projectId "$PROJECT_ID" \
  --encryptionAtRestProvider AWS
```

**GCP Cloud KMS (Symmetric AES-256 — `COMPLIANT`):**
```bash
atlas api encryptionAtRest updateEncryptionAtRest --groupId "$PROJECT_ID" --file - <<'EOF'
{
  "googleCloudKms": {
    "enabled": true,
    "keyVersionResourceID": "projects/my-kms-proj/locations/us-east1/keyRings/atlas-kr/cryptoKeys/atlas-cmk/cryptoKeyVersions/1",
    "roleId": "<atlas-gcp-service-account-role-id>"
  }
}
EOF
```

### Task 3: Enforce TLS 1.3 on Atlas Clusters (`PQC-T1`)

```bash
# Enforce TLS 1.3 minimum protocol (requires M10+ dedicated cluster)
atlas clusters advancedSettings update "$CLUSTER_NAME" \
  --projectId "$PROJECT_ID" \
  --minimumEnabledTLSProtocol TLS1_3

# Verify setting applied
atlas clusters advancedSettings describe "$CLUSTER_NAME" \
  --projectId "$PROJECT_ID" --output json | jq '.minimumEnabledTlsProtocol'
```

### Task 4: Harden Self-Managed MongoDB Enterprise for OpenSSL 3.5+ Hybrid `ML-KEM` (`PQC-T1`, `PQC-T4`, `PQC-R1`)

1. Configure the host OpenSSL 3.5+ policy (`/etc/ssl/openssl.cnf`) so `mongod` and `mongos` prioritize NIST hybrid PQC groups:
   ```ini
   [openssl_init]
   ssl_conf = ssl_sect

   [ssl_sect]
   system_default = system_default_sect

   [system_default_sect]
   MinProtocol = TLSv1.3
   Groups = X25519MLKEM768:SecP256r1MLKEM768:X25519:P-256
   ```
2. Update `/etc/mongod.conf` (apply via rolling restart across all replica set/shard members):
   ```yaml
   net:
     port: 27017
     tls:
       mode: requireTLS
       certificateKeyFile: /etc/mongodb/tls/member.pem
       CAFile: /etc/mongodb/tls/ca-chain.pem
       clusterFile: /etc/mongodb/tls/cluster-member.pem
       clusterCAFile: /etc/mongodb/tls/ca-chain.pem
       disabledProtocols: TLS1_0,TLS1_1,TLS1_2
       allowConnectionsWithoutCertificates: false
       allowInvalidCertificates: false
       allowInvalidHostnames: false

   security:
     authorization: enabled
     clusterAuthMode: x509
     enableEncryption: true
     encryptionCipherMode: AES256-CBC
     kmip:
       serverName: kmip.internal.corp
       port: 5696
       serverCAFile: /etc/mongodb/kmip/kmip-ca.pem
       clientCertificateFile: /etc/mongodb/kmip/kmip-client.pem
       rotateMasterKey: false

   setParameter:
     authenticationMechanisms: MONGODB-OIDC,MONGODB-X509,SCRAM-SHA-256
   ```

### Task 5: Rotate CSFLE / Queryable Encryption DEKs (`PQC-R4`, `PQC-K3`)

Run via `mongosh` connected with your KMS provider credentials to envelope re-wrap all DEKs onto the newly rotated symmetric KMS CMK without rewriting collection data:

```javascript
// Re-wrap all DEKs older than 90 days onto the current symmetric AWS KMS CMK
const keyVault = db.getMongo().getKeyVault();
const cutoff = new Date(Date.now() - 90 * 24 * 60 * 60 * 1000);

const result = keyVault.rewrapManyDataKey(
  { updateDate: { $lt: cutoff } },
  {
    provider: "aws",
    masterKey: {
      key: "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab",
      region: "us-east-1"
    }
  }
);
printjson(result);
```

### Task 6: Migrate to OIDC Workforce & Workload Identity (`PQC-I1`)

Configure an Atlas Federated Authentication OIDC Identity Provider (Entra ID / Okta / GCP / AWS) and connect without static passwords:

```bash
# Workforce OIDC interactive login via mongosh
mongosh "mongodb+srv://<cluster>.mongodb.net/?tls=true&authMechanism=MONGODB-OIDC"

# Workload OIDC (e.g., AWS EKS / Azure AKS / GKE) connection URI
# mongodb+srv://<cluster>.mongodb.net/?tls=true&authMechanism=MONGODB-OIDC&authMechanismProperties=ENVIRONMENT:azure,TOKEN_RESOURCE:api://<atlas-app-id>
```

### Task 7: Post-Change Verification Suite

```bash
# 1. Confirm TLS 1.3 + Hybrid ML-KEM group negotiation (OpenSSL 3.5+ client)
openssl s_client -connect "${TARGET_HOST}:27017" \
  -servername "$TARGET_HOST" \
  -tls1_3 \
  -groups X25519MLKEM768 \
  </dev/null 2>&1 | grep -E "Protocol|Cipher|Server Temp Key|Verify return code"
# Expected (Self-managed OpenSSL 3.5+ / PQC-enabled Atlas node):
#   Protocol  : TLSv1.3
#   Cipher    : TLS_AES_256_GCM_SHA384
#   Server Temp Key: X25519MLKEM768, 1216 bits
#   Verify return code: 0 (ok)

# 2. Confirm TLS 1.2 is strictly rejected
openssl s_client -connect "${TARGET_HOST}:27017" \
  -servername "$TARGET_HOST" -tls1_2 </dev/null 2>&1 | grep -i "protocol version"

# 3. Confirm zero TLS 1.2 sessions inside mongosh post-cutover
mongosh "mongodb+srv://${CLUSTER_HOST}/?tls=true&authMechanism=MONGODB-OIDC" \
  --quiet --eval 'printjson(db.adminCommand({serverStatus:1}).transportSecurity)'
```

---

## 7. Database User & Application Team FAQ

**Q1: Will enforcing `TLS1_3` or hybrid `X25519MLKEM768` require changing our MongoDB collections or re-encrypting terabytes of documents?**  
No. MongoDB Atlas and WiredTiger Encryption at Rest already use **AES-256**, which is quantum-resilient under NIST and CNSA 2.0 guidance. Enabling `TLS1_3` protects data in transit, and rotating CMKs or running `rewrapManyDataKey()` only re-wraps tiny envelope keys—never your bulk documents.

**Q2: Will enabling `minimumEnabledTlsProtocol: TLS1_3` cause application downtime?**  
Atlas performs a rolling restart across replica set nodes. Applications using `mongodb+srv://` with `retryWrites=true&retryReads=true` experience at most a brief (< 5s) election stepdown. However, any application running an outdated driver or runtime that cannot speak TLS 1.3 **will immediately fail to connect**—which is why Phase 1 monitors `transportSecurity["1.2"]` down to zero before cutover.

**Q3: Do application teams need to change their MongoDB connection strings?**  
Check three things: (1) ensure `tls=true` (implied by `mongodb+srv://`), (2) **remove** any `tlsAllowInvalidCertificates=true`, `tlsAllowInvalidHostnames=true`, or `tlsInsecure=true` flags (`PQC-T2`), and (3) migrate from `username:password@` SCRAM URIs to `authMechanism=MONGODB-OIDC` or `MONGODB-AWS` (`PQC-I1`).

**Q4: How do we know if our application driver supports hybrid `ML-KEM`?**  
MongoDB drivers delegate TLS to the language runtime/OS library: Go 1.24+ (`mongo-driver/v2`) negotiates `X25519MLKEM768` automatically; Python, Node.js, and C/C++ drivers inherit it automatically when deployed on base images with **OpenSSL 3.5+**; Java drivers gain it on **JDK 24+**; .NET gains it on **Windows Server 2025** or Linux OpenSSL 3.5+.

**Q5: What performance impact should we expect from TLS 1.3 and hybrid `X25519MLKEM768`?**  
TLS 1.3 actually reduces handshake latency from 2-RTT to **1-RTT**, offsetting the ~0.2–0.5 ms CPU cost of `X25519MLKEM768`. Because MongoDB drivers maintain persistent TCP connection pools, steady-state CRUD query latency impact is effectively **zero (< 0.1%)**.

**Q6: We use Client-Side Field Level Encryption (CSFLE) or Queryable Encryption. Is it quantum-safe?**  
Yes for bulk data—CSFLE and QE use **AES-256** DEKs. To achieve full `COMPLIANT` status (`PQC-R4`, `PQC-K1`), verify that your DEKs are wrapped by a **symmetric AES-256 CMK** in AWS KMS, GCP Cloud KMS, or a KMIP HSM (not a local keyfile), and run `rewrapManyDataKey()` annually.

**Q7: Our BI tool (Tableau / Power BI / Looker) connects to Atlas SQL / BI Connector and fails after `TLS1_3` cutover. What happened?**  
Older MongoDB ODBC/JDBC drivers bundled with desktop BI clients often link to legacy OpenSSL 1.1.1 or old Schannel configurations. Upgrade to the latest **MongoDB Atlas SQL ODBC/JDBC Driver** and ensure the host OS (e.g., Windows 11 / Windows Server 2022+) has TLS 1.3 enabled in Schannel.

**Q8: Why does our Azure-hosted MongoDB Atlas cluster show `TRANSITIONAL` on `PQC-K1` even with CMK enabled?**  
Azure Key Vault CMK integration in Atlas wraps DEKs with an asymmetric RSA key rather than a symmetric AES-256 key. Using **RSA-4096 in Azure Key Vault Premium/Managed HSM** with `requirePrivateNetworking: true` satisfies the approved `TRANSITIONAL` bridge state under `STD-DATA-PQC-001` until symmetric `oct-HSM` / `ML-KEM` wrapping reaches GA.

---

## See Also
* [Enterprise Post-Quantum Cryptography (PQC) Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)
* [SOP: Valkey (Self-Managed / Open-Source)](valkey.md)
* [SOP: Oracle Database (On-Prem, Exadata, OCI, @Azure, @GCP)](oracle-database.md)
* [SOP: Databricks & Unity Catalog](databricks-uc.md)
* [SOP: Azure Cosmos DB](../azure/cosmos-db.md)
* [SOP: GCP Cloud Firestore](../gcp/firestore.md)
