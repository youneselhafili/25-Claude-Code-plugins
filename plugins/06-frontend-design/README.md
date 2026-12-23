# 6. Frontend Design

[← Claude Code Setup](../05-claude-code-setup/README.md) · [All plugins](../../README.md#plugin-directory) · [Figma →](../07-figma/README.md)

| | |
|---|---|
| **Category** | Design |
| **Author** | Anthropic (Prithvi Rajasekaran, Alexander Bricken) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design> |
| **Plugin ID** | `frontend-design@claude-plugins-official` |
| **Version checked** | 1.1.1, 23 December 2026 |
| **Tokens added to every session** | ~59 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Helps Claude build interfaces with a clear style of their own instead of the usual AI look. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design).

```text
/plugin install frontend-design@claude-plugins-official
```

- **Try:** “Build a landing page for a coffee shop in Casablanca.”
- **Compared with Unslop:** use this one to start a new page, and Unslop to fix an existing one.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Claude loads this skill by itself for interface work. It asks Claude to act like a design lead: ground the design in the subject, then make deliberate choices about palette, typography and layout instead of using default ones. It also names common signs of generated pages to avoid, such as all-caps labels and one accented word in a headline.

## Features

- Starts automatically for frontend work
- Guidance on typography, structure, color and the opening section
- Works with any frontend stack

## Use cases

- Starting a new page or component
- Reshaping an interface with a clearer direction

## Requirements and dependencies

- None beyond Claude Code

What it contains: 1 skill.

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install frontend-design@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install frontend-design@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update frontend-design@claude-plugins-official
claude plugin uninstall frontend-design@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. Put lasting brand rules, such as fonts and colors, in your project's `CLAUDE.md`.

## Usage examples

```text
Build a landing page for a coffee shop in Casablanca.
Create a dashboard for a music streaming app
Design a settings panel with dark mode
```

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | None |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `frontend-design`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install frontend-design@claude-plugins-official
```

### Chat

The skill loads in chat and helps when Claude designs a page or an artifact.

1. In Claude Desktop, open **Plugins** in the sidebar (or **Customize > Plugins**).
2. Search for **Frontend Design** and select **Add**. You can also start from its [marketplace page](https://claude.com/marketplace/plugins/frontend-design).

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **The result still looks generic**: Give the subject, the audience and the page's main job. You can also name the skill: `/frontend-design:frontend-design`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Design quality is subjective. The skill gives guidance and does not check the result in a browser; combine it with [Playwright](../15-playwright/README.md) for that.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design)
- [Frontend aesthetics cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb)
