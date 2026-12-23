# 2. Unslop

[← Ponytail](../01-ponytail/README.md) · [All plugins](../../README.md#plugin-directory) · [Elephant Goldfish →](../03-elephant-goldfish/README.md)

| | |
|---|---|
| **Category** | Recommended five |
| **Author** | Damir Sokolovsky |
| **Licence** | CC BY 4.0 |
| **Repository** | <https://github.com/heydamir/unslop> |
| **Plugin ID** | `unslop@heydamir` |
| **Version checked** | commit 7b01aa9, 23 December 2026 |
| **Tokens added to every session** | ~171 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Finds what makes your interface look AI-made (purple gradients, glows, emojis everywhere) and fixes it the way a designer would. [Made by Damir Sokolovsky](https://github.com/heydamir/unslop), CC BY 4.0 licence.

```text
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
```

- **Try:**  `/unslop this dashboard`. It proposes a direction before it changes anything.
- **Watch out:** if you want generated images, it may use a paid service. It asks before every paid generation.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Unslop audits a screen for signs of generated design, sets a direction based on your product, then fixes the screen in ordered passes: spacing, color, icons, copy, type, layout, details, visuals and motion. It works on Next.js, React, Vue, Svelte, Tailwind or plain HTML and CSS, and can start from a live URL.

It proposes a direction before it edits anything. If the screen is already good, it says so and suggests small refinements.

## Features

- Audit that lists every problem and where it lives
- A design direction taken from your product
- Nine ordered fix passes
- Optional generated hero visual through a connected image service, with approval before each paid generation
- Optional square story video, under 10 seconds, of the redesign

## Use cases

- Cleaning up an existing dashboard, app or landing page
- Reviewing a live page when you only have its link

## Requirements and dependencies

- None for the core skill
- Playwright and its Chromium browser to snapshot a live site or make a story video
- ffmpeg on `PATH` for story videos

What it contains: 1 skill.

## Installation (Claude Code)

In a Claude Code session, send these one at a time:

```text
/plugin marketplace add heydamir/unslop
```

```text
/plugin install unslop@heydamir
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update unslop@heydamir
claude plugin uninstall unslop@heydamir
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration is needed. For live-site snapshots and story videos, run this in your project:

```powershell
npm install -D playwright
npx playwright install chromium
```

The same two commands work on macOS and Linux.

## Usage examples

```text
/unslop this dashboard
/unslop the hero of https://example.com
/unslop my landing page and make the story video so I can post it
```

Use `/unslop:unslop` if another skill already has that name.

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | None. Playwright is optional |
| **Account or API key** | None |

### Code tab

1. In PowerShell, run the two commands. They need the [terminal version of Claude Code](../../docs/installation.md#claude-code):

   ```powershell
   claude plugin marketplace add heydamir/unslop
   claude plugin install unslop@heydamir
   ```

2. In Claude Desktop, open **Code** and start a new local session. The app reads the same settings.

### Chat

The skill loads in chat. Attach a screenshot or paste the code of your interface. Claude cannot edit your project files from chat.

1. In Claude Desktop, open **Plugins** in the sidebar (or **Customize > Plugins**).
2. Select **Add > Add marketplace** and enter `heydamir/unslop`.
3. Select **unslop**, then **Add**.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **`/unslop` runs an old version**: Delete any copy in `~/.claude/skills/` or `.claude/skills/`; it takes priority over the plugin.
- **Story video fails**: Check that Playwright's Chromium and ffmpeg are installed.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Image generation needs a separate service (for example fal, Replicate, OpenAI images or Higgsfield), which may charge you.
- CC BY 4.0 requires credit to Damir Sokolovsky and a link to the repository if you reuse the skill.

## References

- [Official repository](https://github.com/heydamir/unslop)
- [Example screens](https://github.com/heydamir/unslop/tree/main/examples)
