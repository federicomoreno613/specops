# Stage → Squad Map

Default mapping from SpecOps stages to squads (squad specs live in `~/firstmate/data/squads/<squad>.md`; firstmate the orchestrator is optional — squads are just markdown recipes read as data).

| Stage | Squad default | Delivery default | Gate default |
| --- | --- | --- | --- |
| research | research | scout | auto |
| spec | design (software) / analytics (data) | local-only | **human** (before build) |
| validation | harden (software) / data-quality (data) | scout | auto (human if evidence is ambiguous) |
| build | build | no-mistakes | **human** |
| report | reporting | local-only | auto |
| cleanup | single-shot: refactor-cleaner agent* | local-only | auto |
| decision | none — the gate IS the stage** | — | **human** |

\* cleanup is the one non-squad default: dispatch the `refactor-cleaner` agent (`~/.claude/agents/refactor-cleaner.md`) directly, single-shot, with the contract injected — no squad file needed.

\*\* decision stages dispatch no one: `specops:run` compiles a decision memo (options, prior-stage evidence, trade-offs, recommendation) into `evidence/` — the one artifact it may author itself — and the human gate decides.

Delivery modes are the ones `/stage` already understands: `scout` (report, read-only), `local-only` (changes stay local), `direct-PR` (opens a PR), `no-mistakes` (validated by the no-mistakes pipeline).

If no existing squad fits, compose one with `bosun` and save it to `~/firstmate/data/squads/` — never improvise a team inline.

## Two sources of truth, one rule

- Stages of the **repo** live in `## Stages` inside `AGENTS.md` — that is `/stage`'s domain, created by `/project-init`.
- Stages of the **task** live in `specops/<slug>/state.json` — that is SpecOps' domain.
- When a task stage coincides with a declared repo stage, `specops:run` delegates to `/stage <stage>` (which resolves squad + KB slices). When it is task-specific, `specops:run` dispatches the squad pipeline directly via the Workflow tool.
