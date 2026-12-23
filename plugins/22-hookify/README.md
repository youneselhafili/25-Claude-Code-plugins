# 22. Hookify

[← Commit Commands](../21-commit-commands/README.md) · [All plugins](../../README.md#plugin-directory) · [CLAUDE.md Management →](../23-claude-md-management/README.md)

| | |
|---|---|
| **Category** | Improve Claude Code itself |
| **Author** | Anthropic |
| **Licence** | Apache 2.0 licence file; its README says MIT |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify> |
| **Plugin ID** | `hookify@claude-plugins-official` |
| **Version checked** | 0.1.1, 23 December 2026 |
| **Tokens added to every session** | ~218 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Tell it what Claude shouldn’t do, and it creates the rule for you without code. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify).

```text
/plugin install hookify@claude-plugins-official
```

- **Try:**  `/hookify:hookify Warn me when I use rm -rf commands`
- **Good to know:** by default it only warns. To block the action, the rule needs `action: block`.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

You describe a behavior to prevent, and Hookify writes a rule file in your project's `.claude/` folder. Its hooks compare Claude's actions with your rules. New rules work at once, without a restart. With no description, it studies the conversation to find what you corrected.

## Features

- Rules are short Markdown files
- Events: `bash`, `file`, `stop`, `prompt`, `all`
- `warn` (default) or `block`
- List, enable and disable rules

## Use cases

- Blocking destructive commands
- Reminding Claude about debug code
- Requiring tests before Claude stops

## Requirements and dependencies

- Python 3.7 or later, available under the name `python3`

What it contains: 4 commands; 1 skill; 1 agent; 4 hooks (PreToolUse, PostToolUse, Stop, UserPromptSubmit).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install hookify@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install hookify@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update hookify@claude-plugins-official
claude plugin uninstall hookify@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

Example: `.claude/hookify.dangerous-rm.local.md`

```markdown
---
name: block-dangerous-rm
enabled: true
event: bash
pattern: rm\s+-rf
action: block
---

This command can delete important files. Check the path first.
```

Example with several conditions, which must all match:

```markdown
---
name: api-key-in-typescript
enabled: true
event: file
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.tsx?$
  - field: new_text
    operator: regex_match
    pattern: (API_KEY|SECRET|TOKEN)\s*=\s*["']
---

Use an environment variable instead of a value in the code.
```

Operators: `regex_match`, `contains`, `equals`, `not_contains`, `starts_with`, `ends_with`.

## Usage examples

```text
/hookify:hookify Warn me when I use rm -rf commands
/hookify:hookify
/hookify:list
/hookify:configure
```

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Python, available as `python3` |
| **Account or API key** | None |

### Code tab

Check `python3 --version` first: many Windows computers do not have that name. See [Troubleshooting](#troubleshooting).

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `hookify`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install hookify@claude-plugins-official
```

### Chat

**Not supported.** The rules work through hooks, which chat ignores.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **Rules never trigger on Windows**: The hooks call `python3`. On many Windows machines, including our test machine, that name only opens a Microsoft Store shortcut. Run `python3 --version`; if it fails, install Python from the Store or make `python3` available on `PATH`.
- **One rule does not trigger**: Check that the file is in the project's `.claude/` folder, `enabled` is `true`, and the pattern matches.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Rules are text patterns. The `rm\s+-rf` rule does not catch `rm -r -f`, so a rule is a reminder, not a security barrier.
- `bash` rules check only the Bash tool. On Windows, Claude can also run commands through its PowerShell tool, and those rules do not see them.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify)
