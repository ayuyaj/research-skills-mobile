# Draw.io reconstruction reference

## Inventory / audit table

```markdown
# Audit: <image name>  (reference size: <W> × <H> px)

| id | Region (x, y, w, h) | Content / visual | Medium | Style notes | Status |
|---|---|---|---|---|---|
| background | 0,0,1672,941 | off-white page, no grid | native | #fdfdfd | done |
| title | 520,20,640,48 | "System Overview" | native | Arial 31 bold #061052, centred | done |
| panel_left | 40,120,360,620 | rounded card with shadow | native | fill #f7fcff, stroke #78a8ff 1.6, arc 8 | accepted |
| icon_db | 80,180,64,64 | blue database cylinder, gradient | crop | keep shading; transparent bg | needs-fix |
| arrow_src_to_orch | 394,299 → 459,299 | solid arrow | native | #07113D 3.2, block head size 8 | done |

## Typography
| Role | Size | Weight | Colour | Align | Line height |
|---|---|---|---|---|---|

## Arrows
| id | From → to | Anchors | Type | Stroke / colour | Head | Bends | Layer | Role |
|---|---|---|---|---|---|---|---|---|

## Icon map
| Role | Reference symbol | Medium | Note |
|---|---|---|---|

## Open issues
- <item id>: <defect> → <planned fix>
```

Statuses: `pending` → `done` (built) → `accepted` (passed visual audit), or `needs-fix`.

## Minimal file skeleton

```xml
<mxfile host="app.diagrams.net">
  <diagram id="fig1" name="fig1">
    <mxGraphModel grid="0" page="1" pageScale="1" pageWidth="1672" pageHeight="941" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- background first, then panels, then contents, arrows last unless they pass behind panels -->
        <mxCell id="background" value="" vertex="1" parent="1"
          style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fdfdfd;strokeColor=none;">
          <mxGeometry x="0" y="0" width="1672" height="941" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Set `pageWidth`/`pageHeight` to the reference image size so pixel coordinates from the inventory can be used directly.

## Style snippets

Text (no box):
```
text;html=1;strokeColor=none;fillColor=none;whiteSpace=wrap;rounded=0;align=center;verticalAlign=middle;fontFamily=Arial;fontSize=24;fontColor=#061052;fontStyle=1;spacing=0;
```
`fontStyle`: 0 normal, 1 bold, 2 italic, 4 underline (add values to combine, e.g. 3 = bold italic).

Rounded card with shadow:
```
rounded=1;whiteSpace=wrap;html=1;arcSize=8;fillColor=#f7fcff;strokeColor=#78a8ff;strokeWidth=1.6;shadow=1;
```

Gradient panel: add `gradientColor=#e6f0ff;gradientDirection=south;`. Dashed border: `dashed=1;dashPattern=6 4;`.

Free arrow (edge with points):
```xml
<mxCell id="arrow_a_to_b" value="" edge="1" parent="1"
  style="html=1;strokeColor=#07113D;strokeWidth=3.2;rounded=0;endArrow=block;endFill=1;endSize=8;startArrow=none;">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="394" y="299" as="sourcePoint" />
    <mxPoint x="459" y="299" as="targetPoint" />
    <Array as="points"><mxPoint x="430" y="260" /></Array>
  </mxGeometry>
</mxCell>
```
Connected arrow: use `source="<cell id>" target="<cell id>"` and `edgeStyle=orthogonalEdgeStyle;rounded=1;` for right-angle routes with rounded corners; `curved=1;` for smooth curves through the points. Double-headed: `startArrow=block;startFill=1;startSize=8;`.

Embedded PNG crop:
```
shape=image;imageAspect=0;aspect=fixed;verticalLabelPosition=bottom;verticalAlign=top;image=data:image/png,<base64 data>;
```
(Draw.io uses `data:image/png,` followed by base64 without `;base64` inside the style string, because `;` separates style keys.)

Embedded SVG icon: `shape=image;image=data:image/svg+xml,<base64 or URL-encoded SVG>;` If URL-encoded, every `#` in colours must be written `%23`.

Crop placeholder (no code tool):
```
rounded=0;whiteSpace=wrap;html=1;dashed=1;fillColor=none;strokeColor=#ff0000;fontColor=#ff0000;fontSize=10;
```
with `value="insert crop: blue database icon (80,180,64,64)"`.

## Technical checklist (mirrors the original checker)

Report counts first: cells, vertices (shapes/text), edges (arrows), image/SVG cells, text cells. Then:

| # | Check | Pass rule |
|---|---|---|
| 1 | XML validity | Well-formed; every `mxCell` has a unique `id`; every `parent` exists; `0` and `1` root cells present |
| 2 | Page containment | If the content fits the page size, every shape lies inside (0, 0, pageWidth, pageHeight) within 2 px. If content is larger than the page, note that the page size is out of date and skip this check |
| 3 | Container containment | Children (titles, bodies, icons, numbers, step arrows) lie inside their panel or row within 1–2 px |
| 4 | Text fit | For each wrapped text box: chars per line = max(5, ⌊width ÷ (fontSize × 0.58)⌋); wrap words into lines (explicit line breaks count); required height = lines × fontSize × 1.12 + 6; fail if height + 1 < required |
| 5 | Duplicate icons | Within a group of icons (evidence icons, strip icons, workflow-step icons, outcome-row icons), no two cells share the same image payload, unless the reference repeats that symbol |
| 6 | SVG encoding | No raw `#` inside a `data:image/svg+xml` URL-encoded payload; use `%23` |
| 7 | Complex visual as SVG | Cells whose id or label suggests iceberg, character, mascot, scene, illustration, artwork, monitor, dashboard, lab, robot arm, metaphor should be crops, not SVG, unless vectors were requested |
| 8 | HTML leaks | No escaped markup such as `&lt;font` or `font style` visible in a label |

Any failure in checks 2–8 is a blocking defect, not a warning. Passing all checks still requires the visual audit.

## Crop procedure with a code tool (Pillow)

1. Load the reference; estimate the background colour as the median of the region's border pixels.
2. Mark foreground pixels whose colour distance from the background exceeds a threshold (about 26 on a 0–255 RGB scale).
3. Find connected groups of foreground pixels; drop tiny specks; drop groups inside exclusion boxes (neighbouring text, bullets, rules, borders).
4. Start from the group nearest the target point and add nearby groups (small gaps) to get the artwork's bounding box.
5. Expand by about 7% padding, clamped to the image and to exclusion boxes.
6. Save 2–3 candidates (tight, padded, transparent-background) and show them to the student; the student picks one.
7. Check the chosen crop for clipped strokes, halos and seams before embedding.
