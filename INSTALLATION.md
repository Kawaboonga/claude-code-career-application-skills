# Claude Code Skills — Installation Guide

This package is already arranged in Claude Code's expected directory shape:

```text
.claude/
  skills/
    application-strategist/
    resume-content-engine/
    resume-generator/
```

## Option A — Install in one project

Copy the hidden `.claude` folder into the root of your project.

### macOS / Linux

```bash
cp -R /path/to/Claude_Code_Skills_Final/.claude /path/to/your-project/
```

### Windows PowerShell

```powershell
Copy-Item -Recurse -Force "C:\path\to\Claude_Code_Skills_Final\.claude" "C:\path\to\your-project\"
```

Result:

```text
your-project/
  .claude/
    skills/
      application-strategist/
      resume-content-engine/
      resume-generator/
```

## Option B — Install for all projects (user-level)

Copy the `skills` directory contents into your global Claude directory.

### macOS / Linux

```bash
mkdir -p ~/.claude/skills
cp -R /path/to/Claude_Code_Skills_Final/.claude/skills/* ~/.claude/skills/
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "C:\path\to\Claude_Code_Skills_Final\.claude\skills\*" "$HOME\.claude\skills\"
```

## Verify installation

Check that each skill folder contains `SKILL.md`.

### macOS / Linux

```bash
find .claude/skills -maxdepth 2 -name SKILL.md
```

or, for global install:

```bash
find ~/.claude/skills -maxdepth 2 -name SKILL.md
```

### Windows PowerShell

```powershell
Get-ChildItem .claude\skills -Recurse -Filter SKILL.md
```

## Installed skills

- `application-strategist`
- `resume-content-engine`
- `resume-generator`

## Recommended usage order

1. `application-strategist`
2. `resume-content-engine`
3. `resume-generator`

## Notes

- `resume-generator` is intentionally configured for manual invocation only.
- The package includes both `SKILL.md` and `SKILL.compact.md` for each skill.
- Supporting docs and examples are included inside each skill folder.
