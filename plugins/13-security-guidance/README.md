# 13. Security Guidance

[← Code Simplifier](../12-code-simplifier/README.md) · [All plugins](../../README.md#plugin-directory) · [Context7 →](../14-context7/README.md)

| | |
|---|---|
| **Category** | Code and quality |
| **Author** | Anthropic (David Dworken) |
| **Licence** | Apache 2.0 |
| **Repository** | <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance> |
| **Plugin ID** | `security-guidance@claude-plugins-official` |
| **Version checked** | 2.0.27, 23 December 2026 |
| **Tokens added to every session** | ~0 |

## Original description

*From the original collection by Othman, 22 December 2026, unchanged.*

Warns Claude about security holes in the code it writes, such as injection, XSS and API keys left in the code. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance).

```text
/plugin install security-guidance@claude-plugins-official
```

- **Try:** nothing to do, it runs by itself. You only need Python 3.8 or newer.
- **Watch out:** its AI reviews count toward your usage limit. To turn them off and keep the simple warnings, set `ENABLE_CODE_SECURITY_REVIEW=0`.

---

*Everything below was added from official sources on 23 December 2026.*

## How it works

The plugin checks Claude's code in three layers:

1. **Pattern warnings** on each edit, for about 37 dangerous patterns such as `yaml.load`, raw `innerHTML` and secrets in code. No model is used.
2. **Diff review** when Claude finishes a turn. A model reads the changes and sends serious findings back to Claude.
3. **Commit review** on `git commit`. An agent reads related files to find problems that cross files.

On commit it also searches the added lines for live keys from about 20 providers. That search runs on your machine.

## Features

- Covers injection, XSS, SSRF, secrets, access control, unsafe deserialization and path traversal
- Each layer can be turned off alone
- Your own rules in `claude-security-guidance.md`

## Use cases

- Web applications and APIs
- Teams that want a first check before human review

## Requirements and dependencies

- Claude Code 2.1.144 or later
- Python 3.8 or later on `PATH` (`python3`, `python` or `py -3`)
- A Claude sign-in or API key for the model reviews
- About 450 MB of disk for the Agent SDK it installs with `pip`

What it contains: 4 hooks (SessionStart, UserPromptSubmit, PostToolUse, Stop).

## Installation (Claude Code)

In a Claude Code session:

```text
/plugin install security-guidance@claude-plugins-official
```

Or in a terminal. The command is the same in Windows PowerShell, macOS and Linux:

```powershell
claude plugin install security-guidance@claude-plugins-official
```

Then run `/reload-plugins` in any open session. To update or remove it:

```powershell
claude plugin update security-guidance@claude-plugins-official
claude plugin uninstall security-guidance@claude-plugins-official
```

Scopes, updates and marketplaces are explained in the [Claude Code guide](../../docs/claude-code-guide.md).

## Configuration

| Variable | Effect |
|---|---|
| `ENABLE_CODE_SECURITY_REVIEW=0` | Turns off all model reviews; keeps the pattern warnings |
| `ENABLE_STOP_REVIEW=0` | Turns off only the review at the end of a turn |
| `ENABLE_COMMIT_REVIEW=0` | Turns off the commit review and the key search |
| `ENABLE_PATTERN_RULES=0` | Turns off the pattern warnings |
| `MAX_COMMIT_REVIEWS_PER_HOUR=20` | Limit per session (20 is the default) |
| `SECURITY_REVIEW_MODEL`, `SG_AGENTIC_MODEL` | Choose a cheaper model |
| `SECURITY_GUIDANCE_DISABLE=1` | Turns off the whole plugin |

To keep only the simple warnings, in `~/.claude/settings.json`:

```json
{
  "env": {
    "ENABLE_CODE_SECURITY_REVIEW": "0"
  }
}
```

Project rules go in `.claude/claude-security-guidance.md`:

```markdown
# Project security rules

- Every query on `customers` must filter by the current tenant.
- Never log request bodies on `/payments`.
```

## Usage examples

It runs by itself. To see it work, ask Claude for something it warns about in a test project:

```text
Write a Python script that loads settings with yaml.load.
```

## Claude Desktop

**Works in: Code tab only.** All install steps below are for Windows.

| Needs | |
|---|---|
| **MCP server** | None |
| **Dependencies** | Claude Code 2.1.144 or later; Python 3.8 or later; about 450 MB of disk |
| **Account or API key** | Your Claude sign-in |

### Code tab

Check `python --version` first.

1. Open **Code** and start a local session in your project folder.
2. Click **+** next to the prompt box, then **Add plugins** (or **Plugins > Browse plugins**).
3. Find `security-guidance`, install it for your user, and start a new session.

Or run this in PowerShell, if you have the terminal version:

```powershell
claude plugin install security-guidance@claude-plugins-official
```

### Chat

**Not supported.** The plugin contains only hooks. Chat ignores hooks, so nothing loads.

See the [Claude Desktop guide](../../docs/claude-desktop-guide.md) for how chat and the Code tab differ, and for [how this was tested](../../docs/claude-desktop-guide.md#how-this-was-tested).

## Compatibility

| Where | Works? |
|---|---|
| Claude Code CLI | Yes. Install command tested on 23 December 2026 |
| Claude Desktop, Code tab | Yes, in local sessions on Windows. Not in WSL sessions |
| Claude Desktop, chat | No. See [Chat](#chat) |
| Cowork | Loads |

## Troubleshooting

- **It never finds anything**: Read `~/.claude/security/log.txt`. `no API credentials` means the model reviews are being skipped.
- **Model reviews stop after disabling telemetry**: With a Claude sign-in, `DISABLE_TELEMETRY`, `DO_NOT_TRACK` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` also stop them.
- **One finding is wrong**: Add a comment on that line explaining why it is safe.

For general problems, see [Troubleshooting](../../docs/troubleshooting.md).

## Limitations

- Model reviews send changed code to your model provider and count toward your usage.
- It can miss problems. Its authors say it does not replace human review or security testing.

## References

- [Official repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance)
- [Claude Code guide](https://code.claude.com/docs/en/security-guidance)
