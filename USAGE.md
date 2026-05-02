# Claude Code Skills — Usage Guide

## End-to-end flow

### 1) Analyze the job
Use `application-strategist` first when you have a job description and want to know:
- whether to apply
- how strong the fit is
- what to emphasize
- what gaps need mitigation

Example intent:

```text
Analyze this job description and tell me my fit, gaps, strengths, and how I should position myself.
```

### 2) Build stronger resume content
Use `resume-content-engine` once strategy is clear.

Use it to:
- rewrite weak bullets
- add defensible metrics
- reorganize summary, skills, and sections
- switch into technical optimization mode when the target role is technical

Example intent:

```text
Rewrite these bullets for a senior frontend role, add metrics where possible, and optimize the skills and summary sections.
```

### 3) Generate the final resume
Use `resume-generator` when you already have:
- a job description
- source resume materials
- strategy and content direction

Use it to:
- generate the final tailored resume or CV
- enforce ATS-safe output
- validate layout, length, and output hygiene
- produce final deliverables

Example intent:

```text
Generate a final ATS-safe tailored resume for this job using my approved resume content and source materials.
```

## Recommended working pattern

- Start broad with strategy
- Tighten content second
- Generate final document last

## Practical inputs that work best

### For `application-strategist`
- full JD text or JD URL
- optional current resume
- optional target emphasis: frontend / CRM / PM / digital / hybrid

### For `resume-content-engine`
- current summary
- skills section
- raw bullets by role
- target role or target JD

### For `resume-generator`
- JD text
- approved content
- resume library or source files
- optional focus instructions

## Best practice

Do not skip straight to generation if:
- the role is a stretch
- your profile is hybrid
- your bullets are weak
- your metrics are missing

In those cases, run the first two skills first.
