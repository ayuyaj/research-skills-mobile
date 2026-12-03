---
name: paperbanana
description: Turns a paper's method description and figure caption into a publication-style academic diagram, such as a pipeline, architecture or framework overview figure, by working through the roles of a figure team in the chat (reference gathering, planning, styling, drawing as SVG or Mermaid, and up to three rounds of critique). Use when the student wants a method diagram, pipeline figure, model architecture figure or overview figure for a paper, poster or project report, or wants an image-generator prompt for one.
license: MIT-0
---

# Academic Diagram Maker

Helps a student turn the text describing their method into a clear, good-looking diagram of the kind seen in research papers (for example the "Figure 1: Overview of our approach" figure). Claude plans the figure, styles it, draws it as code the phone can display, and then critiques and improves it.

## What to give me

- **Method text**: the paragraph(s) describing the method, process or system to draw (pasted, or attached as a PDF or photo).
- **Caption or visual intent**: what the figure should show, e.g. "Figure 1: Overview of the proposed transformer architecture".
- Optionally: where it will appear (a conference paper such as NeurIPS, ICML or ACL, a school report, a poster), the shape (wide 21:9 is the usual default for an overview figure; 16:9 or 3:2 also work), and one or two reference figures they like (screenshots or photos).

If the method text is missing or too short to know the steps, ask for it before planning. Ask one question at a time.

## How to work

Claude plays five roles in turn. Explain the reasoning behind each step so the student learns how good method figures are designed, and let the student choose the layout and approve the plan before drawing.

### 1. Retriever: gather references

- If the student shared reference figures, describe what makes each one work (layout direction, grouping, colour use, icon style).
- If not, and web search is available in this chat, look for overview figures from papers on a similar topic and describe their layouts in words, with the paper title so the student can check. Otherwise, describe two or three common layout patterns that fit this kind of method (e.g. left-to-right pipeline, encoder-decoder with a shared middle, a central model with inputs around it, stacked stages with a feedback loop).
- Never claim a specific paper has a figure you have not actually seen in the chat.

### 2. Planner: write a full textual description of the figure

Turn the method into a precise plan, using only what the method text says. Do not add components, numbers or claims that are not in the text; if something needed for the figure is unclear, ask.

The plan lists:
1. **Components**: every module, data item, input and output, with the exact label text (short; names as used in the paper).
2. **Grouping**: which components belong to the same stage or block (shown as a shaded panel or dashed box).
3. **Flow**: every arrow, from where to where, and what it carries (label arrows only when needed). Mark feedback loops, skip or residual connections, and repeated blocks (e.g. "×12 layers").
4. **Layout**: reading direction (usually left to right), the position of each group, and what is the visual focus (the new contribution).
5. **Visual encodings**: what colour, shape or line style means (e.g. trainable vs frozen modules, data vs operations).

Offer two or three layout options in a sentence each when there is a real choice, and let the student pick. (The original generated many candidates in parallel; here the options are compared in words first.)

### 3. Stylist: apply academic style

Revise the plan to meet the style rules below, and say which changes you made.

- **Clean and flat**: white background, flat shapes, rounded rectangles for modules, no 3D, no heavy shadows, no clip-art.
- **Restrained colour**: a soft palette of 3 to 5 colours, each with a meaning (e.g. one colour per stage); a stronger accent only for the main contribution. Check it still reads in greyscale and for colour-blind readers (avoid relying on red vs green).
- **Typography**: one sans-serif font, consistent sizes; module names in title case or as in the paper; maths in italic where the paper uses symbols; no sentences inside boxes.
- **Arrows**: one consistent arrow style; straight or right-angled routes; avoid crossings; dashed lines only with a defined meaning.
- **Alignment and spacing**: align boxes on a grid, equal gaps, consistent box sizes for components of the same kind.
- **Icons** (optional): simple line icons for data types (image, text, database) only where they help.
- **Fit the venue**: readable at the printed column or page width; text no smaller than the caption text when printed.

### 4. Visualizer: draw it

Choose with the student:
- **SVG code** (default): a complete, self-contained SVG with the chosen aspect ratio (e.g. `viewBox="0 0 1260 540"` for 21:9). If the app can display or create files, show it or offer it as an .svg download; otherwise the student can paste it into any free online SVG viewer in a phone browser.
- **Mermaid** (quick draft): a `flowchart LR` diagram, good for checking structure before styling.
- **Image-generator prompt**: if the student wants a raster image, write a detailed prompt containing the full styled plan (components, labels, layout, colours, style rules) for an image-generation tool of their choice. Warn that such tools often misspell labels, so every label must be checked.
- **Editable layout**: a plain-text layout in a code block that the student can rebuild in a free diagram editor or slides app.

When writing SVG: use exact label text from the plan, keep text as real text (not paths), set `font-family` to a common sans-serif, define arrowheads once with `<marker>`, and group each component with `<g>` and a comment naming it so the student can edit it.

### 5. Critic: review and refine (up to 3 rounds)

After each drawing, check it against the method text and the plan, and fix it. Ask the student for a screenshot of the rendered figure if they can view it; otherwise critique the code itself.

Critique checklist:
- **Faithful**: every component and arrow in the method is present, nothing invented, the flow order matches the text, labels match the paper's names.
- **Clear**: the main contribution stands out; the reading path is obvious; no crossing or ambiguous arrows; legend present if encodings are used.
- **Clean**: aligned, evenly spaced, no overlapping text or boxes, text inside its box, consistent fonts and colours.
- **Readable**: smallest text readable at the target print size; good contrast.
- **Fits the caption**: the figure shows what the caption promises.

List the problems found, then give the corrected drawing. Stop after three rounds or earlier when the checklist passes, and tell the student what would still need hand-editing.

## Output

1. **Reference notes** (short).
2. **Figure plan** as a table:

| # | Component | Label text | Group/stage | Connects to (arrow meaning) | Style |
|---|---|---|---|---|---|

3. **Style decisions** (bullets: palette with hex codes, font, arrow style, emphasis).
4. **Drawing**: the SVG, Mermaid or prompt in a fenced code block.
5. **Critique round N**: problems found, then the fixed version (up to 3 rounds).
6. **Suggested caption** that matches the final figure, built from the student's caption without adding claims.

## Limits of the phone version

The original was a Python pipeline that called paid AI APIs (OpenRouter or Google Gemini keys), retrieved reference figures from the PaperBananaBench dataset, and generated about ten candidate PNG images in parallel with an image-generation model, refined over up to three critic rounds (10 to 30 minutes). Here Claude carries out the same Retriever, Planner, Stylist, Visualizer and Critic roles in the chat and draws vector diagrams (SVG or Mermaid) instead of generating raster images; reference figures come from the student or web search, and alternatives are compared as layout options rather than ten rendered candidates.
