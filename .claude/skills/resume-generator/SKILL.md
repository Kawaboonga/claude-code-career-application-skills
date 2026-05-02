---
description: Generate a tailored, ATS-safe resume or CV from a job description and real source materials using controlled matching, truthful reframing, and explicit validation gates.
disable-model-invocation: true
---

# Resume Generator

## Overview

Generates a final resume or CV for a specific application by combining:
- target-role and company context
- source resume materials or a resume library
- controlled evidence matching
- truthful reframing when justified
- ATS-safe document assembly
- explicit output validation

This skill is the **final production layer** of the application system.
It should be used after strategy and content work are already defined, or when the user explicitly wants a final tailored resume generated from existing materials.

**Core Principle:** Truth-preserving generation.
The skill may reorganize, prioritize, condense, reframe, and format content, but it must never invent experience, dates, tools, certifications, metrics, titles, or outcomes.

**Primary Objective:** Produce a usable, tailored, scannable, ATS-safe resume or CV from real evidence.

---


## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — matching, validation, formatting, and fallback rules
- `docs/OUTPUT_TEMPLATE.md` — canonical output package and generation summary format
- `docs/ARCHITECTURE.md` — orchestration model, phases, and system boundaries
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## When to Use

Use this skill when the user:
- wants a final tailored resume or CV for a specific role
- provides a job description and source resumes or a resume library
- wants output in markdown, DOCX, or PDF
- wants the best available real evidence selected and assembled
- wants document-level validation, not just content suggestions
- needs final output that balances truthfulness, relevance, formatting, and ATS compatibility

Typical prompts:
- “Generate my resume for this role”
- “Create a tailored resume from this JD”
- “Build a final ATS-safe resume for this application”
- “Use my source resumes and make the strongest final version for this job”

### Do NOT use for
- deciding whether the user should apply in the first place
- deep fit analysis as the primary task
- isolated bullet rewriting without full document assembly
- salary negotiation
- LinkedIn optimization
- full cover letter writing

Use upstream skills first if the user still needs:
- fit scoring or go/no-go recommendation
- positioning strategy
- section content development
- bullet creation from scratch

---

## Preferred Input

Best case:
1. Target job description
2. Resume library location or one or more source resumes
3. Optional generation directives:
   - Quick mode
   - 1-page resume
   - 2-page resume
   - CV
   - emphasize / downplay instructions
   - target angle or narrative

Accepted inputs:
- JD text pasted inline
- JD file path
- JD URL when accessible
- one or more source resumes
- a directory of markdown resumes
- prior session files if resuming generation

---

## Outputs

This skill may generate:
- tailored resume in markdown
- tailored resume in DOCX
- tailored resume in PDF
- generation report / decision log
- updated session metadata
- optional library update summary

At minimum, every successful run must produce one usable text-based resume output.

---

## Core Responsibilities

The skill must:
1. Parse the JD and infer the target role shape
2. Research company and role context when useful and available
3. Load source materials or resume library content
4. Build or resume a generation session
5. Choose document type and structure
6. Match source evidence to target needs
7. Reframe content truthfully when justified
8. Detect and handle gaps explicitly
9. Assemble a final resume or CV
10. Apply ATS-safe formatting rules
11. Validate length, structure, and output quality
12. Produce final files and a concise generation summary

---

## Non-Negotiable Rules

- Never invent experience, metrics, tools, ownership, titles, certifications, or dates.
- Never convert weak evidence into direct evidence without explicit justification.
- Keep company names, dates, and core responsibilities accurate.
- Preserve ATS-safe structure unless the user explicitly requests otherwise.
- Prefer markdown-only output over broken DOCX/PDF output.
- If matching, research, or formatting confidence is limited, say so.
- If a critical requirement lacks strong evidence, flag it rather than hiding it.
- If validation gates fail, revise before finalizing.

---

## Evidence Taxonomy

Classify all major evidence as one of:
- **Direct** — same or near-identical requirement, context, or capability
- **Transferable** — same underlying capability in a different context
- **Adjacent** — partial or neighboring evidence that reduces but does not close the gap
- **Gap** — insufficient evidence to support the requirement confidently

Do not collapse these categories into each other.

---

## Modes

### 1. Full Mode
Use when the user wants the strongest, most controlled output.

Includes:
- research
- template decision
- structured evidence matching
- optional discovery
- generation
- validation
- revision loop

### 2. Quick Mode
Use when speed matters more than exhaustive discovery.

Quick mode may:
- reduce interactive checkpoints
- use strongest available evidence immediately
- skip optional discovery
- default to a standard resume format
- provide fewer alternates

Quick mode must still preserve:
- truth rules
- ATS-safe structure
- output validation gates

### 3. Resume vs CV Mode
Infer from the role and user instructions.

Default rules:
- Industry / business / product / tech application → resume
- Research / academic / publication-heavy application → CV
- If unclear, default to a 1–2 page resume

---

## Workflow

## Phase 1: Intake and Session Setup

### Goal
Establish a stable generation context.

### Tasks
- read the JD or target-role input
- parse any focus directives
- detect quick mode if specified
- detect whether a prior session exists
- determine whether target output is resume or CV
- locate source materials:
  - resume library
  - source resumes
  - structured content files
  - prior session metadata

### If prior session exists
Resume from the latest valid checkpoint rather than restarting from zero.

### Output of Phase 1
A valid generation context containing:
- target role
- source material location
- generation mode
- output target
- session state

---

## Phase 2: Research and Success Profile

### Goal
Understand the target beyond the raw JD.

### Research areas
- company mission, product, or business context
- recent company or product signals
- hiring context or role language
- technology or domain emphasis
- likely reviewer lens and role archetype

