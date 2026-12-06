# 01 · Memory Architecture

An agent that forgets is a chatbot with tools. The single highest-leverage upgrade we made was treating memory as **files the agent owns and maintains**, in layers with different jobs.

## The layers

**1. Curated long-term memory (one file).** Durable facts only: who the user is, what each product line is, standing decisions, prices and policies that were settled, hard-won infrastructure facts ("that route is blocked; use this one"), and open commitments. This file is kept tight on purpose — if everything is important, nothing is. Raw detail does not belong here.

**2. Daily notes.** One file per day, append-only: what was done, what was decided, what broke, what is pending. Daily notes are the raw ore; the curated file is the refined metal. Periodically, durable facts are *promoted* from the daily notes into the long-term file, and the rest stays as history.

**3. People and group files.** One page per person or community the user deals with: relationship, history, what matters to them, what was promised. When a task touches a person, the agent reads their page first instead of reconstructing them from fragments — and never contradicts the page unless newer evidence says otherwise, in which case the page gets updated.

**4. Alignment synthesis.** A short derived document: how this user likes to work, their current frictions, what "good" looks like for them. It is regenerated from the layers below, so tone and posture stay calibrated without the agent re-reading everything.

A memory entry, in shape, looks like this (invented example):

```markdown
- **Checkout provider decision (settled 2026-11-02)**: The store uses
  Provider A for cards because Provider B rejects digital goods in our
  category. Do not re-litigate unless fees change by >1%.
```

Note what it carries: the fact, the date, the *reason*, and the condition that would reopen it. A fact without its reason gets re-argued every month.

## Why files, not a database

- **The user can read them.** Memory the user can't inspect is memory they can't trust or correct.
- **They survive everything.** Sessions end, contexts get compacted, tools change. A Markdown file is still there, and any future agent can pick it up cold.
- **Diffs are reviews.** When memory changes, the change is visible. Silent drift is how agents go wrong slowly.

## Correction discipline

Corrections are the most valuable input a user gives, and the easiest to waste. Our rule: every correction is routed to the right layer before the conversation moves on.

- A corrected **fact or preference** → long-term memory.
- A corrected **method** → the relevant skill (see `03-skills.md`).
- A one-off **state** ("this order shipped") → the daily note or the project ledger, not long-term memory.

And the entry keeps the executable detail — the parameter, the threshold, the exact condition — never compressed into a slogan. "Be careful with downloads" is useless; "verify the SHA-256 against the publisher's digest before running any installer" is a rule an agent can execute at 3 a.m. without the user awake.

The payoff compounds: after a few months, the agent stops asking questions the user has already answered, stops proposing options the user has already rejected, and starts catching *its own* mistakes against the written record before the user has to.
