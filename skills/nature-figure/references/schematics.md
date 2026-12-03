# Vector Schematics and AI-Assisted Graphical Abstracts

Two routes for figures that do not plot data. Neither needs the Python/R choice. Never invent components, flows, mechanisms or numbers the student did not supply.

## Part A. Vector schematic (method overview, pipeline, architecture, mechanism)

**SVG** (Scalable Vector Graphics) is a text file describing shapes and text. Because labels stay as live text, anyone can fix a typo later without redrawing, and sizes in the file are print sizes, so they can be checked. Claude can write the SVG code directly in chat; the student saves it as a `.svg` file and opens it in a browser, Inkscape (free) or Illustrator, or pastes it into a free online SVG viewer to look at it.

### 1. Write a brief and get it confirmed

Infer first, ask second: ask only what changes the structure and cannot be read from the material, **at most three points in one message**, each phrased as a guess plus the alternative ("I think the retriever is new in your paper, not an existing tool. Right?").

The brief states:

1. What the figure is: the system, its scope (whole system, one subsystem, one path), where it sits in the paper, single or double column.
2. Every component with its exact label, one clause on its job, its container, and a tag: **new** (the paper's contribution), existing, or external.
3. The main path as numbered steps ("from, to, what moves"), then secondary flows, marked as control, feedback or optional.
4. The one point the figure argues, and where the eye should start.
5. Layout and style intent, including whether a legend and step numbers are used.
6. Three to five assumptions to confirm, each with its source.
7. A caption draft that walks the numbered steps.

Labels match the paper's own terms. Never add a box or arrow the brief does not contain. Check the brief against the implementation, not only the draft text: for each component and edge, ask where the code, configuration or methods text does it, and under which condition (for example only in one ablation). An arrow or a label like "used for every design" is a claim; drop or rephrase it if the source does not support it, and tell the student.

### 2. Fix the canvas from the journal

For Nature: 89 mm (about 252 pt) single column or 183 mm (about 519 pt) double column; text 5–7 pt at final size; sans-serif (Arial or Helvetica); live, editable, non-outlined text. Draw at final size: `width` and `height` with units and a matching `viewBox`, so one drawing unit is one point.

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="252pt" height="180pt" viewBox="0 0 252 180"
     font-family="Arial, Helvetica, sans-serif" font-size="6">
```

### 3. Pick the arrangement by structure, not taste

| Content | Arrangement |
|---|---|
| Stages in order | left-to-right or top-down pipeline |
| Tiers or planes (control, execution, resources) | stacked layers, one container per tier |
| A hub and its workers | central node with fan-out |
| Cycle or feedback | loop with one dashed return edge |
| An agent that calls tools | the agent's own loop at the hub; tool modules as callees around it |
| Alternatives or before/after | side-by-side panels with identical structure |

Budget: about **13 labelled boxes** for a single column, about **20** for a double column. If the brief is heavier, merge boxes, show a repeated unit once with a `×N` mark, or split into two figures. Never shrink text below the journal floor to fit more.

### 4. Draw the SVG

- One group per component with a stable `id` (`n:orchestrator`, `e:submit`, `c:control-plane`) wrapping its shape and its `<text>`, so edits map back to the brief.
- Text stays `<text>`. No gradients, filters, drop shadows, scripts or external references; embed any bitmap as a data URI.
- Size each box from the label width plus padding (Arial at size s is roughly 0.5–0.55 × s per character on average), not by guessing.

### 5. Style rules

**Type**
- One family, at most three sizes, 5–7 pt; mathematics and code names in the same family (or a matching monospace, which reads a size larger).
- Bold only top-level group or layer names; box titles regular weight.
- All text in one dark ink; colour in text only where it carries a stated meaning.
- Each box: its name plus, where needed, one short line on its job. Move the rest to the caption.
- Multi-line text in narrow boxes ragged or centred; re-word rather than stretch a line.
- Do not use glyphs the font lacks; draw ellipses or arrows as shapes.
- Centre labels in boxes.

**Colour**
- White canvas; at most two saturated fills; **exactly one accent**, marking the paper's new component.
- Pale or grey fills for existing parts; white with a grey outline for external systems.
- Red only for errors, bottlenecks or a highlighted path.
- Dark text on pale fills, white text only on dark accents. Pair colour with a label, shape or line style.
- No rainbow fills, gradients, 3D or shadows.

**Lines and arrows**
- Every directed edge has an arrowhead; the main path is the heaviest line.
- Solid = always-flowing data or control. **Dashed carries exactly one meaning** per figure (feedback, or a group boundary, never both); use dotted for the other.
- Orthogonal routes for structure, curves only for feedback.
- Unconnected crossing lines cross plainly (a gap reads as a break); mark a real branch point with a small dot.
- Attach connectors at the middle of a side (or a third or quarter if taken); into a circle, aim at its centre.
- Straight connectors; **at most one bend**. Move boxes before adding bends.
- Never run a line along a box edge or another line; no line through a label; arrows end on a container boundary only if the whole group is the endpoint; keep arrowheads clear of dividers and titles.

**Structure**
- Nest at most three levels; a container is never darker than its children (outline-only is safe).
- Equal gaps; edges on a common grid; boxes with the same role share width and top/bottom edges across rows.
- Same internal order in every container of a kind.
- Container titles in the headroom above the first box.
- Repetition as `×N` or two offset boxes, not N copies.
- One arrangement direction; the main path moves steadily along it.

**Legend and numbering**
- A legend only if more than four fills, line styles or icons carry meaning that the caption cannot explain; place it within one box-width of what it decodes.
- Circled numbers at the upper-left of main-path edges, matching the caption's walkthrough.

**Agent and tool diagrams**
- Draw an AI agent as a loop (reason, call a tool, read the result) with the agent at the centre and a repeat mark, so it reads as many rounds.
- Tools are callees: calls leave the tool-call station; results, refusals and returned outputs come back to the observation station; group tools by module and connect each module once.
- Retrieval (a knowledge library, a search) is a tool call like the others, not a stage before the agent.
- Never chain the agent and its tools as pipeline stages; a fixed order inside one tool call may be a row inside that tool's box.
- Name the underlying model when the paper compares models or harnesses.

### 6. Check, look, fix (repeat after every revision)

1. **File check** (replaces the original automated SVG audit). Report each as PASS / WARN / FAIL:

| Check | Rule |
|---|---|
| Text size | every `<text>` font size, after any `transform` scaling and the viewBox-to-width scale, between 5 and 7 pt; below 5 FAIL |
| Canvas width | wider than the journal maximum FAIL; not 89 or 183 mm WARN |
| Off-canvas text | any text positioned outside the viewBox FAIL |
| Scripts or `foreignObject` | FAIL |
| Gradients or filters | WARN (remove) |
| External references (linked images, fonts, URLs) | FAIL; embed as data URI |
| No `<text>` at all | WARN (text was probably outlined) |

2. **Look at it** at final size (the student opens it on screen at 100% zoom or prints it; ask for a screenshot). The file check cannot see overlapping boxes, crossing arrows or a label touching a line.
3. **Walk the brief**: every component and flow present; main path reads in order; the new component is the accent; numbers match the caption.
4. Fix and repeat until the file check passes and every remaining warning is deliberate. After each revision, look again at the edited region for overlaps, clipped text, loose lines and arrows ending on the wrong box.

### Common failures

| Failure | Fix |
|---|---|
| Too many boxes for the column | Merge, show once with `×N`, or split |
| Several things in the accent colour | One accent: the new component |
| Dashed used for two meanings | Dotted or a solid frame for one of them |
| Text below the floor | Reduce content, never type |
| Arrow touching a title or crossing a label | Reroute or move the label |
| Decisions made silently | Record them as assumptions in the brief |
| Figure implies behaviour the system lacks | Check each component, edge and label against code or methods |
| Agent drawn as a pipeline stage | Draw its loop; tools as callees |
| Wide gaps in justified text | Re-word or set ragged |
| Gap at a crossing that reads as a break | Cross plainly |
| Connector winding around boxes | Move boxes; at most one bend |
| Constraints that cannot all hold | Say which conflict and ask which to keep |
| Layout described in words but read differently | Ask for a sketch or offer two arrangements |
| Grey labels, inconsistent box widths | One dark ink; shared widths and edges |

### Deliverables

The SVG code, how to export a PDF and PNG from it (Inkscape: File, Save As PDF; or print to PDF from a browser), the caption draft, the assumption list, one line on editing (element ids match the brief), and which fonts it uses. It stays a draft until the authors have reviewed the science.

The structure of this workflow (brief gate, final-size drawing, check loop) follows the approach of the MIT-licensed FigGenie project (https://github.com/Sleepy-Avacado/FigGenie), an independent project.

## Part B. AI-assisted graphical abstract

A **graphical abstract** is a single image summarizing a paper's main finding, shown with the paper online.

### Policy gate (first)

- Practitioner advice (for example a 22 July 2026 *Nature* Careers column, "How to use AI to make a graphical abstract in minutes", https://doi.org/10.1038/d41586-026-02072-9) is not journal policy and not permission to publish AI artwork.
- Before generating anything meant for submission, check the target journal's current rules on graphical abstracts, AI, image integrity, copyright and disclosure, and record the journal, URL and date (web search if available; otherwise ask the student).
- For Nature Portfolio journals (https://www.nature.com/nature-portfolio/editorial-policies/ai, recheck before each submission): assistive use can support expression or organization; interpretive or generative use requires human oversight, verification and transparent disclosure; opaque, unverifiable, confidentiality-breaching or judgement-replacing use is not permitted. A journal may be stricter.
- If clearance is unknown, label the output **"internal design draft — submission eligibility unverified"**. Keep "useful internally" and "eligible for submission" as separate decisions.

### 1. Communication target

1. The single sentence the reader should remember.
2. Figure type: mechanism, process, experimental setup, workflow, comparison, timeline, cycle or branching decision.
3. Audience and its vocabulary.
4. Evidence boundary: what the study shows, what is context, what must not be implied.
5. Details to leave out.

Never ask an image model to summarize a whole paper into a final image without this.

### 2. Visual brief

- Look at graphical abstracts from comparable papers for density, reading order and composition; learn the grammar, never copy artwork, icons or distinctive layouts.
- An explicit reading path: left-to-right, top-to-bottom, cycle, split comparison or fork.
- A limited, consistent, high-contrast, colour-accessible palette assigned by meaning; never colour alone.
- The strongest accent on the central causal step or main result; short labels planned before generating.
- One representative pathway rather than an exhaustive network; keep caveats in the legend or paper.

### 3. A bounded role for AI

Allowed: distilling the student's claims into candidate one-sentence messages; comparing vocabulary for different audiences; proposing compositions or label placements; checking contrast and colour accessibility; turning the student's own sketch into a draft layout or vectorization plan; brainstorming metaphors that will be scientifically reviewed.

Not allowed: inventing measurements, mechanisms, structures, clinical effects, citations, labels or evidence. Do not upload confidential manuscripts, peer-review material, sensitive data or unpublished images to a public AI service without authorization (from the supervisor or data owner).

### 4. Prompt written as a figure contract (works with any image tool the student may use)

```text
Purpose and audience:
One-sentence message:
Figure type and reading order:
Required entities and relationships:
Evidence boundary and forbidden implications:
Composition and focal element:
Palette, contrast and accessibility constraints:
Exact short labels:
Exclude: fabricated numbers, logos, decorative scientific objects, ...
Output role: concept draft
```

Generate several layout alternatives before polishing one. Fix the scientific structure first, then typography, colour and finish. Redraw critical text, arrows, chemical structures and quantitative marks with editable tools (for example as an SVG, Part A), because image models garble text.

### 5. Human scientific and publication QA

Check every element against the paper and data:

- entities, directions, causal links, scale, anatomy, chronology;
- every label, abbreviation, spelling, unit and symbol;
- no invented data, unsupported effects, misleading realism or decorative "evidence";
- readable hierarchy at final size; colour-blind-safe reading path;
- originality, licences, permissions, attribution, resemblance to existing art;
- journal eligibility, disclosure wording and legend treatment.

Keep a **provenance bundle**: the prompt, tool or model and version, date, rights to any reference images, all candidates, the chosen output, and a log of manual corrections. The human authors remain accountable for the final image.
