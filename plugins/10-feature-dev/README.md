# 10. Feature Dev

[← Superpowers](../09-superpowers/README.md) · [All plugins](../../README.md#plugin-directory) · [Code Review →](../11-code-review/README.md)

| | |
|---|---|
| **Category** | Code and quality |
| **Author** | Anthropic (Sid Bidasaria) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev> |
| **Plugin ID** | `feature-dev@claude-plugins-official` |
| **Version checked** | 1.0.1, 23 December 2026 |
| **Tokens added to every session** | ~194 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Builds a new feature in 7 steps, from understanding your code to the final review. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev).

```text
/plugin install feature-dev@claude-plugins-official
```

- **Try:**  `/feature-dev:feature-dev Add login with Google`
- **Good to know:** it is similar to Superpowers. Pick one of the two.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

One command guides a feature through seven phases:

1. **Discovery**: clarify the request and constraints.
2. **Codebase exploration**: two or three agents study similar code.
3. **Clarifying questions**: edge cases, errors, compatibility. It waits for your answers.
4. **Architecture design**: several approaches with trade-offs. You choose.
5. **Implementation**: starts only after you approve.
6. **Quality review**: three agents check simplicity, bugs and conventions.
7. **Summary**: what was built, decisions, changed files, next steps.

## Features

- Parallel exploration and design agents
- Two points where it waits for you: questions and architecture
- A review that reports only high-confidence issues
- Each agent can also be used alone

## Use cases

- Features that touch several files
- Work that needs an architecture decision
- Learning an unfamiliar codebase

## Requirements and dependencies

- A Git repository, for the review phase
- An existing codebase to learn from

What it contains: 1 command; 3 agents (`code-explorer`, `code-architect`, `code-reviewer`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install feature-dev@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install feature-dev@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update feature-dev@claude-plugins-official
claude plugin uninstall feature-dev@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. Its reviewer follows the rules in your `CLAUDE.md`.

## Usage examples

```text
/feature-dev:feature-dev Add login with Google
/feature-dev:feature-dev Add rate limiting to API endpoints
Launch code-explorer to trace how authentication works
```

## Claude Desktop

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Partly: commands load as skills, which Claude applies when they fit; agents are ignored |
| Cowork | Loads |

## Troubleshooting

- **Exploration is slow**: Normal on a large codebase.
- **Too many questions**: Give more detail in the request, or say "whatever you think is best".

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Too heavy for one-line fixes, small tasks or urgent hotfixes, according to its own documentation.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev)
