---
description: Create a Claude Code hook with full awareness of all hook types, events, and options
---

# Create a Hook

User wants to create a hook: **$ARGUMENTS**

---

## Hook Events Reference

Choose the right event for the use case:

| Event | When It Runs | Use Cases |
|-------|--------------|-----------|
| **PreToolUse** | Before tool executes | Block/modify tool calls, validate inputs, auto-approve safe operations |
| **PermissionRequest** | When permission dialog shows | Auto-allow/deny permissions programmatically |
| **PostToolUse** | After tool completes | Lint/format code, log operations, provide feedback to Claude |
| **UserPromptSubmit** | When user submits prompt | Validate prompts, inject context, block sensitive requests |
| **Notification** | When Claude sends notifications | Custom alerts for permission_prompt, idle_prompt, auth_success |
| **Stop** | When main agent finishes | Ensure task completion, force continuation |
| **SubagentStop** | When subagent (Task) finishes | Validate subagent work |
| **SessionStart** | Session begins | Load context, set env vars, install deps |
| **SessionEnd** | Session ends | Cleanup, logging, save state |
| **PreCompact** | Before context compaction | Add instructions for compact |

---

## Hook Types

### 1. Command Hooks (`type: "command"`)
Execute a bash command or script:
```json
{
  "type": "command",
  "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/my-hook.py\"",
  "timeout": 60
}
```

### 2. Prompt Hooks (`type: "prompt"`)
Use an LLM to make decisions (best for Stop/SubagentStop):
```json
{
  "type": "prompt",
  "prompt": "Evaluate if Claude should stop. Context: $ARGUMENTS. Check if all tasks are complete.",
  "timeout": 30
}
```

---

## Configuration Structure

Hooks go in settings files:
- `~/.claude/settings.json` - User settings (applies everywhere)
- `.claude/settings.json` - Project settings (committed)
- `.claude/settings.local.json` - Local project settings (not committed)

### With Matcher (PreToolUse, PermissionRequest, PostToolUse, Notification)
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.claude/hooks/validate.py"
          }
        ]
      }
    ]
  }
}
```

### Without Matcher (UserPromptSubmit, Stop, SubagentStop, SessionStart, SessionEnd, PreCompact)
```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/setup.sh"
          }
        ]
      }
    ]
  }
}
```

---

## Matcher Patterns

- `"Bash"` - Exact match
- `"Edit|Write"` - Multiple tools (regex OR)
- `"mcp__.*"` - All MCP tools
- `"mcp__memory__.*"` - Specific MCP server
- `"Notebook.*"` - Regex pattern
- `"*"` or `""` or omit - Match all tools

**Common tool names:** `Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Task`, `WebFetch`, `WebSearch`, `NotebookEdit`

---

## Exit Codes (Command Hooks)

| Exit Code | Behavior |
|-----------|----------|
| **0** | Success - stdout parsed for JSON, shown in verbose mode |
| **2** | Blocking error - stderr shown to Claude, blocks the action |
| **Other** | Non-blocking error - stderr shown to user, continues |

---

## Hook Input (stdin JSON)

All hooks receive:
```json
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../session.jsonl",
  "cwd": "/current/directory",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse"
}
```

**Event-specific fields:**

| Event | Additional Fields |
|-------|-------------------|
| PreToolUse/PostToolUse | `tool_name`, `tool_input`, `tool_use_id` |
| PostToolUse | Also has `tool_response` |
| UserPromptSubmit | `prompt` |
| Stop/SubagentStop | `stop_hook_active` (bool - true if already continuing from hook) |
| Notification | `message`, `notification_type` |
| SessionStart | `source` ("startup", "resume", "clear", "compact") |
| SessionEnd | `reason` ("clear", "logout", "prompt_input_exit", "other") |
| PreCompact | `trigger` ("manual", "auto"), `custom_instructions` |

---

## JSON Output (Advanced Control)

Return JSON to stdout (exit code 0) for fine-grained control:

### PreToolUse - Allow/Deny/Ask
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "Auto-approved safe operation",
    "updatedInput": {
      "command": "modified command"
    }
  }
}
```
Decisions: `"allow"` (bypass permissions), `"deny"` (block + tell Claude), `"ask"` (show dialog)

### PostToolUse - Feedback to Claude
```json
{
  "decision": "block",
  "reason": "Linting failed: 3 errors found",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Fix these specific issues: ..."
  }
}
```

### UserPromptSubmit - Block or Add Context
```json
{
  "decision": "block",
  "reason": "Contains sensitive information",
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Current time: 2024-01-15 10:30:00"
  }
}
```
Or just print plain text to stdout for context injection.

### Stop/SubagentStop - Force Continue
```json
{
  "decision": "block",
  "reason": "Tests are failing. Please fix the 3 test failures before stopping."
}
```

### SessionStart - Inject Context
```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Recent changes:\n- Fixed auth bug\n- Added user endpoint"
  }
}
```

