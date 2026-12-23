# Configuration

[← README](../README.md)

- [Settings files](#settings-files)
- [Share plugins with a team](#share-plugins-with-a-team)
- [Environment variables](#environment-variables)
- [Variables used by these plugins](#variables-used-by-these-plugins)
- [Secrets](#secrets)

## Settings files

| File | Use |
|---|---|
| `~/.claude/settings.json` | Your settings for every project. On Windows: `%USERPROFILE%\.claude\settings.json` |
| `.claude/settings.json` | Project settings, shared through Git |
| `.claude/settings.local.json` | Your settings for one project. Do not commit it |

They are strict JSON: no comments, and no comma after the last item. If a setting has no effect, run `claude doctor`.

## Share plugins with a team

Commit this as `.claude/settings.json`. It names one extra marketplace and turns on two plugins:

```json
{
  "extraKnownMarketplaces": {
    "ponytail": {
      "source": {
        "source": "github",
        "repo": "DietrichGebert/ponytail"
      }
    }
  },
  "enabledPlugins": {
    "ponytail@ponytail": true,
    "context7@claude-plugins-official": true
  }
}
```

Each teammate runs this once in their copy of the project:

```powershell
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail --scope project
claude plugin install context7@claude-plugins-official --scope project
```

## Environment variables

The simplest place is the `env` block of a settings file, because it works on every system:

```json
{
  "env": {
    "ENABLE_CODE_SECURITY_REVIEW": "0",
    "CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS": "1"
  }
}
```

For one terminal only:

```powershell
$env:ENABLE_CODE_SECURITY_REVIEW = "0"
claude
```

```bash
ENABLE_CODE_SECURITY_REVIEW=0 claude
```

## Variables used by these plugins

| Variable | Plugin | Effect |
|---|---|---|
| `PONYTAIL_DEFAULT_MODE` | [Ponytail](../plugins/01-ponytail/README.md#configuration) | Default level |
| `SUPERPOWERS_DISABLE_TELEMETRY` | [Superpowers](../plugins/09-superpowers/README.md#configuration) | Stops the version check |
| `ENABLE_CODE_SECURITY_REVIEW` and others | [Security Guidance](../plugins/13-security-guidance/README.md#configuration) | Turns reviews on or off |
| `PLAYWRIGHT_MCP_HEADLESS` and others | [Playwright](../plugins/15-playwright/README.md#configuration) | Browser options |
| `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` | [Chrome DevTools](../plugins/16-chrome-devtools/README.md#configuration) | Stops usage statistics |
| `GITHUB_PERSONAL_ACCESS_TOKEN` | [GitHub](../plugins/18-github/README.md#configuration) | Your token. Required |

Other plugins are configured by signing in through `/mcp`, or need nothing.

## Secrets

- Keep tokens in user environment variables, never in a file that Git tracks.
- Give a token only the repositories and permissions it needs, with an expiry date.
- If a token was ever committed, revoke it. Deleting the file is not enough, because Git keeps the history.

## Sources

- [Claude Code settings](https://code.claude.com/docs/en/settings)
- [Environment variables](https://code.claude.com/docs/en/env-vars)
