# Claude Desktop guide

[← README](../README.md)

- [Plugins, MCP servers and extensions](#plugins-mcp-servers-and-extensions)
- [Plugins in the Code tab](#plugins-in-the-code-tab)
- [Plugins in chat and Cowork](#plugins-in-chat-and-cowork)
- [Connectors (remote MCP servers)](#connectors-remote-mcp-servers)
- [Local MCP servers and the configuration file](#local-mcp-servers-and-the-configuration-file)
- [Desktop extensions](#desktop-extensions)
- [Compatibility of the 25 plugins](#compatibility-of-the-25-plugins)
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

A connector links Claude to a web service. Look in the directory first (**Settings > Connectors**). For another service:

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

Context7, Canva and GitHub have official instructions for Claude Desktop. We did not test the other addresses as custom connectors.

## Local MCP servers and the configuration file

A local server is a program on your computer. Open **Settings > Developer > Edit Config**, or the file itself:

| System | File |
|---|---|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

On Windows, this opens it:

```powershell
notepad "$env:APPDATA\Claude\claude_desktop_config.json"
```

Example with the servers behind [Playwright](../plugins/15-playwright/README.md) and [Chrome DevTools](../plugins/16-chrome-devtools/README.md). Both need Node.js:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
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

The chat column comes from Anthropic's published table of supported parts, applied to what each plugin contains. We tested installation in the terminal only.

| Plugin | Terminal | Code tab | Chat | Contains |
|---|---|---|---|---|
| [Ponytail](../plugins/01-ponytail/README.md) | Yes | Yes | Partly | 7 skills; 3 hooks (SessionStart, SubagentStart, UserPromptSubmit); a band and local board drawn by a hooks module |
| [Unslop](../plugins/02-unslop/README.md) | Yes | Yes | Yes | 1 skill |
| [Elephant Goldfish](../plugins/03-elephant-goldfish/README.md) | Yes | Yes | Partly | 9 skills; 10 agents |
| [Agent Reach](../plugins/04-agent-reach/README.md) | Yes, own installer | Expected, not tested | No (paid cloud service only) | a command-line program (`agent-reach`); 1 skill |
| [Claude Code Setup](../plugins/05-claude-code-setup/README.md) | Yes | Yes | Yes | 1 skill (`claude-automation-recommender`) |
| [Frontend Design](../plugins/06-frontend-design/README.md) | Yes | Yes | Yes | 1 skill |
| [Figma](../plugins/07-figma/README.md) | Yes | Yes | Yes | 17 skills; 1 remote MCP server (`https://mcp.figma.com/mcp`) |
| [Canva](../plugins/08-canva/README.md) | Yes | Yes | Yes | 6 skills; 1 remote MCP server (`https://mcp.canva.com/mcp`) |
| [Superpowers](../plugins/09-superpowers/README.md) | Yes | Yes | Partly | 15 skills; 1 hook (SessionStart) |
| [Feature Dev](../plugins/10-feature-dev/README.md) | Yes | Yes | Partly | 1 command; 3 agents (`code-explorer`, `code-architect`, `code-reviewer`) |
| [Code Review](../plugins/11-code-review/README.md) | Yes | Yes | Yes | 1 command |
| [Code Simplifier](../plugins/12-code-simplifier/README.md) | Yes | Yes | No | 1 agent |
| [Security Guidance](../plugins/13-security-guidance/README.md) | Yes | Yes | No | 4 hooks (SessionStart, UserPromptSubmit, PostToolUse, Stop) |
| [Context7](../plugins/14-context7/README.md) | Yes | Yes | Yes | 1 remote MCP server (`https://mcp.context7.com/mcp`) |
| [Playwright](../plugins/15-playwright/README.md) | Yes | Yes | No | 1 local MCP server (`npx @playwright/mcp@latest`) |
| [Chrome DevTools](../plugins/16-chrome-devtools/README.md) | Yes | Yes | Partly | 7 skills; 1 local MCP server (`npx chrome-devtools-mcp@1.11.0`) |
| [Firecrawl](../plugins/17-firecrawl/README.md) | Yes | Yes | Yes | 3 skills; 1 remote MCP server (`https://mcp.firecrawl.dev/v2/mcp-search`) |
| [GitHub](../plugins/18-github/README.md) | Yes | Yes | Yes | 1 remote MCP server (`https://api.githubcopilot.com/mcp/`) |
| [Notion](../plugins/19-notion/README.md) | Yes | Yes | Yes | Commands and skills for Notion; 1 remote MCP server (`https://mcp.notion.com/mcp`) |
| [Supabase](../plugins/20-supabase/README.md) | Yes | Yes | Yes | 2 skills (`supabase`, `supabase-postgres-best-practices`); 1 remote MCP server (`https://mcp.supabase.com/mcp`) |
| [Commit Commands](../plugins/21-commit-commands/README.md) | Yes | Yes | Yes | 3 commands |
| [Hookify](../plugins/22-hookify/README.md) | Yes | Yes | Partly | 4 commands; 1 skill; 1 agent; 4 hooks (PreToolUse, PostToolUse, Stop, UserPromptSubmit) |
| [CLAUDE.md Management](../plugins/23-claude-md-management/README.md) | Yes | Yes | Yes | 1 skill (`claude-md-improver`); 1 command (`revise-claude-md`) |
| [Ralph Loop](../plugins/24-ralph-loop/README.md) | Yes | Yes | Partly | 3 commands; 1 hook (Stop) |
| [Skill Creator](../plugins/25-skill-creator/README.md) | Yes | Yes | Yes | 1 skill, with scripts and reviewer instructions |

"Yes" for chat means the plugin's parts load. Skills that work on project files, such as Claude Code Setup, are only useful where Claude can read your project.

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
