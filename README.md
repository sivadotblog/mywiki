# MyWiki — OpenWiki Knowledge Base

An [OpenWiki](https://github.com/langchain-ai/openwiki)-structured personal and enterprise knowledge base modeled on [`sivadotblog/openwiki`](https://github.com/sivadotblog/openwiki) and published via GitHub Pages.

- **Browse the interactive wiki & graph:** https://sivadotblog.github.io/mywiki/
- **Read the Markdown:** [`openwiki/`](openwiki/) (Start at [`openwiki/quickstart.md`](openwiki/quickstart.md))

---

## What Is in This Repository

| Path | Contents |
| :--- | :--- |
| `openwiki/` | Hierarchical OpenWiki (OKF v0.2) knowledge base — organized by domain with `index.md` catalogs, `quickstart.md`, and `.page-manifest.json`. |
| `openwiki/pqc/` | Enterprise Post-Quantum Cryptography (PQC) Standard (`STD-DATA-PQC-001`) + **26 platform SOPs** across `gcp/` (9), `azure/` (9), and `enterprise/` (8). |
| `openwiki/leadership/` | Executive leadership skills: `humor/` (CAS551 Effective Humor) and `credibility/` (LSM586 Leading With Credibility). |
| `openwiki/ai-models/` | Working effectively with Claude / Fable (Unknowns Framework, Prompting Techniques, Prompt Library). |
| `raw/` | Immutable source documents (never modified). |
| `output/` | Ephemeral composed deliverables synthesized from `openwiki/`. |
| `AGENTS.md` / `CLAUDE.md` | Agent instructions & OpenWiki schema conventions. |
| `log.md` | Chronological operations log. |

---

## Run Locally (Interactive Graph + Reader)

```sh
npx --yes openwiki@0.9.0 visualize openwiki
# Opens interactive graph + reader at http://127.0.0.1:4321

# Export static site locally to _site/
npx --yes openwiki@0.9.0 visualize openwiki --export _site
```

---

## Automation

- **`.github/workflows/pages.yml`** — Exports `openwiki/` with `npx --yes openwiki@0.9.0 visualize openwiki --export _site` and deploys to GitHub Pages whenever `openwiki/**` changes on `main`.
- **`.github/workflows/openwiki-update.yml`** — Optional automated OpenWiki update workflow (manual via Actions tab, or daily when repository variable `OPENWIKI_ENABLE_SCHEDULED_UPDATE` is `true` and `ANTHROPIC_API_KEY` secret is configured).
