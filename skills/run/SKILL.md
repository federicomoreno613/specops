---
name: run
description: Execute the current stage of the active SpecOps task by dispatching its squad with contracts injected. Delegates to /stage or the Workflow tool per the task's execution mode (workflow/loop/goal). Use for "specops run", "ejecutá la etapa", "corré la tarea".
argument-hint: "[slug] (default: ACTIVE pointer in the state root)"
---

# /specops:run — Execute the current stage

Resolve the state root first: `.specops/` if it exists at the repo root, else `specops/` (same rule as every SpecOps skill). Read `<root>/<slug>/state.json` — slug from the argument or `<root>/ACTIVE`. This skill NEVER implements the task directly — the squad does, under contract.

## Guards (strict order — refuse loudly, explain how to unblock)

1. `gate == "pending-review"` → REFUSE: "the gate on '<slug>' is pending review; run /specops:review".
2. `gate == "rejected"` → REFUSE: "stage '<stage>' was rejected at review; amend the brief with /specops:brief --amend <slug> (which reopens the gate) before re-running".
3. `gate == "closed"` → REFUSE: the task is complete; a new task needs a new brief.
4. `validation[stage]` empty in state.json → REFUSE: a stage without validation criteria is not dispatchable; point to `/specops:brief --amend <slug>`.

## Dispatch by mode

Before dispatching, record the baseline: append to history `{event: "dispatched", ref: <git rev-parse HEAD>, branch: <git branch --show-current>}` — the scope check needs it.

Before dispatching any agent or squad, verbalize the execution plan in the chat:

- current stage and gate;
- squad/agent names that will do the work;
- each contract's Mission, May Read, May Write, Must Return, Validation, and Stop Conditions;
- evaluation criteria for this stage;
- evidence expected before promotion;
- next human gate, if any.

If any contract, validation criteria, or allowed write scope is missing, stop and send the user to `/specops:brief --amend <slug>`. Agents do the work, but only after the human can see who they are, what they will do, and how their output will be evaluated.

### workflow (default)

- **Gate-only stage** (`squads[stage]` is `"none"` or absent — e.g. `decision`): dispatch no squad. Compile the decision materials (options, prior-stage evidence, trade-offs, a recommendation) into `<root>/<slug>/evidence/<date>-decision-memo.md` — the one artifact run may author itself — then go to stage close. The gate IS the stage.
- **Single-agent stage** (e.g. `cleanup` → refactor-cleaner): dispatch that agent single-shot with the contract injected.
- Otherwise: if the current task stage matches a stage declared in the repo's `## Stages` (AGENTS.md) → delegate to the global `/stage <stage>` command (it resolves squad + KB slices + delivery mode). If the stage is task-specific → resolve `squads[stage]` in `~/firstmate/data/squads/<squad>.md` and dispatch its pipeline directly via the Workflow tool. If neither `/stage` nor the squad spec exists on this machine, dispatch the roles named in `contracts/` directly via the Workflow tool (see README Requirements).
- In ALL cases with agents, inject into every role's prompt:
  - its `contracts/<role>.md` verbatim, under a heading `CONTRACT (binding)`;
  - the KB slices named in the brief;
  - the task's stop conditions.
- Delivery mode per the brief (`scout | local-only | direct-PR | no-mistakes`).

### loop

- Compose the exact `/loop` invocation: interval + a specops-aware prompt that (a) performs one iteration, (b) appends the outcome to `<root>/<slug>/evidence/loop-log.md`, (c) checks the stop conditions and exits the loop if one fires, (d) on exit — stop condition or success condition met — records the exit reason as the final loop-log entry and tells the user to run `/specops:run <slug>` to close the stage.
- PROPOSE the invocation to the user — never start a loop without confirmation.
- When run is invoked on a task whose loop already exited: skip dispatch, treat `loop-log.md` as the stage's evidence and go straight to stage close.

### goal

- Update `~/.specops/tower.md` (Stage + Next checkpoint) and the repo's `MEMORY.md`.
- Execute the current stage as a **workflow** (above). The goal persists across sessions via tower + engram; resume with `specops:tower`.

## Stage close (after the squad returns)

1. Collect evidence into `<root>/<slug>/evidence/` (test output, diffs, reports from the agents) and list the files in `state.json.evidence[stage]`.
2. **Scope check**: union of `git diff --name-only <dispatched ref>..HEAD` and `git status --porcelain`, compared against `allowed_write` (state-root files always allowed). Any file outside scope → record it in `evidence/scope-violations.md`, flag it in the summary. Do not silently accept it.
3. If a stop condition fired during the run → stop everything, `mem_save` (type: blocker), report what fired and what human decision is missing.
4. **Evidence guard**: if `evidence[stage]` is still empty, the gate stays `open` — report that the stage closed without evidence and must re-run after producing some. Do NOT set `pending-review`, do NOT launch the gatekeeper.
5. Gate handling:
   - `gates[stage] == "human"` → set `gate: "pending-review"`, append to history, render `/specops:hil <slug> --review`, then tell the user to run `/specops:review`.
   - `gates[stage] == "auto"` → launch the `specops-gatekeeper` agent; if every `validation[stage]` criterion passes AND the next stage's notes in `brief.md` are present and narrower (method §8) → promote automatically: advance `stage` to the next in `stages_plan`, reset `gate: "open"`, history++, `mem_save` (type: progress). If anything fails → gate stays `open` with caveats reported.
   - **Last stage of `stages_plan`** (auto path): do not advance — set `gate: "closed"`, append history event `completed`, clear `<root>/ACTIVE` if it points to this slug, mark the tower entry Done if registered, `mem_save` (type: milestone).
6. Update the `updated` timestamp.

## Must not

- Do not edit files of the task yourself; only the dispatched squad writes, inside its contracts. (Exception: the decision memo of a gate-only stage.)
- Do not bypass a guard because the user seems in a hurry — an explicit verdict via `/specops:review` (or `--amend` for rejected gates) is the only unlock.
- Do not start `/loop` invocations without user confirmation.
