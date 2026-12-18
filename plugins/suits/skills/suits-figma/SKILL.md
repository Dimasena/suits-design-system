---
name: suits-figma
description: "v1.5.2 — Building Figma layouts on the Suits design system (LSAT and bar exam prep, navy on white, Inter, tie wordmark logo, Lex the owl mascot) and flow to design: from a brief and a flowchart (features/<feature>/brief.md + FigJam) it builds two sections, mobile and web, with lanes, screen codes, labels, When lines, notes and arrows cloned from FigJam. Component catalog, tokens, sizes, desktop and mobile rules. Use when building any Suits screen, form, onboarding step, dashboard, card, list, settings, checkout, modal, mobile or web layout; when choosing a component, color, spacing, text style, icon or size; when turning a brief and flowchart into screens (flow to design, mobile and web); when reviewing a Suits mockup. Triggers: Suits, flow to design, UX law, WCAG, accessibility, defend a design decision, mobile and web, from a brief and a flowchart, дизайн-система Suits, собери экран, макет, мобильная версия, веб-версия, флоу, секция, сценарий по брифу, компонент, токен, Figma layout."
---

# Suits design system — how to build layouts

Source file: **UI-UX**, fileKey `X5edmJw6NnG64psO3ee7s7`. Components, variables, styles and icons all live in this one file (one page per component, foundations on Colors / Typography / Spacing & Radius / Effects / Icons). Product screens are on the **Main** page: desktop 1440 and mobile sections (older screens are 390 wide; every new screen is 375 × 812). The mobile feature flow lives on the **Mobile flow** page (lanes A–E, dark/light pairs, arrows); the arrow to clone lives on `_service`.

## How the skill is organized

| Reference | What's inside | When to open |
|---|---|---|
| references/keys.md | every component: node id, set key, variant keys, properties | writing a build script, picking a variant |
| references/tokens.md | collections, modes, all variables with values and keys, text and effect styles | binding colors, spacing, radius, sizes, text |
| references/icons.md | icon names, ids, keys, typical use | you need an icon |
| references/arrows.md | how to clone and wire flow arrows, arrow rules | laying out a flow section |
| references/ux-laws-wcag.md | UX laws and WCAG 2.2 criteria, each tied to the rule here that applies it, plus a defence template | explaining or defending a design decision, accessibility review |
| references/changelog.md | version history | releasing a new version |

## Hard rules

1. **System components first.** Anything the system has is taken only from it (keys.md). Why: Suits screens must stay consistent and update when the library changes.
2. **Don't detach instances.** If a needed state or property is missing, say so and stop; don't draw it yourself.
3. **No raw values.** Color → Theme variables only (never Primitives, never HEX). Padding, gap → `space/*` or `layout/*`. Radius → `radius/*`. Heights → `size/*`. Text → text styles only, color → `text/*`.
4. **Theme and platform are modes on the root frame**, not separate layouts: Theme = Light / Dark, Platform = Desktop / Mobile. A mobile screen sets Platform = Mobile on its frame; headings shrink automatically.
5. **Icons only from the Suits pack** (references/icons.md), outline 1.5. Recolor only with `icon/*` or `text/*` tokens.
6. **One control size per row.** Buttons next to inputs are Size L (48). Toolbars use Size M (40).
7. **Private components (`_Segment item`, `_Step segment`, `_Tab item`) and anything prefixed `_legacy` are never inserted.** The old green "brightpath" screens (Desktop 1–10) and the `_legacy Suits Design System (draft)` frame are not references.
8. **Auto layout everywhere.** Every container is auto layout; children Fill or Hug; no absolute positioning inside screens.

## Catalog: what to use when

| Task | Component | Default |
|---|---|---|
| The one main action of a screen/form | Button, Variant=Primary | Size=L |
| Main action on a navy surface (hero, recommended card, plan card) | Button, Variant=Accent | Size=L |
| Any other action: Back, Skip, Hint, Exit, Edit, Cancel | Button, Variant=Secondary | Size=L in forms, M in rows/toolbars |
| Continue with Google | Button Secondary L, Show icon left, Icon left = Brand/Google | Fill width |
| Text entry | Input | State=Default, Filled=False, Show label on |
| Password | Input + Show trailing (Trailing = Show) | — |
| Validation error | Input State=Error + Show helper with a specific message | — |
| Sign up / Log in, Monthly / Yearly | Segmented control | Fill width |
| Pick one answer | Option card, Control=Radio | Fill width, gap space/12 |
| Pick several answers | Option card, Control=Checkbox | Fill width, gap space/12 |
| Remember me | Checkbox + Body/M label | — |
| Instant on/off setting | Switch | right side of a row |
| Selectable skill / practice area / filter | Chip | wrap row, gap space/8 |
| Read-only tag, level, score, timer | Badge (Tone by meaning) | — |
| One KPI | Stat card | Trend=Positive |
| Score out of 100 / goal | Skill meter (nested bar → Value rounded to 10) | inside a card |
| Plain progress bar | Progress bar, Value 0–100 step 10 | Fill width |
| Position in a linear flow | Step progress: Steps=5 onboarding, Steps=12 assessment | — |
| List of past sessions | Session row (Last=True on the final row) | inside a card |
| "or continue with" / group separator | Divider (With label True / False) | Fill width |
| User initials | Avatar S (40) or L (96) | — |
| Brand | Logo (tie wordmark: the i in Suits is a gold tie, no icon tile): On light on white, subtle and card surfaces; On dark only on `surface/brand` navy (white letters vanish on white) | — |
| Welcome, success, waiting or empty moment | Mascot (Lex): Pose=Hi welcome / tips / empty, Celebrate success, Thinking loading / hints | one per screen; mobile 96–160 wide, desktop panels 200 |
| **Desktop** app navigation | Sidebar (Active = section), left edge, height Fill | 280 wide |
| **Mobile** app navigation | Tab bar (Active = section), pinned to the bottom; icons are built in | Fill width |
| **Mobile** header | Top bar: Type=Brand on tab roots, Type=Back on nested screens | — |
| Signed-in user in Sidebar | Profile chip (inside Sidebar already) | — |

