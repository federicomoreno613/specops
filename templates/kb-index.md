<!--
  Bundle index (OKF-style). NO YAML frontmatter on this file.
  It is the human portada of the .specops/ bundle: says what the project is,
  lists what exists in each zone, and links one hop to everything.
  Progressive disclosure: a returning human/agent reads this first, then follows one link.
-->
# {{PROJECT}} — SpecOps bundle

> One knowledge graph. Everything you know, want, or will build is a linked `.md`.
> Read this file first, then follow one link into `domain/`, `objective/`, or `plan/`.

## What this project is

- **Why it exists:** {{WHY}}
- **Current objective:** [{{OBJECTIVE_ID}}](objective/{{OBJECTIVE_ID}}.md) — {{OBJECTIVE_ONE_LINE}}
- **One next action:** {{NEXT_ACTION}}
- **One human decision open:** {{OPEN_DECISION_OR_NONE}}

## Domain — what we know ([built by `specops:kb`])

Each row is a concept `.md` documenting a real part of the system.

| Concept | What it covers | Real files |
| --- | --- | --- |
| [{{CONCEPT}}](domain/{{CONCEPT}}.md) | {{CONCEPT_ROLE}} | `{{CONCEPT_SOURCE}}` |

## Objective — what we want ([built by `specops:objetivo`])

- Current: [{{OBJECTIVE_ID}}](objective/{{OBJECTIVE_ID}}.md)
- Features (pieces of the objective):

| Feature | Status | Sustained by |
| --- | --- | --- |
| [{{FEATURE}}](objective/features/{{FEATURE}}.md) | `exists \| partial \| missing` | [{{CONCEPT}}](domain/{{CONCEPT}}.md) |

Feature status vocabulary: `exists | partial | missing`.

## Plan — how we build it ([built by `specops:plan`])

- Roadmap: [roadmap](plan/roadmap.md)
- One contract per feature (each executable and validated in isolation):

| Contract | Feature | Agent | Gate | Status |
| --- | --- | --- | --- | --- |
| [{{CONTRACT}}](plan/contracts/{{CONTRACT}}.md) | {{FEATURE}} | `implementer` | `human \| auto` | `open \| running \| passed \| rejected` |

## Log

Meaningful decisions and pivots: [log.md](log.md) (newest first).
