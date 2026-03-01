# Improvement Backlog — Firmware Project Template CI

Proposed improvements to the template. Each item is evaluated, prioritised,
and applied when approved. Applied items move to CHANGELOG.md.

Priority: **High** / **Medium** / **Low**
Status: **Proposed** / **Approved** / **In Progress** / **Applied** / **Rejected**

---

## Open

*(No open improvements — all items applied as of v3.0.0.)*

---

## Applied (v2.1.0 – v3.0.0)

### IMP-023 — Add /sync-status skill
**Priority:** Low
**Status:** Applied — v3.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Added `.claude/commands/sync-status.md`. Reads `.vault-sync.lock` for PID, checks if process is alive, reports running/not-running/stale. Also reports last sync state from `.vault-sync-state.json`.

---

### IMP-022 — /new-project: summarise vault-sync --once output in human-readable form
**Priority:** Low
**Status:** Applied — v2.2.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Updated `claude-global-config/commands/new-project.md` Step 3.4: after running `vault-sync.py --once`, Claude reads the output and prints a human-readable summary (files synced, conflict warnings, or "vault is already up to date"). Raw log lines are not printed.

---

### IMP-021 — /session-start: bound the 08-Knowledge scan for large vaults
**Priority:** Low
**Status:** Applied — v2.1.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Updated `/session-start` Step 4: scans only filenames (not file contents). Caps at 200 files — prints notice if exceeded: *"08-Knowledge is large — scanned top 200 files by name. Run /promote to search for specific topics manually."*

---

### IMP-020 — /session-start: report vault-sync.py PID and document stop procedure
**Priority:** Low
**Status:** Applied — v2.1.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:**
1. `/session-start` Step 5: after starting vault-sync.py, reads `.vault-sync.lock` and reports: *"vault-sync.py started (PID {pid}). Continuous sync is active. It will be stopped at /session-end."*
2. `/session-end` Step 3 (new): reads `.vault-sync.lock`, kills the process by PID before committing.

---

### IMP-019 — firmware-init.py: add docstring explaining its presence in project copies
**Priority:** Low
**Status:** Applied — v2.1.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Added a prominent comment block after the import section of `firmware-init.py` explaining that the script is copied into every new project by `/new-project` and should only be run from `firmware-project-template/` to initialize a NEW project.

---

### IMP-018 — TEMPLATE-GUIDE.md workflow sections describe old pre-vault-sync workflow
**Priority:** High
**Status:** Applied — v2.2.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Removed "Workflow: Starting a New Project", "Workflow: Daily Session", and "Workflow: New Frame or Protocol Change" sections from `TEMPLATE-GUIDE.md`. Replaced with a single `## Workflow` section pointing to `WORKFLOW.md`. `TEMPLATE-GUIDE.md` is now a file-by-file reference only.

---

### IMP-017 — Vault file rename/delete leaves stale orphan files
**Priority:** High
**Status:** Applied — v2.2.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied (two parts):**
1. Added "Renaming or deleting files" section to `WORKFLOW.md` explaining the manual cleanup procedure.
2. Added `--clean` flag to `vault-sync.py`: lists files present in the vault project folder but absent locally, without deleting anything.

---

### IMP-016 — /session-end must commit all modified git-tracked files, not just docs
**Priority:** High
**Status:** Applied — v2.1.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01

**Change applied:** Replaced explicit `git add` file list in `/session-end` Step 4 with `git add -u` (stages all tracked modifications) followed by `git add src/ include/ tests/ docs/ Report/ lessonsLearned/ .claude/rules/ CLAUDE.md VAULT-BLUEPRINT.md` (stages new untracked files in tracked directories). Source code in `src/`, `include/`, `tests/` is now committed alongside documentation.

---

### IMP-008 — Add calibration and NVM config section to HARDWARE.md template
**Priority:** Low
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `## NVM Configuration` section to `docs/HARDWARE.md` template with a blank table for config fields, their defaults, flash offsets, size, and description.

---

### IMP-007 — Add CMakeLists.txt template as alternative to platformio.ini
**Priority:** Low
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `cmake/CMakeLists.txt` — a CMake template for bare-metal ARM with arm-none-eabi-gcc. Includes MCU flag placeholders, source glob, include directories, .elf/.hex/.bin generation, and size reporting. Commented throughout. Use when not using PlatformIO.

---

