---
id: SO-YYYYMMDD-<slug>
project: <project>
created: YYYY-MM-DD
---

# Brief — <project> / <task title>

> Machine state (stage, gate, mode, allowed writes) lives in `state.json` next to this file. This brief is the human-readable spec; do not duplicate live status here.

## Goal

What outcome matters now?

## Context / Source Of Truth

What should the agent or human read first?

## Non-Goals

What should not happen in this task?

## Inputs To Read

- 

## Allowed Changes

- 

## Agent Squad

Squad per stage, resolved from `~/firstmate/data/squads/<squad>.md` (see `${CLAUDE_PLUGIN_ROOT}/docs/stage-squad-map.md`). If no existing squad fits, compose one with `bosun` — do not improvise a team.

| Stage | Squad | Delivery mode |
| --- | --- | --- |
| | | |

## Contracts

One contract per role, in `contracts/<role>.md` (from `${CLAUDE_PLUGIN_ROOT}/templates/agent-contract.md`). Reference them here.

- 

## Validation

How will we know each stage is done? Concrete commands and expected evidence, per stage (mirrors `state.json.validation`).

## Expected Output

What artifact should be produced?

## Evidence To Return

- 

## Execution Mode

`workflow | loop | goal` — and why (see `${CLAUDE_PLUGIN_ROOT}/docs/execution-modes.md`).

- Mode:
- Why:

## Stage Notes

One subsection per entry of `stages_plan`, each narrower than the last (method §8: a stage cannot be promoted unless the next stage's notes are narrower). Promotion updates the incoming stage's notes.

### <stage-1>

- Goal:
- Allowed changes:
- Validation:

### <stage-2>

- Goal:
- Allowed changes:
- Validation:

## Human Review Gate

What does the human need to approve, reject, or classify?

## Stop Conditions

- 
