# Changelog — Firmware Project Template CI

All changes to the template are logged here.
Format: `[version] — YYYY-MM-DD — brief description`

Versioning scheme:
- **Major (X.0.0):** structural change — new file, removed file, renamed section
- **Minor (0.X.0):** content improvement — new rule, expanded section, new example
- **Patch (0.0.X):** correction — typo, clarification, fixed example

---

## [3.1.4] — 2026-03-01

**Patch release — CI conditional check was too broad.**

- `.github/workflows/ci.yml` — first conditional (`^platform\s*=`) matched
  `platform = native` in `[env:native]`, which is always present in the template.
  This caused `pio test` to run and fail on every push (same symptom as v3.1.3 bug).
  Fixed: grep now filters out both empty values and `native` — only a real target
  platform (espressif32, ststm32, etc.) triggers the test run.

---

## [3.1.3] — 2026-03-01

**Patch release — CI always-fail bug fix from live test.**

Source: `bug-ci-pio-test-always-fails.md`
Applied to: `firmware-project-template` (commit efc0921) + CI repo

- `.github/workflows/ci.yml` — replaced unconditional `pio test -e native --verbose`
  with a conditional check: only runs if `platformio.ini` has a `platform =` line set.
  Blank template projects, Makefile-based projects, and projects with no automated tests
  now pass CI cleanly without modification. Updated header comment to match new behavior.

---

## [3.1.2] — 2026-03-01

**Patch release — bug fix from live test: vault not synced after Phase 2.**

Source: `bug-new-project-vault-sync-phase2.md`
Applied to: `claude-global-config/commands/new-project.md` (commit 6439351)

- `new-project.md` — added `python vault-sync.py --once` at the end of Phase 2 "After
  the interview" section, after writing `docs/DESIGN-REVIEW.md` and before the Review
  Pause. Previously the vault sync only ran in Phase 3 Step 3.4, leaving the vault
  stale between Phase 2 and Phase 3 completion.

---

## [3.1.1] — 2026-03-01

**Patch release — blank template corrections from /simulate-user findings.**

Source: `firmware-project-template/Report/user-simulation-20260301.md`
Applied to: `firmware-project-template` (commit 3dcd2df)

### Critical Fix

- `Report/` — deleted `engineer-simulation-report.md` and `phase2-phase3-review.md`
  from the blank template. Both were real CI simulation artifacts that `shutil.copytree`
  was propagating into every new project initialized with `/new-project`. Only
  `(TEMPLATE) Report.md` should be present in the blank template's `Report/`.

### Documentation Corrections

- `CLAUDE.md` (blank stub) — replaced old interview instruction
  *"Start Claude and say: 'Let's set up a new firmware project...'"* with
  *"This file is filled automatically during /new-project (Phase 3). To initialize: run
  `claude`, then `/new-project`. The only file you fill manually is CLAUDE.local.md."*
  Removes the pre-skill fallback path that contradicted the README.
- `README.md` — added `sync-status.md ← /sync-status skill` to the `.claude/commands/`
  structure listing (was missing despite the skill being present since v3.0.0)
- `VAULT-BLUEPRINT.md` — replaced `C:\Users\ungud\...` with `C:\Users\{your-username}\...`
  in the "Vault Path Example" section

### Verified No-Op

- `__pycache__/` — confirmed not tracked (`git ls-files` returns empty); gitignored and
  excluded from `copytree`. No action required.

---

## [3.1.0] — 2026-03-01

**Patch/minor release — documentation corrections from /simulate-user findings.**

Source: `Report/user-simulation-20260301.md`

### Critical Fix

- `IMPROVEMENTS.md` — removed 16 orphan "Proposed" entries (IMP-016 through IMP-023 and
  IMP-001 through IMP-008) that remained in the file after being applied. They were sitting
  inside the "Applied (v2.0.0)" section with `Status: Proposed`, creating a data integrity
  risk where a Claude agent could re-apply already-completed improvements.

### Documentation Corrections

- `README.md` — updated current version from v2.0.0 to v3.1.0; removed stale "8 open
  improvements" backlog count (now 0 open); removed stale IMP-016/017/018 high-priority
  callouts; added `claude-global-config` first-time setup note; added `sync-status.md` to
  repository structure listing
- `WORKFLOW.md` — added `/sync-status` to the skills overview table and Quick Reference table
  (was missing despite the skill being added in v3.0.0)
