---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) for Azure Data Explorer (Kusto), Event Hubs & HDInsight / AKS Spark"
description: "Real-time telemetry, CDC event buses, and distributed Spark clusters move high-volume sensitive streams continuously—making inter-broker, producer-to-hub, ingestion, and executor-to-executor encryption prime targets."
tags: [pqc, security, cryptography, sop, azure, azure-data-explorer, kusto, event-hubs, kafka, hdinsight, aks-spark, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) for Azure Data Explorer (Kusto), Event Hubs & HDInsight / AKS Spark

> **SOP ID:** `SOP-PQC-AZ-ADX-EH-001`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** December 5, 2026  
> **Platform Scope:** Azure Data Explorer (ADX / Kusto Clusters), Microsoft Fabric Eventhouse (KQL Databases), Azure Event Hubs (AMQP, HTTPS, and Apache Kafka protocol endpoints), Azure HDInsight (Classic), and Azure HDInsight on AKS (Apache Spark, Trino, Flink).  
> **Target Audience:** Streaming & Telemetry Engineers, Real-Time Analytics Admins, Kafka/Spark Platform Engineers, Kubernetes/AKS Engineers, and Security Architects.

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

### 1.1 Exact Dec 2026 Readiness Across Streaming, Kusto & Spark

Real-time telemetry, CDC event buses, and distributed Spark clusters move high-volume sensitive streams continuously—making **inter-broker, producer-to-hub, ingestion, and executor-to-executor encryption** prime targets for Harvest Now, Decrypt Later (HNDL). Under **Microsoft's Quantum Safe Program (QSP 2029)**, these three Azure platform families have distinct December 2026 capabilities:

1. **Azure Event Hubs (AMQP / HTTPS / Kafka Endpoint) — Native TLS 1.3 Enforcement GA!**
   - **Major 2026 Highlight:** Unlike Azure Storage, **Azure Event Hubs natively supports enforcing `minimumTlsVersion: 1.3`** across AMQP, HTTPS, and the **Apache Kafka (`:9093`) protocol endpoint**! Setting `--minimum-tls-version 1.3` actively rejects legacy TLS 1.0/1.1/1.2 clients.
   - Native hybrid `X25519MLKEM768` on Event Hubs PaaS gateways is pending QSP 2029 GA, so enforcing `minimumTlsVersion=1.3` + **Private Endpoints** (`publicNetworkAccess=Disabled`) + **`disableLocalAuth=true`** (Entra ID RBAC / Kafka `SASL_SSL` with `OAUTHBEARER`) delivers the strongest approved **`TRANSITIONAL`** streaming posture on Azure today.
   - **At Rest & Double Encryption:** All Event Hubs namespaces encrypt buffered messages with **AES-256**. **Premium** and **Dedicated** tiers support **Customer-Managed Keys (CMK)** (`RSA` / `RSA-HSM` 3072/4096 in Key Vault / Managed HSM) plus **Infrastructure Double Encryption** (must be enabled at **namespace/cluster creation time**!).
2. **Azure Data Explorer (Kusto) & Fabric Eventhouse:**
   - **Transit:** ADX clusters enforce **TLS 1.2 minimum** and automatically negotiate **TLS 1.3** with modern Kusto SDKs (.NET `Kusto.Data` 12+, Python `azure-kusto-data` 4.5+, Java `kusto-data` 5+ on JDK 21+). Because ADX does not yet expose a strict `minimumTlsVersion=1.3` ARM toggle or native hybrid `ML-KEM` gateway, Tier-0/1 clusters require **Private Endpoints** (`publicNetworkAccess=Disabled`) + **Managed Private Endpoints** (for Event Hubs/ADLS ingestion) + optional **Azure Front Door Premium (`X25519MLKEM768`)** fronting external query APIs.
   - **At Rest & Double Encryption:** ADX encrypts local SSD hot cache and cold Blob storage with **AES-256**, supports **Key Vault / Managed HSM CMK** (`az kusto cluster update --key-vault-properties`), and supports **Double Encryption (`--enable-double-encryption true`)** — **CRITICAL CAVEAT:** Double Encryption on ADX is **creation-time immutable** and cannot be toggled onto an existing cluster!
   - **Fabric Eventhouse:** Inherits Microsoft Fabric Workspace CMK (Managed HSM `RSA-HSM-4096`), OneLake AES-256 storage, and Fabric Managed Private Endpoints (see [SOP: Microsoft Fabric & Azure Synapse Analytics](fabric-synapse.md)).
3. **Azure HDInsight (Classic) vs. HDInsight on AKS (Spark / Trino / Flink):**
   - **HDInsight (Classic):** VM-based Hadoop/Spark clusters frequently run older Linux/JDK stacks pinned to TLS 1.2 with legacy Ambari/ZooKeeper/HDFS configs. Classic HDInsight supports Encryption in Transit (`--encryption-in-transit`) and Disk Encryption CMK, but lacks a clean path to OpenSSL 3.5+ / hybrid `ML-KEM` — **treat Classic HDInsight as a migration candidate to HDInsight on AKS, Fabric Spark, or Databricks!**
   - **HDInsight on AKS (Spark / Trino / Flink):** Containerized big-data compute on AKS backed by **ADLS Gen2 (AES-256 + CMK)**, **AKS OS/ephemeral disk encryption with CMK (Disk Encryption Set)**, **Entra ID Managed Identity**, **Spark RPC AES-256-GCM encryption** (`spark.network.crypto.enabled=true` + `spark.io.encryption.enabled=true`), **TLS 1.3 pod-to-pod/ingress encryption** (via Istio/Envoy / OpenSSL 3.5+ / JDK 21+), and **Azure Front Door hybrid `X25519MLKEM768`** fronting external Spark/Trino gateways!

