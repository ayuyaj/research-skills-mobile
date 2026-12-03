# Conversion rules, quality checks and chunking

## 1. Input types

| Input | How to read it | Typical problems |
|---|---|---|
| Born-digital PDF (text can be selected) | Text is exact; structure (columns, headings, tables) still has to be worked out | Two-column order, running headers, hyphenated line breaks, tables drawn as loose text |
| Scanned PDF or photo | Read as an image (OCR) | Blur, skew, shadows, curved pages near the spine, small subscripts, faint print |
| Handwriting | Read as an image, slowly | Similar letters and digits (1/7, 0/6, u/v, x/×), crossed-out work |
| Slides | One `##` heading per slide, title as heading, bullets as lists | Text boxes out of order, speaker notes missing |
| Spreadsheet | One table per sheet, sheet name as heading | Cell values only (formulas are not visible unless shown), merged header cells, very wide sheets |
| Word document | Headings and lists usually clear | Tracked changes and comments (ask whether to keep them) |

Ask for better photos when a page is too blurred or cut off to read: it is faster than marking half a page `[illegible]`.

## 2. Markdown conventions

**Headings.** `#` for the document title (once), `##` for sections, `###` for subsections, `####` below that. Use the section numbering as evidence ("3", "3.1", "3.1.2" give levels 2, 3, 4). Keep the numbers in the heading text. Do not turn bold run-in phrases at the start of a paragraph into headings unless they act as headings in the original.

**Reading order.** Two columns: the whole left column, then the whole right column, unless a heading, figure or table spans both columns (then read above it in both columns, then the spanning item, then below it). Boxes, margin notes and footnotes go after the paragraph they relate to, as a quote block (`> `) for boxes.

**Text.**
- Join lines into paragraphs; separate paragraphs with a blank line.
- Remove hyphens that only split a word across a line ("photo-\nsynthesis" → "photosynthesis"), but keep real hyphens ("well-known").
- Keep the original spelling, capitalisation, punctuation and emphasis (`*italic*`, `**bold**`).
- Lists: `-` for bullets, `1.` for numbered lists; keep the original labels (a), (b), (i) as written text when they matter (exam questions).
- Footnotes: `[^1]` at the mark and `[^1]: text` at the end of the section.
- Code or program output: fenced code blocks.
- Drop running headers/footers, page numbers and watermarks unless asked to keep page markers, written as `<!-- page 7 -->` on its own line.

**Tables.**
- Simple grid: a Markdown table with a header row.

```markdown
| Metal | Reaction with water | Product |
|---|---|---|
| Sodium | Fast | NaOH + H₂ |
| Iron | Very slow (rusts) | Fe₂O₃ |
```

- Merged cells, multi-row headers or nested tables: HTML, so the structure survives.

```html
<table>
  <tr><th rowspan="2">Group</th><th colspan="2">Score</th></tr>
  <tr><th>Before</th><th>After</th></tr>
  <tr><td>A</td><td>12.5</td><td>15.0</td></tr>
</table>
```

- Keep units (in the header if they are there), signs, decimal places and footnote marks exactly. Empty cells stay empty; unreadable cells get `[?]`.
- A table that continues on the next page is merged into one table, with a note in "Places to check".
- The caption ("Table 2: …") goes on its own line directly above the table.

**Formulas.**
- Inline: `$E = mc^2$`. Displayed: on their own lines between `$$` markers. Numbered: `\tag{3}` inside the display.
- Multi-line derivations: `\begin{aligned} … \end{aligned}` with `&` at the alignment points and `\\` between lines.
- Common traps: `\times` versus the letter x; `\cdot`; primes `f'(x)`; `\left( … \right)` for tall brackets; `\frac{a}{b}` (check which part is over the bar); `\sqrt[n]{x}`; vectors `\vec{v}` or `\mathbf{v}`; units upright with `\mathrm{m\,s^{-1}}`; chemical formulas as plain text with subscripts (H₂O) or `\mathrm{H_2O}`.
- Plain-text option (if the student asks): `x^2 + 3x - 4 = 0`, `(a + b)/(c - d)`, `sqrt(2)`.

**Figures.** `![Figure 3: Life cycle of a frog](figure-3)` where the figure is, then the caption text if it is longer than a short title. A description of the figure's content is added only on request, starting with "Description:" so it is not mistaken for original text.

