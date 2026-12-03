# Build rules for a code tool

Use only when a code or analysis tool that can create files is available in the chat. Implement [format-spec.md](format-spec.md) and these rules, then check the result with the SKILL's Step 5 checklist.

## Units

| Unit | Value |
|---|---|
| DXA (twentieth of a point) | 1440 = 1 inch, 567 ≈ 1 cm |
| Half-points (font size, `w:sz`) | 24 = 12 pt |
| Border size (`w:sz` on borders, eighths of a point) | 12 = 1.5 pt, 6 = 0.75 pt |
| EMU (images) | 914400 = 1 inch, 360000 = 1 cm |

A4 = 11906 × 16838 DXA; margins 1418; content width 9070.

## Chinese-paper formatting rules

1. **Page**: A4 with 2.5 cm margins, set explicitly rather than relying on the tool's default.
2. **Fonts in three slots.** Set `ascii`, `hAnsi` and `eastAsia` for every style (python-docx: also set `w:eastAsia` on `w:rFonts`). A single font name only sets the Latin slot, so Chinese falls back to the Normal font, or English shows in SimSun/SimHei.
3. **Override the built-in heading styles** by their exact IDs (`Heading1`, `Heading2`, `Heading3`) and include `outlineLevel` (0, 1, 2) so the table of contents finds them.
4. **Heading numbers**: H1 text carries the Chinese numeral (一、引言). H2/H3 use Word list numbering with one numbering definition per chapter (two Arabic levels: "%1.%2" style rendered as "c.s" and "c.s.ss" with the chapter number as a literal prefix), so numbers restart every chapter and update when sections move. Never use a Chinese-counting format inside a multi-level list (it produces "二.4").
5. **Captions**: Word `SEQ` fields with a per-chapter identifier (e.g. `table_c1`, `figure_c3`) after a literal "表 1-" / "图 3-" prefix. Pass only the description; never type the number into the text.
6. **Three-line table**: header cells top 1.5 pt, bottom 0.75 pt; body cells no borders except the last row's bottom 1.5 pt; left/right none; no header fill; inside lines none. Column widths must add up to the content width (9070 DXA on A4 with these margins).
7. **Block formula**: 1 × 3 borderless table, widths 567 / 7936 / 567, every border (including inside lines) none, cells vertically centred, middle paragraph centred, right paragraph right-aligned "(n)". The formula is native Word math (OMML). If no LaTeX-to-OMML converter is available, put the linear form inside an `m:oMath` run and tell the student to select it in Word and choose "Professional" to build it up. Never leave raw `$$` LaTeX in the final file, and never use an image.
8. **Inline math detection must be strict** (see the SKILL's Step 2): no plain numbers, English words or ordinary brackets.
9. **Citations** matching `\[\d+\]` become superscript runs.
10. **Table caption paragraph**: override the Normal first-line indent to 0.

## Editing an existing file

- Keep the student's template: change the content, not the document's style definitions.
- Give each new paragraph the same style as its neighbours of the same kind (body text, heading, caption).
- Make every change reviewable: record it as a tracked change, so the student can accept or reject each one in Word or WPS.
- After saving, open the file again and confirm that it opens and that only the intended paragraphs changed.
