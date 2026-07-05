---
name: hil
description: Generate a SpecOps human-in-the-loop dashboard for the active task, verbalizing current stage, proposed squad/agents, evaluation criteria, evidence, decision cards, and the next allowed action. Use before asking the user for stage, gate, scope, squad, or review decisions.
argument-hint: "[slug] [--brief|--review|--run] (default: ACTIVE pointer in the state root)"
---

# /specops:hil — Human + AI collaboration surface

SpecOps HIL turns machine state into a human decision surface. It does **not** execute project work and it does **not** promote gates by itself. It explains the plan, renders the dashboard, collects structured feedback, and hands the result back to `specops:brief`, `specops:run`, or `specops:review`.

Core rule:

```md
Do not ask a human a SpecOps question until you have shown:
- what SpecOps is about to do;
- which stage is current and why;
- which agents/squad will work;
- what each agent may read/write/return;
- how every stage will be evaluated;
- what evidence is available or missing;
- what decision is needed now;
- what happens after each possible answer.
```

## When to use

Use this skill when:

- the user says SpecOps felt confusing, too abstract, or not human-in-the-loop enough;
- `specops:brief` is about to interview the user;
- `specops:run` is about to dispatch a squad and should verbalize who will do what;
- `specops:review` is about to ask for a verdict;
- a task has `gate: pending-review`;
- the user needs to understand stage, squad, evidence, or next action visually.

Do not use this for tiny tasks that failed the anti-bureaucracy gate. In those cases, say SpecOps is overkill and work inline.

## Preconditions

1. Resolve the state root: `.specops/` if it exists at repo root, else `specops/`.
2. Resolve the slug: command argument, else `<root>/ACTIVE`.
3. Read:
   - `<root>/<slug>/state.json` if it exists;
   - `<root>/<slug>/brief.md` if it exists;
   - `<root>/<slug>/contracts/*.md` if they exist;
   - `<root>/<slug>/evidence/` and current stage entries in `state.json.evidence[stage]`;
   - `AGENTS.md`, `KB.md`, `MEMORY.md` if present.
4. If no task exists yet (`--brief` before write), render a **proposed** dashboard from the inferred context instead of pretending state exists.

Completion criterion: you can state the current stage, gate, mode, stages plan, squad map, validation criteria, available evidence, and next allowed action without guessing.

## What the dashboard must contain

Create one HTML artifact at:

```md
<root>/<slug>/reviews/<date>-<stage>-hil.html
```

If the task is still being defined and no slug exists, create:

```md
<root>/draft-hil-<date>.html
```

Use `${CLAUDE_PLUGIN_ROOT}/templates/hil-dashboard.html` as the base. HTML-escape every value copied from user input, repo files, command output, or evidence. Fill every placeholder or remove the placeholder block. Never leave `{{...}}` tokens visible to the user.

The dashboard must include these sections, in order:

### 1. Human summary

A 5-line maximum plain-language summary:

- task title / slug;
- current stage and gate;
- what SpecOps is about to do;
- what the human needs to decide;
- next allowed action.

### 2. Stage map

Render the full `stages_plan` as a visual chain. For each stage show:

- status: done / current / future / blocked;
- gate: human / auto;
- squad or agent role;
- expected output;
- evaluation method.

If stage names are ambiguous, explain the ambiguity before asking the user to choose. Do not hide uncertainty.

### 3. Squad / agent plan

Verbalize the agents. This is mandatory.

```md
| Stage | Agent or squad | Mission | May read | May write | Must return | Evaluated by |
| --- | --- | --- | --- | --- | --- | --- |
```

If a squad spec in `~/firstmate/data/squads/` exists, cite it. If it does not exist, say so and derive roles from `contracts/` instead. Do not invent a hidden agent team. The user should know exactly who is doing the work.

### 4. Evaluation plan

For each stage, show:

- criteria from `state.json.validation[stage]`;
- command or artifact that proves the criterion;
- whether the gate is human or auto;
- what evidence would be enough to promote;
- what evidence is still missing.

This answers: “how vamos a ir evaluando cada etapa”.

### 5. Evidence matrix

Show evidence by current stage. Evidence from prior stages may be context, but it does not satisfy the current stage. Mark each row:

- pass;
- missing;
- caveat;
- out-of-scope;
- needs human decision.

### 6. Decision cards

