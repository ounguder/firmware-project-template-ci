# Design Decisions — Firmware Project Template CI

This file records the key structural and design decisions made about the template,
and the reasoning behind each. When a future session proposes changing something
fundamental, read this file first to understand why it was done this way.

---

## DEC-001 — CLAUDE.md kept under 150 lines

**Decision:** CLAUDE.md must not exceed ~150 lines. All detailed content is moved
to `.claude/rules/` files or `docs/` files and imported via `@` references.

**Rationale:** Claude Code loads CLAUDE.md in full at every session startup.
If the file becomes too long, Claude begins to deprioritise or ignore rules
stated earlier in the file. The `@import` mechanism allows unlimited detail
without burdening the primary context. Think of CLAUDE.md as the cockpit
instrument panel — it shows the critical indicators and points to the manuals,
but does not contain the manuals.

**Trade-off considered:** A single long CLAUDE.md is simpler. Rejected because
observed behaviour in long CLAUDE.md files shows rule adherence degrades past ~200 lines.

---

## DEC-002 — Rules split into three separate files

**Decision:** `.claude/rules/` contains three files: `coding-style.md`,
`hardware.md`, and `safety.md` — not one combined `rules.md`.

**Rationale:** Each file has a distinct audience and update frequency.
`safety.md` changes rarely (project-wide hard rules). `hardware.md` changes
when the PCB revision changes. `coding-style.md` changes when the team
agrees on a new convention. Separating them makes it easier to update one
without touching the others, and makes it clear which domain a rule belongs to.

**Trade-off considered:** A single `rules.md` is simpler. Rejected because
mixed-domain files make rules harder to find and tend to grow without discipline.

---

## DEC-003 — Template files are blank; examples are in a separate folder

**Decision:** All template files (`CLAUDE.md`, `docs/*.md`, `.claude/rules/*.md`)
contain only section headers and a single instruction comment. No example content.
All examples live in `firmware-project-template-example/`.

**Rationale:** When Claude reads a CLAUDE.md that already contains example hardware
specs (e.g. `MCU: STM32L476RG`), it may treat those as real project specs in Session 1
and skip the corresponding interview questions. This is a correctness problem — the agent
makes assumptions about hardware it has not been told about. Keeping template files blank
forces Claude to ask questions and fill the files from actual answers.

**Trade-off considered:** Pre-filled templates with `[PLACEHOLDER]` markers were tried.
Rejected because Claude reads the surrounding example text and is still influenced by it.
Complete separation into blank template + rich example folder eliminates the ambiguity.

---

## DEC-004 — VAULT-BLUEPRINT.md uses YAML frontmatter

**Decision:** `VAULT-BLUEPRINT.md` encodes the vault sync configuration in YAML frontmatter,
with a human-readable Markdown body explaining how it works.

**Rationale:** YAML frontmatter is:
- Parseable by any language without a custom parser (Python `yaml`, Node.js `gray-matter`, etc.)
- Already familiar from Obsidian, Jekyll, Hugo, and other tools in the ecosystem
- Invisible to casual readers who only see the Markdown body
- Editable by hand without special tooling

Alternative formats considered:
- JSON sidecar file (`.vault-blueprint.json`): machine-readable but not human-friendly, separate file
- Inline markdown table: human-readable but hard to parse reliably
- `.env`-style key=value: too flat for nested hierarchy

YAML frontmatter in a `.md` file was chosen because it serves both audiences (human and machine)
in a single file that travels with the project repo.

---

## DEC-005 — HANDOFF.md updated at the end of every session

**Decision:** Claude updates `docs/HANDOFF.md` at the end of every working session,
before committing. This is non-negotiable.

**Rationale:** Claude has no persistent memory across sessions. The only context
bridge between sessions is the files in the repository. `CLAUDE.md` provides
stable project context (hardware, rules, toolchain). `HANDOFF.md` provides
dynamic session context (what was done today, what is in progress, what is next,
and any non-obvious information the next session must know).

Without `HANDOFF.md`, every session starts cold. The next Claude instance would
have to re-read all source files to reconstruct what state the project is in.
With a well-written `HANDOFF.md`, the next session is productive within seconds.

**Trade-off considered:** Using git commit messages as the handoff mechanism.
Rejected because commit messages are too brief and not read by Claude at startup.

---

## DEC-006 — Sync scope: docs/, Report/, lessonsLearned/, CLAUDE.md, VAULT-BLUEPRINT.md, .claude/rules/

