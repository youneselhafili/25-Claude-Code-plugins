# 25. Skill Creator

[← Ralph Loop](../24-ralph-loop/README.md) · [All plugins](../../README.md#plugin-directory)

| | |
|---|---|
| **Category** | Improve Claude Code itself |
| **Author** | Anthropic |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator> |
| **Plugin ID** | `skill-creator@claude-plugins-official` |
| **Version checked** | commit c9308d8, 23 December 2026 |
| **Tokens added to every session** | ~87 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Helps you create, test and improve your own skill. A skill is a way of working that Claude can reuse. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator).

```text
/plugin install skill-creator@claude-plugins-official
```

- **Try:** “Create a skill that writes my weekly report in this format.”

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The skill interviews you about the task, writes a draft `SKILL.md`, then can test it: it runs example prompts with the skill, shows you the results, and improves the draft from your comments. It can also tune the description, which decides when Claude loads the skill.

## Features

- Creates a new skill or improves one you have
- Runs tests and compares results
- Shows results in a review page
- Improves the description so the skill starts at the right time

## Use cases

- Turning a process you repeat into a skill
- Fixing a skill that does not start

## Requirements and dependencies

- Python, for the test and packaging scripts

What it contains: 1 skill, with scripts and reviewer instructions.

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install skill-creator@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install skill-creator@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update skill-creator@claude-plugins-official
claude plugin uninstall skill-creator@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

No configuration. Personal skills are stored in `~/.claude/skills/`, project skills in `.claude/skills/`.

## Usage examples

```text
Create a skill that writes my weekly report in this format.
Turn what we just did into a skill.
Test my release-notes skill and improve its description.
```

## Claude Desktop

**Works in: Chat and Code tab.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | None. Python for its test scripts |
| **Account or API key** | None |

### Code tab

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `skill-creator`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install skill-creator@claude-plugins-official
```

### Chat

The skill loads in chat and helps you write a skill. Automatic tests with subagents need Claude Code.

1. In Claude Desktop, open **Plugins** in the sidebar (or **Customize > Plugins**).
2. Search for **Skill Creator** and select **Add**. You can also start from its [marketplace page](https://claude.com/marketplace/plugins/skill-creator).

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | Yes. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **The new skill does not start**: Its description should say what it does and when to use it. Ask Skill Creator to improve it.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Test runs use your plan like any other work. You can ask it to skip them.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)
- [Skills documentation](https://code.claude.com/docs/en/skills)
