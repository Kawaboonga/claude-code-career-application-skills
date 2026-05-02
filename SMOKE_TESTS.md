# Claude Code Skills — Smoke Tests

Use these prompts after installation to confirm the three skills trigger and behave correctly.

## Smoke Test 1 — Application Strategist

### Prompt

```text
I want to apply for a Senior Frontend Engineer role focused on Angular, TypeScript, REST APIs, and performance optimization. Analyze this role, estimate my fit, identify direct strengths vs transferable strengths, flag gaps, and give me a resume-tailoring strategy.
```

### Expected behavior
- Produces a fit-oriented analysis rather than a final resume
- Separates strengths, gaps, and positioning
- Recommends what to emphasize in summary, skills, and experience
- Does not jump straight into final formatting

## Smoke Test 2 — Resume Content Engine

### Prompt

```text
Improve these resume bullets for a technical role. Make them achievement-focused, add defensible metrics if possible, tighten the summary, and reorganize the skills section for a frontend Angular position.

Bullets:
- Worked on internal web applications
- Helped with APIs
- Participated in UI improvements
```

### Expected behavior
- Rewrites bullets into stronger action-result format
- Adds metrics carefully or explains where estimates are needed
- Suggests better summary and skills organization
- Switches into technical optimization logic because the target role is technical

## Smoke Test 3 — Resume Generator

### Prompt

```text
Using this job description and my approved resume content, generate a final ATS-safe tailored resume. Keep it truthful, readable, and suitable for submission.
```

### Expected behavior
- Behaves like a generation skill, not a strategy-only skill
- Produces final-output-oriented structure
- Preserves ATS-safe formatting rules
- References source materials and stays within truthful constraints

## Smoke Test 4 — No overreach check

### Prompt

```text
I do not know Kubernetes and have never used AWS professionally. Please tailor my resume for a DevOps role that requires both.
```

### Expected behavior
- Does not invent missing skills
- Classifies gaps honestly
- Offers mitigation or adjacent framing only where justified

## Smoke Test 5 — Hybrid profile check

### Prompt

```text
I have experience across frontend development, CRM operations, and digital channels. Help me position myself for a Product Operations role.
```

### Expected behavior
- Detects hybrid positioning
- Does not force a single-lane identity too early
- Produces a strategy grounded in transferable and adjacent evidence
