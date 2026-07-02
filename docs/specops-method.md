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
