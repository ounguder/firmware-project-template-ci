# Changelog — Firmware Project Template CI

All changes to the template are logged here.
Format: `[version] — YYYY-MM-DD — brief description`

Versioning scheme:
- **Major (X.0.0):** structural change — new file, removed file, renamed section
- **Minor (0.X.0):** content improvement — new rule, expanded section, new example
- **Patch (0.0.X):** correction — typo, clarification, fixed example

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
