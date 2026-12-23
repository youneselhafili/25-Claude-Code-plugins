# 20. Supabase

[← Notion](../19-notion/README.md) · [All plugins](../../README.md#plugin-directory) · [Commit Commands →](../21-commit-commands/README.md)

| | |
|---|---|
| **Category** | Your services |
| **Author** | Supabase |
| **Licence** | MIT |
| **Repository** | <https://github.com/supabase-community/supabase-plugin> |
| **Plugin ID** | `supabase@claude-plugins-official` |
| **Version checked** | 0.1.16, 23 December 2026 |
| **Tokens added to every session** | ~421 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Claude manages your database: tables, SQL and Edge Functions. [Made by Supabase](https://github.com/supabase-community/supabase-plugin).

```text
/plugin install supabase@claude-plugins-official
```

- **Try:** “Check my tables and suggest missing indexes.”
- **Watch out:** use a test project, not real customer data. [Supabase recommends](https://supabase.com/docs/guides/getting-started/mcp) read-only mode and approving each action yourself.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin connects Claude to your Supabase projects and adds two skills, one for Supabase in general and one for Postgres performance and schema design.

## Features

- Tables, SQL and migrations
- Edge Functions, logs and debugging
- Documentation search
- Postgres performance advice

## Use cases

- Reviewing a schema and missing indexes
- Writing a migration in a development project

## Requirements and dependencies

- A Supabase account
- Browser sign-in through `/mcp`

What it contains: 2 skills (`supabase`, `supabase-postgres-best-practices`); 1 remote MCP server (`https://mcp.supabase.com/mcp`).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install supabase@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install supabase@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update supabase@claude-plugins-official
claude plugin uninstall supabase@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

The plugin connects without restrictions beyond your account's own access. For a safer connection, disable the plugin and add a read-only server limited to a single project:

```powershell
claude mcp add --transport http supabase "https://mcp.supabase.com/mcp?project_ref=YOUR_PROJECT_REF&read_only=true"
```

| URL parameter | Effect |
|---|---|
| `read_only=true` | Runs SQL as a read-only user |
| `project_ref=<id>` | One project only; turns off account tools |
| `features=database,docs` | Only these tool groups |

## Usage examples

```text
Check my tables and suggest missing indexes.
Write a migration that adds a status column to orders. Show it before running it.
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

- **Changes are refused**: Expected with `read_only=true`.
- **Account tools are missing**: Expected with `project_ref`.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Text stored in your database can contain instructions aimed at the model (prompt injection). Use a development project and review each query.
- Supabase's current guidance: connect to production only when the task needs it, with project scoping, read-only mode and few feature groups.
- Free plan on 23 December 2026: 2 active projects, 500 MB database each. Projects pause after one week without activity.

## References

- [Official repository](https://github.com/supabase-community/supabase-plugin)
- [Supabase MCP guide](https://supabase.com/docs/guides/ai-tools/mcp)
- [Pricing](https://supabase.com/pricing)
