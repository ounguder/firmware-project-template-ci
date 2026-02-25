# Improvement Backlog — Firmware Project Template CI

Proposed improvements to the template. Each item is evaluated, prioritised,
and applied when approved. Applied items move to CHANGELOG.md.

Priority: **High** / **Medium** / **Low**
Status: **Proposed** / **Approved** / **In Progress** / **Applied** / **Rejected**

---

## Open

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

*(Improvements move here when they are applied, with a reference to the CHANGELOG version.)*

---

## Rejected

*(Improvements move here when rejected, with the reason.)*

---

<!-- New improvements go at the top of the Open section -->
<!-- Format: ### IMP-NNN — Short Title -->
