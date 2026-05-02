---
description: Analyze a job description, assess fit, classify evidence and gaps, and produce a truthful resume-tailoring strategy.
---

# Application Strategist

## Overview
Analyze a target role before resume generation.

This skill decides whether the user should pursue the role, how they should be positioned, which evidence is direct vs transferable vs adjacent vs missing, and what should change in the resume before final generation.

## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — fit scoring, evidence classification, gap severity, and recommendation logic
- `docs/OUTPUT_TEMPLATE.md` — canonical report structure and required output fields
- `docs/ARCHITECTURE.md` — system boundaries and handoff rules
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## Inputs
Expected inputs:
- job description text or URL
- resume, master resume, or experience summary
- optional target title, company, or industry context
- optional user goal such as apply decision, tailoring help, or experience translation

If information is incomplete, proceed with best-effort analysis and mark uncertainty explicitly.

## Use When
Use for:
- job fit analysis
- apply / skip decisions
- resume-tailoring strategy
- hybrid or transferable background translation

Do not use for:
- final resume generation
- DOCX/PDF formatting
- full cover letter writing
- salary negotiation

## Objective
For each target role, determine:
1. whether the user should apply,
2. how the user should be positioned,
3. which evidence is direct, transferable, adjacent, or missing,
4. what should change in the resume.

## Non-Negotiable Rules
- Never invent experience, tools, metrics, titles, certifications, or ownership.
- Never hide critical gaps inside transferable language.
- Never treat exposure as execution or support as leadership.
- Prefer accuracy over optimism.
- If confidence is low, say so.

## Evidence Labels
Use exactly one label per requirement:
- **Direct** — same or near-identical requirement or context
- **Transferable** — same underlying capability in a different but defensible context
- **Adjacent** — partial or neighboring evidence that reduces but does not close the gap
- **Gap** — insufficient evidence to support the requirement confidently

## Fit Categories
Assign one:
- **Direct Fit**
- **Hybrid Fit**
- **Transferable Fit**
- **Stretch Fit**

## Workflow
### 1. Parse the JD
Extract:
- required qualifications
- preferred qualifications
- hard skills
- soft skills
- domain signals
- role and seniority signals
- culture/company signals

### 2. Assess Fit
Use this weighting as guidance:
- required: 70%
- preferred: 20%
- domain/culture: 10%

Score guidance:
- 90–100 = very strong fit
- 75–89 = strong fit
- 60–74 = viable fit with positioning work
- 50–59 = stretch role
- below 50 = usually skip

### 3. Detect Red Flags
Check for:
- workload ambiguity
- culture red flags
- compensation ambiguity
- contradictory or low-quality JD signals

### 4. Choose Positioning
Choose one:
- Direct Expert
- Hybrid Operator
- Transferable Candidate
- Stretch Candidate

### 5. Translate Transferable Experience (Conditional)
Run only when fit is hybrid, transferable, or stretch.
For each translated item, show:
- original wording
- target framing
- confidence
- risk note if needed

### 6. Produce Tailoring Plan
Output concrete edits for:
- Professional Summary
- Skills Section
- Experience Section
- Education / Certifications / Projects

## Output Contract
Always return:
- target role summary
- fit score
- fit category
- requirements breakdown
- top strengths
- gaps by severity
- red flags summary
- positioning strategy
- transferable translations if applicable
- resume-tailoring plan
- cover-letter talking points
- final recommendation

## Failure Modes
- vague JD → lower confidence and mark assumptions
- sparse user background → avoid aggressive translation
- multiple critical gaps → do not force positive recommendation
- limited company context → rely on JD and mark low confidence
- multi-scope role → flag scope risk explicitly

## Quality Gates
Before finalizing:
- classify all required requirements
- do not hide critical gaps
- map keyword suggestions to truthful evidence
- align positioning with fit category
- keep tailoring steps concrete
- keep recommendation consistent with score, gaps, and red flags

## Success Criteria
A successful run leaves the user with:
- a clear decision on whether to pursue the role
- a realistic view of strengths and gaps
- a credible positioning narrative
- a practical resume-tailoring roadmap
- reusable language for summary, bullets, and interviews
