# Flowchart rules (FigJam, generate_diagram)

Load the Figma skill `figma-generate-diagram` before calling `generate_diagram`. One flowchart per feature, Mermaid `flowchart LR`, drawn into the project's FigJam board "Suits mobile flow" (pass fileKey `v4zGdhvEezxYl1FqypNh50`, never a new Drafts file). One lane frame = one flow.

1. Lanes = `subgraph` with ids `laneA`, `laneB`…, title "A · Name". Lane order follows the user's path.
2. Screens = rectangles `a1["A1 · Name"]`; code and name exactly as in the brief's Screens table.
3. Conditions and system decisions = diamonds `codeOk{"Code correct?"}`, no code (they are not screens). Exits are Yes / No.
4. Start and end = ovals `start([Opens the app])`. Push, SMS or email = parallelogram `mail[/Email with a code/]`.
5. Every arrow between screens carries the user's action in their words: `a1 -->|"taps Create account"| a4`. A transition the system makes on its own has no label.
6. Inside a lane, the main path comes first; branches and exceptions follow it.
7. Node ids are Latin camelCase (`signUp`, `verifyEmail`); never `end`, `graph` or `subgraph`.
8. No emoji, no HTML, no `\n` in labels; quote labels with special characters.
9. After generating: compare nodes with the brief's Screens table (codes and names), then paste the board link into the brief's Flowchart section.
10. A screen that does not exist yet stays a node on the board; it is built later, never skipped.
