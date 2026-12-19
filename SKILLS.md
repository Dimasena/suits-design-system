# Suits plugins

Four Claude Code skills that take a Suits feature from an idea to Figma screens for mobile and web. Suits is an LSAT, bar exam and MPRE prep platform.

| # | Skill | Source | What it does | Result |
|---|---|---|---|---|
| 1 | **product-brainstorming** | Anthropic, Apache 2.0 | explores the problem and several solutions, helps you pick one | one direction |
| 2 | **grilling** | Matt Pocock, MIT | asks questions in rounds, each with a recommended answer, until every decision is made | agreed decisions |
| 3 | **idea-to-flow** | Suits | turns the decisions into a brief and a flowchart of screens with codes | `features/<feature>/brief.md` and a FigJam board |
| 4 | **suits-figma** | Suits | flow to design: builds the screens from the brief and the flowchart on the Suits design system | two Figma sections: "<Feature> — mobile" and "<Feature> — web" |

The screen code (lane letter + step: A1, A2, B1) is the shared key: the same code is in the brief, on the flowchart and in Figma, on mobile and on web.

## Installation

    /plugin marketplace add Dimasena/suits-design-system
    /plugin install suits@suits-design-system

Restart Claude Code after installing. Claude also needs the Figma connection (Figma plugin or MCP server) to open the files.

## Updating

    /plugin marketplace update suits-design-system
    /plugin update suits@suits-design-system

## Run the whole path

1. "Let's brainstorm. <problem>. Product: Suits, a mobile app and a website. Feature: <feature>." → product-brainstorming, pick one direction.
2. "Grill me on this direction." → grilling, until you confirm the shared understanding.
3. "Turn our decisions into a brief and a flowchart. Feature: <feature>." → idea-to-flow.
4. "Build <feature> for mobile and web from the brief and the flowchart." → suits-figma.

## What's inside

- `plugins/suits/skills/product-brainstorming/` — SKILL.md + LICENSE (copied unchanged)
- `plugins/suits/skills/grilling/` — SKILL.md, agents/ + LICENSE (copied unchanged)
- `plugins/suits/skills/idea-to-flow/SKILL.md` — decisions → brief → flowchart; `references/` brief template, flowchart rules
- `plugins/suits/skills/suits-figma/SKILL.md` — rules, catalog, sizes, desktop vs mobile, flow to design
- `references/keys.md` — component keys and properties
- `references/tokens.md` — variables, modes, text and effect styles
- `references/icons.md` — icon pack
- `references/arrows.md` — flow arrows cloned from FigJam
- `references/ux-laws-wcag.md` — UX laws and WCAG 2.2 tied to the rules, for defending decisions
- `references/changelog.md` — versions
