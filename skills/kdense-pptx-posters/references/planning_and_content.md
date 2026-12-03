# Planning: requirements, size and scale, source-bound content, the manifest

## 1. Requirements come first

There is no universal poster size, orientation, grid, body font, margin, image DPI, word count or number of columns. Confirm the current organizer and printer rules, record each as a source with an exact ID, and design against them. Generic advice is allowed only when it is labelled as a project heuristic; never turn a heuristic into a conference or accessibility requirement.

Record these separately:

- physical trim width, height and orientation;
- bleed on each edge;
- safe margin inside the trim;
- PowerPoint canvas width and height;
- the uniform scale from canvas to physical artboard;
- conference maximum dimensions, orientation and delivery format (PDF, PPTX, both, other);
- printer trim, bleed, margin, scaling permission, colour mode (RGB, CMYK, printer-managed) and proof requirements;
- final-output minimum font size and minimum raster DPI, each labelled as a heuristic or tied to an exact source;
- required font faces, whether they are installed where the file will be edited and exported, embedding permission, and how substitution will be checked.

Conference examples show why nothing is a preset (dated examples only): one computing conference allocated a 48 × 48 in space, recommended no more than 45 in on either side and allowed up to 47 in, saying A0 or A1 could be acceptable; another required posters to fit an A1 space (84.1 × 59.4 cm). Board size, maximum poster size, submission-file format and physical print size can each be different rules. School science fairs have their own rules: check the actual instruction sheet.

## 2. Six concepts to keep apart

1. **Physical trim size**: finished width and height after cutting.
2. **Bleed**: artwork extending beyond each trim edge, when the printer requires it.
3. **Physical artboard**: trim plus bleed on both sides, `artboard = trim + 2 × bleed`.
4. **Safe margin**: inset inside the trim edge for content that must not be cut.
5. **PowerPoint canvas**: the slide width and height stored in the file.
6. **Print or export scale**: the uniform conversion from canvas to artboard.

Effective image DPI and final font size depend on the physical placement, not just the canvas.

### PowerPoint's size limit

Microsoft's current guidance limits each custom slide dimension to 1 to 56 inches (2.54 to 142.24 cm), and all slides in a file share one size. Pixel values do not get around this. If the artboard is larger than 56 in on an edge:

- choose a smaller canvas with exactly the artboard's aspect ratio;
- record the uniform scale and confirm that the printer allows scaling;
- scale design font sizes so the final printed sizes are right;
- calculate image DPI at the final printed placement.

Never scale width and height independently.

### Scale equations

```text
scale_x = artboard_width / canvas_width
scale_y = artboard_height / canvas_height        scale_x must equal scale_y (tiny rounding tolerance)

final_font_pt        = design_font_pt × scale
final_placed_width   = design_width_in × scale
effective_dpi_x      = image_width_px / final_placed_width_in      (same for y; use the lower value)
safe inset on canvas = (bleed + safe_margin) / scale
```

Worked example (numbers for practice only): a printer asks for a 72 × 36 in trim with 0.25 in bleed and a 1 in safe margin, and allows scaling. Artboard = 72.5 × 36.5 in, too wide for PowerPoint. Canvas 56 in wide gives scale = 72.5 / 56 = 1.2946, so canvas height = 36.5 / 1.2946 = 28.193 in (check: 72.5 / 56 and 36.5 / 28.193 agree to four decimals). A design size of 28 pt prints at 36.2 pt. The safe inset on the canvas is (0.25 + 1) / 1.2946 = 0.966 in. A 3000-pixel-wide image placed 10 in wide on the canvas prints 12.95 in wide, so its effective DPI is 3000 / 12.95 = 232.

### Bleed and safe area

Bleed and safe margin are printer-specific; a conference board size establishes neither. The canvas maps to the full artboard including bleed. Text must always stay inside the safe inset. Only intentional imagery (a background band, for example) may extend into the bleed, and then only when marked `allow_in_bleed: true`. PowerPoint generation is not a press-ready preflight: the printer confirms crop, trim, bleed, substrate and proofing.

## 3. Layout

Choose a grid only after content, orientation, language direction and dimensions are known.

- One broad column or a sequence of panels suits a single narrative path.
- Two columns can work for comparisons or smaller formats.
- Three or more columns shorten lines on wide canvases but make navigation harder.
- An asymmetric grid can emphasise one key result if the reading order stays clear.

No column count is inherently standard or accessible. Keep alignment and spacing consistent, and leave room for the approved content at full size instead of shrinking type. Every text or image element gets an explicit rectangle (x, y, width, height in inches from the top-left corner), listed in reading order. Boxes must not overlap and must stay on the canvas and inside the safe area. The generator avoids groups, charts, SmartArt and overlays so that a box-overlap check means something; a clean box check can still hide rendered text overflow or font substitution, so always look at the file in PowerPoint and at the exported PDF.

### Images

