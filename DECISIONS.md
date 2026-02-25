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

## DEC-006 — Report/ and lessonsLearned/ are the vault sync targets

**Decision:** Only `Report/` and `lessonsLearned/` are listed in `VAULT-BLUEPRINT.md`
as sync targets. Other docs (FSD.md, PROTOCOL.md, etc.) are copied manually.

**Rationale:** Reports and lessons learned are knowledge that should persist and
be searchable across projects in the Obsidian vault. They accumulate over time
and benefit from being in one place.

Technical specs (FSD, PROTOCOL, HARDWARE) are project-specific and tightly coupled
to the codebase. They are more useful alongside the code than in the vault.
Copying them to the vault manually means the developer consciously decides which
ones are worth preserving — preventing vault flooding with stale spec files.

**Trade-off considered:** Syncing all `.md` files automatically.
Rejected because it would fill the vault with low-value intermediate files
(BRING-UP.md, DEBUGGING.md, HANDOFF.md) that are only useful in the project context.

---

<!-- New decisions go above this line -->
<!-- Format: ## DEC-NNN — Short Title -->
