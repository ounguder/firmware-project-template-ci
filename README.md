# Firmware Project Template — CI (Continuous Improvement)

The living master template for embedded firmware development with Claude AI agents.

This repository holds the template at its **current best state** and tracks every
improvement made to it over time — with versioning, rationale, and a backlog of
proposed changes. It is the source of truth from which
[firmware-project-template](https://github.com/ounguder/firmware-project-template)
is periodically updated.

## What Makes This Different from the Blank Template

| | firmware-project-template | firmware-project-template-ci |
|-|--------------------------|------------------------------|
| Purpose | Copy and use for a new project | Improve the template itself |
| CLAUDE.md | Firmware agent briefing | Meta: explains the CI project |
| Extra files | — | `CHANGELOG.md`, `DECISIONS.md`, `IMPROVEMENTS.md` |
| Governance | — | `.claude/rules/governance.md` |

## Repository Structure

```
├── CLAUDE.md           ← explains this is a CI meta-project and the 3 working modes
├── CHANGELOG.md        ← version history of the template (every change logged)
├── DECISIONS.md        ← why the template is structured the way it is
├── IMPROVEMENTS.md     ← backlog of proposed improvements with priority and status
├── VAULT-BLUEPRINT.md  ← vault sync config (this repo lives in 99 - Meta / AI Development)
├── WORKFLOW.md         ← complete workflow guide (daily sessions, vault sync, knowledge promotion)
├── vault-sync.py       ← two-way file sync between local project and Obsidian vault
├── firmware-init.py    ← project initialization script (run via /new-project)
├── requirements.txt    ← Python dependencies (watchdog, PyYAML)
├── .claude/
│   ├── rules/
│   │   ├── governance.md   ← rules for how Claude must work on this CI project
│   │   ├── coding-style.md ← blank firmware rules template
│   │   ├── hardware.md     ← blank firmware rules template
│   │   └── safety.md       ← blank firmware rules template
│   └── commands/
│       ├── session-start.md ← /session-start skill
│       ├── session-end.md   ← /session-end skill
│       ├── sync-vault.md    ← /sync-vault skill
│       ├── promote.md       ← /promote skill
│       └── sync-status.md   ← /sync-status skill
└── docs/, Report/, lessonsLearned/, src/, include/, tests/
    └── (blank firmware template files — current best state)
```

## How to Work on This Repository

Open it with Claude and use one of three modes:

> **First-time setup:** This repository works alongside
> [`claude-global-config`](https://github.com/ounguder/claude-global-config) (the `/new-project`
> global skill and `setup.ps1`). Clone both and run `setup.ps1` once per machine.
> See `WORKFLOW.md` → "First-Time Machine Setup" for the full steps.

**Propose an improvement** — triggered by something observed in a real project:
> *"In a real project I noticed X. Should we update the template?"*

Claude evaluates it, adds it to `IMPROVEMENTS.md`. You approve before anything is applied.

**Apply an improvement** — from the approved backlog:
> *"Apply IMP-002 from IMPROVEMENTS.md."*

Claude applies the change, bumps the version, and logs it in `CHANGELOG.md`.

**Review and suggest:**
> *"Review the current template state and suggest what to improve next."*

Claude reads all files and ranks proposed next steps.

## Current Version

See [CHANGELOG.md](./CHANGELOG.md) — current version: **v3.1.0**

## Improvement Backlog

See [IMPROVEMENTS.md](./IMPROVEMENTS.md) — currently **no open improvements**.

## Design Decisions

See [DECISIONS.md](./DECISIONS.md) for the rationale behind every structural choice —
why files are split the way they are, why the template is kept blank, why YAML frontmatter
was chosen for `VAULT-BLUEPRINT.md`, how vault-sync.py's three-way logic works, and more.

## Related Repositories

| Repo | Purpose |
|------|---------|
| [firmware-project-template](https://github.com/ounguder/firmware-project-template) | Blank template — copy this for a new project |
| [firmware-project-template-example](https://github.com/ounguder/firmware-project-template-example) | Fully filled reference based on an imaginary IoT project |
