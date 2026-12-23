# 5. Claude Code Setup

[← Agent Reach](../04-agent-reach/README.md) · [All plugins](../../README.md#plugin-directory) · [Frontend Design →](../06-frontend-design/README.md)

| | |
|---|---|
| **Category** | Recommended five |
| **Author** | Anthropic (Isabella He) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup> |
| **Plugin ID** | `claude-code-setup@claude-plugins-official` |
| **Version checked** | 1.0.1, 23 December 2026 |
| **Tokens added to every session** | ~101 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Scans your project and recommends the best hooks, skills, subagents and MCP servers for it, 1 or 2 of each. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup).

```text
/plugin install claude-code-setup@claude-plugins-official
```

- **Try:** “recommend automations for this project”
- **Good to know:** it only reads and recommends. It doesn’t change any files.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The skill reads your project: package files, framework, tests, existing `.claude/` settings. It then recommends the one or two most useful automations in each category. If you ask about one category only, it gives three to five options for it.

## Features

- Recommends MCP servers, skills, hooks, subagents and slash commands
- Read-only: you decide what to set up
- Ships reference lists of common patterns, and can search the web for your specific tools

## Use cases

- First setup of Claude Code in a project
- Deciding which of the other plugins here fit your project

## Requirements and dependencies

- None beyond Claude Code

What it contains: 1 skill (`claude-automation-recommender`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install claude-code-setup@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install claude-code-setup@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update claude-code-setup@claude-plugins-official
claude plugin uninstall claude-code-setup@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration.

## Usage examples

```text
recommend automations for this project
help me set up Claude Code
what hooks should I use?
```

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | None |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `claude-code-setup`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install claude-code-setup@claude-plugins-official
```

### Chat

**Not supported.** It reads the files of your project, which chat cannot open.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **The recommendations are too general**: Start Claude Code in the project's root folder, so it can see the package files, and ask about one category.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- It recommends only. Ask Claude separately to create what you choose.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup)
