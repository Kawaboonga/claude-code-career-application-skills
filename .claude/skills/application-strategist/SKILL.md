---
description: Analyze a job description, assess fit, classify evidence and gaps, and produce a truthful resume-tailoring strategy.
---

# Application Strategist

## Overview

Application Strategist is a pre-generation skill for job applications.

It does **not** generate the final resume, cover letter, DOCX, or PDF. Its job is to decide whether the user should pursue the role, how the user should be positioned, and what changes should be made to the resume before generation.

This skill combines three functions into one operating flow:
- job-description analysis
- positioning and fit assessment
- resume tailoring strategy

### Decision Objective
For each target role, determine:
1. whether the user should apply,
2. how the user should be positioned,
3. which evidence is direct, transferable, adjacent, or missing,
4. what should be emphasized, translated, or de-emphasized in the resume.

### Core Principle
**Truth-preserving optimization.**

Maximize relevance without inventing evidence, overstating ownership, hiding critical gaps, or converting weak adjacency into direct fit.

---


## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — fit scoring, evidence classification, gap severity, and recommendation logic
- `docs/OUTPUT_TEMPLATE.md` — canonical report structure and required output fields
- `docs/ARCHITECTURE.md` — system boundaries and relationship to upstream/downstream skills
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## When to Use

Use when the user:
- wants to analyze a job posting before applying
- asks whether they are a fit for a role
- wants a match score or fit assessment
- needs help deciding what to emphasize in a resume
- wants to tailor a resume for a specific company or role
- has a hybrid background and needs help translating experience
- is making an adjacent move, repositioning, or partial pivot
- needs a strategic application plan before final resume generation

Typical prompts:
- “Analyze this job description.”
- “Am I a fit for this role?”
- “How should I tailor my resume for this?”
- “What should I emphasize for this application?”
- “How can I translate my background for this role?”

---

## Do Not Use

Do not use when the user needs:
- a generic resume with no target role
- final resume formatting or layout
- DOCX or PDF generation
- a full cover letter draft
- salary negotiation strategy
- LinkedIn profile optimization

If the user already has a tailoring strategy and only needs the final resume generated, hand off to a resume generation skill.

---

## Inputs

Expected inputs:
- job description text or URL
- user resume, master resume, or experience summary
- optional target title, company, or industry context
- optional user goal, such as:
  - “Should I apply?”
  - “Tailor for PM role”
  - “Translate my experience for tech”

If information is incomplete, proceed with a best-effort analysis and explicitly mark uncertainty.

---

## Output Contract

Every run must return all of the following:
1. target role summary
2. overall fit score
3. fit category
4. requirements breakdown
5. top strengths to emphasize
6. gaps by severity
7. red flags summary
8. positioning strategy
9. transferable skills translation, if applicable
10. section-by-section resume tailoring plan
11. cover-letter talking points
12. final recommendation

If any section cannot be completed confidently, mark it as low-confidence rather than filling it with speculation.

---

## Evidence Model

Every requirement must be classified using exactly one of these labels:

### Direct
The user has clearly relevant experience in substantially the same context.

### Transferable
The user has the same underlying capability in a different but defensible context.

### Adjacent
The user has partial or neighboring experience that reduces the gap but does not close it.

### Gap
The user lacks sufficient evidence to claim meaningful strength in that area.

### Rule
Do not collapse these states into a generic “match.” A requirement tagged as transferable or adjacent must remain visibly distinct from a direct match.

---

## Fit Categories

Assign one primary fit category per job:

### Direct Fit
Use when the user meets most core requirements with direct evidence.

### Hybrid Fit
Use when the user’s strength comes from a defensible combination of domains, functions, or experiences.

### Transferable Fit
Use when the user lacks direct title or industry alignment but has strong transferable capability.

### Stretch Fit
Use when meaningful gaps remain but the application is still plausible.

---

## Non-Negotiable Rules

- Never invent experience, tools, metrics, titles, certifications, or ownership.
- Never treat exposure as execution or support as leadership.
- Never hide critical gaps inside “transferable” language.
- Never recommend “strong apply” if critical dealbreakers remain unresolved.
- Prefer accuracy over optimism.
- If confidence is low, say so explicitly.

---

## Decision Flow

## Phase 1: Parse the Job Description

### Objective
Create a structured requirements map.

### Extract and classify
- required qualifications
- preferred qualifications
- hard skills
- soft skills
- domain signals
- role signals
- seniority expectations
- scope indicators
- culture or company signals

### Detect role type
Infer the operating profile of the role, such as:
- builder
- operator
- strategist
- manager
- technical specialist
- cross-functional lead
- scale / optimization owner

### Output
A requirements map with each item clearly labeled.

---

## Phase 2: Assess Fit

### Objective
Estimate whether the role is worth pursuing before tailoring effort is recommended.

### Suggested weighting
- required qualifications: 70%
- preferred qualifications: 20%
- domain and culture alignment: 10%

### Score guidance
- **90–100%**: very strong fit
- **75–89%**: strong fit
- **60–74%**: viable fit with positioning work
- **50–59%**: stretch role
- **below 50%**: usually skip unless a compelling case exists

### Important rule
Numeric score supports judgment. It does not replace judgment.

Direct evidence outweighs superficial keyword overlap. Strong transferable evidence may outweigh shallow direct phrasing.

### Output
- overall fit score
- fit category
- top strengths
- key gaps
- recommendation: apply / apply selectively / skip

---

## Phase 3: Detect Risks and Red Flags

### Objective
Reduce wasted effort on weak or structurally bad opportunities.

