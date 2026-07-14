---
type: contract
id: {{CONTRACT_ID}}            # C-<slug>
feature: {{FEATURE_ID}}
kind: build                    # build (feature is missing/partial) | verify (feature exists, prove it holds)
agent: implementer             # explorer | documentator | planner | implementer | tester-reviewer
gate: human                    # human | auto
status: open                   # open | running | passed | rejected | blocked
---

<!--
  One contract = one feature, executable and validated in ISOLATION.
  This IS the execution handoff. No separate brief. Inspired by Multi-SDD-Team
  role contracts (constrained permissions per agent) + SpecOps evidence gate.

  TWO KINDS:
  - kind: build  → the feature is `missing` or `partial`. Output is the code it writes.
  - kind: verify → the feature already `exists`. Output is only a new test/evidence
    file (+ evidence dir); the point is to PROVE the claim holds, not to build.
    In verify contracts, agent is usually tester-reviewer and the product code is Frozen.

  The candidate work may write ONLY the "Output" paths; everything else is frozen.
  LINK RULE: wrap any target containing () [] or spaces in angle brackets:
  [espera](<../../../app/(app)/match/[id]/espera/page.tsx>).
-->

# {{CONTRACT_ID}} — {{FEATURE_TITLE}}

## Input (may read)

- [{{CONCEPT_OR_FILE}}]({{PATH}}) — {{WHY}}

## Output (may write — nothing outside this list)

<!-- build: the code paths + a test. verify: ONLY a test/evidence file. -->

- `{{WRITABLE_PATH}}` — {{EXPECTED_CHANGE}}

## Frozen (must NOT touch)

- {{FROZEN_PATH_OR_ASSET}} — {{WHY}}

## Fit validation (does this piece close on its own?)

The check that this feature is done AND still fits the graph. Must be reproducible.

- **Test:** `{{COMMAND}}` → PASS when {{PASS_CONDITION}}; FAIL when {{FAIL_CONDITION}}.
- **Manual (if any):** {{HUMAN_PROCEDURE}}.
- **Must-not-regress:** {{GUARDRAILS}}.

## Edges (contract with neighbor features)

- **Consumes:** {{INPUT_FROM_NEIGHBOR}} — provided by [{{NEIGHBOR_CONTRACT}}](  {{NEIGHBOR_CONTRACT}}.md).
- **Emits:** {{OUTPUT_FOR_NEIGHBOR}} — consumed by [{{NEIGHBOR_CONTRACT_2}}]({{NEIGHBOR_CONTRACT_2}}.md).

If an edge's shape changes, both contracts are stale until re-agreed.

## Execution handoff

- **Executor:** {{AGENT}} (review with `code-reviewer`/`specops-gatekeeper` before closing).
- **Budget / stop conditions:** {{BUDGET}}; stop if the objective/evaluator must change, if a frozen path must change, or if external/destructive/production action appears.
- **Evidence path:** `evidence/{{CONTRACT_ID}}/` (create when the first artifact exists).

## Result

| Run | Proposal | Result vs. before | Guardrails | Verdict | Evidence |
| --- | --- | --- | --- | --- | --- |
| E-000 | Baseline | — | — | baseline | {{BASELINE_REF}} |

## Human decision (only when gate: human)

- **Decision ID:** {{ID_OR_PENDING}}
- **Evidence summary:** {{SUMMARY}}
- **Recommendation:** {{REC}}
- **Options and consequences:** {{OPTIONS}}
- **Verdict:** `accept | revise | reject | pivot | park` ({{PENDING}})
- **Recorded in:** [../../log.md](../../log.md)
