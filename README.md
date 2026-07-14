# SpecOps

SpecOps turns an ambiguous goal into **one nested knowledge graph** you and your AI agents share, then builds it one isolated, verifiable piece at a time — with humans keeping only the decisions that matter.

It is a single bundle of linked Markdown, in three nested layers:

```text
repo/.specops/
├── index.md          # bundle portada: what this is, one link into each layer
├── log.md            # meaningful decisions & pivots (newest first)
│
├── domain/           # layer 1 — WHAT WE KNOW        (specops:kb)
│   └── <concept>.md  #   one concept per real part of the system
│
├── objective/        # layer 2 — WHAT WE WANT        (specops:objetivo)
│   ├── O-001.md      #   the objective (lives inside the KB)
│   └── features/     #   the pieces the objective implies
│       └── F-<slug>.md
│
└── plan/             # layer 3 — HOW WE BUILD IT      (specops:plan)
    ├── roadmap.md    #   dependency order + edge map
    └── contracts/    #   one contract per feature — executable in isolation
        └── C-<slug>.md
```

The objective is a *crypt inside the crypt*: it lives inside the KB and links back to the domain concepts that make it real. Every file is an [OKF](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)-style concept with `type` frontmatter and plain-markdown cross-links, so a broken link or a half-written feature never invalidates the bundle.

## Why this exists

AI agents move fast and lose the plot: they forget why the project exists, quietly change how success is measured, and scatter state across plans, briefs, dashboards, and chats. SpecOps keeps one navigable graph:

```text
ambiguous intention
  → domain knowledge (what we know)
  → objective + features (what we want)
  → contract per feature (how we build it)
  → isolated execution + fit validation
  → evidence
  → human or automatic decision
  → next piece or explicit pivot
```

## The three layers

### 1. `specops:kb` — build the knowledge base

Reads your code and guides you with questions to document **what already exists**, one concept file per coherent piece of the domain (e.g. `matching`, `embeddings`, `handshake`). It never invents behavior — unknowns are recorded as open questions. This is how you *engross* a repo's knowledge before deciding anything.

### 2. `specops:objetivo` — define the objective, write the features

Refines the objective iteratively, and **as it sharpens, writes the features** it implies as verifiable concepts (`given → then`). Each feature is labeled honestly — `exists | partial | missing` — from the KB, and linked to the domain concepts that sustain it. The objective owns its feature list; it lives inside the KB.

### 3. `specops:plan` — contract each feature as a microservice

Turns each feature into one **contract**: what it may read, the minimal set it may write, what is frozen, a reproducible **fit-validation** command, and the **edges** it shares with neighbor features. The roadmap orders contracts by dependency and holds the edge map. Every contract is executable and validated **in isolation** — you build and prove one piece without the others, and the edge map checks that the pieces fit.

## Human-in-the-loop

A human is required only when the next action changes:

1. the objective;
2. the evaluation protocol (evaluator, target, holdout, fit-validation);
3. write/risk authority (external, production, destructive, sensitive, costly);
4. a declared result verdict (`accept`, `revise`, `reject`, `pivot`, `park/stop`);
5. project priority.

Reversible reads, tests, and edits inside a contract's declared Output boundary proceed without repeated approval. At most one human decision is surfaced at a time in `index.md`.

## Objectives can change

A pivot never erases history: it stops the current objective, shows old vs. new with the evidence, requires an explicit human decision, appends the reason to `log.md`, adds a new `objective/O-00N.md` (`status: active`), marks the prior one `superseded`, and re-points the index. Git records *what* changed; the log records *why*.

## Verification

The read-only `specops-gatekeeper` agent independently verifies a contract before a human verdict or an `auto` promotion: it re-runs the fit-validation command, checks writes stayed inside the contract's Output, checks the Frozen surface was untouched, and checks that neighbor contracts still agree on every shared edge. No evidence means `missing`, never "probably pass".

## Claude Code plugin

```bash
claude plugin marketplace add federicomoreno613/specops   # or a local path
claude plugin install specops@specops
```

Skills:

- `/specops:kb` — build/extend the knowledge base (layer 1);
- `/specops:objetivo` — define the objective and write its features (layer 2);
- `/specops:plan` — contract and sequence the features (layer 3);
- `specops-gatekeeper` — read-only contract verifier.

## Minimal workflow

1. `/specops:kb` — document the domain from the code.
2. `/specops:objetivo <goal>` — refine the objective; it writes the features.
3. `/specops:plan` — contract each feature; get the roadmap + edge map.
4. Execute one contract (main agent or its assigned role), writing only its Output paths.
5. Collect evidence under `plan/contracts/evidence/<C-id>/`; verify with `specops-gatekeeper`.
6. At a `human` gate, decide `accept | revise | reject | pivot | park`; update index/log; move to the next contract.

## Design lineage

- Knowledge model: [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog) — portable, git-native, `type`-tagged concept files with graceful degradation.
- Role contracts & multi-agent execution: inspired by [multi-sdd-team](https://github.com/ram4-dev/multi-sdd-team) — constrained per-agent permissions and an explore → plan → implement → verify flow.

## Repository contents

- `skills/{kb,objetivo,plan}/SKILL.md` — the three layers.
- `agents/gatekeeper.md` — read-only contract verifier.
- `templates/` — `kb-index.md`, `kb-concept.md`, `kb-objective.md`, `kb-feature.md`, `plan-roadmap.md`, `plan-contract.md`, `project-log.md`.
- `docs/` — method notes.

## License

MIT
