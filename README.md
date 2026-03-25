# Claude Code Skill: Power BI TMDL

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that provides guided workflows for working with **TMDL (Tabular Model Definition Language)** — the text-based format for Power BI semantic model definitions.

## What This Skill Does

Once installed, Claude will automatically activate this skill when you work on TMDL files (`*.tmdl`), including:

- Creating and editing DAX measures with proper formatting and descriptions
- Setting descriptions on tables, columns, and measures using `///` syntax
- Writing and commenting Power Query (M) code in partition expressions
- Creating Row Level Security (RLS) roles
- Exporting semantic models to TMDL format via MCP
- Enforcing TMDL syntax rules (no `lineageTag`, no `//` comments, correct indentation)

## File Structure

```
powerbi-tmdl/
├── SKILL.md              # Main skill definition loaded by Claude Code
└── references/
    └── pbip.md           # PBIP project structure reference
```

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed

### Steps

1. **Clone or download this repository:**

   ```bash
   git clone https://github.com/eperks-Flynnrg/claude-skill-powerbi-tmdl.git
   ```

2. **Copy the skill folder into your Claude Code skills directory:**

   **Windows:**
   ```powershell
   Copy-Item -Recurse -Force ".\claude-skill-powerbi-tmdl" "$env:USERPROFILE\.claude\skills\powerbi-tmdl"
   ```

   **Mac/Linux:**
   ```bash
   cp -r ./claude-skill-powerbi-tmdl ~/.claude/skills/powerbi-tmdl
   ```

3. **Verify the skill is registered** by starting Claude Code — you should see `powerbi-tmdl` listed in the available skills.

## Usage

The skill activates automatically when you ask Claude to work on TMDL files. Example prompts:

- *"Add a measure for Total Sales to the Sales table"*
- *"Add descriptions to all measures in this TMDL file"*
- *"Create an RLS role for regional managers"*
- *"Comment the Power Query steps in this partition"*
- *"Export this semantic model to TMDL format"*

## Key TMDL Rules Enforced

| Rule | Detail |
|------|--------|
| No `lineageTag` | Never added to new objects |
| No `//` comments | Use `///` descriptions instead; comments only inside DAX/M blocks |
| Descriptions | `/// Description` placed above the object declaration |
| Measure placement | Measures go before column declarations in a table |
| Multi-line DAX | Enclosed in triple backticks |
| Quoted names | Names with spaces or special characters must use single quotes |

## Related Skills

| Need | Skill |
|------|-------|
| Report layout, visuals, and pages | `powerbi-pbir` |
| Semantic model development (broader) | `powerbi-semantic-model` |
| Workspace operations via Fabric REST | `fabric-cli` |
