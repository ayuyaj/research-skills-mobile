---
name: kdense-pptx-posters
description: Plans, checks and builds an editable research poster as a macro-free PowerPoint (.pptx) file from content the author has approved. Covers confirming organizer and printer rules (trim, bleed, safe margin, uniform scaling around PowerPoint's 56-inch limit), binding every sentence, figure, citation and QR code to an exact source, approval tied to a content hash, final-size font and effective-DPI checks, WCAG contrast and colour redundancy, alt text and reading order, a Google Colab generator with package-safety and layout checks, and the manual PowerPoint accessibility, PDF export and print-proof steps. Use when a student needs a PowerPoint poster for a conference, science fair or class that must print correctly and be accessible; not for slide decks, and not when the poster is being made in another tool.
license: MIT
---

# PowerPoint Research Posters from Approved Content

Helps a student produce a one-slide PowerPoint poster that prints at the right size, is accessible, contains nothing unapproved, and is safe to share. The method is strict on purpose: the requirements are confirmed first, every piece of content is tied to a checked source, an approver signs off on one exact version, and the file is generated and inspected rather than hand-assembled from unknown templates. Claude helps plan the layout and scale, select and shorten wording (for approval), build the poster manifest, run the checks in Colab, and work through the manual review. Use it only when the deliverable really is a PowerPoint poster; an unspecified "make a poster" request is not a reason to use PowerPoint.

## What to give me

- **The rules**: the organizer's poster instructions (maximum size, orientation, PDF or PPTX delivery) and the printer's specification (trim size, bleed, safe margin, whether scaling is allowed, colour mode RGB, CMYK or printer-managed). Paste the text or send screenshots.
- **The content**: the approved abstract or summary, exact title, author order and affiliations, results with units and uncertainty, the reference list, any acknowledgement or funding statement.
- **Images** (optional): PNG or JPEG figures, logos or a QR code, with where each came from and the permission to use it; for a QR code, the exact https address it opens.
- **Who approves** the final content (the student and their teacher or supervisor, or the presenting author), and the poster's language.

Ask for missing items one at a time, starting with the organizer and printer rules, because size, bleed and scale decide the whole layout. If a rule or a piece of content is missing, say so and wait; never fill the gap with something plausible.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which sections, which result is the take-home message, wording, layout, colours, thresholds). Claude does not research, invent, complete or "improve" scientific claims, numbers, citations, author details, licences or QR targets; it may propose shorter wording, which the author must approve exactly. If a code tool is available in this chat, use it for arithmetic and contrast checks; otherwise do the arithmetic step by step and give the Colab cells in [references/colab_poster.md](references/colab_poster.md).

### Hard gates: stop instead of guessing when

1. The author has not supplied exact poster content and source records.
2. Any claim, number, citation, author, affiliation, funding statement, figure, licence or QR target is unresolved.
3. The current organizer and printer requirements are not confirmed.
4. Approval is not tied to the current content (the content hash).
5. An image is remote, outside the project folder, unhashed or unapproved.
6. An input is `.pptm`, contains macros, external links, OLE or embedded files, or is an untrusted template.
7. The plan needs PowerPoint to be opened or run automatically.
8. A check reports a package, layout, DPI, contrast or export-plan blocker.

Drafts fail closed: no placeholder text (TODO, TBD, Lorem ipsum, `[author]`) ever survives into a poster.

### Steps

