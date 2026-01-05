---
description: Create a new slash command
argument-hint: [description of command to create]
allowed-tools: Write, Read, AskUserQuestion
---

# Create New Slash Command

User wants to create a slash command with this description:
**$ARGUMENTS**

## Analysis

Detect if tools/CLI needed by checking for keywords: tool, cli, bash, git, npm, command, execute, run, install, deploy

## Questions to Ask

Ask user these questions in order:

1. **Command name** (without slash): What should the command be called?
   - Suggest a name based on description
   - Must be lowercase with hyphens

2. **Storage location**: Should this be personal (available everywhere) or project-specific?
   - Default: personal unless user specifies project

3. **If tools detected**: What specific bash commands or tools are needed?
   - Only ask if tool keywords found
   - Get specific command list (e.g., "git status, git commit, omarchy-webapp-install")

## Create the Command

Based on answers, create command file at:
- Personal: `~/.claude/commands/[name].md`
- Project: `.claude/commands/[name].md`

### Simple Command (no tools)
```markdown
---
description: [brief description]
---

[Clear instructions for what to do]
```

### Command with Tools
```markdown
---
description: [brief description]
allowed-tools: Bash([command1]:*), Bash([command2]:*)
---

[Clear instructions including tool usage]
```

## Rules

- Keep prompts minimal and clear
- No over-engineering
- No unnecessary comments
- Self-documenting through clear structure
- Fail fast if unclear

After creating, confirm file location and show user how to use it.
