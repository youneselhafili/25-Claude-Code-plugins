# 19. Notion

[← GitHub](../18-github/README.md) · [All plugins](../../README.md#plugin-directory) · [Supabase →](../20-supabase/README.md)

| | |
|---|---|
| **Category** | Your services |
| **Author** | Notion Labs |
| **Licence** | MIT |
| **Repository** | <https://github.com/makenotion/claude-code-notion-plugin> |
| **Plugin ID** | `notion@claude-plugins-official` |
| **Version checked** | 0.1.0, 23 December 2026 |
| **Tokens added to every session** | ~156 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Claude searches your Notion, reads pages, and creates new pages and tasks. [Made by Notion](https://github.com/makenotion/claude-code-notion-plugin).

```text
/plugin install notion@claude-plugins-official
```

- **Try:** “Find my project notes in Notion and turn them into tasks.”
- **You need:** a Notion account. You sign in through your browser.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin connects Claude to Notion's hosted MCP server and adds commands for frequent actions. Its four skills cover knowledge capture, meeting preparation, research documentation and turning a specification into tasks.

## Features

- Search, read, create and update pages
- Query databases and add rows
- Commands to set up a task board, plan a task and build it

## Use cases

- Turning notes into tasks
- Saving what you learned in a session
- Building from a specification page

## Requirements and dependencies

- A Notion account
- Browser sign-in through `/mcp`

What it contains: Commands and skills for Notion; 1 remote MCP server (`https://mcp.notion.com/mcp`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install notion@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install notion@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update notion@claude-plugins-official
claude plugin uninstall notion@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

After installing, run `/mcp`, select **notion** and sign in in your browser. No token is needed.

## Usage examples

```text
Find my project notes in Notion and turn them into tasks.
/Notion:search launch plan
/Notion:create-task Review the pricing page
/Notion:tasks:plan <page URL>
```

The author's documentation writes the prefix with a capital N. Type `/notion` and pick from the list if yours differs.

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | Remote: `https://mcp.notion.com/mcp` |
| **Dependencies** | None |
| **Account or API key** | Notion account |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `notion`, install it for your user, and start a new session.
4. Sign in to the service when Claude asks.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install notion@claude-plugins-official
```

### Chat

1. In Claude Desktop, open **Customize > Connectors** (or **Plugins**, if the sidebar shows that).
2. Search for **Notion** and select **Connect to Claude** or **Add**.
3. Sign in on the page that opens in your browser and approve the access.
4. In a chat, ask for something that needs Notion.

The connector gives Claude the tools. To add the plugin's skills too, open **Plugins**, search for **Notion** and select **Add** ([marketplace page](https://claude.com/marketplace/plugins/notion)).

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads; connect the server on the plugin's page |

## Troubleshooting

- **The tools do not appear**: Restart Claude Code, then check `/mcp`.
- **A page is not found**: Sign in to the workspace that holds it, with an account that can open it.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Claude can edit your workspace. Read each action before approving it.
- The author's README gives another install command, `notion-workspace-plugin@notion-plugin-marketplace`. The command on this page is the one we tested.

## References

- [Official repository](https://github.com/makenotion/claude-code-notion-plugin)
- [Notion MCP](https://developers.notion.com/docs/mcp)
