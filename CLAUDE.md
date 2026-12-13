# LLM Wiki Schema — Personal Knowledge Base

This file is the **schema** — it tells any LLM agent how this wiki is structured and how to maintain it. The wiki is general-purpose and **not tied to any specific technology or domain**. Edit the "Domain Context" section below to describe whatever this particular wiki covers.

## Architecture (OpenWiki OKF v0.2 Layout)

```
mywiki/
├── AGENTS.md                       ← OpenWiki agent retrieval protocol
├── CLAUDE.md                       ← Schema & domain context (you are here)
├── log.md                          ← Chronological operations log
├── .github/workflows/
│   ├── pages.yml                   ← Publishes openwiki/ to GitHub Pages via openwiki visualize --export
│   └── openwiki-update.yml         ← Scheduled/manual OpenWiki refresh workflow
├── raw/                            ← Immutable source documents
├── openwiki/                       ← Hierarchical OpenWiki (OKF v0.2) knowledge base
│   ├── index.md                    ← Root OKF v0.2 catalog
│   ├── quickstart.md               ← Entry point & domain navigation hub
│   ├── .last-update.json           ← OpenWiki run metadata
│   ├── .page-manifest.json         ← SHA-256 page manifest
│   ├── pqc/                        ← PQC Standard + gcp/, azure/, enterprise/ SOPs
│   ├── leadership/                 ← humor/ (CAS551) & credibility/ (LSM586)
│   └── ai-models/                  ← Claude / Fable guides & prompt library
└── output/                         ← Ephemeral composed deliverables
```

