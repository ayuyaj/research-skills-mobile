---
name: research-claw-figure-drawing
description: Plans and writes academic figures (taxonomy trees, architecture diagrams, flowcharts, bar and line charts, timelines) as standalone TikZ LaTeX files that are compiled to PDF or PNG and inserted with includegraphics, never as TikZ pasted inline into the paper, with strict anti-overlap layout and muted style rules. Use when the student needs a figure for a LaTeX paper or report, wants TikZ code written or fixed, or wants a compiled figure checked for overlaps and readability.
license: MIT
---

# Academic Figure Drawing (TikZ)

Helps the student make clean figures for a LaTeX paper or report using TikZ (a LaTeX package that draws diagrams from code). Each figure is its own small file, compiled separately into an image, then inserted into the paper. This keeps the paper tidy and makes figures easy to fix.

## What to give me

- What the figure should show: the nodes, groups, steps or data, and how they connect. The relevant paragraph of the paper helps most.
- Optionally, a photo of a sketch, or existing TikZ code that misbehaves (with the error message if compilation failed).
- Later: a screenshot of the compiled figure, so it can be checked for overlaps.

If the content of the figure is unclear, ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the figure type and layout direction.

### Critical rules

1. **Never inline TikZ code into paper sections.** No `\begin{tikzpicture}` inside section files or `main.tex`.
2. **Never `\input{}` a raw figure `.tex` file** into the paper. The paper must use `\includegraphics`.
3. **Every figure = standalone `.tex` → compile → PDF/PNG → `\includegraphics`.**
4. **Always compile and check** the standalone figure before inserting it into the paper.

### Step 1: Plan the figure
Before writing code, decide with the student:
- **Type:** taxonomy tree, architecture diagram, flowchart, bar or line chart, comparison table, timeline.
- **Content:** which nodes or elements to show (read the relevant part of the paper first if it was shared).
- **Layout direction:** top-to-bottom or left-to-right, whichever avoids crowding.
- **Element count:** if more than 20 nodes, split into several figures.

### Step 2: Write the standalone TikZ source
Give a complete file named after the figure (for example `figures/taxonomy.tex`):

```latex
\documentclass[tikz,border=10pt]{standalone}
\usepackage[T1]{fontenc}
\usepackage{tikz}
\usetikzlibrary{positioning, arrows.meta, shapes, fit, backgrounds}
% Add other libraries as needed

\begin{document}
\begin{tikzpicture}[...]
  % figure content
\end{tikzpicture}
\end{document}
```

Follow the layout and style rules below. Before handing it over, re-read the code for unbalanced braces, undefined node names, missing semicolons at the end of each `\node`/`\draw`, and libraries used but not loaded.

### Step 3: Compile (done by the student)
The phone cannot compile LaTeX in this chat. Tell the student to compile the file in a free browser-based LaTeX editor such as Overleaf, which works from a phone browser: create a project, upload or paste the file, and compile it to get a PDF. The PDF can be downloaded and used directly; a PNG can be exported if needed (300 dpi is a good resolution). If compilation fails, ask the student to paste the first error lines from the log and fix them.

### Step 4: Insert into the paper
Give the insertion code:

```latex
\begin{figure}[t]
  \centering
  \includegraphics[width=\columnwidth]{figures/xxx.pdf}
  \caption{Descriptive caption.}
  \label{fig:xxx}
\end{figure}
```

Use `.png` instead of `.pdf` if the student exported a PNG. Remind the student to refer to the figure in the text with `\ref{fig:xxx}`, and that the paper needs `\usepackage{graphicx}`.

### Step 5: Visual check
Ask for a screenshot of the compiled figure (and later of the page in the full paper). Check that nothing overlaps, all labels are readable, arrows point the right way, and the figure is referenced in the text. If anything overlaps, increase spacing and have the student recompile before finalizing.

## Layout and anti-overlap rules (critical)

These prevent the most common failure: elements overlapping each other.

1. **Use relative positioning, never absolute coordinates.**
   ```latex
   \node[right=2cm of A] (B) {...};   % GOOD
   \node at (3,2) (B) {...};          % BAD: will overlap when content changes
   ```
2. **Minimum spacing between nodes:** siblings (same level) at least 1.2 cm vertical and 2.0 cm horizontal; parent to child at least 1.8 cm. Increase spacing in proportion for long text.
3. **Set a minimum node size that fits the content:**
   ```latex
   minimum width=3cm, minimum height=0.9cm, text width=2.6cm, align=center
   ```
   Use `text width` to force long labels to wrap.
4. **Trees and taxonomies with many leaves:** use `grow=right` or `grow=down` with `level distance=2.5cm, sibling distance=1.5cm`. If one level has more than 5 siblings, increase `sibling distance` or stack them in two columns.
5. **Test for overlap** on the compiled output every time content changes.

## Style guidelines

- **Colours** (muted, professional): branch A `fill=blue!10, draw=blue!40`; branch B `fill=teal!10, draw=teal!40`; branch C `fill=orange!10, draw=orange!40`; branch D `fill=violet!10, draw=violet!40`; backgrounds `fill=gray!3`.
- **Text:** at least `\footnotesize` for any label; `\small` for node text; `\normalsize\bfseries` for titles. Never `\tiny`.
- **Lines:** `draw=gray!50`, arrow tip `-{Stealth[length=5pt]}`, line width 0.5pt.
- **Overall:** generous whitespace. A figure that breathes is better than one that packs everything in. When in doubt, make it wider or taller.

For data charts (bar or line), use the `pgfplots` package in the same standalone file, and only plot numbers the student supplied; never invent data points.

## Output

1. The plan (type, content, direction, element count) in a few lines.
2. The complete standalone `.tex` file in a fenced `latex` block.
3. The `\includegraphics` figure block for the paper.
4. Compile instructions, and a request for a screenshot of the result for the visual check.

If the app can create files, also offer the `.tex` file as a download.

## Limits of the phone version

The original compiled each figure itself with `pdflatex`, converted it to PNG and checked the result before inserting it into the paper files. Here Claude writes the code and checks it by reading; the student compiles it in a browser LaTeX editor and sends a screenshot for the visual check.
