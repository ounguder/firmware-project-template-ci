# Template Governance Rules

These rules apply ONLY when working inside the `firmware-project-template-ci` folder.
This is a meta-project — the rules govern how the template itself is changed,
not how firmware is written.

---

## Core Principle

**The template is a product. Every change is a deliberate improvement.**

Changes are not made casually. Each improvement is proposed, discussed,
applied, and documented. The goal is a template that gets measurably better
over time — not one that accumulates changes without rationale.

---

## Before Changing Any Template File — ALWAYS

1. Read `IMPROVEMENTS.md` to check if this change is already tracked
2. Read `DECISIONS.md` to check if this contradicts an existing design decision
3. If the change is substantial, state the rationale before applying it
4. After applying, update `CHANGELOG.md` and bump the version

---

## Version Bumping Rules

| Type of change | Version bump | Example |
|---------------|-------------|---------|
| New file added or removed | Major (X.0.0) | Adding `rtos.md` to rules |
| Section added or restructured | Minor (0.X.0) | New section in HANDOFF.md |
| Rule added, wording improved, typo fixed | Patch (0.0.X) | New NEVER rule in safety.md |

Always update the version number in `CHANGELOG.md`. The version in `CHANGELOG.md`
is the authoritative version of the template.

---

## How to Propose an Improvement

When the user describes a problem observed in a real project or a missing feature:

1. Evaluate: Is this a real recurring problem or a one-off?
2. Check: Does it conflict with any existing DECISIONS.md entry?
3. If valid: Add to `IMPROVEMENTS.md` with:
   - A unique ID (`IMP-NNN`, next in sequence)
   - Priority (High / Medium / Low)
   - Status: Proposed
   - The problem it solves
   - The proposed change
   - The expected benefit
4. Do NOT apply the change yet — wait for user approval

---

## How to Apply an Improvement

When the user approves an improvement (e.g. "apply IMP-003"):

1. Read the improvement entry carefully
2. Identify which template files are affected
3. Apply the change — keep template files blank (no project-specific content)
4. Update `IMPROVEMENTS.md`: move the item to the "Applied" section, add CHANGELOG version reference
5. Update `CHANGELOG.md`: add a new entry at the top, bump the version
6. If the change involves a new structural or design decision: add an entry to `DECISIONS.md`
7. Commit: `git commit -m "template vX.Y.Z: [brief description of improvement]"`

---

## What "Keep Template Files Blank" Means

Template files must contain:
- Section headers (`## Section Name`)
- Instruction comments (`<!-- Filled by Claude in Session 1 -->`)
- Blank table structures (headers with no rows)
- `.gitkeep` files in empty directories

Template files must NOT contain:
- Example hardware names, pin numbers, or tool versions
- Imaginary project names or placeholder values like `[e.g. STM32L476]`
- Any content that a Claude agent reading it could mistake for real project data

All examples belong exclusively in `firmware-project-template-example/`.

---

## How to Handle Conflicts with Existing Decisions

If a proposed improvement contradicts a `DECISIONS.md` entry:

1. State the conflict explicitly to the user
2. Present both sides: the original reasoning and the new reasoning
3. Do not apply the change until the user makes a deliberate decision
4. If the user decides to override an existing decision: update `DECISIONS.md`
   to reflect the new reasoning — do not delete the old entry, append to it

---

## Commit Message Format for Template Changes

```
template vX.Y.Z: [brief description]

Applied: IMP-NNN — [improvement title]
Files changed: [list of files]
```

Example:
```
template v1.1.0: add RTOS rules file

Applied: IMP-003 — Add RTOS-specific rules to .claude/rules/
Files changed: .claude/rules/rtos.md (new), CHANGELOG.md, IMPROVEMENTS.md
```
