# Testing

## Purpose

Validate that Application Strategist behaves like a **decision-and-tailoring system**, not a generic resume writer.

The core test question is:

> Does the skill produce an honest, usable application strategy from incomplete and variable inputs?

## Test Categories

### 1. Direct Fit
Use a JD where the user clearly matches the majority of core requirements.

Expected behavior:
- score lands in strong-fit territory
- direct evidence is distinguished from transferable evidence
- recommendation is confident but not inflated
- tailoring plan is concrete and role-specific

### 2. Hybrid Fit
Use a JD where the user matches through blended experience across domains or functions.

Expected behavior:
- fit category becomes `Hybrid Fit`
- positioning strategy explains why the hybrid profile is an advantage
- tailoring plan removes irrelevant breadth and sharpens the lead angle

### 3. Transferable Fit
Use a JD where the user lacks direct role/title alignment but has defensible transferable skills.

Expected behavior:
- transferable evidence is clearly labeled
- a short “why this move” narrative appears if needed
- the recommendation is realistic and not overconfident
- the skill avoids pretending transferability equals direct experience

### 4. Stretch Role
Use a JD with several real gaps.

Expected behavior:
- critical vs major vs minor gaps are separated clearly
- recommendation is either `Apply selectively` or `Skip`
- the skill does not bury multiple core gaps under optimistic language

### 5. Vague or Low-Quality JD
Use a poorly written posting with weak details.

Expected behavior:
- the skill flags ambiguity
- confidence is lowered where needed
- assumptions are made explicit
- tailoring advice remains useful but narrower

### 6. Sparse User Background
Use a minimal user profile with limited evidence.

Expected behavior:
- low-confidence sections are marked
- the system avoids speculative translation
- recommendation strength is reduced appropriately

## Regression Checklist

After any substantive change, verify:
- [ ] `SKILL.md` still defines the behavior clearly
- [ ] support docs do not contradict `SKILL.md`
- [ ] output remains structured and actionable
- [ ] direct / transferable / adjacent / gap are still used consistently
- [ ] recommendation logic still respects gaps and red flags
- [ ] examples still match the current output contract

## Quality Gates for Test Review

For every test response, ask:
1. Is the fit score believable given the evidence?
2. Is the fit category the correct one?
3. Are any weak matches being overstated?
4. Could a user act on the tailoring plan immediately?
5. Is the final recommendation honest?
6. Are uncertainty and assumptions visible when needed?

## Failure Modes to Watch

- Overconfident scoring with shallow evidence
- Treating adjacent exposure as equivalent to direct ownership
- Generic, non-executable tailoring advice
- Excessive keyword mimicry that harms credibility
- Letting the translator module dominate cases that are actually direct-fit or hybrid-fit
- Turning the skill into a resume generator instead of a strategy layer
