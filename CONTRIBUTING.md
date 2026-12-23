# Contributing

Corrections are welcome: a changed command, a new limit, a broken link.

1. Open an issue, or fork the repository and create a branch.
2. Make the change.
3. Open a pull request that says what changed and links the official source.

## Rules

- Use official sources: the plugin's repository, its documentation, or Claude's documentation.
- Test commands before you add them, and say on which system.
- Do not edit [docs/original-collection.md](docs/original-collection.md) or the "Original description" sections. Put corrections in the sections below them.
- Update the "Version checked" line when you check a plugin again.
- Never include tokens, passwords or personal data in examples.
- Do not add images or text from others unless their licence allows it. Name the source.

## Adding a plugin

Copy the structure of an existing page in `plugins/`, then add the plugin to the directory and installation tables in [README.md](README.md) and to the table in the [Claude Desktop guide](docs/claude-desktop-guide.md#compatibility-of-the-25-plugins).
