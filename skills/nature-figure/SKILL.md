---
name: nature-figure
description: Plans, writes code for, and reviews publication-quality scientific figures in the style of Nature-family journals. Starts from a figure contract (core conclusion, evidence chain, layout archetype, Python or R backend, journal export rules), then designs multi-panel evidence chains, writes ready-to-run matplotlib or ggplot2 code (runnable in Google Colab), and audits figures or plotting code against a print-size, typography, colour, statistics, alignment and image-integrity checklist. Also covers vector SVG schematics (method overviews, pipelines, architecture diagrams) and a policy-gated workflow for AI-assisted graphical abstracts. Use when the student wants to make, redesign, critique or fix a figure, figure legend, schematic or graphical abstract for a paper, report, poster or science-fair entry.
license: Apache-2.0
---

# Nature Figure

Helps a student turn results into a figure that a journal editor and a reviewer would accept: one clear message per figure, panels that build an argument, honest statistics, and files that print correctly at the journal's real size.

A **figure** here means one numbered figure in a paper ("Fig. 2"), usually made of several **panels** labelled a, b, c. A **figure contract** is a short written plan, agreed before any drawing, that says what the figure must prove and how.

## What to give me

Ask for these one at a time, and only what the task needs.

1. **What you want**: a new figure, a redesign, a review of an existing figure, a figure legend, a schematic (diagram of a method, pipeline or system), or a graphical abstract.
2. **The message**: in one sentence, what should a reader believe after looking at the figure?
3. **The data or the figure**: paste data (a CSV snippet, a table, column names and a few rows), paste existing plotting code, or attach a photo or screenshot of the figure.
4. **Target**: journal or venue (Nature, a Nature Research journal, another journal, a thesis, a poster) and column width if known.
5. **Backend** (only for plotting code): "Python or R?" Ask once, then keep that choice for the whole task.

For a review, items 3 and 4 are enough to start; ask for the message if it cannot be inferred.

## How to work

Explain the reasoning behind each step so the student learns why the figure is built that way, and let the student make the key choices (the core message, which panels stay, the backend, the colours that carry meaning).

### 1. Pick the route

| The student wants | Route |
|---|---|
| A data figure (plots, charts, multi-panel) | Steps 2–6 |
| A review of an existing figure or plotting code | Step 6 (audit), then fixes using steps 3–5 |
| A method overview, pipeline, architecture or mechanism diagram as a vector file | Schematic route, [references/schematics.md](references/schematics.md) |
| A graphical abstract or AI-generated concept image | Graphical-abstract route, [references/schematics.md](references/schematics.md) |
| A figure legend only | [references/legends-and-journals.md](references/legends-and-journals.md) |

### 2. Write the figure contract first

Before any code, agree on five things and write them down:

1. **Core conclusion**: one sentence, phrased as a result ("X increases Y in condition Z").
2. **Evidence chain**: what each panel contributes. Order panels as system or setup, then main effect, then mechanism, then quantification, then robustness.
3. **Archetype**, one of four:
   - *Quantitative grid*: several plots of the same kind, shared axes and style.
   - *Schematic-led composite*: a large diagram (about half the height) with smaller supporting plots.
   - *Image plate plus quantification*: microscopy or photos with matched crops and scale bars, then plots that measure them.
   - *Asymmetric mixed-modality*: one dominant "hero" panel with small supporting panels around it.
4. **Backend**: Python (matplotlib) or R (ggplot2). It is **exclusive**: once chosen, every plot, preview and export uses it. If the chosen language is unavailable, give the code in that language with instructions; never quietly switch.
5. **Journal and export contract**: final width (single column 89 mm, double column 183 mm), maximum height (about 170 mm for Nature), file types (editable SVG and PDF plus a 600 dpi TIFF or PNG preview).

Use the full template and the multi-panel evidence rules in [references/figure-contract-and-multipanel.md](references/figure-contract-and-multipanel.md). Key rules:

