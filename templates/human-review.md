---
task: SO-YYYYMMDD-<slug>
stage: <stage>
verdict: pending
date: YYYY-MM-DD
hil_dashboard: reviews/YYYY-MM-DD-<stage>-hil.html
---

# Human Review — <project>

This sheet records the human verdict. Review the HIL dashboard first; it exists so the human does not need to read every artifact or infer why a question matters.

Dashboard:

```md
<root>/<slug>/reviews/YYYY-MM-DD-<stage>-hil.html
```

## Context Card

- Task:
- Current stage:
- Gate:
- Mode:
- What SpecOps is about to do:
- What decision is needed now:
- Next allowed action:

## Stage Map

| Stage | Status | Gate | Squad / agent | Expected output | Evaluation |
| --- | --- | --- | --- | --- | --- |
| research | done/current/future/blocked | auto/human | | | |
| spec | done/current/future/blocked | auto/human | | | |
| build | done/current/future/blocked | auto/human | | | |
| validation | done/current/future/blocked | auto/human | | | |
| report | done/current/future/blocked | auto/human | | | |

## Squad / Agents

SpecOps does not do the project work. The agents below do the work via `specops:run`, under contracts.

| Stage | Agent or squad | Mission | May read | May write | Must return | Evaluated by |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Evidence Check

| Criterion | Evidence cited | Pass/fail | Caveat | What would change the verdict |
| --- | --- | --- | --- | --- |
| | | | | |

## Decision Cards

Each question below must explain the inferred context, why it matters, the recommended default, and the consequence of each option.

### D1 — <decision question>

- What I inferred:
- Why it matters:
- Recommendation:
- Options:
  - `approved` → promote if this is not the final stage.
  - `approved-with-changes` → promote and carry caveats into the next stage.
  - `needs-evidence` → keep gate pending and name missing evidence.
  - `rejected` → stage repeats after `/specops:brief --amend <slug>`.
- Human answer:

```md

```

## Verdict

Choose one canonical token:

- [ ] `approved` — promote to next stage, or close if this is the last stage.
- [ ] `approved-with-changes` — promote; changes are carried as caveats into next stage notes.
- [ ] `rejected` — stage repeats with a corrected brief (`/specops:brief --amend <slug>`).
- [ ] `needs-evidence` — no verdict recorded; gate stays `pending-review`.

Reason in one sentence:

```md

```

## Next Allowed Action

- [ ] `/specops:run <slug>`
- [ ] `/specops:brief --amend <slug>`
- [ ] collect missing evidence
- [ ] stop / park

## Notes / Changes Requested

```md

```
