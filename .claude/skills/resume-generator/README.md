# resume-generator

Install path for Claude Code:
- Project scope: `.claude/skills/resume-generator/`
- Personal scope: `~/.claude/skills/resume-generator/`

`SKILL.md` is the source of truth for behavior. `SKILL.compact.md` is an editorially compact variant and should stay behaviorally aligned.

---

Resume Generator is the final document-production skill in the application workflow.

It turns a target job description plus real source materials into a final resume or CV that is:
- tailored to the role
- ATS-safe
- grounded in real evidence
- validated before delivery

## Position in the system

Recommended order:
1. **Application Strategist** — analyze role, fit, and positioning
2. **Resume Content Engine** — improve and structure content
3. **Resume Generator** — assemble, format, validate, and deliver the final document

## Source of truth
- `SKILL.md` — full behavior contract
- `SKILL.compact.md` — compact behavior contract with same operational intent
- `docs/DECISION_RULES.md` — interpretation rules and evidence handling
- `docs/OUTPUT_TEMPLATE.md` — expected output shape

## What this skill owns
- final document assembly
- evidence matching and safe reframing
- ATS-safe formatting defaults
- output validation
- file generation summary

## What this skill does not own
- deciding whether to apply
- full salary strategy
- isolated bullet writing as a standalone task
- full cover letter generation

## Design hierarchy
- `resume-tailoring` logic provides orchestration and evidence matching
- `make-resume` logic provides rigor, gating, and resumable execution
- `resume-formatter` logic provides ATS-safe layout and file hygiene
