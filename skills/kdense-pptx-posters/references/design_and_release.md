# Design, accessibility, file safety, export and release

## Visual hierarchy

Make the research question, key result and interpretation easy to find without forcing every poster into one style.

- Use a small, consistent set of text roles (title, headings, body, captions, references).
- Prefer left-aligned body text for left-to-right languages unless the language or design calls for something else.
- Keep each piece of evidence, its caption and its interpretation together.
- Use spacing, alignment, size and weight before decorative effects.
- Avoid unexplained icons, busy backgrounds and text over uncontrolled images.
- Do not rely on a predicted "eye pattern"; confirm the actual reading order.

Font sizes are fixed and auto-shrink is off, but the file's XML does not show font substitution or overflowing text, so look at it.

## Font size means final printed size

PowerPoint stores sizes on the canvas; if the printer scales the canvas, text scales too: `final pt = design pt × artboard width / canvas width` (the height ratio must be the same). Microsoft recommends 18 pt or larger for ordinary slides; that is a slide recommendation, not a poster minimum. Viewing distance, typeface, paper, lighting, audience and organizer rules can all require larger text. So the plan records a final-size minimum with its basis (heuristic, source-specific, conference or printer requirement) and an exact source for anything but a heuristic. Test a reduced-scale print and the full-size proof under realistic viewing conditions.

## Fonts

A font name in the file is a request, not proof that the font is installed, licensed for embedding, or rendered the same elsewhere. Embedding can preserve layout, but not every font allows it and embedding only the used characters limits later editing. The generator neither installs nor embeds fonts. Before release: use fonts licensed for editing, sharing, embedding and printing as intended; confirm every font is installed where the file is reviewed and exported; check substitutions, missing glyphs, equations and line wrapping in PowerPoint; agree embedding with the printer; inspect the exported PDF's fonts and rendered glyphs.

## Text contrast

WCAG 2.2 (success criterion 1.4.3) asks for 4.5:1 for normal text and 3:1 for large text (at least 18 pt, or at least 14 pt and bold). WCAG is written for web content: here its sRGB maths and thresholds are an explicit design target for colour pairs, and a passing ratio alone does not make a printed poster or PDF conform. Print conversion, transparency, gradients, images behind text, paper, glare and lighting need manual review and proofs. Every text element uses a declared foreground and background pair, and pairs below their threshold are rejected.

## Non-text contrast and colour redundancy

Graphical parts needed to understand content should reach 3:1 against neighbouring colours (WCAG 1.4.11), and colour must never be the only way information is shown (WCAG 1.4.1). For plots and diagrams: label important series and regions directly; combine colour with shape, marker, pattern, line style, position or text; keep distinctions in grayscale; never give a hue meaning without another cue; check the rendered figure, not just the palette list. The palette check also prints a grayscale lightness (L*) gap per pair as a rough screen; it does not certify colour-vision accessibility.

## Choosing palettes

ColorBrewer separates qualitative, sequential and diverging schemes and filters for colour-blind-safe, print-friendly and photocopy-safe options; it was designed for maps, so use its data-type logic and then test the actual figure and background. Paul Tol's colour schemes are designed to stay clear for colour-blind readers; choose a scheme for its documented purpose and category count, and do not assume every colour in it has enough text or line contrast against white. A palette's reputation never replaces contrast checks, redundant encoding, colour-vision simulation and print proofs.

## Alt text and long descriptions

Every picture needs concise alt text that gives its purpose and important content. Good alt text describes the purpose and essential conclusion rather than every pixel; does not repeat adjacent text word for word; does not start with "image of"; includes essential values and relationships if nearby text does not; and keeps important words as real text on the poster, not only inside a picture. When alt text plus nearby prose cannot carry a complex figure's relationships, values, uncertainty and conclusion, add an approved native text element as a long description: it follows the image in reading order and cites every source the image cites. A description being present does not prove it is accurate or complete; a person decides that.

## Reading order

Screen readers follow an object order that can differ from the visual layout. The plan puts the visible title first, then numbers every element 1, 2, 3 in the intended order; the generator uses the native title placeholder, adds shapes in that order, names them `R001_...`, and sets the language on text. That is only a starting point. In PowerPoint: run Check Accessibility, inspect the Reading Order pane, verify every object name and position in the sequence, navigate with the keyboard, and test with a screen reader. Groups, charts, SmartArt, decorative objects and PDF tags need separate review; the generator avoids them.

## QR codes and links

