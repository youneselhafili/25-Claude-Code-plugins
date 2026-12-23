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

Install it in the terminal as shown above, at user scope, and the **Code** tab's local sessions use it too. You can also click **+ > Add plugins** (or **Plugins > Browse plugins**) in the Code tab.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local and SSH sessions. Not in WSL sessions |
| Claude Desktop, chat | Yes: skills load |
| Cowork | Loads |

## Troubleshooting

- **The new skill does not start**: Its description should say what it does and when to use it. Ask Skill Creator to improve it.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Test runs use your plan like any other work. You can ask it to skip them.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)
- [Skills documentation](https://code.claude.com/docs/en/skills)
