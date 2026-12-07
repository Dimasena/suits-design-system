# Flowchart rules (FigJam, generate_diagram)

- Mermaid `flowchart LR`. Pass the project's FigJam `fileKey` so the board lands in the user's project.
- Shapes: oval `([Start])` for start and end; rectangle `[A1 · Sign up]` for screens, always with a code; diamond `{Code correct?}` for system decisions, no code; parallelogram `[/Email with code/]` for external events (push, SMS, email); `subgraph` for lanes (A · Sign up and onboarding).
- Every arrow carries a label with the user's action: `A1 -->|taps Create account| A4`. Decision exits are Yes / No.
- Node ids in camelCase Latin (`signUp`, `verifyEmail`); never `end`, `subgraph`, `graph` as ids.
- No emoji, no HTML, no `\n` in labels; quote labels with special characters: `A4["A4 · Verify email (6 digits)"]`.
- Missing screens get a dashed note until they exist; replace them with the real screens when they are built.
