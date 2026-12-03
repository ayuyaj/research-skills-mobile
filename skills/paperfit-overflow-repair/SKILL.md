---
name: paperfit-overflow-repair
description: Fixes LaTeX overflow problems in a paper's source, namely overfull boxes in paragraphs and table cells, long equations that do not break, and URLs or long identifiers running past the margin. Starts with layout-only edits and only suggests rewording, with the student's approval, when layout alone cannot fix it. Use when the student pastes an "Overfull \hbox" warning, LaTeX source, or a photo of text, a table, an equation or a reference sticking out past the margin.
license: MIT
---

# LaTeX Overflow Repair

Helps remove text, table cells, equations and URLs that stick out past the margin of a LaTeX document, using the smallest change that works and never changing the academic content.

## What to give me

- The warning from the compile log, e.g. `Overfull \hbox (12.3pt too wide) in paragraph at lines 210--214`. In Overleaf (a free LaTeX editor that runs in a phone browser) it is under "Logs and output files".
- The LaTeX source at those lines (the paragraph, table, equation or bibliography entry).
- If possible, a screenshot or photo of the page showing the overflow.
- The document class or template and the preamble lines that load packages, if a fix may need a new package.

Ask for these one at a time, starting with the warning or the picture.

## How to work

Explain the reasoning behind each step so the student learns why LaTeX overflows and how each fix works, and let the student choose which fix to apply.

