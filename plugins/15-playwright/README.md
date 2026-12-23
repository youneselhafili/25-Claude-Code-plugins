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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

Microsoft lists Claude Desktop as a supported client. For chat, add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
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
| Claude Desktop, chat | No: the plugin's local server is ignored |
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
