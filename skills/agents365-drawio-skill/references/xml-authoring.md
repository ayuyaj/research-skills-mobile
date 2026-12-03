# Writing .drawio XML

Read this before writing any draw.io XML by hand.

## File skeleton

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mxfile host="drawio" version="26.0.0">
  <diagram name="Page-1">
    <mxGraphModel>
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- user shapes start at id="2" -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Rules:

- `id="0"` and `id="1"` are required root cells. Never omit them, never reuse them.
- User cells start at `id="2"` (or use short meaningful ids like `sensor`, `db1`, which stay stable when the diagram is edited later).
- All shapes have `parent="1"`, unless they sit inside a container, in which case `parent` is the container's id.
- Every text-bearing style includes `html=1`.
- Never put `--` inside an XML comment.
- Escape special characters in attribute values: `&amp;` `&lt;` `&gt;` `&quot;`.
- Line breaks in labels: `&#xa;` inside `value`, e.g. `value="Line 1&#xa;Line 2"`.
- For diagrams that will be exported as SVG for the web, add `convertToSvg=1;` to text-bearing styles so labels become real, selectable SVG text (newer draw.io versions only; tables, lists, links and images stay as HTML).
- Several pages: one `<diagram name="…">` element per page inside `<mxfile>`.

## Basic shapes (vertices)

| Style keyword | Use for |
| --- | --- |
| `rounded=0;` | plain rectangle (default) |
| `rounded=1;` | rounded rectangle: modules, services, steps |
| `ellipse;` | circle or oval: start/end |
| `rhombus;` | diamond: decision |
| `shape=cylinder3;` | cylinder: database, data store |
| `swimlane;` | container with a title bar |

```xml
<!-- Rounded box -->
<mxCell id="2" value="Label" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="160" height="60" as="geometry" />
</mxCell>

<!-- Cylinder (database) -->
<mxCell id="3" value="DB" style="shape=cylinder3;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;fontColor=#333333;" vertex="1" parent="1">
  <mxGeometry x="350" y="100" width="120" height="80" as="geometry" />
</mxCell>

<!-- Diamond (decision) -->
<mxCell id="4" value="Check?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="1">
  <mxGeometry x="100" y="220" width="160" height="80" as="geometry" />
</mxCell>
```

## Containers and groups

Use real parent-child containment for nested elements. Do not just lay shapes on top of a bigger shape.

| Type | Style | When |
| --- | --- | --- |
| Group (invisible) | `group;pointerEvents=0;` | no border, the container has no arrows of its own |
| Swimlane (titled) | `swimlane;startSize=30;` | needs a visible title bar, or the container itself has arrows |
| Custom container | add `container=1;pointerEvents=0;` to any shape | any shape acting as a container without its own arrows |

- `pointerEvents=0;` stops the container from grabbing arrows meant for its children.
- Children set `parent="<containerId>"` and use coordinates **relative to the container's top-left corner**.

```xml
<mxCell id="svc1" value="User Service" style="swimlane;startSize=30;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="300" height="200" as="geometry"/>
</mxCell>
<mxCell id="api1" value="REST API" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="svc1">
  <mxGeometry x="20" y="40" width="120" height="60" as="geometry"/>
</mxCell>
```

## Arrows (edges)

**Critical:** every edge cell contains `<mxGeometry relative="1" as="geometry" />`. A self-closing edge (`<mxCell … edge="1" />`) is invalid and will not render.

```xml
<!-- Directed arrow: always include rounded, orthogonalLoop, jettySize -->
<mxCell id="10" value="" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="1" source="2" target="3">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- Labelled arrow with pinned exit (bottom centre) and entry (top centre) -->
<mxCell id="11" value="HTTP" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" edge="1" parent="1" source="2" target="4">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- Arrow with a waypoint, to route around another shape -->
<mxCell id="12" value="" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="1" source="3" target="5">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="500" y="50" />
    </Array>
  </mxGeometry>
</mxCell>
```

Arrow rules:

- Always include `rounded=1;orthogonalLoop=1;jettySize=auto` for clean routing.
- Pin `exitX/exitY/entryX/entryY` on every arrow when a shape has 2 or more connections, so arrows spread over the shape's edge instead of stacking.
- Add `<Array as="points">` waypoints when an arrow must detour around a shape. Waypoints use the coordinates of the arrow's parent.
- The final straight segment before the target must be at least 20 px, or the arrowhead overlaps the bend.
- `flowAnimation=1;` adds a moving dot along the arrow (shows in SVG export and the editor), useful for data flow.
- Use `endArrow=block;endSize=8` for main-flow arrows: tiny `blockThin` heads look like they pierce the box.

### Spreading connections on a shape

