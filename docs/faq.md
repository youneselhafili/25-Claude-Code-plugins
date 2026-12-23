# FAQ

[← README](../README.md)

**Which plugin should I install first?**
[Claude Code Setup](../plugins/05-claude-code-setup/README.md). It reads your project and suggests what fits.

**Can I install all 25?**
You can, but it is not a good idea. Plugins use tokens in every session, and several do the same job. Figma alone adds about 1,900 tokens.

**Are they free?**
Installing is free. Claude Code needs a paid plan or an API key, and [some services limit their free plans](../README.md#what-is-free-and-what-has-a-limit).

**Are plugins in the official marketplace safe?**
Being listed does not guarantee that. A plugin runs with your permissions, so [review it first](claude-code-guide.md#review-a-plugin-first).

**What is the difference between a plugin and an MCP server?**
An MCP server gives Claude tools. A plugin is a package that can include MCP servers, skills, agents and hooks. See the [comparison](claude-desktop-guide.md#plugins-mcp-servers-and-extensions).

**Do they work in Claude Desktop?**
In the Code tab, yes. In chat, 9 work fully, 3 work if you add their MCP server, 2 work in part and 11 do not work: see the [compatibility table](claude-desktop-guide.md#compatibility-of-the-25-plugins).

**Do they work in VS Code?**
Yes. Type `/plugins` in the Claude Code panel. It uses the same settings as the terminal.

**Why does the command have the name twice, like `/hookify:hookify`?**
The first part is the plugin, the second is the command. This avoids conflicts between plugins.

**Why is the installed version older than the one on GitHub?**
Anthropic's marketplace fixes some plugins to a chosen version. In December 2026 this affects Figma, Canva, Superpowers, Chrome DevTools, Firecrawl, Notion and Supabase. The author's README may describe newer features.

**How do I turn off a plugin without removing it?**
`claude plugin disable <plugin>@<marketplace>`

**Can I use them with a team?**
Yes, with project scope. See [Share plugins with a team](configuration.md#share-plugins-with-a-team).

**Who wrote this collection?**
Othman chose the plugins and wrote the original text. See [Credits](../README.md#credits).
