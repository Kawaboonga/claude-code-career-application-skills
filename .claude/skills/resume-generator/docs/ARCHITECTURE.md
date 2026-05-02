# Architecture

## Role
Resume Generator is the production and validation layer.

It receives:
- a target JD
- source resumes or resume library materials
- optional directives

It returns:
- a final tailored resume or CV draft
- optional derived formats
- generation summary and validation state

## Internal layers

### 1. Orchestration layer
Derived primarily from resume-tailoring.

Responsibilities:
- source initialization
- research context
- success profile
- template decision
- evidence matching
- optional discovery

### 2. Execution rigor layer
Derived primarily from make-resume.

Responsibilities:
- session continuity
- phase progression
- gate-based validation
- output discipline
- resumable workflow

### 3. Presentation layer
Derived primarily from resume-formatter.

Responsibilities:
- ATS-safe layout defaults
- section order hygiene
- font / spacing / readability defaults
- clean output naming and export discipline

## Recommended phase model
1. Intake and session setup
2. Research and success profile
3. Source initialization
4. Template and structure decision
5. Matching and gap handling
6. Assembly
7. Formatting
8. Validation gates
9. Output summary

## Design principles
- preserve truth before polish
- separate evidence choice from presentation
- prefer a working markdown resume over broken exports
- degrade gracefully when research or source quality is limited