| Position | exitX/entryX | exitY/entryY | Use when |
| --- | --- | --- | --- |
| Top centre | 0.5 | 0 | connecting to a node above |
| Top-left | 0.25 | 0 | 2nd connection on top |
| Top-right | 0.75 | 0 | 3rd connection on top |
| Right centre | 1 | 0.5 | node on the right |
| Bottom centre | 0.5 | 1 | node below |
| Left centre | 0 | 0.5 | node on the left |

N connections on one side are spaced evenly: 3 on the bottom means exitX = 0.25, 0.5, 0.75. Choose the side that faces the other end, and order the slots by where the far ends sit so arrows don't cross at the boundary.

## Default colour palette

Used only when no style preset is active (presets: see `shapes-and-styles.md`).

| Colour | fillColor | strokeColor | Use for |
| --- | --- | --- | --- |
| Blue | `#dae8fc` | `#6c8ebf` | services, clients, processes |
| Green | `#d5e8d4` | `#82b366` | success, databases, start/end |
| Yellow | `#fff2cc` | `#d6b656` | queues, decisions |
| Orange | `#ffe6cc` | `#d79b00` | gateways, input/output |
| Red/Pink | `#f8cecc` | `#b85450` | errors, alerts |
| Grey | `#f5f5f5` | `#666666` | external, neutral |
| Purple | `#e1d5e7` | `#9673a6` | security, subprocesses |

## Legend

Add one when 3 or more colours carry meaning. Build it only from roles actually used in the diagram; never invent entries. Skip it for one-colour diagrams.

```xml
<mxCell id="legend" value="Legend" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#666666;verticalAlign=top;fontStyle=1;" vertex="1" parent="1">
  <mxGeometry x="40" y="720" width="180" height="78" as="geometry"/>
</mxCell>
<mxCell id="leg1" value="" style="rounded=0;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="legend">
  <mxGeometry x="10" y="30" width="30" height="16" as="geometry"/>
</mxCell>
<mxCell id="leg1t" value="Process" style="text;html=1;align=left;verticalAlign=middle;" vertex="1" parent="legend">
  <mxGeometry x="50" y="28" width="120" height="20" as="geometry"/>
</mxCell>
```

Height = 30 + 24 × rows; one swatch + label per row, 24 px apart; place it in a clear corner.

## Layout tips

| Complexity | Nodes | Horizontal gap | Vertical gap |
| --- | --- | --- | --- |
| Simple | ≤5 | 200 px | 150 px |
| Medium | 6–10 | 280 px | 200 px |
| Complex | >10 | 350 px | 250 px |

- Leave ~80 px empty corridors between rows/columns for arrows; never place a shape in a corridor arrows need.
- Snap x, y, width, height to multiples of 10.
- Plan a grid before writing coordinates. Group related nodes in the same band.
- Centre a child under its parent (same centre x) to avoid diagonal routing. To force a straight vertical arrow pin `exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0`.
- Hub pattern: put a shared hub (event bus, central concept) in the middle of a row so neighbours reach it with short horizontal arrows. Horizontal arrows never cross nodes in the same row.
- Trees: assign nodes to layers (rows) and connect only adjacent layers. Stars: hub in the centre, satellites around it.
- An arrow spanning several rows goes along the outer corridor, not through the middle.

## Pitfalls to avoid

| Pitfall | Rule |
| --- | --- |
| An arrow leaving a diamond's side heads back inward and crosses the diamond | Exits go outward: left point → left, right → right, top → up, bottom → down. When both branch targets sit below the diamond, draw straight lines (`edgeStyle=none`) from `exitX=0.25;exitY=0.75` and `exitX=0.75;exitY=0.75` to each target's top centre. |
| A vertical arrow 1–2 px off centre renders as an S-shaped wiggle | Compute the pin exactly: `entryX = (sourceCentreX − target.x) / target.width`, e.g. `0.0652`. More than two decimals is fine. |
| Long labels centred on the arrow cut the line | Keep only short labels (Yes/No) on the line. Move longer labels with `<mxPoint as="offset" x="…" y="…"/>` inside the edge geometry, into empty space, or shorten them. |
| Trusting "it looks fine" in a screenshot | Also run the XML checklist in SKILL.md; pictures hide routing problems and can suggest ones that aren't there. |

## Building an "open in editor" link (only with a code tool)

If a code or analysis tool is available, a link can carry the whole diagram in the part after `#`, so nothing is uploaded:

1. Percent-encode the XML like JavaScript `encodeURIComponent` (Python: `urllib.parse.quote(xml, safe="!~*'()")`).
2. Compress with raw DEFLATE (level 9, no zlib header: `zlib.compressobj(9, zlib.DEFLATED, -15)`), then standard base64 (not URL-safe), with no newlines.
3. Make the JSON `{"type": "xml", "compressed": true, "data": "<base64>"}`.
4. Percent-encode the JSON fully and append it to `https://app.diagrams.net/?grid=0&pv=0&border=10&edit=_blank#create=`.

Never try this by hand: compression cannot be done reliably without running code. Without a code tool, use the paste or file route.
