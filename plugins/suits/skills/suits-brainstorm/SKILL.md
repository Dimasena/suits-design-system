---
name: suits-brainstorm
description: "v1.1.0 — Turns a Suits feature idea into a brief and a FigJam flowchart before any screens are drawn. Asks questions one at a time, offers options, lists screens with codes and waits for approval, then writes features/<feature>/brief.md and draws the flowchart with generate_diagram. Draws no mockups. Use when the user has a new Suits feature, flow or scenario idea, asks to brainstorm, plan screens, write a brief or make a flowchart before design. Triggers: Suits, brainstorm, бриф, идея фичи, сценарий, флоу, блок-схема, flowchart, screen list."
---

# Suits brainstorm — from idea to brief and flowchart

This skill invents the product; `suits-figma` builds the screens and invents nothing. The handoff between them is the brief and the FigJam flowchart. Screen codes (lane letter + step: A1, A2, B1…) are the shared key across brief, flowchart and Figma.

Suits is a prep platform for the LSAT, the bar exam (UBE, MBE, MEE, MPT) and the MPRE: timed practice sets, adaptive assessment, spoken explanations, score tracking, tutors and paid plans. Mobile first (390), Light and Dark themes.

## Steps

1. Ask questions one at a time, never a list at once. Start with: who is the user, what problem, what does success look like (metric), which platforms and themes.
2. For every decision offer at least 5 options, including one that removes something instead of adding. Recommend one and say why.
3. Write the screen list as a table: code, name, when it opens (user action), what is on it. Include separate empty, error and loading screens where they exist. Show it and wait for "ok" before writing anything.
4. Write `features/<feature>/brief.md` from references/brief-template.md.
5. Draw the flowchart in FigJam with `generate_diagram` (references/flow-rules.md), in the user's project, not in Drafts. Put its link in the brief.
6. Cross-check: every screen in the brief is a flowchart node with the same code; every arrow is labeled with a user action; open questions are listed in the brief.

## Hard rules

- No invented facts: prices, exam dates, score scales and policies come from the user or are marked as open questions.
- Codes are unique and gap-free along the path.
- Arrow labels are user actions (taps Verify email), not system states.
- No mockups, no colors, no components: that is suits-figma's job.
- Never add an AI tool or assistant as an author, contributor or co-author anywhere.
