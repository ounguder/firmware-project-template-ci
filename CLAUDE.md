# Firmware Project Template — Continuous Improvement (CI)

## What This Folder Is

This is NOT a firmware project. This is the **living master template** for embedded
firmware development with Claude agents. It is version-controlled and improved over time
as real projects teach new lessons, better workflows are discovered, and Claude capabilities evolve.

Current template version: see @CHANGELOG.md

## What Lives Here

| File / Folder | Purpose |
|--------------|---------|
| `docs/`, `.claude/rules/`, `Report/`, etc. | Blank template files — current best state |
| `CHANGELOG.md` | Every improvement made, versioned and dated |
| `DECISIONS.md` | Why the template is structured the way it is |
| `IMPROVEMENTS.md` | Backlog of proposed improvements with priority |
| `.claude/rules/governance.md` | How Claude must work on this CI project |

## How to Work on This Project

### Propose an improvement
> *"In a real project I noticed [observation]. Should we update the template?"*

Claude evaluates the proposal, discusses trade-offs, adds it to `IMPROVEMENTS.md`.
You approve before anything is applied.

### Apply an improvement
> *"Apply improvement IMP-[ID] from IMPROVEMENTS.md."*

Claude applies the change to the relevant template file(s), bumps the version,
and logs the change in `CHANGELOG.md`. If it is a structural decision, it also
adds an entry to `DECISIONS.md`.

### Review and suggest
> *"Review the current template state and suggest what should be improved next."*

Claude reads all template files plus `IMPROVEMENTS.md` and proposes ranked improvements.

### Sync to Obsidian vault
> *"Generate a sync report."*

Claude reads `VAULT-BLUEPRINT.md` and lists what would be copied where.

## IMPORTANT Rules
See @.claude/rules/governance.md

- NEVER modify template files without updating CHANGELOG.md
- NEVER make a structural or design change without an entry in DECISIONS.md
- ALWAYS discuss trade-offs before applying a major change
- ALWAYS keep template files blank — no project-specific content ever
- Do not commit CLAUDE.local.md

## One-Time Setup (per machine)

Before running `vault-sync.py` on this machine: open `VAULT-BLUEPRINT.md` and fill in the
`vault.root` field with your local Obsidian vault path. Then run `pip install -r requirements.txt`.

## Current Status

**v3.1.4 — 2026-03-01.** No open improvements.
See @IMPROVEMENTS.md for the backlog. See @CHANGELOG.md for full version history.
