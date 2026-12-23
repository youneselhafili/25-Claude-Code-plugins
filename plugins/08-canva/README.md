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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

Canva's repository states that the plugin works in Claude Desktop. In chat you can also connect Canva on its own: open **Settings > Connectors**, find **Canva** and select **Connect**.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: skills load; the remote server works once you connect it under Connectors |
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
