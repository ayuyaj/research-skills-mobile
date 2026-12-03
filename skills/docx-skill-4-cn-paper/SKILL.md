---
name: docx-skill-4-cn-paper
description: Creates, converts, edits and checks Word (.docx) documents that follow Chinese academic paper formatting - A4 with 2.5 cm margins, SimSun body and SimHei headings, chapter-based heading and caption numbering, three-line tables, numbered block formulas, superscript citations and GB/T 7714 references. Use when the student wants a course paper, thesis chapter or report formatted to Chinese university standards, wants Markdown or notes turned into such a Word document, or wants an existing .docx edited or checked against these rules.
license: MIT
---

# Chinese Academic Paper Formatting for Word

Helps a student produce or fix a Word document laid out the way Chinese universities expect for course papers, theses and reports: correct fonts and sizes, numbered headings, three-line tables, numbered equations, superscript citations and a GB/T 7714 reference list (GB/T 7714-2015 is China's national standard for citing references).

## What to give me

One of:
- **Content to format**: a Markdown draft, pasted text, or notes, plus the title, author and abstract/keywords if there are any.
- **An existing .docx** (attached) to edit or to check against the rules.
- **A screenshot or photo** of pages, if you only want a formatting check.

And, if your school has its own template or rules (line spacing, English font, heading style), tell me; school rules win over the defaults here. I ask for missing items one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (line spacing option, English font, whether to accept each edit). Explain terms the first time: e.g. **three-line table** (a table with only a thick top line, a thin line under the header row, and a thick bottom line), **DXA** (Word's unit: 1/20 of a point; 567 DXA ≈ 1 cm), **SEQ field** (a Word field that numbers captions automatically).

### Step 1: Pick the task

| Task | Path |
|---|---|
| New document from content | Step 2 then Step 3 |
| Edit an existing .docx | Step 4 |
| Check formatting only | Step 5 |

### Step 2: Prepare the content

Apply these conversion rules to Markdown or pasted text:
1. **Structure**: `#` = paper title; "Abstract"/"摘要" section, then a "Keywords" line (关键词：…; separated by ；); `##` = level-1 heading (chapter); `###` = level-2; `####` = level-3. Skip any hand-written table of contents (a real one is generated).
2. **Strip manual numbers** from headings and captions, because numbering is automatic: "一、引言" → "引言", "1.1 研究背景" → "研究背景", "图 3-1 系统" → "系统". Level-1 headings keep the Chinese numeral in the text (一、二、三…); see the numbering rules.
3. **Citations** written `[n]` become superscript.
4. **Math**: `$…$` is inline math; `$$…$$` is a block formula that gets the next equation number in its chapter. Only treat text as math if it really is: Greek letters, sub/superscript characters (xₙ, x²), math symbols (∑ ≤ ∈ → ±), starred symbols (π*, Q*) or explicit `$…$`. Plain numbers (1992), English words (Agent, Watkins) and ordinary brackets (1992) are **not** math.
5. **Tables** become three-line tables with the caption **above**; **figures** get the caption **below**.
6. **Page breaks** after the keywords (end of the abstract page) and before the reference list.
7. **Lists** use real Word list numbering, never typed bullet characters (•).

Show the student the resulting outline (headings with their future numbers, list of tables, figures and equations) before building.

### Step 3: Build the document

Follow the full specification in [references/format-spec.md](references/format-spec.md).

- **If a code or analysis tool that can create files is available** in this chat: build the .docx there (python-docx, or docx for JavaScript, whichever is present), implementing the spec and the critical rules in [references/build-rules.md](references/build-rules.md). Then re-open the file and check it with the Step 5 checklist before offering the download.
- **Otherwise**: give (a) the fully prepared text in Markdown, with headings, captions and equation numbers written out as they should appear, and (b) the one-time setup guide in [references/format-spec.md](references/format-spec.md) for applying the styles in Word, WPS Office or the Word mobile app (set up Normal, Heading 1–3 and caption styles; make a three-line table; number captions with Insert Caption; lay out numbered equations). Equations are given in LaTeX-style linear form that Word's equation editor accepts (Insert → Equation, then paste).

### Step 4: Edit an existing .docx

1. Read the attached document. Keep the student's template: **never** replace its styles; new paragraphs copy the style of a neighbouring paragraph of the same kind (heading, body, caption).
2. Make **minimal edits**: change only what the student asked for. Do not silently rewrite content.
3. Return a change table: `# | Location (section / paragraph start) | Original | Revised | Reason`. The student can accept each change.
4. **If a code tool can edit and save .docx files**: apply the accepted changes as tracked changes (author "Claude" unless the student names another), preserving each run's formatting; insert new tables and formulas with the three-line and three-column layouts from the spec; then check with Step 5 and offer the file. Otherwise the student applies the change table by hand, ideally with Track Changes switched on in Word or WPS.
5. Old `.doc` files: ask the student to re-save as `.docx` (Word, WPS or Google Docs can do this) before editing.

### Step 5: Formatting check

Check the document (from the file, or from screenshots) against this list, and report each item PASS / FAIL with location and fix:

- [ ] A4, margins 2.5 cm all round.
- [ ] Body: SimSun (Chinese) + Cambria Math or Times New Roman (English and numbers), 12 pt (小四), first-line indent 2 characters, single line spacing (or the school's chosen option), 0 pt before/after.
- [ ] Headings: SimHei bold; H1 16 pt centred; H2 14 pt left; H3 12 pt left; English letters and numbers in headings not in SimSun/SimHei.
- [ ] Numbering: H1 "一、…", H2 "1.1", H3 "1.1.1", restarting each chapter; no "二.4"-style mix of Chinese and Arabic numerals.
- [ ] Captions: 11 pt SimSun bold centred, no indent; tables "表 章-序" above, figures "图 章-序" below; numbers continuous within each chapter.
- [ ] Every table is a three-line table: 1.5 pt top and bottom, 0.75 pt under the header, no vertical lines, no other lines, no header shading.
- [ ] Block formulas: centred, number "(n)" right-aligned on the same line, no visible table borders; not left as raw `$$` LaTeX or as pictures of equations.
- [ ] Citations `[n]` superscript and numbered in order of first appearance; every citation has a reference entry and vice versa.
- [ ] Reference list in GB/T 7714-2015 form with the right type tags ([J], [M], [D], [C], [EB/OL]…), hanging indent.
- [ ] Abstract page ends after keywords; references start on a new page; centred page number in the footer; table of contents generated from heading styles (if required).
- [ ] No typed bullet characters; no empty paragraphs used for spacing.

### Guardrails

- Never invent references, page numbers, DOIs or publication details. Reference entries are formatted only from information the student gives; any missing field is marked `[missing: publisher]` etc. If web search is available, it can help find missing details, but each one is marked for the student to check.
- Do not change the meaning of the student's text while formatting.

## Output

- **New document**: the outline, then either the downloadable .docx plus the Step 5 check results, or the formatted Markdown plus the style setup guide.
- **Edit**: the change table, then the edited .docx (if a tool could produce it) and the Step 5 results.
- **Check**: a PASS/FAIL table with locations and fixes, most serious first.

## Limits of the phone version

- The original generated and edited .docx files with Node.js and Python scripts (docx-js, LaTeX-to-Word-equation conversion, three-line table and formula XML insertion, unpack/pack/validate, LibreOffice conversion, comment and tracked-change helpers). Here a file is produced only if the chat has a code tool that can create files; otherwise the student gets the formatted text and step-by-step style instructions for Word or WPS.
- Converting `.doc` to `.docx`, rendering pages to images and accepting all tracked changes automatically are left to the student's word processor.