A QR code is not an accessibility substitute. Put the exact destination URL as visible text, with words that say where it leads; give the QR image alt text; keep the fallback text in reading order; test the final printed code on several devices; never put essential content only behind it. The generator creates no clickable external links, so the safety check can reject every external relationship consistently.

## Raster images

The DPI number stored in a file does not decide print quality. Effective DPI = source pixels / final placed inches, calculated for width and height, keeping the lower value, against a threshold labelled as a heuristic or tied to an exact organizer, printer or source rule. PowerPoint can compress pictures when saving or exporting: check its image-quality settings (high fidelity, "do not compress images in file") where the PDF is made, then inspect the PDF and proof for resampling. Vector artwork can be better for line art, but this generator accepts only PNG and JPEG; convert vector figures in a reviewed workflow and check the result and its text accessibility rather than redrawing scientific content.

## No audio, video or linked media

A printed poster needs none of them. The poster profile allows only PNG and JPEG still images and rejects audio, video, linked media, transitions, timing and other interactive content. Put optional extra material behind a visible, verified URL with a QR fallback instead.

## File safety

A presentation can hold more than visible slides: macros (VBA), ActiveX controls, OLE objects, embedded files, external links, linked images, malformed XML, and ZIP tricks (paths that escape a folder, duplicate names, huge compression ratios). Opening an untrusted file in PowerPoint to "see if it is safe" already runs a complex application on it. So this workflow:

- generates only from python-pptx's built-in blank presentation and never loads a template;
- produces `.pptx` only, never `.pptm` (macro-enabled), `.potx`, `.potm`, `.ppsx`, `.ppsm` or legacy `.ppt`;
- inspects the finished file as ZIP and XML without extracting or opening it (Colab Cell 5);
- rejects every external relationship, even an ordinary hyperlink, and uses visible fallback text instead.

The inspector's limits (512 MiB file, 4096 members, 128 MiB per member, 1 GiB expanded in total, 100:1 compression ratio, stored or deflated members only, no encryption, links or unsafe names) are defensive local choices, not PowerPoint limits. A `.pptx` extension alone proves nothing, which is why content types, relationships and part names are all checked.

## Manual PowerPoint and accessibility gate

Automation cannot certify accessibility, rendered text or scientific accuracy. In an up-to-date desktop PowerPoint (some checks also exist in PowerPoint for the web; the phone app is for viewing only):

1. Open only the generated file that passed the package and layout checks.
2. Run Review > Check Accessibility.
3. Inspect the Reading Order pane and object names.
4. Review every alt text and long description.
5. Test keyboard and screen-reader navigation.
6. Confirm fonts are installed and licensed; check embedding, substitution, glyphs, equations, overflow, contrast and all edges.
7. Confirm colour is never the only cue.
8. Test every QR code and its visible fallback URL.
9. Get the author's sign-off on all content and citations.

## Export to PDF and print

Follow the export plan (Colab Cell 3). Export from the reviewed file with Standard (print) quality, not Minimum size. Check the export route as well: on macOS, the option labelled "Best for electronic distribution and accessibility (uses Microsoft online service)" sends the document to Microsoft for conversion, so it is not a local export; if the document may not be sent out, use a local export and note any tag or link limitations found in the PDF. Record the exporter and settings.

The plan does not create or resize a PDF. Measure the exported page against both the canvas and the printer's required artboard (72 points per inch). A reduced canvas does not make the exported page full-size: confirm whether the printer scales the PDF or needs a separate full-size PDF, and check that file again. Then verify independently: page size, orientation, trim and bleed; a single page if required; fonts, clipping, glyphs, equations and image resampling; tags, reading order, alt text, language and links; RGB versus CMYK and the physical colour proof; the conference's file naming, size and upload rules. Print a reduced-scale proof, get the printer's required proof, and re-run every check after any change. Whether PowerPoint makes a tagged, accessible PDF depends on version and channel: check the actual PDF rather than assuming it from the PPTX.

## Final physical review

Look at a reduced-scale proof and the printer's full-size or contract proof: readability at the expected distance, trim, bleed, margins, colour, image quality, QR function, mounting constraints and accessibility. No XML or geometry check can simulate the venue.

## Release checklist

A pass in the Colab checks is necessary but not sufficient. Apply this to the final PPTX and every exported or printed version.