### IMP-006 — Add versioning convention to HANDOFF.md template
**Priority:** Medium
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `Firmware version:` and `Last flash date:` fields to the `## Status` section of `docs/HANDOFF.md` template.

---

### IMP-005 — Add security section to safety.md
**Priority:** Medium
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `## Security` section to `.claude/rules/safety.md` template with blank subsections for: Credential Storage, TLS / Certificate Handling, Secure Boot, OTA Image Validation. Each subsection has a comment explaining what to fill in.

---

### IMP-004 — Add GitHub Actions CI template
**Priority:** Medium
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `.github/workflows/ci.yml` — runs `pio test -e native --verbose` on Ubuntu on every push and pull request. Uses PlatformIO cache for fast subsequent runs.

---

### IMP-003 — Add RTOS-specific rules to .claude/rules/
**Priority:** Medium
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `.claude/rules/rtos.md` — blank FreeRTOS rules template with sections for: Task Naming, Task Stack Sizes, Queue Ownership, ISR-Safe API Usage, Mutex and Semaphore Rules, Timing and Deadlines, Known Errata. Claude fills this in Session 1 only if the project uses an RTOS. The file includes a comment instructing to delete it if no RTOS is used.

---

### IMP-002 — Add platformio.ini template
**Priority:** High
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:** Added `platformio.ini` with:
- `[env:target]` — MCU family, framework, upload protocol stubs with commented examples for ESP32, STM32, RP2040
- `[env:native]` — Unity test framework for host-based unit tests
- Every option commented with explanation

---

### IMP-001 — Add structured frontmatter to Report and lessonsLearned files
**Priority:** High
**Status:** Applied — v3.0.0
**Proposed:** 2026-02-25
**Applied:** 2026-03-01

**Change applied:**
- Added `Report/(TEMPLATE) Report.md` — YAML frontmatter: type, project, date, author, report_type, status, tags. Sections: Summary, Objective, Method, Results (blank table), Analysis, Conclusion, References.
- Added `lessonsLearned/(TEMPLATE) LessonLearned.md` — YAML frontmatter: type, project, date, severity, status, tags. Sections: What Happened, Root Cause, Impact, Resolution, Prevention, Action Items (blank table).

---

## Applied (v2.0.0)

### IMP-016 — /session-end must commit all modified git-tracked files, not just docs
**Priority:** High
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (AP-4)

**Problem:** `/session-end` stages files explicitly but the list only covers documentation
files matching the vault-sync whitelist (`docs/`, `CLAUDE.md`, etc.). Source code changes
in `src/`, `include/`, `tests/` are not staged and are silently left uncommitted. An engineer
who wrote code all session gets a successful-looking commit with no code in it.

**Proposed change:** Replace the explicit file list in `/session-end` Step 3 with:
run `git status --short`, show the full list of modified/untracked files, and stage all
git-tracked changes (`git add -u`) plus new files in tracked folders. Source code must be
committed alongside documentation.

---

### IMP-017 — Vault file rename/delete leaves stale orphan files
**Priority:** High
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (AP-5)

**Problem:** Renaming or deleting a documentation file locally leaves the old filename
permanently in the vault. `vault-sync.py` does not propagate deletions (by design — too
destructive). Over months, the vault accumulates stale files that no longer exist locally.

**Proposed change (two parts):**
1. Add a "Renaming or deleting files" section to `WORKFLOW.md` explaining the manual
   cleanup procedure: delete the old file from the vault manually, then run `/sync-vault`.
2. Add a `--clean` flag to `vault-sync.py` that lists files present in the vault project
   folder but absent locally (without deleting them — the user decides).

---

### IMP-018 — TEMPLATE-GUIDE.md workflow sections describe old pre-vault-sync workflow
**Priority:** High
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (F7, AP-6)

**Problem:** The "Workflow: Starting a New Project" and "Workflow: Daily Session" sections
at the bottom of `TEMPLATE-GUIDE.md` describe the old workflow (copy folder, replace
placeholders, fill docs manually). They directly contradict `WORKFLOW.md` and confuse
first-time users.

**Proposed change:** Remove the old workflow sections from `TEMPLATE-GUIDE.md`.
Replace with a single line pointing to `WORKFLOW.md` for workflow instructions.
`TEMPLATE-GUIDE.md` should be a file-by-file reference only, not a workflow guide.

---

### IMP-019 — firmware-init.py: add docstring explaining its presence in project copies
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (F9, AP-7)

