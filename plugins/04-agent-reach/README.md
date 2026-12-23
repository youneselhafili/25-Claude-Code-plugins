# 4. Agent Reach

[← Elephant Goldfish](../03-elephant-goldfish/README.md) · [All plugins](../../README.md#plugin-directory) · [Claude Code Setup →](../05-claude-code-setup/README.md)

| | |
|---|---|
| **Category** | Recommended five |
| **Author** | Neo Reid |
| **Licence** | MIT |
| **Repository** | <https://github.com/Panniantong/Agent-Reach> |
| **Plugin ID** | None: uses its own installer |
| **Version checked** | installer URL checked, not installed, 23 December 2026 |
| **Tokens added to every session** | not measured |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Lets Claude read YouTube, GitHub, websites, Reddit and more without paying for APIs. It only reads: it never posts, likes or comments. [Made by Neo Reid](https://github.com/Panniantong/Agent-Reach), MIT licence.

This one installs differently. Send this message to Claude Code:

```text
Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

- **Try:** “Get the transcript of this YouTube video and summarize it.”
- **No account needed:** YouTube, GitHub, websites, and public job posts on LinkedIn.
- **Login needed:** Reddit, X and Instagram. X and Instagram are still experimental and can stop working at any time.
- **Watch out:** platforms may restrict accounts used for automation, so the author recommends a secondary account. Don’t install `agent-reach` from PyPI, which is a different project.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

Agent Reach is a read-only command-line tool with a skill that teaches Claude to use it. It reads video transcripts, discussion threads, repositories, web pages and podcasts and returns clean text. Everything it installs (tools, logins, settings) lives in `~/.agent-reach/`.

It is not installed from a plugin marketplace. You send Claude the install message, and Claude follows the author's guide: it installs `uv` if needed, installs the program from the GitHub release, then runs `agent-reach setup`.

## Features

- On by default: GitHub, YouTube, web pages, V2EX, Bilibili
- Optional: Reddit, LinkedIn, Xiaohongshu, Xueqiu, BOSS Zhipin, Xiaoyuzhou
- Experimental: X (Twitter), Facebook, Instagram
- `agent-reach doctor` and `agent-reach check` report which channels work

## Use cases

- Summarizing a YouTube video from its transcript
- Collecting opinions from public discussions
- Reading public LinkedIn job posts

## Requirements and dependencies

- An agent that is allowed to run terminal commands
- Python 3.10 or later, managed by `uv`
- A Groq or OpenAI key, only for speech-to-text

What it contains: a command-line program (`agent-reach`); 1 skill.

## Installation (Claude Code)

Send this message to Claude Code:

```text
Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

To install it yourself, the author's guide uses these commands.

**Windows PowerShell**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup
```

**macOS / Linux**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup
```

If `agent-reach` is not found afterwards, run `uv tool update-shell` and open a new terminal.

## Configuration

```powershell
agent-reach add reddit
agent-reach login reddit
agent-reach configure groq-key
agent-reach remove v2ex
```

You sign in yourself in the window it opens. The agent never asks for your password.

## Usage examples

```text
Get the transcript of this YouTube video and summarize it.
Add Reddit to Agent Reach.
How is Agent Reach doing?
```

```powershell
agent-reach doctor --text
agent-reach check youtube --text
agent-reach update
```

## Claude Desktop

In the **Code** tab, send the same install message as in Claude Code. The program needs a session that can run commands on your computer.

For chat, the author offers the paid hosted service through a custom connector with the URL `https://agent-reach.ai/mcp/`. That is not the free tool described here.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for the difference between the Code tab, chat and Cowork.

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes, documented by the author |
| Claude Desktop, Code tab | Expected to work in a local session, because it only needs terminal commands. Not tested |
| Claude Desktop, chat | Not the free tool. The author's paid cloud service connects as a custom connector |
| Cowork | The author lists Cowork under the cloud service only |

## Troubleshooting

- **`NEED_LOGIN`**: Run `agent-reach login <channel>` and sign in yourself.
- **`RATE_LIMITED`**: Wait for the time it gives. Do not switch accounts to continue.
- **`UPSTREAM_BROKEN`**: The platform or its tool failed. Try later, then run `agent-reach update`.
- **Other codes**: See the author's troubleshooting guide in the references.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- The PyPI package named `agent-reach` is a different project. Do not install it.
- Platforms may restrict accounts used for automation.
- The author also sells a hosted version, Agent Reach Cloud. It is separate from this free tool.

## References

- [Official repository](https://github.com/Panniantong/Agent-Reach)
- [Install guide](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md)
- [English README](https://github.com/Panniantong/Agent-Reach/blob/main/docs/README_en.md)
- [Troubleshooting](https://github.com/Panniantong/Agent-Reach/blob/main/docs/troubleshooting.md)
