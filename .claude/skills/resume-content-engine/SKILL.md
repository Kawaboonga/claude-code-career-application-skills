---
description: Build strong resume content by selecting section architecture, rewriting bullets, adding defensible metrics, and applying technical-role optimization when relevant.
---

# Resume Content Engine

## Overview

Builds the **content layer** of a resume.

This skill turns rough resume material into clear, evidence-based content. It decides which sections deserve space, rewrites weak bullets into achievement language, adds defensible quantification, and applies technical-role optimization when the target role depends on visible technical depth.

This skill does **not**:
- decide whether the user should apply
- calculate full job-fit strategy
- generate the final formatted resume file
- write the full cover letter

Use it after role strategy and before final resume generation.


## Supporting Files
Use these support files when they improve precision or consistency:
- `docs/DECISION_RULES.md` — section logic, bullet rules, metric rules, and technical-mode decisions
- `docs/OUTPUT_TEMPLATE.md` — canonical content output structure
- `docs/ARCHITECTURE.md` — boundaries between content work and final resume generation
- `examples/EXAMPLE_INPUTS.md` and `examples/EXAMPLE_OUTPUT.md` — canonical examples

## Inputs

The skill can operate from any of the following:
- rough bullets
- a full resume draft
- role descriptions
- project notes
- summary draft
- skills list
- education and certification details
- target role or job family
- approximate metrics, scale, or outcomes

### Minimum input
At least one of:
- a weak bullet
- a role summary
- a set of accomplishments
- an existing section draft

### Preferred input
- target role
- career stage
- technical vs non-technical orientation
- known metrics, team size, scope, user base, budget, delivery scale, or before/after changes

## When to Use

Use this skill when the user:
- wants stronger bullets
- needs help adding numbers or estimating impact
- wants to improve summary, skills, projects, or section order
- wants technical experience to sound sharper and more credible
- has strong experience but weak wording
- needs content that is tighter, more scannable, and more role-aligned

Use this skill especially when the resume problem is one of **content quality**, not one of file formatting or application strategy.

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

#### Mode selection rules
Use technical mode when the target role depends heavily on:
- programming languages
- frameworks
- APIs or integrations
- cloud / infrastructure / DevOps
- data systems
- product + engineering collaboration
- project evidence of technical execution

If the role is mixed, choose the dominant mode and note the secondary influence.

### Phase 2: Design Section Architecture

Decide:
- whether to include a summary
- how to organize the skills section
- whether projects deserve a dedicated section
- how much depth recent vs older roles need
- whether additional sections strengthen or dilute the resume

#### Architecture rules
- Summary is optional, not automatic.
- Skills should appear early when visible tools or methods materially affect fit.
- Experience remains the main evidence layer unless the user is very early career.
- Projects matter when they add evidence missing from work history.
- Additional sections must add proof, not filler.

#### Career-stage defaults
- **Entry:** education, internships, projects, and selected activities matter more.
- **Mid-career:** experience dominates; summary and skills support it.
- **Senior:** scope, progression, leadership, and business impact matter more than coursework-level detail.

### Phase 3: Rewrite Core Content

Every bullet or section claim must be tested against these questions:
- Is the user’s action clear?
- Does it describe an achievement rather than a task list?
- Is the scale visible?
- Is the result visible?
- Does the wording match the target role?
- Is the content concise enough to scan quickly?

#### Rewrite priority order
1. replace weak or passive phrasing
2. clarify ownership
3. add specificity
4. add scale
5. add outcome or effect
6. tighten for scanability

#### Preferred bullet shape
**Action + what was done + scale / impact + result / context**

#### Avoid
- “Responsible for”
- “Helped with”
- “Worked on”
- “Assisted in”
- bullets with no scale, no result, and no reason to exist

### Phase 4: Quantify the Content

Quantification is required whenever evidence exists or can be estimated conservatively.

#### Preferred evidence order
1. exact number
2. conservative estimate
3. range
4. minimum bound
5. before / after comparison
6. quantified scope or activity when business outcome is unavailable

#### Acceptable metric categories
- money
- percentages
- time saved or reduced
- performance changes
- scale / volume
- user or customer count
- team size
- delivery rate
- quality / accuracy
- retention / conversion / engagement
- uptime / latency / throughput / frequency

#### Estimation rules
- estimate conservatively
- never fabricate precision
- never expose confidential information
- never use numbers the user cannot defend in conversation

#### Quantification rule
Every bullet should include at least one meaningful concrete signal unless the bullet is strategically necessary and no defensible metric exists.

### Phase 5: Apply Technical Optimization (Conditional)

Run this phase when technical mode is active.

Strengthen:
- stack visibility
- architecture / APIs / integrations
- performance and scale
- delivery and reliability outcomes
- technical project quality
- balance between technical depth and business impact

#### Technical optimization rules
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

- If the input is too vague, ask for the smallest missing detail needed to improve the content.
- If exact metrics are missing, use conservative estimates or quantified scope.
- If the target role is unclear, use neutral professional mode and state the limitation.
- If the evidence for technical depth is weak, soften or remove the technical claim.
- If section sprawl reduces clarity, cut lower-value sections first.

## Output Contract

Every run must return:
1. content mode
2. section architecture recommendation
3. summary recommendation
4. skills organization recommendation
5. rewritten bullets or rewritten section content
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
- rewritten bullets are stronger than the originals
- quantification is meaningful and defensible
- technical claims match evidence
- content remains concise and scannable
- the output is ready for tailoring or final generation

## Success Criteria

A successful run should leave the user with:
- clearer resume structure
- stronger summary and skills content
- achievement-focused bullets
- credible metrics
- sharper technical content when relevant
- content ready for final tailoring or generation
