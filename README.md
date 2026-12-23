# 25 Claude Code Plugins

A guide to 25 plugins for [Claude Code](https://code.claude.com/docs/en/overview): what each one does, how to install and configure it, and what to know first. It covers the terminal and Claude Desktop, with Windows commands first.

The selection and original descriptions are by **Othman** (22 December 2026). Each plugin was then checked against its official source on 23 December 2026.

## Contents

- [Objectives](#objectives)
- [Quick start](#quick-start)
- [Where to start](#where-to-start)
- [Plugin directory](#plugin-directory)
- [Features of this collection](#features-of-this-collection)
- [Requirements](#requirements)
- [Installation](#installation)
- [Claude Code](#claude-code)
- [Claude Desktop](#claude-desktop)
- [Configuration](#configuration)
- [Usage examples](#usage-examples)
- [What is free and what has a limit](#what-is-free-and-what-has-a-limit)
- [Stay safe](#stay-safe)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [All documentation](#all-documentation)
- [Credits](#credits)
- [License](#license)

## Objectives

- Help you choose the few plugins that fit your work.
- Give commands that were tested, not only copied.
- State limits, costs and risks next to each plugin.
- Keep everything in this repository, with links to official sources.

## Quick start

1. Install Claude Code. In Windows PowerShell:

   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```

   On macOS or Linux:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. Open a terminal in your project and type `claude`.
3. Install a first plugin:

   ```text
   /plugin install claude-code-setup@claude-plugins-official
   ```

4. Ask: `recommend automations for this project`.

## Where to start

Do not install all 25 at once. Many plugins add tokens to every session, and some do the same job. Start with [Claude Code Setup](plugins/05-claude-code-setup/README.md), then add what fits:

| Your work | Plugins |
|---|---|
| You build websites or apps | [Frontend Design](plugins/06-frontend-design/README.md), [Context7](plugins/14-context7/README.md), [Playwright](plugins/15-playwright/README.md) |
| You work on a big project | [Superpowers](plugins/09-superpowers/README.md), [Security Guidance](plugins/13-security-guidance/README.md), [CLAUDE.md Management](plugins/23-claude-md-management/README.md) |
| You want to use fewer tokens | [Ponytail](plugins/01-ponytail/README.md) |
| You do research or content | [Agent Reach](plugins/04-agent-reach/README.md), [Firecrawl](plugins/17-firecrawl/README.md), [Canva](plugins/08-canva/README.md) |

Some plugins overlap:

- **Superpowers or Feature Dev**: both guide a feature from plan to review. Pick one.
- **Frontend Design or Unslop**: the first starts a new page, the second repairs an existing one.
- **Playwright or Chrome DevTools**: the first tests, the second finds the cause of a problem.
- **Code Review**: try the built-in `/code-review` first.

## Plugin directory

"Tokens per session" is the estimate from `claude plugin details` for skills and agents. It leaves out tool definitions from MCP servers.

### Recommended five

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 1 | [Ponytail](plugins/01-ponytail/README.md) | Makes Claude write only the code you need and reuse what your project already has. | Dietrich Gebert | ~556 |
| 2 | [Unslop](plugins/02-unslop/README.md) | Finds what makes your interface look AI-made (purple gradients, glows, emojis everywhere) and fixes it the way a designer would. | Damir Sokolovsky | ~171 |
| 3 | [Elephant Goldfish](plugins/03-elephant-goldfish/README.md) | Writes the plan with you, then gives it to fresh agents that never saw the conversation, so they catch problems before any code is written. | Google LLC | ~798 |
| 4 | [Agent Reach](plugins/04-agent-reach/README.md) | Lets Claude read YouTube, GitHub, websites, Reddit and more without paying for APIs. It only reads: it never posts, likes or comments. | Neo Reid | not measured |
| 5 | [Claude Code Setup](plugins/05-claude-code-setup/README.md) | Scans your project and recommends the best hooks, skills, subagents and MCP servers for it, 1 or 2 of each. | Anthropic | ~101 |

### Design

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 6 | [Frontend Design](plugins/06-frontend-design/README.md) | Helps Claude build interfaces with a clear style of their own instead of the usual AI look. | Anthropic | ~59 |
| 7 | [Figma](plugins/07-figma/README.md) | Claude reads your Figma designs and turns them into code. It can also write to Figma files. | Figma | ~1,883 |
| 8 | [Canva](plugins/08-canva/README.md) | Claude creates and edits Canva designs, and resizes them for each social network. | Canva | ~596 |

### Code and quality

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 9 | [Superpowers](plugins/09-superpowers/README.md) | Teaches Claude to work with a method: ask questions, make a plan, write tests, then review its own work. | Jesse Vincent | ~706 |
| 10 | [Feature Dev](plugins/10-feature-dev/README.md) | Builds a new feature in 7 steps, from understanding your code to the final review. | Anthropic | ~194 |
| 11 | [Code Review](plugins/11-code-review/README.md) | Four agents review your pull request at the same time and keep only the problems they are confident about. | Anthropic | ~13 |
| 12 | [Code Simplifier](plugins/12-code-simplifier/README.md) | An agent that makes recently written code easier to read without changing what it does. | Anthropic | ~47 |
| 13 | [Security Guidance](plugins/13-security-guidance/README.md) | Warns Claude about security holes in the code it writes, such as injection, XSS and API keys left in the code. | Anthropic | ~0 |

### Web, browser and documentation

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 14 | [Context7](plugins/14-context7/README.md) | Gives Claude the current documentation for the libraries you use, so it doesn’t write outdated code. | Upstash | ~0 |
| 15 | [Playwright](plugins/15-playwright/README.md) | Lets Claude open a browser, click, fill in forms, take screenshots and test your site. | Microsoft | ~0 |
| 16 | [Chrome DevTools](plugins/16-chrome-devtools/README.md) | Lets Claude see what DevTools shows: errors, network requests and why a page is slow. | Chrome DevTools team | ~524 |
| 17 | [Firecrawl](plugins/17-firecrawl/README.md) | Searches the web and turns pages into clean text that Claude can read. | Firecrawl | ~180 |

### Your services

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 18 | [GitHub](plugins/18-github/README.md) | Claude manages your issues, pull requests and repositories. | GitHub | ~0 |
| 19 | [Notion](plugins/19-notion/README.md) | Claude searches your Notion, reads pages, and creates new pages and tasks. | Notion Labs | ~156 |
| 20 | [Supabase](plugins/20-supabase/README.md) | Claude manages your database: tables, SQL and Edge Functions. | Supabase | ~421 |

### Improve Claude Code itself

| # | Plugin | What it does | Author | Tokens per session |
|---|---|---|---|---|
| 21 | [Commit Commands](plugins/21-commit-commands/README.md) | Commits, pushes and opens a pull request with one command, and writes the message for you. | Anthropic | ~71 |
| 22 | [Hookify](plugins/22-hookify/README.md) | Tell it what Claude shouldn’t do, and it creates the rule for you without code. | Anthropic | ~218 |
| 23 | [CLAUDE.md Management](plugins/23-claude-md-management/README.md) | Reviews your `CLAUDE.md` file, which holds your project’s instructions, and adds what was learned in the session. | Anthropic | ~116 |
| 24 | [Ralph Loop](plugins/24-ralph-loop/README.md) | Makes Claude repeat the same task until it is finished. It works best when tests can show that the work is done. | Anthropic | ~42 |
| 25 | [Skill Creator](plugins/25-skill-creator/README.md) | Helps you create, test and improve your own skill. A skill is a way of working that Claude can reuse. | Anthropic | ~87 |

## Features of this collection

- One page per plugin: original description, features, requirements, installation, configuration, examples, compatibility, troubleshooting and limits.
- Original text and later research are kept apart.
- All 25 were installed successfully on Windows 11, in a separate test configuration: 24 as plugins, with Claude Code 2.1.357 and with the engine inside Claude Desktop, and Agent Reach with its own installer.
- A Claude Desktop check for every plugin, with Windows steps.

## Requirements

- Claude Code, with a paid Claude plan or an API key.
- Windows 10 (1809) or later, macOS 13 or later, or a recent Linux distribution.
- [Git for Windows](https://git-scm.com/downloads/win) is recommended on Windows; Ralph Loop needs it.

Some plugins need more:

| Need | Plugins |
|---|---|
| Node.js | [Ponytail](plugins/01-ponytail/README.md), [Playwright](plugins/15-playwright/README.md), [Chrome DevTools](plugins/16-chrome-devtools/README.md) |
| Python | [Security Guidance](plugins/13-security-guidance/README.md), [Hookify](plugins/22-hookify/README.md), [Skill Creator](plugins/25-skill-creator/README.md) |
| GitHub CLI (`gh`) | [Code Review](plugins/11-code-review/README.md), [Commit Commands](plugins/21-commit-commands/README.md) for pull requests |
| An account | [Figma](plugins/07-figma/README.md), [Canva](plugins/08-canva/README.md), [Firecrawl](plugins/17-firecrawl/README.md), [GitHub](plugins/18-github/README.md), [Notion](plugins/19-notion/README.md), [Supabase](plugins/20-supabase/README.md) |

## Installation

Type these in a Claude Code session. Where there are two commands, send the first one on its own, then the second.

| # | Plugin | Command |
|---|---|---|
| 1 | [Ponytail](plugins/01-ponytail/README.md) | `/plugin marketplace add DietrichGebert/ponytail`<br>`/plugin install ponytail@ponytail` |
| 2 | [Unslop](plugins/02-unslop/README.md) | `/plugin marketplace add heydamir/unslop`<br>`/plugin install unslop@heydamir` |
| 3 | [Elephant Goldfish](plugins/03-elephant-goldfish/README.md) | `/plugin marketplace add google/elephant-goldfish-model`<br>`/plugin install egm@egm` |
| 4 | [Agent Reach](plugins/04-agent-reach/README.md) | Different method: see its page |
| 5 | [Claude Code Setup](plugins/05-claude-code-setup/README.md) | `/plugin install claude-code-setup@claude-plugins-official` |
| 6 | [Frontend Design](plugins/06-frontend-design/README.md) | `/plugin install frontend-design@claude-plugins-official` |
| 7 | [Figma](plugins/07-figma/README.md) | `/plugin install figma@claude-plugins-official` |
| 8 | [Canva](plugins/08-canva/README.md) | `/plugin install canva@claude-plugins-official` |
| 9 | [Superpowers](plugins/09-superpowers/README.md) | `/plugin install superpowers@claude-plugins-official` |
| 10 | [Feature Dev](plugins/10-feature-dev/README.md) | `/plugin install feature-dev@claude-plugins-official` |
| 11 | [Code Review](plugins/11-code-review/README.md) | `/plugin install code-review@claude-plugins-official` |
| 12 | [Code Simplifier](plugins/12-code-simplifier/README.md) | `/plugin install code-simplifier@claude-plugins-official` |
| 13 | [Security Guidance](plugins/13-security-guidance/README.md) | `/plugin install security-guidance@claude-plugins-official` |
| 14 | [Context7](plugins/14-context7/README.md) | `/plugin install context7@claude-plugins-official` |
| 15 | [Playwright](plugins/15-playwright/README.md) | `/plugin install playwright@claude-plugins-official` |
| 16 | [Chrome DevTools](plugins/16-chrome-devtools/README.md) | `/plugin install chrome-devtools-mcp@claude-plugins-official` |
| 17 | [Firecrawl](plugins/17-firecrawl/README.md) | `/plugin install firecrawl@claude-plugins-official` |
| 18 | [GitHub](plugins/18-github/README.md) | `/plugin install github@claude-plugins-official` |
| 19 | [Notion](plugins/19-notion/README.md) | `/plugin install notion@claude-plugins-official` |
| 20 | [Supabase](plugins/20-supabase/README.md) | `/plugin install supabase@claude-plugins-official` |
| 21 | [Commit Commands](plugins/21-commit-commands/README.md) | `/plugin install commit-commands@claude-plugins-official` |
| 22 | [Hookify](plugins/22-hookify/README.md) | `/plugin install hookify@claude-plugins-official` |
| 23 | [CLAUDE.md Management](plugins/23-claude-md-management/README.md) | `/plugin install claude-md-management@claude-plugins-official` |
| 24 | [Ralph Loop](plugins/24-ralph-loop/README.md) | `/plugin install ralph-loop@claude-plugins-official` |
| 25 | [Skill Creator](plugins/25-skill-creator/README.md) | `/plugin install skill-creator@claude-plugins-official` |

If Claude Code asks for a reload, type `/reload-plugins`. Details for each system are in the [installation guide](docs/installation.md).

## Claude Code

```powershell
claude plugin list
claude plugin disable figma@claude-plugins-official
claude plugin enable figma@claude-plugins-official
claude plugin update figma@claude-plugins-official
claude plugin uninstall figma@claude-plugins-official
```

Inside a session, `/plugin` opens a panel that does the same. The [Claude Code guide](docs/claude-code-guide.md) covers marketplaces, scopes, teams and updates.

## Claude Desktop

All 25 plugins are compatible with the **Code** tab, which is Claude Code inside the app. It needs a paid plan. Normal **chat** loads only part of a plugin, so some do not work there:

| Works in | Plugins |
|---|---|
| Chat and Code tab (9) | [Unslop](plugins/02-unslop/README.md), [Frontend Design](plugins/06-frontend-design/README.md), [Figma](plugins/07-figma/README.md), [Canva](plugins/08-canva/README.md), [Context7](plugins/14-context7/README.md), [Firecrawl](plugins/17-firecrawl/README.md), [Notion](plugins/19-notion/README.md), [Supabase](plugins/20-supabase/README.md), [Skill Creator](plugins/25-skill-creator/README.md) |
| Code tab, and chat if you add the MCP server yourself (3) | [Playwright](plugins/15-playwright/README.md), [Chrome DevTools](plugins/16-chrome-devtools/README.md), [GitHub](plugins/18-github/README.md) |
| Code tab, and partly in chat (2) | [Ponytail](plugins/01-ponytail/README.md), [Superpowers](plugins/09-superpowers/README.md) |
| Code tab only (11) | [Elephant Goldfish](plugins/03-elephant-goldfish/README.md), [Agent Reach](plugins/04-agent-reach/README.md), [Claude Code Setup](plugins/05-claude-code-setup/README.md), [Feature Dev](plugins/10-feature-dev/README.md), [Code Review](plugins/11-code-review/README.md), [Code Simplifier](plugins/12-code-simplifier/README.md), [Security Guidance](plugins/13-security-guidance/README.md), [Commit Commands](plugins/21-commit-commands/README.md), [Hookify](plugins/22-hookify/README.md), [CLAUDE.md Management](plugins/23-claude-md-management/README.md), [Ralph Loop](plugins/24-ralph-loop/README.md) |

Each plugin's page has the Windows steps. The [full compatibility table](docs/claude-desktop-guide.md#compatibility-of-the-25-plugins) lists MCP servers, dependencies, accounts and test results.

## Configuration

Most plugins need none. Services such as Figma or Notion need you to sign in through `/mcp`. The [configuration guide](docs/configuration.md) covers settings files, team setup and every environment variable used in this collection.

## Usage examples

```text
/ponytail-review
/unslop this dashboard
/feature-dev:feature-dev Add login with Google
Use context7 to check the latest Next.js docs for caching.
Open localhost:3000 and test the signup form.
/commit-commands:commit
/hookify:hookify Warn me when I use rm -rf commands
```

## What is free and what has a limit

All 25 are free to install. These services limit their free plans (checked 23 December 2026):

| Service | Free plan |
|---|---|
| [Context7](https://context7.com/plans) | 1,000 calls a month, public repositories |
| [Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/) | 20 reads a month |
| [Firecrawl](https://www.firecrawl.dev/pricing) | 1,000 credits a month |
| [Supabase](https://supabase.com/pricing) | 2 active projects, 500 MB database |
| [Canva](https://www.canva.com/help/mcp-agent-setup/) | No Brand Templates or video |

## Stay safe

A plugin can run code on your computer with your permissions, even one from the official marketplace. [Anthropic recommends](https://code.claude.com/docs/en/plugins/security) reviewing each plugin before you install it.

- Install only from the sources named here. Copies with the same name exist.
- Read "Will install" in `/plugin` before you agree.
- Never paste a password or API key into the chat.
- Plugins 18 to 20 can change things in your accounts. Read each action before approving it.

## Troubleshooting

| Problem | Try |
|---|---|
| `/plugin` is not recognized | Type it inside a Claude Code session, not in the terminal |
| Plugin not found in marketplace | `/plugin marketplace update claude-plugins-official` |
| Installed but not visible | `/reload-plugins`, then the **Errors** tab in `/plugin` |
| A command from this guide fails | `claude update`, then try again |

More in [Troubleshooting](docs/troubleshooting.md).

## FAQ

**Do I need all of them?** No. Two or three that fit your work are better.

**Do plugins cost money?** No, but Claude usage and some services do.

**Do they work in Claude Desktop?** In the Code tab, yes. In chat, [only some](#claude-desktop).

More in the [FAQ](docs/faq.md).

## All documentation

| Document | Content |
|---|---|
| [Installation](docs/installation.md) | Claude Code and Claude Desktop on each system |
| [Claude Code guide](docs/claude-code-guide.md) | Marketplaces, scopes, updates, removal |
| [Claude Desktop guide](docs/claude-desktop-guide.md) | Code tab, chat, MCP servers, extensions, compatibility |
| [Configuration](docs/configuration.md) | Settings files, teams, environment variables |
| [Troubleshooting](docs/troubleshooting.md) | Common errors and fixes |
| [FAQ](docs/faq.md) | Short answers |
| [Original collection](docs/original-collection.md) | The source text, unchanged |
| [Migration audit](docs/migration-audit.md) | What was moved, checked and corrected |
| [Contributing](CONTRIBUTING.md) | How to propose a change |
| [Changelog](CHANGELOG.md) | History |

## Credits

- **Othman** chose the plugins and wrote the original collection.
- Each plugin belongs to its author, named on its page.
- This is an independent guide. Anthropic and the plugin authors do not endorse it.

## License

The documentation added in this repository is under the [MIT License](LICENSE). It does not cover:

- the original collection by Othman: [docs/original-collection.md](docs/original-collection.md) and each page's "Original description". The source stated no licence;
- the plugins, which keep their own licences;
- names and trademarks, which belong to their owners.