### 1.2 Shared Responsibility Matrix

| Cryptographic Layer | Microsoft Owns (Azure PaaS) | Customer Platform Team Owns |
| :--- | :--- | :--- |
| **Event Hubs Transit & Storage** | Gateway TLS 1.3 termination, AES-256 message store, QSP 2029 `ML-KEM` gateway & CMK roadmap | Setting `--minimum-tls-version 1.3`, `--disable-local-auth true`, Private Endpoints, Managed HSM CMK + Infrastructure Encryption (Premium/Dedicated), upgrading Kafka/AMQP clients to TLS 1.3 + `OAUTHBEARER` |
| **ADX (Kusto) / Eventhouse** | Cluster TLS 1.2/1.3 gateway, hot-cache/cold-store AES-256 engine, QSP 2029 roadmap | Provisioning Tier-0 clusters with `--enable-double-encryption true`, binding Managed HSM CMK (`RSA-HSM-4096`), disabling public network access, configuring Managed Private Endpoints, upgrading Kusto SDKs |
| **HDInsight on AKS (Spark/Trino)** | AKS control plane, underlying host encryption, container runtime patching | Enabling AKS Disk Encryption Set CMK, ADLS Gen2 CMK/double encryption, Spark `spark.network.crypto.enabled=true` (AES-256) + TLS 1.3, Entra Workload Identity, and Azure Front Door hybrid `X25519MLKEM768` ingress |
| **Client Producers, Consumers & SDKs** | Publishing updated Azure SDKs (`azure-eventhubs`, `azure-kusto-data`, Kafka OAuth extensions) | Eliminating SAS connection strings, upgrading producer/consumer runtimes (JDK 21+/24+, .NET 8/9, Python OpenSSL 3.5+, `librdkafka` 2.6+), enforcing strict hostname/cert validation |

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Control Area | COMPLIANT (Target PQC) | TRANSITIONAL (Approved 2026 Bridge) | NON-COMPLIANT (Remediate per Mosca Tier) |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Transport Protocol** | Hybrid `X25519MLKEM768` TLS 1.3 via **Azure Front Door PQC** (external Kusto/Trino/HTTPS gateways) or native QSP 2029 PaaS endpoints; AKS Istio/Envoy mTLS with BoringSSL/OpenSSL 3.5+ `X25519MLKEM768`. | **Event Hubs:** `minimumTlsVersion=1.3` enforced + Private Endpoint. **ADX / Eventhouse / AKS Spark:** TLS 1.3 negotiated by upgraded clients + `publicNetworkAccess=Disabled` + Private Endpoints. | Event Hubs with `minimumTlsVersion` set to `1.0`, `1.1`, or **`1.2`** (when `1.3` is natively available!); plaintext Kafka (`PLAINTEXT`), public internet Tier-0 ADX/Event Hubs without Front Door PQC. |
| **PQC-T2** | **Certificate Validation** | Strict TLS chain & hostname verification (`ssl.endpoint.identification.algorithm=https` in Kafka clients; strict validation in Kusto/AMQP SDKs). | Same as Compliant (no transitional exception). | Kafka `ssl.endpoint.identification.algorithm=""` (hostname check disabled), `InsecureSkipVerify=true`, or untrusted self-signed cluster certs. |
| **PQC-T3** | **Client SDKs, Kafka & Spark Runtimes** | Kusto SDKs, `azure-eventhubs`, `kafka-clients` 3.8+/4.0+ on JDK 24+, `librdkafka` 2.6+ on OpenSSL 3.5+, Spark 3.5+/4.0 on JDK 21+/24+. | Kusto SDK (.NET 12+, Python 4.5+, Java 5+), Event Hubs SDK latest, Kafka clients on JDK 21+ / OpenSSL 3.0+ negotiating TLS 1.3 + OAuthBearer. | Legacy `Microsoft.Azure.EventHubs` (deprecated track-1 SDK), Kusto SDK on .NET Framework 4.6/JDK 8, or `librdkafka` on OpenSSL 1.1.1 unable to speak TLS 1.3. |
| **PQC-T4** | **East-West, Inter-Broker & Spark RPC** | Hybrid PQC mTLS 1.3 (Istio/Envoy PQC) on AKS Spark/Trino + AES-256 Spark shuffle/RPC crypto + Private Link ingestion (Event Hubs → ADX). | ADX Managed Private Endpoints to Event Hubs & ADLS Gen2; Spark `spark.network.crypto.enabled=true` (AES-256) + `spark.ssl.enabled=true` (TLS 1.3); Classic HDInsight `--encryption-in-transit true` (queued for AKS migration). | Unencrypted Spark shuffle/RPC traffic on AKS/HDInsight, Classic HDInsight without Encryption in Transit, or public-IP Event Hubs → ADX data connections. |
| **PQC-T5** | **External Telemetry & Partner Streams** | Partner streams ingested via Azure Front Door PQC (`X25519MLKEM768`) or Private Link/ExpressRoute into Event Hubs `TLS 1.3` (`OAUTHBEARER`). | External IoT/Kafka producers using TLS 1.3 + short-lived Entra ID OAuth tokens over allowlisted IP/Private Link. | Unauthenticated/SAS-key HTTP ingestion endpoints or TLS 1.2 partner Kafka bridges carrying Tier-0 events. |
| **PQC-R1** | **Storage, Cache & Disk Cipher** | **AES-256** + **Double Encryption** on ADX (`enableDoubleEncryption=true`), Event Hubs Dedicated/Premium (`requireInfrastructureEncryption=true`), and AKS Disk Encryption Set CMK + ADLS Gen2 double encryption. | Single-layer AES-256 on existing legacy ADX/Event Hubs Standard tiers (Tier-1/2) queued for Premium/Dedicated double-encrypted refresh. | Classic HDInsight with unencrypted OS/data disks, unencrypted Spark spill volumes (`spark.io.encryption.enabled=false`), or AES-128 configs. |
| **PQC-R2** | **Hashing & Integrity** | SHA-384 / SHA-512 in KQL (`hash_sha256` where 256-bit is max KQL built-in, or Python/Spark UDF SHA-512 for regulated digests). | KQL `hash_sha256()` (since KQL natively provides `hash_sha256` / `hash_sha1` / `hash_md5`). | KQL `hash_md5()` or `hash_sha1()` used for PII pseudonymization or security/integrity hashing! |
| **PQC-R3** | **Backups, Event Capture & Archives** | Event Hubs Capture & ADX Continuous Export writing AES-256 Parquet to **Immutable WORM** double-encrypted ADLS Gen2. | Continuous Export / Event Hubs Capture to CMK-encrypted ADLS Gen2 with locked WORM retention. | Event Hubs Capture / ADX export writing to mutable storage with Shared Key auth or without CMK/WORM. |
| **PQC-R4** | **Payload / Message-Level Encryption** | Application-layer **AES-256-GCM** message payload encryption with Managed HSM symmetric `oct-HSM` or `ML-KEM` KEK for Tier-0 PII/PHI events before publishing to Event Hubs/Kafka. | AES-256-GCM message envelope encryption with Managed HSM `RSA-HSM-4096` KEK for Tier-0 regulated streams. | Sensitive Tier-0 payloads (PANs, SSNs, secrets) published in plaintext into multi-tenant Event Hubs topics or unmasked Kusto tables. |
| **PQC-K1** | **KEK Wrapping (CMK)** | `ML-KEM` or symmetric `oct-HSM` CMK wrapping once GA under QSP 2029. | **Azure Managed HSM `RSA-HSM` 3072/4096** (or Key Vault Premium HSM) configured on ADX, Event Hubs (Premium/Dedicated), Fabric Eventhouse, and AKS Disk Encryption Set with auto-rotation. | Platform-managed keys only on Tier-0 ADX/Event Hubs where CMK is mandated, software-only `RSA-2048` keys, or pinned key versions blocking rotation. |
| **PQC-K2** | **KMS / HSM Readiness** | FIPS 140-3 Level 3 Azure Managed HSM with `ML-KEM`/`ML-DSA` GA. | Azure Managed HSM / Key Vault Premium (HSM-backed) with Soft-Delete + Purge Protection enabled. | Key Vault Standard for Tier-0 CMK, or Key Vault without purge protection. |
| **PQC-K3** | **Automated Key Rotation** | Automated CMK rotation ($\le$ 90d Tier-0 / $\le$ 365d Tier-1) using versionless URIs (Event Hubs / ADX omit `keyVersion` for auto-rotation). | Annual CMK rotation with documented & tested DR validation. | Hardcoded `keyVersion` GUIDs in `az kusto cluster` or Event Hubs CMK config; never-rotated keys. |
| **PQC-K4** | **BYOK Key Import** | BYOK import via `ML-KEM` / AES-KWP / offline Managed HSM ceremony. | RSA-4096 HSM KEK import with Prod/Non-Prod vault isolation. | Shared CMK across Prod and Dev/Test clusters/namespaces. |
| **PQC-I1** | **Stream & Cluster Auth** | **Event Hubs:** `disableLocalAuth=true` (100% Entra ID RBAC & Kafka `SASL_SSL` `OAUTHBEARER`). **ADX & AKS Spark:** 100% Entra ID Managed Identity / Workload Identity. | Entra ID primary + short-lived OIDC/JWT tokens (on QSP 2029 `ML-DSA` roadmap). | Event Hubs **`disableLocalAuth=false`** using static SAS Connection Strings (`RootManageSharedAccessKey` / Kafka `PLAIN` SAS), Classic HDInsight static cluster admin passwords, or ADX SAS-based ingestion. |
| **PQC-I2** | **PKI & Mesh Certificates** | Automated `ML-DSA` / hybrid certs via AKS cert-manager / Istio CA / Key Vault PKI. | Automated $\le$ 24h SPIFFE/Istio workload certs or $\le$ 90-day ECDSA P-384 internal CA certs. | Manual multi-year static keystores/truststores baked into Spark Docker images or Kafka client containers. |
| **PQC-I3** | **Container & JAR Signing** | AKS Spark / Trino / Flink container images & custom UDF JARs signed with `ML-DSA` / Cosign + AKS Image Integrity (Notation/Ratify). | Signed with ECDSA P-384 via Notation/Cosign enforced at AKS admission control. | Unsigned container images or unverified Maven JARs pulled at runtime into Tier-0 Spark/ADX Python sandboxes. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | ADX (`Command`, `Query`, `Ingestion`), Event Hubs (`OperationalLogs`, `KafkaCoordinatorLogs`), and AKS audit logs exported to Immutable WORM ADLS Gen2 + Sentinel with SHA-384/512 digest. | Diagnostic logs enabled to Log Analytics + Immutable WORM Blob Archive. | Diagnostic logging disabled on Event Hubs/ADX/AKS. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All Spark/Kafka TLS configs (`ssl.protocol=TLSv1.3`), Key Vault URIs, and auth settings externalized via Helm/Bicep/Terraform; automated CBOM via Resource Graph. | Externalized configs + quarterly Resource Graph CBOM refresh. | Hardcoded `TLSv1.2`, weak cipher lists, SAS keys, or `hash_md5()` in KQL policies or Spark jobs. |
| **PQC-A2** | **Schema & Buffer Sizing** | KQL `string`/`dynamic` columns, Kafka `max.message.bytes` / TLS buffer sizes, and Event Hubs message limits verified for PQC certs/tokens ($\ge$ 16 KB; Event Hubs Premium/Dedicated supports up to 1 MB messages; ADX `string` up to 1 MB). | Audited telemetry schemas and JWT/header buffers (note: Kafka/HTTP auth headers must allow $\ge$ 16 KB for future `ML-DSA` OAuth JWTs!). | Fixed small header/token buffers (`< 8 KB`) in custom API proxies or Spark connectors truncating larger PQC JWTs/certs. |
| **PQC-A3** | **Vendor Governance** | Track Microsoft QSP 2029 for Event Hubs/ADX `ML-KEM` & `ML-KEM` CMK; track Confluent/Kafka, Trino, and Spark PQC/OpenSSL 3.5+ milestones. | Vendor roadmaps tracked quarterly; zero new Classic HDInsight deployments. | Provisioning new Classic HDInsight clusters or buying legacy IoT/Kafka gateways incapable of TLS 1.3 + OAuthBearer. |

