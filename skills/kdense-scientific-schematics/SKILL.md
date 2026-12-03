---
name: kdense-scientific-schematics
description: Drafts scientific diagrams (flowcharts such as CONSORT and PRISMA, neural network architectures, biological pathways, circuits, system and block diagrams) as Mermaid, SVG or Python plotting code, then reviews each draft against a five-part publication-quality rubric with document-type thresholds and at most two drafts. Use when a student needs a diagram for a report, poster, slides or paper, wants a figure description turned into a clear diagram, or wants a diagram they made or screenshot reviewed for accuracy, readability, accessibility and publication fit.
license: MIT
---

# Scientific Schematics and Diagrams

Helps a student turn a scientific idea (a study's participant flow, a model architecture, a signalling pathway, a circuit, a system) into a clear, accurate, accessible diagram, and checks it the way a careful reviewer would. Claude writes the diagram as code that the phone can render or that runs free in Google Colab, then reviews the rendered result with a fixed rubric.

## What to give me

- What the diagram must show: its type (flowchart, architecture, pathway, circuit, block diagram) and every component, count, label and connection, ideally from your source (paper, protocol, notes).
- Where it will be used: journal, conference, thesis, grant, preprint, report, poster or presentation. This sets the quality bar.
- Any style needs: layout direction, colours already used in your other figures, size (e.g. one journal column), required file format.
- Or, to have a diagram reviewed: a screenshot or image of it plus what it is meant to show.

Ask for missing details one at a time, starting with the list of components and connections, because a diagram can only be as accurate as its source.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (what to include or leave out, layout, colours, which draft to keep). Never invent components, counts, arrows or labels: every entity, number and relationship must come from the student's source; if something is missing, ask or mark it "[to confirm]". If a code or analysis tool is available in this chat, use it to render or check the diagram; otherwise give code the student can render (see [references/diagram_formats.md](references/diagram_formats.md)) and ask for a screenshot of the result.

### Workflow

1. **Collect a source-backed specification.** Write it as a short list: diagram type; components with exact labels; counts with units; each connection (from, to, meaning, label); grouping (layers, compartments, arms); layout direction. For trial flows reconcile the counts (screened = excluded + randomized, each arm's numbers add up). For CONSORT 2025, keep allocation, receipt of intervention, discontinuation, follow-up and the primary-outcome analysis set distinct, and do not turn a missing outcome into an automatic exclusion from intention-to-treat analysis. For PRISMA 2020, use the right template and keep records, reports and studies as distinct units.
2. **Choose the format** (details in [references/diagram_formats.md](references/diagram_formats.md)):
   - **Mermaid** text diagrams for flowcharts, pipelines, architectures and simple pathways (quick, editable, renders in many apps and editors).
   - **SVG** written directly when exact shapes, positions or a vector file are needed.
   - **Python in Colab** (Matplotlib for custom schematics, Schemdraw for circuits, Graphviz for large graphs) when the student needs PDF, SVG or a high-resolution PNG at a set size.
3. **Draft 1.** Apply the design rules below in the code itself: white background, sans-serif labels, Okabe-Ito colours with redundant encoding, explicit layout direction, generous spacing, no "Figure 1" text inside the image.
4. **Review the rendered draft** with the rubric below (from a screenshot or the rendered output; reviewing code alone cannot catch overlaps or clipped text, so say so if no rendering was seen). Score each criterion 0 to 2, total out of 10, list strengths and issues, give a verdict.
5. **Decide**:

   | Result | Action |
   |---|---|
   | Score at or above the threshold and verdict ACCEPTABLE | Stop; the student still checks every label and the science |
   | Below threshold, or NEEDS_IMPROVEMENT | Make draft 2 that fixes each listed issue, then review again |
   | No rendered view available | Keep the draft, mark quality "not verified", and tell the student what to look for |
   | After draft 2 | Stop either way (at most two drafts); keep the better draft, not automatically the latest |

6. **Finish** with a caption, the final checklist and how to export.

### Review rubric (0 to 2 points each)

1. **Scientific accuracy**: correct concepts, notation and symbols; relationships and directions as in the source; nothing invented or missing.
2. **Clarity and readability**: understandable at a glance; clear visual hierarchy; nothing ambiguous.
3. **Label quality**: every important element labelled; labels spelled correctly and readable at final size; consistent style.
4. **Layout and composition**: logical flow (top-to-bottom or left-to-right); balanced spacing; no overlapping elements; arrows meet their targets.
5. **Professional appearance**: clean lines and shapes; appropriate colours and contrast; publication-ready.

Thresholds by document type (local heuristics, not publisher acceptance criteria):

| Document type | Threshold |
|---|---|
| journal | 8.5 |
| conference, thesis, grant | 8.0 |
| preprint, report, default | 7.5 |
| poster | 7.0 |
| presentation | 6.5 |

A rubric score is advisory: it can miss wrong counts, topology or labels, and it does not establish scientific validity, CONSORT or PRISMA compliance, accessibility conformance, or that a venue accepts the figure. Full rubric wording, the review record and worked examples are in [references/review_and_examples.md](references/review_and_examples.md).

### Design rules (put them in the diagram, then verify)

- Clean white or light background, high contrast, sharp lines, adequate spacing.
- Sans-serif fonts (Arial or Helvetica style), consistent sizes, at least about 7 to 8 pt at final print size (10 pt or more for main labels), horizontal text.
- Colour-blind-friendly Okabe-Ito palette, limited to 3 to 5 colours, always with a second cue (shape, line style, pattern or a direct label); must still read in grayscale. Dark text on light fills; on Okabe-Ito blue use white text.
- Units, legends and scale bars where relevant; standard notation.
- No figure numbers or captions inside the image; the caption goes in the document.
- One figure, one message: split crowded diagrams into panels (A, B, C) or an overview plus details.

More detail (file formats, resolution arithmetic, typography, line weights, contrast targets, venue rules, quality checklist) is in [references/best_practices.md](references/best_practices.md).

### Troubleshooting

- **Overlapping or crowded elements, arrows missing targets**: name the layout ("vertical flow, one box per row"), shorten labels, move details into the caption, split into panels.
- **Content wrong or missing**: go back to the specification list; every component and count must be named there.
- **Misspelled or wrong labels**: read every label against the source; this is the most common error in any diagram.
- **Score seems too low**: read the issues first; they are usually specific and fair. The threshold, not the score alone, decides whether a second draft is made.

## Output

1. The specification list (components, counts, connections, layout), with anything unconfirmed marked.
2. The diagram code in a fenced block (Mermaid, SVG or a Colab cell), plus how to render or export it.
3. The review record:

```markdown
## Diagram review — draft N of at most 2
Document type: ... (threshold X/10) | Reviewed from: rendered screenshot / code only
Scores: accuracy _/2, clarity _/2, labels _/2, layout _/2, appearance _/2 = _/10
Strengths: ...
Issues: ...
Verdict: ACCEPTABLE / NEEDS_IMPROVEMENT / NOT VERIFIED (no rendering seen)
Next step: ...
```

4. A caption that names the diagram type, spells out every abbreviation, explains symbols, colours and line styles, and gives sample sizes where relevant.
5. The final checklist from [references/best_practices.md](references/best_practices.md) for the student to tick.

## Limits of the phone version

The original sent the student's description to a paid image-generation model and a second vision model for scoring, through an online API that needed an account key, and returned only a PNG. This version replaces that with diagrams written as Mermaid, SVG or Colab code (which gives editable vector output) and Claude's own review using the same rubric, thresholds and two-draft limit. Claude cannot see how code renders unless a tool renders it or the student sends a screenshot, so overlaps and clipped text need that screenshot to be checked. Photorealistic or illustrated artwork is out of scope.
