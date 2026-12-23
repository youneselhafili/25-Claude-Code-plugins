# 21. Commit Commands

[← Supabase](../20-supabase/README.md) · [All plugins](../../README.md#plugin-directory) · [Hookify →](../22-hookify/README.md)

| | |
|---|---|
| **Category** | Improve Claude Code itself |
| **Author** | Anthropic |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands> |
| **Plugin ID** | `commit-commands@claude-plugins-official` |
| **Version checked** | 1.0.1, 23 December 2026 |
| **Tokens added to every session** | ~71 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Commits, pushes and opens a pull request with one command, and writes the message for you. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands).

```text
/plugin install commit-commands@claude-plugins-official
```

- **Try:**  `/commit-commands:commit`
- **You need:** GitHub’s `gh` tool if you want to use `/commit-commands:commit-push-pr`.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Three commands for everyday Git work. Claude reads your changes and recent commit messages, then writes a message in the same style.

## Features

- `commit`: stages the relevant files and commits
- `commit-push-pr`: creates a branch if you are on `main`, commits, pushes and opens a pull request
- `clean_gone`: deletes local branches, and their worktrees, whose remote branch no longer exists

## Use cases

- Routine commits
- Opening a pull request with a summary and test plan
- Cleaning up after merges

## Requirements and dependencies

- Git
- For `commit-push-pr`: GitHub CLI signed in, and a remote named `origin`

What it contains: 3 commands.

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install commit-commands@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install commit-commands@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update commit-commands@claude-plugins-official
claude plugin uninstall commit-commands@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. For pull requests:

```powershell
winget install --id GitHub.cli
gh auth login
```

## Usage examples

```text
/commit-commands:commit
/commit-commands:commit-push-pr
/commit-commands:clean_gone
```

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Git; GitHub CLI (`gh`) for pull requests |
| **Account or API key** | GitHub account for pull requests |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `commit-commands`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install commit-commands@claude-plugins-official
```

### Chat

**Not supported.** It runs Git in your project folder, which chat cannot do.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **The pull request is not created**: Run `gh auth status` and check that the repository has a GitHub remote.
- **`clean_gone` finds nothing**: Run `git fetch --prune` first.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- `commit-push-pr` publishes your work in one step. Read the changes first.
- Before `clean_gone`, check that no local branch holds work you still need.
- Commit messages include a Claude Code attribution.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands)
- [GitHub CLI](https://cli.github.com/)
