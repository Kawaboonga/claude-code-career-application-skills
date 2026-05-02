# Output Template

Use this structure for final responses.

## Required Characteristics

The final response must be:
- structured
- actionable
- explicit about uncertainty when needed
- specific enough to support downstream resume editing or generation

## Output Contract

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
- Confidence Level:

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
- Where to address it:

## Red Flags
- [Flag]
- Severity:
- Interpretation:

## Positioning Strategy
[2–4 sentence recommendation]

## Transferable Skills Translation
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

## Assumptions / Low-Confidence Areas
- [Assumption or low-confidence point]

## Final Recommendation
- Apply / Apply selectively / Skip
- Why:
- Next best action:
```

## Notes

- `Confidence Level` should be included whenever the evidence quality is mixed or incomplete.
- `Assumptions / Low-Confidence Areas` may be omitted only if the analysis is well-supported and confidence is high.
- The structure should stay stable across runs so downstream workflows can rely on it.
