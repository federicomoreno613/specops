---
type: plan
objective: {{OBJECTIVE_ID}}
updated: {{ISO_DATE}}
---

<!--
  The plan is a GRAPH of contracts, not a linear document. It orders features by
  dependency, assigns an agent and a gate to each, and points to one contract per
  feature. Each contract is executable and validated in ISOLATION (microservice).
  Built/updated by specops:plan.
-->

# Roadmap — {{OBJECTIVE_ID}}

One row per feature. Order by dependency and uncertainty, not calendar.

| # | Feature | Contract | Depends on | Agent | Gate | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [{{FEATURE}}](../objective/features/{{FEATURE}}.md) | [{{CONTRACT}}](contracts/{{CONTRACT}}.md) | — | `implementer` | `human \| auto` | `open` |

Agent vocabulary (from the role set): `explorer | documentator | planner | implementer | tester-reviewer`.
Gate vocabulary: `human` (needs your verdict) | `auto` (gatekeeper verifies, promotes if pass).
Status vocabulary: `open | running | passed | rejected | blocked`.

## Edge map (how the pieces fit)

Declare every shared border between features. This is what "validate that each
piece fits" checks — the contract on each side must agree on the edge.

| Producer feature | Emits | Consumer feature | Consumes |
| --- | --- | --- | --- |
| {{FEATURE_A}} | {{EVENT_OR_DATA}} | {{FEATURE_B}} | {{SAME_EVENT_OR_DATA}} |

## Frozen for this objective

Anything here is off-limits to every contract unless a new plan revision unfreezes it:

- {{FROZEN_ITEM}} — {{WHY_FROZEN}}
