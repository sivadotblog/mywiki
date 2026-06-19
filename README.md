# My Personal LLM Wiki

A personal, LLM-maintained knowledge base following [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). The engine is **general-purpose and not tied to any technology or domain** — use it for whatever you want to learn, research, or document.

> "Raw data from sources is collected, compiled by an LLM into a .md wiki, then operated on by the LLM to do Q&A and incrementally enhance the wiki. You rarely ever write or edit the wiki manually — it's the domain of the LLM."

---

## Quick Start

### 1. Open in Your IDE

This wiki works with **any LLM-powered coding agent** (Claude Code, GitHub Copilot, Cursor, Codex, etc.). Point your agent at this directory and it will read `CLAUDE.md` to understand the wiki conventions.

For the best browsing experience, also open this folder in **Obsidian** as a vault.

### 2. Set Your Domain Context

Open `CLAUDE.md` and edit the **Domain Context** section to describe what this wiki covers (a field of study, a project, research, personal learning, etc.). This is the only place the engine needs to know your subject — everything else is generic.

### 3. Ingest a New Source

```
# Drop a file into raw/ (or use Obsidian Web Clipper for web articles)
cp ~/Downloads/some-article.md raw/

# Then tell your LLM agent:
"Ingest raw/some-article.md into the wiki"
```

The LLM will:
- Read the source
- Create a summary page in `wiki/`
- Create or update concept/entity pages
- Update `wiki/index.md` and `log.md`

### 4. Ask Questions

```
"What does the wiki say about [topic]?"
"Compare [X] vs [Y] — when should I use each?"
"Summarize everything I've collected about [subject]."
```

The LLM researches your wiki and synthesizes answers with citations.

### 5. Compose a Deliverable

Ask the LLM to synthesize wiki pages into a final document:
```
"Create a summary report on [topic]"
"Write an overview of everything I know about [subject]"
"Make a slide deck about [topic]"   ← only this produces Marp slides
```

By default deliverables are **plain markdown documents**. A **Marp slide deck** is only produced when you explicitly ask for slides/a presentation.

The LLM reads from wiki, composes into `output/`. Wiki is never touched during composition.
Output is ephemeral — delete and regenerate anytime.

### 6. Run Health Checks

```
"Run a lint/health check on the wiki"
```

The LLM will find orphan pages, missing links, contradictions, and suggest improvements.

---

## Directory Structure

```
my_docs/
├── CLAUDE.md              ← The Schema
├── Readme.md              ← You are here
├── log.md                 ← Chronological operations log
├── raw/                   ← Raw Sources — IMMUTABLE
├── wiki/                  ← The Wiki — LLM-MAINTAINED
│   ├── index.md           ← Master catalog (start here)
│   ├── overview.md        ← High-level synthesis
│   └── *.md               ← All pages flat (category in frontmatter)
└── output/                ← Composed Deliverables — EPHEMERAL
```

Data flow: `raw/ ──ingest──► wiki/ ──compose──► output/` (one-way, no backfeed)

---

## Key Principles

1. **You never edit `wiki/` directly** — the LLM maintains it
2. **`raw/` is immutable** — source documents are never modified after being added
3. **`output/` is ephemeral** — deliverables can be deleted and regenerated from wiki anytime
4. **One-way flow** — output reads from wiki but never writes back
5. **`CLAUDE.md` is the schema** — it tells any LLM agent how to behave
6. **Domain-agnostic** — set your subject in the Domain Context section of `CLAUDE.md`

---

## Workflows

| Command | What It Does |
|---------|--------------|
| `"Ingest raw/[file]"` | Process a new source into the wiki |
| `"What is [topic]?"` | Q&A against the wiki |
| `"Compare [X] vs [Y]"` | Generate a comparison page in wiki |
| `"Create [deliverable] for [topic]"` | Compose wiki pages into `output/` (markdown) |
| `"Make a slide deck on [topic]"` | Compose a Marp slide deck into `output/` |
| `"Lint the wiki"` | Health check for inconsistencies |
| `"What's new since [date]?"` | Review recent operations from log.md |

---

## Recommended Tools

| Tool | Purpose |
|------|---------|
| **Obsidian** | Browse wiki, view graph view |
| **Obsidian Web Clipper** | Convert web articles to .md for `raw/` |
| **Obsidian Dataview plugin** | Query page frontmatter (tags, dates) |
| **Git** | Version control the entire wiki |
| **Marp** | Render Marp markdown into slide decks (only if you make slides) |
| **qmd** | Local search engine for markdown (BM25 + vector, when wiki grows large) |

---

## Obsidian Setup (Optional but Recommended)

1. Open Obsidian → "Open folder as vault" → select this folder
2. Settings → Files and links → Attachment folder path → `raw/assets/`
3. Install community plugins: **Dataview**
4. Use Graph View to see the wiki's link structure
5. Use the Web Clipper browser extension to save articles directly to `raw/`

---

## Growing the Wiki

To expand the wiki, drop new sources into `raw/` and tell your LLM to ingest them. Good candidates for any domain:
- Articles, papers, and blog posts
- Documentation and reference material
- Meeting notes and decisions
- Personal notes and learnings
- Transcripts of talks, podcasts, or videos

As the wiki grows, run periodic health checks to keep it well-linked and consistent.

---

## Background: The Karpathy Pattern

This wiki implements the pattern described by Andrej Karpathy: instead of RAG (re-deriving knowledge from raw docs on every query), the LLM **incrementally compiles and maintains a persistent wiki**. The wiki is a compounding artifact — cross-references are pre-built, contradictions are flagged, synthesis reflects everything ingested. The human curates sources and asks questions; the LLM does all the bookkeeping.

Three layers: **raw sources** (immutable) → **wiki** (LLM-maintained) → **schema** (`CLAUDE.md` — conventions and workflows).

Reference: [Karpathy's LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