**1. Requirements and approval**
- [ ] Organizer's current poster rule and printer's current trim, bleed, safe margin, scaling, file-format and colour rules recorded with exact source IDs
- [ ] Trim size and orientation comply; no generic "standard size" substituted
- [ ] Every claim, number, citation, author name, affiliation, logo, figure and licence has an exact source ID; every source author-verified; every element and image approved
- [ ] No placeholder, sample claim, invented citation or inferred result remains
- [ ] The approver reviewed the content hash after the final edit (Cell 2 passes with approval required)

**2. Safe generation**
- [ ] Generated with python-pptx 1.0.2, Pillow 12.3.0, lxml 6.1.3 from a blank presentation; no template, remote image, download, API key or image-generation service used
- [ ] All images are local PNG or JPEG in the project folder, hashes match, provenance and licence recorded
- [ ] Output saved under a new name, as `.pptx` (never `.pptm`)

**3. Package safety** (Cell 5 `inspect_pptx`)
- [ ] No unsafe ZIP names, links, duplicates, encryption, oversized entries or excessive compression
- [ ] Standard macro-free content type; one-slide poster profile only
- [ ] No VBA, ActiveX, OLE, embedded package, binary payload, external link part or custom UI; no `TargetMode="External"`; no remotely linked image; internal targets exist
- [ ] Any finding is a release blocker; never "fix" an untrusted file by opening it in PowerPoint

**4. Dimensions, scale, bleed and margins** (Cells 2 and 3)
- [ ] Canvas within 1 to 56 in on each edge; trim recorded separately; artboard = trim + 2 × bleed
- [ ] Same aspect ratio; uniform scale explicit; printer permission recorded if scaled
- [ ] Non-bleed content inside the safe margin; full-bleed imagery reaches the edge without moving text into bleed
- [ ] A physical or contract proof confirms trim and bleed

**5. Layout and typography** (Cell 5 `check_layout`)
- [ ] Nothing out of bounds; overlaps removed (or documented as intentional after looking)
- [ ] No text visibly overflows, clips, wraps unexpectedly or shrinks
- [ ] Font sizes judged at final printed size, with the minimum's basis labelled
- [ ] Fonts available where the PDF is made; embedding rights reviewed; substitution, equations, symbols and scientific glyphs checked
- [ ] Hierarchy and reading path clear on a reduced-scale proof

**6. Images** (Cell 3 `image_inventory`)
- [ ] Effective DPI from pixels / final placed inches meets the labelled threshold; nothing stretched
- [ ] No resampling artefacts in the PDF and proof
- [ ] IDs, hashes, sources, provenance, licences and alt text recorded; EXIF, XMP, comments and text chunks stripped before hashing and approval
- [ ] Logos and images authorised for this use

**7. Colour** (Cell 3 `palette_check`)
- [ ] Normal text 4.5:1; large text 3:1 only at 18 pt final, or 14 pt bold; essential graphics 3:1 where used as the target
- [ ] Colour never the only cue: direct labels, shapes, markers, patterns or line styles
- [ ] Palette type fits the data (qualitative, sequential, diverging); grayscale or colour-vision simulation reviewed as a screen, not proof
- [ ] A colour proof confirms the printer's conversion and paper

**8. PowerPoint accessibility** (manual gate above)
- [ ] Accurate, concise alt text on every picture; long descriptions for complex figures where needed; important text is real text
- [ ] Visible title is the native slide title; language correct
- [ ] Reading Order pane matches; Accessibility Checker has no unresolved errors; keyboard and screen-reader pass done
- [ ] Every QR code has its exact URL visible; printed codes tested on several devices
- [ ] Names, acronyms, captions and table alternatives correct

**9. Export and print**
- [ ] Standard/high quality, not Minimum size; exporter, settings and any online conversion recorded and permitted
- [ ] No audio, video, linked media, OLE, ActiveX, embedded file or external link added after generation
- [ ] PDF page size measured against canvas and artboard separately; printer scaling or a full-size PDF confirmed when they differ
- [ ] PDF checked for tags, reading order, alt text, links, fonts, clipping, image quality and page size
- [ ] RGB distinguished from CMYK; if CMYK is required, printer-approved conversion and proof complete
- [ ] Conference file format, naming, size and submission rules met; printer deadline, paper, mounting and delivery confirmed

**10. Sign-off**
- [ ] Presenting author (and supervisor) approved all content and citations
- [ ] Accessibility checks completed; printer approved dimensions, bleed, scale and colour
- [ ] Approved manifest, PPTX hash, check outputs, exported PDF and proof kept together
- [ ] Any change triggers a new hash, new approval, regeneration, re-export and all checks again
