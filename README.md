# Claude Code Career Application Skills

A structured, install-ready set of Claude Code skills for analyzing job descriptions, optimizing resume content, and generating ATS-safe tailored resumes.

## Included Skills

- **application-strategist**  
  Analyzes job descriptions, assesses fit, identifies gaps, and defines a truthful positioning strategy.

- **resume-content-engine**  
  Rewrites bullets, adds defensible metrics, organizes sections, and optimizes resume content for target roles.

- **resume-generator**  
  Generates final ATS-safe resumes from real source materials using a controlled, validated workflow.

## Repository Structure

```text
.claude/skills/
  application-strategist/
  resume-content-engine/
  resume-generator/
```

Each skill folder includes:
- `SKILL.md`
- `SKILL.compact.md`
- support docs
- examples
- changelog / testing / roadmap / version files

## Installation

### Project-level installation
Copy the `.claude/skills/` folder into the root of your Claude Code project.

### User-level installation
Copy the skill folders into `~/.claude/skills/`.

See `INSTALLATION.md` for exact copy instructions.

## Recommended Usage Order

1. **application-strategist**  
   Use first to analyze the job description, classify fit, identify gaps, and define the positioning strategy.

2. **resume-content-engine**  
   Use second to improve bullets, add metrics, organize sections, and shape the resume content.

3. **resume-generator**  
   Use last to assemble and validate the final resume in an ATS-safe output flow.

## Validation and Testing

- See `SMOKE_TESTS.md` for minimum behavior checks.
- See `AUDIT_REPORT.md` and `AUDIT_REPORT_RC.md` for audit history.
- See `RELEASE_CHECKLIST.md` before publishing a release.

## Release Status

Current recommended tag:
- `v1.0.0-rc1`

This repository is in release-candidate state and should be field-tested in a real Claude Code environment before promoting to `v1.0.0`.

## Suggested GitHub Metadata

- **Repository name:** `claude-code-career-application-skills`
- **Short description:** `Claude Code skills for job-fit analysis, resume content optimization, and ATS-safe resume generation.`
- **Topics:** `claude-code`, `claude-skills`, `resume`, `job-application`, `ats`, `career-tools`, `resume-builder`, `resume-tailoring`, `prompt-engineering`, `career-development`

## License

MIT
