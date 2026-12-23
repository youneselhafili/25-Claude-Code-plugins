# Claude Desktop guide

[← README](../README.md)

- [Plugins, MCP servers and extensions](#plugins-mcp-servers-and-extensions)
- [Plugins in the Code tab](#plugins-in-the-code-tab)
- [Plugins in chat and Cowork](#plugins-in-chat-and-cowork)
- [Connectors (remote MCP servers)](#connectors-remote-mcp-servers)
- [Local MCP servers and the configuration file](#local-mcp-servers-and-the-configuration-file)
- [Desktop extensions](#desktop-extensions)
- [Compatibility of the 25 plugins](#compatibility-of-the-25-plugins)
- [Plugins that need Claude Code](#plugins-that-need-claude-code)
- [How this was tested](#how-this-was-tested)
- [Problems](#problems)

To install the app, see [Installation](installation.md#claude-desktop).

## Plugins, MCP servers and extensions

| | Claude Code plugin | MCP server | Desktop extension |
|---|---|---|---|
| What it is | A package of skills, commands, agents, hooks and MCP servers | A program or web service that gives Claude tools | A local MCP server packed in one `.mcpb` file |
| Where it works | Terminal and Code tab fully; chat and Cowork in part | Terminal, Code tab and chat | Claude Desktop |
| How you add it | `/plugin install`, or **+ > Add plugins** | `claude mcp add`, a connector, or `claude_desktop_config.json` | Open the `.mcpb` file |
| Can contain instructions or hooks | Yes | No hooks | No hooks |

None of the 25 plugins here is a desktop extension.

## Plugins in the Code tab

The Code tab is Claude Code with a graphical interface.

1. Open the **Code** tab and choose a local folder.
2. Click **+** next to the prompt box, then **Add plugins**. If you see **Plugins** instead, choose it, then **Browse plugins**.
3. Choose the plugin and its scope.

To turn off or remove a plugin, use **Plugins > Manage plugins**.

The terminal and the Code tab's local sessions on the same computer read the same settings. A plugin installed at user scope in one is available in the other. Plugins are not available in WSL sessions, and cloud sessions do not use plugins installed on your computer.

## Plugins in chat and Cowork

These use the plugins saved in your claude.ai account:

1. Open **Plugins** in the sidebar, or **Customize > Plugins**.
2. Choose a plugin, or use **Add > Add marketplace** and enter a repository such as `DietrichGebert/ponytail`.

They do not load every part of a plugin:

| Part | Chat | Cowork |
|---|---|---|
| Skills | Yes | Yes |
| Commands | As skills | Yes |
| Agents, hooks | No* | Yes |
| Remote MCP server | After you connect it | After you connect it |
| Local MCP server | No | If the session runs on your computer |

\* Except in conversations with Anthropic's newer experience that joins chat and Cowork.

A plugin added to your account also appears in Claude Code. The reverse is not true.

## Connectors (remote MCP servers)

A connector links Claude to a web service. Look in the directory first: **Customize > Connectors** (or **Plugins**, if the sidebar shows that). Canva, Context7, Figma, Firecrawl, Notion and Supabase are listed there, with the same addresses as their plugins. For another service:

1. Open **Connectors**, then **Add > Add custom connector**.
2. Enter the server's address.
3. Click **Connect** and sign in.

The Free plan allows one custom connector. On Team and Enterprise plans, an owner adds it.

Addresses used by plugins in this collection:

| Service | Address |
|---|---|
| Canva | `https://mcp.canva.com/mcp` |
| Context7 | `https://mcp.context7.com/mcp` |
| Figma | `https://mcp.figma.com/mcp` |
| Firecrawl | `https://mcp.firecrawl.dev/v2/mcp-search` |
| GitHub | `https://api.githubcopilot.com/mcp/` |
| Notion | `https://mcp.notion.com/mcp` |
| Supabase | `https://mcp.supabase.com/mcp` |

GitHub is not in the directory as an MCP server. For chat, use its [Windows program](../plugins/18-github/README.md#chat).

## Local MCP servers and the configuration file

A local server is a program on your computer. Open **Settings > Developer > Edit Config**, or the file itself:

| System | File |
|---|---|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

On Windows, this saves a copy and then opens it:

```powershell
Copy-Item "$env:APPDATA\Claude\claude_desktop_config.json" "$env:APPDATA\Claude\claude_desktop_config.backup.json"
notepad "$env:APPDATA\Claude\claude_desktop_config.json"
```

Example with the servers behind [Playwright](../plugins/15-playwright/README.md) and [Chrome DevTools](../plugins/16-chrome-devtools/README.md). Both need Node.js:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

If the file already has settings, add only the new entries inside `mcpServers`. Then quit the app completely and open it again. To remove a server, delete its entry and restart.

These servers also load in the Code tab, but not in the terminal version of Claude Code. On macOS and WSL, `claude mcp add-from-claude-desktop` copies them there.

## Desktop extensions

An extension avoids editing JSON:

1. Browse the extensions in the app's settings, or download a `.mcpb` file from a source you trust.
2. Double-click the file, or drag it onto the **Extensions** page. Another way is **Extensions > Advanced settings > Install Extension…**.
3. Read the permissions and fill in the settings.

Turn extensions off or remove them on the same page. Menu names differ between versions, and an organization can block extensions.

## Compatibility of the 25 plugins

Checked on 23 December 2026. **All 25 are compatible with the Code tab**, in local sessions on Windows. The "Chat" column is about normal conversations. Select a plugin for its exact Windows steps.

| # | Plugin | Chat | MCP server | Dependencies | Account or API key | Install test |
|---|---|---|---|---|---|---|
| 1 | [Ponytail](../plugins/01-ponytail/README.md) | Partly | None | Node.js for the hooks | None | Installed |
| 2 | [Unslop](../plugins/02-unslop/README.md) | Yes | None | None. Playwright is optional | None | Installed |
| 3 | [Elephant Goldfish](../plugins/03-elephant-goldfish/README.md) | No | None | Claude Code 2.1.271 or later | None | Installed |
| 4 | [Agent Reach](../plugins/04-agent-reach/README.md) | No | None | `uv`, installed by Claude if missing | None for the default channels; a login for Reddit, X or Instagram | Installed |
| 5 | [Claude Code Setup](../plugins/05-claude-code-setup/README.md) | No | None | None | None | Installed |
| 6 | [Frontend Design](../plugins/06-frontend-design/README.md) | Yes | None | None | None | Installed |
| 7 | [Figma](../plugins/07-figma/README.md) | Yes | Remote: `https://mcp.figma.com/mcp` | None | Figma account | Installed; sign-in server responds |
| 8 | [Canva](../plugins/08-canva/README.md) | Yes | Remote: `https://mcp.canva.com/mcp` | None | Canva account | Installed; sign-in server responds |
| 9 | [Superpowers](../plugins/09-superpowers/README.md) | Partly | None | Git; Git for Windows recommended | None | Installed |
| 10 | [Feature Dev](../plugins/10-feature-dev/README.md) | No | None | Git recommended | None | Installed |
| 11 | [Code Review](../plugins/11-code-review/README.md) | No | None | Git, and GitHub CLI (`gh`) signed in | GitHub account | Installed |
| 12 | [Code Simplifier](../plugins/12-code-simplifier/README.md) | No | None | None | None | Installed |
| 13 | [Security Guidance](../plugins/13-security-guidance/README.md) | No | None | Claude Code 2.1.144 or later; Python 3.8 or later; about 450 MB of disk | Your Claude sign-in | Installed |
| 14 | [Context7](../plugins/14-context7/README.md) | Yes | Remote: `https://mcp.context7.com/mcp` | None | Free Context7 account | Installed; server responds; local version starts |
| 15 | [Playwright](../plugins/15-playwright/README.md) | Yes, as an MCP server | Local: `npx @playwright/mcp@latest` | Node.js; Google Chrome | None | Installed; local server opened a page |
| 16 | [Chrome DevTools](../plugins/16-chrome-devtools/README.md) | Yes, as an MCP server | Local: `npx chrome-devtools-mcp` | Node.js; Google Chrome | None | Installed; local server opened a page |
| 17 | [Firecrawl](../plugins/17-firecrawl/README.md) | Yes | Remote: `https://mcp.firecrawl.dev/v2/mcp-search` | None | Firecrawl account | Installed; sign-in server responds |
| 18 | [GitHub](../plugins/18-github/README.md) | Yes, as an MCP server | Remote: `https://api.githubcopilot.com/mcp/` (Code tab). Local: `github-mcp-server` (chat) | None for the Code tab; the `github-mcp-server` program for chat | Code tab: token in `GITHUB_PERSONAL_ACCESS_TOKEN`. Chat: GitHub sign-in | Installed; Windows program starts |
| 19 | [Notion](../plugins/19-notion/README.md) | Yes | Remote: `https://mcp.notion.com/mcp` | None | Notion account | Installed; sign-in server responds |
| 20 | [Supabase](../plugins/20-supabase/README.md) | Yes | Remote: `https://mcp.supabase.com/mcp` | None | Supabase account | Installed; sign-in server responds |
| 21 | [Commit Commands](../plugins/21-commit-commands/README.md) | No | None | Git; GitHub CLI (`gh`) for pull requests | GitHub account for pull requests | Installed |
| 22 | [Hookify](../plugins/22-hookify/README.md) | No | None | Python, available as `python3` | None | Installed |
| 23 | [CLAUDE.md Management](../plugins/23-claude-md-management/README.md) | No | None | None | None | Installed |
| 24 | [Ralph Loop](../plugins/24-ralph-loop/README.md) | No | None | Git for Windows | None | Installed |
| 25 | [Skill Creator](../plugins/25-skill-creator/README.md) | Yes | None | None. Python for its test scripts | None | Installed |

In short:

| Works in | Plugins |
|---|---|
| Chat and Code tab (9) | [Unslop](../plugins/02-unslop/README.md), [Frontend Design](../plugins/06-frontend-design/README.md), [Figma](../plugins/07-figma/README.md), [Canva](../plugins/08-canva/README.md), [Context7](../plugins/14-context7/README.md), [Firecrawl](../plugins/17-firecrawl/README.md), [Notion](../plugins/19-notion/README.md), [Supabase](../plugins/20-supabase/README.md), [Skill Creator](../plugins/25-skill-creator/README.md) |
| Code tab, and chat if you add the MCP server yourself (3) | [Playwright](../plugins/15-playwright/README.md), [Chrome DevTools](../plugins/16-chrome-devtools/README.md), [GitHub](../plugins/18-github/README.md) |
| Code tab, and partly in chat (2) | [Ponytail](../plugins/01-ponytail/README.md), [Superpowers](../plugins/09-superpowers/README.md) |
| Code tab only (11) | [Elephant Goldfish](../plugins/03-elephant-goldfish/README.md), [Agent Reach](../plugins/04-agent-reach/README.md), [Claude Code Setup](../plugins/05-claude-code-setup/README.md), [Feature Dev](../plugins/10-feature-dev/README.md), [Code Review](../plugins/11-code-review/README.md), [Code Simplifier](../plugins/12-code-simplifier/README.md), [Security Guidance](../plugins/13-security-guidance/README.md), [Commit Commands](../plugins/21-commit-commands/README.md), [Hookify](../plugins/22-hookify/README.md), [CLAUDE.md Management](../plugins/23-claude-md-management/README.md), [Ralph Loop](../plugins/24-ralph-loop/README.md) |

"Yes" means that the main job of the plugin is possible in chat. For plugins without an MCP server, only the skills load, so Claude cannot change files in your project from chat.

In conversations with Anthropic's newer experience, which joins chat and Cowork, agents and hooks also load. We did not test it.

## Plugins that need Claude Code

These 11 do not work in normal chat. Use them in the terminal or in the **Code** tab:

| Plugin | Why |
|---|---|
| [Elephant Goldfish](../plugins/03-elephant-goldfish/README.md) | The skills load, but the method needs fresh agents as reviewers, and chat ignores a plugin's agents. The plugin stops when it cannot create them. |
| [Agent Reach](../plugins/04-agent-reach/README.md) | It is a program on your computer, and chat cannot run it. |
| [Claude Code Setup](../plugins/05-claude-code-setup/README.md) | It reads the files of your project, which chat cannot open. |
| [Feature Dev](../plugins/10-feature-dev/README.md) | Its command loads, but it explores and edits your project with three agents, which chat ignores. |
| [Code Review](../plugins/11-code-review/README.md) | The review runs `gh` commands on your computer, which chat cannot do. |
| [Code Simplifier](../plugins/12-code-simplifier/README.md) | The plugin is a single agent. Chat ignores agents, so nothing loads. |
| [Security Guidance](../plugins/13-security-guidance/README.md) | The plugin contains only hooks. Chat ignores hooks, so nothing loads. |
| [Commit Commands](../plugins/21-commit-commands/README.md) | It runs Git in your project folder, which chat cannot do. |
| [Hookify](../plugins/22-hookify/README.md) | The rules work through hooks, which chat ignores. |
| [CLAUDE.md Management](../plugins/23-claude-md-management/README.md) | It reads and edits the `CLAUDE.md` file in your project, which chat cannot open. |
| [Ralph Loop](../plugins/24-ralph-loop/README.md) | The loop works through a hook, which chat ignores. |

## How this was tested

On Windows 11, in separate configuration folders. The existing Claude Desktop and Claude Code settings on the test computer were not changed.

| Test | Result |
|---|---|
| Install 24 plugins with Claude Code 2.1.355, the engine that Claude Desktop uses for the Code tab | 24 of 24 installed |
| Install Agent Reach 1.6.3 and run its setup, in a separate home folder | Installed, with its five default channels |
| Start the Playwright and Chrome DevTools servers and open a page | Both worked |
| Start the Context7 (local) and GitHub (Windows program) servers from the JSON shown on their pages | Both started and listed their tools |
| Contact the seven remote servers | All responded. Context7 answered without an account; the others asked for a sign-in, as expected |

The chat column comes from [Anthropic's table of supported parts](https://claude.com/docs/plugins/platform-support), applied to the files in each plugin. **Not tested:** clicking through the steps in the Claude Desktop window, signing in to the services, and using the plugins in the Code tab, chat or Cowork. Those need a personal account or a change to the real app settings.

## Problems

| Problem | Try |
|---|---|
| A local server does not appear | Check the JSON (no comments, no comma after the last item), then quit and reopen the app |
| `npx` is not found | Install Node.js, then restart the app |
| A server fails to start | Read the logs: `%APPDATA%\Claude\logs` on Windows, `~/Library/Logs/Claude` on macOS |
| A plugin stays on an old version | In a terminal, run `claude plugin update <plugin>@<marketplace>`, then start a new session |
| No **Code** tab | Update the app and check that your plan is paid |

This command checks the JSON on Windows. It prints an error if the file is not valid:

```powershell
Get-Content "$env:APPDATA\Claude\claude_desktop_config.json" -Raw | ConvertFrom-Json
```

## Sources

- [Desktop application](https://code.claude.com/docs/en/desktop)
- [Plugins in Claude](https://claude.com/docs/plugins/overview) and [what works where](https://claude.com/docs/plugins/platform-support)
- [Custom connectors and local installs](https://claude.com/docs/connectors/custom/add-unlisted)
- [Local MCP servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop)
- [Connect to local MCP servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)