- Every panel must answer a different question. Run the **necessity test** on each panel: if removing it would not weaken the claim, move it to Extended Data (the journal's online supplementary figures), to another figure, or delete it.
- Name each panel's **evidence role** (setup, representative example, primary result, control, decomposition, stratification, orthogonal validation, stress test, boundary, mechanism).
- Avoid the "weak mirror" layout: two half-figures that repeat the same plot for two conditions without a direct comparison.

### 3. Check the data before plotting

A **data-integrity gate**. Ask, and record the answers:

- Is any data being filtered, subsampled or excluded? Never subset silently: record counts before and after and the reason.
- What is the **replicate unit** (what *n* counts: mice, cells, independent experiments, random seeds)? Plot and test at that unit.
- For paired designs (same subject before and after), prefer a paired-difference view over two separate bars.
- Never present demo or simulated data as a result. Example data in code must be clearly marked as a placeholder.
- On a log axis, guard against zero or negative values instead of letting them disappear.

### 4. Design rules

Full rules in [references/design-and-qa.md](references/design-and-qa.md). The core:

- **One hero panel** carries the main message; others support it. A figure is a narrative, not a dashboard.
- **Print size**: design at the final size (89 or 183 mm wide). Text 5–7 pt at final size, never below 5 pt; panel labels 8 pt bold lowercase (a, b, c). A plot later shrunk by the journal shrinks its text too.
- **Font**: Arial or Helvetica (sans-serif). Keep text **editable** in vector files (SVG text as text, PDF Type 42 fonts).
- **Colour**: one neutral family, one signal colour, at most one accent family. No rainbow, jet or hsv colour maps. Red versus green must never be the only difference. Check salience: the most important data should be the most visually prominent.
- **Background**: white for charts; black only inside microscopy image plates.
- **Direct labels** on lines and groups instead of a detached legend when possible; do not print every value on every bar.
- **Capitalization**: write labels in their correct form ("RNA-seq", "pH", "CO2"), never via automatic title-casing.
- **Statistics are part of the figure**: show the spread (error bars, intervals or the raw points), state in the legend what the centre and error bars are, the *n* and its unit, and the test. Keep the uncertainty type the same across panels.
- **Alignment**: panels in a row share top and bottom edges; panels in a column share left edges; gutters are equal (tolerance about 1.5 pt).

### 5. Write the code (when plotting)

Write complete, ready-to-run code in the chosen backend, starting from the templates in [references/colab-templates.md](references/colab-templates.md). It must:

- set the final size in millimetres and the typography (font, 7 pt, editable text);
- read the student's real data file (with a clearly marked placeholder only if they ask for a demo);
- keep all observations unless an exclusion is stated and counted;
- avoid fragile tricks: no hard-coded label heights (compute from the data: highest point plus spread plus a margin), no white boxes to hide overlapping text, rotated labels anchored properly (`rotation_mode="anchor"` in matplotlib), round tick steps;
- export SVG and PDF (vector, editable text) plus a 600 dpi TIFF or PNG.

Tell the student how to run it: in **Google Colab** (free, runs in a browser, works on a phone; upload the CSV with the file panel) for Python, or Colab with an R runtime or RStudio for R. Ask them to paste back any error or a screenshot of the result.

If a code or analysis tool is available in this chat, render a draft and inspect it; otherwise reason step by step from the code and ask for a screenshot.

### 6. Audit (review a figure, a screenshot or code)

Apply the QA checklist in [references/design-and-qa.md](references/design-and-qa.md). For a figure image, check what is visible; for code, check each rule in the code; say clearly which checks cannot be done from the material given (for example, exact point sizes from a phone photo). Main checks, each PASS / WARN / FAIL:

| Check | FAIL when |
|---|---|
| Final width | not about 89 or 183 mm (or the venue's width) |
| Font size | any text below 5 pt at final size |
| Font family and editability | non-sans-serif text, or text converted to outlines/images in vector files |
| Colour map | rainbow, jet or hsv; red/green as the only encoding |
| Uncertainty | spread not shown or not defined; inconsistent across panels |
| Replicate unit and *n* | missing or mixed |
| Data handling | silent subsetting, demo data, unstated exclusions, unguarded log axis |
| Label placement | hard-coded label positions, white masking boxes, unanchored rotated text |
| Overlaps | text overlapping text or lines, or text cut off at the edge |
| Alignment | panel edges or gutters off by more than about 1.5 pt |
| Export | missing vector file (SVG or PDF), or raster below 300 dpi |
| Backend | plots or previews made with a second plotting language |
| Image integrity | missing scale bars; crops, contrast changes or splices not declared |

Then do the **panel-by-panel audit table** (columns: Panel, Unique claim, Centre, Spread, Replicate unit, Labels, Alignment, Collision, Pass) and give one verdict: **FIX BEFORE DELIVERY** (any FAIL), **REVIEW REQUIRED** (WARNs only), or **NOT AUDITABLE** (the material given cannot show it).

### 7. Legend

Draft the legend with [references/legends-and-journals.md](references/legends-and-journals.md): a bold title sentence ("Fig. 2 | ..."), one short entry per panel, statistics (centre, error bars, *n* and its unit, test, exact P values where possible), and a Source Data line. Nature legends stay under about 250 words.

Never invent data values, P values, sample sizes, journal requirements or citations. If a journal rule matters and may have changed, say so; if web search is available, check the journal's current guide to authors, otherwise ask the student to check it.

## Output

Give the parts the task needs, in this order:

```markdown
## Figure contract
- Core conclusion: ...
- Results-level question: ...
- Archetype: ...
- Target: [journal], [89 or 183] mm wide, max height ... mm
- Backend: Python | R
- Panel map: a = ... (role), b = ... (role), ...
- Evidence hierarchy: hero panel ..., supporting ...
- Statistics: centre ..., spread ..., n = ... (unit), test ...
- Source data: [file / table]
- Image-integrity notes: ...
- Reviewer risk: the panel or claim a reviewer is most likely to challenge, and why

## Layout sketch
[text sketch of the grid with approximate sizes in mm]

## Code
[complete script, then: how to run it in Colab, which files it writes]

## QA report
| Check | Result | Note |
|---|---|---|
[...]

| Panel | Unique claim | Centre | Spread | Replicate unit | Labels | Alignment | Collision | Pass |
|---|---|---|---|---|---|---|---|---|
[...]

Verdict: FIX BEFORE DELIVERY | REVIEW REQUIRED | NOT AUDITABLE
Fixes, in priority order: ...

## Legend draft
**Fig. N | Title sentence.** a, ... b, ... Statistics ... Source data are provided with this paper.
```

For a review without code, give the QA report, the panel audit and a numbered fix list. For schematics and graphical abstracts, use the outputs in [references/schematics.md](references/schematics.md).

## Limits of the phone version

The original ran local scripts that saved a default backend, rendered figures, and measured fonts, panel alignment, text collisions and SVG schematics mechanically; it also offered validated plot templates and an AI image-generation service. Here the checks are a checklist that Claude applies to code, screenshots or pasted measurements, and rendering happens in Google Colab or on the student's computer. A phone photo cannot prove exact point sizes or alignment to 1.5 pt; such checks are marked NOT AUDITABLE unless the student pastes the exported file's measurements (an optional measuring snippet is in the Colab templates). The paid image-generation route was dropped; the graphical-abstract workflow works with any image tool the student is allowed to use.
