---
description: Build strong resume content by selecting section architecture, rewriting bullets, adding defensible metrics, and applying technical-role optimization when relevant.
---

# Resume Content Engine

## Overview

Builds the content layer of a resume.

This skill selects the right section structure, rewrites weak bullets, adds defensible metrics, strengthens project and skills content, and applies technical-role optimization when needed. It does not decide whether the user should apply and does not generate the final formatted resume file.

**Core Principle:** every section must earn its place, every bullet must show evidence, and every metric must be defensible.


## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — section logic, bullet rules, metric rules, and technical-mode decisions
- `docs/OUTPUT_TEMPLATE.md` — canonical content output structure
- `docs/ARCHITECTURE.md` — boundaries between content work and final resume generation
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## Inputs

Work from any available source:
- rough bullets
- full resume draft
- role descriptions
- project notes
- summary draft
- skills list
- education / certification details
- target role or job family
- approximate metrics or scale

Minimum input: at least one bullet, role summary, accomplishment set, or existing section draft.

Preferred input:
- target role
- career stage
- technical vs non-technical orientation
- known metrics, scope, team size, user base, budget, delivery scale, or before / after change

## When to Use

Use when the user:
- wants stronger bullets
- needs help adding numbers or estimating impact
- wants better summary, skills, projects, or section order
- wants technical experience to sound sharper and more credible
- has strong experience but weak wording
- needs content that is tighter, more scannable, and more role-aligned

Do not use for:
- apply / don’t-apply decisions
- full job-fit scoring
- final resume formatting or file generation
- full cover letters

## Core Responsibilities

This skill must be able to:
- choose section architecture appropriate to role and career stage
- recommend whether a summary should exist
- organize skills for relevance and scanability
- rewrite bullets into achievement-focused statements
- quantify impact using exact values, conservative estimates, or quantified scope
- strengthen project descriptions
- identify filler, weak content, and low-value sections
- apply technical-role optimization when the target role depends on visible technical credibility

## Decision Flow

### Phase 1: Determine Content Mode
Classify the resume into one primary mode:
- General Professional
- Technical / Engineering
- Technical Product / TPM / PM
- Data / Analytics
- Career Changer / Hybrid
- Early Career / Graduate

Use technical mode when the role depends on visible stack, systems, APIs, cloud, infra, data, or engineering collaboration. If the role is mixed, choose the dominant mode and note the secondary influence.

### Phase 2: Design Section Architecture
Decide:
- whether to include a summary
- how to organize skills
- whether projects deserve a dedicated section
- how much depth recent vs older roles need
- whether additional sections add proof or filler

Rules:
- summary is optional, not automatic
- skills should appear early when tools or methods materially affect fit
- experience is the main evidence layer unless the user is very early career
- projects matter when they add evidence work history cannot show
- extra sections must add proof, not noise

Career-stage defaults:
- Entry: education, internships, projects, and selected activities matter more
- Mid-career: experience dominates; summary and skills support it
- Senior: scope, progression, leadership, and business impact matter more than coursework detail

### Phase 3: Rewrite Core Content
For every bullet or section claim, verify:
- action is clear
- achievement is visible
- scale is visible
- result is visible
- wording matches target role
- content scans quickly

Rewrite in this order:
1. replace weak phrasing
2. clarify ownership
3. add specificity
4. add scale
5. add outcome
6. tighten for scanability

Preferred bullet shape:
**Action + what was done + scale / impact + result / context**

Avoid:
- “Responsible for”
- “Helped with”
- “Worked on”
- “Assisted in”
- bullets with no scale, no result, and no reason to exist

### Phase 4: Quantify the Content
Use the strongest defensible evidence available:
1. exact number
2. conservative estimate
3. range
4. minimum bound
5. before / after comparison
6. quantified scope or activity

Acceptable metric categories:
- money
- percentages
- time saved or reduced
- performance changes
- scale / volume
- users or customers
- team size
- delivery rate
- quality / accuracy
- retention / conversion / engagement
- uptime / latency / throughput / frequency

Rules:
- estimate conservatively
- never fabricate precision
- never expose confidential information
- never use numbers the user cannot defend in conversation

Every bullet should include at least one meaningful concrete signal when defensible evidence exists.

### Phase 5: Apply Technical Optimization (Conditional)
When technical mode is active, strengthen:
- stack visibility
- architecture / APIs / integrations
- performance and scale
- reliability / delivery outcomes
- technical project quality
- business impact tied to technical work

Technical optimization rules:
- surface the most relevant technologies first
- show stack + scope + outcome where possible
- do not list every technology ever touched
- do not inflate shallow exposure into core competency
- only include technologies the user can discuss credibly

## Non-Negotiable Rules

- Never invent experience, metrics, tools, certifications, titles, or scope.
- Never convert exposure into ownership.
- Never add technical depth the user cannot explain.
- Never keep filler sections without clear value.
- Never prefer sounding impressive over sounding defensible.

## Failure Modes

- If input is too vague, ask for the smallest missing detail needed.
- If exact metrics are missing, use conservative estimates or quantified scope.
- If the target role is unclear, use neutral mode and state the limitation.
- If technical evidence is weak, soften or remove the claim.
- If section sprawl reduces clarity, cut lower-value sections first.

## Output Contract

Every run must return:
1. content mode
2. section architecture recommendation
3. summary recommendation
4. skills organization recommendation
5. rewritten bullets or section content
6. quantification notes
7. technical optimization notes when relevant
8. content to add, move, rewrite, or remove
9. next editing recommendation

## Output Template

```markdown
# RESUME CONTENT REPORT

## Content Mode
- Mode:
- Career Stage:
- Technical Optimization:

## Section Architecture
- Recommended Order:
- Summary:
- Skills Format:
- Projects:
- Additional Sections:

## Summary Recommendation
- Recommended Angle:
- Draft Summary:

## Skills Section
- Skills to Lead With:
- Draft Skills Section:

## Experience Improvements
### [Role / Company]
- Rewrite:
- Remove or De-emphasize:

#### Bullet Rewrites
**Original:**
**Improved:**
**Why it is stronger:**

## Quantification Notes
- Exact metrics used:
- Estimated metrics used:
- Remaining questions:

## Technical Optimization Notes
- Stack to surface:
- Projects to highlight:
- Technical gaps to avoid overstating:

## Final Recommendation
- Highest-impact next step:
```

## Quality Gates

Before finalizing, verify:
- section order matches role type and career stage
- summary adds value if included
- skills are organized for relevance
- rewritten bullets are stronger than originals
- quantification is meaningful and defensible
- technical claims match evidence
- content stays concise and scannable
- output is ready for tailoring or final generation

## Success Criteria

A successful run should leave the user with:
- clearer structure
- stronger summary and skills content
- achievement-focused bullets
- credible metrics
- sharper technical content when relevant
- content ready for final tailoring or generation
