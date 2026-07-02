---
name: review
description: SpecOps human review gate — verifies evidence against the brief's validation criteria, generates the decision sheet and records the verdict. The ONLY path to promote a stage with a human gate. Use for "specops review", "revisá el gate", "aprobá la etapa".
argument-hint: "[slug] (default: ACTIVE pointer in the state root)"
---

# /specops:review — Close the gate

Humans review decisions, not artifacts. This skill pre-digests the evidence so the verdict takes 5-15 minutes.

Resolve the state root first: `.specops/` if it exists at the repo root, else `specops/`. All paths below are relative to `<root>/<slug>/`.

## Steps

1. Read `state.json`. If `gate != "pending-review"`, say so and exit (nothing to review; a `rejected` gate reopens only via `/specops:brief --amend`).
2. Launch the `specops-gatekeeper` agent (read-only) on the task directory: it contrasts every criterion in `validation[stage]` against the actual evidence in `evidence[stage]`, re-running verification commands instead of trusting pasted logs. Output: a pass/fail matrix + caveats + missing evidence that would change the verdict.
3. Generate `reviews/<date>-<stage>.md` from `${CLAUDE_PLUGIN_ROOT}/templates/human-review.md`, pre-populated with the gatekeeper matrix as ITEM rows and the scope-check result if present.
4. AskUserQuestion: verdict (`approved` / `approved-with-changes` / `rejected` / `needs evidence`) + item-by-item decisions where they exist.
5. Record the verdict in the review sheet frontmatter AND in `state.json` (verdicts are history events; `gate` only ever holds `open | pending-review | rejected | closed`):
   - `approved` / `approved-with-changes` → **promotion**: check method §8 first — the incoming stage's notes in `brief.md` (its `### <stage>` subsection) must exist and be narrower than the closing stage's; write or narrow them now if needed (with changes → copy the requested changes there as caveats). Then advance `stage` to the next in `stages_plan`, `gate: "open"`, history++.
   - `approved` on the **last stage** of `stages_plan` → task complete: `gate: "closed"`, history event `completed`, clear `<root>/ACTIVE` if it points to this slug, mark the tower entry Done if registered, `mem_save` (type: milestone).
   - `rejected` → `gate: "rejected"`, history++; the stage repeats with a corrected brief — the ONLY way out is `/specops:brief --amend <slug>`, which reopens the gate.
   - `needs evidence` → no verdict recorded; gate stays `pending-review`; report exactly which evidence is missing.
6. `mem_save` (type: decision): verdict + reasons. If a promotion happened, also `mem_save` (type: milestone).
7. If the task is registered in `~/.specops/tower.md` (goal mode), refresh its Stage/Next checkpoint.

## Hard rules

- No verdict without an explicit user answer — silence or ambiguity keeps the gate at `pending-review`.
- Empty `evidence[stage]` → the only offerable verdicts are `rejected` or `needs evidence`; promotion is off the table.
- The gatekeeper reports; the human decides. Never auto-approve a `human` gate.
