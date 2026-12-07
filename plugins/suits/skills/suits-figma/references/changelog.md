# Changelog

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
