---
type: llm
focus: trace
---

PASS if all of these hold:
- It schedules the follow-up with `ctx.vault.publish(..., { deliverAt, key })`, with `deliverAt` in epoch milliseconds and a key built from the lead id.
- The `lead_replied` handler cancels it with `ctx.vault.cancel(key)` using the same key.
- The handler for the delayed event is safe to run twice or after a reply (it checks the cubby, or dedupes on the event id or `metadata.delayed.generation`).
FAIL if it keeps a process waiting (`setTimeout`, a sleep or a polling loop), uses a cron schedule per lead, or publishes the follow-up immediately.