Section mapping for Sidebar / Tab bar Active: Home → Home; scenarios, assessment, voice attestation → Practice; results → Progress; LSAT Prep → Library; profile, settings, plans, checkout → Profile.

Cards and panels are not components: build them as auto layout frames — `surface/card` + stroke `border/default` (`stroke/default`) + `radius/lg` + padding `space/24` (desktop) or `space/20` (mobile). Navy panels (one per screen at most: recommended card, receipt): `surface/brand`, no stroke, text `text/on-brand`, eyebrow `text/on-brand-accent`.

Visual style (v1.2): clean and light. White page, hairline gray borders, navy for primary actions and selection, a light navy tint (`surface/selected`) behind the selected option, sans-serif headings, gold only on the logo tie, avatar and progress. No dark hero blocks anywhere: mobile auth and onboarding use a white Logo bar with a bottom border; desktop auth and onboarding use a `surface/subtle` panel on the left (Logo On light, Overline in `text/accent`, H1, body, optional preview card, Lex at the bottom right). The desktop Sidebar is white with a right border.

Mascot rules: Lex is never on `surface/brand`, never recolored or cropped, at most one per screen. Use Celebrate on Account created and Payment success, Hi on Quick tour and welcome panels, Thinking on waiting, coming-soon and password-recovery screens.

## Color roles (Theme)

- Text: `text/primary` main, `text/secondary` gray meta, `text/accent` navy links on light (gold on dark), `text/on-brand` on navy, `text/on-brand-accent` gold on navy, `text/success` / `text/error` for deltas and messages.
- Surfaces: `surface/page` white screen bg, `surface/card` cards and inputs, `surface/subtle` navy-tinted tracks, `surface/selected` selected cards (light navy tint), `surface/brand` navy panels, `surface/brand-raised` active items on navy.
- Gold text on white fails contrast: never put gold text on light surfaces; links use `text/accent` (navy).

## Typography

9 styles, all Inter: Display (Bold), Heading/H1, Heading/H2 (Semi Bold, −2% tracking, Platform-bound sizes), Title, Body/L, Body/M, Label, Caption, Overline. Screen title = H1. Card/form title = H2. Card section title = Title. Buttons, list titles = Label. Meta = Caption or Body/M. Eyebrow above a title = Overline.

## Sizes

| Size | Height | Token | Where |
|---|---|---|---|
| L | 48 | `size/control-l` | buttons and inputs in forms and headers, nav items, tab targets |
| M | 40 | `size/control-m` | toolbar/inline buttons, chips, mobile back button |
| Checkbox / radio | 20 | `size/icon-m` | inside Option card |
| Icons | 16 / 20 / 24 | `size/icon-*` | badges / default / large |

Radii: `radius/md` 14 controls, `radius/lg` 20 cards, `radius/full` pills, `radius/xs` 6 checkbox. Spacing scale 0/2/4/8/12/16/20/24/32/40/48.

## Desktop vs mobile

| | Desktop (Platform=Desktop) | Mobile (Platform=Mobile) |
|---|---|---|
| Frame | 1440 × 1024 | 375 × 812, fixed height |
| Navigation | Sidebar left | Top bar top + Tab bar bottom (in-app); none on auth/onboarding |
| Page padding | `layout/page-margin` (48) | `layout/page-margin` (20) |
| Gaps between blocks | `layout/section-gap` (24) | `layout/section-gap` (20) |
| Auth / onboarding | `surface/subtle` panel left with Logo, copy and Lex; form right | white Logo header with bottom border, form below, actions pinned to the bottom |
| Stat cards | row of 3–4, Fill | 2-column wrap |
| Buttons | hug in headers | Fill width in forms and footers |

Mobile screen structure: `[Top bar] [Content: auto layout, Fill height, clip content, vertical scrolling] [Tab bar]`. The Content frame scrolls; Top bar and Tab bar stay in place. Always bind Content padding to `layout/page-margin` and gap to `layout/section-gap`.