**Decision:** `vault-sync.py` syncs the following paths from local project to vault (and back):
`docs/`, `Report/`, `lessonsLearned/`, `CLAUDE.md`, `VAULT-BLUEPRINT.md`, `.claude/rules/`.
Source code (`src/`, `include/`, `tests/`) and machine-specific files (`CLAUDE.local.md`) are excluded.

**Note (superseding v1.0.0 decision):** The original v1.0.0 decision restricted sync to
`Report/` and `lessonsLearned/` only, with other docs copied manually. This was revised
at v2.0.0 when `vault-sync.py` replaced the manual copy approach. The expanded scope
allows Obsidian to be a full documentation editing surface — not just an archive.

**Rationale for full docs/ sync:**
`docs/FSD.md`, `docs/HARDWARE.md`, and `docs/PROTOCOL.md` are actively edited during
development. Engineers need to be able to open them in Obsidian (graph view, backlinks,
Dataview) and have changes propagate back automatically. The two-way sync and conflict
detection in `vault-sync.py` make this safe without the risk of silent overwrites.

**Rationale for excluding source code:**
`src/`, `include/`, `tests/` belong in GitHub — the canonical code store. The vault is
documentation-only. Keeping code and docs in their respective canonical systems prevents
confusion about which is authoritative.

**Trade-off considered:** Syncing ALL `.md` files automatically (including HANDOFF.md,
DEBUGGING.md, BRING-UP.md). This would flood the vault with files useful only in-project
context. The explicit whitelist keeps vault content high-value.

---

## DEC-007 — vault-sync.py architecture: SHA-256 state, three-way logic, lockfile

**Decision:** `vault-sync.py` uses:
- A SHA-256 checksum state file (`.vault-sync-state.json`) as the "last known good" baseline
- Three-way reconciliation logic (not simple timestamp or overwrite)
- A lockfile (`.vault-sync.lock`) to enforce single-instance per project
- Separate debounce timers (2 s local / 5 s vault) to absorb burst saves

**Rationale for three-way logic:**
Simple "newer wins" timestamp logic is unreliable on Windows (FAT, network shares, Obsidian
Sync writes at unpredictable times). SHA-256 checksums are content-addressable and do not
depend on filesystem timestamps. Three-way logic (local changed, vault changed, both changed)
makes the source of truth explicit and surfaces conflicts rather than silently discarding edits.

**Rationale for separate debounce timers:**
VS Code triggers rapid save events on auto-format (2 s debounce absorbs these).
Obsidian Sync may write a file in multiple bursts as it downloads and patches (5 s debounce
waits for the write to settle before reading the file).

**Rationale for conflict behavior:**
On conflict (both sides changed since last sync), the vault version is saved as
`{file}.obsidian-{timestamp}.md` alongside the local file. State is NOT updated.
This means the conflict is re-detected on every reconciliation until manually resolved —
it is never silently forgotten. The engineer sees the alert on every startup until they merge.

**Trade-off considered:** Git-style three-way merge (auto-merge non-overlapping changes).
Rejected because the files are Markdown documents, not code — partial merges can produce
invalid structure (broken YAML frontmatter, table formatting). Better to show the conflict
clearly and let the engineer merge manually.

---

## DEC-008 — Skills (.claude/commands/) as encoded workflow containers

**Decision:** Recurring workflows (session start, session end, vault sync, knowledge promotion)
are encoded as `.md` files in `.claude/commands/`. Each skill file contains step-by-step
instructions Claude executes when invoked via `/skill-name`.

**Rationale:**
Without encoded skills, every session requires re-explaining the workflow to Claude from scratch.
This produces inconsistent results and erodes the session setup time budget. Skill files make
the workflow deterministic: every `/session-start` runs the same 6 steps in the same order,
regardless of which machine or which Claude instance is used.

Skill files are version-controlled alongside the template. Improvements to the workflow
(e.g. adding a step to /session-end) propagate to all future projects automatically by
updating the template — no per-project edits needed.

**Trade-off considered:** Encoding workflows in CLAUDE.md as a long "Session Protocol" section.
Rejected because (a) it would push CLAUDE.md well beyond the 150-line limit (see DEC-001),
and (b) CLAUDE.md is read entirely at every session start — long protocol text would compete
with hardware and rules for attention. Skills are loaded on-demand when the user invokes them.

---

<!-- New decisions go above this line -->
<!-- Format: ## DEC-NNN — Short Title -->
