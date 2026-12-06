# Personal Agent Playbook

**How one indie builder runs real product operations with a personal AI agent — Muse by Meta — as an operator, not a chatbot.**

Most people use AI assistants to answer questions. This repo documents a different arrangement: a personal AI agent that *operates* — it keeps durable memory of the business, follows written playbooks ("skills"), dispatches sub-agents and local machines to do heavy work, runs scheduled background jobs, and reports back finished candidates with evidence instead of instructions for the human to follow.

The human's job shrinks to what only a human should do: set direction, make judgment calls, and approve the few irreversible steps. Everything else — research, production, checking, bookkeeping — is the agent's shift, and it works nights.

## The core idea

An agent becomes an operator when four things are true:

1. **It remembers.** Decisions, corrections, preferences, and project state live in files the agent reads and maintains — not in a chat scrollback that evaporates.
2. **It has procedures, not vibes.** Repeated work is written down as skills: step-by-step playbooks with checklists and failure modes, loaded on demand.
3. **It can delegate.** The main agent plans and verifies; sub-agents, scheduled jobs, and the user's own local machines execute. Every delegation carries an explicit brief and an explicit safety boundary.
4. **It proves its work.** Every delivery comes with checkable evidence — a hash, a scan result, a live status read, a file path — never just "done."

## System overview

- **Memory layer** — a curated long-term memory file, daily notes, and per-person/per-group relationship files, all plain Markdown on disk. See `docs/01-memory.md`.
- **Briefing layer** — a dispatch format for handing work to sub-agents and unattended jobs: trigger, data sources, deliverable spec, safety boundary. See `docs/02-briefing-agents.md`.
- **Skills layer** — reusable playbooks distilled from real work; any task that happens twice becomes a skill, a template, or a scheduled job. See `docs/03-skills.md`.
- **Verification layer** — due-diligence habits: verify downloads by hash before installing, check live state instead of trusting summaries, report failures honestly. See `docs/04-verification.md`.
- **Scheduled operations** — daily briefings, periodic checks, and background production that runs without a human in the loop, with anti-rot audits so automations don't silently die. See `docs/05-scheduled-ops.md`.
- **Local execution** — the user's own hardware does heavy lifting (rendering, generation, large downloads) under remote direction, with work launched in ways that survive flaky connections.

## What it runs

This is not a demo setup. The same system operates, end to end:

- a **language-learning web app** (content, exercises, audio, releases),
- a **digital-goods store** (listings, pricing, traffic experiments),
- several **content channels** (writing, scheduling, performance checks),
- a line of **print-on-demand books** (layout, quality checks, submission prep),

plus the unglamorous layer underneath: price and availability watches, inbox triage, backups, and weekly reviews of what the automations actually produced.

## Repo guide

| File | What it covers |
|---|---|
| `docs/01-memory.md` | Layered memory architecture and correction discipline |
| `docs/02-briefing-agents.md` | How work is briefed to sub-agents and unattended jobs |
| `docs/03-skills.md` | Skills as reusable playbooks, and how they are born |
| `docs/04-verification.md` | Due-diligence and failure-reporting discipline |
| `docs/05-scheduled-ops.md` | Background operations, anti-rot, and token economy |

## Principles

- **Verify, don't guess.** If a fact can be checked, check it — and say what the check was.
- **Write it down or it didn't happen.** Rules live in files, state lives in files, results live in files. Chat is ephemeral; the record is not.
- **Briefs carry their own safety boundaries.** What the agent must never do is written into the assignment, not assumed.
- **Finished candidates over instructions.** Deliver the thing, with evidence — not a tutorial for the human to do it themselves.
- **One correction, made permanent.** Every user correction is converted into a memory entry, a skill rule, or a checklist gate, so the same mistake cannot happen twice.

---

*Written from practice, not theory. Names, numbers, and infrastructure details are deliberately generalized; the methods are the point.*
