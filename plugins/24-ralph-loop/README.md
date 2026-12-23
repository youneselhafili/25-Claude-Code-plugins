# 24. Ralph Loop

[← CLAUDE.md Management](../23-claude-md-management/README.md) · [All plugins](../../README.md#plugin-directory) · [Skill Creator →](../25-skill-creator/README.md)

| | |
|---|---|
| **Category** | Improve Claude Code itself |
| **Author** | Anthropic |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop> |
| **Plugin ID** | `ralph-loop@claude-plugins-official` |
| **Version checked** | 1.0.1, 23 December 2026 |
| **Tokens added to every session** | ~42 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Makes Claude repeat the same task until it is finished. It works best when tests can show that the work is done. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop).

```text
/plugin install ralph-loop@claude-plugins-official
```

- **Try:**  `/ralph-loop:ralph-loop "Fix all failing tests. Output <promise>DONE</promise> when they pass" --completion-promise "DONE" --max-iterations 10`
- **Watch out:** always set `--max-iterations`. Without it there is no limit, and it can use up your plan. To stop it: `/ralph-loop:cancel-ralph`.
- **On Windows:** you need Git for Windows.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

You give a task once. Each time Claude tries to stop, the hook sends the same task again, and Claude continues from the files it already changed. The loop ends when Claude writes your completion phrase inside `<promise>` tags or reaches the maximum number of rounds. The technique comes from Geoffrey Huntley.

## Features

- Runs inside your current session
- `--completion-promise` sets the phrase that ends the loop
- `--max-iterations` sets a hard limit

## Use cases

- Making a failing test suite pass
- Well-defined work that tests or a linter can check

## Requirements and dependencies

- Bash. On Windows, install Git for Windows

What it contains: 3 commands; 1 hook (Stop).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install ralph-loop@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install ralph-loop@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update ralph-loop@claude-plugins-official
claude plugin uninstall ralph-loop@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration file. Always give both options.

On Windows, `bash` may start WSL instead of Git Bash. In that case, edit the hook's command in `~/.claude/plugins/cache/claude-plugins-official/ralph-loop/1.0.1/hooks/hooks.json`:

```json
{
  "type": "command",
  "command": "\"C:/Program Files/Git/bin/bash.exe\" \"${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh\""
}
```

A plugin update replaces this file, so you may need to do it again.

## Usage examples

```text
/ralph-loop:ralph-loop "Fix all failing tests. Output <promise>DONE</promise> when they pass" --completion-promise "DONE" --max-iterations 10
/ralph-loop:cancel-ralph
```

A good task says what "finished" means, and what to do if Claude is blocked.

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Git for Windows |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `ralph-loop`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install ralph-loop@claude-plugins-official
```

### Chat

**Not supported.** The loop works through a hook, which chat ignores.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **`execvpe(/bin/bash) failed` or `wsl:` errors**: `bash` points to WSL. Use the Windows fix above.
- **The loop does not stop**: Run `/ralph-loop:cancel-ralph`. The completion phrase must match exactly.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- With no `--max-iterations`, there is no limit and it can use up your plan.
- Not suited to work that needs human judgment, or to debugging in production.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop)
- [Original technique](https://ghuntley.com/ralph/)