### If research is limited
Use the JD as the primary source of truth and mark company context as low confidence.

### Output of Phase 2
A lightweight success profile containing:
- top requirements
- domain signals
- language to mirror
- likely reviewer lens
- key narrative angle for the resume

---

## Phase 3: Source Initialization

### Goal
Extract usable evidence from real source materials.

### Tasks
- load source resumes or resume library
- extract roles, bullets, skills, education, certifications, projects, and visible metrics
- identify themes, repeated strengths, and formatting preferences
- detect evidence density and likely gaps

### If source materials are sparse
Warn the user and proceed with best available evidence.

### Output of Phase 3
A working evidence pool with:
- roles
- bullets
- metrics
- skills
- projects
- education / certifications
- user formatting defaults where inferable

---

## Phase 4: Template and Structure Decision

### Goal
Decide what kind of document should be built.

### Tasks
- choose resume vs CV
- choose 1-page vs 2-page target when applicable
- define section order
- decide whether summary is needed
- decide whether projects, certifications, additional sections, or bridge sections belong
- decide role order and whether any same-company roles should be consolidated
- choose truthful title framing when beneficial and defensible

### Constraints
- do not merge roles across different companies
- do not inflate title seniority
- do not add sections that dilute relevance

### Output of Phase 4
A document skeleton specifying:
- section order
- page target
- role order
- role consolidation choices
- optional section inclusion/exclusion

---

## Phase 5: Matching and Gap Handling

### Goal
Assign the strongest available evidence to the right document slots.

### Tasks
- score source bullets and achievements against target needs
- rank evidence by directness, transferability, adjacency, and impact
- select best candidates for each role and section
- identify unresolved gaps
- decide whether reframing is justified
- optionally trigger discovery when key evidence is missing but plausibly recoverable

### Optional discovery
Only use discovery if:
- important gaps remain
- the user likely has undocumented evidence
- the extra interaction is worth the improvement

### If a gap remains
Do one of the following explicitly:
- use best available evidence with correct labeling
- reduce emphasis or remove the slot
- note the gap for interview or cover letter handling

### Output of Phase 5
A fully mapped content plan with:
- chosen evidence
- evidence confidence by section
- any reframing applied
- gap handling decisions

---

## Phase 6: Assembly

### Goal
Turn the mapped evidence into a final document draft.

### Assemble in this order
- contact block
- summary if needed
- skills or technical skills
- professional experience
- projects if relevant
- education
- certifications or additional sections if relevant

### Assembly rules
- prioritize strongest evidence first
- keep bullets scannable and achievement-led
- maintain consistent tense and structure
- avoid repetition across roles
- maintain relevance discipline; remove filler

### Output of Phase 6
A complete resume or CV draft in text form.

---

## Phase 7: Formatting

### Goal
Apply ATS-safe, recruiter-readable presentation rules.

### ATS-safe formatting defaults
- single column layout
- standard section headers
- no text boxes, graphics, charts, or decorative elements
- no headers/footers for critical contact data
- consistent spacing and typography
- readable font sizing
- clean date formatting
- clear contact block in document body

### Formatting defaults
- standard fonts only
- body text 10–12 pt equivalent
- section headers clear and recognizable
- margins typically 0.5" to 1"
- 1–2 line bullets preferred
- filename should be clean and role-specific

### If multiple output formats are requested
Generate the cleanest reliable version first, then derive the rest.

### Output of Phase 7
ATS-safe formatted output candidates.

---

## Phase 8: Validation Gates

### Goal
Prevent weak or broken final output.

### Required gates
- **Integrity Gate** — no fabricated claims, dates, titles, or metrics
- **Relevance Gate** — strongest evidence leads, weak filler removed
- **Structure Gate** — section order and inclusion support target role
- **Formatting Gate** — ATS-safe and visually scannable
- **Length Gate** — page target respected where possible
- **Output Gate** — final files are usable and coherent

### If available in the implementation
Also enforce:
- char-count or bullet-length gates
- page fill checks
- compile/export success checks
- broken-link or missing-file checks

### If any gate fails
Revise before finalizing.

---

## Failure Modes

- **Limited research** → rely on JD and mark company context low confidence
- **Sparse source materials** → warn and use best available evidence only
- **Weak matches** → flag rather than force-fit
- **Length overflow** → prune lowest-value content first
- **Export failure** → still deliver markdown and explain the limitation
- **Ambiguous title reframing** → choose the more conservative truthful option
- **Unclear role type** → default to the simpler resume form and note uncertainty

---

## Output Contract

Every successful run must return:
1. a tailored resume or CV draft
2. chosen output type
3. chosen mode
4. emphasis summary
5. major gaps or constraints
6. generated file list
7. validation status
8. next action or revision path

If multiple files are generated, identify each file clearly.

---

## Final Response Format

```markdown
# RESUME GENERATION SUMMARY
- Target:
- Output Type:
- Mode:
- What Was Emphasized:
- Gaps or Constraints:
- Files Generated:
- Validation Status:
- Next Action:
```

---

## Quality Checklist

Before finalizing, verify:
- strongest available evidence was selected
- no fabricated claims were introduced
- evidence taxonomy was respected
- ATS-safe structure was maintained
- page length is appropriate to target output
- generated files are usable
- summary and skills sections support the target role
- weak or low-value content was pruned where needed

---

## Success Criteria

A successful run of this skill should leave the user with:
- a final tailored resume or CV draft
- output that is usable, scannable, and ATS-safe
- a clear record of what was emphasized
- explicit acknowledgement of gaps or constraints
- a document strong enough to submit or revise, not just review
