# 11. Code Review

[← Feature Dev](../10-feature-dev/README.md) · [All plugins](../../README.md#plugin-directory) · [Code Simplifier →](../12-code-simplifier/README.md)

| | |
|---|---|
| **Category** | Code and quality |
| **Author** | Anthropic (Boris Cherny) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review> |
| **Plugin ID** | `code-review@claude-plugins-official` |
| **Version checked** | 1.0.1, 23 December 2026 |
| **Tokens added to every session** | ~13 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Four agents review your pull request at the same time and keep only the problems they are confident about. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review).

```text
/plugin install code-review@claude-plugins-official
```

- **Try:**  `/code-review:code-review` on the pull request’s branch.
- **Good to know:** Claude Code [already has](https://code.claude.com/docs/en/code-review) [`/code-review`](https://code.claude.com/docs/en/code-review) built in. Try that first, as it may be enough.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The command reviews a GitHub pull request. It skips closed, draft, trivial and already reviewed pull requests. Two agents check your `CLAUDE.md` rules and two look for bugs, then further agents validate each finding before you see it. Results go to the terminal unless you add `--comment`.

## Features

- Four parallel review agents, plus a validation step
- Ignores issues that existed before, style opinions and what a linter would catch
- `--comment` posts inline comments on the pull request

## Use cases

- A second opinion before asking a colleague
- Checking that a change follows your `CLAUDE.md`

## Requirements and dependencies

- A Git repository on GitHub
- GitHub CLI (`gh`), installed and signed in

What it contains: 1 command.

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install code-review@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install code-review@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update code-review@claude-plugins-official
claude plugin uninstall code-review@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

Install and sign in to the GitHub CLI.

```powershell
winget install --id GitHub.cli
gh auth login
```

```bash
brew install gh
gh auth login
```

Review quality depends on clear rules in your `CLAUDE.md`.

## Usage examples

```text
/code-review:code-review
/code-review:code-review --comment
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

- **Nothing is posted**: The pull request may be closed, a draft, trivial or already reviewed, or you left out `--comment`.
- **`gh` commands fail**: Run `gh auth status`, then `gh auth login`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Claude Code has its own `/code-review`. The plugin's command is `/code-review:code-review`.
- The plugin's README describes scores from 0 to 100 with a threshold of 80. The command file we read validates each finding with another agent instead, so editing that threshold has no effect.
- Anthropic's managed Code Review for GitHub is a third, separate product for Team and Enterprise plans.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review)
- [Ways to get a review](https://code.claude.com/docs/en/code-review)
- [GitHub CLI](https://cli.github.com/)
