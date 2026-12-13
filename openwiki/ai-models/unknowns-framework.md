---
type: Concept
title: "The Unknowns Framework (Map vs. Territory)"
description: "A model for why agentic coding sessions go wrong even when the model is capable: the work is bottlenecked by the user's ability to clarify their unknowns, not by the model's ability to execute."
tags: [fable, prompting, unknowns, agentic-coding]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-44317422e682f2c146cb5750
    resource: repo://raw/ai_models/fable_guide.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# The Unknowns Framework (Map vs. Territory)

A model for why agentic coding sessions go wrong even when the model is capable: the
work is bottlenecked by the user's ability to clarify their **unknowns**, not by the
model's ability to execute.

## Map vs. territory

- **The map** — your prompts, skills, and context: the representation of the work you
  hand to Claude.
- **The territory** — where the work actually happens: the codebase, the real world, its
  actual constraints.
- **Unknowns** are the gap between the two. When Claude hits an unknown mid-task, it has
  to guess what you want — the more work being done, the more unknowns it can run into.

## Four kinds of unknowns

| Quadrant | Definition |
| --- | --- |
| Known knowns | What's in your prompt — what you explicitly tell Claude you want |
| Known unknowns | What you haven't figured out yet, but are aware you haven't |
| Unknown knowns | What's so obvious you'd never write it down, but would recognize on sight |
| Unknown unknowns | What you haven't considered at all — including whether you know how good a result *can* be |

The best agentic coders (the guide cites Boris Cherny and Jarred Sumner) have
relatively few unknowns — they're deeply in sync with both the codebase and model
behavior, and know in detail what they want. Reducing and planning for your unknowns is
"the skill of agentic coding," and it's a skill you improve by working with Claude, not
a fixed trait.

## Why over- and under-specifying both fail

Instructing Claude is a balance:

- **Too specific** → Claude follows your instructions even when a pivot would be more
  appropriate.
- **Too vague** → Claude falls back on generic industry best practices that may not fit
  your actual situation.

Failing to account for your unknowns means you don't know when the path is genuinely
clear (where Claude should just execute) versus filled with obstacles (where you want
Claude to veer) — so you can't calibrate specificity correctly either way.

The fix isn't picking a better point on the specific↔vague dial — it's giving Claude
context about your starting point: where you are in your thought process, your
experience with the problem/codebase, and treating it as a thought partner rather than
an instruction-taker.

## Applying it

See [Fable Prompting Techniques](fable-prompting-techniques.md) for the concrete
techniques used to surface each kind of unknown at each project phase, and the
[Prompt Library](prompt-library.md) for example prompts per situation.
