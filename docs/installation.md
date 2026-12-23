# Installation

[← README](../README.md)

- [Claude Code](#claude-code)
- [Claude Desktop](#claude-desktop)
- [Install the plugins](#install-the-plugins)
- [Tools some plugins need](#tools-some-plugins-need)

## Claude Code

You need 4 GB of RAM, an internet connection, and Windows 10 (1809) or later, macOS 13 or later, Ubuntu 20.04 or later, Debian 10 or later, or Alpine 3.19 or later.

### Windows PowerShell

```powershell
irm https://claude.ai/install.ps1 | iex
```

You do not need to run it as Administrator. Or use WinGet, which does not update by itself:

```powershell
winget install Anthropic.ClaudeCode
```

[Git for Windows](https://git-scm.com/downloads/win) is recommended. Without it, Claude Code runs commands in PowerShell instead of Bash.

### macOS and Linux

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Or with Homebrew, which does not update by itself:

```bash
brew install --cask claude-code
```

### Check and sign in

Open a **new** terminal:

```powershell
claude --version
cd C:\path\to\your\project
claude
```

The first start asks you to sign in. Update later with `claude update`.

### Remove Claude Code

For the PowerShell installer:

```powershell
Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force
Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force
```

For the macOS/Linux installer:

```bash
rm -f ~/.local/bin/claude
rm -rf ~/.local/share/claude
```

Your settings in `~/.claude` stay.

## Claude Desktop

1. Download the app from [claude.ai/download](https://claude.ai/download) for Windows or macOS. For Ubuntu and Debian (beta), follow the [Linux guide](https://code.claude.com/docs/en/desktop-linux).
2. Install it, open it and sign in.
3. For plugins, open the **Code** tab. It needs a paid Claude plan. It includes Claude Code, so you do not need the terminal version or Node.js for the tab itself.

Next: [Claude Desktop guide](claude-desktop-guide.md).

## Install the plugins

There are three ways:

| Where | How |
|---|---|
| Claude Code session | `/plugin install <plugin>@<marketplace>` |
| Terminal | `claude plugin install <plugin>@<marketplace>` |
| Claude Desktop, Code tab | **+ > Add plugins** |

The command for each plugin is in the [README table](../README.md#installation) and on its page. Commands ending in `@claude-plugins-official` use Anthropic's marketplace. Claude Code adds it the first time you start an interactive session. In a script on a new computer, add it first:

```powershell
claude plugin marketplace add anthropics/claude-plugins-official
```

Three plugins come from their authors' own marketplaces:

```powershell
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail

claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir

claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

[Agent Reach](../plugins/04-agent-reach/README.md) has its own installer.

### Example: a starter set

```powershell
claude plugin install claude-code-setup@claude-plugins-official
claude plugin install frontend-design@claude-plugins-official
claude plugin install context7@claude-plugins-official
claude plugin list
```

The same commands work on macOS and Linux.

## Tools some plugins need

| Tool | Windows PowerShell | macOS |
|---|---|---|
| Node.js | `winget install OpenJS.NodeJS.LTS` | `brew install node` |
| Python | `winget install Python.Python.3.13` | `brew install python` |
| Git | `winget install Git.Git` | `brew install git` |
| GitHub CLI | `winget install GitHub.cli` | `brew install gh` |

On Linux, use your distribution's packages. Open a new terminal after installing. On Windows, also check `python3 --version`: [Hookify](../plugins/22-hookify/README.md#troubleshooting) needs that exact name.

## Sources

- [Set up Claude Code](https://code.claude.com/docs/en/setup)
- [Get started with the desktop app](https://code.claude.com/docs/en/desktop-quickstart)
- [Install and manage plugins](https://code.claude.com/docs/en/plugins/install)
