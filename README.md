# Suits plugins

A Claude Code skill for building Figma layouts on the Suits design system: desktop and mobile screens from the Suits component library, tokens and text styles.

## Installation

    /plugin marketplace add Dimasena/suits-design-system
    /plugin install suits@suits-design-system

Restart Claude Code after installing. The skill triggers on its own when the task is building a Suits screen or choosing a component or token. Claude also needs the Figma connection (Figma plugin or MCP server) to open the file.

## Updating

    /plugin marketplace update suits-design-system
    /plugin update suits@suits-design-system

## What's inside

- `plugins/suits/skills/suits-figma/SKILL.md` — rules, catalog, sizes, desktop vs mobile
- `references/keys.md` — component keys and properties
- `references/tokens.md` — variables, modes, text and effect styles
- `references/icons.md` — icon pack
- `references/changelog.md` — versions
