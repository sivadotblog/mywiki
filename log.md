# Operations Log

Chronological record of all wiki operations. Newest entries at the bottom.

Format:
```
## [YYYY-MM-DD] verb | Title
- bullet points describing what was done
```
Verbs: `ingest`, `query`, `lint`, `update`, `compose`, `restructure`

---

## [2026-06-19] restructure | Initialize wiki engine
- Created directory structure: raw/, wiki/, output/
- Added starter wiki/index.md and wiki/overview.md

## [2026-06-19] ingest | CAS551 — The Art of Effective Humor (executive_leadership/humor)
- Read all 14 module transcripts (M1–M4) + checklist.md (GABCD) + joke scoring rubric PDF
- Created 14 concept pages: effective-humor, fundamentals-of-laughter, humor-spectrum,
  gabcd-checklist, joke-cost-benefit, reading-the-room, joke-formats, riffing-and-memes,
  jokes-on-attack, damage-control-jokes, handling-misfires, joke-safety,
  joke-scoring-rubric, and the synthesis page constructive-joke-playbook
- Created entity pages: cicero, quintilian
- Created source summary page: source-cas551-course
- Updated index.md and overview.md to link all pages; set Domain Context in CLAUDE.md
- Built playbook so future "give me a joke for situation X" requests run a repeatable
  procedure (GABCD → mode → safety → target/format → draft → rubric self-score)
- FLAG: checklist.md source only captured the Goal & Audience tabs; Backdrop/Content/
  Delivery tab content was not in the HTML — reconstructed from other modules and noted
  on gabcd-checklist.md for follow-up if the original surfaces

## [2026-06-19] update | Resolve GABCD flag using full cost-benefit PDF
- Ingested cas551_tool-cost-benefit-analysis-of-a-joke.pdf (full 5-tab GABCD tool)
- Rewrote gabcd-checklist.md with authoritative Backdrop, Content, and Delivery content
  (recording/medium risk; acceptable vs. fatal content rules; winning vs. bad delivery);
  removed the earlier reconstruction flag
- Enriched joke-cost-benefit.md with the Content "fatal" rules: no cruelty, misery,
  heinous-crime/bad-news jokes; no group targeting; don't punch *up* at sainted figures
- Updated source-cas551-course.md: noted the PDF as the authoritative GABCD tool and
  checklist.md as a superseded partial capture; added PDF to sources

## [2026-06-19] compose | Constructed joke — Cool Relief "Twitter Fury" (Scenario 6)
- Applied the constructive-joke-playbook to a social-media damage-control scenario
- Produced output/joke-cool-relief-twitter-fury.md: a concede-the-charge + riff-on-the-
  meme reply (KFC "FCK" model), with GABCD rationale and a 4 categories x 1-5 rubric score
- Did not modify wiki/ (compose is one-way)
- REVISED per user feedback: the first draft was funnier but (a) used crude wordplay and
  (b) never apologized. Reworked output to recommend a clean, apology-first reply (own
  the mistake + remedy, then one elegant zinger at the trolls); kept the weak draft as a
  contrast example. Lesson: in damage control, "concede the charge" = sincere apology +
  remedy, not witty deflection. Saved as a feedback memory.

## [2026-06-19] compose | Constructed joke — Vector Efficiencies "Boardroom Pitch" (Scenario 1)
- Blind attempt (attack mode): a security-metaphor quip reframing the PowerPoint glitch
  as the product's value prop ("imagine how a hacker feels")
- Saved output/joke-vector-boardroom-pitch.md with GABCD rationale + honest self-scoring
  (Effectiveness 4 / Influence 5 / Attention 5 / Sympathy 4) and a reward-vs-safety
  comparison to a glitch-separating alternative

## [2026-06-19] ingest | LSM586 — Leading With Credibility (executive_leadership)
- Read 15 module transcripts (M1-M4) + 8 tools/assets: credibility-assessment,
  effective-requests, commitment-messaging, accountability-system, structured-journal,
  action-plan, values-worksheet (.xlsx, not text-extracted), and the Integrity Dividend
  research article (Tony Simons, Cornell CHR 2012 / book 2008)