**Problem:** `firmware-init.py` is copied into every new project via `copytree`. Engineers
who open a new project folder see this script and may be confused or accidentally re-run it.

**Proposed change:** Add a prominent comment at the top of the script body (after the
module docstring): *"NOTE: This script is copied here as part of the template. It does not
need to be run from inside a project folder. Only run it from firmware-project-template/
to initialize a NEW project."*

---

### IMP-020 — /session-start: report vault-sync.py PID and document stop procedure
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (F10, AP-8)

**Problem:** `vault-sync.py` is started in the background by `/session-start` with no
PID reported. Engineers have no easy way to verify it is running or stop it gracefully.

**Proposed change:**
1. After starting vault-sync.py, print: *"vault-sync.py started (PID {pid})."*
2. Add a `/session-end` step that stops vault-sync.py by reading the lockfile PID.
3. Add a `/sync-status` skill (see IMP-023).

---

### IMP-021 — /session-start: bound the 08-Knowledge scan for large vaults
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (F12, AP-9)

**Problem:** The 08-Knowledge scan in `/session-start` is unbounded. A vault with 1000+
notes could cause a very slow or context-heavy scan.

**Proposed change:** Scan only filenames (not file contents). Cap at 200 files before
printing a notice: *"08-Knowledge is large — scanned top 200 files by name. Run /promote
to search for specific topics manually."*

---

### IMP-022 — /new-project: summarise vault-sync --once output in human-readable form
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (AP-10)

**Problem:** After Phase 3, Claude runs `vault-sync.py --once` and prints raw Python
script output. The engineer has to parse log lines to understand what happened.

**Proposed change:** After running `vault-sync.py --once` in Step 3.4, Claude reads the
output and prints a summary: *"Synced {n} files to vault: {list}. No conflicts."*

---

### IMP-023 — Add /sync-status skill
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-03-01
**Source:** Engineer simulation report (AP-11)

**Problem:** Engineers have no way to verify whether `vault-sync.py` is currently running
without checking the lockfile manually.

**Proposed change:** Add `.claude/commands/sync-status.md` that reads `.vault-sync.lock`,
extracts the PID, checks if the process is running, and prints:
*"vault-sync.py is running (PID 1234)" or "vault-sync.py is not running."*

---

### IMP-001 — Add structured frontmatter to Report and lessonsLearned files
**Priority:** High
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** Report and lessonsLearned files currently have no enforced structure.
Different sessions produce files in different formats, making them harder to
query in Obsidian (e.g. via Dataview) and harder to compare across projects.

**Proposed change:** Add blank Templater templates for both file types to the template:
- `Report/(TEMPLATE) Report.md` — with YAML frontmatter: project, date, author, type, status
- `lessonsLearned/(TEMPLATE) LessonLearned.md` — with frontmatter: project, date, severity, status, tags

**Expected benefit:** Dataview queries across the vault like
"show all open lessons learned across all EcoTwin projects" become possible.

---

### IMP-002 — Add platformio.ini template
**Priority:** High
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** The `firmware-project-template` has `src/`, `include/`, `tests/`
but no build system file. A new project requires a `platformio.ini` from scratch.

**Proposed change:** Add a commented `platformio.ini` template with:
- `[env:target]` section with MCU family, framework, upload protocol stubs
- `[env:native]` section for host-based unit tests (Unity)
- Comments explaining every option

---

### IMP-003 — Add RTOS-specific rules to .claude/rules/
**Priority:** Medium
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** The current `safety.md` and `coding-style.md` are RTOS-agnostic.
Projects using FreeRTOS have additional conventions (task naming, queue ownership,
stack size documentation, ISR-safe API usage) that Claude currently has to infer.

**Proposed change:** Add optional `.claude/rules/rtos.md` (FreeRTOS) to the template,
filled in Session 1 only if the project uses an RTOS. Blank otherwise.

---

### IMP-004 — Add GitHub Actions CI template
**Priority:** Medium
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** Unit tests (`pio test -e native`) are run manually. There is no automated
check that tests pass on every commit.

**Proposed change:** Add `.github/workflows/ci.yml` template that:
- Installs PlatformIO on Ubuntu runner
- Runs `pio test -e native`
- Reports pass/fail on every push and pull request

---

