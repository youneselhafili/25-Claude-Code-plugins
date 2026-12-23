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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: commands load as skills, which Claude applies when they fit |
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
