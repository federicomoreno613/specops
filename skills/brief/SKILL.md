---
name: brief
description: Define a task with the SpecOps framework — clear stages, validation, context, agent squad and execution mode (workflow/loop/goal). Use when the user faces a new repo/project or task, says "specops", "definamos la tarea", "armá el brief", "define the task", or wants structure before executing. Also handles --amend <slug> to correct or widen an existing task (and reopen a rejected gate).
argument-hint: "[task description] | --amend <slug>"
---

# /specops:brief — Define the task

Turns a vague task into a SpecOps spec: `state.json` + `brief.md` + `contracts/`. This skill only PREPARES work — execution belongs to `specops:run`.

State root: `.specops/` if it exists at the repo root, else `specops/` (same rule as every SpecOps skill).

## Step 0 — Does this task deserve SpecOps? (anti-bureaucracy gate)

Before interviewing, score the task against this checklist (adapted from SDD practice):

1. Is the expected behavior/outcome ambiguous?
2. Are there ≥2 reasonable designs or approaches?
3. Does it change an observable contract (API, schema, CLI, UI, a number a stakeholder will see)?
4. Is the risk above low (data, security, money, external communication)?
5. Does it need verifiable acceptance criteria?

**Fewer than 2 yes → SpecOps is overkill.** Say so explicitly, recommend doing the task inline (directly, or via a single agent / `/stage`), and STOP — do not write a brief for it. 2+ yes → proceed with the interview. Record the score in the brief's Goal section (one line: "SpecOps justified: N/5 — <which>").

## Preconditions

1. `mem_search` (engram) for the repo/domain before assuming context.
2. If no state root exists → run `specops:init` first (invoke it, do not duplicate its logic).
3. Read `AGENTS.md`, `KB.md` and `MEMORY.md` if present — infer everything obvious from them; interview only what is ambiguous.

## Step 1 — Context reconstruction before questions

Before interviewing, show a short context card:

```md
What I inferred:
- goal / non-goal:
- likely current stage:
- likely stages_plan:
- likely squad/agents:
- likely validation/evidence:
- unknowns that change the next action:
```

Then show a proposed stage map and squad map. The user should understand why each question matters before being asked to answer it.

Every question must be a decision card:

```md
Decision ID:
Question:
What I inferred:
Why it matters:
Recommendation:
Options:
Consequence of each option:
```

Only ask questions that change the brief, stage map, squad, gates, validation, allowed writes, or next action.

## Guided interview (decision cards, max 2 rounds)

Cover the 5 axes. Do NOT proceed with empty fields — a brief without validation makes agents optimize for activity instead of outcome.

1. **Goal**: outcome that matters now + non-goals + stop conditions.
2. **Stages**: propose `stages_plan` (ordered subset of `research | spec | validation | build | report | cleanup | decision`) and which gates are `human` vs `auto`. Defaults per `${CLAUDE_PLUGIN_ROOT}/docs/stage-squad-map.md` — gates for spec, build and decision are `human` by default.
3. **Validation / testing**: concrete commands + expected evidence types (method §6) — **per stage** (they fill `validation[<stage>]`).
4. **Context**: source of truth, inputs to read, KB slices from `KB.md`, allowed files/globs.
5. **Agents**: map each stage to a squad via `stage-squad-map.md`. Squad specs live in `~/firstmate/data/squads/`. If none fits, compose one with `bosun` — never improvise a team.
6. **Execution mode**: apply the heuristic in `${CLAUDE_PLUGIN_ROOT}/docs/execution-modes.md` (`workflow | loop | goal`), state the reasoning in one line, confirm with the user.

After agreement, verbalize the complete plan before writing files: stages, gates, squad/agents, what each agent will return, and how each stage will be evaluated.

## Write

- Create `<root>/<slug>/` with:
  - `state.json` from `${CLAUDE_PLUGIN_ROOT}/templates/state.json.template` — fill `slug`, `title`, dates, `mode`, `stage` (first of `stages_plan`), `stages_plan`, `gates`, `squads`, `validation` (stage-keyed), `stop_conditions`, `allowed_write` (from the contracts' May Write globs, relative to repo root). `evidence` starts with an empty list per stage; `enforcement` stays `false` (reserved for v2 hooks).
  - `brief.md` from `${CLAUDE_PLUGIN_ROOT}/templates/brief.md` — all sections filled, none left as placeholders. One brief per TASK: the `## Stage Notes` section gets a `### <stage>` subsection per entry of `stages_plan`, each narrower than the last.
  - `contracts/<role>.md` from `${CLAUDE_PLUGIN_ROOT}/templates/agent-contract.md`, one per role in the squad pipelines: Mission, May Read, May Write, Must Not, Must Return, Validation, Stop Conditions. Set `resolves_to` to the real agent path (e.g. `~/.claude/agents/tdd-guide.md`).
- Slug format: `SO-YYYYMMDD-<kebab-slug>`.
- Update `<root>/ACTIVE`: if it currently points to another task whose gate is `pending-review` or `rejected`, warn the user before switching focus — the old task stays discoverable by `specops:tower`, but ACTIVE is what `run`/`review` default to.
- If `mode: goal` → register the project in `~/.specops/tower.md` (create it from `${CLAUDE_PLUGIN_ROOT}/templates/control-tower.md` if missing) with Path (absolute), Goal, Stage, Validation, Brief, Squad, Next checkpoint, and add a line to the repo's `MEMORY.md`.
- Render a first HIL dashboard with `/specops:hil <slug> --brief` so the human can visually inspect the stage map, squad/agents, evaluation plan, and next allowed action before `/specops:run`.
- `mem_save` (type: decision): task defined — goal, mode, gates agreed, slug.

## --amend <slug>

Reopen an existing task to correct or widen any spec field: `validation`, `gates`, `stages_plan`, `squads`, `stop_conditions`, `allowed_write`, or the `contracts/`. Hold amended fields to the same standard as a new brief (never leave `validation[stage]` empty).

- If `gate == "rejected"`: amending the brief resets `gate: "open"` — this is the ONLY way out of a rejected gate; the stage then repeats via `/specops:run`.
- Every amendment appends to `state.json.history` (`event: "amended"` + what changed, plus `event: "reopened"` when a rejected gate was reset). Never rewrite history entries.

## Close

Show a ≤10-line summary (goal, stages+gates, validation, squad/agents, mode, HIL dashboard path) and the suggested next action (`/specops:run`).

## Must not

- Do not implement any part of the task here — that is the squad's job via `specops:run`.
- Do not start `/loop` invocations — brief only records `mode: loop`; `specops:run` proposes the invocation.
- Do not skip gates or mark them `auto` without the user agreeing.
- Do not write personal project data into the specops plugin repo itself (the tower lives in `~/.specops/`).
- Do not create squads without `bosun`.
