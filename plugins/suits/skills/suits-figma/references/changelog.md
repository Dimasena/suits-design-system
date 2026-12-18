# Changelog

## 1.5.2 — 2026-12-19

Fixes from the first end-to-end test run (feature: Saved questions).

- Screen labels on mobile are 320 wide, so vertical arrows pass beside them (480 wide labels on a 375 screen were crossed by every vertical arrow).
- One theme: notes go in the lower third to the right of the screen; column step 1100 mobile, 2400 web.
- arrows.md: rebind the cloned arrow's stroke to `text/accent` (the pasted FigJam arrow is red); tags with long labels sit about 420 px away.
- keys.md: Top bar Back action is a nested Button, set its Label; keep the title to one line.

## 1.5.1 — 2026-12-18

Defence material.

- New references/ux-laws-wcag.md: 12 UX laws (Fitts, Hick, Jakob, Gestalt proximity, common region and similarity, Von Restorff, Miller, Doherty, peak-end, Tesler, aesthetic-usability) and 12 WCAG 2.2 criteria (including the new 2.5.8, 2.4.11, 3.3.7, 3.3.8, 3.2.6), each tied to the Suits rule that applies it, plus a 4-step defence template.
- Flow to design rule 16: be ready to name the rule and the law or criterion behind any element.
- FigJam board: the 32 real-screen images were refreshed from the Light screens on Mobile flow (new tie wordmark logo).

## 1.5.0 — 2026-12-18

Four skills from idea to design.

- Added product-brainstorming (Anthropic, Apache 2.0) and grilling (Matt Pocock, MIT), copied unchanged with their LICENSE files.
- suits-brainstorm is now idea-to-flow: it starts where grilling ends, takes the agreed decisions, writes `features/<feature>/brief.md` (new Decisions section and a Platforms column in the screens table) and draws the FigJam flowchart. It no longer brainstorms.
- suits-figma learned "Flow to design": one feature, two sections "<Feature> — mobile" (375 × 812) and "<Feature> — web" (1440 × 1024) with the same codes, lanes and arrows. New mobile screens are 375 × 812; Top bar and Tab bar fill the screen width.

## 1.4.1 — 2026-12-18

New logo: it no longer looks like a button.

- Logo: the Lapels mark in a rounded navy tile is gone. The new logo is a wordmark: "Suits" in Inter Bold 28 where the letter i is a gold tie (knot = the dot, blade = the stem). No icon, no tile. Explorations (open lapels, tie as the i, collar and tie) stay on the Logo page.
- On light has navy letters; On dark has white letters and goes only on `surface/brand`. 36 On dark instances that sat on white screens (Main and the light copies on Mobile flow) were swapped to On light.
- Rule: never put the logo in a filled square, circle or pill; never replace the tie with a normal i.

## 1.4.0 — 2026-12-07

Second skill, suits-brainstorm, matches the "From idea to layout" lesson.

- suits-brainstorm walks from idea to two artifacts: `features/<feature>/brief.md` and a FigJam flowchart. Steps: frame (one question at a time), diverge (5+ options), test assumptions, converge on lanes and screens, confirm, write the brief, generate the flowchart, cross-check.
- brief-template.md: problem, goal and metric, platforms and themes, flows by lane, screens table (Code, Screen, When, What's on it, States), rules, open questions with who decides, FigJam link.
- flow-rules.md: lanes as subgraphs, screen nodes "A1 · Name", diamonds without codes, user-action labels, missing screens kept as nodes.
- First brief written with it: Suits mobile (31 screens, 5 lanes, 5 open questions). FigJam tab arrows now chain C1 → C2 → C3 → C4 → C5, same as the Figma section.

## 1.3.0 — 2026-12-07

Flow page matches the "From idea to layout" lesson.

- Arrows on Mobile flow are now clones of the FigJam arrow pasted on `_service`, attached to the screens (37), instead of vector lines with separate label frames.
- New annotation components on page Flow annotations: Heading (Size = XL / L / M) and Note. Section header, lane titles, screen labels and notes use them.
- Section renamed "Suits mobile — flows"; lane titles one screen wide; screen labels 18 px above the screen.
- arrows.md: exact endpoint positions for vertical arrows and tags; vector arrows are only a fallback.

## 1.2.0 — 2026-12-07

New brand: Lapels logo and Lex the owl. Every screen restyled.

- Logo: the gold "S" square is replaced by the Lapels mark (navy jacket, white shirt, gold tie). On light is now the default variant.
- New component Mascot (Lex the owl), Pose = Hi / Celebrate / Thinking, with usage rules (one per screen, never on navy, sizes).
- Desktop: auth and onboarding hero panels are light (`surface/subtle`) with Lex; the Sidebar, Nav item and Profile chip are white with Navigation/* icons (Nav item gets an Icon instance-swap property); all 25 desktop screens moved from the old Briefwise tokens and Playfair Display to Theme variables and Inter.
- Copy: the remaining courtroom wording (roleplays, scenarios, coaching, practice areas) is rewritten for LSAT, bar exam and MPRE prep on desktop, mobile and the Key screens templates.
- Mobile: Lex on Account created, Payment success, Quick tour and LSAT Prep; Exam date footer pinned; Account settings uses Top bar Back and the Tab bar.
- Mobile flow page regenerated from Main (light and dark copies); FigJam flowchart images refreshed.

## 1.1.0 — 2026-12-07

New skill and flow rules, plus a lighter visual style.

- New skill `suits-brainstorm`: questions one at a time, screen list with codes, `features/<feature>/brief.md` from a template, FigJam flowchart rules (`brief-template.md`, `flow-rules.md`).
- `suits-figma`: new section "Flow layout: section, lanes, arrows" (15 rules: lanes, labels, When lines, notes, frame names, dark/light pairs, grid, renumbering, final check) and `references/arrows.md` (clone a FigJam arrow from `_service`, vector fallback, arrow rules). Description now triggers on flow, section and scenario by brief.
- Style: white page, hairline gray borders, light navy selection tint, navy links; gold kept for the logo mark, avatar and progress. New primitives navy/50, navy/100, gray/200, gray/300, gray/500, gold/400; Theme Light remapped (surface/page, surface/subtle, surface/selected, border/default, border/strong, text/secondary, text/accent, icon/muted, action/accent).
- Typography: Display, H1 and H2 moved from Playfair Display to Inter (Bold / Semi Bold, −2% tracking).
- Tab bar: white bar with a top border and Navigation/* icons instead of dots; `_Tab item` gets an Icon instance-swap property. 5 new icons (Navigation/Home, Practice, Progress, Library, Profile), 18 in total.
- Mobile auth and onboarding: white Logo header instead of the navy hero block. Workflow step for wiring the prototype.
- Product copy: LSAT, bar exam and MPRE prep.

## 1.0.0 — 2026-11-28

First version.

- Catalog of 22 components (Logo, Button, Input, Segmented control, Checkbox, Radio, Switch, Option card, Chip, Badge, Avatar, Progress bar, Skill meter, Step progress, Stat card, Nav item, Profile chip, Sidebar, Session row, Divider, Top bar, Tab bar) with keys.
- Tokens: Primitives, Theme (Light / Dark), Layout, Platform (Desktop / Mobile); 9 text styles, 2 effect styles.
- 13 icons, outline 1.5.
- Rules for desktop (1440) and mobile (390) layouts.
