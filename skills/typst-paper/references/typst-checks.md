# Typst checks: compile, format, bibliography, cross-references, tables, pseudocode, captions

Checklists for the Typst-specific modules. Report every finding in the SKILL's comment format, e.g. `// FORMAT (Line 12) [Major] [P1]: ...`.

## Contents
- [Compile](#compile)
- [Format](#format)
- [Venue settings](#venue-settings)
- [Bibliography](#bibliography)
- [Cross-references](#cross-references)
- [Tables](#tables)
- [Pseudocode](#pseudocode)
- [Captions](#captions)
- [Typst syntax quick reference](#typst-syntax-quick-reference)
- [Pre-submission checklist](#pre-submission-checklist)

---

## Compile

Claude cannot compile. The student compiles (for example in the free browser-based Typst web app, which shows errors in a panel beside the source and a live preview) and pastes the error text and the lines it points to.

### Diagnosis procedure
1. Read the **first** error only; later errors are often caused by it.
2. Find the line it names in the pasted source. If the source was not pasted, ask for 10 lines around it.
3. Classify it with the table below, explain the cause in one sentence, give the corrected code.
4. Ask the student to recompile and paste the next error, if any.

### Common errors

| Symptom (typical message) | Usual cause | Fix |
|---|---|---|
| `unknown variable: cite`, `\cite` printed literally | LaTeX syntax inside Typst | Cite with `@key`; `\cite{a,b}` → `@a @b` |
| `\frac`, `\alpha`, `\begin{...}` errors or literal output | LaTeX math or environments | Typst math: `$a/b$` or `$(a+b)/(c)$`, `$alpha$`; `\begin{figure}` → `#figure(...)`, `\begin{table}` → `#figure(table(...))` |
| `label <fig:x> does not exist in the document` | `@fig:x` used but no `<fig:x>` attached, or a typo | Attach the label right after the closing `)` of the figure: `#figure(...) <fig:x>` |
| `key ... does not exist in the bibliography` | Citation key missing from the `.bib`/`.yml`, or spelled differently | Compare the key letter by letter with the entry; never invent an entry (see [Bibliography](#bibliography)) |
| `label occurs multiple times in the document` | Same label on two elements | Rename one, update its references |
| `file not found` | Image or bibliography file not in the project, or path/case differs | Upload the file to the project; paths are relative to the `.typ` file and case-sensitive |
| `unknown font family` (warning) and fallback font in the PDF | Font not available in the compiler | In the web app, upload the font files into the project or choose an available font; list fallbacks: `font: ("Times New Roman", "Libertinus Serif")` |
| Chinese characters in the wrong font, or English letters in a Chinese font | Latin and CJK fonts not separated | Put the Latin font first, then the CJK font: `font: ("Times New Roman", "Source Han Serif SC")` |
| `unclosed delimiter`, `expected expression`, `expected comma` | Unbalanced `(`, `[`, `{` or `$`; missing comma between arguments | Count brackets in the named block; every argument except the last ends with `,` (a trailing comma is allowed) |
| `expected content, found string` (or the reverse) | `"text"` used where `[text]` is expected, or vice versa | `caption: [Text.]`, `title: [Title]`; strings for fonts, paths, numbering patterns |
| Equations not numbered although labelled | Labels do not number equations | Add `#set math.equation(numbering: "(1)")` before the first equation |
| `unexpected argument: column-gutter` | `column-gutter` is not a page parameter | Keep `columns: 2` in `#set page(...)` and set the gap with `#set columns(gutter: 0.33in)`, or use `#columns(2, gutter: 0.33in)[...]` for a block |
| Package import fails | Typst Universe package name or version wrong, or offline | Use an exact version, e.g. `#import "@preview/charged-ieee:0.1.4": ieee`; check the current version in the package list |
| `$` text breaks the paragraph | A literal dollar sign | Escape it: `\$` |

### Notes for a computer (if the student later works there)
- Single build `typst compile main.typ`; live rebuild `typst watch main.typ`.
- The output file name is a positional argument (`typst compile main.typ build/paper.pdf`); there is no `--output` flag.
- Multi-page PNG/SVG export needs a page template: `typst compile --format png main.typ "page-{p}.png"`.
- `typst fonts` lists available fonts; `--font-path ./fonts` adds a folder.

### Chinese font set-up
```typst
#set text(
  font: ("Times New Roman", "Source Han Serif SC", "Noto Serif CJK SC"),
  lang: "zh",
  region: "cn",
)
```

---

## Format

If the document uses a template (`#import "@preview/..."` plus `#show: name.with(...)`), page size, margins, columns and fonts are managed by the template: skip those checks and say so. Check the rest.

| # | Check | Rule | Severity |
|---|---|---|---|
| F1 | Paper size | `#set page(paper: ...)` set explicitly (`"a4"` or `"us-letter"`); IEEE expects US Letter | Minor P2 if missing; Minor P2 if wrong for venue |
| F2 | Margins | `margin:` set explicitly; matches venue (often 1 in / 2.54 cm) | Minor P2 |
| F3 | Columns | IEEE requires `columns: 2`; ACM and CVPR usually two columns; NeurIPS/ICML/ICLR single column | Major P1 for IEEE; Minor P2 otherwise |
| F4 | Font | `#set text(font: ...)` set; IEEE uses Times New Roman; Latin and CJK fonts separated in mixed documents | Minor P2 |
| F5 | Font size | `size:` set (usually 10–12 pt; venue table below) | Minor P2 |
| F6 | Language | `lang:` set (`"en"`, or `"zh"` with `region: "cn"`); it controls hyphenation and quotation marks | Minor P3 |
| F7 | Heading numbering | `#set heading(numbering: "1.1")` set, except NeurIPS/ICML/ICLR, which usually do not number sections | Minor P2 |
| F8 | Heading levels | Headings exist; levels do not skip (no `===` directly under `=`) | Minor P2 |
| F9 | Figure/table labels | Every `#figure(...)` has a `<label>` right after its closing `)` | Minor P2 |
| F10 | Captions | Every `#figure(...)` has `caption: [...]` | Major P1 |
| F11 | Caption position | Figures: caption below. Tables: caption above (`#show figure.where(kind: table): set figure.caption(position: top)`) | Minor P2 |
| F12 | Bibliography present | Citations `@key` exist but no `#bibliography(...)` | Critical P0 |
| F13 | Equations | Display equations (`$ ... $` with spaces inside) that are referred to carry a `<eq:...>` label; numbering is switched on | Minor P2 |
| F14 | Paragraphs | `#set par(justify: true)`; consistent `leading` (line spacing) and `first-line-indent` | Minor P3 |
| F15 | Consistency | One citation format throughout; figure/table numbering continuous | Minor P2 |

Common problems: inconsistent margins, mixed fonts (Chinese and English fonts not separated), discontinuous figure/table numbering, mixed citation formats.

Generic set-up to compare against:
```typst
#set page(paper: "a4", margin: (x: 2.5cm, y: 2.5cm))
#set text(font: "Times New Roman", size: 11pt, lang: "en")
#set par(justify: true, leading: 0.65em, first-line-indent: 1.5em)
#set heading(numbering: "1.1")
#set math.equation(numbering: "(1)")
```

---

## Venue settings

Defaults; the venue's current call for papers and author kit win. Page limits change every year.

| Venue | Paper | Columns | Font | Margins | Notes |
|---|---|---|---|---|---|
| IEEE | US Letter | 2 (gap 0.33 in) | Times New Roman 10 pt, single spacing | top/bottom 0.75 in, left/right 0.625 in | "Fig. 1" in text, "Figure 1" in captions; tables numbered with Roman numerals (Table I); numeric citations [1], [2–4]; equations numbered consecutively; active voice preferred |
| ACM | US Letter or A4 | 2 | Linux Libertine (or similar) 9–10 pt | 0.75 in left/right, 1 in top/bottom | "Figure 1", "Table 1"; numeric or author–year citations |
| Springer | A4 | 1 or 2 | Times New Roman 10–12 pt | 2.5 cm | Figure captions below, table captions above; references alphabetical; sections numbered; abstract 150–250 words; 4–6 keywords; acknowledgements before references |
| NeurIPS / ICML / ICLR | US Letter | 1 | Times New Roman 10 pt | 1 in | About 8–9 pages excluding references; anonymous for review; no section numbers; checklist and broader-impact statement where required; figures readable in greyscale; code as supplementary material |
| CVPR / ICCV / ECCV | US Letter | 2 | Times New Roman 10 pt | 1 in | About 8 pages; ablations and qualitative visual comparisons expected |
| AAAI / IJCAI | US Letter | 2 (gap 0.25 in) | Times New Roman 10 pt | top 0.75 in, bottom 1 in, left/right 0.875 in | About 7 pages; strict style file |
| Nature / Science | — | 1 | — | — | Strict word limit (e.g. about 3000 words), 4–6 figures, 30–50 references, broad audience |
| Chinese journals | A4 | 1 | SimSun (Song typeface) for Chinese, Times New Roman for English, 12 pt (size "xiao si") | 2.5–3 cm | Line spacing 1.5 or double; abstract and 3–5 keywords in Chinese and English; figure captions "图 1" below, table captions "表 1" above; equations (1) or (1-1); references in GB/T 7714-2015 (China's national citation standard) |

IEEE set-up:
```typst
#set page(
  paper: "us-letter",
  margin: (top: 0.75in, bottom: 0.75in, left: 0.625in, right: 0.625in),
  columns: 2,
)
#set columns(gutter: 0.33in)
#set text(font: "Times New Roman", size: 10pt)
#set par(justify: true, leading: 0.55em)
```
Or the IEEE template package:
```typst
#import "@preview/charged-ieee:0.1.4": ieee
#show: ieee.with(
  title: [Your Paper Title],
  authors: ((name: "Author Name", organization: [University], email: "author@example.com"),),
  abstract: [Your abstract here.],
  index-terms: ("Keyword1", "Keyword2"),
  bibliography: bibliography("refs.bib", style: "ieee"),
)
```

NeurIPS-style set-up:
```typst
#set page(paper: "us-letter", margin: 1in)
#set text(font: "Times New Roman", size: 10pt)
#set par(justify: true, leading: 0.65em)
#set heading(numbering: none)
```

Chinese paper set-up:
```typst
#set page(paper: "a4", margin: (x: 3.17cm, y: 2.54cm))
#set text(font: ("Times New Roman", "Source Han Serif SC", "Noto Serif CJK SC"), size: 12pt, lang: "zh", region: "cn")
#set par(justify: true, leading: 1em, first-line-indent: 2em)
#set heading(numbering: "1.1")
#bibliography("refs.bib", style: "gb-7714-2015-numeric")
```

Resubmission paths: NeurIPS → ICML (cut about one page, add broader impact); ICML → ICLR (expand experiments, add LLM-use disclosure); NeurIPS → ACL (restructure for language processing, add a Limitations section); ICLR → AAAI (substantial cuts, strict style). Start from the target template, copy only content (text, figures, tables, bibliography), move proofs to an appendix when cutting, add ablations or limitations when expanding.

---

## Bibliography

First decide the format: **BibTeX** (`.bib`, entries like `@article{key, ...}`) or **Hayagriva** (`.yml`, Typst's own YAML format). Ask the student to paste the file and the `#bibliography(...)` line.

### Checks

| # | Check | Severity |
|---|---|---|
| B1 | **Required fields** (BibTeX): article: author, title, journal, year · book: author, title, publisher, year · inproceedings / conference: author, title, booktitle, year · incollection: author, title, booktitle, publisher, year · phdthesis / mastersthesis: author, title, school, year · techreport: author, title, institution, year · misc: title | Major P1 per entry |
| B2 | **Required fields** (Hayagriva): article, book, thesis: title and author; proceedings, report, web, misc and any other type: title. Hayagriva uses `date` instead of `year` and a nested `parent:` for the journal or proceedings; do not apply the BibTeX table to it | Major P1 |
| B3 | **Duplicate keys**, compared ignoring upper/lower case (`Smith2020` vs `smith2020`) | Critical P0 |
| B4 | **Cited but missing**: an `@key` in the text that is neither a `<label>` in the document nor a bibliography key. Keys containing `:` (like `@fig:arch`) are cross-references, not citations | Critical P0 |
| B5 | **Unused entries**: bibliography keys never cited. Typst only prints cited entries, so this is a tidiness warning, unless `full: true` is set | Minor P3 |
| B6 | **No DOI or URL**: list such entries; they are the ones most likely to be wrong and need checking | Minor P2 |
| B7 | **Page ranges** (BibTeX): use `--` (en dash), e.g. `pages = {12--20}`, not `12-20` | Minor P3 |
| B8 | **Author count vs "et al."**: style truncation thresholds — IEEE 6, APA 20 (list; in-text et al. from 3 authors), Vancouver 6, Nature 5, MLA 3, Chicago 10. Flag entries above the threshold so the student checks that the style truncates correctly; never delete authors | Minor P3 |
| B9 | **DOI expected**: IEEE and APA expect a DOI for journal articles and conference papers | Minor P2 |
| B10 | **Style name** valid: `"ieee"`, `"apa"`, `"mla"`, `"chicago-author-date"`, `"gb-7714-2015-numeric"` (also `-author-date`, `-note`; there is no built-in GB/T 7714-2025 style yet) | Major P1 |
| B11 | **Consistency**: journal names all full or all abbreviated (ISO 4 abbreviations, e.g. "IEEE Trans. Pattern Anal. Mach. Intell."); conference names consistent; capitalisation of acronyms in titles protected in BibTeX with braces `{BERT}` | Minor P3 |

### Verification without inventing
- Never write a new entry, DOI, page range or author list from memory. Many AI-produced references are wrong or do not exist.
- If web search is available in this chat, and the student agrees, look up each doubtful entry (title, authors, year, venue, DOI) on the publisher's page, the DOI resolver, or a scholarly index, and report field by field: `verified`, `mismatch (found: ...)`, or `not found`.
- Otherwise ask the student to copy the citation from the publisher's page or their library database. Tag anything not checked `[Unverified]`.
- If a claim needs a citation that the student has not given, insert `@PLACEHOLDER_author2024_verify_this` and list it under "citations to find".

### Citation style quick rules

| Style | In-text | Reference list pattern |
|---|---|---|
| IEEE | [1], [2]–[4], numbered by first appearance | `[1] A. Author, B. Author, and C. Author, "Title," *Journal*, vol. 1, no. 2, pp. 10–20, 2020, doi: ...` |
| APA 7 | (Smith & Lee, 2020); 3+ authors: (Smith et al., 2020) | `Smith, J., & Lee, K. (2020). Title. *Journal*, *1*(2), 10–20. https://doi.org/...` |
| GB/T 7714-2015 | [1] superscript or inline | `[1] AUTHOR A, AUTHOR B, AUTHOR C, et al. Title[J]. Journal, 2020, 1(2): 10-20.` Type tags: [J] journal, [M] book, [C] conference, [D] thesis, [R] report, [EB/OL] online. Up to 3 authors, then "et al." (等 for Chinese sources) |

Typst produces these automatically from the entry and the style name; the check is that the **entry fields** are complete and correct.

### Hayagriva example
```yaml
smith2020:
  type: article
  title: A Study of Transformer Models
  author: ["Smith, John", "Lee, Kim"]
  date: 2020
  page-range: 10-20
  serial-number:
    doi: 10.0000/example
  parent:
    type: periodical
    title: Journal of Machine Learning
    volume: 1
    issue: 2
```
(The DOI here is a placeholder showing the layout, not a real reference.)

---

## Cross-references

In Typst, `@key` is both a citation and a reference to a label. It is an error only if the key is **neither** a `<label>` in the document **nor** a bibliography key.

| # | Check | Severity |
|---|---|---|
| R1 | `@key` with no matching `<key>` label and no bibliography entry | Critical P0 |
| R2 | A `<fig:...>`, `<tab:...>` or `<eq:...>` label never referenced with `@` (reviewers expect every figure and table to be mentioned in the text) | Minor P2 |
| R3 | `#figure(...)` without `caption:` | Major P1 |
| R4 | A figure or table referenced before the point where it is defined, if the venue asks for first mention before placement — advisory | Minor P2 |
| R5 | Numbering gaps in label names (`fig:1`, `fig:2`, `fig:4`) or mixed styles (`fig:1` and `fig-2`) | Minor P2 |
| R6 | Equations referenced with `@eq:...` but equation numbering not switched on | Major P1 |
| R7 | Bare `[1]` or `Fig. 1` typed by hand instead of `@key` (does not update when order changes) | Minor P2 |

Label naming convention: `<fig:name>`, `<tab:name>`, `<eq:name>`, `<sec:name>`, `<alg:name>`.

---

## Tables

Academic tables are usually **three-line tables**: a thick line on top, a thin line under the header row, a thick line at the bottom, nothing else.

| # | Check | Severity |
|---|---|---|
| T1 | `table.vline(...)` present (vertical lines) | Major P1 |
| T2 | No `table.hline(...)` at all | Major P1 |
| T3 | More than 3 `table.hline(...)` | Minor P2 |
| T4 | A `stroke:` setting other than `stroke: none` (default grid lines stay visible) | Major P1 |
| T5 | Inconsistent decimal places in a column (`85.3` vs `91.25`) | Minor P2 |
| T6 | Numbers not right-aligned (or decimal-aligned); text columns left-aligned | Minor P3 |
| T7 | Best values not marked consistently (bold `[*91.2*]`), or significance markers `*`, `**`, `***` not explained in a note | Minor P2 |
| T8 | Units missing from headers (`Accuracy (%)`, `Time (ms)`) | Minor P2 |
| T9 | Caption missing or below the table (most venues want table captions above) | Major P1 / Minor P2 |

Template:
```typst
#figure(
  table(
    columns: 3,
    align: (left, right, right),
    stroke: none,
    table.hline(stroke: 0.8pt),
    [*Model*], [*Precision (%)*], [*Recall (%)*],
    table.hline(stroke: 0.5pt),
    [Baseline], [85.3], [82.1],
    [Ours], [*91.2*], [*89.5*],
    table.hline(stroke: 0.8pt),
  ),
  caption: [Comparison of model accuracy.],
) <tab:accuracy>
```
Put table notes inside the figure, below the table, in smaller text, e.g. `#text(size: 8pt)[Best results in bold. \* p < 0.05.]`. Values in the template are layout examples only; use the student's numbers.

To build a table from data the student pastes (CSV or a list), produce this template filled with their values, rounding nothing unless asked, and keep the same decimal places per column.

---

## Pseudocode

Prefer the `algorithmic` package (gives `algorithm-figure(...)`, captions, line numbers and conventional `if`/`for`/`while` layout); `lovelace` is a flexible fallback when the student wants free-form syntax.

| # | Check | Type | Severity |
|---|---|---|---|
| A1 | IEEE-like paper: `lovelace` pseudocode not wrapped in `#figure(...)` or `algorithm-figure(...)` | mandatory | Critical P0 |
| A2 | `algorithmic` used but the styling hook `#show: style-algorithm` missing | mandatory | Major P1 |
| A3 | `algorithm-figure(...)` or wrapping `#figure(...)` without a caption | mandatory | Major P1 |
| A4 | No line numbers | recommended | Minor P2 |
| A5 | A comment longer than about 16 words | recommended | Minor P2 |
| A6 | A pseudocode line longer than about 24 words (prose belongs in the paragraph) | recommended | Minor P2 |

Report mandatory items before recommended ones. Keep labels, references and math intact.

Example (check the current package version in the Typst package list):
```typst
#import "@preview/algorithmic:1.0.0"
#import algorithmic: algorithm-figure, style-algorithm
#show: style-algorithm

#algorithm-figure(
  "Binary Search",
  {
    import algorithmic: *
    Procedure("Binary-Search", ("A", "n", "v"), {
      Assign[$l$][$1$]
      Assign[$r$][$n$]
      While($l <= r$, {
        Assign([mid], FnInline[floor][$(l + r) / 2$])
        IfElseChain(
          $A ["mid"] < v$, { Assign[$l$][$"mid" + 1$] },
          [$A ["mid"] > v$], { Assign[$r$][$"mid" - 1$] },
          Return[mid],
        )
      })
      Return[null]
    })
  },
) <alg:binary-search>
```

---

## Captions

| Rule | Example |
|---|---|
| A noun phrase uses Title Case, no full stop | `Architecture of the Proposed Encoder` |
| A full sentence uses sentence case and ends with a full stop | `Accuracy increases with model depth.` |
| No "The figure shows…" / "This diagram illustrates…"; start with the content | `Performance comparison of…`, `Visualization of…` |
| Tables: "Comparison with…", "Ablation study on…", "Results on…"; prefer "show/compare/present" over "showcase/depict" | `Ablation study on the ImageNet dataset comparing accuracy at different depths.` |
| Do not type "Figure 1:" or "Table 1:" — Typst adds the number | — |
| Typst needs no backslash before `%` or `&` (unlike LaTeX); keep `$...$` math exactly | — |

Caption finding format:
```typst
// CAPTION [Minor] [P2]: Caption rewritten (translated from Chinese)
// Original (Chinese, glossed): "This table shows our ablation results on the ImageNet dataset, mainly comparing accuracy at different depths."
// Revised: Ablation study on the ImageNet dataset comparing accuracies at different depths.
```

---

## Typst syntax quick reference

| Task | Typst |
|---|---|
| Bold / italic | `*bold*`, `_italic_` |
| Headings | `= Level 1`, `== Level 2`, `=== Level 3` |
| Inline math | `$x^2 + y^2 = z^2$` |
| Display math (spaces inside the `$`) | `$ x = (a + b) / 2 $ <eq:mean>` |
| Multi-line equation | `$ x &= a + b \ &= c + d $` |
| Greek, operators | `$alpha, beta, Delta, sum, integral, partial, <=, >=, !=, approx$` |
| Fractions, scripts | `$a/b$`, `$(a+b)/(c)$`, `$x_i^2$` |
| Matrix, cases | `$ mat(a, b; c, d) $`, `$ f(x) = cases(0 "if" x < 0, 1 "if" x >= 0) $` |
| Figure | `#figure(image("fig.png", width: 80%), caption: [Overview of the system.]) <fig:overview>` |
| Subfigures | `#figure(grid(columns: 2, gutter: 1em, image("a.png"), image("b.png")), caption: [...])` |
| Cite | `@smith2020`; several: `@smith2020 @lee2021`; author in prose: `#cite(<smith2020>, form: "prose")` |
| Reference | `@fig:overview`, `@tab:results`, `@eq:mean`, `@sec:intro`; custom word: `#ref(<fig:overview>, supplement: [Figure])` |
| Section label | `= Introduction <sec:intro>` |
| Bibliography | `#bibliography("refs.bib", style: "ieee")`; several files: `#bibliography(("a.bib", "b.bib"))` |
| Variables / functions | `#let title = [My Title]`, `#let note(body) = text(fill: gray, body)` |
| Show rule | `#show heading.where(level: 1): set text(size: 12pt)` |
| Comments | `// line`, `/* block */` |
| Special characters | non-breaking space `~`, en dash `--`, em dash `---`, literal `\$`, `\#`, `\@` |

Title block without a template:
```typst
#align(center)[
  #text(size: 16pt, weight: "bold")[Your Paper Title]
  #v(0.5em)
  Author Name#super[1], Co-author Name#super[2]
  #v(0.3em)
  #text(size: 10pt)[#super[1]University Name, #super[2]Institution Name]
]
#heading(outlined: false, numbering: none)[Abstract]
Your abstract here.
```
For a Chinese paper, the abstract heading is 摘要 ("Abstract") and the keyword line starts with `*关键词*：` ("Keywords:"), with keywords separated by full-width semicolons `；`.

---

## Pre-submission checklist

- [ ] Compiles with no errors (the student confirms from the web app)
- [ ] Every figure and table referenced in the text; no undefined `@` references
- [ ] Every citation has a bibliography entry; no `[Unverified]` or placeholder left
- [ ] No placeholder text (TODO, FIXME, XXX)
- [ ] Anonymous if the review is blind (authors, acknowledgements, self-citations in third person)
- [ ] Page limit respected (usually excluding references)
- [ ] Consistent notation; every symbol and acronym defined at first use
- [ ] Limitations stated; venue checklist or broader-impact statement if required
- [ ] Reproducibility: hyperparameters, seeds, compute, datasets and their licences
- [ ] Error bars or variance reported, with what they mean (standard deviation or standard error)
