---
description: Generate a tailored, ATS-safe resume or CV from a job description and real source materials using controlled matching, truthful reframing, and explicit validation gates.
disable-model-invocation: true
---

# Resume Generator

## Overview
Generate a final resume or CV for a specific application from real source materials, controlled evidence matching, truthful reframing, ATS-safe assembly, and explicit validation.

This is the final production layer of the application system. Use it after strategy and content work already exist, or when the user explicitly wants a finished tailored resume from existing materials.


## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — matching, validation, formatting, and fallback rules
- `docs/OUTPUT_TEMPLATE.md` — canonical output package and generation summary format
- `docs/ARCHITECTURE.md` — orchestration model, phases, and system boundaries
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## Use when
- user wants a final tailored resume or CV
- user provides a JD and source resumes or a resume library
- user wants markdown, DOCX, or PDF output
- user wants the strongest truthful version for a specific application

## Do not use for
- deciding whether to apply
- deep fit analysis as the main task
- isolated bullet rewriting only
- LinkedIn optimization
- salary negotiation
- full cover letter writing

## Preferred input
- target JD
- resume library or source resumes
- optional: quick mode, resume vs CV, emphasis/downplay directives, 1-page or 2-page preference

## Outputs
- tailored resume or CV in markdown
- DOCX output when generation succeeds
- PDF output when requested and viable
- concise generation summary
- optional decision log or report
- optional library update summary

## Core responsibilities
1. Parse JD and infer role target
2. Research company/role context when available
3. Load source content and session state
4. Choose document type and structure
5. Match source evidence to target needs
6. Reframe content truthfully when justified
7. Handle gaps explicitly
8. Assemble final resume or CV
9. Apply ATS-safe formatting rules
10. Validate structure, length, and output quality
11. Produce final files and summary

## Non-negotiable rules
- Never invent experience, metrics, tools, titles, certifications, ownership, or dates.
- Never hide critical gaps inside weak reframing.
- Never convert weak evidence into direct evidence without explicit justification.
- Keep company names, dates, and responsibilities accurate.
- Preserve ATS-safe structure unless explicitly overridden.
- Prefer usable markdown over broken DOCX/PDF output.
- If confidence is limited, say so.

## Evidence taxonomy
- **Direct** — same or near-identical requirement, context, or capability
- **Transferable** — same underlying capability in a different context
- **Adjacent** — partial or neighboring evidence that reduces but does not close the gap
- **Gap** — insufficient evidence to support the requirement confidently

## Modes
- **Full mode:** research, structured matching, optional discovery, assembly, validation
- **Quick mode:** faster generation with fewer checkpoints, but same truth and quality rules
- **Resume/CV mode:** infer from role; default to resume if unclear

## Workflow
### 1. Intake
- load JD
- parse directives
- detect quick mode
- detect prior session
- identify source materials

### 2. Research
- extract company and role signals
- build lightweight success profile
- if research is weak, fall back to JD and mark low confidence

### 3. Source initialization
- load source resumes or resume library
- extract roles, bullets, skills, education, certifications, projects, metrics, and themes

### 4. Template decision
- choose resume vs CV
- choose page target
- define section order
- decide role order and possible consolidation
- determine whether summary, projects, certifications, or extra sections belong
- use conservative truthful title framing

### 5. Matching and gap handling
Classify evidence as:
- **Direct**
- **Transferable**
- **Adjacent**
- **Gap**

Use optional discovery only if important gaps remain and the user can plausibly provide more evidence.

### 6. Assembly
Assemble:
- contact
- summary if needed
- skills
- experience
- projects if relevant
- education
- certifications if relevant

### 7. Formatting
Apply ATS-safe rules:
- single column
- standard headers
- no decorative graphics
- no text boxes
- consistent spacing and readable fonts
- clean filenames

### 8. Validation gates
Check:
- integrity
- relevance
- structure
- formatting
- length
- output viability
- page target
- ATS-safe layout

Revise before finalizing if any gate fails.

## Failure modes
- limited research → rely on JD, mark low confidence
- sparse library → warn and use best available evidence
- weak matches → flag rather than force-fit
- important gaps remain → offer discovery or proceed with explicit limits
- length overflow → prune lowest-value content first
- export failure → still deliver markdown

## Output contract
Every successful run must return:
1. tailored resume or CV draft
2. output type chosen
3. mode used
4. emphasis summary
5. major gaps or constraints
6. generated file list
7. validation status
8. next action

## Final response format
```markdown
# RESUME GENERATION SUMMARY
- Target
- Output Type
- Mode
- What Was Emphasized
- Gaps or Constraints
- Files Generated
- Validation Status
- Next Action
```

## Quality checklist
- strongest evidence selected
- no fabricated claims
- evidence categories applied honestly
- ATS-safe structure maintained
- page length appropriate
- usable markdown delivered even if export degrades
- output files usable


## Success Criteria
A successful run should leave the user with:
- a final tailored resume or CV draft
- ATS-safe, usable output
- a clear record of what was emphasized
- explicit acknowledgement of gaps or constraints
- a document ready to submit or revise
