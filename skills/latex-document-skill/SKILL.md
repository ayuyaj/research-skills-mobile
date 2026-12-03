---
name: latex-document-skill
description: Helps the student write academic documents in LaTeX, from a blank page or from existing text, and get them to compile in a browser-based LaTeX editor. Covers creating documents from templates, converting Markdown, Word or plain text (including tables and equations) into LaTeX and back, explaining and fixing compile errors from a pasted log, and analysing a .tex file for structure, reference and citation problems. Use when the student mentions LaTeX, Overleaf, .tex or .bib files, BibTeX, or wants a typeset report, paper or thesis.
license: CC0-1.0
---

# LaTeX Writing Helper

Helps a student produce clean academic documents in LaTeX (a typesetting language: you write plain text with commands, and a compiler turns it into a neatly formatted PDF). The student compiles in a free browser-based editor such as Overleaf, which works from a phone browser; this skill writes, converts, debugs and checks the source.

## What to give me

One of:
- **Create**: the kind of document (lab report, essay, research paper, poster, thesis chapter), any required format (font size, margins, citation style, page limit) and the content or an outline.
- **Convert**: the text to convert (pasted, or an attached Word, Markdown or PDF file), and the direction (into LaTeX, or out of LaTeX into Word-friendly text or Markdown).
- **Fix**: the error message or the compile log (paste the first error and the 10 lines around it), plus the part of the .tex file it points to.
- **Analyse**: the .tex file (and .bib file if any), pasted or attached.

Ask which task it is if unclear, then ask for missing items one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (document class, style, packages). Never invent citations: references in a .bib file come only from sources the student gives or that are verified by web search, if it is available; otherwise insert a placeholder entry marked `TO CHECK`.

### Mode 1: Create

1. Pick the **document class** (the overall layout type): `article` for reports and papers, `report` or `book` for long documents with chapters, `beamer` for slides, a journal or school template if required (ask the student to paste the template's main file if they have one).
2. Choose only the **packages** (add-ons) needed. Default minimal set: `geometry` (margins), `amsmath` (maths), `graphicx` (images), `booktabs` (good tables), `hyperref` (clickable links, load last), `siunitx` (units such as 9.81 m/s²), and a citation package (`biblatex` with `biber`, or `natbib` with BibTeX, matching the requirement).
3. Build the skeleton: title block, abstract if needed, sections, figures and tables with captions and labels, bibliography. Start from the templates in [references/latex-reference.md](references/latex-reference.md).
4. Put the student's content in. Use `\label{}` and `\ref{}` for every figure, table, section and equation that is referred to, never typed numbers.
5. Tell the student exactly how to compile in the browser editor: create a blank project, paste `main.tex`, upload images and the `.bib` file with the exact file names used, choose the compiler (pdfLaTeX unless the document needs special fonts or non-Latin scripts, then XeLaTeX or LuaLaTeX), and recompile twice so references settle.

### Mode 2: Convert

**Into LaTeX:**
- Headings to `\section`, `\subsection`; bold and italics to `\textbf`, `\emph`; lists to `itemize` or `enumerate`.
- Escape special characters: `\& \% \$ \# \_ \{ \}`, `\textasciitilde`, `\textbackslash`; straight double quotes become two backticks before the quoted words and two apostrophes after them.
- Tables to `tabular` with `booktabs` rules (`\toprule`, `\midrule`, `\bottomrule`, no vertical lines), wrapped in a `table` float with caption and label. Align numbers on the decimal point with `siunitx` columns when useful.
- Equations: inline maths in `$...$`, displayed numbered equations in `equation` or `align`. Rebuild equations from pictures or Word carefully, then show each one in plain words so the student can confirm it is right.
- Citations: turn "(Smith, 2020)" into `\cite{smith2020}` and create a .bib entry only from details visible in the student's reference list; mark missing fields.
- Images: `\includegraphics[width=\linewidth]{filename}` inside a `figure` float; list the files the student must upload.

**Out of LaTeX** (for Word, Google Docs or a website): give clean Markdown or plain text with headings, lists, tables as Markdown tables, equations kept as LaTeX between `$` signs (Word and Google Docs can paste these into their equation editors), and numbered references in place of `\ref` and `\cite`.

After converting, list anything that could not be converted faithfully.

### Mode 3: Fix compile errors

1. Read the **first** error only; later errors are often caused by the first one.
2. Find the line number (`l.42` in the log) and the error type, then match it to the table in [references/latex-reference.md](references/latex-reference.md).
3. Explain the cause in one or two plain sentences, show the corrected lines, and say why the fix works.
4. Distinguish **errors** (stop the PDF) from **warnings** (PDF still made): undefined references after one compile are normal and disappear after a second compile; overfull hbox warnings mean a line sticks out into the margin.
5. If the fix is uncertain, give the most likely fix first and a test to confirm it (for example "comment out this figure and recompile").

### Mode 4: Analyse a .tex file

Check and report, with line references:

- [ ] Compiles in principle: every `\begin{x}` has a matching `\end{x}`, braces balance, no unescaped special characters in text
- [ ] Packages: no duplicates, no conflicting packages, `hyperref` loaded near the end
- [ ] Every `\ref` and `\eqref` has a matching `\label`; every `\label` is used (warn only)
- [ ] Every `\cite` key exists in the .bib file; every .bib entry has the required fields (author, title, year, and journal or publisher)
- [ ] Figures and tables: each has a caption and label, is referred to in the text, and the caption comes before the label
- [ ] Hard-coded numbers ("see Figure 3") replaced by references
- [ ] Consistent units and maths notation; maths written with LaTeX commands, not Unicode symbols pasted into the text (these can fail with pdfLaTeX)
- [ ] Structure matches the requirement (sections present, abstract length, page or word limit estimate)

Give a short summary first (biggest problems), then the full list, then corrected snippets.

## Output

- **Create**: complete `main.tex` in one code block, then `references.bib` in another, then a list of image files to upload and compile steps.
- **Convert**: the converted text in a code block, then a "check these" list.
- **Fix**: cause, corrected lines in a code block, why it works.
- **Analyse**: summary, checklist with pass or fail and line numbers, corrected snippets.

If the app can create files, offer `main.tex` and `references.bib` as downloads; otherwise the code blocks can be copied straight into the browser editor.

## Limits of the phone version

- LaTeX is not compiled here. The student compiles in a browser-based editor and pastes back the log or a screenshot of the PDF; this skill writes, converts and debugs the source.
- PDF-to-LaTeX conversion is done by reading the PDF in the chat, so complex layouts and equations need checking against the original.
