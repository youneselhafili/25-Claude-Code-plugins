# 16. Chrome DevTools

[← Playwright](../15-playwright/README.md) · [All plugins](../../README.md#plugin-directory) · [Firecrawl →](../17-firecrawl/README.md)

| | |
|---|---|
| **Category** | Web, browser and documentation |
| **Author** | Chrome DevTools team (Google) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/ChromeDevTools/chrome-devtools-mcp> |
| **Plugin ID** | `chrome-devtools-mcp@claude-plugins-official` |
| **Version checked** | 1.11.0, 23 December 2026 |
| **Tokens added to every session** | ~524 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Lets Claude see what DevTools shows: errors, network requests and why a page is slow. [Made by the Chrome team](https://github.com/ChromeDevTools/chrome-devtools-mcp).

```text
/plugin install chrome-devtools-mcp@claude-plugins-official
```

- **Try:** “Find out why this page loads slowly.”
- **You need:** Node.js and Chrome.
- **Watch out:** Claude can see everything open in that browser. Google collects usage statistics by default, and you can turn that off with `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1`.

**Playwright or Chrome DevTools?** Use Playwright to test, and Chrome DevTools to find the cause of a problem.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Claude gets the information a developer sees in DevTools: performance traces, network requests, console messages with source locations, memory and accessibility. The browser starts when Claude first needs it, not when the server connects.

## Features

- Performance traces with explanations
- Network and console inspection
- Skills for slow loading (LCP), memory leaks, cookies and accessibility
- Browser automation with Puppeteer

## Use cases

- Finding why a page is slow
- Explaining a failed request or a console error

## Requirements and dependencies

- Node.js 20.19 or later, 22.12 or later, or 23 and above
- Current stable Chrome
- npm

What it contains: 7 skills; 1 local MCP server (`npx chrome-devtools-mcp@1.11.0`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install chrome-devtools-mcp@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install chrome-devtools-mcp@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update chrome-devtools-mcp@claude-plugins-official
claude plugin uninstall chrome-devtools-mcp@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

To turn off usage statistics and update checks, in `~/.claude/settings.json`:

```json
{
  "env": {
    "CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS": "1",
    "CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS": "1"
  }
}
```

For options such as `--headless`, `--isolated` or `--slim`, disable the plugin and add the server yourself:

```powershell
claude mcp add chrome-devtools --scope user '--' npx chrome-devtools-mcp@latest --isolated
```

## Usage examples

```text
Find out why this page loads slowly.
Check the performance of https://developers.chrome.com
List the failed network requests on localhost:3000.
```

## Claude Desktop

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

The project publishes a standard configuration for MCP clients. For chat, add it to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Partly: skills load; the plugin's local server is ignored |
| Cowork | Loads when the session runs on your computer |

## Troubleshooting

- **Note about packages that were not installed**: We saw this during our install test. The server is fetched by `npx` when it starts. We did not start it, so check `/mcp` after installing.
- **Two copies of the server**: Remove an older `chrome-devtools` entry with `claude mcp remove chrome-devtools`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Claude can read and change everything open in that browser.
- Performance tools may send page URLs to Google's CrUX service. The `--no-performance-crux` option stops this.
- Only Chrome and Chrome for Testing are officially supported.

## References

- [Official repository](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [Troubleshooting](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md)
- [Configuration](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/configuration.md)