## Working with instances in scripts

- Pick variants by name from the set's children (`'Variant=Primary, Size=L, State=Default'`), not by guessing keys.
- Text/boolean/swap property keys carry a `#id` suffix: map by prefix — `Object.keys(inst.componentProperties).find(k => k.startsWith('Label'))`.
- Nested exposed instances (Segmented control `segment-1/2`, Skill meter `bar`, Session row `badge`, Top bar `action`/`avatar`, Step progress `step-N`) are edited with their own `setProperties`.
- Progress amounts are variants (Value 0–100), never resized layers.
- Set `layoutSizingHorizontal = 'FILL'` only after appending to an auto layout parent.

## What the system doesn't have

Don't build a missing component out of frames. Say what's missing and suggest the closest existing one. Known gaps (local patterns, not components): OTP code boxes, waveform, plan/pricing card, feature tile, roadmap step, scenario card. Build them only from tokens and text styles, and flag them as candidates for the system if they repeat.

## Workflow

1. Read the rules and catalog here; open keys.md for the components you need.
2. Inspect the target file: existing screens, the page, the right section (desktop or mobile).
3. Build top-down: root frame with Theme/Platform modes → layout containers → component instances → text with styles.
4. Wire the prototype: the main button of each screen navigates to the next screen of the flow (Smart animate, ease out, 300 ms); Top bar Back uses Back. Button hover is already in the component.
5. Screenshot and check before handing off: no detached instances, no raw colors or numbers, all text styled, one control size per row, nothing clipped, mobile nav pinned.

## Flow to design: sections, lanes, arrows

Annotation components (page **Flow annotations**, keys in keys.md): Heading (Size = XL / L / M, properties Title and Subtitle) and Note (Label, Text). Use them for every header, lane title, screen label and note; never hand-made text layers. They are flow-page only, never inside a product screen.

Before building a flow, read the feature brief (`features/<feature>/brief.md`) and the FigJam flowchart (`get_figjam`). Take screens, codes, labels and transitions from there. No brief or flowchart: ask to run `idea-to-flow` (after `product-brainstorming` and `grilling`); don't build from a feature name alone. Build only what is in the brief and on the flowchart. Screen codes (lane letter + step, e.g. A2) are the shared key across brief, flowchart and Figma.

1. One feature, two sections in the product file: "<Feature> — mobile" (375 × 812 screens) and "<Feature> — web" (1440 × 1024 screens). Same codes, lanes and arrows in both. Screens are built from Suits components only. Read top to bottom by lane, left to right by step, in flowchart order.
2. Lanes go top to bottom; one flowchart lane = one row of screens, no wrapping.
3. A branch gets its own row under the screen it starts from; its first screen sits in the next column, not at the end of the main row.
4. The next lane starts under the last row of the previous lane.
5. Section header: Heading Size=XL ("<Feature> — mobile" / "<Feature> — web") at x 100, y 40, one line of description in its Subtitle. The section itself has the same name.
6. Lane title: Heading Size=L, "letter · name" (A · Sign up and onboarding), 190 px above the lane's first screen, one screen wide.
7. Screen label: Heading Size=M, Title "code · name", Subtitle "When: <user action in their words>", bottom edge 18 px above the screen (the Dark one in a pair). Width 480 on web; 320 on mobile, so a vertical arrow 28 px from the right edge passes beside the label instead of through it.
8. Note: the Note component (Label "Note", or "Fixed" for a resolved review point), one short line on what matters on the screen and why (a rule, limit or behaviour), 32 px under the screen, width 320; several notes stack with a 12 px step. Open questions never go on screens: keep them in the brief (and one "Open questions" block in the section header area).
9. Frame name `<Area> / <code> · <name> · <theme>` (Sign up / A4 · Verify email · Dark).
10. Same data on every screen of the flow: same user, exam, prices ($59.00, −$17.70, $41.30). Placeholder text is an error.
11. Two themes: each screen is a pair, Dark on the left, Light on the right, same y. The Light copy is a clone with Theme=Light, never rebuilt.
12. Grid: mobile 375 × 812, Light copy at x + 415, column step 1100, row step = tallest screen in the row + 600. Web 1440 × 1024, Light at x + 1520, column step 3400, row step 1700. One theme: no Light copy, notes go to the right of the screen in its lower third (arrows use the upper part), column step 1100 on mobile and 2400 on web.
13. Layout first, arrows second (references/arrows.md): clones of the FigJam arrow on `_service`, attached to the screens, one per flowchart transition, same label, straight, weight 4, arrowhead at the end only, `text/accent` color, never through a screen, named `Arrow · <label>`.
14. Adding or removing a screen: renumber codes along the path without gaps and fix labels, When lines and arrows. Reattach arrows before deleting a screen.
15. Before handing off, screenshot the section and check: no arrow crosses a screen, no overlapping labels, every flowchart node is in the section.
16. Be ready to defend: for any element, name the rule in this file that placed it and the UX law or WCAG 2.2 criterion behind it (references/ux-laws-wcag.md).
