# 1. Ponytail

[All plugins](../../README.md#plugin-directory) · [Unslop →](../02-unslop/README.md)

| | |
|---|---|
| **Category** | Recommended five |
| **Author** | Dietrich Gebert |
| **Licence** | MIT |
| **Repository** | <https://github.com/DietrichGebert/ponytail> |
| **Plugin ID** | `ponytail@ponytail` |
| **Version checked** | 5.4.0, 23 December 2026 |
| **Tokens added to every session** | ~556 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Makes Claude write only the code you need and reuse what your project already has. [Made by Dietrich Gebert](https://github.com/DietrichGebert/ponytail), MIT licence.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

- **Try:**  `/ponytail-review` to review the code you just changed.
- **About the 53%:** this comes from the author’s own tests (39 tasks with Opus 5.5): 53% less code and 45% fewer tokens. Your results may differ.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Ponytail loads one prompt into every session. Before writing code, Claude must stop at the first option that works: does this need to exist, is it already in the codebase, does the standard library do it, is there a native platform feature, is there an installed dependency, can it be one line. Only then does it write the minimum that works.

The rule is not "fewest tokens". The author states that validation, error handling, security and accessibility are never cut, and that logic with a branch, a loop, a parser, money or security leaves one small test behind.

## Features

- Levels `lite`, `full` (default), `ultra` and `off`
- `/ponytail-review` reviews the current diff and the code it touches
- `/ponytail-audit` runs the same checks on the whole repository
- `/ponytail-debt` lists deferred `shortcut:` comments
- `/ponytail-gain` shows the author's benchmark figures
- `/ponytail-task-to-pr` turns a task into a reviewed GitHub pull request, and never merges it
- A band above the prompt with cost, tokens, agent time and test status (Claude Code 2.1.290 or later)

## Use cases

- Agents that add libraries or abstractions you did not ask for
- Reviewing a change before you commit it
- Finding what to fix or delete first in an older repository

## Requirements and dependencies

- Node.js on `PATH` for the hooks. Without it the skills still work, but each hook call shows a harmless `node: command not found`

What it contains: 7 skills; 3 hooks (SessionStart, SubagentStart, UserPromptSubmit); a band and local board drawn by a hooks module.

## Installation (Claude Code)

In a Claude Code session, send these one at a time:

```text
/plugin marketplace add DietrichGebert/ponytail
```

```text
/plugin install ponytail@ponytail
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update ponytail@ponytail
claude plugin uninstall ponytail@ponytail
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

| Setting | Where | Effect |
|---|---|---|
| `PONYTAIL_DEFAULT_MODE` | environment variable | Default level: `lite`, `full`, `ultra` or `off` |
| `defaultMode` | `%APPDATA%\ponytail\config.json` on Windows, `~/.config/ponytail/config.json` on macOS/Linux | Same, as a file |
| `ledger`, `webhookUrl`, `webhookToken`, `sendNames` | `/plugin configure ponytail@ponytail` | Local task board and an optional webhook. With no webhook URL, nothing leaves your machine |

```json
{
  "defaultMode": "lite"
}
```

## Usage examples

```text
/ponytail lite
/ponytail-review
/ponytail-review staged
/ponytail-audit
/ponytail band off
/ponytail off
```

## Claude Desktop

**Works in: Code tab; partly in chat.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Node.js for the hooks |
| **Account or API key** | None |

### Code tab

1. In PowerShell, run the two commands. They need the [terminal version of Claude Code](../../docs/installation.md#claude-code):

   ```powershell
   claude plugin marketplace add DietrichGebert/ponytail
   claude plugin install ponytail@ponytail
   ```

2. In Claude Desktop, open **Code** and start a new local session. The app reads the same settings.

### Chat

Chat loads the skills, so you can ask for a Ponytail review of code you paste. The always-on mode does not work there, because it is a hook.

1. In Claude Desktop, open **Plugins** in the sidebar (or **Customize > Plugins**).
2. Select **Add > Add marketplace** and enter `DietrichGebert/ponytail`.
3. Select **ponytail**, then **Add**.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Partly. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **`node: command not found` on every hook**: Install Node.js, or put it on the `PATH` of the shell that starts Claude Code.
- **The band does not appear**: It needs Claude Code 2.1.290 or later, in the terminal or the desktop app. It does not show in the VS Code panel, cloud sessions or `claude -p`.
- **The status line still shows a level after uninstalling**: Run the plugin's `scripts/uninstall.js` **before** removing the plugin; it cleans up the state files Ponytail writes outside its own folder.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- The 53% and 45% figures come from the author's own benchmark, not an independent one.
- Install only from `DietrichGebert/ponytail` on GitHub or `@dietrichgebert/ponytail` on npm. The author says it never ships `.exe` or `.dll` files.

## References

- [Official repository](https://github.com/DietrichGebert/ponytail)
- [Install guide](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md)
- [Benchmark method and limits](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md)
