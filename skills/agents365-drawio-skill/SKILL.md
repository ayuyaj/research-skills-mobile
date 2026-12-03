---
name: agents365-drawio-skill
description: Creates and edits editable draw.io (diagrams.net) diagrams by writing .drawio XML the student can open in a phone browser, covering flowcharts, cross-functional swimlanes, architecture, UML class and sequence, ER, BPMN, network, C4 and ML model figures, with a Mermaid fallback. Also checks, fixes, restyles and reviews diagram XML the student pastes, and turns a photo of a sketch into an editable diagram. Use when the student asks for a draw.io or diagrams.net diagram or any editable diagram; plain Mermaid is enough when the diagram only needs to show in a chat or a Markdown file.
license: MIT
---

# Draw.io Diagram Studio

Helps a student make diagrams they can still edit later (flowcharts, process maps, system diagrams, model figures for a project), not flat pictures. Claude writes the diagram as draw.io XML (a text format that describes every box, arrow and label), and the student opens it for free in diagrams.net in a phone browser.

## What to give me

- **What the diagram should show:** the steps, parts or components, and how they connect. A list of the boxes and arrows with verbs ("the sensor sends readings to the microcontroller") gives the best result.
- Optionally: who it is for (a class poster, a report, a presentation), a style (plain, colour-blind safe, hand-drawn, dark), and the diagram type if known.
- Or something to convert: a photo of a whiteboard or hand sketch, a screenshot of an old diagram, pasted code, a database schema (`CREATE TABLE …`), or existing .drawio XML to fix, restyle or review.

If a missing choice would change the result a lot, ask about it, one question at a time. Otherwise pick sensible defaults and say what you chose.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (what to include, layout direction, style).

### 1. Understand the request

Infer the diagram type, the audience and the scope. Use only the components and relationships the student gave or that come from their material. Never invent parts of a system and present them as fact. If you add a suggested element, label it as a suggestion.

### 2. Choose the route

