# Shapes, style presets and converting images

## Never guess icon names

A wrong `shape=mxgraph.*` name renders as an empty box. For branded or specialist icons (cloud providers, Cisco, Kubernetes, electrical, lab equipment), do one of these:

- Use a plain shape from the cheatsheet below with a clear label, and tell the student which icon to swap in.
- Ask the student to search the editor's shape panel (the search box in the left sidebar, or "+ More Shapes" to switch on libraries), drop the icon on the canvas, then open **Edit Style** and paste the style text back here so you can reuse it exactly.
- If web search is available in this chat, look up the exact style string in draw.io's own documentation; otherwise use the plain-shape option.

draw.io has no built-in logos for AI products. Use labelled plain shapes for them.

## Cheatsheet: styles safe to write by hand

Combine with `whiteSpace=wrap;html=1;`.

| Need | Style |
| --- | --- |
| Rectangle / rounded box | `rounded=0;` / `rounded=1;` |
| Circle / ellipse | `ellipse;` (add `aspect=fixed;` for a true circle) |
| Diamond | `rhombus;` |
| Cylinder | `shape=cylinder3;` |
| Cloud | `cloud;` |
| Cube | `shape=cube;` |
| Sticky note | `shape=note;` |
| Document | `shape=document;` |
| Folder | `shape=folder;` |
| Card (cut corner) | `shape=card;` |
| Process (double side border) | `shape=process;` |
| Step / chevron | `shape=step;` |
| Parallelogram | `shape=parallelogram;perimeter=parallelogramPerimeter;` |
| Trapezoid | `shape=trapezoid;perimeter=trapezoidPerimeter;` |
| Hexagon | `shape=hexagon;perimeter=hexagonPerimeter2;` |
| Manual input | `shape=manualInput;` |
| Data storage | `shape=dataStorage;` |
| Off-page connector | `shape=offPageConnector;` |
| Delay | `shape=delay;` |
| OR / XOR gate | `shape=or;` / `shape=xor;` |
| Block arrow | `shape=singleArrow;` / `shape=doubleArrow;` |
| Speech bubble | `shape=callout;` |
| Plain text | `text;html=1;align=center;verticalAlign=middle;` |

UML: actor `shape=umlActor;verticalLabelPosition=bottom;verticalAlign=top;`, boundary `shape=umlBoundary;`, control `shape=umlControl;`, entity `shape=umlEntity;`, frame `shape=umlFrame;`, component `shape=component;`, provided interface `shape=lollipop;direction=south;`, required interface `shape=requires;direction=north;`.

Arrows: orthogonal `edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;`, curved `curved=1;`, no head `endArrow=none;`, open/thin head `endArrow=open;` / `endArrow=classicThin;`, dashed `dashed=1;` (pattern `dashPattern=8 8;`), animated `flowAnimation=1;`, label background `labelBackgroundColor=#ffffff;`.

Knobs: `fontStyle` adds up (1 bold, 2 italic, 4 underline; 3 = bold + italic). `direction=north|south|east|west` rotates in 90° steps; `rotation=<degrees>` for any angle. `gradientColor=#RRGGBB;gradientDirection=north;` for a gradient. `sketch=1;` for a hand-drawn look.

## Style presets

A preset fixes a palette, a shape per role, a font and an arrow style. When one is active it fully replaces the default palette: do not mix the two.

Palette slots (fill / stroke):

| Slot | default | corporate | colorblind-safe | handdrawn | dark |
| --- | --- | --- | --- | --- | --- |
| primary | `#dae8fc` / `#6c8ebf` | `#e3f2fd` / `#1565c0` | `#ccedff` / `#0072b2` | `#ffe4b5` / `#b8651e` | `#004870` / `#33b6ff` |
| success | `#d5e8d4` / `#82b366` | `#e8f5e9` / `#2e7d32` | `#ccfff1` / `#009e73` | `#def0dc` / `#5c8a49` | `#007052` / `#33ffc7` |
| warning | `#fff2cc` / `#d6b656` | `#fff9c4` / `#f57c00` | `#fff8cc` / `#8f7c00` | `#fff4cc` / `#b8901a` | `#5a4916` / `#d7b85b` |
| accent | `#ffe6cc` / `#d79b00` | `#fff3e0` / `#e65100` | `#ffefcc` / `#e69f00` | `#ffd9b3` / `#c25100` | `#705100` / `#ffc633` |
| danger | `#f8cecc` / `#b85450` | `#ffebee` / `#c62828` | `#ffe3cc` / `#d55e00` | `#ffcdbf` / `#a53d3d` | `#502220` / `#c4716e` |
| neutral | `#f5f5f5` / `#666666` | `#eceff1` / `#455a64` | `#e6e6e6` / `#555555` | `#f5e6d3` / `#8b7355` | `#383838` / `#999999` |
| secondary | `#e1d5e7` / `#9673a6` | `#f3e5f5` / `#6a1b9a` | `#f1dae7` / `#cc79a7` | `#e6d7e8` / `#7b4397` | `#3d2c45` / `#a182b0` |

