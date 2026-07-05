# SpecOps Method

SpecOps is documentation-first project control for AI-assisted work.

It is intentionally small. The method should fit in a few Markdown files and be usable with any coding agent, research agent, or human collaborator.

## 1. Stages

A project should always have a current stage.

Common stages:

- `research`: collect context and options.
- `spec`: define what should exist.
- `validation`: test whether an idea is true or useful.
- `build`: implement approved work.
- `report`: explain status, evidence, and caveats.
- `cleanup`: organize files, docs, or state.
- `decision`: choose between options.

The stage matters because each stage has different acceptable outputs.

Example:

```md
Stage: validation
Allowed output: test cases, evidence matrix, pass/fail notes
Not allowed: production refactor
```

## 2. Briefs

A brief is the unit of work.

Good briefs include:

- goal;
- source of truth;
- non-goals;
- inputs to read;
- files or systems allowed;
- expected output;
- validation;
- stop conditions.

If the brief is missing validation, agents will optimize for activity instead of outcome.

### When a brief is overkill

SpecOps is friction where mistakes are expensive — not everywhere. Before writing a brief, check:

1. ambiguous behavior/outcome?
2. ≥2 reasonable designs?
3. changes an observable contract (API, schema, CLI, UI, a stakeholder-facing number)?
4. risk above low (data, security, money, external communication)?
5. needs verifiable acceptance criteria?

Fewer than 2 yes: skip SpecOps and do the task inline. A typo fix, a one-file tweak, or a quick read-only question never needs a brief.

## 3. Agent Squads

Do not create agents as personalities. Create agents as responsibilities.

Useful roles:

- `research`: gather context and options.
- `design`: shape the experience, workflow, or decision surface.
- `analytics`: define metrics, tests, and evidence.
- `implementation`: make scoped code or content changes.
- `harden`: check reliability, edge cases, and safety.
- `reporting`: turn evidence into a clear narrative.

Each agent should have a contract.

## 4. Agent Contracts

An agent contract should say:

```md
Mission:
May read:
May write:
Must not:
Must return:
Validation:
Stop conditions:
```

This prevents an agent from turning a research task into a refactor, or a validation task into a deploy.

## 5. Human Review Gates

Humans should review decisions, not dig through every intermediate artifact.

A good human review gate asks for simple decisions:

- approved;
- approved with changes;
- rejected;
- sensitive;
- unclear;
- needs evidence.

The review sheet should be short enough to complete in 5-15 minutes.

### Human-in-the-loop dashboard

A human gate should not appear as a contextless question. Before asking for a verdict, SpecOps should render a HIL dashboard from the task state:

```md
state.json + brief.md + contracts/ + evidence/ → reviews/<date>-<stage>-hil.html
```

The dashboard explains:

- what SpecOps is about to do;
- current stage, gate, and next allowed action;
- proposed or active stage map;
- squad/agents by stage;
- what each agent may read, may write, and must return;
- how every stage will be evaluated;
- evidence available and missing;
- decision cards with recommendation and consequences.

If Lavish is available, open the dashboard with `lavish-axi` so the human can annotate exact elements or submit decision cards. If it is not available, open the local HTML directly and record the human answer in the review sheet.

The HIL dashboard is a view, not the source of truth. `state.json` remains machine truth; `brief.md` remains the human-readable spec; `reviews/*.md` records the verdict.

## 6. Evidence

SpecOps work should produce evidence.

Depending on the stage, evidence can be:

- screenshots;
- command output;
- test results;
- before/after examples;
- user journey scripts;
- pass/fail matrices;
- decision logs;
- caveats and unresolved risks.

No evidence means no stage promotion.

## 7. Stop Conditions

Every brief should say when to stop.

Examples:

- "Stop if production secrets are needed."
- "Stop if the work requires changing global architecture."
- "Stop if the evidence contradicts the hypothesis."
- "Stop if the task needs a decision from the project owner."

Stop conditions are not failure. They are control points.

## 8. Promotion Rule

Move a project to the next stage only when:

- the current stage has a clear artifact;
- validation passed or caveats are explicit;
- the human gate is closed when required;
- the next brief is narrower than the previous one.

SpecOps is not bureaucracy. It is friction in the places where mistakes are expensive.

## 9. State Machine

When SpecOps runs as an executable layer (see the Claude Code plugin in this repo), each task carries a `state.json` that makes the method mechanical instead of aspirational.

Per-task layout inside a target repo:

```md
<repo>/specops/
  ACTIVE                    # slug of the focused task (one line)
  kanban.md                 # optional human board, never authoritative
  <task-slug>/
    state.json              # machine state — the source of truth
    brief.md                # human-readable spec (per task, with per-stage notes)
    contracts/<role>.md     # one contract per squad role
    evidence/               # test output, diffs, screenshots, logs
    reviews/<date>-<stage>.md
```

**State root resolution**: the state directory is `specops/` at the repo root — or `.specops/` if that exists instead (`specops:init` falls back to `.specops/` when the repo already contains an unrelated `specops/` directory). Rule for every skill and agent: use `.specops/` iff it exists, else `specops/`. Same layout and rules in both.

Key `state.json` fields:

- `mode`: `workflow | loop | goal` — how the task executes (see `docs/execution-modes.md`).
- `stage` + `stages_plan`: current stage and the ordered subset of SpecOps stages this task will pass through.
- `gates`: per stage, `human` (a person must give a verdict) or `auto` (the gatekeeper agent verifies evidence).
- `gate`: state of the current stage's gate. Holds exactly one of: `open`, `pending-review`, `rejected`, `closed`.
- `validation` and `evidence`: objects keyed **by stage** — each stage has its own criteria and its own evidence list. Evidence from a previous stage never satisfies the current one.
- `enforcement` + `allowed_write`: reserved for hard enforcement via hooks (v2). In v1 the skills leave `enforcement: false` and use `allowed_write` only for the post-run scope check.

Gate transitions (verdicts are edge labels recorded in the review sheet and `history`, never stored in `gate`):

```md
open → pending-review    # only specops:run, after closing a stage with
                         # non-empty evidence[stage]
pending-review → open    # only specops:review, verdict approved or
                         # approved-with-changes → stage advances in stages_plan
pending-review → rejected# only specops:review, verdict rejected
rejected → open          # only specops:brief --amend, with a corrected brief;
                         # the stage repeats
any promotion past the LAST stage of stages_plan → closed
                         # task complete: terminal state, history event
                         # "completed", ACTIVE cleared, tower entry marked Done
```

Hard rules, enforced by every skill:

- A stage whose gate is `human` never promotes without an explicit verdict.
- Empty `evidence[stage]` means no promotion — and no `pending-review` either.
- Promotion also requires the incoming stage's brief notes to be narrower than the closing stage's (method §8).
- `history` is append-only; every transition is logged with timestamp and actor.

