---
name: remind-later
description: An agent that follows up a day later uses a delayed publish with a key, safe to deliver twice.
tags: [develop]
max_turns: 20
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Our lead agent handles `lead_created` events (payload `{ "leadId": "…" }`)
and stores leads in its `leads` cubby. Add a follow-up: 24 hours after a lead
is created, if nobody has replied yet, publish `lead_follow_up` with the lead
id. If a `lead_replied` event comes in first, the follow-up shouldn't happen.
We use agent-sdk 5.15. The repo isn't here: show me the handler code.
