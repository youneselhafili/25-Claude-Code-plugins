# 8. Canva

[← Figma](../07-figma/README.md) · [All plugins](../../README.md#plugin-directory) · [Superpowers →](../09-superpowers/README.md)

| | |
|---|---|
| **Category** | Design |
| **Author** | Canva |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/canva-sdks/canva-skills> |
| **Plugin ID** | `canva@claude-plugins-official` |
| **Version checked** | 1.0.0, 23 December 2026 |
| **Tokens added to every session** | ~596 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Claude creates and edits Canva designs, and resizes them for each social network. [Made by Canva](https://github.com/canva-sdks/canva-skills).

```text
/plugin install canva@claude-plugins-official
```

- **Try:** “Resize this Canva design for Instagram story and LinkedIn.”
- **You need:** a Canva account. A free one works, but [Brand Templates and video need a paid plan](https://www.canva.com/help/mcp-agent-setup/).

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin connects Claude to Canva's hosted MCP server and adds six skills. Edits run in a transaction: Claude shows the changes and saves them only after you approve.

## Features

- `resize-for-social-media`: versions for Facebook, Instagram and LinkedIn
- `edit-design`: text, formatting and media changes, after approval
- `get-design-feedback`: read-only critique
- `implement-feedback`: applies reviewers' comments
- `brand-check`: compares a design with a brand kit
- `bulk-create`: one design per row of a table

## Use cases

- Preparing one design for several networks
- Applying comments to a deck
- Checking a design against brand rules

## Requirements and dependencies

- A Canva account
- Sign-in through `/mcp`
- Canva Enterprise for `bulk-create`, according to Canva's repository

What it contains: 6 skills; 1 remote MCP server (`https://mcp.canva.com/mcp`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install canva@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install canva@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update canva@claude-plugins-official
claude plugin uninstall canva@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

After installing, run `/mcp`, select **canva** and sign in. There is nothing else to configure.

## Usage examples

```text
Resize this Canva design for Instagram story and LinkedIn.
Review this Canva design and tell me what to improve
Check this Canva design against my brand kit
Implement the feedback on my deck
```

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | Remote: `https://mcp.canva.com/mcp` |
| **Dependencies** | None |
| **Account or API key** | Canva account |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `canva`, install it for your user, and start a new session.
4. Sign in to the service when Claude asks.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install canva@claude-plugins-official
```

### Chat

1. In Claude Desktop, open **Customize > Connectors** (or **Plugins**, if the sidebar shows that).
2. Search for **Canva** and select **Connect to Claude** or **Add**.
3. Sign in on the page that opens in your browser and approve the access.
4. In a chat, ask for something that needs Canva.

The connector gives Claude the tools. To add the plugin's skills too, open **Plugins**, search for **Canva** and select **Add** ([marketplace page](https://claude.com/marketplace/plugins/canva)).

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads; connect the server on the plugin's page |

## Troubleshooting

- **Upgrade message for Brand Templates**: A free account cannot use them.
- **A change cannot be made**: Canva's API does not support every edit. The skill lists what you must do by hand.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Canva's pages disagree on which paid plans can autofill Brand Templates. Its repository says Enterprise only; check your plan before relying on it.
- Canva's help page refuses automated requests, so we confirmed its free-plan limits through search results, not the page itself.

## References

- [Official repository](https://github.com/canva-sdks/canva-skills)
- [Connect Canva to an AI assistant](https://www.canva.com/help/mcp-agent-setup/)
