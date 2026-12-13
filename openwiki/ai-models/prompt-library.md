---
type: Playbook
title: "Prompt Library — Fable / Unknowns Techniques"
description: "Ready-to-use example prompts from the Fable Guide, organized by situation and mapped to the technique in Fable Prompting Techniques that resolves it. Adapt the wording to your actual codebase/domain — the value is in."
tags: [fable, prompts, prompt-library, agentic-coding]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-44317422e682f2c146cb5750
    resource: repo://raw/ai_models/fable_guide.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# Prompt Library

Ready-to-use example prompts from the [Fable Guide](source-fable-guide.md), organized by
situation and mapped to the technique in
[Fable Prompting Techniques](fable-prompting-techniques.md) that resolves it. Adapt the
wording to your actual codebase/domain — the value is in the *shape* of the ask, not the
literal text.

| Situation | Technique | Example Prompt |
| --- | --- | --- |
| Starting work in an unfamiliar part of the codebase (e.g. auth) | [Blind Spot Pass](fable-prompting-techniques.md) | "I'm working on adding a new auth provider but I know nothing about the auth modules in this codebase. Can you do a blindspot pass to help me figure out my relevant unknown unknowns, so I can prompt you better?" |
| Working in an unfamiliar domain outside code (e.g. color grading a video) | [Blind Spot Pass](fable-prompting-techniques.md) | "I don't know color grading but I need to grade this video. Can you teach me my unknown unknowns about color grading, so that I can prompt better?" |
| No visual taste / can't specify a design up front | [Brainstorms & Prototypes](fable-prompting-techniques.md) | "I want a dashboard for this data but I have no visual taste and don't know what's possible. Make me an HTML page with 4 wildly different design directions so I can react to them." |
| Want to react to a UI idea before wiring up real state/routes | [Brainstorms & Prototypes](fable-prompting-techniques.md) | "Before wiring anything up, make a single HTML file mocking the new editor toolbar with fake data. I want to react to the layout before you touch the real app." |
| Vague problem statement, scope not yet defined | [Brainstorms & Prototypes](fable-prompting-techniques.md) | "Here's my rough problem: users churn after onboarding. Search the codebase and brainstorm 10 places we could intervene, from cheapest to most ambitious. I'll tell you which ones resonate." |
| Ready to resolve remaining ambiguity, want it prioritized | [Interviews](fable-prompting-techniques.md) | "Interview me one question at a time about anything ambiguous, and prioritize questions where the answer would change the architecture." |
| Desired behavior is hard to describe in words but exists elsewhere in code | [References](fable-prompting-techniques.md) | "This Rust crate in vendor/rate-limiter implements the exact backoff behavior I want. Read it and reimplement the same semantics in our TypeScript API client." |
| Ready to implement, want review focused on the risky decisions | [Implementation Plans](fable-prompting-techniques.md) | "Write an implementation plan in HTML, but lead with the decisions I'm most likely to tweak: data model changes, new type interfaces, anything user-facing. Bury the mechanical refactoring at the bottom, I trust you on that part." |
| Mid-implementation, want a record of forced deviations | [Implementation Notes](fable-prompting-techniques.md) | "Keep an implementation-notes.md file. If you hit an edge case that forces you to deviate from the plan, pick the conservative option, log it under 'Deviations,' and keep going." |
| Shipping — need reviewer/stakeholder buy-in | [Pitches & Explainers](fable-prompting-techniques.md) | "Package the prototype, spec, and implementation notes into a single doc I can drop in Slack to get buy-in. Lead with a demo GIF." |
| End of a long session, before merging | [Quizzes](fable-prompting-techniques.md) | "Quiz me — make an HTML quiz at the bottom on the changes I must pass before I merge this." |

## Related

- [The Unknowns Framework](unknowns-framework.md) — why these prompts work (map vs.
  territory, four kinds of unknowns)
- [Fable Prompting Techniques](fable-prompting-techniques.md) — the technique behind each
  row, organized by project phase
- [Source: Fable Guide](source-fable-guide.md) — original essay these prompts are drawn
  from