Other settings:

| Preset | Font | Shapes | Arrows | Extras |
| --- | --- | --- | --- | --- |
| default | Helvetica 12, titles 14 bold | `rounded=1`; database `shape=cylinder3`; external `rounded=1;dashed=1` | orthogonal, rounded | none |
| corporate | Arial 11, titles 13 bold | square corners (`rounded=0`) | orthogonal, `rounded=0`; dashed for optional/async | none |
| colorblind-safe | Helvetica 12 | as default | as default; dashed for external | `strokeWidth=2` (Okabe-Ito palette, readable with colour-vision deficiency) |
| handdrawn | Helvetica 12 | as default | adds `curved=1`; dashed for optional | `sketch=1`, `strokeWidth=2` |
| dark | Helvetica 12 | as default | dashed for external | page `background="#1e1e1e"` on `<mxGraphModel>`, `fontColor=#f0f0f0` on every shape, `strokeColor=#bbbbbb;fontColor=#bbbbbb` on every arrow |

All presets end arrows with `endArrow=classic;endFill=1` and use the decision shape `rhombus` and container `swimlane;startSize=30`.

### Applying a preset

- **Roles to slots:** service → primary, database → success, queue → warning, gateway → accent, error → danger, external → neutral, security → secondary. In a flowchart: process → primary, start/end → success, decision → warning, input/output → accent.
- **Decisions** use the warning slot. **Containers** use the slot of the tier they represent (a "Data" tier uses success); with no signal, primary.
- **Shape style** starts with the role's shape keyword, then `whiteSpace=wrap;html=1;fillColor=…;strokeColor=…`.
- **Fonts:** add `fontFamily=…;fontSize=…` to every shape; container titles also get the title size and `fontStyle=1`.
- **Extras:** `sketch=1` and any `strokeWidth` other than 1 go on every shape and every arrow. Dark palettes need the font and arrow colours, or text and arrows vanish.
- **With a diagram type:** keep the type's structural keywords (e.g. ER table styles), then layer the preset's colours, font and arrows on top. The preset's colours win over hard-coded type colours, except `fillColor=none`, which is structural.
- **Restyling an existing diagram:** change only colours, fonts and extras, mapping each old colour to the nearest-hue slot. Do not move shapes or change arrow routes.

### Learning a style from the student's diagram

If the student pastes diagram XML or a picture and says "use this style":

1. From XML: collect each distinct fill/stroke pair and which kinds of shapes use it, the font family and size, the arrow style and head, and whether `sketch=1` or thicker strokes appear. From a picture: estimate the same by eye.
2. Map colour pairs to roles (blue-ish → primary, green → success, and so on). Fewer than 3 distinct pairs means low confidence: say so.
3. Show the preset as a summary table (palette, shapes per role, font, arrows, extras), plus a small sample diagram: a gateway on top; security, service and queue in the middle row; database, external and error on the bottom row; six arrows, one dashed if the style uses dashes.
4. Wait for approval. Apply changes the student asks for ("make the arrows straight"), then reuse the preset for the rest of the conversation. Presets are not saved between chats, so offer the summary table for the student to keep.

## From an image (photo, whiteboard, old diagram)

1. Look at the image. For each box record: a short id, its label exactly as written (fix only obvious typos), approximate top-left x, y and width, height in pixels (120×60 if unclear), its shape (rectangle, rounded, ellipse, diamond, cylinder, parallelogram, cloud, hexagon) and approximate fill and border colours (skip for black-and-white sketches).
2. For each arrow or line record: source, target, label (e.g. Yes/No), dashed or solid, and whether it has an arrowhead.
3. Show this as two tables (shapes, connections) so the student can correct misread labels or links before you build anything.
4. Write the XML: scale and snap positions to the grid, then run the checklist in SKILL.md. If positions are unclear, lay the diagram out with the planning rules in SKILL.md Step 3 instead of guessing.
5. Ask the student to open it and compare it side by side with the original: missing shapes, wrong labels, misrouted arrows.

Hand sketches with crossing or headless lines are genuinely ambiguous; expect one correction round.