| Request | Route |
| --- | --- |
| Diagram from a description that needs precise styling, swimlanes, icons or exact positions | Read [references/diagram-types.md](references/diagram-types.md), then [references/xml-authoring.md](references/xml-authoring.md), and write XML |
| Standard flowchart, mind map, timeline, Gantt, state or pie chart with no special styling | Write Mermaid (see [references/mermaid.md](references/mermaid.md)); the student can insert it into draw.io as native shapes |
| Large graph (about 15+ nodes) | Do not hand-place every node. Use a layered layout plan (Step 3), or write Mermaid and let draw.io lay it out, or ask the student to use Arrange > Layout in the editor |
| Pasted code or database schema | Read the code yourself and extract the real parts and links (for SQL: one table per `CREATE TABLE`, primary and foreign keys marked, crow's-foot edges for foreign keys). Say which links you read directly and which you inferred |
| Photo, whiteboard sketch or old image | Follow "From an image" in [references/shapes-and-styles.md](references/shapes-and-styles.md) |
| A shape, icon or style preset | Read [references/shapes-and-styles.md](references/shapes-and-styles.md). Never guess an icon's `shape=mxgraph.*` name |
| Existing XML to check, fix, restyle or review | Apply the checklist in Step 5, then edit only the cells that need changing |

### 3. Plan the layout before writing coordinates

- Pick a direction: top-to-bottom (TB) for flows and hierarchies, left-to-right (LR) for timelines and lanes.
- Put nodes on a grid of rows and columns. Group related nodes in the same row or column, or in a container (a box that holds other shapes).
- Spacing grows with size: up to 5 nodes, 200 px across and 150 px down; 6 to 10 nodes, 280 and 200; more than 10, 350 and 250. Leave an extra empty corridor of about 80 px between rows and columns for arrows.
- Put the most-connected "hub" node in the centre so arrows spread outward.
- Snap every x, y, width and height to a multiple of 10.
- Trace each arrow in your head. If it would cross an unrelated shape, move a shape or add waypoints (bend points).

### 4. Apply style

If the student named a style, use that preset from [references/shapes-and-styles.md](references/shapes-and-styles.md); otherwise use the default palette in [references/xml-authoring.md](references/xml-authoring.md). Diagram-type conventions (e.g. ER tables) set the shapes; the style preset sets colours, fonts and arrows on top. When 3 or more colours carry meaning, add a legend built only from the roles actually used.

### 5. Write the XML, then check it

Write the full file in one ```xml code block. Then run this checklist on your own output (and on any XML the student pastes). Fix every error before showing it. Fix warnings unless there is a reason not to, and mention any you leave.

**Errors (the file will break or render wrongly):**

- [ ] The XML is well-formed: every tag closed, attribute values quoted, `&`, `<`, `>` and `"` inside values written as `&amp;` `&lt;` `&gt;` `&quot;`, and no `--` inside `<!-- comments -->`.
- [ ] Each page has `<mxGraphModel><root>` with the two root cells `id="0"` and `id="1" parent="0"`.
- [ ] Every cell id is unique, and no shape or arrow uses id `0` or `1`.
- [ ] Every `parent` points to a cell that exists.
- [ ] Every arrow's `source` and `target` point to cells that exist.
- [ ] Every shape (`vertex="1"`) has an `<mxGeometry>` with numeric x, y, width and height.
- [ ] Every arrow (`edge="1"`) is written in expanded form with `<mxGeometry relative="1" as="geometry" />` inside it. A self-closing arrow cell does not render.
- [ ] Geometry uses the attribute `as="geometry"` (not `as_` or anything else).
- [ ] Line breaks in labels are `&#xa;`, not `\n`.

**Warnings (it renders, but reads badly):**

- [ ] Widths and heights are positive; no shape has a negative x or y.
- [ ] Coordinates are multiples of 10.
- [ ] No two shapes in the same container overlap (containers may wrap their children).
- [ ] Every decision diamond has at least two outgoing arrows to different targets, and each is labelled (Yes/No).
- [ ] Arrows with waypoints do not pass through a shape they don't connect to, and do not cross each other.
- [ ] A shape with 2 or more arrows on one side has its exit/entry points spread out (e.g. 0.25, 0.5, 0.75).
- [ ] The last straight bit of each arrow before its target is at least 20 px, so the arrowhead does not sit on a bend.
- [ ] Long arrow labels are moved off the line into empty space; only short labels (Yes/No) sit on the line.

To compare two layouts of the same diagram, count problems with this score (lower is better): 20 × arrows through shapes + 10 × arrow crossings + 5 × overlaps.

### 6. Hand it over and help the student open it

Give the XML, then these steps (menu names can vary slightly between versions; on a small screen the menus may sit behind a menu button):

1. **Paste route:** open app.diagrams.net in the phone browser, choose a blank diagram, open **Extras > Edit Diagram**, select all the text there, paste the XML over it and tap **OK**.
2. **File route:** if this app can create files, also offer a `diagram.drawio` file. The student opens it with **File > Open from > Device**, or adds it to an open diagram with **File > Import from > Device**.
3. **Link route:** only if a code or analysis tool is available in this chat, build a link that opens the diagram straight in the editor (the method is in [references/xml-authoring.md](references/xml-authoring.md)). Very large diagrams make links too long, so use the paste route for them.

To get an image, the student uses **File > Export as > PNG, SVG or PDF** and ticks **Include a copy of my diagram**, so the exported image can be opened and edited again later.

### 7. Look at the result and refine

Ask the student for a screenshot of the opened diagram. Check it for overlapping shapes, cut-off labels, arrows not attached to shapes, arrows running through shapes, stacked arrows and unreadable text. Seeing a picture is not fully reliable for arrow routes: confirm each fix against the XML checklist too. Make targeted edits: for a small change, change only the matching cells and keep the student's positions and colours; for a change of direction or layout, re-plan the whole page. Do at most two rounds of fixes on your own; after about five rounds in total, suggest the student fine-tune by hand in the editor (dragging is quicker there).

### Review or question an existing diagram

When the student pastes diagram XML and asks "what does this show?" or "is this right?":

1. List the shapes (with their labels) and the arrows as "A → B (label)".
2. Answer path questions ("can data get from X to Y?") by following the arrows.
3. Point out: orphans (shapes with no arrows), cycles (loops of dependencies), dead-end decisions, unlabelled decision branches, missing legend, and colours that are hard to tell apart. For system diagrams, also flag a database reachable straight from the internet, external services with no timeout or protocol noted, and a single shape everything depends on (a single point of failure).
4. If the student asks "what if X fails?", follow outgoing dependencies from X, colour X red (`#f8cecc`/`#b85450`) and everything reachable from it amber (`#ffe6cc`/`#d79b00`), and stop at arrows the student says isolate failures.

Present these as review prompts based on the drawing, not facts about the real system. Never put passwords, keys or private data in labels.

## Output

1. One line saying what you made: type, direction, style, number of shapes.
2. The diagram in one ```xml block (or ```mermaid for the Mermaid route).
3. The checklist result: "Checked: 0 errors, N warnings" with any warning you left and why.
4. The steps to open it (Step 6), and an offer of a .drawio file if the app can create files.
5. For conversions from code, a schema or a photo: a short note of what was read directly and what was inferred or uncertain.

For a quick preview inside the chat, you may add a Mermaid version of the same structure.

## Limits of the phone version

The original ran Python scripts and the draw.io desktop program on a computer: it exported PNG/SVG/PDF itself, checked the file with a validator, laid out large graphs automatically with Graphviz, searched an index of 10,000 official shapes, imported code, Terraform, Kubernetes and API schemas, and ran architecture tests, CI gates, diffs and animated or HTML walkthroughs. Here Claude writes and checks the XML by hand with the checklist above, the student exports from diagrams.net in their browser, large layouts rely on draw.io's own Arrange > Layout or Mermaid, and vendor icons come from draw.io's shape search in the editor instead of a bundled index.
