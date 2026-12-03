# Compile, template, format, tables, cross-references, bibliography, consistency

Rules for the "technical" modules. School rules and the actual template always take priority over these defaults.

## Compile

### Compiler choice

| Compiler | Use for |
|---|---|
| XeLaTeX | Chinese theses (Unicode, system fonts) — the usual choice |
| LuaLaTeX | Also handles Chinese; some newer templates prefer it |
| pdfLaTeX | English-only documents; poor Chinese support |

On Overleaf: Menu → Compiler → XeLaTeX (or LuaLaTeX if the template says so). Bibliography: the template decides between BibTeX (`\bibliography{…}` + `\bibliographystyle{…}`) and biblatex with biber (`\usepackage[backend=biber,…]{biblatex}` + `\addbibresource{…}`). Overleaf picks the right tool automatically in most cases.

Never turn on "shell escape" (running external programs during compilation) unless the student has checked the source is trusted.

### Common errors in pasted logs

| Log symptom | Likely cause | Fix |
|---|---|---|
| `Font "SimSun" not found` / `fontspec error` | Required Chinese font not on the machine (Overleaf has no Windows fonts) | Use the template's font option for the platform, or set fonts explicitly, e.g. `\setCJKmainfont{SimSun}[BoldFont=SimHei, ItalicFont=KaiTi]`, `\setCJKsansfont{SimHei}`, `\setCJKmonofont{FangSong}` — only with fonts that exist; tell the student which fonts the final PDF must use |
| `File 'xxx.sty' not found` | Missing package | Report the package name; on Overleaf most packages exist, so check spelling or a custom file not uploaded |
| `Undefined control sequence` | Typo in a command, or a command from a package not loaded | Point to the line; give the correct command or the `\usepackage` needed |
| `Missing $ inserted` | Math symbol (`_`, `^`, `\alpha`) used outside math, or `%`, `_`, `&` not escaped in text | Wrap in `$…$` or escape (`\%`, `\_`, `\&`) |
| `Citation 'key' undefined`, `[?]` in PDF | Key misspelled, `.bib` not found, or bibliography tool not run | Check the key in the `.bib`; recompile (Overleaf: "Recompile from scratch") |
| `Reference 'label' undefined`, `??` | `\label` missing or misspelled; needs a second compile | Fix the label; recompile |
| `Overfull \hbox` | Line, table or formula too wide | Find the element; see formula and table rules below |
| `Package inputenc Error` / garbled Chinese | Compiling with pdfLaTeX, or file not UTF-8 | Switch to XeLaTeX; save as UTF-8 |
| Bibliography not updating | Stale auxiliary files | Recompile from scratch; check `backend` matches the tool |

Compilation success is only the first gate: after a change to captions, continued figures, long tables or table scaling, the student must look at the changed page and the pages around it in the PDF (numbering, caption order, clipping, overflow, blank areas, readable text).

## Templates

Recognize from `\documentclass{…}`.