- Created 9 concept pages: behavioral-integrity, integrity-dividend, assessing-credibility,
  making-keepable-promises, effective-requests, repairing-commitments, values-alignment,
  high-credibility-teams, credibility-habits (tool content folded into these pages)
- Created credibility-playbook (situation->move router, the guidance capstone)
- Created entity tony-simons and source-lsm586-course
- Restructured index.md and overview.md into two topic areas (Humor + Credibility);
  broadened CLAUDE.md domain context to executive-leadership skills with both playbooks
- Cross-linked the shared apology-first discipline between repairing-commitments and
  damage-control-jokes
- NOTE: values-worksheet.xlsx could not be text-extracted; treated as the M3 values
  inventory and noted as such on values-alignment.md / source page

## [2026-07-06] ingest | Fable Guide — Working with Claude Fable 5 (ai_models)
- Read raw/ai_models/fable_guide.md (essay on agentic-coding prompting technique, organized around a "map vs. territory" / unknowns framework)
- Created source-fable-guide.md (source summary), unknowns-framework.md (map/territory, 4 quadrants of knowns/unknowns), fable-prompting-techniques.md (technique catalog by project phase: pre/during/post-implementation)
- Created prompt-library.md per user request: situation -> technique -> example prompt table, covering blind spot pass, brainstorm/prototype, interview, references, implementation plan, implementation notes, pitches/explainers, quizzes
- Added new "Topic: Working with Claude / Fable (AI Models)" section to index.md and overview.md; updated top-of-file summaries in both to mention 3 topic areas
- Broadened CLAUDE.md Domain Context to describe this third topic and its Prompt Library as the playbook-equivalent entry point
- NOTE: this topic is unrelated to the existing executive-leadership (Humor/Credibility) topics — flagged as a separate domain, not cross-linked beyond the index/overview

## [2026-12-05] update | Post-Quantum Cryptography (PQC) Standard & 25 Data Platform SOPs
- Researched December 2026 NIST, NSA (`PP-26-4956`), CISA/ONCD, and joint industry PQC statements plus 2025–2026 PQC roadmaps for GCP (2029 target; Domain 1 end-2027; Domain 2 end-2028; Cloud KMS PQC GA), Azure (QSP 2029; SymCrypt ML-KEM/ML-DSA GA; Key Vault `oct-HSM` AES-256 vs RSA CMK), Oracle (23ai/26ai native `ML-KEM`/`ML-DSA`/`SLH-DSA`), SQL Server 2025 (TDS 8.0 / TLS 1.3 + WS2025 Schannel/SymCrypt), MongoDB Atlas, Valkey, and Databricks Unity Catalog
- Created master standard `wiki/pqc-data-platform-standard.md` (`STD-DATA-PQC-001`) defining explicit `COMPLIANT`, `TRANSITIONAL`, and `NON-COMPLIANT` criteria across 20 controls (`PQC-T1..T5`, `PQC-R1..R4`, `PQC-K1..K4`, `PQC-I1..I4`, `PQC-A1..A3`) and Mosca priority tiers
- Created 9 GCP SOPs: `pqc-sop-gcp-alloydb.md`, `pqc-sop-gcp-cloud-sql.md`, `pqc-sop-gcp-spanner.md`, `pqc-sop-gcp-bigquery.md`, `pqc-sop-gcp-bigtable.md`, `pqc-sop-gcp-firestore.md`, `pqc-sop-gcp-memorystore.md`, `pqc-sop-gcp-cloud-storage.md`, `pqc-sop-gcp-analytics-streaming.md`
- Created 9 Azure SOPs: `pqc-sop-azure-postgresql.md`, `pqc-sop-azure-mysql.md`, `pqc-sop-azure-sql.md`, `pqc-sop-azure-cosmos-db.md`, `pqc-sop-azure-fabric-synapse.md`, `pqc-sop-azure-data-factory.md`, `pqc-sop-azure-managed-redis.md`, `pqc-sop-azure-storage.md`, `pqc-sop-azure-data-explorer-eventhubs.md`
- Created 7 Cross-Cloud & Enterprise SOPs: `pqc-sop-mongodb-atlas.md`, `pqc-sop-valkey.md`, `pqc-sop-oracle-database.md`, `pqc-sop-sql-server.md`, `pqc-sop-ssis.md`, `pqc-sop-ssrs.md`, `pqc-sop-databricks-uc.md`
- Updated `wiki/index.md`, `wiki/overview.md`, and `CLAUDE.md` Domain Context; verified zero broken links, zero orphan pages, and complete YAML frontmatter across all 26 new pages

