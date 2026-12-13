---
type: Runbook
title: "SOP: Post-Quantum Cryptography (PQC) Migration — GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)"
description: "Google Cloud Dataflow (Apache Beam batch & Streaming Engine), Dataproc (GCE Hadoop/Spark/Hive clusters, Dataproc Serverless for Spark, Dataproc Metastore), Cloud Pub/Sub (topics, subscriptions, push webhooks, BQ/GCS."
tags: [pqc, gcp, dataflow, dataproc, spark, hadoop, pubsub, kafka, streaming, sop, security, cryptography, compliance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-bf7816a22e1088419bd1ad79
    resource: repo://openwiki/pqc/standard.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# SOP: Post-Quantum Cryptography (PQC) Migration — GCP Analytics & Streaming (Dataflow, Dataproc, Pub/Sub, Managed Kafka)

> **SOP ID:** `SOP-DATA-PQC-GCP-009`  
> **Parent Standard:** [Enterprise PQC Standard for Data Platforms](../standard.md) (`STD-DATA-PQC-001`)  
> **Effective Date:** 2026-12-05  
> **Scope:** Google Cloud **Dataflow** (Apache Beam batch & Streaming Engine), **Dataproc** (GCE Hadoop/Spark/Hive clusters, Dataproc Serverless for Spark, Dataproc Metastore), **Cloud Pub/Sub** (topics, subscriptions, push webhooks, BQ/GCS subscriptions), and **Managed Service for Apache Kafka** (clusters, Managed Kafka Connect, Schema Registry).

---

## 1. Platform Cryptographic Architecture & Dec 2026 PQC Readiness Snapshot

Analytics and streaming platforms move high-velocity Tier-0/1 data continuously across worker VMs, shuffle storage, brokers, and external sinks—creating **both** external API/ingress HNDL exposure **and** massive **east-west inter-node traffic** (Spark shuffle, Hadoop RPC, HDFS block transfer, Kafka broker-to-client streams, Dataflow worker-to-Streaming Engine RPCs).

### Platform-by-Platform Cryptographic Posture (Dec 2026)

| Platform | Ingress / Control Plane TLS | East-West / Inter-Node Encryption | Storage / State CMEK | Dec 2026 PQC Readiness |
| :--- | :--- | :--- | :--- | :--- |
| **Cloud Pub/Sub** | `pubsub.googleapis.com` serves **TLS 1.3 + `X25519MLKEM768`** on GFE (GA 2026). | Google-managed ALTS (PQC hybrid fabric). Push webhooks depend on subscriber TLS! | Topic & Snapshot **AES-256 Cloud KMS CMEK** (`--topic-encryption-key`). | **COMPLIANT** (for Pull/BQ/GCS subs with upgraded SDKs + CMEK; Push endpoints must enforce TLS 1.3). |
| **Managed Service for Apache Kafka** | Control plane on GFE (`managedkafka.googleapis.com`, TLS 1.3 + `X25519MLKEM768`); Brokers exposed via **PSC** with mandatory TLS + IAM `OAUTHBEARER` or mTLS (CAS). | Managed broker replication inside Google's encrypted fabric; clients negotiate TLS 1.2/1.3 over PSC. | Broker persistent disks & tiered storage **AES-256 CMEK** (`--encryption-key`, immutable at creation!). | **TRANSITIONAL** (TLS 1.3 over PSC + IAM Auth + CMEK; awaiting GCP Domain 1 hybrid `ML-KEM` broker TLS in 2027). |
| **Cloud Dataflow** | Control plane & Streaming Engine/Shuffle APIs on GFE (**TLS 1.3 + `X25519MLKEM768`**). | Worker-to-Streaming Engine/Shuffle encrypted over GCP ALTS/TLS; worker-to-worker shuffle eliminated when using Streaming Engine / Dataflow Shuffle! | `--dataflow-kms-key` protects worker PDs, Streaming Engine state, Shuffle, & staging buckets (**AES-256 CMEK**). | **COMPLIANT / TRANSITIONAL** (depends on custom Flex Template worker OS/JDK/OpenSSL version and external sink TLS). |
| **Cloud Dataproc (GCE & Serverless Spark)** | Control plane on GFE (`dataproc.googleapis.com`, TLS 1.3 + `X25519MLKEM768`). | **WARNING:** GCE cluster Spark/Hadoop/HDFS inter-node RPC is **PLAINTEXT by default** unless explicitly enabled (`spark.network.crypto.enabled=true`, `hadoop.rpc.protection=privacy`, `dfs.encrypt.data.transfer=true`)! | GCE boot/HDFS PDs (`--gce-pd-kms-key`), Serverless Spark (`--kms-key`), staging/temp GCS buckets (**AES-256 CMEK**). | **TRANSITIONAL** once image 2.2/2.3 + inter-node AES-256 encryption + CMEK + `--no-address` are enforced; **NON-COMPLIANT** on default plaintext GCE clusters! |

### Shared Responsibility Matrix (Dec 2026)

| Cryptographic Layer | Google Cloud Responsibility | Data Platform Owner Responsibility |
| :--- | :--- | :--- |
| **Control Planes & GFE APIs** | Serves **TLS 1.3 + `X25519MLKEM768`** across `pubsub`, `dataflow`, `dataproc`, and `managedkafka.googleapis.com`. | Upgrade `gcloud`, Beam/Kafka/PubSub SDKs, and custom worker containers to **OpenSSL 3.5+ / BoringSSL / JDK 24+ / Go 1.24+**. |
| **Inter-Node & Broker Data Planes** | Encrypts Pub/Sub internals, Dataflow Streaming Engine/Shuffle, and Managed Kafka inter-broker replication. | **Explicitly enable Spark/Hadoop/HDFS inter-node AES-256 encryption** on Dataproc GCE clusters (or migrate to Dataproc Serverless); enforce `ssl.enabled.protocols=TLSv1.3` on Kafka clients; enforce TLS 1.3 on Pub/Sub Push endpoints. |
| **Worker OS, JDK & OpenSSL Runtimes** | Publishes modern Dataproc 2.2/2.3 (Debian 12) and Dataflow base images. | **Retire legacy Dataproc 2.0/2.1 (JDK 8/11, OpenSSL 1.1.1)** and old Beam Python/Java worker containers; rebuild Flex Templates on JDK 24+ / OpenSSL 3.5+. |
| **CMEK & Network Perimeter** | Operates FIPS 140-3 Cloud KMS (PQC GA in 2026) and VPC-SC / Private Google Access / PSC. | Enforce symmetric AES-256 **CMEK** on every Pub/Sub topic, Managed Kafka cluster, Dataflow pipeline, Dataproc cluster/batch, and staging GCS bucket; disable public IPs (`--disable-public-ips` / `--no-address`). |

### Google Cloud 2026–2029 PQC Roadmap Alignment

- **Current State (Dec 2026):** Public GFE APIs (`pubsub`, `dataflow`, `dataproc`, `managedkafka.googleapis.com`) negotiate **TLS 1.3 + `X25519MLKEM768`**. **Cloud KMS PQC is GA**, and symmetric AES-256 CMEK satisfies `PQC-K1` across all four services.
- **Domain 1 — SNDL Mitigation (Target: End of 2027):** Default hybrid PQC key exchange across Google Cloud SDKs, Kafka PSC broker endpoints, Dataflow/Dataproc managed connectors, and hybrid cloud interconnects.
- **Domain 2 — Integrity & Non-Repudiation (Target: End of 2028):** `ML-DSA` / hybrid signatures for IAM/OAUTHBEARER tokens, CAS mTLS certificates (Managed Kafka), Pub/Sub Push OIDC JWTs, and Binary Authorization container/JAR attestations.
- **Domain 3 — Foundations (2028–2029):** Hardware roots of trust and full crypto-agility across GCP compute/streaming fleets.

---

## 2. Platform Compliance Matrix (Compliant vs. Transitional vs. Non-Compliant)

| Control ID | Analytics & Streaming Control Area | COMPLIANT | TRANSITIONAL (Bridge) | NON-COMPLIANT |
| :--- | :--- | :--- | :--- | :--- |
| **PQC-T1** | **Client, Producer, Consumer & Webhook TLS** | Pub/Sub SDKs & Dataflow connectors negotiate **TLS 1.3 + `X25519MLKEM768`**; Managed Kafka clients & Pub/Sub Push endpoints enforce **TLS 1.3 + hybrid PQC** (as Domain 1 GA lands). | Managed Kafka clients (`ssl.enabled.protocols=TLSv1.3`) over PSC and Dataflow/Dataproc external JDBC/API sinks on **TLS 1.3** inside VPC-SC (tracked for 2027 hybrid PQC). | **TLS 1.2** Kafka/PubSub/JDBC connectors, plaintext HTTP Pub/Sub Push webhooks, or unencrypted Kafka/Spark external endpoints. |
| **PQC-T2** | **Certificate Validation** | Full chain & hostname verification (`ssl.endpoint.identification.algorithm=https` on Kafka; strict TLS on Pub/Sub Push & Beam connectors). | Same as Compliant (no transitional exception). | `ssl.endpoint.identification.algorithm=""` (disabled hostname check in Kafka), `TrustAll` SSLSocketFactory in Spark/Beam jobs, or self-signed unpinned certs. |
| **PQC-T3** | **Worker Runtimes, JDK, OpenSSL & SDKs** | Dataproc 2.2/2.3+ / Serverless Spark & Dataflow Flex Templates running **JDK 24+** / **OpenSSL 3.5+** / **Go 1.24+**; `kafka-clients` 3.9+/4.x, `librdkafka` 2.8+ (OpenSSL 3.5+), Apache Beam 2.62+. | Dataproc 2.2/2.3 & Beam workers on **JDK 21 LTS** / OpenSSL 3.0–3.4 enforcing TLS 1.3 with tracked upgrade to JDK 24+ / OpenSSL 3.5+. | Legacy Dataproc 2.0/2.1, **JDK 8/11** Spark/Beam pipelines, Python 3.8/3.9 workers on OpenSSL 1.1.1, or legacy Kafka clients (< 3.x). |
| **PQC-T4** | **East-West / Inter-Node Shuffle & RPC** | Dataflow Streaming Engine / Shuffle (GCP ALTS); Dataproc Serverless; Dataproc GCE clusters with **`spark.network.crypto.enabled=true` (256-bit) + `spark.io.encryption.enabled=true` + `hadoop.rpc.protection=privacy` + `dfs.encrypt.data.transfer=true` (AES-256)** + `--no-address`. | Dataproc GCE clusters with Spark/Hadoop AES-256 RPC encryption + Kerberos AES-256 over isolated private VPC with VPC-SC while migrating to Dataproc Serverless. | **Default unencrypted Dataproc GCE clusters** (plaintext Spark shuffle, plaintext Hadoop RPC/HDFS), Dataflow jobs with public worker IPs, or non-Streaming Engine plaintext shuffle on Tier-0. |
| **PQC-T5** | **Cross-Boundary Ingestion & Streaming** | Cross-cloud streaming over TLS 1.3 hybrid / Cloud Interconnect MACsec; Managed Kafka Connect bridging Pub/Sub/BigQuery/GCS over private GCP fabric. | External Kafka MirrorMaker 2 / Beam KafkaIO over TLS 1.3 + Cloud VPN/Interconnect. | Unencrypted Kafka MirrorMaker over public internet, TLS 1.2 external webhooks, or RSA-2048 PGP drops ingested by Dataflow/Spark. |
| **PQC-R1** | **Broker, Worker Disk & Spill Encryption** | **AES-256** across Pub/Sub message storage, Managed Kafka disks, Dataflow worker PDs/Streaming Engine/Shuffle, and Dataproc boot/HDFS/local-SSD spill (`spark.io.encryption.enabled=true`). | None (AES-256 is required on all disks and spill storage). | Unencrypted Spark local-SSD spill (`spark.io.encryption.enabled=false` on Tier-0), AES-128 HDFS transfer/shuffle ciphers (`keyLength=128`). |
| **PQC-R2** | **Hashing, Kerberos Enctypes & Integrity** | SHA-256/384/512 payload digests; Dataproc Kerberos restricted to **`aes256-cts-hmac-sha1-96` / `aes256-cts-hmac-sha384-192`** (no RC4/DES/AES-128). | SHA-256 where engine defaults constrain digest width. | `rc4-hmac`, `des3`, or `aes128-cts` Kerberos enctypes in Dataproc; `MD5`/`SHA1` in Spark/Beam PII hashing UDFs. |
| **PQC-R3** | **Snapshots, Checkpoints & Dead-Letter Queues** | Pub/Sub Snapshots & Dead-Letter Topics (DLTs), Dataflow Streaming snapshots/drain state, and Spark Structured Streaming checkpoints stored with **AES-256 CMEK** in CMEK GCS buckets. | GMEK checkpoints on Tier-2 dev/test pipelines. | Tier-0 streaming checkpoints, Kafka Connect offsets, or Pub/Sub DLTs writing to non-CMEK or publicly accessible buckets. |
| **PQC-R4** | **Message / Payload-Level Envelope Encryption** | Tier-0 highly sensitive events (e.g., PAN/PHI over shared Kafka/Pub/Sub topics) wrapped by producer with **AES-256-GCM AEAD** (Tink + Cloud KMS / `ML-KEM` KEK) prior to publish. | Standard topic/cluster CMEK + TLS 1.3 for Tier-1/2 event streams. | Multi-tenant Kafka/Pub/Sub topics carrying plaintext Tier-0 secrets readable by broad subscriber groups. |
| **PQC-K1** | **CMEK Enforcement Across All 4 Services** | Symmetric AES-256 **Cloud KMS CMEK** enforced on Pub/Sub (`--topic-encryption-key`), Managed Kafka (`--encryption-key`), Dataflow (`--dataflow-kms-key`), Dataproc (`--gce-pd-kms-key` / `--kms-key`), Dataproc Metastore, and all temp/staging GCS buckets. | GMEK permitted only on Tier-2 non-sensitive dev/ephemeral workloads. | Any Tier-0/1 Pub/Sub topic, Managed Kafka cluster, Dataflow job, Dataproc cluster, or staging GCS bucket lacking CMEK. |
| **PQC-K2** | **KMS / HSM Hardware Readiness** | Cloud KMS FIPS 140-3 HSM keys (`protection-level=hsm`) for Tier-0 streaming/analytics; Org Policy `constraints/gcp.restrictNonCmekServices` enforced for `pubsub`, `dataflow`, `dataproc`, and `managedkafka`. | Cloud KMS `SOFTWARE` keys for Tier-1/2 pipelines. | Unmanaged JKS/PKCS12 keystores checked into Git or stored unencrypted on Dataproc master nodes. |
| **PQC-K3** | **Automated Key & Cert Rotation** | Automated Cloud KMS KEK rotation ($\le$ 90d Tier-0, $\le$ 365d Tier-1/2); automated short-lived CAS mTLS cert rotation ($\le$ 90d) for Managed Kafka mTLS clients; ephemeral Dataproc clusters recycled $\le$ 30d. | Annual KMS rotation + documented Kafka mTLS cert renewal pipeline. | Long-lived Dataproc clusters never recycled (> 180d), static unrotated Kafka JKS keystores, or unrotated KMS keys. |
| **PQC-K4** | **Key Isolation** | Dedicated regional KMS keys per environment (Prod/Non-Prod) and service tier (note: Managed Kafka & Dataproc require same-region KMS keys). | Regional shared tier keyring within Prod. | Sharing KMS keys or Kafka mTLS CAs between Prod and Dev/QA. |
| **PQC-I1** | **Pipeline, Broker & Subscriber Auth** | Short-lived **IAM / Workload Identity** (`OAUTHBEARER` on Managed Kafka; ADC/WIF on Pub/Sub, Dataflow, Dataproc; OIDC JWT verification on Pub/Sub Push); zero static SA JSON keys. | Short-lived CAS mTLS certificates ($\le$ 90d) for external Kafka clients unable to use `OAUTHBEARER`. | Static SA JSON RSA-2048 keys mounted in Spark/Beam jobs, unauthenticated Pub/Sub Push endpoints, or legacy SASL/PLAIN static Kafka passwords. |
| **PQC-I2** | **PKI & CAS Integration** | **Cloud Certificate Authority Service (CAS)** automated PKI for Managed Kafka mTLS & Dataproc internal TLS (on GCP Domain 2 `ML-DSA` track). | Automated ECDSA P-384 CAS pools with $\le$ 90d leaf certs. | Self-signed static 5-year Java JKS truststores/keystores manually copied onto Dataproc/Kafka nodes. |
| **PQC-I3** | **Container, Flex Template & Spark JAR Signing** | Dataflow Flex Template containers, Dataproc custom images, and Spark JARs signed via Cloud Build + **Binary Authorization** (moving to `ML-DSA`). | Signed via ECDSA P-384 / Sigstore in CI/CD; Artifact Registry vulnerability scanning enabled. | Unsigned Spark JARs pulled from public Maven/GCS or unverified custom Dataflow worker images. |
| **PQC-I4** | **Audit Logs & Non-Repudiation** | Admin + Data Access Audit Logs for Pub/Sub, Managed Kafka, Dataflow, and Dataproc routed to **Bucket-Lock WORM** GCS sink with CMEK. | Audit logs routed to retention-locked GCS sink. | Data Access logging disabled on Tier-0 streaming/analytics projects. |
| **PQC-A1** | **Zero Hard-Coded Crypto** | All Spark/Hadoop TLS/crypto properties, Kafka client configs, and KMS paths externalized via Dataproc Cluster Properties, Terraform, and Org Policies. | Partially externalized; quarterly CBOM audit across all 4 services. | Hard-coded `TLSv1.2`, `AES-128`, or static keystores inside Spark/Beam application source code. |
| **PQC-A2** | **Buffer, Frame & Message Sizing** | Kafka/PubSub headers, schema registries, and metadata stores sized for PQC tokens/certificates ($\ge$ 16 KB for JWT/mTLS metadata fields). | Audited Schema Registry & reverse proxies ahead of Domain 2 `ML-DSA` JWT/mTLS certs. | Hard 4 KB token/header limits in API gateways or Avro/Protobuf metadata schemas storing certificates/signatures. |
| **PQC-A3** | **Serverless & Engine Modernization** | Standardizing on **Dataproc Serverless / Dataproc 2.3+**, **Dataflow Streaming Engine**, **Managed Kafka**, and **Pub/Sub** (eliminating self-managed VM/Hadoop crypto debt). | Active migration roadmap retiring Dataproc 2.0/2.1 and self-managed Kafka on GCE VMs. | Provisioning net-new legacy Dataproc 2.0/2.1 clusters or self-managed unencrypted Kafka/Hadoop on GCE. |

---

## 3. Phase 1: Discovery (How to Identify)

Run these commands across every GCP project and region to audit **all four services** and construct the Analytics & Streaming CBOM.

### 3.1 Cloud Pub/Sub Discovery (`PQC-K1`, `PQC-T1`, `PQC-I1`)

```bash
# 1. List all Pub/Sub topics and flag any missing CMEK (kmsKeyName empty)
gcloud pubsub topics list \
  --project=PROJECT_ID \
  --format="table(name.basename(),kmsKeyName,messageStoragePolicy.allowedPersistenceRegions)"

# 2. Audit all Push subscriptions — flag HTTP endpoints, missing OIDC auth, or external domains
gcloud pubsub subscriptions list \
  --project=PROJECT_ID \
  --filter="pushConfig.pushEndpoint:*" \
  --format="table(name.basename(),topic.basename(),pushConfig.pushEndpoint,pushConfig.oidcToken.serviceAccountEmail)"

# 3. Check Dead-Letter Topics and BigQuery/Cloud Storage subscriptions
gcloud pubsub subscriptions list \
  --project=PROJECT_ID \
  --format="table(name.basename(),deadLetterPolicy.deadLetterTopic.basename(),bigqueryConfig.table,cloudStorageConfig.bucket)"
```

### 3.2 Managed Service for Apache Kafka Discovery (`PQC-K1`, `PQC-T4`, `PQC-I1`)

```bash
# 1. List all Managed Kafka clusters across all regions (verify encryptionKey & PSC subnets)
gcloud managed-kafka clusters list \
  --project=PROJECT_ID \
  --location=- \
  --format="table(name.basename(),location,state,gcpConfig.kmsKey,gcpConfig.accessConfig.networkConfigs[0].subnet,tlsConfig.trustConfig)"

# 2. Inspect Managed Kafka Connect clusters (check connectors bridging Pub/Sub, BQ, GCS)
gcloud managed-kafka connect-clusters list \
  --project=PROJECT_ID \
  --location=- \
  --format="table(name.basename(),location,state,gcpConfig.accessConfig.networkConfigs[0].primarySubnet)"

# 3. Probe Managed Kafka broker TLS negotiation from an authorized VPC VM (OpenSSL 3.5+)
openssl s_client -connect BOOTSTRAP_HOST:9092 -tls1_3 -brief </dev/null 2>&1 | \
  grep -E "Protocol|Cipher|Peer Temp Key|Verify"
```

### 3.3 Cloud Dataflow Discovery (`PQC-K1`, `PQC-T3`, `PQC-T4`)

```bash
# 1. List active Dataflow jobs across all regions
gcloud dataflow jobs list \
  --project=PROJECT_ID \
  --status=active \
  --format="table(id,name,location,type,currentState,creationTime)"

# 2. Inspect CMEK, public IP posture, Streaming Engine, and SDK/container image for each active job
for job_info in $(gcloud dataflow jobs list --project=PROJECT_ID --status=active --format="csv[no-heading](id,location)"); do
  JOB_ID="${job_info%,*}"
  REGION="${job_info#*,}"
  echo "=== Dataflow Job: $JOB_ID ($REGION) ==="
  gcloud dataflow jobs describe "$JOB_ID" \
    --project=PROJECT_ID \
    --region="$REGION" \
    --full \
    --format="yaml(environment.serviceKmsKeyName,environment.workerPools[0].ipConfiguration,environment.workerPools[0].sdkHarnessContainerImages,environment.experiments)"
done
```

### 3.4 Cloud Dataproc (GCE Clusters, Serverless Spark & Metastore) Discovery (`PQC-T4`, `PQC-K1`, `PQC-T3`)

```bash
# 1. List all Dataproc GCE clusters — inspect imageVersion, CMEK, internal IP only, and crypto properties
gcloud dataproc clusters list \
  --project=PROJECT_ID \
  --region=us-central1 \
  --format="table(
    clusterName,
    config.softwareConfig.imageVersion:label=IMAGE,
    config.encryptionConfig.gcePdKmsKeyName:label=PD_CMEK,
    config.gceClusterConfig.internalIpOnly:label=PRIVATE_IP,
    config.securityConfig.kerberosConfig.enableKerberos:label=KERBEROS,
    status.state
  )"

# 2. Audit inter-node Spark/Hadoop/HDFS encryption properties on each cluster!
for cluster in $(gcloud dataproc clusters list --project=PROJECT_ID --region=us-central1 --format="value(clusterName)"); do
  echo "=== Dataproc Cluster: $cluster ==="
  gcloud dataproc clusters describe "$cluster" \
    --project=PROJECT_ID \
    --region=us-central1 \
    --format="yaml(config.softwareConfig.properties,config.configBucket,config.tempBucket)"
done

# 3. Inspect recent Dataproc Serverless for Spark batches (check runtimeVersion & kmsKey)
gcloud dataproc batches list \
  --project=PROJECT_ID \
  --region=us-central1 \
  --limit=25 \
  --format="table(name.basename(),runtimeConfig.version,environmentConfig.executionConfig.kmsKey,environmentConfig.executionConfig.subnetworkUri,state)"

# 4. Inspect Dataproc Metastore (Hive Metastore) CMEK and network config
gcloud metastore services list \
  --project=PROJECT_ID \
  --location=us-central1 \
  --format="table(name.basename(),hiveMetastoreConfig.version,encryptionConfig.kmsKey,networkConfig,state)"
```

### 3.5 Analytics & Streaming CBOM Checklist

- [ ] Every Pub/Sub topic, Push webhook, Dead-Letter Topic, and Snapshot mapped to CMEK & TLS 1.3 status.
- [ ] Every Managed Kafka cluster audited for `--encryption-key`, PSC subnet, IAM vs. CAS mTLS auth, and client `ssl.enabled.protocols`.
- [ ] Every active Dataflow job & Flex Template audited for `--dataflow-kms-key`, `WORKER_IP_PRIVATE`, Streaming Engine/Shuffle, and worker container JDK/OpenSSL version.
- [ ] Every Dataproc GCE cluster audited for **image version (< 2.2 = NON-COMPLIANT)**, `--gce-pd-kms-key`, `--no-address`, and **inter-node Spark/Hadoop/HDFS AES-256 encryption properties**.

---

## 4. Phase 2: Analysis (How to Remediate & Gap Assessment)

### 4.1 Finding-to-Remediation Mapping

| Discovered Finding | Failed Control(s) | Target State | Remediation Pattern |
| :--- | :--- | :--- | :--- |
| **Dataproc GCE cluster** runs default plaintext Spark shuffle / Hadoop RPC / HDFS | `PQC-T4`, `PQC-R1` | `TRANSITIONAL` → `COMPLIANT` | Recreate on **Dataproc 2.2/2.3** (Debian 12) with Spark/Hadoop/HDFS AES-256 encryption properties + `--gce-pd-kms-key` + `--no-address`, **or migrate jobs to Dataproc Serverless for Spark** (eliminating self-managed cluster crypto!). |
| **Dataproc cluster** runs legacy image 2.0/2.1 (JDK 8/11, OpenSSL 1.1.1) | `PQC-T3`, `PQC-A3` | `COMPLIANT` | Upgrade Spark/Hive workloads to **Dataproc 2.3** / **Dataproc Serverless** with JDK 21/24+ and OpenSSL 3.5+. |
| **Managed Kafka cluster** created without `--encryption-key` (CMEK) | `PQC-K1` | `COMPLIANT` | **Recreate** cluster with `--encryption-key` (immutable after creation!) and migrate topics/consumers via MirrorMaker 2 / dual-produce cutover. |
| **Managed Kafka clients** allow TLS 1.2 or disable hostname verification | `PQC-T1`, `PQC-T2`, `PQC-T3` | `TRANSITIONAL` → `COMPLIANT` | Set `security.protocol=SASL_SSL`, `ssl.enabled.protocols=TLSv1.3`, `ssl.endpoint.identification.algorithm=https`, and upgrade to JDK 24+ / `librdkafka` on OpenSSL 3.5+. |
| **Dataflow job** lacks `--dataflow-kms-key`, uses public worker IPs, or old worker container | `PQC-K1`, `PQC-T3`, `PQC-T4` | `COMPLIANT` | Rebuild Flex Template on JDK 24+ / Python 3.12+ (OpenSSL 3.5+); relaunch with `--dataflow-kms-key`, `--disable-public-ips`, and `--enable-streaming-engine`. |
| **Pub/Sub topic** lacks CMEK or Push subscription targets TLS 1.2 / unauthenticated webhook | `PQC-K1`, `PQC-T1`, `PQC-I1` | `COMPLIANT` | Attach CMEK via `gcloud pubsub topics update --topic-encryption-key` (in-place!); upgrade Push target LB to TLS 1.3 + `X25519MLKEM768` + enforce OIDC JWT auth. |

### 4.2 Blast Radius & Critical Platform Caveats

1. **Managed Service for Apache Kafka CMEK Is Immutable:** Just like Memorystore, you **cannot** add or change `--encryption-key` on an existing Managed Kafka cluster. Remediating a non-CMEK Kafka cluster requires creating a new CMEK cluster and migrating producers/consumers via MirrorMaker 2 or dual-publishing.
2. **Dataproc Inter-Node Spark/Hadoop Encryption Performance & Key Length:** Enabling `spark.network.crypto.enabled=true` defaults in older Spark versions to **128-bit AES** unless you explicitly set **`spark:spark.network.crypto.keyLength=256`** and **`spark:spark.io.encryption.keySizeBits=256`**! Similarly, HDFS `dfs.encrypt.data.transfer` requires `dfs.encrypt.data.transfer.cipher.key.bitlength=256`. Expect ~5–12% CPU overhead on heavy shuffle jobs (mitigated by modern GCE C3/N2/C4 Intel/AMD AES-NI instances).
3. **Dataflow Streaming Jobs Cannot Change CMEK In-Place:** While `gcloud pubsub topics update --topic-encryption-key` works in place for Pub/Sub, a running **Dataflow Streaming** job cannot retroactively switch `--dataflow-kms-key` via `--update`. You must **drain** (or snapshot + relaunch) the streaming pipeline with the new CMEK key and updated private-IP/worker-image configuration.
4. **Dataproc Staging & Temp Buckets Are Often Forgotten:** Even when `--gce-pd-kms-key` is configured, Dataproc stores job JARs, Spark event logs, and BigQuery connector temp files in `--bucket` and `--temp-bucket`. Both GCS buckets **must** also have Cloud KMS CMEK enabled!
5. **Pub/Sub Push Subscription Blind Spot:** Pub/Sub-to-GFE ingress is already hybrid PQC (`X25519MLKEM768`), but **Push subscriptions** make outbound HTTPS calls to *your* Cloud Run / GKE / on-prem webhook URL. If your Cloud Load Balancer or external webhook still serves TLS 1.2, Push traffic is vulnerable to HNDL.

### 4.3 Approved Compensating Controls (Transitional Bridge)

- **Managed Kafka PSC Data Plane (Pending GCP Domain 1 Hybrid PQC Broker GA in 2027):** Enforce **TLS 1.3 strictly** on all Kafka producers/consumers + **Private Service Connect (PSC)** + **VPC-SC** + **IAM `OAUTHBEARER`** + **CMEK**.
- **Long-Running Dataproc GCE Clusters (Pending Migration to Serverless Spark):** Enforce `--no-address` (internal IP only), VPC-SC, Spark/Hadoop/HDFS AES-256 inter-node encryption, and 30-day ephemeral cluster rebuilds.

---

## 5. Phase 3: Planning (What to Fix & Rollout Blueprint)

### 5.1 Sequenced Wave Plan

| Wave | Scope | Mosca Tier | Target Window | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 (Canary)** | Dev/QA Pub/Sub, Dataflow Flex Templates, Dataproc 2.3/Serverless, Dev Managed Kafka | Tier 2 | Q1 2027 (Weeks 1–3) | Validate Spark/Hadoop AES-256 inter-node crypto CPU impact; verify Kafka `TLSv1.3` + `OAUTHBEARER`; validate Dataflow private-IP Flex Templates on JDK 24+ / OpenSSL 3.5+. |
| **Wave 1 (Pub/Sub & Non-Prod Streaming)** | All Pub/Sub topics/Push subs + Tier-2 batch analytics | Tier 2 | Q1 2027 (Weeks 4–6) | Apply in-place Pub/Sub CMEK across all topics; harden Push webhook LBs to TLS 1.3 + `X25519MLKEM768` + OIDC; retire Dataproc 2.0/2.1 clusters. |
| **Wave 2 (High-Value ETL & Streaming)** | Operational Dataflow pipelines, Dataproc Spark/Hive clusters, Tier-1 Kafka clusters | Tier 1 | Q1–Q2 2027 | Rebuild Dataflow pipelines with CMEK + `--disable-public-ips` + Streaming Engine; cut over Dataproc clusters to 2.3/Serverless with AES-256 inter-node crypto; migrate non-CMEK Kafka clusters. |
| **Wave 3 (Crown Jewels & Org Policies)** | Tier-0 real-time payment/PII/PHI buses, regulated Spark/Beam pipelines | Tier 0 | Q1–Q3 2027 | Enforce HSM CMEK (90-day rotation), VPC-SC across all 4 services, producer-side Tink AES-256-GCM AEAD on Tier-0 multi-tenant topics, and Org Policy `restrictNonCmekServices`. |

### 5.2 Downtime & Cutover Strategy

- **Pub/Sub Topic CMEK Update:** **Zero downtime** (`gcloud pubsub topics update --topic-encryption-key` applies immediately to all new messages while existing backlog drains cleanly).
- **Dataflow Batch & Streaming:**
  - *Batch:* **Zero downtime** (apply `--dataflow-kms-key`, `--disable-public-ips`, and new Flex Template image on next scheduled run).
  - *Streaming:* Use **parallel cutover** (start new CMEK streaming job on a fresh Pub/Sub subscription seeked to a timestamp, or drain legacy job cleanly while Pub/Sub buffers unread messages—zero message loss).
- **Dataproc Clusters:** **Zero downtime** for ephemeral job-scoped clusters (update Terraform/Airflow DAG creation templates); for long-lived interactive clusters, provision parallel Dataproc 2.3 cluster pointed at the same CMEK Dataproc Metastore and switch notebooks/jobs.
- **Managed Service for Apache Kafka (CMEK Recreation):** Use **MirrorMaker 2** (via Managed Kafka Connect) to replicate topics from legacy cluster → new CMEK cluster, verify consumer offset translation, cut over consumers and producers during a brief drain window, and retain legacy cluster 72 hours.

### 5.3 Rollback Procedure

1. **Pub/Sub:** Revert Push endpoint LB TLS policy or rollback subscriber container image; never destroy prior KMS key version for 30 days.
2. **Dataflow:** Retain previous Flex Template image digest in Artifact Registry; if a new JDK 24 / OpenSSL 3.5 worker fails against a legacy external sink, cancel new job and resume from Pub/Sub snapshot on previous vetted template (never re-enable public IPs or drop CMEK).
3. **Dataproc:** Keep prior Airflow/Composer DAG cluster template tagged in Git; if a legacy third-party Hive SerDe breaks on Dataproc 2.3, run only that isolated job on a pinned Dataproc 2.2 cluster with AES-256 inter-node encryption enabled while fixing the JAR.
4. **Managed Kafka:** Keep legacy cluster live in read-only standby for 72 hours post-MirrorMaker cutover so producers/consumers can repoint bootstrap URLs within minutes if offset anomalies appear.

---

## 6. Phase 4: Implementation & Verification (Tasks Required to Fix)

### Task 4.1: Provision Regional HSM KMS Key & Bind All 4 Service Agents (`PQC-K1`, `PQC-K2`)

```bash
# 1. Create regional HSM-backed symmetric AES-256 KMS key (Dataproc/Dataflow/Kafka require regional key)
gcloud kms keyrings create analytics-pqc-keyring \
  --project=KMS_PROJECT_ID \
  --location=us-central1

gcloud kms keys create analytics-tier0-cmek \
  --project=KMS_PROJECT_ID \
  --location=us-central1 \
  --keyring=analytics-pqc-keyring \
  --purpose=encryption \
  --protection-level=hsm \
  --default-algorithm=google-symmetric-encryption \
  --rotation-period=90d \
  --next-rotation-time="2027-03-05T00:00:00Z"

# 2. Bind Cloud KMS Encrypter/Decrypter to all required Google-managed Service Agents
PROJECT_NUMBER=$(gcloud projects describe DATA_PROJECT_ID --format="value(projectNumber)")

for sa in \
  "service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com" \
  "service-${PROJECT_NUMBER}@gcp-sa-managedkafka.iam.gserviceaccount.com" \
  "service-${PROJECT_NUMBER}@dataflow-service-producer-prod.iam.gserviceaccount.com" \
  "service-${PROJECT_NUMBER}@compute-system.iam.gserviceaccount.com" \
  "service-${PROJECT_NUMBER}@dataproc-accounts.iam.gserviceaccount.com" \
  "service-${PROJECT_NUMBER}@gcp-sa-metastore.iam.gserviceaccount.com"; do
  gcloud kms keys add-iam-policy-binding analytics-tier0-cmek \
    --project=KMS_PROJECT_ID \
    --location=us-central1 \
    --keyring=analytics-pqc-keyring \
    --member="serviceAccount:${sa}" \
    --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
done
```

### Task 4.2: Harden Cloud Pub/Sub (CMEK + TLS 1.3 OIDC Push) (`PQC-K1`, `PQC-T1`, `PQC-I1`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us-central1/keyRings/analytics-pqc-keyring/cryptoKeys/analytics-tier0-cmek"

# 1. Create a CMEK-protected Tier-0 Pub/Sub topic (and Dead-Letter Topic)
gcloud pubsub topics create tier0-payments-events \
  --project=DATA_PROJECT_ID \
  --topic-encryption-key="$KMS_KEY" \
  --message-storage-policy-allowed-regions=us-central1

# 2. Upgrade an EXISTING Pub/Sub topic to CMEK in place (zero downtime!)
gcloud pubsub topics update existing-tier0-topic \
  --project=DATA_PROJECT_ID \
  --topic-encryption-key="$KMS_KEY"

# 3. Create authenticated HTTPS Push subscription (target LB must enforce TLS 1.3 + X25519MLKEM768)
gcloud pubsub subscriptions create tier0-payments-push-sub \
  --project=DATA_PROJECT_ID \
  --topic=tier0-payments-events \
  --push-endpoint="https://webhook.internal.example.com/v1/events" \
  --push-auth-service-account="pubsub-push-invoker@DATA_PROJECT_ID.iam.gserviceaccount.com" \
  --push-auth-token-audience="https://webhook.internal.example.com"
```

### Task 4.3: Provision Compliant Managed Service for Apache Kafka Cluster & Harden Clients (`PQC-K1`, `PQC-T1`, `PQC-T2`, `PQC-I1`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us-central1/keyRings/analytics-pqc-keyring/cryptoKeys/analytics-tier0-cmek"

# Provision Managed Kafka cluster with PSC subnet and immutable CMEK key
gcloud managed-kafka clusters create prod-tier0-kafka \
  --project=DATA_PROJECT_ID \
  --location=us-central1 \
  --cpu=6 \
  --memory=24GiB \
  --subnets="projects/DATA_PROJECT_ID/regions/us-central1/subnetworks/prod-kafka-psc-subnet" \
  --encryption-key="$KMS_KEY" \
  --auto-rebalance
```

**Hardened Java Kafka Producer/Consumer Properties (JDK 24+ with `OAUTHBEARER` IAM Auth & Strict TLS 1.3):**

```properties
# Enforce TLS 1.3 strictly with IAM OAUTHBEARER (zero static passwords / zero TLS 1.2)
security.protocol=SASL_SSL
sasl.mechanism=OAUTHBEARER
sasl.login.callback.handler.class=com.google.cloud.hosted.kafka.auth.GcpLoginCallbackHandler
sasl.jaas.config=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required;
ssl.protocol=TLSv1.3
ssl.enabled.protocols=TLSv1.3
ssl.endpoint.identification.algorithm=https
```

### Task 4.4: Harden Cloud Dataflow Pipelines (CMEK + Private IPs + Streaming Engine) (`PQC-K1`, `PQC-T3`, `PQC-T4`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us-central1/keyRings/analytics-pqc-keyring/cryptoKeys/analytics-tier0-cmek"

# Launch a Dataflow Flex Template with CMEK, private worker IPs, Streaming Engine, and CMEK staging bucket
gcloud dataflow flex-template run prod-tier0-stream-ingest \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --template-file-gcs-location="gs://prod-tier0-templates-cmek/templates/kafka-to-bq.json" \
  --dataflow-kms-key="$KMS_KEY" \
  --disable-public-ips \
  --subnetwork="https://www.googleapis.com/compute/v1/projects/DATA_PROJECT_ID/regions/us-central1/subnetworks/prod-dataflow-subnet" \
  --service-account-email="dataflow-worker@DATA_PROJECT_ID.iam.gserviceaccount.com" \
  --staging-location="gs://prod-tier0-staging-cmek/staging" \
  --temp-location="gs://prod-tier0-staging-cmek/temp" \
  --enable-streaming-engine \
  --additional-experiments="enable_kms_encryption,use_runner_v2"
```

### Task 4.5: Harden Cloud Dataproc (Inter-Node Spark/Hadoop AES-256 Encryption, Image 2.3 & Serverless Spark) (`PQC-T4`, `PQC-R1`, `PQC-K1`)

```bash
KMS_KEY="projects/KMS_PROJECT_ID/locations/us-central1/keyRings/analytics-pqc-keyring/cryptoKeys/analytics-tier0-cmek"

# Option A (Preferred): Dataproc Serverless for Spark (modern Debian 12 runtime + CMEK + Private Subnet)
gcloud dataproc batches submit spark \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --version=2.3 \
  --subnet="projects/DATA_PROJECT_ID/regions/us-central1/subnetworks/prod-dataproc-subnet" \
  --kms-key="$KMS_KEY" \
  --service-account="dataproc-spark-sa@DATA_PROJECT_ID.iam.gserviceaccount.com" \
  --class="com.enterprise.etl.Tier0LedgerJob" \
  --jars="gs://prod-tier0-artifacts-cmek/jars/ledger-job-2.4.jar" \
  --properties="spark.io.encryption.enabled=true,spark.io.encryption.keySizeBits=256,spark.network.crypto.enabled=true,spark.network.crypto.keyLength=256"

# Option B: Dataproc GCE Cluster (Image 2.3 Debian 12 + CMEK + Internal IP Only + FULL Inter-Node AES-256 Crypto)
gcloud dataproc clusters create prod-tier0-spark-cluster \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --image-version=2.3-debian12 \
  --subnet="projects/DATA_PROJECT_ID/regions/us-central1/subnetworks/prod-dataproc-subnet" \
  --no-address \
  --service-account="dataproc-spark-sa@DATA_PROJECT_ID.iam.gserviceaccount.com" \
  --bucket="prod-tier0-dataproc-staging-cmek" \
  --temp-bucket="prod-tier0-dataproc-temp-cmek" \
  --gce-pd-kms-key="$KMS_KEY" \
  --properties="\
spark:spark.authenticate=true,\
spark:spark.network.crypto.enabled=true,\
spark:spark.network.crypto.keyLength=256,\
spark:spark.io.encryption.enabled=true,\
spark:spark.io.encryption.keySizeBits=256,\
yarn:spark.authenticate=true,\
core:hadoop.rpc.protection=privacy,\
hdfs:dfs.encrypt.data.transfer=true,\
hdfs:dfs.encrypt.data.transfer.cipher.suites=AES/CTR/NoPadding,\
hdfs:dfs.encrypt.data.transfer.cipher.key.bitlength=256"
```

### Task 4.6: Enforce CMEK Org Policy Across All 4 Services & Verify (`COMPLIANT` / `TRANSITIONAL` Sign-Off)

```bash
# 1. Enforce Organization Policy mandating CMEK for Pub/Sub, Managed Kafka, Dataflow, and Dataproc
cat << 'EOF' > /tmp/analytics-cmek-policy.yaml
name: projects/DATA_PROJECT_ID/policies/gcp.restrictNonCmekServices
spec:
  rules:
    - values:
        deniedValues:
          - pubsub.googleapis.com
          - managedkafka.googleapis.com
          - dataflow.googleapis.com
          - dataproc.googleapis.com
EOF
gcloud org-policies set-policy /tmp/analytics-cmek-policy.yaml

# 2. Verify GFE endpoints negotiate TLS 1.3 + X25519MLKEM768 from upgraded worker/client (OpenSSL 3.5+)
for host in pubsub.googleapis.com dataflow.googleapis.com dataproc.googleapis.com managedkafka.googleapis.com; do
  echo "=== Testing $host ==="
  openssl s_client -connect "${host}:443" -tls1_3 -groups X25519MLKEM768 -brief </dev/null 2>&1 | \
    grep -E "Protocol version|Peer Temp Key"
done
# Expected for all 4:
#   Protocol version: TLSv1.3
#   Peer Temp Key: X25519MLKEM768

# 3. Verify Dataproc GCE cluster inter-node crypto & CMEK properties are active
gcloud dataproc clusters describe prod-tier0-spark-cluster \
  --project=DATA_PROJECT_ID \
  --region=us-central1 \
  --format="yaml(config.softwareConfig.imageVersion,config.encryptionConfig.gcePdKmsKeyName,config.gceClusterConfig.internalIpOnly,config.softwareConfig.properties)"

# 4. Verify Managed Kafka cluster CMEK & PSC posture
gcloud managed-kafka clusters describe prod-tier0-kafka \
  --project=DATA_PROJECT_ID \
  --location=us-central1 \
  --format="yaml(gcpConfig.kmsKey,gcpConfig.accessConfig,state)"

# 5. Verify zero Pub/Sub topics in Tier-0 project lack CMEK
gcloud pubsub topics list --project=DATA_PROJECT_ID --filter="NOT kmsKeyName:*"
# Expected: empty output
```

---

## 7. Database User & Application Team FAQ

**Q1: Doesn't Google Cloud already encrypt VPC traffic between Dataproc VMs? Why do we need Spark and Hadoop inter-node encryption too?**  
Google encrypts traffic at the physical network layer between hosts (Andromeda/ALTS), which protects against physical wiretapping, **not** against guest-layer or intra-VPC lateral inspection, compromised co-located workloads, or regulatory audit requirements (`PQC-T4` / PCI-DSS / HIPAA). Enabling `spark.network.crypto.enabled=true` (256-bit), `hadoop.rpc.protection=privacy`, and `dfs.encrypt.data.transfer=true` (256-bit) enforces true end-to-end AES-256 encryption at the application/RPC layer—or better yet, migrate batch jobs to **Dataproc Serverless for Spark**.

**Q2: Why did Spark default to 128-bit encryption when we enabled `spark.network.crypto.enabled=true`?**  
Apache Spark's historical default key size for `spark.network.crypto.keyLength` and `spark.io.encryption.keySizeBits` is **128 bits**, which violates `PQC-R1` (AES-256 mandatory under CNSA 2.0/NIST PQC). Always set **both** `spark.network.crypto.keyLength=256` and `spark.io.encryption.keySizeBits=256` explicitly.

**Q3: Can we enable CMEK on an existing Managed Service for Apache Kafka cluster without downtime?**  
No—`--encryption-key` is immutable after Managed Kafka cluster creation. You must provision a new CMEK-enabled cluster and migrate topics using **MirrorMaker 2** (via Managed Kafka Connect) or dual-publishing during a brief consumer drain window.

**Q4: What about Cloud Pub/Sub—does enabling CMEK on an existing topic require recreating the topic?**  
**No!** Unlike Managed Kafka and Memorystore, Cloud Pub/Sub supports **in-place CMEK updates** (`gcloud pubsub topics update --topic-encryption-key=...`) with zero downtime. All newly published messages immediately use the Cloud KMS key.

**Q5: How does Dataflow Streaming Engine help our PQC posture?**  
When **Streaming Engine** (for streaming jobs) and **Dataflow Shuffle** (for batch jobs) are enabled, shuffle and state operations move off worker VM local disks into Google's managed, ALTS-encrypted (PQC-upgraded) backend fabric and are automatically protected by your `--dataflow-kms-key`—eliminating unencrypted worker-to-worker shuffle paths.

**Q6: We run Apache Beam / Spark pipelines on JDK 11 and Python 3.9. Why do we have to upgrade runtimes?**  
JDK 11 and Python 3.9 (linked to OpenSSL 1.1.1) cannot negotiate NIST hybrid PQC key exchange (`X25519MLKEM768`) and often lack full TLS 1.3 cipher agility. Upgrading worker images to **JDK 24+** (or JDK 21 LTS transitional) and **Python 3.12+ with OpenSSL 3.5+** lets your pipelines automatically negotiate hybrid `ML-KEM` with `bigquery`, `storage`, `pubsub`, and `managedkafka` endpoints with zero application code rewrites.

**Q7: Are Pub/Sub Push subscriptions automatically quantum-safe because `pubsub.googleapis.com` supports `X25519MLKEM768`?**  
**Not automatically.** Inbound publishing to `pubsub.googleapis.com` is hybrid PQC, but outbound **Push** deliveries connect to *your* HTTPS webhook endpoint. You must configure your receiving Cloud Load Balancer (or external API gateway) with a **TLS 1.3 + `X25519MLKEM768`** TLS policy and verify Pub/Sub's **OIDC JWT** on every request.

**Q8: Should we encrypt individual Kafka/Pub/Sub message payloads with Tink AEAD on top of CMEK and TLS 1.3?**  
Only for **Tier-0 crown-jewel payloads** (e.g., raw SSN/PAN/PHI) traversing **shared multi-tenant topics** where multiple downstream teams have read access to the topic, or where zero-trust end-to-end payload confidentiality is required across intermediate brokers. For single-tenant Tier-1/2 streams, TLS 1.3 + PSC/VPC-SC + Cloud KMS CMEK is fully sufficient.

---

## See Also
- [Enterprise PQC Standard for Data Platforms](../standard.md)
- [SOP: GCP BigQuery & BigLake](bigquery.md)
- [SOP: GCP Cloud Storage (GCS Buckets)](cloud-storage.md)
- [SOP: GCP Cloud Memorystore (Valkey, Redis, Memcached)](memorystore.md)
- [SOP: Azure Data Explorer (Kusto) & Azure Event Hubs](../azure/data-explorer-eventhubs.md)