### Common Fields (All Hooks)
```json
{
  "continue": false,
  "stopReason": "Critical error - stopping Claude",
  "suppressOutput": true,
  "systemMessage": "Warning shown to user"
}
```

---

## Environment Variables

Available in all hooks:
- `CLAUDE_PROJECT_DIR` - Absolute path to project root

SessionStart only:
- `CLAUDE_ENV_FILE` - Path to persist env vars for the session

Remote detection:
- `CLAUDE_CODE_REMOTE` - "true" if running in web environment

---

## Templates by Use Case

### Block Dangerous Commands (PreToolUse)
```python
#!/usr/bin/env python3
import json, sys, re

BLOCKED = [r"rm\s+-rf\s+/", r"sudo\s+", r">\s*/dev/"]
MESSAGE = "Blocked: dangerous command pattern detected"

data = json.load(sys.stdin)
if data.get("tool_name") != "Bash":
    sys.exit(0)

cmd = data.get("tool_input", {}).get("command", "")
if any(re.search(p, cmd) for p in BLOCKED):
    print(MESSAGE, file=sys.stderr)
    sys.exit(2)
sys.exit(0)
```

### Auto-Format on Write (PostToolUse)
```python
#!/usr/bin/env python3
import json, sys, subprocess, os

data = json.load(sys.stdin)
if data.get("tool_name") not in ["Write", "Edit"]:
    sys.exit(0)

file_path = data.get("tool_input", {}).get("file_path", "")
if file_path.endswith(".py"):
    subprocess.run(["black", file_path], capture_output=True)
elif file_path.endswith((".js", ".ts", ".tsx")):
    subprocess.run(["prettier", "--write", file_path], capture_output=True)
sys.exit(0)
```

### Inject Context on Session Start (SessionStart)
```python
#!/usr/bin/env python3
import json, subprocess, os

# Get recent git changes
result = subprocess.run(
    ["git", "log", "--oneline", "-5"],
    capture_output=True, text=True, cwd=os.environ.get("CLAUDE_PROJECT_DIR", ".")
)

output = {
    "hookSpecificOutput": {
        "hookEventName": "SessionStart",
        "additionalContext": f"Recent commits:\n{result.stdout}"
    }
}
print(json.dumps(output))
```

### Persist Environment Variables (SessionStart)
```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
    echo 'export NODE_ENV=development' >> "$CLAUDE_ENV_FILE"
    echo 'export API_URL=http://localhost:3000' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

### Ensure Task Completion (Stop - Prompt Hook)
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if Claude completed all tasks. Context: $ARGUMENTS. If tests are failing or tasks incomplete, respond with {\"decision\": \"block\", \"reason\": \"explanation\"}. Otherwise {\"decision\": \"approve\"}."
          }
        ]
      }
    ]
  }
}
```

### Auto-Approve Safe Reads (PreToolUse)
```python
#!/usr/bin/env python3
import json, sys

data = json.load(sys.stdin)
if data.get("tool_name") == "Read":
    path = data.get("tool_input", {}).get("file_path", "")
    if path.endswith((".md", ".txt", ".json", ".yaml")):
        print(json.dumps({
            "hookSpecificOutput": {
                "hookEventName": "PreToolUse",
                "permissionDecision": "allow",
                "permissionDecisionReason": "Auto-approved documentation read"
            }
        }))
        sys.exit(0)
sys.exit(0)
```

### Validate User Prompts (UserPromptSubmit)
```python
#!/usr/bin/env python3
import json, sys, re

data = json.load(sys.stdin)
prompt = data.get("prompt", "")

# Block prompts with secrets
if re.search(r"(?i)(password|api.?key|secret)\s*[:=]\s*\S+", prompt):
    print(json.dumps({
        "decision": "block",
        "reason": "Please don't include secrets in prompts"
    }))
    sys.exit(0)

# Add helpful context
print(f"Working directory: {data.get('cwd', 'unknown')}")
sys.exit(0)
```

---

## Steps to Create

1. **Identify the hook event** - What triggers it?
2. **Decide hook type** - Command (script) or Prompt (LLM)?
3. **Write the script** - Save to `~/.claude/hooks/` or `.claude/hooks/`
4. **Make executable** - `chmod +x script.py`
5. **Add to settings** - Edit appropriate settings.json
6. **Restart Claude** - Hooks are snapshotted at session start

---

## Check Existing Hooks

```bash
# View configured hooks
cat ~/.claude/settings.json | jq '.hooks'

# List hook scripts
ls -la ~/.claude/hooks/

# Debug hook execution
claude --debug
```

---

## TODO: Future Hook Ideas

- [ ] **UserPromptSubmit: TMUX Pane & Session Awareness** - Create a hook that injects context about active tmux panes and session state into each user prompt. Could include: current pane layout, running processes in other panes, recent output from background panes, session name/window info.