| Template | Numbering | Bibliography | Notes from its checklist |
|---|---|---|---|
| **thuthesis** (Tsinghua) | By chapter; default dot "图 2.1", "(2.1)"; hyphen "图 2-1" via `\thusetup{number-separator = -}`; one style throughout | `thuthesis-numeric` or `thuthesis-author-year`, or biblatex-gb7714-2015 | XeLaTeX only; do not change margins by hand; title within 25 characters; Chinese abstract 800–1000 characters on one page; keywords at most 5, separated by semicolons; avoid "first", "leading", "fills a gap" without strong evidence; appendices A, B, … each with a title; no fixed rules on reference count, recency or chapter summaries — do not borrow numbers from other schools |
| **pkuthss** (Peking University) | Dot only: "图 2.1", "式（1.2）"; chapters "第一章 引言" in Chinese numerals | biblatex; its default style (caspervector) does not fully match the school guide — consider `style=gb7714-2015` | Title generally within 20 characters (subtitle counted, joined by a dash); doctoral abstract 800–1000, master about 600; no figures or tables in the abstract; blind version uses `\makeblind` instead of `\maketitle` and drops the acknowledgements |
| **ctexbook / generic** | Schools usually number by chapter ("图 2.1" or "图 3-1"); the national standard numbers figures continuously ("图1") | biblatex `style=gb7714-2015` or BibTeX `gbt7714-numerical` | Based on GB/T 7713.1 (2006 text; replaced by GB/T 7713.1-2025 from 2026-02-01). National values: title within 20 characters, keywords 3–8, abstract 200–300 characters (schools usually require much more), heading depth at most four levels (x.x.x.x), appendices lettered, references on a new page. Chapter summaries and new-page-per-chapter are school conventions, not national rules |
| School class (e.g. a university's own) | Follow its guide | Follow its guide | Ask the student for the rule text; example school checklists (title within 25 characters, 35 with subtitle; keywords 3–8 separated by semicolons; chapter summaries required) show the kind of items to expect |

Rules in this table were fact-checked by the original author in 2026 and may change; ask the student to confirm with the current school guide.

## Format

### Formulas

- Keep a short formula on one line if it fits the text width and its number stays on the right of the same line. Do not split only for visual symmetry or to match neighbours.
- Split when the formula runs past the margin or pushes its number to the next line. Choose by structure:
  - one long expression: `multline`, or `split` / `aligned` inside `equation`, breaking at commas, plus/minus signs or between product terms; keep one number unless each line is cited separately;
  - derivation chain: align at the relation sign (`=`, `\approx`, `\le`, `\Rightarrow`) with `align`, or `equation` + `aligned` if the group needs one number;
  - systems, piecewise definitions, grouped constraints: `cases` or `aligned`.
- Do not silently change `\label`, `\ref`, `\eqref` or template macros.
- Some schools require breaking after the relation or operator sign without repeating it on the next line (`A = B + C =` / `D`), a colon before a displayed numbered formula, no Chinese full stop or comma after the formula, no "上式/下式" (the formula above/below) — cite by number instead — and a "式中" (where) block for symbol explanations. Apply only if the school rule says so.

Finding example: `% FORMAT-FORMULA [Major] [P1]: formula too wide, number pushed to next line. Suggestion: split as above; keep one number. Neighbouring short formulas need no change.`

### Captions and figures

- Figure caption **below** the figure, table caption **above** the table. Subfigures labelled (a), (b), (c), each with its own subcaption if the school requires it.
- Bilingual captions (`\bicaption{中文}{English}`) only if the school or template uses them; do not force them. English captions: follow the school's Title Case or Sentence case consistently; start directly ("Architecture of…", "Comparison with…", "Results on…"), never "The figure shows…"; escape `%`, `_`, `&`.
- A figure should come right after the text that first refers to it.
- Continued figures and tables ("续" = continued) only with the template's own mechanism; check the list of figures afterwards.
- **Effective resolution**: "300 DPI" in the file says nothing; effective ppi = pixel width ÷ printed width in inches. Without the final printed size the clarity check cannot pass. Prefer editable vector sources (PDF/SVG) exported again over enlarged screenshots.

### Leftovers

| Code | Problem | Severity |
|---|---|---|
| F-MD | Markdown left in LaTeX (`**bold**`, `#` headings, `- ` bullets, backticks) | Major / P1 |
| F-NOTE | Draft notes ("TODO", "待补充", "此处需要修改", "XXX") | Info / P3 (Major if in a submission version) |
| F-PLACEHOLDER | Placeholders (`??`, `[REF]`, "图X", "表X", "XX%") | Major / P1 |

## Tables

- Three-line table with `booktabs`: `\toprule`, `\midrule`, `\bottomrule`; no vertical lines; no `\hline` grid. Some schools specify 1.5 pt top/bottom and 1 pt (or 0.75 pt) middle line; extra partial rules (`\cmidrule`) only where needed.
- Caption before `tabular`, inside the `table` float, with a `\label` after the caption.
- Notes below the table start with "注：" (Note:) and come before the table closes.
- Same number of decimal places within a column; units in the header ("时间/s" or "时间（s）") rather than in each cell; best values marked consistently and explained.
- Too-wide tables: shorten headers, use abbreviations defined in a note, rotate (landscape) or split — avoid shrinking the font below the school's minimum with `\resizebox`.
- Long tables across pages: `longtable` with a repeated header and the "续表" (continued table) mark the school requires.

## Cross-references

| Check | Severity |
|---|---|
| `\ref`/`\eqref` to a label that does not exist | Critical / P0 |
| Figure or table without `\caption` | Major / P1 |
| Label never referenced in text (every figure and table should be cited) | Minor / P2 |
| Figure/table referred to in text only after it appears (if the school requires reference first) | Minor / P2 |
| Gaps in numbering (manual numbers in text such as "图3-5" while only 3-4 exists) | Minor / P2 |
| Hard-coded numbers instead of `\ref` ("如图3-2所示" typed by hand) | Minor / P2 |

Label naming suggestion: `fig:`, `tab:`, `eq:`, `sec:`, `chap:` prefixes. When only one file is pasted, references to other chapters cannot be confirmed — say so instead of reporting them as broken.

## Bibliography (GB/T 7714)

### Type codes (2015 edition)

| Type | Code | Pattern |
|---|---|---|
| Book | M | Author. Title[M]. Place: Publisher, Year. |
| Journal article | J | Author. Title[J]. Journal, Year, Volume(Issue): pages. |
| Thesis | D | Author. Title[D]. City: University, Year. |
| Conference paper | C | Author. Title[C]//Proceedings. City, Year: pages. |
| Patent | P | Inventor. Title[P]. Country: number, date. |
| Online resource | EB/OL | Author. Title[EB/OL]. (published date)[cited date]. URL. |
| Standard | S | Title[S]. Number, Year. |
| Report | R | Author. Title[R]. Institution, Year. |

### Checks

- Authors: Chinese names family name first, no punctuation inside; Western names "Surname, Initials" or as the style prints them. Three or fewer authors: list all; four or more: first three + "等" (Chinese) / "et al." (others). Organizations as authors are kept as written; never invent initials.
- DOI: include whenever the work has one (`doi = {10.xxxx/xxxxx}`).
- Pages with a double hyphen: `pages = {1--15}`; not `~` or a single `-`.
- Required fields by entry type: `@article` author, title, journal, year, volume/number, pages; `@book`, `@phdthesis`, `@mastersthesis` need `address` (or `location`); `@inproceedings` booktitle, year, pages. Missing pages or article numbers: list as "to verify" — never fill from the PDF page count.
- One citation system throughout (numbered order-of-citation, or author-year), as the school says.
- Every `\cite` key exists in the `.bib`; every listed reference is cited (unless the school allows a reading list).
- Configuration: biblatex `\usepackage[backend=biber,style=gb7714-2015]{biblatex}` + `\addbibresource{refs.bib}` + `\printbibliography[title=参考文献]`; or BibTeX `\bibliographystyle{gbt7714-numerical}` (or `gbt7714-author-year`). Template-specific styles override these.

### GB/T 7714-2025

Published 2025-12-02, in force from **2026-07-01**, replacing the 2015 edition. Main differences: new types for **preprints** and **datasets**; unified punctuation rules; **non-online sources no longer need an access date** (online ones still do); adjusted rules for personal authors (check the standard text). LaTeX styles for 2025 exist only as test versions.
- Submission or defence before 2026-07-01: follow 2015.
- After: ask whether the graduate school or library has switched; if so, cite arXiv preprints and public datasets with the new types.

## Consistency (terms and abbreviations)

- First use of an abbreviation: Chinese full name, then English full name and abbreviation in full-width brackets — `卷积神经网络（Convolutional Neural Network, CNN）` — and only the abbreviation after that. Define again at the first use in the abstract and (if the school requires) in each chapter.
- One term for one concept throughout (not "模型/网络/框架" for the same thing); one symbol for one quantity; same spelling and capitalization of English terms.
- Do not merge two terms that name different concepts just to look consistent; when unsure, mark NEEDS-LLM and ask the student.
- The symbol list (符号说明) matches the symbols used in the text.
- Report as `% CONSISTENCY (location) [Minor] [P2]: "A" and "B" used for the same concept; suggested term: A (defined in 2.1)`.