- `CLAUDE.md` — added "One-Time Setup" section documenting the `vault.root` fill-in step
  required before vault-sync.py works on a new machine; added Current State summary line

---

## [3.0.0] — 2026-03-01

**Major release — new files: /sync-status skill, platformio.ini, CMakeLists.txt, GitHub Actions CI, RTOS rules, Report and LessonLearned templates. Section additions to safety.md, HANDOFF.md, HARDWARE.md.**

Applied improvements: IMP-001, IMP-002, IMP-003, IMP-004, IMP-005, IMP-006, IMP-007, IMP-008, IMP-023

### Files Added

- `.claude/commands/sync-status.md` — new `/sync-status` skill: reads `.vault-sync.lock`, checks PID, reports sync state from `.vault-sync-state.json`
- `platformio.ini` — PlatformIO template with `[env:target]` (MCU/framework/upload stubs for ESP32, STM32, RP2040) and `[env:native]` (Unity unit tests on host)
- `cmake/CMakeLists.txt` — CMake template for bare-metal ARM with arm-none-eabi-gcc: MCU flags, source glob, include dirs, .elf/.hex/.bin generation, size reporting
- `.github/workflows/ci.yml` — GitHub Actions: runs `pio test -e native` on every push and pull request (Ubuntu, PlatformIO cache)
- `.claude/rules/rtos.md` — blank FreeRTOS rules template: task naming, stack sizes, queue ownership, ISR-safe API, mutex rules, timing. Delete if no RTOS used.
- `Report/(TEMPLATE) Report.md` — structured report template with YAML frontmatter (type, project, date, author, report_type, status, tags)
- `lessonsLearned/(TEMPLATE) LessonLearned.md` — structured lesson template with YAML frontmatter (type, project, date, severity, status, tags)

### Sections Added

- `.claude/rules/safety.md` — added `## Security` section: Credential Storage, TLS/Certificate Handling, Secure Boot, OTA Image Validation
- `docs/HANDOFF.md` — added `Firmware version:` and `Last flash date:` to `## Status`
- `docs/HARDWARE.md` — added `## NVM Configuration` section with blank table for config fields, defaults, and flash offsets

---

## [2.2.0] — 2026-03-01

**Minor release — docs and workflow updates: rename/delete handling in WORKFLOW.md, vault-sync --clean flag, TEMPLATE-GUIDE.md cleanup, /new-project output summary.**

Applied improvements: IMP-017, IMP-018, IMP-022

### Files Updated

- `WORKFLOW.md` — added "Renaming or deleting files" section: explains manual vault cleanup after rename/delete; documents `python vault-sync.py --clean`
- `vault-sync.py` — added `--clean` flag: lists files in the vault project folder that are absent locally (no deletions — user decides)
- `TEMPLATE-GUIDE.md` — removed "Workflow: Starting a New Project", "Workflow: Daily Session", "Workflow: New Frame or Protocol Change" sections (described old pre-vault-sync workflow); replaced with a single `## Workflow` pointer to `WORKFLOW.md`
- `claude-global-config/commands/new-project.md` — Step 3.4 now summarizes `vault-sync.py --once` output in human-readable form instead of printing raw log lines

---

## [2.1.0] — 2026-03-01

**Minor release — behavioral fixes to existing skills: git staging, vault-sync PID reporting, vault-sync stop on session-end, knowledge scan cap.**

Applied improvements: IMP-016, IMP-019, IMP-020, IMP-021

### Files Updated

- `.claude/commands/session-end.md`:
  - Step 3 (new): stop vault-sync.py by reading PID from `.vault-sync.lock` and killing the process
  - Step 4 (git commit): replaced explicit `git add` file list with `git add -u` + `git add src/ include/ tests/ docs/ ...` to stage all tracked modifications and new files in tracked directories. Source code (`src/`, `include/`, `tests/`) is now committed alongside documentation.
  - Added `Firmware version:` and `Last flash date:` to the HANDOFF.md template inside the skill.
- `.claude/commands/session-start.md`:
  - Step 4 (08-Knowledge scan): scan filenames only (not contents); cap at 200 files; print notice if exceeded
  - Step 5 (vault-sync start): after starting, reads `.vault-sync.lock` to get PID and reports it: *"vault-sync.py started (PID {pid})."*
- `firmware-init.py` — added warning comment after imports: explains the script is copied into every new project and should only be run from `firmware-project-template/` to initialize a new project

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
