# User Simulation Report — Firmware Project Template CI

**Date:** 2026-03-01
**Persona:** Senior embedded firmware engineer, 10 years experience (STM32, ESP32, RP2040). Regular Claude Code user, unfamiliar with this specific repository's history or governance conventions.
**Entry point:** README.md → WORKFLOW.md → IMPROVEMENTS.md

---

## Summary

| Severity | Count |
|---|---|
| Critical | 1 |
| Major | 4 |
| Minor | 4 |
| **Total** | **9** |

The project's core documentation (WORKFLOW.md, TEMPLATE-GUIDE.md, governance.md) is well-written
and thorough — a first-time user who reads them carefully can understand the system. The dominant
problem is **stale cross-references**: the README advertises version v2.0.0 and 8 open
improvements when the actual state is v3.0.0 with 0 open items. More critically, IMPROVEMENTS.md
contains 23 duplicate "Proposed" entries for improvements that have already been applied — a
data integrity issue that could cause a Claude agent to re-apply completed work.

---

## Findings

### [F1] — README.md version and backlog stats are stale
**Severity:** Major
**Location:** `README.md` — "Current Version" and "Improvement Backlog" sections
**What happened:** README.md says *"Current Version: v2.0.0"* and *"currently 8 open improvements
(IMP-016 through IMP-023)"* with three of them listed as high-priority. Opening IMPROVEMENTS.md
immediately contradicts this: *"No open improvements — all items applied as of v3.0.0."* The
three "high-priority open items" listed in the README (IMP-016, IMP-017, IMP-018) are already
applied.
**Why it matters:** A user or Claude agent reading the README forms a false picture of the project
state. If an agent takes the README at face value, it may try to apply improvements that are
already done. First impressions of an active, maintained project are undermined.

---

### [F2] — IMPROVEMENTS.md contains 23 orphan "Proposed" entries for already-applied improvements ← CRITICAL
**Severity:** Critical
**Location:** `IMPROVEMENTS.md` — between "Applied (v2.1.0–v3.0.0)" and "Applied (v2.0.0)" sections
**What happened:** After the correctly-formatted "Applied (v2.1.0–v3.0.0)" entries (IMP-023 down
to IMP-001 with Status: Applied), the file continues with a second block containing the original
Proposed-status entries for the same improvements: IMP-016 through IMP-023 (Status: Proposed)
followed by IMP-001 through IMP-008 (Status: Proposed). These 23 entries were never removed or
updated when the improvements were applied. They sit between two Applied sections with no
section header, making them indistinguishable from open proposals to a reader scanning the file.
**Why it matters:** A Claude agent asked to "apply the next open improvement" could find these
Proposed entries and attempt to apply improvements that are already applied — overwriting
files like `rtos.md`, `platformio.ini`, or `sync-status.md` that already exist. This is an
active data integrity risk, not just a cosmetic issue. Fix before the next working session.

---

### [F3] — claude-global-config dependency not mentioned in README
**Severity:** Major
**Location:** `README.md` — "How to Work on This Repository"
**What happened:** The README's three working modes make no mention of `claude-global-config`
or its `setup.ps1`. Only WORKFLOW.md (a longer document) mentions that first-time machine
setup requires cloning that separate repository and running its setup script. A user who
follows the README alone doesn't know this dependency exists until they try to use
`/new-project` and find it missing.
**Why it matters:** A user who sets up the system following only the README cannot create
new firmware projects — the `/new-project` skill lives in `claude-global-config`, not here.

---

### [F4] — vault.root must be filled manually but has no documented setup step
**Severity:** Major
**Location:** `VAULT-BLUEPRINT.md` — vault.root field · `README.md` and `CLAUDE.md` — setup sections
**What happened:** `VAULT-BLUEPRINT.md` has `vault.root: "[fill in per machine...]"` as a
placeholder. Running `python vault-sync.py` without filling this produces a cryptic
FileNotFoundError or silent failure — it attempts to use the literal placeholder string as
a filesystem path. Neither README.md, CLAUDE.md, nor WORKFLOW.md mentions filling vault.root
as a required setup step for this CI meta-project specifically (WORKFLOW.md describes it for
downstream firmware projects, not for this repo).
**Why it matters:** Someone cloning this repo and trying to enable vault sync hits an
unexplained error with no path back to the fix.

---

### [F5] — MEMORY.md is undocumented
**Severity:** Minor
**Location:** Project root — `MEMORY.md`
**What happened:** A file called `MEMORY.md` exists in the project root. It is not mentioned
in README.md, TEMPLATE-GUIDE.md, CLAUDE.md, governance.md, or VAULT-BLUEPRINT.md. It does
not appear in the VAULT-BLUEPRINT sync.exclude list, so its sync behavior is undefined. There
is no indication of what it contains, who owns it, or whether a user should read or edit it.
**Why it matters:** A new user sees an unexplained file at the root level with no guidance.
A Claude agent might ignore it, overwrite it, or try to sync it depending on interpretation.

---

