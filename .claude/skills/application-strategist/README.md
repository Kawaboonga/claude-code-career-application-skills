# application-strategist

Install path for Claude Code:
- Project scope: `.claude/skills/application-strategist/`
- Personal scope: `~/.claude/skills/application-strategist/`

`SKILL.md` is the source of truth for behavior. `SKILL.compact.md` is an editorially compact variant and should stay behaviorally aligned.

---

Application Strategist is a **pre-generation application strategy skill**.

Its job is to answer three questions before a resume is rewritten or generated:
1. **Should the user apply?**
2. **How should the user be positioned?**
3. **What must change in the resume to improve fit without breaking truthfulness?**

This package is designed as a stable, maintainable skill bundle rather than a one-file prompt dump.

## Product Boundary

Application Strategist does **not**:
- generate the final resume file
- format DOCX or PDF output
- write a full cover letter
- negotiate salary
- optimize LinkedIn

It produces the strategic layer that downstream resume or cover-letter workflows can execute.

## Package Structure

- `SKILL.md` — primary behavior contract and operating specification
- `SKILL.compact.md` — reduced version for lighter usage or faster iteration
- `VERSION` — current package version
- `CHANGELOG.md` — release history
- `TESTING.md` — validation checklist and regression guidance
- `ROADMAP.md` — planned enhancements and constraints
- `docs/ARCHITECTURE.md` — fusion model and system boundaries
- `docs/DECISION_RULES.md` — scoring, recommendation, and truthfulness rules
- `docs/OUTPUT_TEMPLATE.md` — required response shape
- `examples/EXAMPLE_INPUTS.md` — canonical input patterns
- `examples/EXAMPLE_OUTPUT.md` — canonical response example

## Single Source of Truth

Use the files in this order:

1. **`SKILL.md`** — authoritative behavior contract
2. **`docs/DECISION_RULES.md`** — interpretation rules and recommendation logic
3. **`docs/OUTPUT_TEMPLATE.md`** — required output structure
4. **`examples/`** — examples only; not authoritative over the contract

If any support document conflicts with `SKILL.md`, `SKILL.md` wins.

## Intended Workflow

1. Run `Application Strategist` on a job description and the user's current background
2. Review fit score, fit category, gaps, and positioning strategy
3. Apply the tailoring plan to the master resume or hand off to a resume-generation workflow
4. Optionally use the cover-letter talking points in a downstream writing step

## Design Goals

This package is optimized for:
- truthful fit analysis
- actionable tailoring guidance
- support for hybrid and transferable backgrounds
- modular maintenance
- clean handoff to downstream resume-generation systems

It is intentionally **not** optimized to be an all-in-one job-search agent.
