# 9. Superpowers

[← Canva](../08-canva/README.md) · [All plugins](../../README.md#plugin-directory) · [Feature Dev →](../10-feature-dev/README.md)

| | |
|---|---|
| **Category** | Code and quality |
| **Author** | Jesse Vincent |
| **Licence** | MIT |
| **Repository** | <https://github.com/obra/superpowers> |
| **Plugin ID** | `superpowers@claude-plugins-official` |
| **Version checked** | 7.0.2, 23 December 2026 |
| **Tokens added to every session** | ~706 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Teaches Claude to work with a method: ask questions, make a plan, write tests, then review its own work. [Made by Jesse Vincent](https://github.com/obra/superpowers), MIT licence.

```text
/plugin install superpowers@claude-plugins-official
```

- **Try:** say what you want to build, and it starts asking questions by itself.
- **Watch out:** it can feel slow on small tasks because it goes through many steps.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Superpowers is a full development method made of skills that start by themselves. Claude first asks what you want, shows a design in short parts, writes a plan with small tasks, then implements it with tests written first and reviews between tasks.

## Features

- `brainstorming`: questions before building
- `writing-plans`: small tasks with exact paths and checks
- `subagent-driven-development` or `executing-plans`: carries out the plan
- `test-driven-development`: failing test, then code
- `systematic-debugging`: four-phase root cause search
- `requesting-code-review`, `using-git-worktrees`, `finishing-a-development-branch`
- `diagnosing-superpowers`: explains what went wrong in a session

## Use cases

- Features that take hours, not minutes
- Projects where tests and reviews matter
- Difficult bugs

## Requirements and dependencies

- Git, for the worktree and branch skills

What it contains: 15 skills; 1 hook (SessionStart).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install superpowers@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install superpowers@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update superpowers@claude-plugins-official
claude plugin uninstall superpowers@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

Optional. To stop the version check in the brainstorming companion page, set this in `~/.claude/settings.json`:

```json
{
  "env": {
    "SUPERPOWERS_DISABLE_TELEMETRY": "1"
  }
}
```

## Usage examples

```text
Let's build a habit tracker with reminders.
/superpowers:brainstorming
/superpowers:systematic-debugging
figure out what went wrong with superpowers in this session
```

## Claude Desktop

**Works in: Code tab; partly in chat.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Git; Git for Windows recommended |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `superpowers`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install superpowers@claude-plugins-official
```

### Chat

The skills load in chat, and brainstorming and planning are useful there. Starting by itself, subagents, worktrees and running tests are not available.

1. In Claude Desktop, open **Plugins** in the sidebar (or **Customize > Plugins**).
2. Search for **Superpowers** and select **Add**. You can also start from its [marketplace page](https://claude.com/marketplace/plugins/superpowers).

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Partly. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **A skill starts when it should not, or stays silent**: Ask Claude to "figure out what went wrong with superpowers in this session".
- **Too slow for a small change**: Say that it is a small change and you want no design document, or disable the plugin for that project.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- It overlaps with [Feature Dev](../10-feature-dev/README.md). Use one of the two.
- The optional visual companion loads a logo from the author's site, which reveals the plugin version. The setting above turns it off.

## References

- [Official repository](https://github.com/obra/superpowers)
- [Release announcement](https://blog.fsck.com/2025/10/09/superpowers/)