### IMP-005 — Add security section to safety.md
**Priority:** Medium
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** The current `safety.md` covers firmware safety (watchdog, memory)
but not IoT security (credential storage, network hardening, OTA trust).
IoT devices are frequent targets.

**Proposed change:** Add a `## Security` section to `safety.md` template with blank rules for:
- Credential storage (never in flash as plaintext)
- TLS/certificate handling if applicable
- Secure boot considerations
- OTA image validation

---

### IMP-006 — Add versioning convention to HANDOFF.md template
**Priority:** Medium
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** The `HANDOFF.md` template has no firmware version field.
When switching computers or sessions, it is not immediately clear what firmware
version corresponds to the current codebase state.

**Proposed change:** Add `Firmware version:` and `Last flash date:` fields
to the `## Status` section of the `HANDOFF.md` template.

---

### IMP-007 — Add CMakeLists.txt template as alternative to platformio.ini
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** Not all embedded projects use PlatformIO. STM32CubeIDE and Zephyr
projects use CMake. The template currently implies PlatformIO.

**Proposed change:** Add a second build template option:
`cmake/CMakeLists.txt` — a basic CMake template for bare-metal STM32 with
arm-none-eabi-gcc, with comments. Make it optional (Session 1 question: PlatformIO or CMake?).

---

### IMP-008 — Add calibration and NVM config section to HARDWARE.md template
**Priority:** Low
**Status:** Proposed
**Proposed:** 2026-02-25

**Problem:** Many embedded projects store calibration offsets and device configuration
in non-volatile memory (NVM/flash config page). The current HARDWARE.md template
has a flash memory map section but no dedicated calibration/NVM config section.

**Proposed change:** Add `## NVM Configuration` section to `HARDWARE.md` template
with a blank table for config fields, their defaults, and their flash offsets.

---

## Applied

### IMP-015 — README.md rewrite + firmware-init.py: graceful Obsidian-not-running handling
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Engineer simulation report (F1, F2, F3, AP-1, AP-2, AP-3)

**Problem:** Three blockers found in engineer simulation:
1. `README.md` described the old manual workflow (copy folder, replace placeholders) instead of the `/new-project` skill.
2. `firmware-init.py` called the Obsidian CLI without first checking whether Obsidian was running, producing a cryptic error for new engineers.
3. `TEMPLATE-GUIDE.md` workflow sections contradicted `WORKFLOW.md` (see IMP-018).

**Change applied:**
- Rewrote `README.md` — describes the three-system architecture, Prerequisites table, and the `/new-project` → `/session-start` → `/session-end` workflow loop.
- Added Obsidian-running check to `firmware-init.py` before the `obsidian open` call.
- Fixed `obsidian open` path bug: removed hardcoded `"01 - Projects/"` prefix (already present in `vault_project_path`).

---

### IMP-014 — WORKFLOW.md complete rewrite
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 5

**Problem:** `WORKFLOW.md` at v1.0.0 described the old manual workflow: copy folder, fill placeholders, run Obsidian manually. The new system (vault-sync.py, /new-project, /session-start/end) was entirely undocumented.

**Change applied:** Complete rewrite of `WORKFLOW.md` (383 lines). Sections:
- How This System Works (ASCII three-system architecture diagram)
- First-Time Machine Setup (PowerShell execution policy, Windows long path registry fix, prerequisites table)
- Starting a New Project (three-phase /new-project detail)
- Daily Session Workflow (/session-start and /session-end step-by-step)
- Two-Way Vault Sync (direction logic table, conflict file creation, resolution procedure, manual invocation)
- Continuing on a Different Machine
- Knowledge Promotion (domain priority rule, duplicate detection, used_in traceability)
- Quick Reference table
- File Ownership Summary table

---

### IMP-013 — docs/DESIGN-REVIEW.md stub + FSD.md and HARDWARE.md template improvements
**Priority:** Medium
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 1

**Problem:** The `/new-project` Phase 2 Design Review interview writes `docs/DESIGN-REVIEW.md`, but no blank stub existed in the template. `docs/FSD.md` had no DRAFT status marker. `docs/HARDWARE.md` had no `board_status` field to flag provisional hardware.

**Change applied:**
- Added `docs/DESIGN-REVIEW.md` blank stub with instruction comment (written by Claude in Phase 2).
- Added `<!-- status: DRAFT -->` instruction comment to `docs/FSD.md`.
- Added `<!-- board_status: set to 'provisional' if using breakout boards or PCB not yet arrived. -->` comment to `docs/HARDWARE.md`.

