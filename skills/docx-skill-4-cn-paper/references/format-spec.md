# Chinese academic paper format specification

Defaults for course papers and theses. A school's own template or rules take priority.

## Chinese font-size names

| Name | Pinyin | Points | docx-js `size` (half-points) |
|---|---|---|---|
| 小二 | xiao er | 18 pt | 36 |
| 三号 | san hao | 16 pt | 32 |
| 四号 | si hao | 14 pt | 28 |
| 小四 | xiao si | 12 pt | 24 |
| 五号 | wu hao | 10.5 pt | 21 |

Fonts: **SimSun** (宋体, Song typeface, for body text), **SimHei** (黑体, Hei/sans typeface, for headings).

## Page

- A4: 11906 × 16838 DXA (21 × 29.7 cm). Margins 2.5 cm (1418 DXA) on all sides. Content width 9070 DXA (16 cm).
- Footer: centred page number (optionally "第 X 页 共 Y 页", i.e. "page X of Y").

## Styles

| Element | Chinese font | English / numbers | Size | Weight | Alignment | Spacing | Indent |
|---|---|---|---|---|---|---|---|
| Paper title | SimHei | Cambria Math | 18 pt (小二) | bold | centre | 12 pt after | none |
| Author line | SimHei | Cambria Math | 12 pt | regular | centre | 9 pt after | none |
| "Abstract" heading (摘要) | SimSun | — | 12 pt | bold | centre | 6 pt after | none |
| Keywords line (关键词：) | SimSun | Cambria Math | 12 pt | label bold | left | — | none |
| Body (Normal) | SimSun | Cambria Math (Times New Roman acceptable) | 12 pt (小四) | regular | justified/left | single (alternatives: exactly 20 pt, or 1.5 lines); 0 pt before/after | first line 2 characters (480 DXA) |
| Heading 1 | SimHei | Cambria Math | 16 pt (三号) | bold | centre | 1.2 lines | none |
| Heading 2 | SimHei | Cambria Math | 14 pt (四号) | bold | left | 1.5 lines, 6 pt before/after | none |
| Heading 3 | SimHei | Cambria Math | 12 pt (小四) | bold | left | 1.5 lines, 6 pt before/after | none |
| Figure / table caption | SimSun | Cambria Math | 11 pt | bold | centre | single, 6 pt before, 3 pt after | none |
| Reference entry | SimSun | Cambria Math | 12 pt | regular | left | single | hanging 2 characters |

