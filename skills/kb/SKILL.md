---
name: kb
description: Build the project knowledge base as an OKF-style bundle by reading the repo and guiding the user with questions. Documents what the system ALREADY does (grounded in real code) as linked concept files under .specops/domain/. Use for "specops kb", "engrosá el KB", "documentá el dominio", or to onboard a repo before defining an objective.
argument-hint: "[repo path or domain area to focus] (default: cwd, all areas)"
---

# /specops:kb — Build the knowledge base (layer 1 of 3)

SpecOps v2 is one nested knowledge graph. This skill builds the **outer crypt**:
`.specops/domain/` — one concept file per real part of the system. The objective
(layer 2) and plan (layer 3) live inside this same bundle and link back here.

You document **what exists**, read from the code, plus what the user tells you is
missing. You never invent behavior. Unknown stays "unknown".

## Root rule

1. If `.specops/` exists, detect its shape (see next section) before writing.
2. Else create `.specops/`. Never create a second root.
3. Verify the target is a git repo; if not, report and offer `git init` (do not run without approval).

## Step 0 — Detect v1 vs. v2 and migrate if needed

A `.specops/` may be the **v1 stage-model** (this repo's older layout) or the **v2
graph** this skill builds. Detect v1 by any of:

- a `stages/` directory, or
- `index.md` starting with YAML frontmatter (`type: specops-project`), or
- `state.json` / `brief.md` / `kanban.md` under the root.

The v2 bundle instead has `domain/`, `objective/`, `plan/`, and an `index.md` with
**no** frontmatter.

If v1 is detected:

1. **Stop and tell the user** you found a v1 SpecOps layout and that v2 is a
   different, non-destructive model. Ask for one explicit go-ahead before changing anything.
2. On approval, back it up: copy `.specops/` to `.specops-v1-backup/` (never delete
   the original outright).
3. **Carry over, don't discard.** Map v1 → v2:
   - v1 objective/roadmap → seed `objective/O-001.md` and its features;
   - each v1 `stage.md` → a `plan/contracts/C-<slug>.md` (a stuck `framing` stage
     usually becomes a `build` contract);
   - keep `log.md` as-is (append one migration entry).
4. Remove the v1-only files from the live `.specops/` (`stages/`, `state.json`,
   `brief.md`, `kanban.md`) once their content is carried into the graph; the backup
   retains full history.

If v2 is detected, extend it in place. If empty/new, build fresh.

## Step 1 — Instantiate the bundle skeleton

If missing, create from templates:

- `<root>/index.md` from `${CLAUDE_PLUGIN_ROOT}/templates/kb-index.md` (bundle portada, NO frontmatter).
- `<root>/log.md` from `${CLAUDE_PLUGIN_ROOT}/templates/project-log.md`.
- `<root>/domain/` directory.

Do not create `objective/` or `plan/` here — those are layers 2 and 3.

## Step 2 — Discover the domain from real code

Before asking the user anything, read the repo to find the natural concepts:

- module/feature directories (`lib/*`, `src/*`, `packages/*`);
- data model (migrations, schema files, ORM models) → each entity is a candidate concept;
- user-facing surfaces (routes/pages/endpoints);
- `README`, `AGENTS.md`, `CLAUDE.md`, manifests, tests.

Produce a proposed concept list grounded in paths that actually exist. Group by
cohesion, not by file type (one concept = one coherent piece of the domain, e.g.
"matching", "embeddings", "handshake" — not "all .ts files").

## Step 3 — Guide the user with questions (only the ambiguous)

Infer everything you can from code. Ask the user ONLY what code cannot answer:

- which concepts matter for where the project is going (prune the list);
- behavior that is intended but not yet built (so it is recorded as an open question, not invented);
- the source of truth when two files disagree.

Keep it to a short interview. Prefer confirming an inferred list over open questions.

## Step 4 — Write one concept file per piece

For each confirmed concept, instantiate `${CLAUDE_PLUGIN_ROOT}/templates/kb-concept.md`
as `<root>/domain/<concept>.md`. Fill from the code:

- `# How it works today` — plain description of **current** behavior only.
- `# Schema` — real tables/types and the migration/file that owns them.
- real file links (relative paths into the repo; never copy file contents).
- `# Links` — cross-link concepts that feed each other (OKF markdown links).
- `# Open questions` — anything unverified or intended-but-missing.

Rules (OKF conformance):

- Every concept file has YAML frontmatter with a non-empty `type: concept`.
- Links are plain markdown; a broken link never invalidates the bundle.
- Concept ID is the path minus `.md` (`domain/matching`). Keep slugs stable.
- A concept usually spans several files: put the single most representative one in
  `anchor:` and list the whole set under `# Files`.
- **Link escaping:** a real path containing `(`, `)`, `[`, `]`, or a space breaks
  markdown link syntax — wrap the target in angle brackets, e.g.
  `[espera](<../../app/(app)/match/[id]/espera/page.tsx>)`. This is common in
  Next.js App Router repos. Targets without those characters need no wrapping.

## Step 5 — Update the bundle index

Fill the **Domain** table in `<root>/index.md` with one row per concept written,
its role, and its primary real file. Leave the Objective/Plan sections as stubs
pointing to the next skills.

Append to `<root>/log.md` only if this run established or changed the project's
framing (not for routine documentation).

## Close

Return:

1. root chosen and whether the bundle was created or extended;
2. list of concept files written, each with its primary real file;
3. open questions surfaced (intended-but-missing behavior);
4. next action: `/specops:objetivo` to define what we want on top of this KB.

## Must not

- Do not invent behavior the code does not show; record it as an open question.
- Do not copy source contents into concept files; link to real paths.
- Do not create `objective/` or `plan/` (those are layers 2 and 3).
- Do not write target-project state into the SpecOps plugin repo.
