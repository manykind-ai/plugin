---
name: parameter-per-vault-design
description: A threshold each customer sets becomes a declared vault parameter in design.md, not a secret or a constant.
tags: [design]
max_turns: 20
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Our lead scoring workflow drops leads under a score of 70. Each customer that
connects it should be able to pick their own threshold, and pick which Slack
connection the hot leads are posted to. We're on `@manykind-ai/agent-sdk`
5.16.0. The code isn't checked out here; this is our design.md. Write it to
./design.md and update it.

```markdown
# Lead scoring: design

## Steps

1. trigger: new lead from the CRM.
2. score (model): 0-100.
3. gate (edge `when`): score >= 70.
4. post (action): Slack, connection `cn_sales`.

## Parameters

None.
```