---

## 3. Phase 1: Discovery (How to Identify)

### 3.1 Azure Resource Graph (KQL) — Fleet-Wide Event Hubs, ADX & HDInsight Audit

```bash
# 1. Audit all Azure Event Hubs Namespaces (TLS 1.3, Local Auth/SAS, Public Access, CMK, Double Encryption)
az graph query -q "
Resources
| where type =~ 'microsoft.eventhub/namespaces'
| extend skuName = tostring(sku.name),
         minTls = tostring(properties.minimumTlsVersion),
         disableLocalAuth = coalesce(tobool(properties.disableLocalAuth), false),
         publicAccess = tostring(properties.publicNetworkAccess),
         kafkaEnabled = tobool(properties.kafkaEnabled),
         keySource = tostring(properties.encryption.keySource),
         infraEnc = coalesce(tobool(properties.encryption.requireInfrastructureEncryption), false)
| extend pqcStatus = case(
    minTls != '1.3', 'NON-COMPLIANT (TLS < 1.3)',
    disableLocalAuth == false, 'NON-COMPLIANT (SAS Enabled)',
    publicAccess != 'Disabled', 'NON-COMPLIANT (Public Net)',
    skuName in ('Premium', 'Dedicated') and (keySource != 'Microsoft.KeyVault' or infraEnc == false), 'GAP (CMK/DoubleEnc)',
    'TRANSITIONAL-READY'
  )
| project subscriptionId, resourceGroup, name, skuName, pqcStatus,
          minTls, disableLocalAuth, publicAccess, kafkaEnabled, keySource, infraEnc
| order by pqcStatus asc, name asc
" --first 1000 -o table

# 2. Audit all Azure Data Explorer (Kusto) Clusters (Double Encryption, CMK, Public Access, Disk Encryption)
az graph query -q "
Resources
| where type =~ 'microsoft.kusto/clusters'
| extend doubleEnc = coalesce(tobool(properties.enableDoubleEncryption), false),
         diskEnc = coalesce(tobool(properties.enableDiskEncryption), false),
         cmkVault = tostring(properties.keyVaultProperties.keyVaultUri),
         cmkVersion = tostring(properties.keyVaultProperties.keyVersion),
         publicAccess = tostring(properties.publicNetworkAccess),
         restrictOutbound = tostring(properties.restrictOutboundNetworkAccess)
| project subscriptionId, resourceGroup, name, location, sku=sku.name,
          doubleEnc, diskEnc, cmkVault, cmkVersion, publicAccess, restrictOutbound
| order by doubleEnc asc, publicAccess desc
" --first 1000 -o table

# 3. Inventory Classic HDInsight vs HDInsight on AKS Clusters
az graph query -q "
Resources
| where type in~ ('microsoft.hdinsight/clusters', 'microsoft.hdinsight/clusterpools/clusters')
| project subscriptionId, resourceGroup, type, name, location,
          encInTransit = tostring(properties.encryptionInTransitProperties.isEncryptionInTransitEnabled),
          minTls = tostring(properties.minSupportedTlsVersion),
          clusterVersion = tostring(properties.clusterVersion)
" --first 1000 -o table
```

