# Original collection

This is the full text of "25 Claude Code plugins", written by **Othman** and dated 22 December 2026. It was first published as a Notion page. The text, commands, links and table are unchanged. Only the formatting was converted to Markdown.

Newer details and corrections are in each [plugin's own page](../README.md#plugin-directory) and in the [migration audit](migration-audit.md#differences-found-during-research), not here.

---

## 25 Claude Code plugins

Othman · 22 December 2026

Here is the full list: what each plugin does, the command to install it, and what to know first. All 25 are free to install, but some of the services they connect to have limits.

### How to install a plugin

1. Open Claude Code in your project (type `claude` in the terminal).
2. Copy the plugin’s command from this page and paste it into Claude Code.
3. If Claude Code asks for a reload, type `/reload-plugins`.
4. To see, turn off or remove your plugins, type `/plugin`.

Commands ending in `@claude-plugins-official` use Anthropic’s marketplace, which is already in Claude Code. Plugins 1 to 4 come from their authors’ own GitHub pages. Where there are two commands, send the first one on its own, then the second.

If a command doesn’t work, update Claude Code with `claude update` and try again.

### Where to start

Don’t install all 25 at once. Many plugins add a few tokens to every session, and some do the same job. Start with Claude Code Setup (5), then add what fits your work:

- **You build websites or apps:** Frontend Design (6), Context7 (14), Playwright (15)
- **You work on a big project:** Superpowers (9), Security Guidance (13), CLAUDE.md Management (23)
- **You want to use fewer tokens:** Ponytail (1)
- **You do research or content:** Agent Reach (4), Firecrawl (17), Canva (8)

### The 5 from the video

#### 1. Ponytail

Makes Claude write only the code you need and reuse what your project already has. [Made by Dietrich Gebert](https://github.com/DietrichGebert/ponytail), MIT licence.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

- **Try:**  `/ponytail-review` to review the code you just changed.
- **About the 53%:** this comes from the author’s own tests (39 tasks with Opus 5.5): 53% less code and 45% fewer tokens. Your results may differ.

#### 2. Unslop

Finds what makes your interface look AI-made (purple gradients, glows, emojis everywhere) and fixes it the way a designer would. [Made by Damir Sokolovsky](https://github.com/heydamir/unslop), CC BY 4.0 licence.

```text
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
```

- **Try:**  `/unslop this dashboard`. It proposes a direction before it changes anything.
- **Watch out:** if you want generated images, it may use a paid service. It asks before every paid generation.

#### 3. Elephant Goldfish

Writes the plan with you, then gives it to fresh agents that never saw the conversation, so they catch problems before any code is written. [Open source from Google](https://github.com/google/elephant-goldfish-model), Apache 2.0 licence.

```text
/plugin marketplace add google/elephant-goldfish-model
/plugin install egm@egm
```

- **Try:**  `/egm:egm`, then describe what you want to build.
- **Good to know:**  [Google says](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html) thousands of its employees use it every day. It is not an officially supported Google product.

#### 4. Agent Reach

Lets Claude read YouTube, GitHub, websites, Reddit and more without paying for APIs. It only reads: it never posts, likes or comments. [Made by Neo Reid](https://github.com/Panniantong/Agent-Reach), MIT licence.

This one installs differently. Send this message to Claude Code:

```text
Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

- **Try:** “Get the transcript of this YouTube video and summarize it.”
- **No account needed:** YouTube, GitHub, websites, and public job posts on LinkedIn.
- **Login needed:** Reddit, X and Instagram. X and Instagram are still experimental and can stop working at any time.
- **Watch out:** platforms may restrict accounts used for automation, so the author recommends a secondary account. Don’t install `agent-reach` from PyPI, which is a different project.

#### 5. Claude Code Setup

Scans your project and recommends the best hooks, skills, subagents and MCP servers for it, 1 or 2 of each. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup).

```text
/plugin install claude-code-setup@claude-plugins-official
```

- **Try:** “recommend automations for this project”
- **Good to know:** it only reads and recommends. It doesn’t change any files.

### Design

#### 6. Frontend Design

Helps Claude build interfaces with a clear style of their own instead of the usual AI look. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design).

```text
/plugin install frontend-design@claude-plugins-official
```

- **Try:** “Build a landing page for a coffee shop in Casablanca.”
- **Compared with Unslop:** use this one to start a new page, and Unslop to fix an existing one.

#### 7. Figma

Claude reads your Figma designs and turns them into code. It can also write to Figma files. [Made by Figma](https://github.com/figma/mcp-server-guide).

```text
/plugin install figma@claude-plugins-official
```

- **Try:** copy a link to a Figma frame and say “Implement this design”.
- **Watch out:** a free account gets [only 20 reads a month](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/).

#### 8. Canva

Claude creates and edits Canva designs, and resizes them for each social network. [Made by Canva](https://github.com/canva-sdks/canva-skills).

```text
/plugin install canva@claude-plugins-official
```

- **Try:** “Resize this Canva design for Instagram story and LinkedIn.”
- **You need:** a Canva account. A free one works, but [Brand Templates and video need a paid plan](https://www.canva.com/help/mcp-agent-setup/).

### Code and quality

#### 9. Superpowers

Teaches Claude to work with a method: ask questions, make a plan, write tests, then review its own work. [Made by Jesse Vincent](https://github.com/obra/superpowers), MIT licence.

```text
/plugin install superpowers@claude-plugins-official
```

- **Try:** say what you want to build, and it starts asking questions by itself.
- **Watch out:** it can feel slow on small tasks because it goes through many steps.

#### 10. Feature Dev

Builds a new feature in 7 steps, from understanding your code to the final review. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev).

```text
/plugin install feature-dev@claude-plugins-official
```

- **Try:**  `/feature-dev:feature-dev Add login with Google`
- **Good to know:** it is similar to Superpowers. Pick one of the two.

#### 11. Code Review

Four agents review your pull request at the same time and keep only the problems they are confident about. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review).

```text
/plugin install code-review@claude-plugins-official
```

- **Try:**  `/code-review:code-review` on the pull request’s branch.
- **Good to know:** Claude Code [already has](https://code.claude.com/docs/en/code-review) [`/code-review`](https://code.claude.com/docs/en/code-review) built in. Try that first, as it may be enough.

#### 12. Code Simplifier

An agent that makes recently written code easier to read without changing what it does. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier).

```text
/plugin install code-simplifier@claude-plugins-official
```

- **Try:** “Use code-simplifier on the files I changed today.”

#### 13. Security Guidance

Warns Claude about security holes in the code it writes, such as injection, XSS and API keys left in the code. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance).

```text
/plugin install security-guidance@claude-plugins-official
```

- **Try:** nothing to do, it runs by itself. You only need Python 3.8 or newer.
- **Watch out:** its AI reviews count toward your usage limit. To turn them off and keep the simple warnings, set `ENABLE_CODE_SECURITY_REVIEW=0`.

### Web, browser and documentation

#### 14. Context7

Gives Claude the current documentation for the libraries you use, so it doesn’t write outdated code. [Made by Upstash](https://github.com/upstash/context7).

```text
/plugin install context7@claude-plugins-official
```

- **Try:** “Use context7 to check the latest Next.js docs for caching.”

#### 15. Playwright

Lets Claude open a browser, click, fill in forms, take screenshots and test your site. [Made by Microsoft](https://github.com/microsoft/playwright-mcp).

```text
/plugin install playwright@claude-plugins-official
```

- **Try:** “Open localhost:3000 and test the signup form.”
- **You need:** Node.js.

#### 16. Chrome DevTools

Lets Claude see what DevTools shows: errors, network requests and why a page is slow. [Made by the Chrome team](https://github.com/ChromeDevTools/chrome-devtools-mcp).

```text
/plugin install chrome-devtools-mcp@claude-plugins-official
```

- **Try:** “Find out why this page loads slowly.”
- **You need:** Node.js and Chrome.
- **Watch out:** Claude can see everything open in that browser. Google collects usage statistics by default, and you can turn that off with `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1`.

**Playwright or Chrome DevTools?** Use Playwright to test, and Chrome DevTools to find the cause of a problem.

#### 17. Firecrawl

Searches the web and turns pages into clean text that Claude can read. [Made by Firecrawl](https://github.com/firecrawl/firecrawl-claude-plugin).

```text
/plugin install firecrawl@claude-plugins-official
```

- **Try:** “Use Firecrawl to compare the pricing pages of these 3 sites.”
- **You need:** a Firecrawl account. The free plan includes [1,000 credits a month](https://www.firecrawl.dev/pricing).

### Your services

These connect to your accounts and can change things in them. Read each action before you approve it.

#### 18. GitHub

Claude manages your issues, pull requests and repositories. [GitHub’s official server](https://github.com/github/github-mcp-server).

```text
/plugin install github@claude-plugins-official
```

- **Try:** “List my open pull requests and what blocks each one.”
- **You need:** a GitHub token in the `GITHUB_PERSONAL_ACCESS_TOKEN` variable. Give it only the repositories and permissions you need, and never put it in your code.

#### 19. Notion

Claude searches your Notion, reads pages, and creates new pages and tasks. [Made by Notion](https://github.com/makenotion/claude-code-notion-plugin).

```text
/plugin install notion@claude-plugins-official
```

- **Try:** “Find my project notes in Notion and turn them into tasks.”
- **You need:** a Notion account. You sign in through your browser.

#### 20. Supabase

Claude manages your database: tables, SQL and Edge Functions. [Made by Supabase](https://github.com/supabase-community/supabase-plugin).

```text
/plugin install supabase@claude-plugins-official
```

- **Try:** “Check my tables and suggest missing indexes.”
- **Watch out:** use a test project, not real customer data. [Supabase recommends](https://supabase.com/docs/guides/getting-started/mcp) read-only mode and approving each action yourself.

### Improve Claude Code itself

#### 21. Commit Commands

Commits, pushes and opens a pull request with one command, and writes the message for you. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands).

```text
/plugin install commit-commands@claude-plugins-official
```

- **Try:**  `/commit-commands:commit`
- **You need:** GitHub’s `gh` tool if you want to use `/commit-commands:commit-push-pr`.

#### 22. Hookify

Tell it what Claude shouldn’t do, and it creates the rule for you without code. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/hookify).

```text
/plugin install hookify@claude-plugins-official
```

- **Try:**  `/hookify:hookify Warn me when I use rm -rf commands`
- **Good to know:** by default it only warns. To block the action, the rule needs `action: block`.

#### 23. CLAUDE.md Management

Reviews your `CLAUDE.md` file, which holds your project’s instructions, and adds what was learned in the session. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management).

```text
/plugin install claude-md-management@claude-plugins-official
```

- **Try:**  `/claude-md-management:revise-claude-md` at the end of a session.

#### 24. Ralph Loop

Makes Claude repeat the same task until it is finished. It works best when tests can show that the work is done. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop).

```text
/plugin install ralph-loop@claude-plugins-official
```

- **Try:**  `/ralph-loop:ralph-loop "Fix all failing tests. Output <promise>DONE</promise> when they pass" --completion-promise "DONE" --max-iterations 10`
- **Watch out:** always set `--max-iterations`. Without it there is no limit, and it can use up your plan. To stop it: `/ralph-loop:cancel-ralph`.
- **On Windows:** you need Git for Windows.

#### 25. Skill Creator

Helps you create, test and improve your own skill. A skill is a way of working that Claude can reuse. [Made by Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator).

```text
/plugin install skill-creator@claude-plugins-official
```

- **Try:** “Create a skill that writes my weekly report in this format.”

### What is free and what has a limit

All 25 plugins are free to install. Claude Code itself needs a subscription or an API key, and these services limit their free plans (December 2026):

| Service | Free plan |
|---|---|
| [Context7](https://context7.com/plans) | 1,000 calls a month, public repositories |
| [Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/) | 20 reads a month |
| [Firecrawl](https://www.firecrawl.dev/pricing) | 1,000 credits a month |
| [Supabase](https://supabase.com/pricing) | 2 projects, 500 MB database |
| [Canva](https://www.canva.com/help/mcp-agent-setup/) | No Brand Templates or video |

### Stay safe and remove a plugin

Any plugin can run code on your computer with your permissions, even one from the official marketplace. [Anthropic recommends](https://code.claude.com/docs/en/plugins/security) reviewing each plugin before you install it.

- Install only from the links on this page, because copies with the same name exist.
- In `/plugin`, read “Will install” before you agree.
- Never paste a password or API key into the chat.
- To remove a plugin, type this in the terminal: `claude plugin uninstall ponytail@ponytail` (change the name).

### Sources

The information comes from each plugin’s official page (linked beside its name) and from these pages:

- [How to install plugins, Claude Code documentation](https://code.claude.com/docs/en/plugins/install)
- [Anthropic’s official marketplace](https://github.com/anthropics/claude-plugins-official)
- [Google’s announcement of Elephant Goldfish](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html)