1. **Requirements** ([references/planning_and_content.md](references/planning_and_content.md), sections 1 and 2). Record trim, bleed, safe margin, orientation, conference maximums and delivery format, printer scaling and colour mode, and final-size font and DPI minimums, each labelled as a heuristic or tied to an exact source. There is no universal poster size. PowerPoint allows 1 to 56 inches per slide edge; if the artboard (trim + 2 × bleed) is larger, use a smaller canvas with exactly the same aspect ratio and a uniform scale, only if the printer allows scaling. Show the student the scale arithmetic: `scale = artboard width / canvas width` (must equal the height ratio), `final pt = design pt × scale`, `safe inset on canvas = (bleed + margin) / scale`.
2. **Evidence packet and sources** (section 4). List each item (abstract, figure data, reference list, organizer rule, printer email, QR page) as a source with a short unique ID, a citation, a locator and whether a person has verified it. Every text and image element will cite exact source IDs.
3. **Content selection.** Ask the five author questions: what question should a viewer understand; which exact result supports the take-home message; which method detail is needed to interpret it; which limitation prevents overstatement; what should the viewer do next. Choose sections from these, not from a fixed template. When shortening, keep direction, magnitude, units, denominators, uncertainty, qualifiers, null results and limitations; keep association distinct from causation; add no significance language the source lacks.
4. **Layout** (section 3). Choose a grid for the content and canvas, then give every element an explicit box (x, y, width, height in inches) in reading order, title first. Boxes stay on the canvas, inside the safe inset (only intentional background imagery may enter the bleed; text never does), and never overlap. Images use contain fitting (never cropped or stretched). QR boxes are square.
5. **Design and accessibility** ([references/design_and_release.md](references/design_and_release.md)). Check final font sizes against the minimum; declare each text colour pair and its contrast (4.5:1 normal text; 3:1 for large text, meaning at least 18 pt final or 14 pt bold, and for essential graphics); confirm colour is never the only cue; write concise alt text for each image and a native long description when a figure needs it; give every QR code a visible fallback containing its exact URL; plan for fonts that are installed and licensed where the PDF will be made.
6. **Manifest and approval.** Write the plan as the poster manifest (schema 2.0, field list in section 5; a demo in the Colab file). Run Colab Cell 2 as a draft check until it passes, then give the approver the exact manifest and the printed content hash. After approval, record status, approver, time with offset and hash, and run the full check. Any later change means a new hash and a new approval.
7. **Audit images, palette and export plan** (Cell 3): effective DPI = pixels / final placed inches (never the DPI stored in the file); refuse images with EXIF, XMP, comments or text metadata (strip, re-hash, re-approve); contrast table with grayscale lightness gap; export plan with canvas and artboard in points, scale, colour-mode blockers (a CMYK printer blocks a print-ready claim until a printer-approved conversion and proof exist) and font reminders.
8. **Generate** (Cell 4) from a new blank presentation: slide size set first, native title placeholder, text boxes with auto-shrink off, contain-fit pictures, shapes added and named in reading order, alt text in each picture's description, the document language on every text run, default printer-settings binary removed, no links, fonts, media, OLE or ActiveX, never overwriting an existing file. It renders the approved text exactly.
9. **Inspect** (Cell 5) without opening the file: package safety (ZIP structure and limits, macro-free content type, one-slide profile, no external relationships, internal targets exist, image signatures, no DTDs), alt text, exactly one native title, language on all runs; then layout (bounds, overlaps, final font size, reading order matches the plan). Any finding blocks release.
10. **Manual PowerPoint gate**: open only the clean file in desktop PowerPoint; run Check Accessibility; inspect the Reading Order pane and object names; review alt text and long descriptions; test keyboard and screen-reader navigation; check fonts, substitution, glyphs, equations, overflow, contrast and edges; confirm colour is not the only cue; test every QR code and fallback; get the author's sign-off. Microsoft's 18 pt slide recommendation is not a poster rule; judge size at final output.
11. **Export and print**: Standard (print) quality, not Minimum size; record the export route (on macOS the "uses Microsoft online service" option sends the file to Microsoft); measure the PDF page against the canvas and the artboard separately and agree scaling with the printer; check fonts, clipping, images, tags, reading order, alt text, links, colour mode and the conference's file rules; print a reduced-scale proof and get the printer's proof. Re-run every check after any change, and finish with the release checklist in the design reference.

### Without Colab

Claude can still do steps 1 to 7 in chat (scale, safe inset, final font sizes, effective DPI from the image's pixel size, contrast ratios with the WCAG formula, the plan table and checklists), and the student builds the slide by hand in desktop PowerPoint: set the custom slide size first, place each box at the planned position and size, turn off "shrink text on overflow", add alt text, order objects in the Reading Order pane, and add no links or media. The approval discipline stays the same: a dated, signed-off version of the plan, and any change means a new version.

## Output

For planning, a record the student can keep and the approver can sign:

```markdown
## Poster requirements
Organizer rule [source ID]: max W x H, orientation, delivery (PDF/PPTX)
Printer rule [source ID]: trim W x H, bleed, safe margin, scaling allowed?, colour mode
Canvas W x H | artboard = trim + 2 x bleed | scale (x = y) | safe inset on canvas
Final minimums: font __ pt (basis, source) | image __ DPI (basis, source)

## Layout plan (reading order)
| # | id | role | x | y | w | h (in) | design pt -> final pt | colour pair (ratio) | source IDs |

## Images
| id | file | pixels | placed size final | effective DPI | alt text | licence | source |

## Status
Gates 1-8: open items | content hash: ____ | approved by / at: ____
Checks: manifest [ ]  images [ ]  palette [ ]  export plan [ ]  package [ ]  layout [ ]
Manual: accessibility [ ]  export [ ]  proof [ ]  author sign-off [ ]
```

For building: the manifest JSON and the Colab cells with the student's folder and file names, then a reading of each check's output (what passed, what blocks release, what to fix). Content suggestions are always marked as proposals awaiting the author's approval.

## Limits of the phone version

The original's local command-line tools (manifest validator, image inventory, palette check, export planner, generator, package inspector, layout checker) become Colab cells with the same rules; the validator, image, palette, export-plan, package and layout cells were tested on synthetic files, but the generator cell was not run for this version, so its output must pass the inspection and manual checks. A few original details are simplified: the ZIP footer is not pre-read before listing members, image decoding has no explicit pixel cap, and package timestamps are not normalised. Nothing on a phone can run PowerPoint's Accessibility Checker, Reading Order pane, font embedding or PDF export, or produce a printer proof; those steps need desktop PowerPoint, the printer and a person. Claude cannot see the rendered poster unless the student sends a screenshot or PDF, and even then rendered overflow and print colour need the real file and a proof.
