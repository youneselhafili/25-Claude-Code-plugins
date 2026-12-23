# 14. Context7

[← Security Guidance](../13-security-guidance/README.md) · [All plugins](../../README.md#plugin-directory) · [Playwright →](../15-playwright/README.md)

| | |
|---|---|
| **Category** | Web, browser and documentation |
| **Author** | Upstash |
| **Licence** | MIT |
| **Repository** | <https://github.com/upstash/context7> |
| **Plugin ID** | `context7@claude-plugins-official` |
| **Version checked** | commit c9308d8, 23 December 2026 |
| **Tokens added to every session** | ~0, plus tool definitions |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Gives Claude the current documentation for the libraries you use, so it doesn’t write outdated code. [Made by Upstash](https://github.com/upstash/context7).

```text
/plugin install context7@claude-plugins-official
```

- **Try:** “Use context7 to check the latest Next.js docs for caching.”

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Context7 fetches current documentation and code examples from the source repositories of libraries. The plugin connects to the hosted server, so you do not need Node.js. The version in the official marketplace contains only the server; Upstash's own repository also offers skills.

## Features

- `resolve-library-id` finds a library and its versions
- `query-docs` returns the documentation relevant to your question

## Use cases

- Libraries that changed recently
- Code for one specific version

## Requirements and dependencies

- None to start. An account gives you your own limits

What it contains: 1 remote MCP server (`https://mcp.context7.com/mcp`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install context7@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install context7@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update context7@claude-plugins-official
claude plugin uninstall context7@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

Run `/mcp` and select **context7** if it asks you to sign in.

To use an API key instead, connect the server yourself and disable the plugin:

```powershell
claude mcp add --transport http context7 https://mcp.context7.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

## Usage examples

```text
Use context7 to check the latest Next.js docs for caching.
How do I set up authentication in Next.js 15? use context7
```

For one version, name it in the library ID, such as `/vercel/next.js/v15.1.8`.

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | Remote: `https://mcp.context7.com/mcp` |
| **Dependencies** | None |
| **Account or API key** | Free Context7 account |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `context7`, install it for your user, and start a new session.
4. Sign in to the service when Claude asks.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install context7@claude-plugins-official
```

### Chat

1. In Claude Desktop, open **Customize > Connectors** (or **Plugins**, if the sidebar shows that).
2. Search for **Context7** and select **Connect to Claude** or **Add**.
3. Sign in on the page that opens in your browser and approve the access.
4. In a chat, ask for something that needs Context7.

If you prefer an API key, run the server on your computer instead. This needs Node.js. Follow the [steps for the configuration file](../../docs/claude-desktop-guide.md#local-mcp-servers-and-the-configuration-file) with this entry:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp", "--api-key", "YOUR_API_KEY"]
    }
  }
}
```

The file keeps the key as plain text. Never share it.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads; connect the server on the plugin's page |

## Troubleshooting

- **Rate limit reached**: Sign in or use an API key. Free accounts that reach the limit still get 20 calls a day until the month resets.
- **Wrong library**: Give the full ID, such as `/vercel/next.js`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Free plan on 23 December 2026: 1,000 calls a month, public repositories only.
- The plugin's README says it reads `CONTEXT7_API_KEY` automatically. The configuration file we installed has no such setting, and its manifest says to authenticate when prompted. Do not rely on the variable alone.

## References

- [Official repository](https://github.com/upstash/context7)
- [Plans](https://context7.com/plans)
- [Setup for all clients](https://context7.com/docs/resources/all-clients)