### 3.2 Azure CLI & KQL — Deep Inspection of Event Hubs, ADX & AKS Spark

```bash
# 1. Inspect Event Hubs Namespace TLS, Local Auth, and Kafka settings
EH_RG="<eh-rg>"
EH_NS="<eh-namespace>"
az eventhubs namespace show --resource-group "$EH_RG" --name "$EH_NS" \
  --query "{SKU:sku.name, MinTLS:minimumTlsVersion, DisableLocalAuth:disableLocalAuth, PublicAccess:publicNetworkAccess, Encryption:encryption}" -o json

# 2. Inspect Azure Data Explorer (Kusto) Cluster CMK, Double Encryption & Managed Private Endpoints
ADX_RG="<adx-rg>"
ADX_NAME="<kusto-cluster>"
az kusto cluster show --resource-group "$ADX_RG" --name "$ADX_NAME" \
  --query "{DoubleEnc:enableDoubleEncryption, DiskEnc:enableDiskEncryption, KeyVault:keyVaultProperties, PublicAccess:publicNetworkAccess, RestrictOutbound:restrictOutboundNetworkAccess}" -o json

az kusto managed-private-endpoint list --resource-group "$ADX_RG" --cluster-name "$ADX_NAME" -o table

# 3. Inspect AKS / HDInsight on AKS Spark configs for RPC encryption & TLS settings (kubectl)
kubectl get configmaps -A -o json | jq -r '
  .items[] | select(.data | to_entries[]? | .value | test("spark\\.(network\\.crypto|ssl|io\\.encryption)"; "i"))
  | {namespace: .metadata.namespace, name: .metadata.name}'
```