---

### IMP-012 — Project-level Claude skills: /session-start, /session-end, /sync-vault, /promote
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 4

**Problem:** No structured session workflow existed. Engineers had to explain the workflow to Claude every session from scratch, producing inconsistent results.

**Change applied:** Added four skill files to `.claude/commands/`:
- `session-start.md` — 6-step skill: CLAUDE.local.md wizard, context load, predecessor context, 08-Knowledge scan, vault-sync.py lockfile check + background start, session summary
- `session-end.md` — 4-step skill: full HANDOFF.md rewrite, knowledge promotion with duplicate detection + domain priority rule + `used_in` wikilink, `git status` guard + commit+push on approval
- `sync-vault.md` — on-demand `vault-sync.py --once` with working directory check and result report
- `promote.md` — standalone knowledge promotion: identify candidates, domain priority rule, duplicate check, propose note, write to vault with `used_in` wikilink, confirm

---

### IMP-011 — /new-project global skill + setup.ps1
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 3

**Problem:** No automated project initialization flow. Engineers had to copy the template folder, rename files, and fill placeholders manually — a slow and error-prone process with no guidance.

**Change applied:**
- Added `new-project.md` to `claude-global-config/commands/` (global skill, available in any directory).
- Added `setup.ps1` to `claude-global-config/` — checks Python version, installs `watchdog` and `PyYAML`, verifies `gh` auth, installs the `/new-project` global skill.
- `/new-project` runs three phases: Phase 1 (runs `firmware-init.py`, then `git init` + `gh repo create`), Phase 2 (design review interview → `DESIGN-REVIEW.md` → review pause), Phase 3 (technical kickoff interview → fills `CLAUDE.md`, `FSD.md`, `HARDWARE.md`, `PROTOCOL.md` → runs `vault-sync.py --once` → opens VS Code).

---

### IMP-010 — firmware-init.py: project initialization script
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 2

**Problem:** Project initialization required manual folder copy, placeholder replacement, and vault folder creation. No machine-readable link between the local project and its vault location.

**Change applied:** Added `firmware-init.py` — a Python script that:
- Auto-detects the Obsidian vault path from common Windows locations
- Collects: Main Project, Sub-Project, Component, Task, project name (kebab-case), Primary MCU/Board
- Asks whether the project builds on predecessors (fills `predecessors:` in VAULT-BLUEPRINT.md)
- Copies template to `C:\Desktop\Projects\{project-name}\` using `shutil.copytree` (excludes `.git`, `CLAUDE.local.md`, `__pycache__`, `*.pyc`)
- Creates the vault folder hierarchy: `01 - Projects\{Main}\{Sub}\{Component}\{Task}\{project-name}\`
- Writes `VAULT-BLUEPRINT.md` with all fields populated
- Creates or updates `00-overview.md` at the component level

---

### IMP-009 — vault-sync.py: two-way file sync between local project and Obsidian vault
**Priority:** High
**Status:** Applied — v2.0.0
**Proposed:** 2026-03-01
**Applied:** 2026-03-01
**Source:** Phase 2

**Problem:** Documentation existed in two places (local project folder and Obsidian vault) with no automated sync. Engineers had to manually copy files, leading to stale docs in both directions.

**Change applied:** Added `vault-sync.py` — a Python script (watchdog + PyYAML) that:
- Reads `VAULT-BLUEPRINT.md` to discover local and vault paths and the sync whitelist
- Maintains `.vault-sync-state.json` (SHA-256 checksums, gitignored) to track the last-synced state of each file
- Watches both local and vault directories using dual watchdog observers (2 s local debounce / 5 s vault debounce)
- Applies three-way reconciliation: local-wins, vault-wins, or conflict (never overwrites without detection)
- On conflict: saves the vault version as `{name}.obsidian-{timestamp}{ext}` alongside the local file; alerts printed; conflict persists on every reconciliation until manually resolved
- Enforces single-instance via `.vault-sync.lock` (gitignored)
- Supports `--once` flag for one-shot reconciliation (used by `/sync-vault`)

*(See DECISIONS.md DEC-007 for architecture rationale.)*

---

## Rejected

*(Improvements move here when rejected, with the reason.)*

---

<!-- New improvements go at the top of the Open section -->
<!-- Format: ### IMP-NNN — Short Title -->
