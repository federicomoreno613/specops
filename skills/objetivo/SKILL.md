---
name: objetivo
description: Define the project objective iteratively and, as it sharpens, write the features that compose it as verifiable concepts inside the KB. The objective lives inside the .specops/ bundle and links to the domain concepts that make it real. Use for "specops objetivo", "definamos el objetivo", "qué queremos lograr", or after specops:kb.
argument-hint: "[goal or direction] (optional; the skill refines it with you)"
---

# /specops:objetivo — Define the objective, write the features (layer 2 of 3)

The objective is a **crypt inside the crypt**: it lives in `.specops/objective/`,
inside the KB bundle, and it OWNS the feature list. As you refine the objective
with the user, you write each feature as a verifiable concept in
`objective/features/`, linked back to the `domain/` concepts that sustain it.

Requires layer 1: run `/specops:kb` first if `<root>/domain/` is empty.

## Step 1 — Reorient from the KB

Read `<root>/index.md`, the `domain/*.md` concepts, and any existing
`objective/*.md`. The KB is your ground truth for what already exists — use it so
features are labeled honestly (`exists | partial | missing`) instead of guessed.

## Step 2 — Refine the objective iteratively

An objective is a hypothesis about value, not a task list. Work with the user to state:

- **why it matters now** (grounded in the KB and the repo);
- **desired observable outcome** — what a human would actually see;
- **audience** and explicit **non-goals** ("not optimizing yet");
- **project-level success** in one honest paragraph.

Ask at most a couple of rounds; infer from the KB, confirm rather than interrogate.
This skill is iterative by design: it can run many times, each pass sharpening the
objective and adjusting features without breaking prior work.

Write/refresh `<root>/objective/<O-id>.md` from
`${CLAUDE_PLUGIN_ROOT}/templates/kb-objective.md`.

## Step 3 — Write the features the objective implies

This is the core move: **defining the objective produces the features.** Decompose
the objective into the smallest independently verifiable pieces. For each, write
`<root>/objective/features/F-<slug>.md` from
`${CLAUDE_PLUGIN_ROOT}/templates/kb-feature.md` with:

- `# What it is` — one paragraph;
- `# Verifiable claim` in `given → then` shape (checkable by test or human procedure);
- `# State today` — honest `exists | partial | missing` with evidence from the KB;
- `# Edges` — what it consumes from / emits to neighbor features (the seams that
  layer 3 will turn into contracts).

Label status from the KB and code, not optimism. A stubbed piece is `partial`,
not `exists` (e.g. a demo shortcut still present ⇒ `partial`).

## Step 4 — Keep the objective's feature table current

Update the `## Features` table in `<root>/objective/<O-id>.md` and the **Objective**
section of `<root>/index.md` so every feature appears once with its status and the
domain concepts that sustain it.

## Pivot protocol (objective changes)

Objectives may change; history may not be erased.

1. Stop before rewriting a prior objective file.
2. Present old objective, new evidence, proposed objective, what carries over, and
   which features are affected.
3. Get explicit human approval.
4. Append the decision to `<root>/log.md`.
5. Create a new `objective/O-00N.md` (`status: active`); set the old one
   `status: superseded` and record it in the revisions table. Never delete it.
6. Re-point `<root>/index.md` to the new objective.

## Close

Return:

1. current objective id and one-line;
2. feature files written/updated, each with `exists | partial | missing` and why;
3. the seams (edges) between features that the plan will contract;
4. one human decision if the objective itself needs a verdict, else none;
5. next action: `/specops:plan` to contract and sequence the features.

## Must not

- Do not write execution details (how to build) here — that is the contract in layer 3.
- Do not mark a feature `exists` while a stub/shortcut still stands in for it.
- Do not overwrite a superseded objective; nest a new revision.
- Do not implement code from this skill.