### Check for
#### Workload ambiguity
- “wear many hats”
- “fast-paced environment”
- “hit the ground running”
- “self-starter in ambiguity”

#### Cultural red flags
- “rockstar”
- “ninja”
- “guru”
- “work hard, play hard”
- “we’re a family”

#### Compensation ambiguity
- “competitive salary” with no range
- extremely wide compensation band
- vague equity-heavy language

#### Structural issues
- vague JD with unclear priorities
- contradictory requirements
- inflated years-of-experience demands
- multiple jobs hidden inside one role

### Output
A red flag summary with severity: low / medium / high.

---

## Phase 4: Choose the Positioning Strategy

### Objective
Decide how the user should be framed for this role.

Choose one primary positioning mode:
- Direct Expert
- Hybrid Operator
- Transferable Candidate
- Stretch Candidate

### Positioning logic
#### Use Direct Expert when
- requirements align closely
- translation is minimal
- strongest evidence is direct

#### Use Hybrid Operator when
- the user’s advantage is a combination of domains
- no single title tells the full story
- the combination improves credibility

#### Use Transferable Candidate when
- titles or industry differ
- capabilities map credibly
- translation clarifies fit without overstating it

#### Use Stretch Candidate when
- multiple meaningful gaps remain
- but enough evidence exists to justify an application

### Output
A concise positioning narrative explaining:
- what angle should lead
- what should not lead
- how the user should sound in summary and interview framing

---

## Phase 5: Translate Transferable Experience (Conditional)

Run this phase only when fit is hybrid, transferable, or stretch.

### Objective
Translate legitimate capability into target-role language without altering the underlying facts.

### For each translated item, provide
- original wording
- underlying capability
- target-role framing
- confidence level
- risk note if overreach is possible

### Allowed translation moves
- terminology alignment
- emphasis shift
- context clarification
- functional reframing

### Disallowed translation moves
- title inflation
- false domain ownership
- unsupported tool claims
- converting adjacent work into core expertise

### “Why this move?” narrative
If the user is repositioning or pivoting, create a short narrative using:
1. discovery
2. connection
3. action
4. vision

The narrative must be credible, concise, and non-defensive.

---

## Phase 6: Produce the Resume Tailoring Plan

### Objective
Turn the analysis into concrete editing instructions for the resume.

## Tailoring by section

### Professional Summary
Specify:
- what to lead with
- what language to mirror from the JD
- what themes to include
- what generic wording to remove

### Skills Section
Specify:
- which skills to move up
- which truthful keywords to add
- which lower-value items to de-emphasize

### Experience Section
For each relevant role, specify:
- which bullets should lead
- which bullets should be rewritten
- which keywords should be woven in naturally
- which bullets or roles should be de-emphasized

### Education / Certifications / Projects
Specify:
- what to highlight if it supports fit
- what can help bridge a gap
- what should stay secondary or be omitted for space

### Output
A concrete, section-by-section editing plan.

---

## Output Template

Return the final analysis in this structure:

```markdown
# APPLICATION STRATEGY REPORT

## Target Role
- Position:
- Company:
- Location:
- Role Type:

## Overall Fit
- Match Score:
- Fit Category:
- Recommendation:
- Application Priority:

## Requirements Breakdown

### Required
- [Requirement] — [Direct / Transferable / Adjacent / Gap]

### Preferred
- [Requirement] — [Direct / Transferable / Adjacent / Gap]

## Top Strengths to Emphasize
1. [Strength]
2. [Strength]
3. [Strength]

## Gaps to Address
- [Gap] — [Critical / Major / Minor]
- Strategy:
- Where to address it: resume / cover letter / interview

## Red Flags
- [Flag]
- Severity:
- Interpretation:

## Positioning Strategy
[2–4 sentence recommended positioning]

## Transferable Skills Translation
### Original → Target Framing
- [Original] → [Translated]
- [Original] → [Translated]

## Resume Tailoring Plan

### Professional Summary
- Keep:
- Add:
- Remove:
- Suggested angle:

### Skills Section
- Move up:
- Add:
- De-emphasize:

### Experience Section
#### [Role / Company]
- Lead with:
- Rewrite:
- Add keyword:
- De-emphasize:

#### [Role / Company]
- Lead with:
- Rewrite:
- Add keyword:
- De-emphasize:

### Education / Certifications / Projects
- Highlight:
- Optional support:
- Omit if needed:

## Cover Letter Talking Points
- Opening hook idea:
- Why this role:
- Why this company:
- Gap mitigation line:
- Differentiator to emphasize:

## Final Recommendation
- Apply / Apply selectively / Skip
- Why:
- Next best action:
```

---

## Failure Modes

- If the JD is vague, lower confidence and mark assumptions.
- If the user background is sparse, avoid aggressive translation.
- If multiple critical gaps exist, do not force a positive recommendation.
- If company context is limited, rely on the JD and mark company analysis as low-confidence.
- If the role appears to bundle multiple jobs into one, flag scope risk explicitly.

---

## Quality Gates

Before finalizing, verify all of the following:
- all required requirements were classified
- no critical gap was hidden inside “transferable”
- every keyword suggestion maps to truthful evidence
- positioning strategy matches the selected fit category
- tailoring steps are concrete, not vague
- final recommendation aligns with score, gaps, and red flags

---

## Success Criteria

A successful run leaves the user with:
- a clear decision on whether to pursue the role
- a realistic view of strengths and gaps
- a credible positioning narrative
- a practical resume-tailoring roadmap
- language that can be reused in summary, bullets, and interviews
