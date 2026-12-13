---
type: Concept
title: "Fable Prompting Techniques (Pre / During / Post-Implementation)"
description: "A catalog of techniques for surfacing unknowns, organized by project phase. Not every technique is used every time — pick the ones that match which kind of unknown you're worried about. Ready-to-use example prompts."
tags: [fable, prompting, techniques, workflow, agentic-coding]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-13T15:20:00.000Z
sources:
  - id: openwiki-source-44317422e682f2c146cb5750
    resource: repo://raw/ai_models/fable_guide.md
generated: { by: "antigravity", at: "2026-12-13T15:20:00.000Z" }
---

# Fable Prompting Techniques

A catalog of techniques for surfacing [unknowns](unknowns-framework.md), organized by
project phase. Not every technique is used every time — pick the ones that match which
kind of unknown you're worried about. Ready-to-use example prompts for each technique
are in the [Prompt Library](prompt-library.md).

## Pre-implementation

- **Blind Spot Pass** — for **unknown unknowns**. Used when starting work in an
  unfamiliar part of the codebase or an unfamiliar domain, where you don't even know what
  questions to ask. Ask Claude explicitly to run a "blindspot pass" / find your "unknown
  unknowns," giving it context on who you are and what you already know.
- **Brainstorms and prototypes** — for **unknown knowns** (things you'd recognize but
  can't specify up front, like visual taste). Cheap prototypes (often a standalone HTML
  artifact) let you react instead of describe. Also useful at the very start of a session
  to define scope before committing to an approach.
- **Interviews** — after initial brainstorming, ask Claude to interview you one question
  at a time about remaining ambiguities, prioritizing questions whose answers would
  change the architecture.
- **References** — when something is hard to describe in words (or would take too long),
  point Claude at source code that already implements the behavior you want — a library,
  a design component, even in a different language. This is also how Claude Design reads
  a website module: it reads the underlying code, not just a screenshot.
- **Implementation Plans** — once ready to implement, ask for a plan that leads with the
  parts most likely to change (data models, type interfaces, UX flows) and buries
  mechanical/low-risk refactoring at the bottom, so review time goes to the highest-risk
  decisions.

## During implementation

- **Implementation notes** — keep a running `implementation-notes.md` (or `.html`)
  file where Claude logs decisions made mid-task, especially deviations from the plan
  forced by edge cases discovered in the code. No amount of planning eliminates unknown
  unknowns that only surface during implementation.

## Post-implementation

- **Pitches and explainers** — package the prototype, spec, and implementation notes into
  a single artifact for buy-in/review. Accelerates reviewer understanding (they start
  from the same unknowns you did) and accelerates approval (shows you accounted for
  failure points an expert would anticipate).
- **Quizzes** — after a long session, ask Claude to quiz you on what actually happened,
  since reading the diff alone under-represents behavior that depends on existing code
  paths. A useful personal bar: only merge after passing the quiz.

## The throughline

Every explainer, brainstorm, interview, prototype, and reference is a cheap way to
discover what you didn't know *before* it becomes expensive to fix — expensive meaning
mid-implementation, where reverting a wrong assumption is harder than reverting a wrong
answer to a question.
