# 23. CLAUDE.md Management

[← Hookify](../22-hookify/README.md) · [All plugins](../../README.md#plugin-directory) · [Ralph Loop →](../24-ralph-loop/README.md)

| | |
|---|---|
| **Category** | Improve Claude Code itself |
| **Author** | Anthropic (Isabella He) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management> |
| **Plugin ID** | `claude-md-management@claude-plugins-official` |
| **Version checked** | 1.0.0, 23 December 2026 |
| **Tokens added to every session** | ~116 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Reviews your `CLAUDE.md` file, which holds your project’s instructions, and adds what was learned in the session. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management).

```text
/plugin install claude-md-management@claude-plugins-official
```

- **Try:**  `/claude-md-management:revise-claude-md` at the end of a session.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Two tools for the file that holds your project's instructions. The skill compares your `CLAUDE.md` files with the current code and scores them. The command adds what was learned in the current session. It shows its proposed changes first.

## Features

- Finds out-of-date or missing instructions
- Separates shared notes (`CLAUDE.md`) from personal ones (`.claude.local.md`)
- Keeps additions short, about one line per idea

## Use cases

- At the end of a session where you had to explain something twice
- A check after a large refactor

## Requirements and dependencies

- None beyond Claude Code

What it contains: 1 skill (`claude-md-improver`); 1 command (`revise-claude-md`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install claude-md-management@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install claude-md-management@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update claude-md-management@claude-plugins-official
claude plugin uninstall claude-md-management@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. Keep `.claude.local.md` in `.gitignore`.

## Usage examples

```text
/claude-md-management:revise-claude-md
audit my CLAUDE.md files
check if my CLAUDE.md is up to date
```

## Claude Desktop

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: skills load; commands load as skills, which Claude applies when they fit |
| Cowork | Loads |

## Troubleshooting

- **Nothing useful is added**: Run it at the end of a session, before `/clear`; it works from the conversation.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- `CLAUDE.md` is loaded in every session, so each added line costs tokens.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management)
