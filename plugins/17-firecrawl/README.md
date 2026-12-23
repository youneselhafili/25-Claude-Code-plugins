# 17. Firecrawl

[← Chrome DevTools](../16-chrome-devtools/README.md) · [All plugins](../../README.md#plugin-directory) · [GitHub →](../18-github/README.md)

| | |
|---|---|
| **Category** | Web, browser and documentation |
| **Author** | Firecrawl |
| **Licence** | MIT |
| **Repository** | <https://github.com/firecrawl/firecrawl-claude-plugin> |
| **Plugin ID** | `firecrawl@claude-plugins-official` |
| **Version checked** | 2.0.0, 23 December 2026 |
| **Tokens added to every session** | ~180 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Searches the web and turns pages into clean text that Claude can read. [Made by Firecrawl](https://github.com/firecrawl/firecrawl-claude-plugin).

```text
/plugin install firecrawl@claude-plugins-official
```

- **Try:** “Use Firecrawl to compare the pricing pages of these 3 sites.”
- **You need:** a Firecrawl account. The free plan includes [1,000 credits a month](https://www.firecrawl.dev/pricing).

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Firecrawl searches the web and returns pages as clean text or structured data. Since version 2.0.0 the plugin uses Firecrawl's hosted server, so you no longer install the Firecrawl command-line tool.

## Features

- Web search and page reading
- A developer index for programming questions
- A research index for scientific papers and US government publications

## Use cases

- Comparing competitors' pages
- Research with sources

## Requirements and dependencies

- A Firecrawl account
- Sign-in through `/mcp`

What it contains: 3 skills; 1 remote MCP server (`https://mcp.firecrawl.dev/v2/mcp-search`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install firecrawl@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install firecrawl@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update firecrawl@claude-plugins-official
claude plugin uninstall firecrawl@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

After installing, run `/mcp`, select **firecrawl** and connect your account.

## Usage examples

```text
Use Firecrawl to compare the pricing pages of these 3 sites.
Use Firecrawl to find recent sources on solar storage and summarize them with citations.
```

## Claude Desktop

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: skills load; the remote server works once you connect it under Connectors |
| Cowork | Loads; connect the server on the plugin's page |

## Troubleshooting

- **Authentication error**: Reconnect through `/mcp`.
- **Crawl, map or agent commands are missing**: They left the plugin in version 2.0.0. Firecrawl keeps them in its CLI skills: `npx skills add firecrawl/cli`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Free plan on 23 December 2026: 1,000 credits a month. A basic page costs 1 credit and ten search results cost 2.
- The official marketplace installs 2.0.0. Firecrawl's repository is already at 2.22.0 with more skills, so its README may describe things you do not have.

## References

- [Official repository](https://github.com/firecrawl/firecrawl-claude-plugin)
- [Pricing](https://www.firecrawl.dev/pricing)
- [Documentation](https://docs.firecrawl.dev)
