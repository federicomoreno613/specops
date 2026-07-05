---
name: tower
description: SpecOps multi-project control tower — P0/P1 status, pending gates, blockers and next checkpoints across all folders. Use for "¿en qué estoy?", "specops status", "tower", resuming a goal, or driving the folder-by-folder rollout.
argument-hint: "[promote <project> P0 | park <slug> | focus <project>]"
---

# /specops:tower — Portfolio view

The tower (`~/.specops/tower.md`) is a readable cache; each repo's `state.json` files are the truth. This skill refreshes the cache and renders the actionable picture.

## Steps

1. Read `~/.specops/tower.md`. If missing, create `~/.specops/` and instantiate the tower from `${CLAUDE_PLUGIN_ROOT}/templates/control-tower.md` (empty Priority Stack — it fills up via `specops:init`).
2. For each registered project (its `Path:` field — absolute repo path): resolve the state root (`.specops/` iff it exists, else `specops/`) and read **every** `<root>/*/state.json`, not just the ACTIVE one — a pending gate on a non-focused task must not disappear from the picture. From each state.json take stage/gate/mode/updated (machine truth); Goal and Next checkpoint come from the tower entry itself and the task's `brief.md` (prose truth). `ACTIVE` marks the focused task only. Projects whose paths no longer exist: flag as stale, do not delete without asking.
3. `mem_search "specops"` (engram) for recent cross-project activity worth surfacing.
4. Render, in this order:
   - **Gates waiting on a human** — every task in any project with `gate: pending-review` (→ `/specops:hil` then `/specops:review`) or `rejected` (→ `/specops:brief --amend`), regardless of ACTIVE. This is the #1 actionable.
   - Priority Stack P0/P1 with Stage + Next checkpoint per project.
   - Blockers (stop conditions that fired; `mem_search` type blocker).
   - Suggested next action per active project.

## Subcommands

- `promote <project> P0` — move a project up the Priority Stack.
- `park <slug>` — mark a task parked: append to its `state.json.history` (`event: "parked"`), note it in the tower. Parked tasks render greyed-out, not in the gates list.
- `focus <project>` — print the `cd` command and the single next allowed action for that project.

## Must not

- Never write project state into the specops plugin repo — the tower lives in `~/.specops/`, per-task state lives in each target repo.
- The tower never triggers execution by itself; it points to `/specops:run` / `/specops:review`, the user decides.