**Uncertainty marks.**
- `[illegible]`: cannot be read at all.
- `word[?]`, `3.7[?]`: best reading, not certain.
- `[missing: cut off at page edge]`, `[missing: covered by a hand]`: part of the page is not visible.
- Never fill a gap with a plausible guess, especially numbers, names, dates, formula symbols and table cells.

## 3. Quality checklist (run before handing over)

1. **Coverage**: every requested page is converted; the status block lists the page range done and what remains.
2. **Order**: read the first and last sentence of each column or section in the output against the page; no paragraph is out of place.
3. **Headings**: levels are consistent (no jump from `#` to `###`), numbering matches the original.
4. **Tables**: rows × columns match the original for each table; headers are correct; numbers checked cell by cell for at least the first and last rows and any totals.
5. **Formulas**: each display formula re-read against the image symbol by symbol; brackets balanced; every `$` and `$$` closed.
6. **Numbers and names**: dates, values, units, references and names match exactly.
7. **Nothing summarised or rewritten**; no added explanations inside the converted text.
8. **Marks counted**: the number of `[?]`, `[illegible]` and `[missing: …]` marks matches the status block, and each is listed under "Places to check" with its page.

## 4. Chunking for search and note tools

Chunks are small, self-contained pieces of a document, each labelled with where it came from, so a search tool can find and show the right piece.

**Rules** (the same as the original's chunker):
1. Go through the Markdown line by line, keeping a heading path: when a heading of level L appears, remove every heading at level L or deeper from the path, then add the new heading. The path is written `H1 > H2 > H3`.
2. Each heading starts a new section; the text up to the next heading (including the heading line itself) belongs to the current path.
3. A section longer than the limit (default 2000 characters) is split at blank lines (paragraph boundaries): paragraphs are added to a piece while it stays within the limit (counting the blank line between paragraphs as 2 characters); a single paragraph longer than the limit is cut into limit-sized pieces.
4. Empty sections are skipped. Pieces of the same section share its heading path.
5. Lines starting with `#` inside a fenced code block are not headings (an improvement over the original's simple rule).

**Record format** (one per chunk):

```json
{"id": "<source-slug>-<index>", "index": 0, "heading": "Section > Subsection", "text": "...", "chars": 123, "source": "<file name>"}
```

The source slug is the file name in lower case with every run of characters other than a–z and 0–9 replaced by a single hyphen (`Biology Notes.pdf` → `biology-notes-pdf`).

**Worked example** (limit 100 characters, source `Biology Notes.pdf`):

```markdown
# Photosynthesis

Plants make food from light.

## Light reactions

Water is split and oxygen is released. ATP and NADPH are made.

Second paragraph about the thylakoid membrane, where the light reactions happen.

## Calvin cycle

Carbon dioxide is fixed into sugar.

# Respiration

Sugar is broken down to release energy.
```

| index | heading | text starts | chars |
|---|---|---|---|
| 0 | Photosynthesis | `# Photosynthesis` + first paragraph | 46 |
| 1 | Photosynthesis > Light reactions | `## Light reactions` + "Water is split…" | 82 |
| 2 | Photosynthesis > Light reactions | "Second paragraph…" | 80 |
| 3 | Photosynthesis > Calvin cycle | `## Calvin cycle` + "Carbon dioxide…" | 52 |
| 4 | Respiration | `# Respiration` + "Sugar is broken…" | 54 |

The "Light reactions" section is 164 characters (82 + 2 + 80), over the limit, so it is split at the blank line into chunks 1 and 2, which share the heading path. When "# Respiration" appears, both earlier headings leave the path, because it is level 1.

Typical limits: 1000–2000 characters for search tools; larger for note apps. Very short chunks (a heading and one line) carry little meaning; if the student's tool allows, merge them with the next chunk of the same parent heading and say so.

## 5. When a dedicated tool is the better choice

Choose by the document, not by a single benchmark: published comparisons disagree about which parser is most accurate.

- **Hundreds of pages, or a whole folder**: a document-parsing tool run in Colab or on a computer (see the Colab reference) is faster than converting in the chat.
- **Born-digital PDFs where speed matters more than perfect layout**: light text-extraction libraries are very fast but weak on formulas, complex tables and scans.
- **Scanned documents with many formulas or complex tables**: dedicated parsing models (for example MinerU, Docling, Marker or olmOCR) or specialist formula-recognition tools do better than plain text extraction. Their output can be pasted back here for checking against the original.
- **Confidential documents**: prefer a tool that runs entirely on the student's own computer over any service that uploads the file. Check the licence before using a tool for anything commercial: some have non-commercial or copyleft terms.
