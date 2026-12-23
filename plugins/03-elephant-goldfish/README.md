# 3. Elephant Goldfish

[← Unslop](../02-unslop/README.md) · [All plugins](../../README.md#plugin-directory) · [Agent Reach →](../04-agent-reach/README.md)

| | |
|---|---|
| **Category** | Recommended five |
| **Author** | Google LLC |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/google/elephant-goldfish-model> |
| **Plugin ID** | `egm@egm` |
| **Version checked** | 0.2.0, 23 December 2026 |
| **Tokens added to every session** | ~798 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Writes the plan with you, then gives it to fresh agents that never saw the conversation, so they catch problems before any code is written. [Open source from Google](https://github.com/google/elephant-goldfish-model), Apache 2.0 licence.

```text
/plugin marketplace add google/elephant-goldfish-model
/plugin install egm@egm
```

- **Try:**  `/egm:egm`, then describe what you want to build.
- **Good to know:**  [Google says](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html) thousands of its employees use it every day. It is not an officially supported Google product.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The **elephant** holds your project context and drafts the specification with you. **Goldfish** reviewers then read the draft and its source material without the earlier conversation, so they expose assumptions you no longer notice. **You** settle the trade-offs and approve the design.

Each review stage writes a report file and waits for you. By default, designs are single Markdown files under `docs/designs/`.

## Features

- `egm` selects or resumes the right workflow
- `egm-brainstorm` tests an idea and writes `concepts_brief.md`
- `egm-draft` turns a brief into `design_draft.md`, section by section
- `egm-review` reviews a design with fresh agents in stages
- `egm-review-loop` runs a set of reviewers you choose, also for other documents
- `egm-resolve` works through the findings
- `egm-drift-report` compares documents with the current code
- `egm-bootstrap` documents an existing codebase
- `egm-lite` handles small changes

## Use cases

- Features with real design decisions
- Checking an old design document against today's code
- Getting a review that is not biased by your conversation

## Requirements and dependencies

- Claude Code 2.1.271 or later, so reviewers are isolated from your `CLAUDE.md`
- A session that can create subagents. If it cannot, the review stops

What it contains: 9 skills; 10 agents.

## Installation (Claude Code)

In a Claude Code session, send these one at a time:

```text
/plugin marketplace add google/elephant-goldfish-model
```

```text
/plugin install egm@egm
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update egm@egm
claude plugin uninstall egm@egm
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

To save briefs, drafts and reports in a fixed folder, add this line to your `CLAUDE.md`:

```text
EGM artifact directory: docs/egm
```

Reviewers read their instructions from the plugin cache, so Claude Code may ask for permission. To allow only this plugin's folders, add these rules in `/permissions` on Windows (replace `<you>`):

```text
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/agents/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/docs/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/resources/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/skills/**)
```

## Usage examples

```text
/egm:egm Add webhook delivery to this project.
/egm:egm-brainstorm Add webhook delivery to this project.
/egm:egm-draft
/egm:egm-review design_draft.md
/egm:egm-drift-report docs/designs/
```

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Claude Code 2.1.271 or later |
| **Account or API key** | None |

### Code tab

1. In PowerShell, run the two commands. They need the [terminal version of Claude Code](../../docs/installation.md#claude-code):

   ```powershell
   claude plugin marketplace add google/elephant-goldfish-model
   claude plugin install egm@egm
   ```

2. In Claude Desktop, open **Code** and start a new local session. The app reads the same settings.

### Chat

**Not supported.** The skills load, but the method needs fresh agents as reviewers, and chat ignores a plugin's agents. The plugin stops when it cannot create them.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **`Default agents/ folder is ignored because the manifest sets "agents"`**: Expected. We saw this note in our install test too; the plugin's agents still load.
- **Reads are denied on Windows**: Use `//c/Users/...` with a lower-case drive letter and no colon. The form `//C:/Users/...` does not match.
- **Claude does not start the skills by itself**: Expected. Most EGM skills only run when you type their command.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- A review does not replace code review or tests.
- Reviewers cannot open URLs. Save a page as a file and pass its path.
- It is not an officially supported Google product.

## References

- [Official repository](https://github.com/google/elephant-goldfish-model)
- [Website](https://egm.dev)
- [Claude Code integration](https://github.com/google/elephant-goldfish-model/blob/main/docs/claude.md)
- [Getting started](https://github.com/google/elephant-goldfish-model/blob/main/docs/getting_started.md)
- [Google's announcement](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html)
