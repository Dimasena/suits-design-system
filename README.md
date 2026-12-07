# Suits plugins

Two Claude Code skills for Suits, an LSAT and bar exam prep platform:

- **suits-brainstorm** turns a feature idea into a brief (`features/<feature>/brief.md`) and a FigJam flowchart with screen codes.
- **suits-figma** builds the screens on the Suits design system and lays out the flow as a Figma section with lanes, labels, notes and arrows.

## Installation

    /plugin marketplace add Dimasena/suits-design-system
    /plugin install suits@suits-design-system

Restart Claude Code after installing. The skill triggers on its own when the task is building a Suits screen or choosing a component or token. Claude also needs the Figma connection (Figma plugin or MCP server) to open the file.

## Updating

    /plugin marketplace update suits-design-system
    /plugin update suits@suits-design-system

## What's inside

- `plugins/suits/skills/suits-brainstorm/SKILL.md` — idea → brief → flowchart
- `plugins/suits/skills/suits-brainstorm/references/` — brief template, flowchart rules
- `plugins/suits/skills/suits-figma/SKILL.md` — rules, catalog, sizes, desktop vs mobile, flow layout
- `references/keys.md` — component keys and properties
- `references/tokens.md` — variables, modes, text and effect styles
- `references/icons.md` — icon pack
- `references/arrows.md` — flow arrows
- `references/changelog.md` — versions
