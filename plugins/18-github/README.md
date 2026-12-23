# 18. GitHub

[← Firecrawl](../17-firecrawl/README.md) · [All plugins](../../README.md#plugin-directory) · [Notion →](../19-notion/README.md)

| | |
|---|---|
| **Category** | Your services |
| **Author** | GitHub |
| **Licence** | MIT (server) |
| **Repository** | <https://github.com/github/github-mcp-server> |
| **Plugin ID** | `github@claude-plugins-official` |
| **Version checked** | commit c9308d8, 23 December 2026 |
| **Tokens added to every session** | ~0, plus tool definitions |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Claude manages your issues, pull requests and repositories. [GitHub’s official server](https://github.com/github/github-mcp-server).

```text
/plugin install github@claude-plugins-official
```

- **Try:** “List my open pull requests and what blocks each one.”
- **You need:** a GitHub token in the `GITHUB_PERSONAL_ACCESS_TOKEN` variable. Give it only the repositories and permissions you need, and never put it in your code.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin connects Claude to GitHub's hosted MCP server. It sends the token in your `GITHUB_PERSONAL_ACCESS_TOKEN` variable with each request, so Claude can do only what that token allows.

## Features

- Issues, pull requests and repositories
- Code search
- Other GitHub features, depending on the token's permissions

## Use cases

- Listing what blocks your pull requests
- Creating or sorting issues

## Requirements and dependencies

- A GitHub personal access token
- The variable set **before** you start Claude Code

What it contains: 1 remote MCP server (`https://api.githubcopilot.com/mcp/`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install github@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install github@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update github@claude-plugins-official
claude plugin uninstall github@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

Create a fine-grained token at <https://github.com/settings/personal-access-tokens/new>. Select only the repositories and permissions you need, and set an expiry date.

**Windows PowerShell** (saved for your user; open a new terminal afterwards)

```powershell
$t = Read-Host "GitHub token" -AsSecureString
$p = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($t))
[Environment]::SetEnvironmentVariable("GITHUB_PERSONAL_ACCESS_TOKEN", $p, "User")
```

**macOS / Linux** (current terminal only)

```bash
read -rs GITHUB_PERSONAL_ACCESS_TOKEN && export GITHUB_PERSONAL_ACCESS_TOKEN
claude
```

Both ask for the token, so it does not stay in your command history.

## Usage examples

```text
List my open pull requests and what blocks each one.
Create an issue for the login bug we just found.
```

## Claude Desktop

**Works in: Chat (as an MCP server) and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | Remote: `https://api.githubcopilot.com/mcp/` (Code tab). Local: `github-mcp-server` (chat) |
| **Dependencies** | None for the Code tab; the `github-mcp-server` program for chat |
| **Account or API key** | Code tab: token in `GITHUB_PERSONAL_ACCESS_TOKEN`. Chat: GitHub sign-in |

### Code tab

Before you start, save your token as shown in [Configuration](#configuration), then restart Claude Desktop.

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `github`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install github@claude-plugins-official
```

### Chat

GitHub publishes its server as a Windows program. It needs no Docker and no token in a file: it opens a GitHub sign-in page the first time Claude uses it, and again after each restart.

1. Download the program in PowerShell. For an ARM computer, replace `x86_64` with `arm64`:

   ```powershell
   $dir = "$env:LOCALAPPDATA\Programs\github-mcp-server"
   New-Item -ItemType Directory -Force $dir | Out-Null
   Invoke-WebRequest "https://github.com/github/github-mcp-server/releases/latest/download/github-mcp-server_Windows_x86_64.zip" -OutFile "$dir\server.zip" -UseBasicParsing
   Expand-Archive "$dir\server.zip" $dir -Force
   & "$dir\github-mcp-server.exe" --version
   ```

2. In Claude Desktop, open **Settings > Developer > Edit Config**. Keep a copy of the file before you change it:

   ```powershell
   Copy-Item "$env:APPDATA\Claude\claude_desktop_config.json" "$env:APPDATA\Claude\claude_desktop_config.backup.json"
   ```

3. Add this entry with your Windows user name in the path. If the file already has `mcpServers`, add only the inner part and keep everything else:

   ```json
   {
     "mcpServers": {
       "github": {
         "command": "C:\\Users\\YOUR_NAME\\AppData\\Local\\Programs\\github-mcp-server\\github-mcp-server.exe",
         "args": ["stdio"]
       }
     }
   }
   ```

4. Quit Claude Desktop completely, from its icon next to the clock too, and open it again.

Anthropic also documents a custom connector with the address `https://api.githubcopilot.com/mcp/`, but GitHub's guide says that this is not supported, so we recommend the program. To let Claude only read a repository in chat, the built-in [GitHub integration](https://claude.com/docs/connectors/github/index) is simpler.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes, if you add its MCP server yourself. See [Chat](#chat) |
| Cowork | Loads; connect the server on the plugin's page |

## Troubleshooting

- **Authentication fails**: Check that the variable exists in the terminal that starts Claude Code, and that the token has not expired.
- **A repository is missing**: The token does not include it.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Claude can change your repositories. Read each action before approving it.
- The npm package `@modelcontextprotocol/server-github` is deprecated.

## References

- [Official repository](https://github.com/github/github-mcp-server)
- [GitHub's guide for Claude](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md)
- [Anthropic: custom connectors](https://claude.com/docs/connectors/custom/add-unlisted)
