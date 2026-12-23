# Claude Code guide

[← README](../README.md)

How to manage plugins in the terminal. The `claude plugin` commands are the same in Windows PowerShell, macOS and Linux.

- [What a plugin is](#what-a-plugin-is)
- [Marketplaces](#marketplaces)
- [Install and choose a scope](#install-and-choose-a-scope)
- [Turn on, turn off, inspect](#turn-on-turn-off-inspect)
- [Update](#update)
- [Uninstall](#uninstall)
- [MCP servers](#mcp-servers)
- [Review a plugin first](#review-a-plugin-first)

## What a plugin is

A plugin is a folder that Claude Code installs as one unit. It can contain:

- **Skills and commands**: instructions Claude loads when useful or when you type them, as `/plugin-name:skill-name`.
- **Agents**: separate workers for one kind of task.
- **Hooks**: programs that run at set moments, such as after an edit.
- **MCP servers**: connections that give Claude tools.

## Marketplaces

A marketplace is a catalog of plugins, usually a GitHub repository.

```powershell
claude plugin marketplace list
claude plugin marketplace add DietrichGebert/ponytail
claude plugin marketplace update ponytail
claude plugin marketplace remove ponytail
```

In a session, use `/plugin marketplace add ...`, or the **Marketplaces** tab in `/plugin`.

The name after `@` is the marketplace's own name, not the repository's. For example, `heydamir/unslop` is called `heydamir`.

## Install and choose a scope

```powershell
claude plugin install context7@claude-plugins-official
claude plugin install context7@claude-plugins-official --scope project
claude plugin install context7@claude-plugins-official --scope local
```

| Scope | Who gets it | File |
|---|---|---|
| `user` (default) | You, in every project | `~/.claude/settings.json` |
| `project` | Everyone who works in the repository | `.claude/settings.json`, which you commit |
| `local` | You, in this repository only | `.claude/settings.local.json` |

If they disagree, local wins over project, and project wins over user.

With project scope, the committed file turns the plugin on but does not download it. Each teammate runs the install command once. See [team setup](configuration.md#share-plugins-with-a-team).

A new plugin becomes active in a new session, or after `/reload-plugins`.

## Turn on, turn off, inspect

```powershell
claude plugin list
claude plugin details figma
claude plugin disable figma@claude-plugins-official
claude plugin enable figma@claude-plugins-official
```

`details` shows what the plugin contains and how many tokens it adds to each session. Turn off what you do not use.

In a session, `/plugin` has the **Installed** tab for these actions and the **Errors** tab for problems.

Some plugins have options:

```text
/plugin configure ponytail@ponytail
```

## Update

```powershell
claude plugin update figma@claude-plugins-official
```

- Plugins from `claude-plugins-official` update by themselves.
- Plugins from most other marketplaces, including plugins 1 to 3 here, do not. Turn on auto-update in `/plugin` > **Marketplaces**, or update by hand.
- Updating a marketplace from the terminal refreshes its list only. Installed plugins stay as they are.

## Uninstall

```powershell
claude plugin uninstall ponytail@ponytail
claude plugin uninstall context7@claude-plugins-official --scope project
```

Use the scope you installed with. This also deletes the plugin's saved data; add `--keep-data` to keep it. Restart open sessions afterwards.

## MCP servers

Some plugins include an MCP server. Run `/mcp` in a session to see its state and sign in.

You can also add a server without a plugin:

```powershell
claude mcp add --transport http figma https://mcp.figma.com/mcp
claude mcp add playwright '--' npx '@playwright/mcp@latest'
claude mcp list
claude mcp remove playwright
```

Keep the quotes around `--` in PowerShell. If Claude Code was installed with npm, PowerShell removes a plain `--` and options such as `--headless` fail with "unknown option". The quoted form also works on macOS and Linux.

## Review a plugin first

1. In `/plugin`, open the plugin and read **Will install**.
2. Open its repository. Read `hooks/hooks.json` and `.mcp.json`: they show which programs run.
3. After installing, compare with `claude plugin details <name>`.

## Sources

- [Install and manage plugins](https://code.claude.com/docs/en/plugins/install)
- [Plugin security and trust](https://code.claude.com/docs/en/plugins/security)
- [MCP in Claude Code](https://code.claude.com/docs/en/mcp)
- `claude plugin --help`, version 2.1.357
