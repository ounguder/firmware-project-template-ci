---
# VAULT-BLUEPRINT.md — firmware-project-template-ci
# This meta-project's own vault sync config.
# vault.root must be filled once per machine — not initialized via firmware-init.py.
# Run vault-sync.py from this folder to start two-way sync with the vault.

project:
  name: firmware-project-template-ci
  main_project: ""
  sub_project: ""
  component: "AI Development"
  task: ""
  primary_board: ""
  github_repo: "https://github.com/ounguder/firmware-project-template-ci"

vault:
  root: "[fill in per machine: e.g. C:/Users/you/obsidian-git/obsidian-git]"
  project_path: "99 - Meta/AI Development/firmware-project-template-ci"

sync:
  include:
    - Report/
    - lessonsLearned/
    - CLAUDE.md
    - VAULT-BLUEPRINT.md
  exclude:
    - CLAUDE.local.md
    - MEMORY.md
    - .vault-sync-state.json
    - "*.obsidian-*.md"

---

# Vault Blueprint — firmware-project-template-ci

This file tells `vault-sync.py` where to sync this project's documents into the Obsidian vault.
It is machine-readable (YAML frontmatter above) and human-readable (this section).

This meta-project lives under `99 - Meta / AI Development /` in the vault —
it is a tooling/workflow resource, not a deliverable firmware project.

---

## Setup (per machine)

1. Set `vault.root` in the YAML frontmatter above to your Obsidian vault root path.
2. Run `pip install -r requirements.txt` once.
3. Run `python vault-sync.py` to start continuous sync, or `python vault-sync.py --once` for one-shot.

---

## What Syncs

| Path | Synced? | Reason |
|---|---|---|
| `Report/` | Yes | CI project reports |
| `lessonsLearned/` | Yes | Retrospectives |
| `CLAUDE.md` | Yes | Agent briefing |
| `VAULT-BLUEPRINT.md` | Yes | This file — visible in vault for reference |
| `CHANGELOG.md` | No | CI governance docs stay in GitHub only |
| `IMPROVEMENTS.md` | No | CI governance docs stay in GitHub only |
| `DECISIONS.md` | No | CI governance docs stay in GitHub only |
| `CLAUDE.local.md` | No | Machine-specific — never leaves this machine |
| `MEMORY.md` | No | Session context — stays local |

---

## Conflict Resolution

If both local and vault were edited since last sync, vault-sync.py saves the vault version as
`{file}.obsidian-{timestamp}.md` alongside the local file — never silently discarding either.

Merge manually, then run `python vault-sync.py --once` to resync.
