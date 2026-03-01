# Changelog — Firmware Project Template CI

All changes to the template are logged here.
Format: `[version] — YYYY-MM-DD — brief description`

Versioning scheme:
- **Major (X.0.0):** structural change — new file, removed file, renamed section
- **Minor (0.X.0):** content improvement — new rule, expanded section, new example
- **Patch (0.0.X):** correction — typo, clarification, fixed example

---

## [2.0.0] — 2026-03-01

**Major release — vault-sync system, automation scripts, skills, and workflow rewrite.**

Applied improvements: IMP-009, IMP-010, IMP-011, IMP-012, IMP-013, IMP-014, IMP-015

### Files Added

**Root:**
- `vault-sync.py` — two-way file sync between local project and Obsidian vault (SHA-256 state, three-way logic, lockfile, dual watchdog observers)
- `firmware-init.py` — project initialization script: detects vault path, collects metadata, copies template, creates vault folder hierarchy, writes VAULT-BLUEPRINT.md, creates 00-overview.md
- `requirements.txt` — Python dependencies: watchdog>=3.0.0, PyYAML>=6.0

**`.claude/commands/` (new directory):**
- `session-start.md` — 6-step skill: CLAUDE.local.md wizard, context load, predecessor context, 08-Knowledge scan, vault-sync.py lockfile check + background start, session summary
- `session-end.md` — 4-step skill: full HANDOFF.md rewrite, knowledge promotion with duplicate detection + domain priority rule + `used_in` wikilink, git status guard + commit+push on approval
- `sync-vault.md` — on-demand one-shot vault sync with working directory check and result report
- `promote.md` — standalone knowledge promotion: identify candidates, domain priority rule, duplicate check, propose note, write to vault with `used_in` wikilink, confirm

**`docs/`:**
- `docs/DESIGN-REVIEW.md` — blank design review template: filled by Claude in Phase 2 of /new-project

### Files Updated

**Root:**
- `WORKFLOW.md` — complete rewrite (383 lines): How This System Works (ASCII three-system architecture diagram), First-Time Machine Setup (PowerShell execution policy, Windows long path registry fix), Starting a New Project (three-phase /new-project detail), Daily Session Workflow, Two-Way Vault Sync (direction logic table, conflict resolution), Continuing on a Different Machine, Knowledge Promotion (domain priority rule, duplicate detection, `used_in` traceability), Quick Reference, File Ownership Summary
- `VAULT-BLUEPRINT.md` — converted from old format (base_folder + hierarchy list) to new format (vault.root + vault.project_path) matching vault-sync.py expectations
- `.gitignore` — added: `__pycache__/`, `*.pyc`, `.vault-sync-state.json`, `.vault-sync.lock`, `*.obsidian-*.md`
- `README.md` — updated to reflect v2.0.0 structure and vault-sync capabilities

**`docs/`:**
- `docs/FSD.md` — added YAML frontmatter (type, project, status), added DRAFT status banner, added TODO comments to all sections
- `docs/HARDWARE.md` — added `board_status` instruction comment for provisional hardware

### Design Decisions Updated

- **DEC-006 superseded:** Sync scope expanded from Report/ + lessonsLearned/ only to full docs/, Report/, lessonsLearned/, CLAUDE.md, VAULT-BLUEPRINT.md, .claude/rules/ whitelist. See DECISIONS.md.
- **DEC-007 added:** vault-sync.py architecture — SHA-256 state, three-way logic, lockfile, debounce timers. See DECISIONS.md.
- **DEC-008 added:** Skills as encoded workflow containers. See DECISIONS.md.

### Note on IMP-011 (/new-project + setup.ps1)

`/new-project` is a global skill that lives in `claude-global-config/commands/new-project.md`
and is not part of the per-project template. `setup.ps1` lives in `claude-global-config/`.
Both are tracked in the separate [claude-global-config](https://github.com/ounguder/claude-global-config)
repository. Applied as part of v2.0.0 scope; no files added to this repo for IMP-011.

### Bug Fixes Included in vault-sync.py

- **Critical:** Conflict branch no longer updates the state checksum. Previously, after a conflict was detected, the local checksum was written to state — causing vault to silently overwrite local on the next reconciliation. Now state is left unchanged until the conflict is manually resolved.
- **Minor:** `save_state()` moved inside local-wins and vault-wins branches only (was previously called unconditionally, including on no-op "skip" paths).

### Bug Fixes Included in firmware-init.py

- **Bug:** `obsidian open` call used hardcoded `"01 - Projects/"` prefix in addition to `vault_project_path`, which already contains the full path. This doubled the prefix. Fixed.
- **Bug:** `shutil.copytree` did not exclude `__pycache__/` or `*.pyc`. Fixed by adding both to `ignore_patterns`.

---

## [1.0.0] — 2026-02-25

**Initial release of the CI template.**

Established from first-principles design of a firmware project template
for embedded development with Claude agents. Captures the full set of
files, their roles, and the workflow.

### Files Established

**Root:**
- `CLAUDE.md` — blank firmware agent briefing with section headers and single instruction comment
- `CLAUDE.local.md` — machine-specific config (gitignored)
- `VAULT-BLUEPRINT.md` — YAML frontmatter + human-readable explanation for vault sync automation
- `WORKFLOW.md` — complete workflow guide: Session 0, Session 1, daily sessions, all special workflows
- `TEMPLATE-GUIDE.md` — file-by-file reference explaining every file's purpose and format
- `.gitignore` — ignores CLAUDE.local.md, .env, secrets.h, build artifacts

**`.claude/rules/`:**
- `coding-style.md` — blank C/C++ coding conventions template
- `hardware.md` — blank peripheral ownership, power domain, timing rules template
- `safety.md` — blank NEVER/ALWAYS/watchdog/memory safety rules template

**`docs/`:**
- `FSD.md` — blank full system design template
- `HARDWARE.md` — blank hardware reference template
- `PROTOCOL.md` — blank communication protocol template
- `BRING-UP.md` — blank bring-up guide template
- `DEBUGGING.md` — blank debugging reference template
- `HANDOFF.md` — blank handoff/status template

**Sync folders:**
- `Report/` — for Claude-generated technical reports (test results, analyses)
- `lessonsLearned/` — for post-mortems and retrospectives

**Source folders:**
- `src/`, `include/`, `tests/` — blank, tracked with `.gitkeep`

### Key Design Decisions (see DECISIONS.md)
- DEC-001: CLAUDE.md kept under 150 lines, details imported via `@` references
- DEC-002: Rules split into three separate files (coding-style, hardware, safety)
- DEC-003: Template files are blank — all examples live in the separate example folder
- DEC-004: VAULT-BLUEPRINT.md uses YAML frontmatter for machine readability
- DEC-005: HANDOFF.md updated every session as the context bridge
- DEC-006: Report/ and lessonsLearned/ are the designated sync targets to Obsidian

---

<!-- Future entries go above this line, newest first -->