### [F6] — /sync-status missing from WORKFLOW.md skills table and Quick Reference
**Severity:** Major
**Location:** `WORKFLOW.md` — skills table (line ~36) and Quick Reference table (line ~370)
**What happened:** The skills overview table lists five skills (new-project, session-start,
session-end, sync-vault, promote) with no mention of `/sync-status`, which was added in v3.0.0
and is present in `.claude/commands/sync-status.md`. The Quick Reference table at the bottom
of WORKFLOW.md is also missing `/sync-status`. An engineer who reads WORKFLOW.md before
opening Claude would not know the skill exists.
**Why it matters:** `/sync-status` exists to answer a specific operational question ("is
vault-sync running?") — the skill that answers it is invisible to users reading the primary
workflow guide.

---

### [F7] — README.md repository structure listing is missing sync-status.md
**Severity:** Minor
**Location:** `README.md` — Repository Structure code block
**What happened:** The structure listing shows four files in `.claude/commands/`
(session-start, session-end, sync-vault, promote) but not `sync-status.md`, which was added
in v3.0.0. The listing gives the impression these are all the available skills.
**Why it matters:** Inconsistent with the actual filesystem; creates confusion when a user
lists the commands folder and finds a file not in the README.

---

### [F8] — WORKFLOW.md audience ambiguity for meta-project users
**Severity:** Minor
**Location:** `WORKFLOW.md` — "First-Time Machine Setup" and "Daily Session Workflow" sections
**What happened:** WORKFLOW.md is written entirely for engineers starting and working on
firmware projects. It uses paths like `cd C:\Desktop\Projects\{project-name}`. A developer
working on this CI repo (improving the template) reads the same document and cannot easily
determine which parts apply to their meta-project work vs. to the downstream firmware
projects they will eventually create.
**Why it matters:** Minor friction for meta-project contributors; they may follow firmware
workflow steps (e.g., `/session-start` with its COM port wizard) in a context where those
steps don't make sense.

---

### [F9] — No current-state summary for this meta-project specifically
**Severity:** Minor
**Location:** `CLAUDE.md` — "Current Status" section
**What happened:** CLAUDE.md's "Current Status" section says *"See @IMPROVEMENTS.md for the
backlog. See @CHANGELOG.md for full version history."* After a week away from the project,
this means reading the full CHANGELOG to understand where things stand. The firmware template
prescribes HANDOFF.md as a session-to-session state document, but the CI meta-project has no
equivalent — the docs/HANDOFF.md here is a blank firmware template, not a meta-project status.
**Why it matters:** Low friction for frequent contributors, but notable inconsistency: the
system the template prescribes (HANDOFF.md) is not used by the project that prescribes it.

---

## Action Plan

### Phase A — Blockers
- **[AP-1]** Remove the 23 orphan "Proposed" entries from `IMPROVEMENTS.md` — IMP-016
  through IMP-023 and IMP-001 through IMP-008 each appear with their original Proposed text
  between the two Applied sections. Delete those entries entirely; the Applied entries above
  them are the canonical record. — fixes [F2]

### Phase B — Major gaps
- **[AP-2]** Update `README.md` "Current Version" to v3.0.0 and rewrite the "Improvement
  Backlog" section to reflect that there are currently 0 open improvements. Remove the three
  stale high-priority item callouts (IMP-016, IMP-017, IMP-018). — fixes [F1]
- **[AP-3]** Add a prerequisite note to `README.md` "How to Work on This Repository": mention
  that first-time machine setup requires cloning `claude-global-config` and running `setup.ps1`,
  linking to the WORKFLOW.md "First-Time Machine Setup" section for details. — fixes [F3]
- **[AP-4]** Add a "Setup (per machine)" note to `README.md` or `CLAUDE.md` that explicitly
  says: *"Fill vault.root in VAULT-BLUEPRINT.md before running vault-sync.py."* One sentence
  is sufficient; the detailed instructions are already in VAULT-BLUEPRINT.md itself. — fixes [F4]
- **[AP-5]** Add `/sync-status` to the WORKFLOW.md skills table and Quick Reference table.
  Skills table row: *"/sync-status | On demand — verify vault-sync.py is running and report
  its PID and last sync state."* — fixes [F6]

### Phase C — Polish
- **[AP-6]** Add `sync-status.md ← /sync-status skill` to the repository structure listing
  in `README.md`. — fixes [F7]
- **[AP-7]** Add a one-sentence explanation of `MEMORY.md` to `README.md` "Repository Structure"
  or to `VAULT-BLUEPRINT.md` sync.exclude list with a comment. Example: *"MEMORY.md — auto-memory
  file maintained by Claude (gitignored, session-local)."* — fixes [F5]
- **[AP-8]** Add a note at the top of `WORKFLOW.md` clarifying that the workflow describes
  usage for downstream firmware projects. For working on this CI repository specifically,
  the three modes in `README.md` / `CLAUDE.md` apply. — fixes [F8]
- **[AP-9]** Add a `## Current State` one-liner to `CLAUDE.md` that is updated each session:
  e.g., *"Last applied: v3.0.0 (2026-03-01). No open improvements."* Keeps it below 5 lines
  and gives any returning agent a fast orientation without reading CHANGELOG. — fixes [F9]