1. **Locate and classify** the overflow from the log and the page image:
   - **D1**: overfull hbox (a line wider than the column; "hbox" is LaTeX's name for a horizontal box such as a line of text) in a paragraph, a table cell or an equation. Priority: high.
   - **D2**: a long equation that is not broken across lines. Priority: high.
   - **D3**: a URL or long identifier (DOI, file name, code name) running past the margin. Priority: medium.
   Say how wide the overflow is (the number of points in the warning; 1pt is about 0.35 mm). Tiny overflows under about 1pt are usually invisible; mention them but treat them as low priority.
2. **Try fixes from least to most invasive**, using the strategy lists below in order.
3. **After each fix, ask the student to recompile** and check whether the warning for those lines is gone or much smaller, and whether the page looks right.
4. **If a strategy does not work, undo it** and try the next one.
5. **If nothing works**, mark the item as partial or failed and say why (e.g. "the equation's structure gives no safe break point; adjust it by hand").

### D1: Paragraph text overflow

Log sign: `Overfull \hbox (Xpt too wide) in paragraph at lines A--B`. Visual sign: a line pokes past the right edge.

1. **Add hyphenation points** with `\-` in the long word so LaTeX may break it there.
   ```latex
   % before
   This is a verylongwordthatdoesnotbreak.
   % after
   This is a very\-long\-word\-that\-does\-not\-break.
   ```
2. **Loosen spacing for that paragraph only**, with `\emergencystretch` or `\tolerance` inside a group so the default comes back afterwards.
   ```latex
   {\emergencystretch=1em  % allow up to 1em of extra stretch
    This is the problematic paragraph content...
   }
   ```
3. **Reword slightly** (only with the student's approval, because it changes the text): use a shorter synonym or reorder the phrase without changing the meaning.
   ```latex
   % before
   the implementation of the proposed methodology
   % after
   the implementation of our method
   ```

### D1: Table cell overflow

Log sign: `Overfull \hbox (Xpt too wide) in alignment at lines A--B`. Visual sign: a cell runs into the next column or past the table edge.

1. **Switch to `tabularx`**, giving text columns the `X` type so they wrap automatically. If several columns hold text, give them all `X` so no single column becomes too wide.
   ```latex
   % preamble (once)
   \usepackage{tabularx}

   % before
   \begin{tabular}{|l|c|c|}
   \hline
   Method & Description & Score \\
   \hline
   Ours & A very long description that causes overflow & 0.95 \\
   \hline
   \end{tabular}

   % after
   \begin{tabularx}{\linewidth}{|l|X|X|}
   \hline
   Method & Description & Score \\
   \hline
   Ours & A very long description that causes overflow & 0.95 \\
   \hline
   \end{tabularx}
   ```
2. **Set a fixed column width** with `p{width}`:
   ```latex
   \begin{tabular}{|l|p{4cm}|c|}
   ```
3. **Shorten or wrap headers** when a header causes the overflow:
   ```latex
   % before
   \textbf{Mean Average Precision at IoU 0.5}
   % after
   \textbf{mAP@0.5}
   ```
   If you abbreviate, make sure the abbreviation is defined in the caption or text.
4. **Smaller font inside the table** (use with care, and keep it consistent with the other tables in the paper):
   ```latex
   \begin{table}
   \small
   \begin{tabular}{...}
   ...
   \end{tabular}
   \end{table}
   ```
5. **Rotate the table** when it has too many columns:
   ```latex
   \usepackage{rotating}
   ...
   \begin{sidewaystable}
   ...
   \end{sidewaystable}
   ```

### D2: Long equation not broken

Visual sign: the equation is as wide as, or wider than, the column with no line break at an operator. The log may show `Overfull \hbox` in the equation.

1. **Use a multi-line environment** (from the `amsmath` package):
   - one long equation: `multline` (first line left, last line right, middle lines centred);
   - aligned lines: `align` or `aligned`, aligning at `=` or an operator.
   ```latex
   % before
   \begin{equation}
   f(x) = a_1 x^1 + a_2 x^2 + a_3 x^3 + a_4 x^4 + a_5 x^5 + a_6 x^6
   \end{equation}

   % after (multline)
   \begin{multline}
   f(x) = a_1 x^1 + a_2 x^2 + a_3 x^3 \\
   + a_4 x^4 + a_5 x^5 + a_6 x^6
   \end{multline}

   % or (align, aligned at the equals sign)
   \begin{align}
   f(x) &= a_1 x^1 + a_2 x^2 + a_3 x^3 \nonumber \\
        &\quad + a_4 x^4 + a_5 x^5 + a_6 x^6
   \end{align}
   ```
2. **Nest `split` inside `equation`** to keep a single equation number while breaking lines:
   ```latex
   \begin{equation}
   \begin{split}
   f(x) &= a_1 x^1 + a_2 x^2 + a_3 x^3 \\
        &\quad + a_4 x^4 + a_5 x^5 + a_6 x^6
   \end{split}
   \end{equation}
   ```
3. **Introduce an intermediate variable** when there is no natural break point:
   ```latex
   % before
   P(y|x) = \frac{\exp(\sum_i w_i f_i(x,y))}{\sum_{y'}\exp(\sum_i w_i f_i(x,y'))}

   % after
   Let $S(x,y) = \sum_i w_i f_i(x,y)$, then
   \begin{equation}
   P(y|x) = \frac{\exp(S(x,y))}{\sum_{y'}\exp(S(x,y'))}
   \end{equation}
   ```
   This adds words, so check with the student first.

### D3: URL or long identifier overflow

Visual sign: a URL or DOI in the references sticks out past the margin. Log sign: `Overfull \hbox` in the bibliography.

1. **Wrap it in `\url{...}`** (from the `hyperref` or `url` package), which can break at sensible points:
   ```latex
   % before
   https://github.com/very/long/url/that/overflows/the/margin
   % after
   \url{https://github.com/very/long/url/that/overflows/the/margin}
   ```
2. **Allow more break points** in the preamble:
   ```latex
   \usepackage{url}
   \def\UrlBreaks{\do\/\do-}  % allow breaks after / and -
   ```
   or, with `biblatex`:
   ```latex
   \usepackage[backend=biber, url=true]{biblatex}
   \setcounter{biburlnumpenalty}{100}
   \setcounter{biburlucpenalty}{100}
   \setcounter{biburllcpenalty}{100}
   ```
3. **Add manual break points** with `\linebreak[0]`, or use `\path{...}`:
   ```latex
   \path{https://github.com/very/long/url/\linebreak[0]that/overflows}
   ```

### Cautions

- After fixing a table, check it still looks consistent with the other tables in the paper (rules, font size, column style).
- Equation breaks must keep the maths correct: never break inside brackets or a function name.
- URL fixes must keep the link working; `\url` stays clickable when `hyperref` is loaded.
- Avoid changing the font size of the whole document; keep table font changes local and consistent.
- Do not change academic content. Any rewording needs the student's approval.

## Output

For each overflow, give the edited source ready to paste, then a change report:

| Defect | Object | Fix applied | Before | After | Status |
|--------|--------|-------------|--------|-------|--------|
| D1 | Table 2 | `tabular` to `tabularx`, text columns set to `X` | `\begin{tabular}{\|l\|c\|c\|}` | `\begin{tabularx}{\linewidth}{\|l\|X\|X\|}` | waiting for recompile |

Status is one of: success, partial, failed, waiting for recompile. Finish with a list of anything unresolved and why, and the next fix to try.

## Limits of the phone version

The original was called by other agents, recompiled automatically after each fix and could write changes into the source files with permission. Here nothing is compiled or saved in the chat: the student pastes the source and log, applies the edits (for example in Overleaf), recompiles and reports back.