**KQL Query Inside Azure Data Explorer / Fabric Eventhouse (Detect `hash_md5`/`hash_sha1` in Update Policies & Functions):**
```kql
// 1. Scan stored KQL functions for legacy MD5 / SHA1 hashing (PQC-R2)
.show functions
| where Body has_any ("hash_md5", "hash_sha1")
| project Name, Parameters, Body

// 2. Check recent client applications & SDK versions querying the Kusto cluster (PQC-T3)
.show queries
| where StartedOn > ago(7d)
| summarize QueryCount = count() by Application, ClientActivityId = split(ClientActivityId, ";")[0]
| order by QueryCount desc
```

**Log Analytics Query for Event Hubs (Detect SAS vs. Entra ID & Legacy TLS Clients before Enforcing TLS 1.3):**
```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.EVENTHUB"
| where TimeGenerated > ago(30d)
| summarize EventCount = count() by Resource, OperationName, Category, ResultType, properties_s
| order by EventCount desc
```

### 3.3 CBOM Checklist for ADX, Event Hubs & HDInsight/AKS Spark

- [ ] Every Event Hubs namespace: SKU (Basic/Standard vs. Premium/Dedicated), `minimumTlsVersion`, `disableLocalAuth`, Kafka consumers/producers (`OAUTHBEARER` vs. SAS `PLAIN`), CMK & Infrastructure Encryption.
- [ ] Every ADX Cluster & Fabric Eventhouse: `enableDoubleEncryption` (flag `false` on Tier-0 for recreation!), `keyVaultProperties` (versionless URI?), `publicNetworkAccess`, Managed Private Endpoints, and Kusto SDK versions across all querying apps.
- [ ] Every Classic HDInsight cluster (migration target) and HDInsight on AKS / AKS Spark pool (AKS Disk Encryption Set CMK, `spark.network.crypto.enabled`, Istio/Envoy TLS version, container signing state).

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Decision Matrix

| Discovery Finding | Control Violated | Risk / Mosca Impact | Required Remediation Action |
| :--- | :--- | :--- | :--- |
| Event Hubs namespace on `minimumTlsVersion: 1.2` (or `1.0`/`1.1`) | `PQC-T1` | **Critical (Quick Win!)** — TLS 1.3 is natively supported! | Upgrade legacy Kafka/AMQP SDKs to JDK 21+ / .NET 8+ / OpenSSL 3.0+, then enforce `--minimum-tls-version 1.3`. |
| Event Hubs `disableLocalAuth=false` (SAS connection strings / Kafka `PLAIN` SAS) | `PQC-I1` | **Critical** — static shared secrets | Assign `Azure Event Hubs Data Sender` / `Receiver` Entra ID RBAC roles; migrate Kafka clients to `SASL_SSL` + `OAUTHBEARER`; flip `--disable-local-auth true`. |
| Tier-0 Event Hubs on Standard tier (no CMK/Double Enc) or missing Infra Encryption | `PQC-R1`, `PQC-K1` | **High (Creation-time immutable)** | Provision **Event Hubs Premium or Dedicated** with Infrastructure Double Encryption + Managed HSM `RSA-HSM-4096` CMK + Private Endpoints and migrate producers/consumers. |
| Tier-0 ADX Cluster has `enableDoubleEncryption=false` | `PQC-R1` | **High (Creation-time immutable)** | Provision new double-encrypted ADX cluster (or migrate to Fabric Eventhouse with Workspace CMK), configure Continuous Export / Follower Database sync, and cut over. |
| ADX Cluster using pinned `keyVersion` or `publicNetworkAccess=Enabled` | `PQC-K3`, `PQC-T1` | **High** | Remove `keyVersion` from `--key-vault-properties` (auto-rotation), disable `publicNetworkAccess`, deploy Private Endpoints & Managed Private Endpoints. |
| Classic HDInsight cluster on legacy TLS 1.2 / unencrypted disks | `PQC-T1`, `PQC-T4`, `PQC-R1` | **Critical** — limited PQC path | Migrate workloads to **HDInsight on AKS** (or Fabric Spark / Databricks) with AKS Disk Encryption Set CMK, `spark.network.crypto.enabled=true`, and Azure Front Door PQC ingress. |
| KQL functions using `hash_md5()` / `hash_sha1()` on PII | `PQC-R2` | **Medium** | Refactor KQL update policies/functions to `hash_sha256()` (or SHA-512 in upstream Spark/stream processor). |

### 4.2 Blast Radius & Compensating Controls

1. **Enforcing Event Hubs `minimumTlsVersion=1.3` — Kafka & IoT Client Breakage:**
   - Java Kafka clients running on **JDK 8** (older builds without TLS 1.3 backport), Python `confluent-kafka` / `librdkafka` linked against **OpenSSL 1.1.0**, and older .NET Framework 4.6.x services **will immediately fail handshakes** once `--minimum-tls-version 1.3` is set! Always inventory client runtimes and test TLS 1.3 in Wave 0 Canary first.
   - Note that **Azure Data Explorer's native Event Hubs data connection** supports TLS 1.3 + Managed Identity when connecting to Event Hubs—verify the ADX cluster's Managed Identity holds `Azure Event Hubs Data Receiver` RBAC before disabling local auth!
2. **Disabling Event Hubs Local Auth (`disableLocalAuth=true`) for Kafka Clients:**
   - Kafka clients authenticating with `sasl.mechanism=PLAIN` + `$ConnectionString` password **break immediately** when `disableLocalAuth=true`. They must switch to `security.protocol=SASL_SSL`, `sasl.mechanism=OAUTHBEARER`, and an Entra ID OAuth callback handler (Azure Identity SDK).
