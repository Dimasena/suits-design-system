---
name: idea-to-flow
description: "v1.5.0 — Idea to flow for Suits (LSAT, bar exam and MPRE prep): turns the decisions from product-brainstorming and grilling into features/<feature>/brief.md and a FigJam flowchart of screens with codes (A1, A2, B1), which the suits-figma skill uses to build layouts for mobile and web. Writes the brief, draws the flowchart with generate_diagram and cross-checks that every screen is in both. Does not brainstorm again and draws no mockups. Use after grilling, or when the user asks for a brief, a user flow, a flowchart, a screen list or screen codes for a feature. Triggers: idea to flow, brief, brief.md, user flow, flowchart, FigJam, screen list, screen codes, turn our decisions into a brief, бриф, флоу, блок-схема, список экранов."
---

# Idea to flow

Input: the decisions agreed in this conversation (after product-brainstorming and grilling) or a short feature description.
Output for the `suits-figma` skill:
1. `features/<feature>/brief.md`, using references/brief-template.md.
2. A flowchart of screens in FigJam, following references/flow-rules.md.

Suits is a prep platform for the LSAT, the bar exam (UBE: MBE, MEE, MPT) and the MPRE: timed practice sets, adaptive assessment, spoken explanations, score tracking, tutors and paid plans. Mobile (375 × 812) and web (1440 × 1024), Light and Dark themes, English UI. FigJam board for flowcharts: "Suits mobile flow", fileKey `v4zGdhvEezxYl1FqypNh50`.

## Order

1. Collect the decisions from the conversation. If the brief needs something that is missing (platforms, states, limits), ask about it, one question at a time. Don't ask again what grilling settled.
2. Write the flows step by step and the list of screens with codes.
3. Show the flows and the screen list. Wait for "ok".
4. Write `features/<feature>/brief.md`.
5. Draw the flowchart in FigJam (`generate_diagram`, after loading the `figma-generate-diagram` skill), put its link in brief.md.
6. Cross-check: every screen in the brief is on the flowchart, every node on the flowchart is in the brief, the codes match. Show the check as a table: code · in brief · on flowchart.

## Hard rules

1. Don't invent facts: numbers, limits, prices, exam dates, score scales, copy. No answer means an open question in the brief, with who decides.
2. Screen code: lane letter + step number (A1, A2, B1). One code is one screen, in every file.
3. Empty state, error, loading: separate screens with a code if they change the screen.
4. A transition label is the user's action in their words: "tapped Pay".
5. Mobile and web share the codes. A screen that exists on one platform only is marked in the screens table.
6. One flowchart frame (lane) is one flow. Every screen is a rectangle with its code; every system check is a diamond without a code; every arrow between screens is labelled with the user's action.
7. Don't build layouts. That's the `suits-figma` skill's job.
8. Never add an AI tool or assistant as an author, contributor or co-author anywhere.
