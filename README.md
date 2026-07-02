# SpecOps

SpecOps is a lightweight operating system for working with AI agents without losing control of the work.

It turns vague tasks into:

- clear goals;
- stage-specific briefs;
- human review gates;
- agent contracts;
- validation evidence;
- small executable checkpoints.

The point is simple: agents should not just "do work". They should work from a spec, return evidence, and wait at the right gates.

## Why This Exists

AI coding and research agents make it easy to move fast in the wrong direction. SpecOps adds a thin layer of structure before execution:

```md
Goal
+ Stage
+ Validation
+ Brief
+ Agent contracts
+ Human-in-the-loop gate
+ Evidence
```

Use it when a project has too many open loops, unclear validation, or multiple agents/tools involved.

## Core Idea

Every meaningful project should answer:

```md
Project:
Stage:
Goal:
Validation:
Brief:
Agent squad:
Contracts:
Human review:
Next checkpoint:
Stop conditions:
```

If those fields are unclear, the next step is not implementation. The next step is a better spec.

## Repo Contents

- `docs/specops-method.md` — the method.
- `docs/execution-modes.md` — workflow vs loop vs goal heuristic.
- `docs/stage-squad-map.md` — default stage → squad mapping.
- `templates/control-tower.md` — portfolio/project dashboard.
- `templates/brief.md` — one-stage work brief.
- `templates/agent-contract.md` — contract for a single agent.
- `templates/human-review.md` — human-in-the-loop approval sheet.
- `templates/kanban.md` — simple Markdown board.
- `templates/state.json.template` — per-task state machine.
- `skills/` + `agents/` — the Claude Code plugin (see below).
- `examples/minimal-commercial-system.md` — sanitized example of turning a website into a small commercial system.

## Executable: Claude Code Plugin

This repo is also an installable Claude Code plugin that makes the method mechanical:

```bash
claude plugin marketplace add federicomoreno613/specops   # or a local path
claude plugin install specops@specops
```

Skills: `/specops:init` (onboard a repo), `/specops:brief` (define the task: stages, validation, context, squad, execution mode), `/specops:run` (dispatch the stage with contracts injected), `/specops:review` (human gate), `/specops:tower` (multi-project status). A read-only `specops-gatekeeper` agent verifies evidence before any promotion.

Per-task state lives in each target repo under `specops/<task-slug>/` (`state.json`, `brief.md`, `contracts/`, `evidence/`, `reviews/`) — or `.specops/` when the repo already has an unrelated `specops/` directory. The multi-project control tower lives in `~/.specops/tower.md` — personal state never enters this repo.

### Requirements

The plugin is self-contained for the core loop (brief → run → review → promote). Some steps integrate with optional tooling and degrade gracefully when it is absent:

- **engram plugin** (persistent memory): `mem_save`/`mem_search` steps are skipped if not installed.
- **`/project-init` and `/stage` commands** (repo knowledge layer + stage driver): without them, `specops:init` skips the knowledge bootstrap and `specops:run` dispatches squads directly via the Workflow tool instead of delegating to `/stage`.
- **`/loop` skill**: only needed for `mode: loop` tasks.
- **firstmate squad specs** (`~/firstmate/data/squads/`) and the **bosun** agent: without them, describe the squad roles inline in the task's `contracts/` (one contract per role is still mandatory).

## The Operating Rule

For each active project, define:

- `Goal`: what outcome matters now.
- `Stage`: research, spec, validation, build, report, cleanup, or decision.
- `Validation`: how we know the stage is done.
- `Brief`: what an agent or human should receive before acting.
- `Squad`: which agent roles fit.
- `Next checkpoint`: the next small, checkable output.

## Human-In-The-Loop

SpecOps assumes humans should not review giant documents. Humans should review small decision sheets:

- approve / change / remove / sensitive;
- choose one option;
- mark what is blocked;
- define what evidence would change the decision.

The agent can produce the long analysis. The human validates the few decisions that matter.

## Minimal Workflow

1. Create or update a control tower.
2. Pick one active project.
3. Write a brief for the current stage.
4. Define the human review gate.
5. Let agents work only inside their contracts.
6. Validate evidence before moving stages.
7. Promote only what passed.

## License

MIT
