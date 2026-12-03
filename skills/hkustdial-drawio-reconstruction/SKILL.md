---
name: hkustdial-drawio-reconstruction
description: Reconstructs a reference image of a diagram, research figure, architecture diagram, slide or UI screenshot into an editable Draw.io (.drawio) file, putting visual fidelity to the reference first and editability second - native Draw.io elements for text and structure, SVG only for simple icons that truly match, and image crops for complex visuals - then audits the result item by item against the reference. Use when the student wants a figure or diagram image turned into an editable Draw.io diagram, or wants an existing Draw.io reconstruction checked or fixed.
license: MIT
---

# Draw.io Diagram Reconstruction

Turns a picture of a diagram (for example a figure from a paper, or a slide) into an editable Draw.io file that looks as close as possible to the original. The file opens in the free diagrams.net web app, which works in a phone browser with nothing installed.

**Fidelity contract.** The main goal is that the result *looks like the reference*. Editability comes second. A generic icon, generic curve, guessed font size, approximate panel or approximate background is a defect when the reference has a specific style. "It opens" or "it has the same meaning" is not success; only a visual comparison with the reference is.

Terms, explained once:
- **Draw.io XML**: the text format of a `.drawio` file. Each shape, text box or arrow is a `mxCell` with a position and size (`mxGeometry`) and a `style`.
- **Native element**: a shape, text box or connector drawn by Draw.io itself (fully editable).
- **SVG**: a vector drawing (made of lines and curves) embedded as an image.
- **Crop**: a rectangle cut out of the reference image and embedded as a picture (PNG).

## What to give me

- The reference image: attach a screenshot or photo of the diagram (a straight, high-resolution screenshot works best).
- Optional: an existing `.drawio` file (attach or paste the XML) to fix, or a screenshot with red boxes marking problems.
- Optional: a "style reference" diagram you have already approved, whose fonts and spacing should be reused.
- Whether you need everything as vectors (fully editable) or whether picture crops are acceptable for complex artwork.

I ask for missing items one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (crop vs redraw for borderline items, any wording changes).

Scope rules:
- Work only on the diagram(s) the student named. Do not "improve" related diagrams. If the target is unclear, ask.
- **Never silently rewrite the student's content.** Separate *layout-only refinement* (bigger fonts, resized boxes, spacing, alignment, line breaks without changing words) from *content compression* (shortening sentences, removing details, rewording labels). Ask permission before any content compression.

### Step 1: Inventory every visible element

Before drawing anything, list every visible region and element in a table (template in [references/drawio-reference.md](references/drawio-reference.md)):
- canvas size, background, grid, texture, gradients, shadows, page boundary
- title, subtitle, section headers, footer, page number
- panels, cards, containers, dividers, badges, numbered markers
- every text block and label
- every icon, artwork, screenshot, logo, chart, thumbnail or decoration
- every arrow, curve, connector, loop, bracket, dashed path and arrowhead
- the spacing relationships that define the layout

Each item gets: `id`, approximate region (x, y, width, height in image pixels), description, chosen medium (native / SVG / crop / cleanup), style notes (colour as hex, stroke, font, size, shadow, curve shape, padding), and status (pending / done / needs-fix / accepted). Show the inventory to the student before building.

### Step 2: Extract style tokens

- **Typography** for each text role (main title, subtitle, section titles, card titles, card bodies, labels/chips, footer, icon labels): approximate font size, weight, colour, line height, alignment and the box it must fit in.
- **Colours**: background, panel fills and borders, arrow colours.
- **Arrows**: for each arrow or curve: source and target, start/end anchors, direction, line type (solid, dashed, dotted, curved, loop), stroke width and colour, arrowhead type and size, bend points and corner radius, whether it passes in front of or behind panels, and its role (workflow step, feedback loop, callout, decoration).
- **Icons**: a role-to-symbol map (e.g. "Memory → database cylinder", "Verification → shield with check").

### Step 3: Choose the medium for each item

1. **Text and structure → native Draw.io elements**: text, headings, labels, chips, callouts, boxes, panels, dividers, simple tables and charts, badges, structural connectors that native geometry can match, repeated layout.
2. **Distinctive or complex visuals → crop** (unless the student explicitly needs vectors): detailed icons, style-specific icon families, illustrations, scenes and visual metaphors (icebergs, people, rooms, dashboards, lab scenes), real UI screenshots, people and cartoon characters, dense mini-diagrams, anything that would need many paths, gradients or masks.
3. **Simple clean icons → SVG or native**, only if the SVG can match the reference's shape, stroke width, proportions, fill and family: simple outline or fill, 1–2 main colours, no essential texture or dense detail.
4. **Semantically right but visually generic SVG → not allowed.** A database, chart, document, brain, robot, phone, lightbulb, beaker, monitor icon still needs a shape and style check against the reference. Use a crop or draw a closer SVG.
5. **Blurry or contaminated crop** → fix the crop first; switch to SVG only if the item is simple and the SVG is a closer match.
6. **Background seams around a crop** → transparent PNG, or set the containing panel to the crop's background colour, or put the crop on a same-colour block.
7. **Neither crop nor SVG acceptable** → mark the item `needs-fix`; never substitute a poor drawing silently.

Icon discipline: do not copy one icon and only change its position or label; keep stroke width, colour, proportions and size consistent with the reference; repeated identical icons are only allowed if the reference itself repeats the same symbol.