**raw/** — Immutable. The LLM reads but NEVER modifies these.  
**openwiki/** — Hierarchical OpenWiki (OKF v0.2) knowledge base. Visualized & published to GitHub Pages via `npx --yes openwiki@0.9.0 visualize openwiki --export _site`.  
**output/** — Composed deliverables synthesized from `openwiki/`. Ephemeral — can be deleted and regenerated.  
**AGENTS.md / CLAUDE.md** — OpenWiki agent instructions, schema, conventions, and domain context.

**Data flow (one-way):**
```
raw/ ──ingest──► openwiki/ ──compose──► output/
                    │
                    └──openwiki visualize --export──► GitHub Pages (_site/)
```
`output/` reads from `openwiki/` but NEVER writes back to it.

## Conventions

### Page Format (OpenWiki OKF v0.2)

Every content page under `openwiki/` MUST have OpenWiki YAML frontmatter:

```yaml
---
type: Quickstart | Standard | Runbook | Playbook | Concept | Entity | Source
title: "Page Title"
description: "Concise one-sentence summary shown in index.md and graph tooltips."
tags: [tag1, tag2]
verified:
  - by: openwiki/0.9.0
    at: YYYY-MM-DDTHH:MM:SS.000Z
sources:
  - id: openwiki-source-<hash>
    resource: repo://raw/filename.md
generated: { by: "antigravity", at: "YYYY-MM-DDTHH:MM:SS.000Z" }
---
```

Every directory under `openwiki/` MUST have an `index.md` listing `# Files` and `# Directories` (`openwiki/index.md` includes `okf_version: "0.2"` frontmatter).

### Linking

- Use relative markdown links across the `openwiki/` hierarchy (e.g., `../standard.md`, `../../pqc/enterprise/valkey.md`)
- Every page should have at least one inbound link from another page
- Every folder's `index.md` must link to every file and subdirectory inside it

### Naming

- Filenames: lowercase, hyphens for spaces (e.g., `my-topic.md`)
- Keep filenames short but descriptive

## Workflows

### 1. Ingest a New Source

When the user adds a new document to `raw/`:

1. Read the source document completely
2. Create a summary page in `wiki/` with key takeaways (category: source in frontmatter)
3. Identify concepts and entities mentioned — create or update their pages in `wiki/`
4. Update `wiki/index.md` with new pages
5. Update `wiki/overview.md` if the new source changes the big picture
6. Append an entry to `log.md`

### 2. Answer a Query

When the user asks a question:

1. Read `wiki/index.md` to find relevant pages
2. Read relevant wiki pages (not raw sources directly)
3. Synthesize an answer with citations to wiki pages
4. If the answer is substantial, offer to file it as a new page in `wiki/`

### 3. Compose a Deliverable

When the user asks for a deliverable (e.g., "summarize X", "create a report on Y"):

1. Read `wiki/index.md` to find relevant pages
2. Read all relevant wiki pages
3. Synthesize into a deliverable document
4. Save to `output/` with a descriptive filename
5. Append to `log.md`

**Compose rules:**
- NEVER modify `wiki/` during a compose operation
- Output is ephemeral — can be deleted and regenerated anytime
- **Default output format is a plain markdown document.** Use clear headings, concise prose, and citations back to the wiki pages used.
- Use this frontmatter for a standard markdown deliverable:

```yaml
---
title: "Deliverable Title"
composed_from: [wiki-page-1.md, wiki-page-2.md]
created: YYYY-MM-DD
---
```

**Slide decks (only when explicitly requested):**

If — and only if — the user asks for a slide deck / presentation / slides, produce a valid **Marp slide deck** with this frontmatter:

```yaml
---
marp: true
theme: default
paginate: true
size: 16:9
title: "Deliverable Title"
composed_from: [wiki-page-1.md, wiki-page-2.md]
created: YYYY-MM-DD
---
```

Marp formatting rules:
- Never allow content to overflow a slide
- Split content using `---`
- Max 6 bullets per slide
- Max 10–12 words per bullet
- If a section is long, break into multiple slides
- Use section divider slides for major headers (`# Header` alone on a slide)
- Prefer concise bullets over paragraphs
- Move detailed content into speaker notes (`<!-- notes -->`) if needed
- Optimize for readability (clear, minimal text)

### 4. Lint / Health Check

When the user asks for a health check:

1. Scan all wiki pages for:
   - Orphan pages (no inbound links)
   - Broken links
   - Stale content (sources updated but wiki pages not)
   - Missing cross-references
   - Concepts mentioned but lacking their own page
2. Report findings and offer to fix them
3. Suggest new questions or sources to investigate

## Domain Context

> **Edit this section to describe what your wiki covers.** It may or may not be
> technology-specific. The engine itself is domain-agnostic — this section simply
> gives the LLM context about the subject matter so it can ingest, link, and
> synthesize intelligently.

This wiki covers **executive-leadership skills**, distilled from Cornell courses, plus
technical domains on working effectively with Claude/Fable for agentic coding and
**Post-Quantum Cryptography (PQC) readiness for enterprise data platforms**. Each topic
has a playbook- or standard-style entry point:

**1. Effective Humor (CAS551)** — using humor as a deliberate tool of influence,
persuasion, tension-breaking, and damage control. Built on **Cicero** (practitioner) and
**Quintilian** (theorist). *Intended use:* given a situation, produce a *constructive*
joke (serves a goal, preserves dignity, builds sympathy, avoids harm). Follow the
[Constructive Joke Playbook](openwiki/leadership/humor/constructive-joke-playbook.md): run GABCD → pick mode
(attack vs. damage control) → read the room & check safety → choose target/flavor/format
→ draft → self-score against the [Joke Scoring Rubric](openwiki/leadership/humor/joke-scoring-rubric.md) (aim
4–5 on Effectiveness, Influence, Attention, Sympathy). Present the joke with *why it
fits* and *its risk*.

**2. Leading With Credibility (LSM586)** — building **behavioral integrity** (being seen
to live by your word) by **Tony Simons**. *Intended use:* given a situation, guide the
user with the right principle and tool. Follow the
[Credibility Playbook](openwiki/leadership/credibility/credibility-playbook.md): diagnose where they are in the
commitment lifecycle (making / managing / repairing a promise), whether it's about
promises vs. values, and self vs. team — then route to the matching page/tool (effective
requests, commit-to-commit/counter-offer, at-risk message, apology, values 3–5,
middle-manager's dilemma, etc.).

**3. Working with Claude / Fable (AI Models)** — getting high-quality results from
Claude Fable 5 on agentic coding tasks, based on the "map vs. territory" idea that work
is bottlenecked by the user's ability to surface their own unknowns, not by model
capability. *Intended use:* given a situation (unfamiliar codebase area, fuzzy design
taste, ambiguous scope, mid-implementation edge case, need for buy-in, post-session
review), pick the matching technique from the
[Unknowns Framework](openwiki/ai-models/unknowns-framework.md) /
[Fable Prompting Techniques](openwiki/ai-models/fable-prompting-techniques.md) and adapt the matching
example from the [Prompt Library](openwiki/ai-models/prompt-library.md).

**4. Post-Quantum Cryptography (PQC) for Enterprise Data Platforms** — normative
compliance standard (`STD-DATA-PQC-001`) and 26 platform-specific SOPs covering all GCP
and Azure data platforms plus Snowflake, Databricks Unity Catalog, Oracle Database,
Microsoft SQL Server, SSIS, SSRS, MongoDB Atlas, and Valkey. *Intended use:* start from
[Enterprise PQC Standard for Data Platforms](openwiki/pqc/standard.md) to
classify `COMPLIANT` vs. `TRANSITIONAL` vs. `NON-COMPLIANT` posture across `PQC-T/R/K/I/A`
controls, then route to the matching `openwiki/pqc/{gcp,azure,enterprise}/*.md` runbook for discovery, gap
analysis, wave planning, execution, verification, and user/app team FAQs.

**Shared discipline (topics 1–2):** both leadership topics converge on an
**apology-first, own-it-clearly** approach to recovery (see the user feedback memory on
clean, apology-first messaging). Topics 3 and 4 are separate technical domains.

## Important Rules

1. **Never modify files in `raw/`** — they are immutable source documents
2. **Always update `wiki/index.md`** when creating or renaming wiki pages
3. **Always append to `log.md`** after any ingest or major wiki operation, using this format:
   ```
   ## [YYYY-MM-DD] verb | Title
   - bullet points describing what was done
   ```
   Verbs: `ingest`, `query`, `lint`, `update`, `compose`, `restructure`
4. **Prefer updating existing pages** over creating new ones when content overlaps
5. **Flag contradictions** — if new data conflicts with existing wiki content, note it explicitly
6. **NEVER modify `wiki/` during a compose operation** — `output/` reads from wiki, never writes back
7. **Maintain backlinks** — when Page A links to Page B, ensure Page B links back where relevant
