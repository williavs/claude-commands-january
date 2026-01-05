---
description: Create a Claude Code hook to block or modify tool behavior
---

# Create a Hook

User wants to create a hook: **$ARGUMENTS**

## Hook Basics

Hooks are Python scripts in `~/.claude/hooks/` that run before tool execution.
- Exit 0 = allow
- Exit 2 = block (stderr shown to Claude)

## Steps

1. **Understand the request** - What should trigger? What should happen?

2. **Create the Python script** at `~/.claude/hooks/[name].py`:
```python
#!/usr/bin/env python3
import json
import re
import sys

MESSAGE = """
[Block message shown to Claude]
"""

BLOCKED_PATTERNS = [
    r"pattern1",
    r"pattern2",
]

def is_blocked(command: str) -> bool:
    for pattern in BLOCKED_PATTERNS:
        if re.search(pattern, command.strip()):
            return True
    return False

def main():
    try:
        input_data = json.load(sys.stdin)
    except json.JSONDecodeError as e:
        print(f"Error: Invalid JSON: {e}", file=sys.stderr)
        sys.exit(1)

    if input_data.get("tool_name") != "Bash":
        sys.exit(0)

    command = input_data.get("tool_input", {}).get("command", "")

    if is_blocked(command):
        print(MESSAGE, file=sys.stderr)
        sys.exit(2)

    sys.exit(0)

if __name__ == "__main__":
    main()
```

3. **Add to settings** - Edit `~/.claude/settings.json`, add to the hooks array:
```json
{
  "type": "command",
  "command": "python3 /home/willy/.claude/hooks/[name].py"
}
```

4. **Tell user to restart Claude** - Hooks are snapshotted at session start.

## Existing Hooks

Check `~/.claude/hooks/` for existing patterns to follow.

## Hook Input Structure

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "the command being run"
  }
}
```

## Matchers

Hooks can match specific tools:
- `"matcher": "Bash"` - only Bash commands
- `"matcher": "Read"` - only file reads
- `"matcher": "*"` - all tools
