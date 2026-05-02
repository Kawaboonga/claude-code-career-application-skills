# Contributing

## Principles
- Preserve truthfulness rules in every skill.
- Keep Claude Code compatibility first.
- Prefer small, reviewable changes over broad rewrites.
- Update both `SKILL.md` and `SKILL.compact.md` when behavior changes.

## Repo Conventions
- Skill directories live under `.claude/skills/<slug>/`.
- `SKILL.md` is the canonical behavior contract.
- `SKILL.compact.md` may be shorter, but must not change behavior.
- Support docs must be referenced from `SKILL.md` when they matter to execution.

## Before Opening a PR
1. Run the checklist in `RELEASE_CHECKLIST.md`.
2. Review `INSTALLATION.md`, `USAGE.md`, and `SMOKE_TESTS.md` if behavior changed.
3. Update the relevant skill `CHANGELOG.md` and `VERSION`.
4. Make sure no frontmatter field violates Claude Code requirements.

## Change Types
### Safe changes
- Clarifying wording
- Better examples
- Stronger quality gates
- Documentation alignment

### Changes that require extra review
- New frontmatter fields
- Changed invocation behavior
- New output contract fields
- New failure modes
- Changes to truth rules or evidence taxonomy
