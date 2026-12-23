# Troubleshooting

[← README](../README.md)

Start with these. They solve most problems:

```powershell
claude update
claude doctor
claude plugin list
```

Then open `/plugin` in a session and read the **Errors** tab.

## Installing

| Message | Cause and fix |
|---|---|
| `The term '/plugin' is not recognized` (PowerShell) or `no such file or directory: /plugin` | You are in the terminal. Run `claude` first, or use `claude plugin install ...` |
| `'claude' is not recognized` or `command not found` | Open a new terminal. If it continues, `claude` is not on your `PATH`: see [installation help](https://code.claude.com/docs/en/troubleshoot-install) |
| `Marketplace "claude-plugins-official" not found` | `/plugin marketplace add anthropics/claude-plugins-official` |
| `Marketplace "<name>" not found` | Add the author's marketplace first. See the plugin's page |
| `Plugin "<name>" not found in marketplace` | `/plugin marketplace update <marketplace>`, then check the spelling |
| `Command 'git' not found` | Install Git, then open a new terminal |
| `unknown option '--headless'` when adding an MCP server in PowerShell | Put quotes around the separator: `'--'`. See [MCP servers](claude-code-guide.md#mcp-servers) |

## Installed but not working

1. Run `/reload-plugins`. If it says that the change affects the cache, use `/reload-plugins --force` or start a new session.
2. Check that the plugin is enabled with `claude plugin list`.
3. Type `/` and look for `/plugin-name:command`. Some plugins have no command: Security Guidance runs by itself, and Code Simplifier is an agent you ask for.

| Problem | Fix |
|---|---|
| Tools from a service are missing | Run `/mcp`, choose the server and sign in |
| `node: command not found` in a hook | Install Node.js and restart the terminal |
| Hookify rules never trigger on Windows | Check `python3 --version`. See [Hookify](../plugins/22-hookify/README.md#troubleshooting) |
| Ralph Loop fails with `wsl` or `/bin/bash` errors | See [Ralph Loop on Windows](../plugins/24-ralph-loop/README.md#configuration) |
| `is on in project settings but isn't installed here` | `claude plugin install <plugin>@<marketplace> --scope project` |
| Still listed after uninstalling at project scope on Windows | Run the same command again from the same folder |
| Usage goes up too fast | `claude plugin details <name>`, then disable large plugins. Check Security Guidance reviews and Ralph Loop limits |

## Claude Desktop

See [Problems](claude-desktop-guide.md#problems) in the Claude Desktop guide.

## Still blocked?

- [Official plugin troubleshooting](https://code.claude.com/docs/en/plugins/troubleshooting)
- The plugin's own repository, linked on its page. Give your Claude Code version, your system and the exact message, but never a token.
