---
name: biorender-mechanism-figures
description: Plans biomedical mechanism figures such as pathway maps, signaling diagrams and graphical abstracts by first pinning down the biology (molecules, interactions, locations, order of events), then laying out the figure and writing prompts for image-generation models, with print targets of vector or 300 to 600 DPI. Use when the student needs a scientific figure that explains how a biological process or drug works, wants to check an existing mechanism figure for accuracy, or needs a good prompt for an AI image tool.
license: CC0-1.0
---

# Mechanism Figure Planner

Helps a student design a clear, accurate figure that shows how a biological mechanism works: a signaling pathway, a drug's action, a disease process or a graphical abstract (a single picture summarising a whole study). The biology is settled first; the drawing comes second.

## What to give me

- The mechanism to show, in the student's words, or the text it comes from (pasted paragraph, attached paper, photo of notes).
- The figure type: pathway map, signaling diagram, graphical abstract, or "not sure".
- Where it will be used: poster, report, slide, journal submission. This sets size and resolution.
- Optionally: a sketch or an existing figure (photo or screenshot) to improve.

Ask for missing items one at a time, starting with the mechanism.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (what to include, layout, style).

### Step 1: Mechanism first (no drawing yet)

1. Write the **one-sentence message** of the figure: what a reader should understand in five seconds. Example: "Insulin binding its receptor moves GLUT4 transporters to the cell surface so glucose can enter."
2. Build an **entity list**: every molecule, cell, organelle or tissue that must appear. Give each a short label and its type (protein, small molecule, gene, ion, cell, organ).
3. Build an **interaction table**: source, interaction type, target, location, evidence. Interaction types: binds, activates, inhibits, phosphorylates (adds a phosphate group, often switching a protein on or off), cleaves, transports or moves, transcribes or expresses, secretes, degrades.
4. Put the steps in **causal order**, numbered.
5. **Accuracy check.** Mark each interaction as: stated in the student's source, standard textbook knowledge, or uncertain. Never add interactions just to make the figure look complete. If web search is available in this chat, use it to check uncertain steps against reliable sources (review articles, textbooks, pathway databases); otherwise flag them **[TO CHECK]** for the student.
6. **Cut.** Remove entities that do not serve the one-sentence message. A good mechanism figure usually has 5 to 15 entities. Move extra detail to the caption or a second panel.

Show steps 1 to 6 and get the student's agreement before Step 2.

### Step 2: Layout

1. Choose a **reading direction**: top to bottom (signal from outside the cell inwards) or left to right (time or sequence). Keep one main flow.
2. Draw the **compartments** as zones: extracellular space, membrane, cytoplasm, nucleus, organelles, or organs for whole-body figures.
3. Place entities in their compartments in causal order. Avoid crossing arrows; if two arrows must cross, re-order.
4. Show the draft as a **Mermaid flowchart** or a **plain-text layout in a code block** so the student can check the logic on the phone. Example:

```
 OUTSIDE CELL      [Insulin]
                       |  binds
 MEMBRANE        [Insulin receptor]  ......  [GLUT4] (arrives)
                       |  activates            ^
 CYTOPLASM          [IRS-1] --> [PI3K] --> [AKT] --> GLUT4 vesicles move
                                                     |
                                       glucose enters cell
```

5. For **graphical abstracts**: three to four panels left to right (problem, approach, key finding, implication), one icon or scene each, minimal text.

### Step 3: Visual grammar

Agree a consistent code and put it in a legend:

| Meaning | Symbol |
|---|---|
| Activation or stimulation | solid arrow → |
| Inhibition | flat-headed line ⊣ |
| Movement or translocation | dashed arrow |
| Indirect or multi-step effect | dotted arrow |
| Binding | entities touching, or short line with no head |
| Phosphorylation | small circle with "P" on the protein |
| Gene expression | arrow from a DNA strand to the product |

Style rules: one colour per entity class (for example receptors one colour, kinases another), not per step; colour-blind-safe palette (Okabe–Ito: orange #E69F00, sky blue #56B4E9, bluish green #009E73, yellow #F0E442, blue #0072B2, vermillion #D55E00, reddish purple #CC79A7, black); grey for context and background; labels at least 6–8 pt at final print size; standard abbreviations, defined in the caption.

### Step 4: Output targets

Work out the pixel size from the print size: **pixels = millimetres ÷ 25.4 × DPI** (dots per inch, how many image dots fit in one inch of print). Common targets:

| Use | Width | At 300 DPI | At 600 DPI |
|---|---|---|---|
| Journal single column | about 85 mm | about 1004 px | about 2008 px |
| Journal double column | about 175 mm | about 2067 px | about 4134 px |
| A0 poster panel, 30 cm wide | 300 mm | about 3543 px | not needed |

Show the working for the student's case. Use 300 DPI for photos and colour images, 600 DPI or more for line art with fine text, and **vector** (SVG, PDF, EPS: shapes stored as maths, so they stay sharp at any size) whenever the journal or printer accepts it. Check the target journal's figure guidelines; say "check the author guidelines" rather than guessing their numbers.

### Step 5: Image-model prompts

AI image tools are good at icons, cells and scenes but often misspell text and invent structures. So:

1. Write prompts for the **visual elements without text labels**, then add labels in a slide or drawing app afterwards.
2. One prompt per panel or per icon set, not one prompt for a whole complex pathway.
3. Use this structure:

```
Subject: [what is shown, e.g. cross-section of a muscle cell membrane with a receptor protein embedded]
Style: [flat vector scientific illustration, clean outlines, white background]
Composition: [left-to-right, membrane as horizontal band across the middle, extracellular space above]
Colours: [receptor #0072B2, glucose transporter #009E73, background white, membrane light grey]
Detail level: [simplified textbook style, no photorealism]
Exclude: [no text, no labels, no letters, no watermark, no extra organelles]
Output: [square / 16:9, high resolution]
```

4. Give a short **negative list** (things to avoid) and two or three variations to try.
5. After the student generates images, ask them to share the result, then check it against the entity list and interaction table: wrong shapes, extra structures, misleading arrows.

### Step 6: Assembly and accuracy review

Give the student a checklist for putting the pieces together in a free drawing or slide app, then review their final figure (photo or screenshot):

- [ ] The one-sentence message is visible within five seconds
- [ ] Every entity and arrow matches the interaction table; nothing invented
- [ ] Arrow types follow the legend consistently
- [ ] Compartments correct (e.g. transcription factors act in the nucleus)
- [ ] Labels spelled correctly and readable at final size
- [ ] Colour-blind safe; no meaning carried only by red versus green
- [ ] Resolution or vector format meets the target
- [ ] Caption explains abbreviations and states sources for the mechanism
- [ ] AI-generated elements disclosed if the venue requires it

## Output

1. **Mechanism brief**: one-sentence message, entity list, interaction table with evidence column, numbered causal steps, [TO CHECK] list.
2. **Layout draft**: Mermaid or plain-text diagram, plus a legend table.
3. **Spec sheet**: size in mm, DPI, pixel dimensions with working, format, palette.
4. **Prompt pack**: one structured prompt per panel or icon set, with negatives and variations.
5. **Draft caption**: title sentence, then what each part shows, then abbreviations.

If the app can create files and the student wants it, also offer a simple SVG of the layout (boxes, arrows, labels) that can be opened and edited in a vector app.

## Limits of the phone version

- No figures are drawn in specialist illustration software here. The student generates images in an image tool of their choice and assembles them in a drawing or slide app; this skill plans, writes prompts, and reviews the results.
- Biological facts can only be checked against sources when web search is on or the student supplies them.
