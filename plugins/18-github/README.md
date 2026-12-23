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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

For chat, Anthropic documents a custom connector with the base URL `https://api.githubcopilot.com/mcp/`; people sign in to GitHub in the browser. GitHub's own guide still says this is not supported and recommends its Docker image. Anthropic's page is specific about this case, so try the connector first.

GitHub's Docker alternative, for `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT"
      }
    }
  }
}
```

This file stores the token as plain text. Never share or commit it.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: the remote server works once you connect it under Connectors |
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