3. **ADX & Event Hubs Creation-Time Immutability:**
   - Both ADX (`--enable-double-encryption true`) and Event Hubs (`requireInfrastructureEncryption=true`) **cannot** be retrofitted onto existing clusters/namespaces. For ADX, use **ADX Follower Databases** or **Continuous Export + LightIngest** to hydrate the new double-encrypted cluster with near-zero downtime.
4. **Azure Front Door Hybrid `X25519MLKEM768` & AKS Istio PQC Compensating Pattern:**
   - For external REST/KQL query APIs or HDInsight on AKS Trino/Spark gateways: front endpoints with **Azure Front Door Premium** (TLS 1.3 + `X25519MLKEM768`) over Private Link origins. Inside AKS clusters, deploy **Istio / Envoy** built with BoringSSL/OpenSSL 3.5+ hybrid `X25519MLKEM768` mTLS for East-West pod-to-pod `COMPLIANT` transit!

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Rollout Waves

| Wave | Scope | Target Window | Key Activities & Exit Gate |
| :--- | :--- | :--- | :--- |
| **Wave 0: Canary (Dev/Test)** | Dev Event Hubs Namespace (Premium), Dev ADX Cluster, Dev HDInsight on AKS pool | Q1 2027 (Weeks 1–3) | Enforce Event Hubs `minimumTlsVersion=1.3` + `disableLocalAuth=true` + Kafka `OAUTHBEARER`; deploy double-encrypted ADX with Managed HSM `RSA-HSM-4096`; verify ADX ↔ Event Hubs ingestion over Managed Private Endpoint. |
| **Wave 1: Tier 2 (Standard)** | Ephemeral telemetry hubs, dev/test Kusto clusters, non-prod Spark pools | Q1–Q2 2027 | Flip Event Hubs to `minimumTlsVersion=1.3` & Entra ID RBAC; upgrade all Kusto/Event Hubs/Kafka SDKs; enable Diagnostic Logs to WORM storage; ban new Classic HDInsight deployments via Azure Policy. |
| **Wave 2: Tier 1 (High)** | Operational clickstream/IoT hubs, enterprise observability Kusto clusters, AKS Spark ETL | Q2 2027 | Complete Kafka `OAUTHBEARER` migration; enforce `disableLocalAuth=true` & `TLS 1.3` on Event Hubs; bind Managed HSM CMK + Private Endpoints on ADX; enable Spark AES-256 RPC & disk encryption on AKS. |
| **Wave 3: Tier 0 (Critical)** | Financial CDC streams, security/fraud real-time Kusto clusters, PII/PHI Spark pipelines | Q2–Q4 2027 | Cut over to double-encrypted Event Hubs Dedicated/Premium & ADX clusters (or Fabric Eventhouse); enforce `publicNetworkAccess=Disabled`; deploy Azure Front Door hybrid `X25519MLKEM768` for external query gateways; decommission remaining Classic HDInsight clusters. |

### 5.2 Maintenance Windows & Rollback Procedure

- **Maintenance Windows:**
  - Event Hubs `minimumTlsVersion=1.3` & `disableLocalAuth=true`: **30-minute change window** after upgrading all producers/consumers and validating zero SAS usage.
  - ADX CMK binding (versionless Managed HSM key) & Managed Private Endpoint approval: **Zero downtime** (background re-wrap).
  - Double-encrypted ADX / Event Hubs greenfield cutover: **2–4 hour maintenance window** with dual-publish (Event Hubs) or Follower DB warm sync (ADX).
- **Rollback Steps:**
  1. *Event Hubs TLS 1.3 Client Drop:* Run `az eventhubs namespace update --minimum-tls-version 1.2` (< 60 sec rollback) while patching the broken legacy Kafka/AMQP producer, then re-enforce `1.3`.
  2. *Event Hubs Local Auth Breakage:* Temporarily toggle `--disable-local-auth false` for the specific missed producer while assigning its Entra ID Managed Identity RBAC role.
  3. *ADX / AKS Network Cutover Failure:* Keep legacy Classic HDInsight / source ADX cluster running in standby for 7 days post-cutover so DNS/connection strings can revert cleanly if ingestion lag spikes.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 1: Harden Azure Event Hubs (`minimumTlsVersion=1.3`, Entra-Only Auth, Double Encryption & Managed HSM CMK)

```bash
RG_NAME="rg-streaming-prod"
EH_NS="eh-tier0-prod-01"
LOCATION="eastus2"
HSM_NAME="mhsm-streaming-prod-01"
KEY_NAME="cmk-eventhubs-tier0-rsa4096"
UAMI_ID="/subscriptions/<sub-id>/resourceGroups/${RG_NAME}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-eh-prod"

# 1. Create Event Hubs Premium namespace with TLS 1.3, Zero Local Auth, Zero Public Access, and User-Assigned MI
az eventhubs namespace create \
  --resource-group "$RG_NAME" \
  --name "$EH_NS" \
  --location "$LOCATION" \
  --sku Premium \
  --capacity 2 \
  --minimum-tls-version 1.3 \
  --disable-local-auth true \
  --public-network-access Disabled \
  --mi-user-assigned "$UAMI_ID"

# 2. Enable Infrastructure Double Encryption + Managed HSM CMK (Versionless URI for auto-rotation)
# Note: requireInfrastructureEncryption is enabled at encryption initialization on Premium/Dedicated namespaces
az eventhubs namespace encryption add \
  --resource-group "$RG_NAME" \
  --namespace-name "$EH_NS" \
  --encryption-config key-name="$KEY_NAME" key-vault-uri="https://${HSM_NAME}.managedhsm.azure.net" user-assigned-identity="$UAMI_ID" \
  --infra-encryption true

# 3. For existing namespaces: Enforce TLS 1.3 & Disable Local Auth (SAS) immediately
az eventhubs namespace update \
  --resource-group "$RG_NAME" \
  --name "$EH_NS" \
  --minimum-tls-version 1.3 \
  --disable-local-auth true \
  --public-network-access Disabled
```