Pictures use contain fitting: the source aspect ratio is kept, the image is centred in its box, and it is never cropped or stretched. Effective DPI uses the final placed size. If the scientific message depends on a crop, make and approve a new image file (new hash, source and alt text) rather than cropping silently. QR boxes must be square, and a QR code must be scan-tested on the final print: pixel count and box size do not guarantee it scans.

### Colour mode

Treat PowerPoint as RGB authoring; the generated file uses opaque sRGB hex colours. If the printer accepts RGB, record that and approve a proof. If the printer converts colour itself, get its profile or process and approve a proof. If the printer requires CMYK, the poster is not print-ready until a printer-approved conversion and proof exist; never call a native PowerPoint PDF CMYK-compliant. Transparency, gradients, photographs and institutional colours can shift in conversion, and contrast calculated on sRGB values does not predict the printed result.

### Resizing later

PowerPoint offers Maximize (can push content off the slide) or Ensure Fit (can shrink content) when the slide size changes. This workflow sets the size before adding content. If someone changes the size afterwards, treat it as a layout change: re-check aspect ratio and scale, every final font size and effective DPI, bounds and overlaps, renew approval (the hash changed), then re-export and re-proof.

## 4. Source-bound content

### The rule

The generator renders approved manifest text. It does not research, infer, draft, summarise, complete or "improve" scientific claims. Never invent poster text, citations, data, statistics, author details, affiliations, funding statements, image licences or QR destinations. If an exact source or approval is missing, stop and keep the manifest in draft.

### Build an evidence packet

Ask the author for the authoritative material:

- the accepted abstract or an author-approved summary;
- exact title, author order, affiliations, contact details and identifiers;
- final tables, figures, captions, units, sample sizes, statistics and uncertainty;
- the bibliography or exact publication identifiers;
- funding, conflict, ethics, registration, data and code statements where they apply;
- optional logos and images, with where they came from and the licence or permission;
- the organizer's poster instructions and the printer's specification;
- the exact QR destination and the visible fallback URL.

Record each item as a source with a unique ID. A locator can be a DOI, a stable URL, a figure or table number, a page or section, or a dated instruction. `author_verified: true` means a person checked that record; it never means a plausible web page was found.

### Exact source IDs

Every text and image element lists `source_ids` that exactly match source records (no fuzzy matching). Use the smallest defensible set: the title and authors cite the accepted submission or author list; a result sentence cites the exact table, figure, analysis output or publication location; a figure cites its data provenance and its licence record; a dimension cites the organizer's instruction; a printer constraint cites the quote, specification or written confirmation. Unknown and unused source IDs are errors, which catches misspellings and stale records.

### Content is the author's choice

There is no universal section list, word count, visual percentage, figure count or citation count. A useful author review asks:

1. What question should a viewer understand?
2. Which exact result supports the take-home message?
3. Which method detail is needed to interpret that result?
4. Which limitation prevents overstatement?
5. What should the viewer do or follow up?

Possible sections: context, objective, methods, results, limitations, conclusions, references, acknowledgements, contact. Include only those that are supported and appropriate; clinical, qualitative, engineering, humanities and computational posters often need different structures.

### Preserve scientific meaning

Claude may propose shorter wording, but for every edit: keep direction, magnitude, units, denominators, uncertainty and qualifiers; keep association distinct from causation; keep negative or null results when leaving them out would mislead; keep population, intervention, comparator, endpoint and time frame where relevant; do not turn a model metric into a practical claim; add no significance language the source does not support; do not remove limitations that change interpretation; define acronyms for the audience; keep citation labels in step with the bibliography. The author approves the exact resulting text, and the content hash is renewed.

### Figures and data

Figures are optional. Use the author's own image files, or charts made separately from the author's exact data in a reviewed workflow (record tool and version, input source IDs, date, reviewer and permission). Never create substitute data, redraw values from memory, or ask an image generator to depict results. Before approval check: values, labels, units, error definitions, sample sizes and statistical notation; category order, axes, scales, transformations, baselines and truncation; that the caption matches the plot; direct labels or a clear legend; encoding beyond colour; hash, source ID, provenance, licence and concise alt text; a long description when alt text and nearby text are not enough; final effective DPI.

### Citations

Copy citations only from the author's verified bibliography or primary record; never fill in missing metadata. Keep identifiers exact (DOI capitalisation, version or date where it matters). Lack of space does not justify an ambiguous citation: if a short form is allowed, keep a stable identifier and give an accessible full list, and make sure a viewer can identify each source without relying only on a QR code.

### QR codes

A QR image is only a local image; nothing here generates, resolves or follows it. For each QR code: one exact `https://` target in `qr_target`; a separate visible text element with role `qr_fallback` containing that exact URL; the same source cited by the image and the fallback text; alt text stating the purpose and destination; manual scanning of the exported and printed code on several devices. Never make a QR code the only route to essential content.

### Approval bound to a hash

