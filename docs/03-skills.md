# 03 · Skills: Playbooks, Not Prompts

A prompt is something you say once. A **skill** is something the agent *has*: a written playbook for a class of work, stored as a file, loaded when a task matches, and followed like an operating procedure.

## The rule of two

> The second time the same kind of task appears, it stops being a task. It becomes a skill, a template, or a scheduled job.

First occurrence: do the work, and keep notes on what actually mattered — the steps that were load-bearing, the checks that caught errors, the dead ends. Second occurrence: distill those notes into a playbook before doing the work again by hand. From the third time on, the agent is executing a procedure, not improvising.

This rule is the difference between an agent that gets better and one that merely gets used. Without it, every session re-derives the same hard lessons and charges the user full price for them.

## Anatomy of a skill

Our skills are plain Markdown with a predictable shape:

- **Purpose and trigger** — what this skill is for, and the signals that should load it.
- **Prerequisites** — accounts, tools, files, or states that must exist first; check them before starting, not mid-task.
- **Procedure** — the steps, in order, with the parameters that were actually measured to work (not placeholders: real thresholds, real formats, real paths *within the skill's own system*).
- **Quality gates** — the checks a result must pass before it counts as done. A gate is a test, not a hope: "output has N files, each within X% of expected size, zero errors in the log."
- **Failure modes** — what has gone wrong before, what it looked like, and the correct response. This section is written by scar tissue and is the most valuable part of the file.
- **Boundaries** — what this skill never does, inherited by every task that uses it.

## Local amendments

Base skills (ours or adopted from elsewhere) rarely fit perfectly. Instead of editing the original into a fork nobody can update, we keep a small **amendment file** beside it: the deltas that apply in this user's operation, with dates and reasons. When the base skill changes, the amendment is re-checked against it before being applied. Local knowledge stays local; upstream improvements stay adoptable.

## Report what you used

Every delivery that followed a skill **names the skill** — one line in the report. This sounds cosmetic; it isn't. It makes procedure visible: the user can see that the rules are actually being followed, spot when the *wrong* playbook was picked, and correct the playbook instead of correcting outputs one at a time. When sub-agents are dispatched, the brief requires the same line in their reports.

## Skills compound

Individually, a skill saves a few minutes. Collectively, they become the operating system of the practice: memory remembers *what is true*, skills remember *how things are done*, and briefs (see `02-briefing-agents.md`) carry both into every unit of delegated work. New capability stops depending on the agent "being smart today" and starts depending on documents that any competent agent can execute — which is exactly what makes the whole setup portable, auditable, and boring in the best way.
