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