1. Complete the manifest with local images and exact source IDs; keep `approval.status` as `draft`.
2. Run the draft check (Colab Cell 2) until it passes; it prints the content hash.
3. Give the approver (the student's teacher or supervisor, or the presenting author) the exact manifest and that hash.
4. After approval, set `status` to `approved`, `approved_by`, `approved_at` (ISO 8601 with offset, e.g. `2026-03-04T10:00:00+00:00`) and `content_sha256`.
5. Run the full check, then generate.

Any change outside `approval` changes the hash and blocks generation until the new content is approved. Without Colab, the same discipline works with a dated "approved version" of the plan table: any change means a new version and a new sign-off.

### Placeholders

Never leave TODO, TBD, TBC, FIXME, Lorem ipsum, REPLACE_ME, INSERT HERE, YOUR TITLE, or bracketed fields such as `[author]`; the check rejects them, and the rule is not to be weakened to make a draft generate. Replace every field with reviewed content or stop.

### Final content review

Before release, the presenting author compares the poster with the evidence packet: title, author order, affiliations, correspondence and funding; every claim, number, unit, citation, image and caption; methods and limitations needed for valid interpretation; agreement between text and figures; alt text, visible QR fallbacks and meaningful contact information; conference and printer compliance; the final manifest hash and the PPTX hash. An automated pass never replaces scientific sign-off.

## 5. Manifest fields (schema 2.0)

Exactly these top-level keys, no others: `schema_version` ("2.0"), `document`, `canvas`, `physical_output`, `requirements`, `quality`, `palette`, `sources`, `assets`, `elements`, `approval`. Duplicate JSON keys and NaN or Infinity are rejected. IDs start with a letter and use letters, digits, `_`, `.` or `-` (at most 64 characters).

- **document**: `id`; exact `title` and `subject` (each at most 255 characters); `language` (a BCP 47 tag such as `en-GB`); ordered `authors` (joined with "; " at most 255 characters, never shortened silently); `source_ids`.
- **canvas**: `width_in`, `height_in` (each 1 to 56); `background_color` (`#RRGGBB`).
- **physical_output**: `trim_width_in`, `trim_height_in`, `bleed_in` (0 to 2), `safe_margin_in`, `orientation` (portrait, landscape or square, matching the trim). The artboard must have the canvas's aspect ratio.
- **requirements.conference**: `confirmed: true`, `source_id` (a `conference_rule` source), `max_width_in`, `max_height_in`, `orientation` (portrait, landscape, square or either), `required_delivery_format` (PDF, PPTX, PDF_AND_PPTX, OTHER), `notes`. The trim must fit.
- **requirements.printer**: `confirmed: true`, `source_id` (a `printer_rule` source), trim, bleed and safe margin matching `physical_output`, `accepted_color_mode` (RGB, CMYK, PRINTER_MANAGED), `scaling_allowed` (if false, the scale must be 1), `notes`.
- **quality**: `minimum_font_pt_final` and `minimum_raster_dpi_final`, each with a basis (`heuristic`, `source_specific`, `conference_requirement`, `printer_requirement`) and a source ID that is null for a heuristic and required otherwise.
- **palette**: `colors` (2 to 64 named `#RRGGBB` values); `contrast_pairs` (`id`, `foreground_color_id`, `background_color_id`, `usage`: `normal_text` needs 4.5:1, `large_text` and `non_text` 3:1); `data_series_redundant_encoding: true` (the author confirms colour is backed by labels, shapes, markers, patterns or line styles).
- **sources**: `id`, `kind` (author_content, publication, dataset, asset_license, conference_rule, printer_rule, institutional_rule, other), `citation`, `locator`, `author_verified: true`. Every source must be used.
- **assets** (may be empty): `id`, a relative `path` to a PNG or JPEG in the project folder, `role` (figure, logo, qr_code), lowercase `sha256`, `source_id`, `license`, `provenance`, `alt_text`, `author_approved: true`, `qr_target` (an https URL for QR codes, otherwise null). Every asset must be placed; one record per file.
- **elements**, listed in reading order 1, 2, 3 ... with: `id`, `type` (text or image), `reading_order`, `x_in`, `y_in`, `width_in`, `height_in`, `source_ids`, `author_approved: true`, `allow_in_bleed`.
  - Text adds `role` (title, authors, affiliation, heading, body, caption, reference, acknowledgement, contact, qr_fallback, other), exact `text`, `font_size_pt_design`, `font_face`, `bold`, `align` (left, center, right), `vertical_align` (top, middle, bottom), `contrast_pair_id` (a text pair; `large_text` only if at least 18 pt final, or 14 pt final and bold), `line_color_id` (or null), `line_width_pt` (0 when there is no line), `margin_in`. Exactly one title element matches `document.title` and comes first.
  - Image adds `asset_id`, `fit: "contain"`, `fallback_text_element_id` (required for QR codes, null otherwise), `long_description_element_id` (null, or a body, caption or other text element that follows the image and cites all its sources; null for QR codes).
- **approval**: `status` (draft or approved), `approved_by`, `approved_at`, `content_sha256` (all null while draft).
