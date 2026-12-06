# 05 · Scheduled Operations

A personal agent earns its keep while the user sleeps. Scheduled work — briefings, checks, production runs — is where the operator model either proves itself or quietly rots. This document is how we run the background layer without it becoming a haunted house of stale automations.

## What runs in the background

- **Daily briefing.** A morning digest assembled from the user's own sources: what changed overnight, what needs a decision, what the scheduled jobs produced. One screen, decisions first, no filler. If nothing changed, the briefing says so in one line — a briefing that cries wolf gets ignored, and an ignored briefing is worse than none.
- **Periodic checks.** Price and availability watches, inbox and sales signals, deadline trackers. Each check is scoped to a time window ("only the last 12 hours") so it stays cheap and relevant.
- **Production runs.** Content batches, data processing, and rendering on the user's own hardware, launched detached so a dropped connection can't kill them, with a completion marker in a log that the agent checks afterward.

Every scheduled job follows the unattended-work rules in `02-briefing-agents.md`: file-based instructions, pre-arranged permissions, skip-and-log instead of deadlock, results delivered to a place that is actually read.

## Anti-rot: automations die silently

The default fate of a scheduled job is not failure — it is *irrelevance with a green status*. Sources redesign their pages, APIs change shape, quotas run out, credentials expire. The job keeps "succeeding" at producing nothing.

Our countermeasures:

- **Weekly spot-check.** Once a week, a sample of automation outputs gets read by an agent (or the user) against ground truth. Not the logs — the *outputs*. A checker that only reads logs will certify a corpse.
- **Output-shape expectations.** Jobs declare what a healthy result looks like (a count range, a required field, a minimum size). A run outside the shape is flagged even if its exit code was zero.
- **Kill zombies without sentiment.** A job that has produced nothing useful for two audit cycles is fixed immediately or stopped. A stopped job is honest; a zombie consumes attention every time someone wonders whether it's still working.

## Token economy

Background work runs on a budget, and the budget discipline is simple: **never pay twice for the same knowledge.**

- **Summaries over re-research.** Before any new investigation, read the existing report. Most "new" questions were answered last month; the job is to find that answer, check whether it is still true, and update it — not to redo the study.
- **Cheap checks before heavy ones.** A text fetch before a full browser session; a status endpoint before a diagnostic deep-dive; one item end-to-end before a batch of fifty.
- **Scope windows and caps, everywhere.** Time windows on checks, page caps on reports, item caps on batches. Unbounded background work expands to fill the budget and returns less per unit every week.
- **Conclusions, not logs.** Reports carry the verdict and the evidence. Raw logs live in files for anyone who wants them; they are not pasted into the user's day.

## The point of it all

Scheduled operations convert the agent from a tool the user *uses* into a staff the user *manages*: briefed in writing, checked on a rhythm, audited against reality, and pruned when it stops earning its place. The user's attention — the scarcest resource in the whole system — is spent only where judgment is actually required.