**Compliant Apache Kafka Client Config (`producer.properties` / `consumer.properties`) for Event Hubs TLS 1.3 + Entra ID OAuthBearer:**
```properties
bootstrap.servers=eh-tier0-prod-01.servicebus.windows.net:9093
security.protocol=SASL_SSL
ssl.protocol=TLSv1.3
ssl.enabled.protocols=TLSv1.3
ssl.endpoint.identification.algorithm=https
sasl.mechanism=OAUTHBEARER
sasl.jaas.config=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required;
sasl.login.callback.handler.class=com.azure.messaging.eventhubs.kafka.oauth.EntraOAuthCallbackHandler
```

### Task 2: Provision & Harden Azure Data Explorer (Kusto) (Double Encryption, Versionless CMK & Private Endpoints)

```bash
ADX_RG="rg-adx-prod"
ADX_NAME="adxtier0prod01"
LOCATION="eastus2"
KEY_NAME="cmk-adx-tier0-rsa4096"
UAMI_ID="/subscriptions/<sub-id>/resourceGroups/${ADX_RG}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-adx-prod"

# 1. Create Tier-0 ADX Cluster with IMMUTABLE Double Encryption + Disk Encryption + Zero Public Access
az kusto cluster create \
  --resource-group "$ADX_RG" \
  --cluster-name "$ADX_NAME" \
  --location "$LOCATION" \
  --sku name="Standard_L8as_v3" tier="Standard" capacity=2 \
  --enable-double-encryption true \
  --enable-disk-encryption true \
  --public-network-access Disabled \
  --restrict-outbound-network-access Enabled \
  --type UserAssigned \
  --user-assigned-identities "{\"${UAMI_ID}\":{}}"

# 2. Bind Managed HSM CMK (OMIT key-version to enable automatic key rotation!)
az kusto cluster update \
  --resource-group "$ADX_RG" \
  --cluster-name "$ADX_NAME" \
  --key-vault-properties \
    key-name="$KEY_NAME" \
    key-vault-uri="https://${HSM_NAME}.managedhsm.azure.net/" \
    user-identity="$UAMI_ID"

# 3. Create Managed Private Endpoint from ADX to Event Hubs (approve on Event Hubs namespace!)
EH_ID=$(az eventhubs namespace show --resource-group "$RG_NAME" --name "$EH_NS" --query id -o tsv)
az kusto managed-private-endpoint create \
  --resource-group "$ADX_RG" \
  --cluster-name "$ADX_NAME" \
  --managed-private-endpoint-name "mpe-adx-to-eh" \
  --private-link-resource-id "$EH_ID" \
  --group-id "namespace"
```

### Task 3: Harden HDInsight on AKS / AKS Spark (East-West AES-256 RPC, TLS 1.3 & Disk CMK)

Apply these mandatory Spark configuration defaults across all HDInsight on AKS Spark pools and AKS Spark Operator manifests:

```yaml
# SparkApplication / HDInsight on AKS Spark Configuration (PQC-T4, PQC-R1, PQC-I1)
sparkConf:
  # Encrypt all East-West Spark RPC & Block Transfer traffic with AES-256
  "spark.authenticate": "true"
  "spark.network.crypto.enabled": "true"
  "spark.network.crypto.keyLength": "256"
  "spark.network.crypto.cipher": "AES/CTR/NoPadding"
  # Encrypt local shuffle spill & temp files on AKS ephemeral disks with AES-256
  "spark.io.encryption.enabled": "true"
  "spark.io.encryption.keySizeBits": "256"
  # Enforce TLS 1.3 for Spark UI / History Server / Driver HTTPS
  "spark.ssl.enabled": "true"
  "spark.ssl.protocol": "TLSv1.3"
  # Enforce ADLS Gen2 OAuth (Entra Workload Identity — zero Shared Keys!)
  "spark.hadoop.fs.azure.account.auth.type.stadlsprodcore01.dfs.core.windows.net": "OAuth"
  "spark.hadoop.fs.azure.account.oauth.provider.type.stadlsprodcore01.dfs.core.windows.net": "org.apache.hadoop.fs.azurebfs.oauth2.MsiTokenProvider"
```

*Ensure the underlying AKS node pools use an **Azure Disk Encryption Set** backed by Azure Managed HSM `RSA-HSM-4096` CMK (`--node-osdisk-diskencryptionset-id`), and front external Trino/Spark/Kusto APIs with **Azure Front Door Premium** enforcing TLS 1.3 + hybrid `X25519MLKEM768`.*

### Task 4: Verification & Post-Change Compliance Tests

