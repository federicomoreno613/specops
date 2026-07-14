# SpecOps Method

SpecOps is a small, agent-agnostic method that turns an ambiguous goal into **one
nested knowledge graph** you and your AI agents share, then builds it one isolated,
verifiable piece at a time — humans keeping only the decisions that matter.

The whole project lives in a single [OKF](https://github.com/GoogleCloudPlatform/knowledge-catalog)-style
bundle of linked Markdown, in three nested layers.

## 1. One bundle, three nested layers

```text
.specops/
├── index.md          # bundle portada (no frontmatter) — one link into each layer
├── log.md            # meaningful decisions & pivots, newest first
├── domain/           # layer 1 — what we know      (specops:kb)
│   └── <concept>.md
├── objective/        # layer 2 — what we want       (specops:objetivo)
│   ├── O-001.md
│   └── features/F-<slug>.md
└── plan/             # layer 3 — how we build it     (specops:plan)
    ├── roadmap.md
    └── contracts/C-<slug>.md
```

The objective is a *crypt inside the crypt*: it lives inside the KB and links back
to the domain concepts that make it real. Every file (except `index.md`) has YAML
frontmatter with a non-empty `type`; links are plain markdown. A broken link or a
half-written feature never invalidates the bundle (OKF graceful degradation).

Source code, data, and tests stay in their real repo paths and are linked, never copied.

## 2. Layer 1 — knowledge before opinion (`specops:kb`)

Read the code and guide the user with questions to document **what already exists**,
one concept per coherent domain piece (`matching`, `embeddings`, `handshake`).
Never invent behavior — intended-but-unbuilt goes under `# Open questions`. Each
concept has an `anchor:` file and lists its full file set under `# Files`.

## 3. Layer 2 — objective writes the features (`specops:objetivo`)

Refine the objective iteratively; as it sharpens it **writes the features** it
implies, each a verifiable concept in `given → then` shape with an honest status:

- `exists` — built and verifiable;
- `partial` — present but incomplete or stubbed (a demo shortcut still standing in ⇒ partial);
- `missing` — not built.

Each feature links to the domain concepts that sustain it and declares its `Edges`
(what it consumes from / emits to neighbor features). The objective owns its feature list.

## 4. Layer 3 — a graph of contracts (`specops:plan`)

Each feature becomes one contract — the execution handoff, no separate brief.
Two kinds:

- `kind: build` (feature `missing`/`partial`) — Output is the minimal set of code
  paths it may write, plus a test;
- `kind: verify` (feature `exists`) — Output is only a new test/evidence file; the
  product code is Frozen. The point is to prove the claim holds.

A contract states: Input (may read), Output (may write — nothing else), Frozen
(must not touch), Fit validation (a reproducible command with PASS/FAIL + guardrails),
Edges (named identically on both sides), agent, and gate. The roadmap orders
contracts by dependency and holds the edge map. Each contract is executable and
validated **in isolation** — a microservice — and the edge map checks the pieces fit.

## 5. Human-in-the-loop

The human controls five authorities:

1. objective;
2. evaluation / fit-validation protocol;
3. scope / risk authority;
4. declared contract result;
5. portfolio priority.

Within those approved boundaries, agents inspect, test, edit reversibly inside a
contract's Output, and collect evidence without repeated approval. Surface at most
one active decision at a time, with options and consequences. Silence is not approval.

## 6. Objective pivots

Objectives may change; history may not be erased. A pivot stops the current
objective, shows old vs. new with the evidence, requires explicit human approval,
appends to `log.md`, adds a new `objective/O-00N.md` (`status: active`), marks the
prior one `superseded`, and re-points `index.md`.

## 7. Evidence and verification

Evidence is exact: file paths, commands and their results, screenshots, datasets,
or reproducible human procedures. A summary is not evidence.

Before a `human` verdict or an `auto` promotion, the read-only `specops-gatekeeper`
re-runs the contract's fit-validation command, checks writes stayed inside Output,
checks the Frozen surface was untouched, and checks neighbor contracts still agree
on every edge. No evidence means `missing`, never "probably pass".

## 8. Stop conditions

Stop and return control when the objective or evaluator must change; when work
exceeds a contract's Output or authority; when external, production, destructive,
sensitive, or costly action appears; when evidence cannot be compared to baseline;
or when the project's purpose is no longer served by the current contract.

The method succeeds when a human can reopen `index.md`, understand what the project
is for and why, follow one link into the current layer, and make or delegate the
next decision without reconstructing prior chats.

## Design lineage

- Knowledge model — [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog):
  portable, git-native, `type`-tagged concept files with graceful degradation.
- Role contracts & multi-agent execution — inspired by
  [multi-sdd-team](https://github.com/ram4-dev/multi-sdd-team): constrained
  per-agent permissions and an explore → plan → implement → verify flow.
