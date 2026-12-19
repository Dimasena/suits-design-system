# Suits · Exam prep for mobile and web

Suits helps students prepare for the LSAT, the bar exam and the MPRE. Students can plan a week of practice, review difficult questions and challenge a friend to a five-question duel.

**[Open Figma](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-66) · [Explore FigJam](https://www.figma.com/board/v4zGdhvEezxYl1FqypNh50/Suits-mobile-flow?node-id=0-1) · [Browse every page and feature](design/README.md) · [Install the four Claude Code skills](SKILLS.md)**

[![Suits dashboard with a recommended practice session, skill progress and recent activity](design/home.png)](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=178-61)

## Quiz Duel · 1v1

| Start a duel | Answer a question | See the result | Review all five |
|:---:|:---:|:---:|:---:|
| ![Matchmaking and recent duels](design/duels.png) | ![Timed question in dark mode](design/question.png) | ![Win and rematch options](design/win.png) | ![Five answers with a correction](design/review.png) |

A random match starts live. If nobody joins within 30 seconds, the student can retry or play against a recorded attempt. Friends can take turns over 24 hours. Each question has a 90-second timer, but the number of correct answers decides the result. Equal scores produce a draw.

[Compare all 23 screen states](design/README.md#quiz-duel) · [Wireframes](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=397-1682) · [Mobile](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=412-7430) · [Web](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=412-7918) · [Desktop answer review](design/review-web.png)

## The study experience

| Feature | Student goal | Design |
|---|---|---|
| Onboarding | Set a goal and choose a study schedule. | [Screens](design/onboarding.png) · [Flow](https://www.figma.com/board/v4zGdhvEezxYl1FqypNh50/Suits-mobile-flow?node-id=1-48) |
| LSAT practice | Drill a question type, review reasoning and track progress. | [Screens](design/lsat.png) · [Flow](https://www.figma.com/board/v4zGdhvEezxYl1FqypNh50/Suits-mobile-flow?node-id=30-427) |
| Saved questions | Save an item during practice and revisit it in the library. | [Screens](design/README.md#saved-questions) · [Flow](https://www.figma.com/board/v4zGdhvEezxYl1FqypNh50/Suits-mobile-flow?node-id=52-572) |
| Comeback plan | Adjust the pace after a break and restart with a short session. | [Screens](design/README.md#comeback-plan) · [Flow](https://www.figma.com/board/v4zGdhvEezxYl1FqypNh50/Suits-mobile-flow?node-id=54-663) |

## Design system

The [component inventory](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-68) connects recurring interface patterns to reusable Figma components. The latest feature layouts use 375 × 812 mobile frames and 1440 × 1024 desktop frames. Quiz Duel includes light and dark versions on both platforms.

- **Foundations** · [Colors](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-70) · [Typography](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-71) · [Spacing and radius](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-72) · [Effects](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-73) · [Icons](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-74)
- **Components** · [Option cards](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=148-83) · [Timers](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=392-993) · [Person rows](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=392-833) · [Empty states](https://www.figma.com/design/X5edmJw6NnG64psO3ee7s7/UI-UX?node-id=392-722) · [Full index](design/README.md#components)
- **Design references** · [Tokens](plugins/suits/skills/suits-figma/references/tokens.md) · [Component keys](plugins/suits/skills/suits-figma/references/keys.md) · [UX and accessibility](plugins/suits/skills/suits-figma/references/ux-laws-wcag.md)

## From idea to screens

The [Suits plugin](plugins/suits/skills) includes four Claude Code skills. `product-brainstorming` explores directions, `grilling` clarifies decisions, `idea-to-flow` maps the screen sequence, and `suits-figma` builds layouts with the design system. See the [installation guide, workflow and credits](SKILLS.md).

GitHub hosts the design previews and plugin. The editable source lives in Figma and FigJam, where access depends on the file permissions.
