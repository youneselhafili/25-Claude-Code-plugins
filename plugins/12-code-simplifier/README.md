# 12. Code Simplifier

[← Code Review](../11-code-review/README.md) · [All plugins](../../README.md#plugin-directory) · [Security Guidance →](../13-security-guidance/README.md)

| | |
|---|---|
| **Category** | Code and quality |
| **Author** | Anthropic |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier> |
| **Plugin ID** | `code-simplifier@claude-plugins-official` |
| **Version checked** | 1.0.0, 23 December 2026 |
| **Tokens added to every session** | ~47 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

An agent that makes recently written code easier to read without changing what it does. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier).

```text
/plugin install code-simplifier@claude-plugins-official
```

- **Try:** “Use code-simplifier on the files I changed today.”

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

An agent that rewrites recent code to be clearer and more consistent while keeping its behavior. It follows the standards in your `CLAUDE.md` and prefers explicit code over very compact code. It runs on an Opus model.

## Features

- Focuses on recently changed code unless you say otherwise
- Preserves features, outputs and behavior
- Applies your project's conventions

## Use cases

- Cleaning up after a long session
- Making code easier to review

## Requirements and dependencies

- None beyond Claude Code

What it contains: 1 agent.

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install code-simplifier@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install code-simplifier@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update code-simplifier@claude-plugins-official
claude plugin uninstall code-simplifier@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. Write your conventions in `CLAUDE.md`: the agent's built-in examples are for JavaScript, TypeScript and React.

## Usage examples

```text
Use code-simplifier on the files I changed today.
Use code-simplifier on src/payments only.
```

## Claude Desktop

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | No: agents are ignored |
| Cowork | Loads |

## Troubleshooting

- **Claude does not use it**: Name it: "use the code-simplifier agent".

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- It edits files. Commit first and run your tests after.
- It has no command; you ask for it in words.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier)
