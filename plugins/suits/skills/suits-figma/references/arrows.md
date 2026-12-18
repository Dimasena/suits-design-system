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
// the pasted FigJam arrow keeps its own color (the Suits one is red): always rebind it
a.strokes = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', textAccent)];
await figma.loadFontAsync(a.text.fontName);
a.text.characters = label;
a.name = `Arrow · ${label}`;
```

Suits today: `_service` (page id `292:5502`) holds two pasted FigJam arrows; clone `292:5503` ("Arrow · No"). All 37 arrows on Mobile flow are such clones.

Straight connectors snap their magnets to CENTER. That is fine for side-by-side screens. For vertical arrows and arrows to "Go to" / "From" tags set exact points instead, so the line does not run through the note under a Dark screen:

```js
// down from a Dark screen to the screen below, 28 px from its right edge
const x = from.x + from.width - 28;
a.connectorStart = { endpointNodeId: from.id, position: { x: x - from.x, y: from.height } };
a.connectorEnd   = { endpointNodeId: to.id,   position: { x: x - to.x,   y: 0 } };
```

Keep "Go to" and "From" tags about 230 px from the screen (or 200 px below it) so the label fits on the line; for a long label (30+ characters) use about 420 px.

## Fallback: vector arrows

Only if `_service` has no pasted arrow, draw a vector with an arrowhead on the last vertex and a separate label frame:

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
