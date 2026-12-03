---
name: wentorai-scientific-illustration
description: Guides the design of graphical abstracts, schematic diagrams, workflow and pipeline figures, and system architecture diagrams for research, with composition rules, colour-blind-safe colour choices and journal export requirements. Produces diagrams directly in the chat as Mermaid or text layouts, plus ready-to-use draw.io XML or Python (matplotlib) code the student can open or run in a browser. Use when the student needs a graphical abstract, a method or workflow diagram, an architecture figure, a schematic for a poster or report, or wants a figure checked for clarity and accessibility.
license: MIT
---

# Scientific Illustration Guide

Helps a student plan and make clear, professional scientific figures: graphical abstracts (one image that summarises a whole study), schematic diagrams, workflow figures and architecture diagrams. It works out the layout with the student, draws a draft in the chat, and gives code or files they can finish in free browser tools.

## What to give me

- What the figure is for: graphical abstract, method or workflow diagram, system architecture, poster figure, or a figure to review.
- The content: the steps, parts or findings to show (a short list, notes, or the abstract of the paper or report).
- Where it will go (journal, school report, poster, slides) and any size or format rules the student has been given.
- Optionally, a photo or screenshot of a sketch or an existing figure to improve.

Ask one question at a time, starting with what the figure is for.

## How to work

Explain the reasoning behind each design choice so the student learns the principles, and let the student choose the layout, the tool and the final wording.

1. **Find the story.** Ask: what is the one thing a reader should understand in 5 seconds? For a graphical abstract this is usually the main finding; for a workflow, the order of steps.
2. **Choose the structure.** Most research figures follow `[Input / problem] → [Method / process] → [Output / finding]`, flowing left to right or top to bottom.
3. **Draft in the chat.** Draw a first version as a Mermaid diagram (a simple text language that the Claude app can display as a diagram) or a plain-text box layout in a code block. Revise it with the student until the content and order are right.
4. **Apply the composition and colour rules** below, and list any rule the draft breaks.
5. **Pick the production tool** (see "Choosing a tool") and give the student the matching output: draw.io XML, Python code for Google Colab, or step-by-step instructions for another tool. If the app can create files, offer an SVG directly.
6. **Check export requirements** for where the figure will be used.

Never invent data for a figure. Numbers shown in a diagram (sample sizes, results) must come from the student's material; otherwise use clearly marked placeholders such as `N = ?`.

### Graphical abstract composition rules

```
Layout guidelines for graphical abstracts:
  - Dimensions: typically 500x300 px to 1200x800 px (check the journal's specification)
  - Flow direction: left-to-right or top-to-bottom
  - At most 5-7 visual elements
  - Arrows show the process flow
  - Include 1-2 key data points or results
  - Minimal text (30-50 words maximum)
  - Consistent colour scheme (3-4 colours)

Structure:
  [Input/Problem] --> [Method/Process] --> [Output/Finding]
```

### Colour and accessibility

Use colour-blind-safe palettes consistently. Key rules:
1. Never use red and green together to encode different categories (the most common colour blindness confuses them).
2. Use both colour **and** shape or pattern to distinguish elements.
3. Keep enough contrast for text: at least 4.5:1 between text and background (the WCAG AA web accessibility standard).
4. Check the figure in greyscale; it should still make sense.
5. Label elements directly rather than relying only on a colour legend.

A safe starting palette is Okabe–Ito: blue `#0072B2`, orange `#E69F00`, bluish green `#009E73`, vermilion `#D55E00`, sky blue `#56B4E9`, reddish purple `#CC79A7`, with grey for neutral elements.

### Choosing a tool

| Diagram type | Good tools | Output format | Learning curve |
|---|---|---|---|
| Flowcharts | draw.io / Mermaid | SVG, PDF | Low |
| Molecular structures | ChemDraw / RDKit | SVG, PNG | Medium |
| Biological pathways | BioRender / KEGG | PNG, SVG | Low |
| Network graphs | Cytoscape / NetworkX | SVG, PDF | Medium |
| 3D protein structures | PyMOL / ChimeraX | PNG, TIFF | High |
| Circuit diagrams | KiCad / CircuiTikZ | PDF, SVG | Medium |
| Maths diagrams | TikZ/PGF | PDF | High |
| UML / software diagrams | PlantUML / Mermaid | SVG, PNG | Low |

Phone-friendly options with nothing to install: Mermaid (in the chat, or the free Mermaid Live Editor website), draw.io (diagrams.net, runs in the browser), and Python code in Google Colab (free, runs in the browser). Some tools above are paid or desktop-only; say so when suggesting them.

### Producing the figure

**Mermaid draft** (shown in the chat), for example a research pipeline:

```mermaid
flowchart LR
    A["Data collection<br/>N = ?"] --> B["Preprocessing<br/>quality checks"]
    B --> C["Analysis"]
    C --> D["Validation<br/>cross-validation"]
    D --> E["Results<br/>key metric = ?"]
```

**draw.io XML** for a polished vector figure. The student opens diagrams.net in a browser, chooses Extras → Edit Diagram, pastes the XML and presses OK. Structure of one box:

```xml
<mxGraphModel>
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>
    <mxCell id="2" value="Data Source" style="rounded=1;fillColor=#0072B2;
            fontColor=#FFFFFF;strokeColor=#1E293B;" vertex="1" parent="1">
      <mxGeometry x="80" y="80" width="120" height="60" as="geometry"/>
    </mxCell>
  </root>
</mxGraphModel>
```

Write the full XML for the student's diagram: one `mxCell` per box (with `vertex="1"`) and one per arrow (with `edge="1" source="..." target="..."`).

**Python (matplotlib) code** for programmatic figures, to run in Google Colab. See [references/matplotlib-templates.md](references/matplotlib-templates.md) for a horizontal workflow diagram function and a system architecture diagram function (boxes, database cylinders, labelled arrows), and adapt them to the student's content.

### Export and journal compliance

- Use vector formats (SVG, PDF, EPS) for line art and diagrams; they stay sharp at any size.
- At least 300 DPI (dots per inch) for any raster (pixel-based) parts inside a diagram.
- Embed fonts, or convert text to outlines, in the final SVG or PDF.
- Check the journal's (or competition's) rules for graphical-abstract dimensions and file size. If web search is available, look up the current author guidelines and quote them with the link; otherwise ask the student to paste them.
- Name files the way the journal asks (for example `Figure_1.pdf`, `graphical_abstract.tiff`).

## Output

1. **Figure plan**: the one-sentence message, the structure, and the list of elements (at most 5–7 for a graphical abstract).
2. **Draft diagram** as Mermaid or a text layout.
3. **Design check**: composition, colour and accessibility rules, each marked OK or "fix: ...".
4. **Production output** in the chosen tool: draw.io XML, Colab-ready Python code, or step-by-step instructions (or an SVG file if the app can create one).
5. **Export checklist** for the target venue.

## Limits of the phone version

The original guide assumed Python and desktop design tools were installed. Here Claude drafts diagrams directly in the chat and gives draw.io XML or Colab code that run in a phone or tablet browser; it cannot render the matplotlib figures itself unless a code tool is available in the chat.
