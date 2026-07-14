---
type: objective
id: {{OBJECTIVE_ID}}          # O-001, O-002, ...
status: active                 # active | superseded
supersedes: {{PRIOR_ID_OR_NONE}}
created: {{ISO_DATE}}
updated: {{ISO_DATE}}
---

<!--
  The objective lives INSIDE the KB (nested crypt). It links to the domain/
  concepts that make it real, and it OWNS the feature list: as the objective is
  refined iteratively, it writes/updates features in ./features/.
  A pivot never erases a prior objective — it sets status: superseded and adds a new file.
-->

# {{OBJECTIVE_ONE_LINE}}

## Why this objective

{{WHY_IT_MATTERS_NOW}}

## Desired outcome (observable)

- **For whom:** {{AUDIENCE}}
- **Observable change:** {{WHAT_A_HUMAN_WOULD_SEE}}
- **Not optimizing yet:** {{EXPLICIT_NON_GOALS}}

## Success at project level

{{ONE_PARAGRAPH_WHAT_DONE_LOOKS_LIKE}}

## Features (the pieces of this objective)

Each feature is a concept in `./features/`. The objective owns this list.

| Feature | Status | Sustained by (domain concepts) |
| --- | --- | --- |
| [{{FEATURE}}](features/{{FEATURE}}.md) | `exists \| partial \| missing` | [{{CONCEPT}}](../domain/{{CONCEPT}}.md) |

Status: `exists` (built + verifiable), `partial` (present but incomplete/stubbed), `missing` (not built).

## Revisions

| Revision | Objective | Why | Effective | Supersedes |
| --- | --- | --- | --- | --- |
| {{OBJECTIVE_ID}} | {{OBJECTIVE_ONE_LINE}} | {{REASON}} | {{ISO_DATE}} | {{PRIOR_ID_OR_NONE}} |
