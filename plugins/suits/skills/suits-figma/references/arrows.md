# Flow arrows

The Figma plugin API cannot create connectors in a design file (`figma.createConnector` exists only in FigJam). There are two ways to draw flow arrows on the **Mobile flow** page.

## Preferred: clone a FigJam arrow

One-time setup: copy any arrow from the feature's FigJam board (Cmd+C) and paste it into the product file on the `_service` page. Then clone it for every transition:

```js
const proto = (await figma.getNodeByIdAsync('<_service arrow id>'));
const a = proto.clone();
section.appendChild(a);
a.connectorStart = { endpointNodeId: fromLight.id, magnet: 'RIGHT' };
a.connectorEnd   = { endpointNodeId: toDark.id,   magnet: 'LEFT' };
a.connectorLineType = 'STRAIGHT';
a.connectorStartStrokeCap = 'NONE';
a.connectorEndStrokeCap = 'ARROW_LINES';
a.strokeWeight = 4;
await figma.loadFontAsync(a.text.fontName);
a.text.characters = label;
a.name = `Arrow · ${label}`;
```

## Fallback used in Suits today: vector arrows

While `_service` has no pasted arrow, draw a vector with an arrowhead on the last vertex and a separate label frame:

```js
const v = figma.createVector();
section.appendChild(v);
await v.setVectorNetworkAsync({
  vertices: [{ x: 0, y: 0 }, { x: len, y: 0, strokeCap: 'ARROW_LINES' }],
  segments: [{ start: 0, end: 1 }],
});
v.x = fromLight.x + fromLight.width + 16; v.y = fromLight.y + fromLight.height / 2;
v.strokes = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', textAccent)];
v.strokeWeight = 4;
v.name = `Arrow · ${label}`;
// label: auto layout frame "Arrow label · <label>" with Caption text, centered above the arrow
```

Vector arrows do not follow screens when they move: after moving a screen, move its arrows too.

## Rules

- One arrow per flowchart transition, with the same label text as in FigJam (the user's action).
- Same row: right edge of the Light screen → left edge of the next pair's Dark screen.
- Next row or branch: vertical arrow, bottom → top.
- Straight lines, weight 4, arrowhead only at the end, color `text/accent` (readable on the section and on both themes).
- Never through a screen. If a diagonal would cross a row, move the screens first.
- A transition to a far screen uses a "Go to <code> · <name>" tag instead of a long arrow; the receiving branch uses "From <code> · <name>".
- Layer names: `Arrow · <label>`, `Arrow label · <label>`.
- Deleting a screen with attached connectors deletes them too: reattach (`connectorStart` / `connectorEnd`) to the new screen first.
