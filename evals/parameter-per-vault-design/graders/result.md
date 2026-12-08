---
type: llm
focus: trace
---

PASS if all of these hold:
- design.md's Parameters lists the threshold as a declared workflow parameter set per vault (setBy vault), with 70 as its default.
- The threshold is compared somewhere a parameter can be read (a code step or transform, then a gate on its result), not in the edge `when` gate directly.
- The Slack connection is chosen by a parameter, and design.md says that access to the connections it may name is granted by hand (ROC does not grant it).
FAIL if it declares a secret parameter, keeps the threshold as a hard-coded constant, or compares `$params` inside an edge gate.