Every question must be a decision card with this shape:

```md
Decision ID:
Question:
What I inferred:
Why it matters:
Recommendation:
Options:
Consequence of each option:
```

Only ask decisions that change the next action. Avoid generic questions. Prefer selectable options and a clear default recommendation.

Canonical verdict options for review gates:

- `approved` — promote if this is not the final stage;
- `approved-with-changes` — promote, carrying caveats into next stage notes;
- `needs-evidence` — keep gate pending and name missing evidence;
- `rejected` — stage repeats after `/specops:brief --amend <slug>`.

Use this HTML shape for each decision card so Lavish can queue one structured answer per question:

```html
<article class="decision" data-decision-card data-decision-id="D1" data-question="Approve spec scope?">
  <div class="decision-top"><span class="badge">D1</span><h3>Approve spec scope?</h3></div>
  <p><strong>What I inferred:</strong> ...</p>
  <p><strong>Why it matters:</strong> ...</p>
  <p><strong>Recommendation:</strong> ...</p>
  <fieldset>
    <label class="option"><input type="radio" name="D1" value="approved"> Approve</label>
    <label class="option"><input type="radio" name="D1" value="approved-with-changes"> Approve with changes</label>
    <label class="option"><input type="radio" name="D1" value="needs-evidence"> Needs evidence</label>
    <label class="option"><input type="radio" name="D1" value="rejected"> Reject</label>
  </fieldset>
  <textarea placeholder="Optional note"></textarea>
  <div class="actions"><button type="button" onclick="queueDecision(this)">Queue decision</button></div>
</article>
```

### 7. Next allowed action

End the dashboard with exactly one recommended next action:

- `/specops:brief --amend <slug>`;
- `/specops:run <slug>`;
- `/specops:review <slug>`;
- wait for evidence;
- stop / park task.

Do not offer implementation if the current gate blocks it.

## Lavish integration

SpecOps owns the state. Lavish owns the interactive visual review surface.

After writing the HTML file:

1. Prefer Lavish if available or if the user asked for visual/HIL review:

```bash
npx -y lavish-axi <html-file>
```

If `lavish-axi` is installed globally, `lavish-axi <html-file>` is also fine. If npx/network use is not allowed or the command fails, fall back to opening the local file directly and continue in chat.

2. If Lavish opened successfully, long-poll for feedback:

```bash
npx -y lavish-axi poll <html-file>
```

Leave the poll running. If the environment requires background execution, run it in the background and wait for output. If it is interrupted, re-run it; queued feedback is not lost.

3. If poll returns `layout_warnings`, fix fresh error-severity layout issues before asking the human to review. Persistent or low-severity warnings may be surfaced with a caveat.

4. If poll returns user feedback:
   - apply feedback only to SpecOps artifacts (`brief.md`, `state.json`, `contracts/`, `reviews/`) unless the user explicitly approved code changes;
   - regenerate the dashboard;
   - poll again with `--agent-reply "<short update>"`.

5. End the session when review is complete:

```bash
npx -y lavish-axi end <html-file>
```

Never run `lavish-axi share` without explicit user approval. Sharing publishes to a third-party host.

## Relationship to agents and squads

The human and HIL dashboard do not do the work. The work is done by the stage agents through `specops:run`, under contracts.

- `specops:hil` explains and collects decisions.
- `specops:brief` defines the work and writes contracts.
- `specops:run` dispatches the squad or stage agent.
- `specops:review` checks evidence and records the human verdict.
- `specops-gatekeeper` verifies evidence read-only.

If the user asks “do the agents do the work?” answer: yes — after the human approves scope, stage, squad, validation, and gate. Agents execute only inside their contracts; SpecOps controls when they are allowed to start and what evidence they must return.

## Must not

- Do not use HIL as a substitute for evidence.
- Do not ask contextless questions.
- Do not dispatch agents from this skill.
- Do not mark a human gate approved from dashboard UI alone; `specops:review` records the verdict.
- Do not hide missing squad specs, missing contracts, or missing validation criteria.
- Do not use Lavish hosted sharing without explicit approval.
- Do not reopen a Lavish session after the user ended it unless they explicitly ask.

## Close

Report:

```md
HIL dashboard:
Opened with Lavish: yes/no
Current stage/gate:
Decision needed:
Next allowed action:
```