## [2026-12-13] update | Add Snowflake PQC SOP & Update Databricks, Oracle, and MS SQL Server SOPs
- Created `wiki/pqc-sop-snowflake.md` (`SOP-DATA-PQC-SNOWFLAKE-001`) covering Snowflake BCR-1727/Envoy TLS 1.3 & `X25519MLKEM768` verification, Universal Core drivers (JDBC 5.x+, ODBC 4.x+, Python, `snow` CLI), Tri-Secret Secure (AWS KMS / Azure Key Vault / GCP Cloud KMS), `PERIODIC_DATA_REKEYING`, Workload Identity Federation (WIF) vs static RSA key-pair auth, External Stages, Iceberg External Volumes, Snowpipe Streaming, SPCS, and `ACCOUNT_USAGE`/`ORGANIZATION_USAGE` discovery queries
- Updated `wiki/pqc-sop-databricks-uc.md` (`SOP-PQC-DBX-001`) for Databricks's Dec 2026 announcement: native hybrid post-quantum TLS key exchange (`X25519MLKEM768`, RFC 10024) and upgraded `RSA-3072` / `ECDSA P-384` TLS certificates (phasing out `ECDSA P-256` / `RSA-2048`), upgrading `PQC-T1`/`PQC-I2` matrices, `openssl s_client` cert key-strength probe, MTU/proxy blast-radius analysis, and FAQ
- Expanded `wiki/pqc-sop-oracle-database.md` (`SOP-PQC-ORACLE-001`) with Oracle 19c RU 19.32+ Next-Generation Cryptographic Provider (`set_crypto_provider.py next-generation`), `ML-DSA-44/65/87` + JDK 24 `orapki` workflow, `TLS_KEY_EXCHANGE_GROUPS = (hybrid, ml-kem, ec)`, GoldenGate 21c/23ai Microservices TLS 1.3, Data Guard, Data Pump `AES256`, Exadata, OKV, Autonomous DB, and Oracle Database@AWS
- Expanded `wiki/pqc-sop-sql-server.md` (`SOP-DATA-PQC-SQLSERVER-001`) with SQL Server 2025 Azure Arc Entra Managed Identity for passwordless EKM/AKV & Native PolyBase (Parquet/CSV/Delta), RSA OAEP padding, Service Broker AES endpoints, SSAS (Tabular/Multidimensional + IIS/WS2025 Schannel), SQL Server on Containers/Kubernetes, and CLI tooling (`sqlcmd` Go v1.8+, `bcp` v18.4+, SSMS 21+)
- Updated `wiki/pqc-data-platform-standard.md`, `wiki/index.md`, `wiki/overview.md`, and `CLAUDE.md` (now 27 PQC docs: 1 standard + 26 platform SOPs); verified 0 broken links and 0 orphan pages

## [2026-12-13] restructure | Migrate Wiki to OpenWiki (OKF v0.2) & GitHub Pages
- Adopted the OpenWiki 0.9.0 architecture modeled on `sivadotblog/openwiki`
- Migrated all 61 content pages from flat `wiki/` into hierarchical `openwiki/` domains: `openwiki/pqc/` (`standard.md`, `gcp/` [9], `azure/` [9], `enterprise/` [8]), `openwiki/leadership/` (`humor/` [17], `credibility/` [12]), and `openwiki/ai-models/` [4]
- Generated OKF v0.2 `index.md` catalogs (9), `openwiki/quickstart.md`, `.last-update.json`, `.page-manifest.json`, and rewrote all relative cross-links across the hierarchy (0 broken links)
- Added `AGENTS.md`, `.github/workflows/pages.yml` (`npx --yes openwiki@0.9.0 visualize openwiki --export _site`), and `.github/workflows/openwiki-update.yml`
- Updated `Readme.md`, `CLAUDE.md`, and `.gitignore` (ignoring `.DS_Store`, `_site/`, and `openwiki/.run.json`); removed superseded flat `wiki/` directory
