---
name: init
description: Prepare a repo for SpecOps. Verifies/invokes /project-init (AGENTS/MEMORY/KB + Stages), creates the specops/ state directory and registers the project in the global control tower. Use when onboarding a folder/repo to SpecOps ("specops init", "sumá este repo a specops").
argument-hint: "[repo path] (default: cwd)"
---

# /specops:init — Onboard a repo

Idempotent: if the repo already has a SpecOps state root — `specops/` or `.specops/` containing `ACTIVE` or `kanban.md` — just report current state and exit. A `specops/` directory WITHOUT those markers is foreign: proceed, using `.specops/` as the state root instead. The rule every other skill applies to find the root: **`.specops/` iff it exists, else `specops/`** — so never create both.

## Steps

1. Verify the target is a git repo. If not, offer `git init` and stop until the user decides.
2. **Knowledge layer**: if `AGENTS.md` with a `## Stages` section is missing → invoke the global `/project-init` command (scan first, then apply with explicit user OK). Do NOT reimplement its logic; it owns AGENTS.md/MEMORY.md/KB.md and the repo's stage→squad declaration. If `/project-init` is not available on this machine, note it and continue — SpecOps works without it, `specops:run` just loses the `/stage` delegation shortcut.
3. **State layer**: create the state root (per the rule above). Copy `${CLAUDE_PLUGIN_ROOT}/templates/kanban.md` into it as `kanban.md` (optional human board — never authoritative).
4. Ask whether SpecOps state is versioned (default: yes, except heavy `evidence/` artifacts → offer a `.gitignore` entry like `specops/*/evidence/*` keeping small text evidence).
5. **Tower**: register the repo in `~/.specops/tower.md` (create `~/.specops/` and the tower from `${CLAUDE_PLUGIN_ROOT}/templates/control-tower.md` if missing). Entry MUST include `Path:` (absolute repo path — `specops:tower` machine-reads it), plus Goal (if known), Stage, Next checkpoint.
6. `mem_save` (type: project): repo onboarded to SpecOps.

## Must not

- Do not write briefs or contracts here — that is `specops:brief`.
- Do not overwrite existing AGENTS/MEMORY/KB files; `/project-init` merges, never clobbers.
- Do not put personal/project state in the specops plugin repo (tower and per-repo state live outside it).
