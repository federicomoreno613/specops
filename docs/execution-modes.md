# Execution Modes

Every SpecOps brief declares how the work will execute. Pick the cheapest mode that fits.

| Mode | When | Executes via | State persists in |
| --- | --- | --- | --- |
| **workflow** | One bounded stage, decomposable into a deterministic pipeline (chain / fan-out), fits in a single session | `/stage` or the Workflow tool, with contracts injected into every role's prompt | `state.json` + `evidence/` |
| **loop** | Recurring or polling work: babysit CI, monitor a condition, retry until X passes | `/loop <interval> "<specops-aware prompt>"` that appends to `evidence/loop-log.md` and respects stop conditions | `evidence/loop-log.md` |
| **goal** | Multi-session, multi-stage objective that must survive any single run | Control tower (`~/.specops/tower.md`) + `MEMORY.md` + engram; each session resumes via `specops:tower` and executes the current stage as a workflow | tower + `state.json` per child task |

## Tie-breakers

- Has an end date and a clear pipeline → **workflow**.
- The question is "is X done yet?" asked repeatedly over time → **loop**.
- You will close the laptop and resume tomorrow, possibly in another folder → **goal**.

## Textual signals

- "implementá X" / "implement X" → workflow.
- "vigilá / mantené / hasta que…" / "watch / keep / until…" → loop.
- "quiero que este repo llegue a Y" / "get this repo to Y" → goal.

## Composition

A **goal** CONTAINS workflows (one per stage) and may contain loops (e.g. a CI-babysit loop during build). A **loop** iteration should be small enough to be a single-shot; if an iteration needs a squad, the task is probably a workflow triggered repeatedly — reconsider.
