# UX laws and WCAG 2.2 behind the Suits rules

Use this file to explain a design decision (exam defence, review, handoff). Every row ties a law or a WCAG 2.2 success criterion to the rule in SKILL.md that applies it, so you can point at both: "this element is here because of rule X, and rule X exists because of law Y".

## UX laws

| Law | What it says | Suits rule that applies it | Where to see it |
|---|---|---|---|
| Fitts's law | Time to hit a target depends on its size and distance: big, close targets are faster | Sizes: buttons and inputs are Size L, 48 px; on mobile, buttons Fill width in forms and footers; footer actions pinned to the bottom, under the thumb | Any form footer: Create account, Continue, Pay |
| Hick's law | Decision time grows with the number and complexity of choices | Hard rule: one main action per screen (`action/primary`, one Primary button); onboarding asks one thing per step (A7–A11) | Onboarding steps, Plans with one recommended card |
| Jakob's law | Users expect your app to work like the apps they already use | Mobile navigation: Top bar on top, Tab bar with 5 sections at the bottom; desktop: Sidebar on the left | Tab bar on C1–C5 |
| Law of proximity (Gestalt) | Things close together are seen as one group | Gaps from tokens: `layout/section-gap` between blocks, smaller `space/*` inside a card; cards are auto layout frames with padding | Stat cards, settings groups |
| Law of common region (Gestalt) | Elements inside one border are seen as a group | Cards and panels: `surface/card` + `border/default` + `radius/lg` | Section scores card, receipt |
| Law of similarity (Gestalt) | Things that look alike are seen as doing the same thing | System components first, never detached; one control size per row | All buttons and inputs share variants |
| Von Restorff (isolation) effect | The one item that differs is remembered | Navy panel at most one per screen (recommended card, receipt); gold only on the logo tie, avatar and progress | Recommended plan card |
| Miller's law / chunking | People hold about 7 ± 2 items; chunk information | Onboarding split into 5 short steps with Step progress; long lists as Session rows | A7–A11 with Step progress |
| Doherty threshold | Responses under 400 ms keep people engaged | Every waiting moment has its own coded screen or state (loading); prototype transitions 300 ms ease out | Workflow step 4, loading states in the brief |
| Peak-end rule | People judge an experience by its peak and its end | Success screens get Lex Celebrate (Account created, Payment success) | A6, D5 |
| Tesler's law | Some complexity can't be removed, only moved to the system | Defaults and system checks are diamonds on the flowchart, not screens; the app decides, the user doesn't | "Payment OK?" diamond |
| Aesthetic-usability effect | Good-looking interfaces are perceived as easier to use | Visual style: white page, hairline borders, one accent | Every screen |

## WCAG 2.2 (level AA unless noted)

| Success criterion | What it requires | Suits rule that applies it | Where to see it |
|---|---|---|---|
| 1.4.3 Contrast (Minimum) | Text contrast at least 4.5:1, large text 3:1 | Color roles: gold text on white fails contrast, so never put gold text on light surfaces; links use `text/accent` navy; logo On dark only on navy | Links, logo variants |
| 1.4.11 Non-text Contrast | UI parts and focus indicators at least 3:1 | `border/strong` 2 px on focused and selected controls; checked controls use `action/primary` | Option card selected, checkbox |
| 1.4.1 Use of Color | Color is not the only way to show information | Errors show an error message (`text/error`) under the field, not only a red border; selected cards also get a check/radio | A3 Sign up · errors, B2 Log in · error |
| 2.5.8 Target Size (Minimum) — new in 2.2 | Targets at least 24 × 24 px (or enough spacing) | Controls are 48 (L) or 40 (M); checkbox 20 sits inside a full-width Option card that is the target | Option cards, tab targets |
| 2.4.7 Focus Visible | Keyboard focus is visible | Effect style Focus/Ring on buttons, inputs, option cards | Desktop forms |
| 2.4.11 Focus Not Obscured (Minimum) — new in 2.2 | The focused element is not hidden by sticky content | Mobile: Content frame scrolls between a fixed Top bar and Tab bar; pinned footers sit outside the scroll area | Mobile screen structure |
| 3.3.1 Error Identification | Errors are described in text | Error states are separate coded screens with a message | A3, A5, B2, D6 |
| 3.3.3 Error Suggestion | Say how to fix the error | Error copy says what to do (wrong code → resend; payment failed → try another card) | A5, D6 |
| 3.3.7 Redundant Entry — new in 2.2 | Don't ask again for data already given in the same process | Same data on every screen of the flow; checkout reuses the plan and user already chosen | D3 → D4 |
| 3.3.8 Accessible Authentication (Minimum) — new in 2.2 | No cognitive test to log in; allow paste and password managers | Log in uses email + password (paste allowed) or Continue with Google; reset by code, not by a puzzle | B1, B4 |
| 3.2.6 Consistent Help (A) — new in 2.2 | Help is in the same place on every page | Navigation and Profile live in the same place on every screen (Tab bar / Sidebar) | C1–C5 |
| 2.4.6 Headings and Labels | Headings and labels describe the topic | Every input has a label above it; every screen has an H1 | All forms |

## How to defend a decision (template)

1. Point at the element in Figma (for example, the Create account button on A1).
2. Show the rule in SKILL.md that placed it (Sizes: buttons Size L 48; Desktop vs mobile: Fill width in forms).
3. Name the law or criterion from this file (Fitts's law; WCAG 2.5.8 Target Size).
4. Say what the user gets (faster, easier tap with the thumb; no missed taps).
