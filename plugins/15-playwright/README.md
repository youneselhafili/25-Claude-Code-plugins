# 15. Playwright

[← Context7](../14-context7/README.md) · [All plugins](../../README.md#plugin-directory) · [Chrome DevTools →](../16-chrome-devtools/README.md)

| | |
|---|---|
| **Category** | Web, browser and documentation |
| **Author** | Microsoft |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/microsoft/playwright-mcp> |
| **Plugin ID** | `playwright@claude-plugins-official` |
| **Version checked** | commit c9308d8, 23 December 2026 |
| **Tokens added to every session** | ~0, plus tool definitions |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Lets Claude open a browser, click, fill in forms, take screenshots and test your site. [Made by Microsoft](https://github.com/microsoft/playwright-mcp).

```text
/plugin install playwright@claude-plugins-official
```

- **Try:** “Open localhost:3000 and test the signup form.”
- **You need:** Node.js.

**Playwright or Chrome DevTools?** Use Playwright to test, and Chrome DevTools to find the cause of a problem.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Claude controls a real browser. It reads the page's accessibility tree, which is structured text, so it does not need to interpret screenshots. The browser window is visible by default.

## Features

- Open pages, click, type, fill in forms, take screenshots
- Chrome, Firefox, WebKit and Edge
- Device emulation and isolated profiles

## Use cases

- Testing a form or a checkout on your local site
- Checking a page on a phone size
- Reproducing a bug

## Requirements and dependencies

- Node.js 20 or later

What it contains: 1 local MCP server (`npx @playwright/mcp@latest`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install playwright@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install playwright@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update playwright@claude-plugins-official
claude plugin uninstall playwright@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

The plugin starts the server without options. To add options, disable the plugin and add the server yourself:

```powershell
claude mcp add playwright '--' npx '@playwright/mcp@latest' --headless --isolated
```

The quotes matter in PowerShell. On macOS and Linux the same line works.

| Option | Effect |
|---|---|
| `--headless` | No visible window |
| `--isolated` | Keeps the profile in memory only |
| `--browser firefox` | `chrome`, `firefox`, `webkit` or `msedge` |
| `--device "iPhone 15"` | Emulates a device |

Most options also have an environment variable, such as `PLAYWRIGHT_MCP_HEADLESS`.

## Usage examples

```text
Open localhost:3000 and test the signup form.
Take a screenshot of the pricing page at phone size.
```

## Claude Desktop

**Works in: Chat (as an MCP server) and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | Local: `npx @playwright/mcp@latest` |
| **Dependencies** | Node.js; Google Chrome |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `playwright`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install playwright@claude-plugins-official
```

### Chat

Chat ignores the server inside the plugin, but you can add the same server yourself:

1. Install [Node.js](https://nodejs.org/) (`winget install OpenJS.NodeJS.LTS`).
2. In Claude Desktop, open **Settings > Developer > Edit Config**. Keep a copy of the file before you change it:

   ```powershell
   Copy-Item "$env:APPDATA\Claude\claude_desktop_config.json" "$env:APPDATA\Claude\claude_desktop_config.backup.json"
   ```

3. Add this entry. If the file already has `mcpServers`, add only the inner part and keep everything else:

   ```json
   {
     "mcpServers": {
       "playwright": {
         "command": "npx",
         "args": ["-y", "@playwright/mcp@latest"]
       }
     }
   }
   ```

4. Quit Claude Desktop completely, from its icon next to the clock too, and open it again.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes, if you add its MCP server yourself. See [Chat](#chat) |
| Cowork | Loads when the session runs on your computer |

## Troubleshooting

- **The server does not start**: Run `node --version`; you need 20 or later. Then check `/mcp`.
- **The browser is missing**: Run `npx playwright install`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Microsoft suggests its Playwright CLI with skills for coding agents, because it uses fewer tokens.
- Use a test account. Claude acts with whatever the browser is signed in to.

## References

- [Official repository](https://github.com/microsoft/playwright-mcp)
- [Playwright CLI](https://github.com/microsoft/playwright-cli)
