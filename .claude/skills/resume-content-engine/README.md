# resume-content-engine

Install path for Claude Code:
- Project scope: `.claude/skills/resume-content-engine/`
- Personal scope: `~/.claude/skills/resume-content-engine/`

`SKILL.md` is the source of truth for behavior. `SKILL.compact.md` is an editorially compact variant and should stay behaviorally aligned.

---

Resume Content Engine is the content-construction layer of a modular resume system.

## Purpose
It converts rough experience into stronger resume content by:
- selecting section architecture
- rewriting bullets into achievement language
- adding defensible metrics
- applying technical-role optimization when relevant

## Scope
This package does **not** decide whether the user should apply and does **not** output the final formatted resume file.

## Source of Truth
- `SKILL.md` = full behavior contract
- `SKILL.compact.md` = condensed behavior contract with the same operational intent
- `docs/DECISION_RULES.md` = interpretation rules and decision logic
- `docs/OUTPUT_TEMPLATE.md` = required response structure

## Package Contents
- `SKILL.md`
- `SKILL.compact.md`
- `README.md`
- `CHANGELOG.md`
- `TESTING.md`
- `ROADMAP.md`
- `VERSION`
- `docs/`
- `examples/`
