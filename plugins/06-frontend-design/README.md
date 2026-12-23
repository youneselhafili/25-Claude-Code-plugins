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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: skills load |
| Cowork | Loads |

## Troubleshooting

- **The result still looks generic**: Give the subject, the audience and the page's main job. You can also name the skill: `/frontend-design:frontend-design`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Design quality is subjective. The skill gives guidance and does not check the result in a browser; combine it with [Playwright](../15-playwright/README.md) for that.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design)
- [Frontend aesthetics cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb)
