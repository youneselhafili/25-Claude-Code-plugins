# Migration audit

[← README](../README.md)

This page records how the original collection was moved into this repository on 23 December 2026.

## Result

All content that the source contained was extracted and migrated. Nothing was inaccessible.

| Item | In the source | Migrated |
|---|---|---|
| Content blocks | 163, plus 6 table rows | 163, plus 6 table rows |
| Main sections | 11 | 11 |
| Plugins | 25 | 25 |
| Code blocks (install commands) | 25 | 25 |
| Tables | 1 | 1 |
| Links | 41 (36 different) | 41 (36 different) |
| Images, captions | 0 | Not applicable |
| Attachments, embeds | 0 | Not applicable |
| Subpages, databases, toggles | 0 | Not applicable |

**Method.** The source was a public Notion page titled "25 Claude Code plugins" by Othman. Its blocks were read from Notion's public page data, including nested blocks, and converted to Markdown by a script. A second script compared the text of every block with [original-collection.md](original-collection.md).

The page's only decoration was a 💡 icon, which was not kept.

## Sections

| Original section | Now in | Status |
|---|---|---|
| Title, author, date, introduction | [Original collection](original-collection.md), [README](../README.md) | Migrated |
| How to install a plugin | [README](../README.md#installation), [installation.md](installation.md) | Migrated and enriched |
| Where to start | [README](../README.md#where-to-start) | Migrated and enriched |
| The 5 from the video | Plugins 1 to 5 | Migrated and enriched |
| Design | Plugins 6 to 8 | Migrated and enriched |
| Code and quality | Plugins 9 to 13 | Migrated and enriched |
| Web, browser and documentation | Plugins 14 to 17 | Migrated and enriched |
| Your services | Plugins 18 to 20 | Migrated and enriched |
| Improve Claude Code itself | Plugins 21 to 25 | Migrated and enriched |
| What is free and what has a limit | [README](../README.md#what-is-free-and-what-has-a-limit) | Migrated and enriched |
| Stay safe and remove a plugin | [README](../README.md#stay-safe), [Claude Code guide](claude-code-guide.md#uninstall) | Migrated and enriched |
| Sources | Sources sections of the guides, and references on each plugin page | Migrated and enriched |

Every section is also kept in full in [original-collection.md](original-collection.md).

## Plugins and installation instructions

Tested on Windows 11 with Claude Code 2.1.357, in a separate configuration folder. The test covers installation, not each plugin's behavior or the services that need an account.

| # | Plugin | Install instruction | Status |
|---|---|---|---|
| 1 | [Ponytail](../plugins/01-ponytail/README.md) | `ponytail@ponytail`: installed successfully | Migrated and enriched |
| 2 | [Unslop](../plugins/02-unslop/README.md) | `unslop@heydamir`: installed successfully | Migrated and enriched |
| 3 | [Elephant Goldfish](../plugins/03-elephant-goldfish/README.md) | `egm@egm`: installed successfully | Migrated and enriched |
| 4 | [Agent Reach](../plugins/04-agent-reach/README.md) | Installed with its own installer, version 1.6.3, in a separate home folder | Migrated and enriched |
| 5 | [Claude Code Setup](../plugins/05-claude-code-setup/README.md) | `claude-code-setup@claude-plugins-official`: installed successfully | Migrated and enriched |
| 6 | [Frontend Design](../plugins/06-frontend-design/README.md) | `frontend-design@claude-plugins-official`: installed successfully | Migrated and enriched |
| 7 | [Figma](../plugins/07-figma/README.md) | `figma@claude-plugins-official`: installed successfully | Migrated and enriched |
| 8 | [Canva](../plugins/08-canva/README.md) | `canva@claude-plugins-official`: installed successfully | Migrated and enriched |
| 9 | [Superpowers](../plugins/09-superpowers/README.md) | `superpowers@claude-plugins-official`: installed successfully | Migrated and enriched |
| 10 | [Feature Dev](../plugins/10-feature-dev/README.md) | `feature-dev@claude-plugins-official`: installed successfully | Migrated and enriched |
| 11 | [Code Review](../plugins/11-code-review/README.md) | `code-review@claude-plugins-official`: installed successfully | Migrated and enriched |
| 12 | [Code Simplifier](../plugins/12-code-simplifier/README.md) | `code-simplifier@claude-plugins-official`: installed successfully | Migrated and enriched |
| 13 | [Security Guidance](../plugins/13-security-guidance/README.md) | `security-guidance@claude-plugins-official`: installed successfully | Migrated and enriched |
| 14 | [Context7](../plugins/14-context7/README.md) | `context7@claude-plugins-official`: installed successfully | Migrated and enriched |
| 15 | [Playwright](../plugins/15-playwright/README.md) | `playwright@claude-plugins-official`: installed successfully | Migrated and enriched |
| 16 | [Chrome DevTools](../plugins/16-chrome-devtools/README.md) | `chrome-devtools-mcp@claude-plugins-official`: installed successfully | Migrated and enriched |
| 17 | [Firecrawl](../plugins/17-firecrawl/README.md) | `firecrawl@claude-plugins-official`: installed successfully | Migrated and enriched |
| 18 | [GitHub](../plugins/18-github/README.md) | `github@claude-plugins-official`: installed successfully | Migrated and enriched |
| 19 | [Notion](../plugins/19-notion/README.md) | `notion@claude-plugins-official`: installed successfully | Migrated and enriched |
| 20 | [Supabase](../plugins/20-supabase/README.md) | `supabase@claude-plugins-official`: installed successfully | Migrated and enriched |
| 21 | [Commit Commands](../plugins/21-commit-commands/README.md) | `commit-commands@claude-plugins-official`: installed successfully | Migrated and enriched |
| 22 | [Hookify](../plugins/22-hookify/README.md) | `hookify@claude-plugins-official`: installed successfully | Migrated and enriched |
| 23 | [CLAUDE.md Management](../plugins/23-claude-md-management/README.md) | `claude-md-management@claude-plugins-official`: installed successfully | Migrated and enriched |
| 24 | [Ralph Loop](../plugins/24-ralph-loop/README.md) | `ralph-loop@claude-plugins-official`: installed successfully | Migrated and enriched |
| 25 | [Skill Creator](../plugins/25-skill-creator/README.md) | `skill-creator@claude-plugins-official`: installed successfully | Migrated and enriched |

General commands were tested the same way: `claude plugin list`, `details`, `disable`, `enable`, `update`, `uninstall`, `marketplace add`, `update`, `list` and `remove`, and the `claude mcp add` examples in PowerShell.

## Table

| Original table | Now in | Status |
|---|---|---|
| Free plans of five services | [README](../README.md#what-is-free-and-what-has-a-limit), and each plugin's limitations | Migrated and enriched |

## Images and attachments

Not applicable: the source had none. This repository therefore has no `assets` folders. Some plugin repositories contain screenshots; they were not copied, because the documentation does not need them.

## Links

| Link | Used in | Check on 23 December 2026 | Status |
|---|---|---|---|
| <https://github.com/DietrichGebert/ponytail> | 1. Ponytail | Works | External reference retained |
| <https://github.com/heydamir/unslop> | 2. Unslop | Works | External reference retained |
| <https://github.com/google/elephant-goldfish-model> | 3. Elephant Goldfish | Works | External reference retained |
| <https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html> | 3. Elephant Goldfish, Sources | Works | External reference retained |
| <https://github.com/Panniantong/Agent-Reach> | 4. Agent Reach | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup> | 5. Claude Code Setup | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design> | 6. Frontend Design | Works | External reference retained |
| <https://github.com/figma/mcp-server-guide> | 7. Figma | Works | External reference retained |
| <https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/> | 7. Figma, What is free and what has a limit | Works | External reference retained |
| <https://github.com/canva-sdks/canva-skills> | 8. Canva | Works | External reference retained |
| <https://www.canva.com/help/mcp-agent-setup/> | 8. Canva, What is free and what has a limit | Refuses automated checks (403); opens in a browser | External reference retained |
| <https://github.com/obra/superpowers> | 9. Superpowers | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev> | 10. Feature Dev | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review> | 11. Code Review | Works | External reference retained |
| <https://code.claude.com/docs/en/code-review> | 11. Code Review | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier> | 12. Code Simplifier | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance> | 13. Security Guidance | Works | External reference retained |
| <https://github.com/upstash/context7> | 14. Context7 | Works | External reference retained |
| <https://github.com/microsoft/playwright-mcp> | 15. Playwright | Works | External reference retained |
| <https://github.com/ChromeDevTools/chrome-devtools-mcp> | 16. Chrome DevTools | Works | External reference retained |
| <https://github.com/firecrawl/firecrawl-claude-plugin> | 17. Firecrawl | Works | External reference retained |
| <https://www.firecrawl.dev/pricing> | 17. Firecrawl, What is free and what has a limit | Works | External reference retained |
| <https://github.com/github/github-mcp-server> | 18. GitHub | Works | External reference retained |
| <https://github.com/makenotion/claude-code-notion-plugin> | 19. Notion | Works | External reference retained |
| <https://github.com/supabase-community/supabase-plugin> | 20. Supabase | Works | External reference retained |
| <https://supabase.com/docs/guides/getting-started/mcp> | 20. Supabase | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands> | 21. Commit Commands | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify> | 22. Hookify | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management> | 23. CLAUDE.md Management | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop> | 24. Ralph Loop | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator> | 25. Skill Creator | Works | External reference retained |
| <https://context7.com/plans> | What is free and what has a limit | Works | External reference retained |
| <https://supabase.com/pricing> | What is free and what has a limit | Works | External reference retained |
| <https://code.claude.com/docs/en/plugins/security> | Stay safe and remove a plugin | Works | External reference retained |
| <https://code.claude.com/docs/en/plugins/install> | Sources | Works | External reference retained |
| <https://github.com/anthropics/claude-plugins-official> | Sources | Works | External reference retained |

## Differences found during research

The original text was not changed. These points add to it or correct it:

| Topic | Original | Found |
|---|---|---|
| Marketplaces | "Plugins 1 to 4 come from their authors' own GitHub pages" | Correct. Only 1 to 3 are marketplaces; 4 has its own installer |
| Figma | 20 reads a month | Confirmed on Figma's limits page. Figma's repository README still says 6 |
| Context7 | 1,000 calls a month | Confirmed. After the limit, free users get 20 calls a day |
| Canva | Brand Templates and video need a paid plan | Agrees with search results for Canva's help pages; the page itself refused our request. Canva's sources disagree about autofill |
| Supabase | Linked guide address | Now redirects to <https://supabase.com/docs/guides/ai-tools/mcp> |
| Security Guidance | "You only need Python 3.8 or newer" | It also needs Claude Code 2.1.144 or later, and a sign-in for model reviews |
| Code Review | Keeps only confident problems | Confirmed. The plugin's README describes a score, but its command uses a validation step |
| Hookify | No Windows note | Its hooks call `python3`, which many Windows computers do not have |
| Ralph Loop | "You need Git for Windows" | Confirmed. `bash` may also start WSL by mistake; a fix is on its page |
| GitHub in Claude Desktop | Not covered | Anthropic's and GitHub's instructions disagree about the connector. GitHub's Windows program was tested and is recommended |
| Firecrawl | No version | The marketplace installs 2.0.0, older than the author's current release |

## Not verified

- Behavior of each plugin after installation.
- Signing in to Figma, Canva, Context7, Firecrawl, GitHub, Notion and Supabase.
- The Claude Desktop window, chat and Cowork. The engine of the Code tab and the MCP servers were tested: see [How this was tested](claude-desktop-guide.md#how-this-was-tested).
- Commands on macOS and Linux. They come from official documentation.
- Performance figures published by plugin authors.