Arrow implementation order: (1) native connectors where they match; (2) SVG paths for braces, curved or loop arrows, rounded return paths and decorative arrows native connectors cannot match; (3) crops only for very specific decorative marks. Large loop arrows and dashed feedback curves must follow the reference path, not a generic connector.

### Step 4: Handle crops on a phone

Crop rules: crop around the foreground artwork (not the whole region), start from a rough region, find the artwork's bounding box, then add modest safe padding (about 7% of its size) that keeps full strokes, arrowheads, shadows and anti-aliasing. Exclude neighbouring bullets, labels, title rules, card borders and divider lines. Artwork touching the crop edge, a clipped stroke or a cut-off arrowhead is a blocking defect.

How the crop gets into the file:
- **If a code or analysis tool is available** and can read the attached image: crop it there (Pillow), following the rules above: estimate the background colour, find foreground pixels within the region, take the bounding box of the target component, pad, show the candidate crops to the student, then embed the chosen one as a base64 `data:image/png` image in the cell style.
- **Otherwise**: put a correctly sized placeholder cell (`id` like `crop_<name>`, dashed border, label "insert crop: <description>") at the exact position, and give the student precise instructions: crop that region in their phone's photo editor, then in diagrams.net select the placeholder and replace it via Edit Image or insert the image at the same position and size. List the coordinates for each crop.

### Step 5: Build the Draw.io XML

Write the full `.drawio` XML (skeleton and style snippets in [references/drawio-reference.md](references/drawio-reference.md)):
- Page size equal to the reference image size in pixels, so coordinates match.
- Meaningful `id`s (e.g. `title`, `panel_left`, `card2_title`, `arrow_input_to_model`), in drawing order (background first).
- Native text in text cells with `whiteSpace=wrap;html=1`, explicit `fontSize`, `fontFamily`, `fontColor`, `fontStyle`.
- Treat every text change as a box-model change: text → text box → card or row → containing panel → neighbouring layout. If a font grows, the boxes containing it grow too.

If the app can create files, offer the result as a downloadable `.drawio` file; otherwise give it in one fenced `xml` block. To open: in diagrams.net, Extras → Edit Diagram, paste the XML (or open the downloaded file).

### Step 6: Technical check (in the chat)

Run the checklist in [references/drawio-reference.md](references/drawio-reference.md) on the XML, which mirrors the original checker: valid XML; every shape inside the page; children inside their containers; text boxes tall enough for their text (estimate below); no duplicate image payloads in icon groups unless the reference repeats them; SVG data URLs with `#` encoded as `%23`; no complex visual drawn as SVG without a reason; no raw HTML font markup leaking into labels.

Text-fit estimate: characters per line ≈ box width ÷ (fontSize × 0.58); count wrapped lines; required height ≈ lines × fontSize × 1.12 + 6. If the box is shorter, enlarge it (and its parents). If a code tool is available, run these checks there; otherwise apply them by reading the XML.

Passing the technical check never means the diagram is finished.

### Step 7: Visual audit against the reference

Ask the student to open the file in diagrams.net and send a screenshot or exported PNG (File → Export as → PNG). Compare it with the reference at full size, item by item through the inventory. Blocking defects:
- missing visible element; generic substitute icon; wrong icon style, stroke, scale or detail
- wrong curve, loop, dashed path, arrow route, arrowhead or layering
- wrong font size, weight, line break, colour or alignment
- text overlap, clipping, touching borders, or wrapping not in the reference
- wrong panel or card size, corner radius, shadow, border or spacing
- background mismatch, missing gradient, grid or texture, wrong page boundary
- crop seam, blur, halo, bad transparency, wrong crop boundary, neighbouring content inside a crop
- any item still `needs-fix`

If any item fails, fix it and repeat. Do not present the diagram as finished until every inventory item is accepted or explicitly reported as unresolved. Without a rendered screenshot, say clearly that the visual audit is still pending.

### Special inputs

- **Approved style reference**: if a `.drawio` is given, read real geometry from it: font sizes by role, card width/height ratios, text box heights, icon sizes, padding. Apply those to the target before any subjective adjustment; keep the target's wording. If its page size is out of date but the content is right, use the content bounding box.
- **Redline feedback** (screenshot with red boxes): each marked region is a blocking defect. Fix containment, clipping, overflow, wrong crop, wrong icon style, wrong arrow path and typography there first, keeping the student's text and manual edits. If a red box marks an illustration, consider replacing an SVG with a crop.
- **Several images**: list them first (input name → output `<stem>.drawio`, plus an audit table per image), never overwrite an existing output (use `<stem>-v2`), then process one image at a time with the full workflow. Batch mode never lowers the quality bar. End with completed, skipped, failed and needs-review entries.

## Output

1. The inventory table with final statuses.
2. The `.drawio` XML (fenced block or downloadable file) and how to open it.
3. Technical check results.
4. A short summary: which major visuals are native, SVG or crops (or crop placeholders), the visual-audit status, and any remaining points for manual review.

## Limits of the phone version

- The original exported PNG previews with the Draw.io desktop command line, ran a Python checker and a crop-assist script (Pillow), and managed batches with a manifest and parallel workers. Here the XML is written in the chat, checks are applied by reading the XML (or with a code tool if available), crops are made with a code tool or by the student in their photo editor, and the student renders the preview in the diagrams.net web app for the visual audit.
- Repairing crop backgrounds with image-editing or image-generation tools is only possible if such a tool is available in the chat.