(The original's text gives 1.1 lines for Heading 3; its template uses 1.5 lines. Either is acceptable; follow the school if it specifies.)

English letters and numbers must not fall back to SimSun or SimHei: set the Western font separately from the Asian font in every style, including headings, captions and the title.

## Numbering

| Level | Shown as | How |
|---|---|---|
| Heading 1 | 一、引言 | Chinese numeral typed in the heading text (一、二、三…) |
| Heading 2 | 1.1 研究背景 | automatic, chapter.section, restarts each chapter |
| Heading 3 | 1.1.1 研究现状 | automatic, chapter.section.subsection |
| Table caption | 表 1-1 符号说明 | above the table; "表 chapter-number" |
| Figure caption | 图 1-1 系统架构图 | below the figure; "图 chapter-number" |
| Block formula | (1) or (1-1) | right-aligned on the formula line |

Rule: never use Chinese counting (一, 二) inside a multi-level list for Heading 1, because the lower levels then show "二.4" instead of "2.4". Either type the Chinese numeral into the H1 text and number H2/H3 with Arabic-only levels per chapter, or (Word on a computer) tick **Legal style numbering** for levels 2–3.

## Three-line table (三线表)

- Caption above, centred, no indent.
- Top line 1.5 pt; line under the header row 0.75 pt; bottom line 1.5 pt (under the last row).
- No vertical lines, no lines between body rows, no shading on the header.
- Table width = content width (16 cm); column widths add up exactly to it.
- Cell padding about 0.14 cm top/bottom, 0.21 cm left/right.

```
            表 1-1  符号说明
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   1.5 pt
   符号            说明
────────────────────────────────────────   0.75 pt
   S               状态空间
   A               动作空间
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   1.5 pt
```

## Block formula layout

A borderless 3-column, 1-row table (all borders including inside lines set to none), cells vertically centred, single spacing:

```
┌──────────┬──────────────────────────┬──────────┐
│  1 cm    │  formula (centred)       │   (n)    │
│ 567 DXA  │       7936 DXA           │ 567 DXA  │
└──────────┴──────────────────────────┴──────────┘
          no visible borders
```

The formula is a native Word equation, not an image and not raw `$$` text. Inline math: italic variables in the body font (e.g. *x*ₙ, π*), or a native inline equation.

## Citations and references

- In-text citations `[1]`, `[2]` are superscript and numbered in order of first citation.
- Reference list on a new page, under a Heading 1 "参考文献" (References), one numbered paragraph per entry `[1] …`, hanging indent.

GB/T 7714-2015 templates (tag in square brackets shows the type):

| Type | Tag | Pattern |
|---|---|---|
| Journal article | [J] | Author. Title[J]. Journal, Year, Volume(Issue): Start–End pages. |
| Book (monograph) | [M] | Author. Title[M]. Place of publication: Publisher, Year: pages. |
| Thesis / dissertation | [D] | Author. Title[D]. Place: Institution, Year. |
| Conference paper | [C] | Author. Title[C]//Conference proceedings name. Place: Publisher, Year: pages. |
| Online resource | [EB/OL] | Author. Title[EB/OL]. (publication date)[date cited]. URL. |

Notes: list up to three authors, then "等" (Chinese sources) or "et al." (others); family name first for Western authors (e.g. "SMITH J"); English titles keep their original language. Fill only fields the student supplied; mark missing ones.

## Document order

Title → author line → Abstract (摘要) → Keywords line → **page break** → table of contents (if required, built from heading styles) → chapters → **page break** → References.

## Setting it up by hand (Word, WPS Office)

Full style editing works best in Word or WPS on a computer or in WPS Office on a phone/tablet; the Word mobile app allows only limited style changes. Do the setup once, then paste the text.

1. **Page**: Layout → Margins → Custom: 2.5 cm on all four sides; Size: A4.
2. **Normal style**: modify → Font: Asian text SimSun, Latin text Cambria Math or Times New Roman, 12 pt → Paragraph: first-line indent 2 characters, line spacing single, 0 pt before and after.
3. **Heading 1–3 styles**: modify each to the table above (SimHei for Asian text, the Latin font for Western text, size, bold, alignment, spacing, no indent).
4. **Heading numbers**: type 一、二、… into each H1 by hand. For H2/H3, define a multilevel list with Arabic numbers linked to Heading 2 and Heading 3, restarting after each Heading 1; or type the numbers by hand and ask for a numbering check.
5. **Captions**: References → Insert Caption → New Label "表" (tables) and "图" (figures) → Numbering → include chapter number, separator "-" (needs numbered chapter headings); otherwise type "表 1-1" etc. and ask for a check. Set the Caption style to 11 pt SimSun bold, centred, no indent.
6. **Three-line table**: select the table → Borders → No Border → add Top Border and Bottom Border at 1.5 pt → select the header row → Bottom Border at 0.75 pt.
7. **Numbered equation**: insert a 1 × 3 table, widths 1 cm / 14 cm / 1 cm, no borders; middle cell: Insert → Equation, paste the linear (LaTeX-style) form, centre it; right cell: "(n)", right-aligned; set the row to vertically centred.
8. **Superscript citations**: select `[n]` → Superscript (Ctrl+Shift+= on a computer).
9. **Page breaks**: Insert → Page Break after the keywords and before References.
10. **Footer**: Insert → Page Number → bottom centre.
11. **Table of contents**: References → Table of Contents (works only if headings use the Heading styles).
