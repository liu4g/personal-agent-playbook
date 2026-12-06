# 02 · Briefing Agents

The main agent rarely does heavy work itself. It plans, dispatches, and verifies; sub-agents, local agents on the user's machines, and scheduled jobs execute. That only works if the handoff is a **brief**, not a wish.

A sub-agent starts every run with amnesia. It has never seen your conversation or your previous mistakes. Everything it needs must be in the brief — and everything it must *not* do must be in there too. A missing boundary is the number-one cause of delegated work going wrong, ahead of model quality by a wide margin.

## The brief: four mandatory parts

**1. Trigger and rhythm.** What starts this work, and how often. "When a new order arrives," "every weekday morning," "once, now." Vague triggers create zombie work.

**2. Usable data sources.** Which sources may be consulted, in what order of trust — official docs first, first-hand community reports second, search snippets last. If a source is off-limits, say so.

**3. Deliverable spec, with size caps.** What comes back, in what format, and *how much of it*. Caps are not bureaucracy; they are what stops a research agent from returning a 40-page dump nobody reads. Example: "A one-page summary, max 600 words: verdict first, then the three strongest pieces of evidence, then open questions."

**4. Safety boundaries.** What the agent must never do on this assignment: no purchases, no messages to third parties, no changes outside the project folder, no deleting — move to a quarantine folder instead. Boundaries are written per-brief because they depend on the task, and they override the agent's enthusiasm.

A skeleton:

```markdown
# Brief: weekly price check
Trigger: Mondays 09:00.
Sources: the three store pages in the ledger (live reads only;
  search snippets are not evidence of price).
Deliverable: one line per product — price, change vs last week,
  link. Max 10 lines. No change = one line total: "no changes".
Boundaries: read-only. Never buy, never log in, never message
  a seller. If a page is unreachable, record it and move on.
```

## Grill-me before dispatch

Before any brief is sent, the dispatcher interrogates *itself* with five questions, and writes the answers into the brief:

1. What is the actual goal — not the task, the outcome behind it?
2. What is the single most likely misunderstanding?
3. What does acceptance evidence look like? (A file? A number? A screenshot?)
4. What are the failure modes, and what should happen in each?
5. What is the most tempting out-of-scope side task — and is it explicitly excluded?

Thirty seconds of this prevents the classic failure: a diligent agent doing the wrong thing thoroughly.

## Unattended-work rules

Work that runs with no human watching needs pre-answered questions:

- **Who triggers it, on which machine, following which file?** If any answer is "the chat history," it isn't ready — chat is not storage.
- **When no human answers:** permissions are arranged in advance; anything uncertain is **skipped and logged**, never blocked on. A job that waits forever for approval fails silently *and* holds the queue.
- **Where does the result go, and how would a failure be noticed?** Every job writes its outcome somewhere a human (or the morning briefing) will actually see it.
- **One-shot tasks self-delete.** A scheduled task created for a single run must remove itself after running. We learned this the hard way: a batch of "one-time" jobs set to a lazy default time fired together at midnight and filled the user's screen with windows. Now self-deletion is the last line of every one-shot script.

Delegate the work. Never delegate the judgment about what the work was.
