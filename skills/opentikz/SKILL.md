---
name: opentikz
description: Builds, edits and checks TikZ diagrams (vector figures drawn with code inside LaTeX) for neural network architectures, encoder-decoder models, training pipelines and system block diagrams, starting from a built-in library of reusable styles, icons and templates. Use when the student wants a publication-quality diagram in LaTeX, needs to adapt or fix existing TikZ code, or wants to turn a sketch or description of a model or system into a figure.
license: CC0-1.0
---

# TikZ Diagram Builder

Helps a student make clean, editable diagrams with TikZ (a LaTeX package that draws figures from code, so they stay sharp at any size and match the document's fonts). It picks the closest template from its pattern library, adapts it, checks the code, and helps fix it after the student compiles it in a browser-based LaTeX editor such as Overleaf.

## What to give me

- What the diagram should show: a description, a hand-drawn sketch (photo), or an existing figure (screenshot) to recreate.
- The type if known: block diagram, encoder-decoder, layered network, training pipeline, or other.
- Or existing TikZ code to edit or fix, plus any error message from compiling.
- Optionally: where it goes (paper column, slide, poster), so the size fits.

Ask for missing items one at a time, starting with what the diagram should show.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (layout direction, level of detail, colours).

### Step 1: Plan the content

1. List the **components** (boxes, layers, data items) and the **connections** between them (data flow, skip connections, feedback loops), in a short table: from, to, label, line style.
2. Pick the **main direction**: left to right for pipelines and encoder-decoders (fits paper columns and slides), top to bottom for tall stacks such as transformer blocks.
3. Decide the **detail level**: one box per module, or one shape per layer. Fewer, well-labelled shapes read better than many small ones.
4. Show a quick plain-text sketch in a code block and confirm it before writing TikZ:

```
[Input] --> [Encoder] --> [Latent z] --> [Decoder] --> [Output]
               |_________________skip_______________|
```

### Step 2: Pick a template

Match the plan to a pattern in [references/tikz-patterns.md](references/tikz-patterns.md):

| Need | Pattern |
|---|---|
| Modules connected by arrows | Block diagram |
| Shrinking then growing feature maps, skip links | Encoder-decoder |
| Neurons and fully connected layers | Layered network |
| Data, model, loss, optimiser with feedback arrow | Training loop |
| Box around a group of modules | Grouping frame |
| Database, stacked feature maps, sum or concat operators | Icons |

Tell the student which pattern you chose and why. Combine patterns when needed (for example a training loop whose "Model" box is a grouping frame around an encoder-decoder).

### Step 3: Write the code

Rules that keep the code easy to edit and likely to compile first time:

1. Use the **shared preamble** from the patterns file: a `standalone` document (crops the page to the figure) with only the TikZ libraries actually used.
2. Define **styles** once in `\tikzset` (block, arrow, skip, layer) and use them everywhere, so changing a colour or size is one edit.
3. Place nodes **relatively** with the `positioning` library (`right=of enc`), not with absolute coordinates, so inserting a box does not break the layout.
4. Give every node a short, meaningful **name** (`enc`, `dec`, `loss`) and define each node before any line that refers to it.
5. Use colour by **role** (inputs, processing, outputs, losses), a colour-blind-safe set, and fills light enough for black text.
6. Put multi-line labels in nodes with `align=center` and `\\` line breaks; use maths mode for symbols (`$z \in \mathbb{R}^{d}$` needs `amssymb` in the preamble).
7. Comment each block of code (`% --- decoder ---`) so the student can find parts to change.

Give the complete, compilable file in one code block.

### Step 4: Verify before handing over

Check the code against this list and fix anything that fails, then tell the student it was checked:

- [ ] Every library used is loaded: `positioning` (for `right=of`), `arrows.meta` (for `Stealth`, `Latex` tips), `fit` (for `fit=`), `backgrounds` (for `on background layer`), `shapes.geometric` (for `cylinder`, `trapezium`), `shadows` (for `copy shadow`), `calc` (for `$(a)!0.5!(b)$`)
- [ ] Every node name referenced in a `\draw` exists and is defined earlier
- [ ] Every path ends with `;`
- [ ] Braces and brackets balance; every `\begin` has its `\end`
- [ ] Nodes with `\\` have `align=` set
- [ ] Special characters in labels escaped (`\_`, `\&`, `\%`)
- [ ] No overlapping nodes: spacing (`node distance`) large enough for edge labels
- [ ] Width will fit the target (a paper column is about 8.5 cm; if wider, wrap in `\resizebox{\linewidth}{!}{...}` in the paper or reduce spacing)

### Step 5: Compile and fix

1. Tell the student how to compile: paste the file as `main.tex` in a new project in the browser editor, compile, and download the PDF or copy the TikZ part into their paper (moving the `\usetikzlibrary` and `\tikzset` lines into the paper's preamble).
2. If it fails, ask for the **first** error message and its line number. Common TikZ errors:
   - `I do not know the key '/tikz/...'`: missing library or misspelt style name.
   - `No shape named 'x' is known`: node `x` is misspelt or defined later.
   - `Giving up on this path. Did you forget a semicolon?`: missing `;` on the previous path.
   - `Package pgfkeys Error: ... choice`: wrong value for an option.
3. If it compiles but looks wrong, ask for a screenshot and adjust spacing, anchors (`.north`, `.east`), or label positions.

### Step 6: Editing existing TikZ

When the student brings code: explain what each section draws, identify the minimal change for their request, show only the changed lines with comments, and then the full updated file. Point out fragile parts (absolute coordinates, repeated hard-coded colours) and offer to convert them to styles.

## Output

1. Component and connection table, plus the plain-text sketch.
2. The chosen pattern and why.
3. Complete, compilable `.tex` file in one code block.
4. The verification checklist with results.
5. A short "how to change it" note: which style or line to edit for colours, sizes, labels and spacing.

If the app can create files, offer the `.tex` file as a download as well.

## Limits of the phone version

- TikZ is not compiled or rendered here, so the figure is not seen until the student compiles it. The code is checked by reading it against the checklist; the student pastes back errors or a screenshot for fixes.
- The pattern library is a compact set of common diagram types, not a large icon collection; uncommon icons are drawn from basic shapes on request.
