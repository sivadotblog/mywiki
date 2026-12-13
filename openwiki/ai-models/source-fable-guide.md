---
type: Source
title: "Source: Fable Guide — Working with Claude Fable 5"
description: "Essay on how to work effectively with Claude Fable 5 on agentic coding tasks. Central thesis: with a strong enough model, the quality of the work is bottlenecked by the user's ability to surface and resolve their own."
tags: [fable, claude, ai-models, prompting, agentic-coding, source]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-44317422e682f2c146cb5750
    resource: repo://raw/ai_models/fable_guide.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# Source: Fable Guide — Working with Claude Fable 5

Essay on how to work effectively with Claude Fable 5 on agentic coding tasks. Central
thesis: with a strong enough model, the quality of the work is bottlenecked by the
user's ability to surface and resolve their own **unknowns** before, during, and after
implementation — not by the model's raw capability.

## Key ideas

- **Map vs. territory** — your prompts/context/skills are the *map*; the codebase and
  real-world constraints are the *territory*. The gap between them is your unknowns. See
  [The Unknowns Framework](unknowns-framework.md).
- **Four kinds of unknowns** — known knowns, known unknowns, unknown knowns, unknown
  unknowns. Reducing and planning for unknowns is "the skill of agentic coding."
- **Instructing Claude is a balance** — too specific and Claude won't pivot when it
  should; too vague and Claude defaults to generic best practices that may not fit.
  Giving Claude context on your starting point (thought process, experience level) is the
  fix, not picking a single point on the specific↔vague dial.
- **A repeatable set of techniques**, organized by project phase (pre-implementation,
  during implementation, post-implementation), each aimed at surfacing a different kind
  of unknown before it gets expensive to fix. See
  [Fable Prompting Techniques](fable-prompting-techniques.md) for the full breakdown and
  the [Prompt Library](prompt-library.md) for ready-to-use example prompts.
- **Worked example** — editing the Fable launch video (an unfamiliar domain: video
  transcription, timing UI, color grading) by explicitly asking Claude to teach the
  author his own unknown unknowns rather than guessing at "good."

## Pages derived from this source

- [The Unknowns Framework](unknowns-framework.md) — the map/territory model and the four
  quadrants of knowns/unknowns
- [Fable Prompting Techniques](fable-prompting-techniques.md) — the technique catalog
  organized by project phase
- [Prompt Library](prompt-library.md) — situation → technique → example prompt table
