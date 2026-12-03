# Figure Legends and Journal Requirements

Journal requirements change. The values below were checked against the publisher's public guides in 2026; for a real submission, confirm them in the current guide to authors (if web search is available, look it up; otherwise ask the student to check). Never present a remembered rule as certain.

## Part A. Writing the legend

Conventions distilled from a 2025 set of open-access *Nature Communications* computer-science and AI papers; they were consistent across research articles. Write fresh wording; do not copy published legends.

### Skeleton

1. **`Fig. N |` plus a bold noun-phrase title** naming the whole figure ("Overview of ...", "Comparison of ...", "Performance of ...", or a finding phrase). No numbers or results in the title line.
2. **Panels a, b, c ..., each in present tense, telegraphic style**, often without a subject: "a, Comparison of the four training paradigms. b, Distribution of samples in the pre-training dataset."
3. **Statistics inside the legend**: the *n* and what it counts, the error type and the test, for example "mean ± 95% CI (n = 1,373 patients); one-way ANOVA with Tukey correction."
4. **Source data line** at the end: "Source data are provided as a Source Data file."

### Tense

- What the reader sees: **present** ("are shown as cyan sticks", "depicts").
- How it was made: **past** ("was performed", "was adapted from").

### Self-containment

A legend must make sense away from the main text. Include colour and shape mappings, sample sizes, units and key numeric anchors (a structure ID, an RMSD, a scale), and what boxes, colours or line styles mean.

### Display labels inside the figure

Start ordinary legend entries with a capital ("Tuned XGBoost", "+ Semantic guidance"); keep canonical spelling exactly (XGBoost, RNA-seq, GPT-5.2, RF). Prose sentences in the legend follow normal grammar. Never apply automatic title-casing.

### Optional claim-closing sentence

The final sentence may state the inference a panel supports ("..., indicating that ..."). Use sparingly and only when the panel really supports it.

### Review and perspective figures

When a figure collects other people's published systems, give each sub-panel a one-line characterisation and add an attribution line for adapted material (for example "adapted with permission from refs. 16,17"). Any adapted panel needs permission and attribution.

### Tables

Same shape: **`Table N |` plus a noun phrase**, with detail pointed to Methods ("Detailed specifications are provided in Methods.").

### Length

- *Nature* (flagship): the complete legend below **250 words**.
- *Nature Machine Intelligence*: no current per-legend number on its live pages; an older official guide said below 300 words. Aim for 150–250 and treat 300 as an advisory ceiling. Its article format has been described as up to 6 main display items and up to 10 Extended Data items; confirm.
- *Nature Communications* and other journals: check the current instructions before enforcing a number.
- Count the whole legend (title plus all panels), not each panel.

### Legend template

```text
**Fig. N | [Noun-phrase title].** a, [What panel a shows, present tense]. b, [...]. c, [...].
Data are [mean ± s.d. | median and interquartile range | mean ± 95% CI]; n = [number] [unit: independent experiments / mice / patients / random seeds].
[Test], [two-sided], [correction]; exact P values are shown [in the panel / in Source Data].
Scale bars, [length] µm. [Colour key, if not labelled directly.]
Source data are provided as a Source Data file.
```

Leave every bracket for the student to fill from their data; never fill numbers in.

## Part B. Flagship *Nature* figure requirements

### Stage gate (record one before auditing)

- **Initial submission:** figures may be embedded in the Word or PDF manuscript with the legend on the same page; resolution only needs to let referees evaluate the data. Production artwork is not required. Still run the statistics, source-data and image-integrity checks. Do fail a figure whose data are unreadable, misrepresented, incomplete or impossible to assess.
- **Revision:** follow the public guide and the editor's instructions.
- **Accepted in principle:** supply production-quality main figures and Extended Data, each with its own file rules.

### Legend rules

Below 250 words; a brief title sentence; a concise description of each panel; no narrating of results and no duplicating Methods; definitions needed to read the figure alone; exact *n*, replicate definition, centre and spread, error bars, test, correction and P-value display; adaptations and permissions for third-party material.

### Production dimensions and typography (main figures)

- Width 89 mm (single column) or 183 mm (double column); height at most 170 mm, leaving room for the legend.
- Ordinary text 5–7 pt at final size; panel labels 8 pt bold upright lowercase (a, b, c).
- One sans-serif typeface, preferably Arial or Helvetica; a monospaced font for amino-acid sequences.
- Text editable, not outlined, fonts embedded (TrueType Type 2 or 42).
- Panels in alphabetical order where practical; little unused space.

### Main-figure production files

Vector artwork with editable layers: preferred `.ai`, `.eps` or editable `.pdf`; also accepted when properly prepared: layered Photoshop, PowerPoint converted to PDF, plain `.svg`, Excel, `.ps`. A flattened JPEG, TIFF or PNG is not a final main-figure file even if the workflow made one for preview. Embed all components; aim for under 50 MB per file.

### Extended Data files (different rules)

RGB; no more than 300 dpi; at most 10 MB each; JPEG preferred, or TIFF or EPS; each item fits on one page with its legend; filename pattern based on the corresponding author's surname and the Extended Data number, as the journal specifies. Do not mix the main-figure and Extended Data routes.

### Accessibility and image integrity

- Axis lines and tick marks present; every axis labelled with units in parentheses.
- No background gridlines, drop shadows, decorative icons, patterns, overlapping labels or coloured text.
- Accessible palette; never rely on red/green or rainbow scales.
- RGB artwork; photographs at least 300 dpi, 450 dpi preferred.
- Scale bars (not magnification factors), with editable labels.
- For microscopy, gels and blots: record raw-file provenance, crop, contrast, gamma, pseudo-colour, stitching, lane rearrangement and processing software.

### Delivery audit table

| Item | Stage | Required contract | Current file / evidence | Status | Action |
|---|---|---|---|---|---|

Before approval: code review checklist on the plotting source, glyph-size check on the exported PDF, overlap check after every layout change, panel-by-panel inspection at final size, and confirmation that preview files are not labelled as accepted upload formats.

### Official pages to check

- Nature initial submission: https://www.nature.com/nature/for-authors/initial-submission
- Nature formatting guide: https://www.nature.com/nature/for-authors/formatting-guide
- Preparing figures (specifications): https://research-figure-guide.nature.com/figures/preparing-figures-our-specifications/
- Building and exporting figure panels: https://research-figure-guide.nature.com/figures/building-and-exporting-figure-panels/
- Image integrity policy: https://www.nature.com/nature-portfolio/editorial-policies/image-integrity
- For microscopy-heavy image QA, the Journal of Cell Biology figure guidelines: https://rupress.org/jcb/pages/fig-vid-guidelines
