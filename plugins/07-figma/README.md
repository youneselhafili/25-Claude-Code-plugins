# 7. Figma

[← Frontend Design](../06-frontend-design/README.md) · [All plugins](../../README.md#plugin-directory) · [Canva →](../08-canva/README.md)

| | |
|---|---|
| **Category** | Design |
| **Author** | Figma |
| **Licence** | No licence file in the repository; Figma Developer Terms apply |
| **Repository** | <https://github.com/figma/mcp-server-guide> |
| **Plugin ID** | `figma@claude-plugins-official` |
| **Version checked** | 2.2.211, 23 December 2026 |
| **Tokens added to every session** | ~1,883 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Claude reads your Figma designs and turns them into code. It can also write to Figma files. [Made by Figma](https://github.com/figma/mcp-server-guide).

```text
/plugin install figma@claude-plugins-official
```

- **Try:** copy a link to a Figma frame and say “Implement this design”.
- **Watch out:** a free account gets [only 20 reads a month](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/).

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin connects Claude to Figma's hosted MCP server and adds skills for common work: design to code, Code Connect, creating files, diagrams, libraries, motion and slides. When you paste a frame link, Claude does not browse to it; it takes the node ID from the link and asks the server for that node.

## Features

- `get_design_context` returns a structured React + Tailwind version that Claude adapts to your stack
- `get_variable_defs` returns colors, spacing and typography variables
- Creates and edits native Figma content (beta)
- Code Connect links Figma components to your code

## Use cases

- Implementing a design from a frame link
- Reading design tokens into code
- Generating a diagram or a design file from code

## Requirements and dependencies

- A Figma account with access to the file
- Sign-in through `/mcp`

What it contains: 17 skills; 1 remote MCP server (`https://mcp.figma.com/mcp`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install figma@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install figma@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update figma@claude-plugins-official
claude plugin uninstall figma@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

After installing, run `/mcp`, select **figma** and sign in.

To connect only the server, without the skills:

```powershell
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

## Usage examples

```text
Implement this design: <link to a Figma frame>
Get the variable names and values used in this frame.
Use our components in src/components/ui for this layout.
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

- **Permission error**: Ask Claude to run Figma's `whoami` tool. It shows which account and seat you are using.
- **Slow or incomplete results**: Select a smaller part, such as one card or header.
- **Limit reached**: Limits depend on plan and seat. See the table below.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Read limits on 23 December 2026: Starter plan and View/Collab seats, 20 a month. Dev seats, 200 a day (600 on Enterprise). Full seats, 5,000 to 10,000 a day by plan. Tools that write to Figma are exempt.
- Figma's repository README still says 6 calls a month. Its live limits page says 20, which matches the original collection.
- Image generation uses Figma AI credits.
- Figma says writing to the canvas is free during the beta and will become a paid feature.
- This plugin has the highest per-session token cost in the collection. Disable it when you are not using Figma.

## References

- [Official repository](https://github.com/figma/mcp-server-guide)
- [Rate limits and access](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Tools and prompts](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)