```bash
# Verification 1: Confirm Event Hubs enforces TLS 1.3 and REJECTS TLS 1.2!
openssl s_client -connect "${EH_NS}.servicebus.windows.net:9093" -tls1_3 -brief </dev/null
# Expected: Protocol version: TLSv1.3

openssl s_client -connect "${EH_NS}.servicebus.windows.net:9093" -tls1_2 </dev/null
# Expected: Handshake failure / alert protocol version (proves TLS 1.2 is BLOCKED!)

# Verification 2: Confirm Event Hubs Local Auth is disabled & CMK + Infra Encryption active
az eventhubs namespace show --resource-group "$RG_NAME" --name "$EH_NS" \
  --query "{MinTLS:minimumTlsVersion, DisableLocalAuth:disableLocalAuth, PublicAccess:publicNetworkAccess, InfraEnc:encryption.requireInfrastructureEncryption, KeySource:encryption.keySource}" -o table

# Verification 3: Confirm ADX Cluster Double Encryption, Versionless CMK, and Zero Public Access
az kusto cluster show --resource-group "$ADX_RG" --name "$ADX_NAME" \
  --query "{DoubleEnc:enableDoubleEncryption, DiskEnc:enableDiskEncryption, KeyVaultUri:keyVaultProperties.keyVaultUri, KeyVersion:keyVaultProperties.keyVersion, PublicAccess:publicNetworkAccess}" -o table
# Expected: DoubleEnc=true, KeyVersion=null/empty (auto-rotation), PublicAccess=Disabled

# Verification 4: Confirm TLS 1.3 negotiation to ADX query endpoint over Private Endpoint
openssl s_client -connect "${ADX_NAME}.${LOCATION}.kusto.windows.net:443" -tls1_3 -brief </dev/null

# Verification 5: Confirm AKS Spark pods have AES-256 crypto active
kubectl logs -n spark-prod <spark-driver-pod> | grep -E "spark.network.crypto.enabled|spark.io.encryption.enabled"
```

---

## 7. Database User & Application Team FAQ

**Q1: Does Azure Event Hubs really enforce TLS 1.3 today, unlike Azure Storage?**  
**Yes!** Azure Event Hubs natively supports `--minimum-tls-version 1.3` across AMQP, HTTPS, and Kafka (`:9093`), actively rejecting TLS 1.2 connections. Because it is natively available, leaving an Event Hubs namespace on `1.2` is `NON-COMPLIANT` under `PQC-T1`.

**Q2: Will enforcing TLS 1.3 on Event Hubs break our Apache Kafka producers or consumers?**  
Modern Kafka clients (`kafka-clients` 3.x/4.x on JDK 17/21+, `confluent-kafka` / `librdkafka` 2.x on OpenSSL 3.0+) support TLS 1.3 out of the box—just set `ssl.protocol=TLSv1.3` and `ssl.enabled.protocols=TLSv1.3`. Legacy JDK 8 or OpenSSL 1.1.0 clients **will break** and must be upgraded before Wave 1–3 cutover.

**Q3: Why do we have to stop using Event Hubs Connection Strings (`SharedAccessKey`) in our Kafka and .NET/Python apps?**  
Static SAS keys violate `PQC-I1` because they are long-lived shared credentials outside Entra ID's short-lived token lifecycle. Switching to **Managed Identity / Entra ID RBAC** (and `sasl.mechanism=OAUTHBEARER` for Kafka clients) removes secrets from app configs entirely and inherits Microsoft's QSP 2029 IdP signing roadmap.

**Q4: Can we enable Double Encryption on our existing Tier-0 Azure Data Explorer (Kusto) cluster in place?**  
**No.** `--enable-double-encryption true` is immutable and can only be set during cluster creation. Plan a Wave 3 side-by-side cutover to a new double-encrypted ADX cluster (or a **Microsoft Fabric Eventhouse** inside a CMK-enabled Fabric Workspace) using Follower Databases or Continuous Export for minimal downtime.

**Q5: Does enabling `spark.network.crypto.enabled=true` and `spark.io.encryption.enabled=true` slow down our AKS Spark jobs?**  
Modern Azure AKS VM SKUs (Intel/AMD with AES-NI hardware acceleration) encrypt AES-256-CTR/GCM shuffle and spill traffic at near line-rate—typical end-to-end Spark job overhead is **< 3–5%**, while eliminating plaintext East-West shuffle snooping across Kubernetes nodes.

**Q6: We still run Apache Spark and Hive on Classic Azure HDInsight. Can we just patch it for PQC?**  
Classic HDInsight runs older VM-based Hadoop/JDK stacks with limited TLS 1.3 and zero native OpenSSL 3.5+ / hybrid `ML-KEM` roadmap. While you can enable `--encryption-in-transit` and CMK disks as a temporary `TRANSITIONAL` bridge, **migrate all Tier-0/1 workloads to HDInsight on AKS, Microsoft Fabric Spark, or Databricks** ahead of 2028 deadlines.

**Q7: Our KQL queries use `hash_md5()` to anonymize customer emails in telemetry tables. Is that allowed?**  
**No.** `MD5` and `SHA-1` are `NON-COMPLIANT` under `PQC-R2` (both classically broken and non-compliant for sensitive hashing). Replace with `hash_sha256()` in KQL (salted with a rotated secret where pseudonymization is needed), or compute `SHA-512` upstream in Spark/stream ingestion before writing to ADX.

**Q8: How do external dashboards or partner APIs query Azure Data Explorer with hybrid PQC TLS today?**  
Keep the ADX cluster's `publicNetworkAccess=Disabled` and place an **Azure Front Door Premium** (or API Management + Front Door) configured with TLS 1.3 + hybrid **`X25519MLKEM768`** in front of the query API, connected to ADX via **Private Link**.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: Microsoft Fabric & Azure Synapse Analytics](fabric-synapse.md)
- [SOP: Azure Storage (Blob Storage & ADLS Gen2)](storage.md)
- [SOP: Azure Data Factory (ADF & SHIR)](data-factory.md)
- [SOP: Azure SQL (SQL Database, Managed Instance, SQL on Azure VMs)](azure-sql.md)
- [SOP: Databricks & Unity Catalog](../enterprise/databricks-uc.md)
- [SOP: SQL Server Integration Services (SSIS)](../enterprise/ssis.md)
