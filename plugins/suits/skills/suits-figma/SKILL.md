---
name: suits-figma
description: "v1.0.0 — Building Figma layouts on the Suits design system (legal ed-tech, navy/gold/cream, Playfair Display + Inter): component catalog, tokens, sizes, desktop and mobile rules. Use when building any Suits screen, form, onboarding step, dashboard, card, list, settings, checkout, modal or mobile layout in the Suits Figma file or a file that uses its library; when choosing a component, color, spacing, text style, icon or size; when adapting a desktop screen to mobile; when reviewing a Suits mockup for consistency. Triggers: Suits, дизайн-система Suits, собери экран, макет, мобильная версия, компонент, токен, Figma layout."
---

# Suits design system — how to build layouts

Source file: **UI-UX**, fileKey `X5edmJw6NnG64psO3ee7s7`. Components, variables, styles and icons all live in this one file (one page per component, foundations on Colors / Typography / Spacing & Radius / Effects / Icons). Product screens are on the **Main** page: desktop 1440 and mobile 390 sections.

## How the skill is organized

| Reference | What's inside | When to open |
|---|---|---|
| references/keys.md | every component: node id, set key, variant keys, properties | writing a build script, picking a variant |
| references/tokens.md | collections, modes, all variables with values and keys, text and effect styles | binding colors, spacing, radius, sizes, text |
| references/icons.md | icon names, ids, keys, typical use | you need an icon |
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
| Brand | Logo: On dark on navy, On light on cream/white | — |
| **Desktop** app navigation | Sidebar (Active = section), left edge, height Fill | 280 wide |
| **Mobile** app navigation | Tab bar (Active = section), pinned to the bottom | 390 wide |
| **Mobile** header | Top bar: Type=Brand on tab roots, Type=Back on nested screens | — |
| Signed-in user in Sidebar | Profile chip (inside Sidebar already) | — |

Section mapping for Sidebar / Tab bar Active: Home → Home; scenarios, assessment, voice attestation → Practice; results → Progress; LSAT Prep → Library; profile, settings, plans, checkout → Profile.

Cards and panels are not components: build them as auto layout frames — `surface/card` + stroke `border/default` (`stroke/default`) + `radius/lg` + padding `space/24` (desktop) or `space/20` (mobile). Navy panels: `surface/brand`, no stroke, text `text/on-brand`, eyebrow `text/on-brand-accent`.

## Color roles (Theme)

- Text: `text/primary` main, `text/secondary` meta, `text/accent` gold links on light, `text/on-brand` on navy, `text/on-brand-accent` gold on navy, `text/success` / `text/error` for deltas and messages.
- Surfaces: `surface/page` screen bg, `surface/card` cards and inputs, `surface/subtle` tracks, `surface/selected` selected cards, `surface/brand` navy panels, `surface/brand-raised` active items on navy.
- Gold text (`gold/500`) on cream fails contrast (2.4:1): on light surfaces gold text is always `text/accent`.

## Typography

9 styles: Display, Heading/H1, Heading/H2 (Playfair Display, Platform-bound sizes), Title, Body/L, Body/M, Label, Caption, Overline (Inter). Screen title = H1. Card/form title = H2. Card section title = Title. Buttons, list titles = Label. Meta = Caption or Body/M. Eyebrow above a title = Overline.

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
| Frame | 1440 × 1024 | 390 × 844, fixed height |
| Navigation | Sidebar left | Top bar top + Tab bar bottom (in-app); none on auth/onboarding |
| Page padding | `layout/page-margin` (48) | `layout/page-margin` (20) |
| Gaps between blocks | `layout/section-gap` (24) | `layout/section-gap` (20) |
| Auth / onboarding | navy hero panel left, form right | navy hero block on top, form below |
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
4. Screenshot and check before handing off: no detached instances, no raw colors or numbers, all text styled, one control size per row, nothing clipped, mobile nav pinned.
