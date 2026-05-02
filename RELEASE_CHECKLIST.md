# Release Checklist

## Structural
- [ ] All skills live under `.claude/skills/<slug>/`
- [ ] Every skill has `SKILL.md`
- [ ] Every release-ready skill has `SKILL.compact.md`
- [ ] `README.md`, `INSTALLATION.md`, `USAGE.md`, and `SMOKE_TESTS.md` are current

## Claude Code Compatibility
- [ ] Frontmatter uses valid keys only
- [ ] No invalid `name:` values with spaces/capital letters
- [ ] `disable-model-invocation` is intentional where used
- [ ] Support files referenced from `SKILL.md` when operationally relevant

## Behavior
- [ ] `SKILL.md` and `SKILL.compact.md` align in behavior
- [ ] Output contract is explicit
- [ ] Truth rules are explicit
- [ ] Failure modes are explicit
- [ ] Quality gates are explicit

## Documentation
- [ ] `CHANGELOG.md` updated
- [ ] `VERSION` updated
- [ ] Examples still reflect current behavior
- [ ] Audit reports remain accurate or are superseded

## Validation
- [ ] Smoke tests reviewed
- [ ] Package zip regenerated
- [ ] Install path tested conceptually for project and global scope
