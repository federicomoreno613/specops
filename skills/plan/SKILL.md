---
name: plan
description: Turn the objective's features into a graph of executable contracts — one contract per feature with input/output/frozen/fit-validation and an assigned agent — plus a dependency-ordered roadmap. Each contract is buildable and validated in isolation (microservice). Use for "specops plan", "armá el plan", "contratos entre features", or after specops:objetivo.
argument-hint: "[feature id to (re)contract] (default: all ready features)"
---

# /specops:plan — Contract and sequence the features (layer 3 of 3)

The plan is the innermost layer of the same bundle: `.specops/plan/`. It is a
**graph of contracts**, not a linear document. For each feature the objective
declared, you write one contract that makes it **executable and validated in
isolation** — like a microservice — and a roadmap that orders them by dependency.

Requires layer 2: run `/specops:objetivo` first if `<root>/objective/features/` is empty.

## Step 1 — Reorient from objective + KB

Read `<root>/objective/<O-id>.md`, its `features/*.md`, and the `domain/*.md`
concepts each feature is sustained by. The feature `Edges` sections are the seams
you will turn into contract edges. Verify that the real paths features reference
still exist.

## Step 2 — Write one contract per feature

Choose the contract **kind** from the feature's status:

- `missing` or `partial` → `kind: build`. Output is the code paths it writes (minimal set) plus a test. Agent is usually `implementer`.
- `exists` → `kind: verify`. The feature is already built; the contract only **proves the claim holds**. Output is ONLY a new test/evidence file — the product code is Frozen. Agent is usually `tester-reviewer`. Do not force a build-shaped Output onto a feature that already works.

For each feature (start with `missing`/`partial` ones and those unblocked by
dependencies), instantiate `${CLAUDE_PLUGIN_ROOT}/templates/plan-contract.md` as
`<root>/plan/contracts/C-<slug>.md`:

- **Input (may read):** domain concepts + real files the work needs.
- **Output (may write):** the exact, minimal set of writable paths — nothing else.
- **Frozen (must not touch):** objective, evaluator/fixtures, schema/RLS, and any
  file the feature must not change.
- **Fit validation:** a reproducible test command (+ optional human procedure) with
  explicit PASS/FAIL conditions, plus must-not-regress guardrails. This is how the
  piece proves it closes on its own AND still fits the graph.
- **Edges:** what it consumes from / emits to neighbor contracts, by name.
- **Agent + gate:** assign one role (`explorer | documentator | planner |
  implementer | tester-reviewer`) and a gate (`human | auto`).

A contract is the execution handoff. Do not create a separate brief.

**Link escaping:** wrap any file path containing `(`, `)`, `[`, `]`, or a space in
angle brackets, e.g. `[espera](<../../../app/(app)/match/[id]/espera/page.tsx>)`.
Common in Next.js App Router repos.

## Step 3 — Build the roadmap and edge map

Instantiate `${CLAUDE_PLUGIN_ROOT}/templates/plan-roadmap.md` as
`<root>/plan/roadmap.md`:

- one row per feature/contract, ordered by dependency and uncertainty (not calendar);
- the **edge map**: every producer→consumer seam, with the emitted/consumed data
  named identically on both sides. If the two contracts disagree on an edge, mark
  both `blocked` until re-agreed — this is the "validate that each piece fits" check.
- the **frozen** list for the whole objective.

## Step 4 — Choose gates

Default `auto` for reversible, well-bounded, test-covered contracts. Require
`human` when the contract touches: the objective/evaluator, materially different
permissions, external/production/destructive/sensitive/costly scope, or a declared
result decision. Keep at most one human decision surfaced at a time in `index.md`.

## Step 5 — Update the bundle index

Fill the **Plan** table in `<root>/index.md` with one row per contract (feature,
agent, gate, status `open`). Append a decision to `<root>/log.md` only if the plan
changed the evaluation protocol or froze/unfroze something meaningful.

## Close

Return:

1. contracts written, each with feature, agent, gate, and its fit-validation command;
2. the roadmap order and the edge map (which pieces depend on which);
3. any edges where two contracts disagree (blocked until re-agreed);
4. the first contract ready to execute and whether its gate is `human` or `auto`;
5. next action: execute a contract (main agent or assigned role), collect evidence
   under `plan/contracts/evidence/<C-id>/`, then verify with `specops-gatekeeper`.

## Must not

- Do not widen a contract's Output beyond the minimal writable set.
- Do not let a contract edit the objective, evaluator, or another feature's frozen files.
- Do not execute the build from this skill; it prepares and sequences contracts.
- Do not create parallel plan documents (`ROADMAP.md`, briefs); the graph lives here.
