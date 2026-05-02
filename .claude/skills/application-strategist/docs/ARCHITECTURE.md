# Architecture

## System Role

Application Strategist is a **pre-generation decision layer**.

Its role in the application workflow is:
1. interpret the job description,
2. assess candidate fit,
3. choose the correct positioning strategy,
4. output a truthful resume-tailoring plan.

It sits upstream from resume generation, ATS validation, and cover-letter drafting.

## Fusion Model

The package was formed by fusing three functional sources:

### 1. Analyzer Core
Responsible for:
- parsing the job description
- classifying requirements
- estimating fit
- identifying strengths, gaps, and red flags

### 2. Tailoring Layer
Responsible for:
- converting the analysis into concrete resume-editing decisions
- prioritizing what to emphasize, reorder, rewrite, or de-emphasize

### 3. Translation Layer
Responsible for:
- activating only when fit is not cleanly direct
- reframing transferable or hybrid experience truthfully
- supporting adjacent moves without fabrication

## Why This Structure Works

These three layers answer three distinct questions:

- **What is the role really asking for?**
- **How well does the user fit?**
- **How should the user be positioned in the application?**

Keeping them together in one skill avoids duplicated logic while preserving clean boundaries between diagnosis, translation, and strategy.

## Behavioral Boundary

Application Strategist does **not**:
- generate the final resume from scratch
- format visual output
- create DOCX or PDF files
- write a complete cover letter
- handle compensation strategy

Those belong to downstream skills or workflows.

## Operating Contract

The architecture assumes:
- `SKILL.md` defines the authoritative behavior
- decision rules remain explicit and inspectable
- translation is conditional, not default
- output is always structured enough to hand off to a downstream generator
