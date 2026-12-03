# Notice

This skill is adapted from **scientific-schematics** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/scientific-schematics

Source path `skills/scientific-schematics` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter as "MIT license" and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Replaced the paid image-generation pipeline (an image model plus a separate vision model for scoring, called through an online API that required an account key) with diagrams written as Mermaid, SVG or Google Colab code, reviewed by Claude from a rendered view or screenshot.
- Kept the method: source-backed specification, the five-criterion 0 to 2 rubric with its exact scoring areas and response format, the document-type thresholds, the stop-or-refine decision table, the two-draft cap, "not verified" instead of an invented score when no review is possible, and the advisory status of any score. The JSON review log became a markdown review record.
- Turned the generator's built-in diagram guidelines into design rules applied in the code, and the four worked prompts (CONSORT, Transformer, MAPK, IoT) into specifications with Mermaid drafts; reconciled the CONSORT counts and stopped the IoT example from guessing a protocol.
- Added a tested Matplotlib CONSORT cell sized to one journal column, an SVG template, Mermaid styling with the Okabe-Ito palette, and Colab cells for effective resolution, grayscale copies and WCAG contrast ratios (replacing ImageMagick and Poppler command-line checks); kept the original Matplotlib and Schemdraw examples.
- Condensed the best-practices reference (formats, resolution, size, typography, line weights, accessibility, design principles, pitfalls, venue notes, checklist) and removed web links, the API contract, cost notes, cross-skill promotion and the citation request.
