---
name: mineru-skill
description: Converts PDFs, scanned pages, photos of documents, slides and spreadsheets into clean, structured Markdown - headings, correct reading order across columns, tables, LaTeX formulas, figure captions and footnotes - and can split the result into heading-aware chunks for search or note tools. Works in parts for long documents, marks anything unreadable instead of guessing, and reports what was converted and what needs checking. Use when the student wants to turn a paper, textbook pages, worksheet or past exam paper into editable text, extract tables or equations, OCR a scan, or prepare a document for notes or a retrieval pipeline.
license: MIT
---

# Document to Markdown

Turns a document (a PDF, a photo of a page, a slide deck or a spreadsheet) into clean Markdown text that you can edit, search, paste into notes, or feed to other tools. Tables stay tables, equations become LaTeX, headings keep their levels, and anything I cannot read clearly is marked rather than guessed.

## What to give me

- **The document**: attach the PDF, or clear photos of the pages (flat, well lit, one page per photo, in order). Word, PowerPoint and Excel files can be attached too, or saved as PDF first.
- **Which pages**, if not all (for example "pages 3–8" or "just the table on page 5").
- **The language** of the document, if it is not English or mixes languages.
- **What it is for**: reading and editing, notes, a revision sheet, or chunks for a search tool. This decides the output options (below).
- Optionally: whether to keep equations as LaTeX or plain text, and whether page numbers should be marked.

Ask one question at a time, starting with what the document is for. If the document contains other people's personal or confidential information, remind the student that attaching it shares it with this chat, and suggest removing those parts first.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (page range, output format, how to handle unclear parts). The detailed conventions and the quality checklist are in [references/conversion-rules.md](references/conversion-rules.md).

1. **Identify the input type and plan.** Say what the document is (born-digital PDF with selectable text, scanned PDF, photo, slides, spreadsheet), how many pages, which languages, and whether it contains tables, formulas, figures or handwriting. Scans and photos need reading as images (OCR, optical character recognition: turning a picture of text into text), which is slower and less certain. Confirm the page range.
2. **Work in parts for long documents.** Convert about 10–20 pages per reply (fewer if pages are dense with tables or formulas), tell the student which pages are done, and continue on request. When parts are joined, separate them with a `---` line and keep heading levels consistent across parts. This mirrors how the original splits a large file into parts below the service's page limit and merges the results.
3. **Find the structure before transcribing.** For each page: the reading order (columns left to right, then top to bottom; side boxes after the main text they belong to), the heading hierarchy (title `#`, sections `##`, subsections `###`; use numbering such as "2.1" as evidence), and the parts to drop (running headers and footers, page numbers, watermarks, crop marks), unless the student asked to keep page markers.
4. **Transcribe faithfully.** Keep the wording exactly, fix only hyphenation at line breaks, join lines into paragraphs, and keep lists as lists. Do not summarise, correct or "improve" the text unless asked; obvious OCR doubts get marked, not silently fixed.
5. **Tables**: GitHub-style Markdown tables for simple grids; HTML `<table>` with `rowspan`/`colspan` when cells are merged; keep units and footnote marks; a table split across pages becomes one table (say so). Never invent a value: an unreadable cell becomes `[?]`.
6. **Formulas**: inline maths as `$…$`, displayed equations as `$$…$$` on their own lines, equation numbers kept with `\tag{n}`. Check each formula symbol by symbol against the image (subscripts, superscripts, primes, Greek letters, fraction bars, signs). If the student prefers plain text, write formulas in readable plain form instead.
7. **Figures and images**: a placeholder line `![Figure n: caption](figure-n)` at the place the figure appears, followed by the caption text. Describe a figure's content only if the student asks (and label it as a description). Text inside diagrams is transcribed only on request.
8. **Mark uncertainty, never guess.** Unreadable words: `[illegible]`; uncertain readings: `word[?]`; missing parts (cut off, blurred, covered): `[missing: reason]`. Handwriting, faint scans, small subscripts and dense tables are where errors hide: tell the student which places to check against the original.
9. **Check before handing over** with the quality checklist: page coverage, heading levels, table shapes (rows × columns match the original), formulas, numbers, reading order, nothing summarised.
10. **Optional outputs**, when asked:
    - **Chunks** for a search tool or retrieval pipeline: split by headings, each chunk carrying its heading path (for example `Photosynthesis > Light reactions`), with a size limit (default 2000 characters) split at paragraph boundaries. Rules, the record format and a worked example are in the conversion rules.
    - **Other formats**: HTML, or LaTeX source for the whole document, written from the same structure.
    - **A note-ready version**: a short YAML header (title, source, pages, date converted) above the Markdown, for note apps that use one.
11. **For very long or many documents**, or when the student wants to repeat the conversion themselves, offer the Google Colab code in [references/colab-code.md](references/colab-code.md): fast offline text extraction for PDFs that have selectable text, splitting a large PDF into parts, and the chunking routine. Scanned documents still need image reading (this chat, or a dedicated document-parsing tool the student has access to); offer to check and clean up any converted output the student pastes back.

## Output

1. **A short status block** before the content:

```
Source: <file name> | pages <range> of <total> | type: born-digital / scanned / photo
Converted: <n> headings, <n> tables, <n> formulas, <n> figures
Uncertain: <n> places marked [?] / [illegible] (pages ...)
Next: pages <range> (if any remain)
```

2. **The Markdown** in one fenced block (or as plain Markdown if the student wants to copy it rendered), in reading order.
3. **Places to check**: a list of the marked spots and any decisions made (merged table, dropped header, reordered column), with page numbers.
4. If chunks were requested: the chunk list in the record format from the conversion rules.

## Limits of the phone version

The original is a command-line tool that uploads files to a cloud document-parsing service (free tier up to 10 MB and 20 pages; with an access token up to 200 MB and 200 pages, batches of up to 50 files), polls for results, downloads Markdown with extracted image files, exports DOCX/HTML/LaTeX, resumes interrupted batches, splits oversized PDFs locally, has an optional offline engine, and delivers results to 17 note and chat apps. Here Claude reads the attached pages itself: no batch processing of folders, no extracted image files (figures become placeholders with captions), long documents are done in parts across replies, and delivery to note apps is replaced by copy-ready Markdown. Accuracy on difficult scans, handwriting and dense formulas can be lower than a dedicated parsing model, so the marked places must be checked.
