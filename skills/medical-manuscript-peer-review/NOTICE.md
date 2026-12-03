# Notice

This skill is adapted from **Medical Manuscript Peer Review** (`peer-review`) by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/peer-review
Source path `skills/peer-review` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `medical-manuscript-peer-review` and rewritten for the Claude app with no installed tools; added plain-language explanations of technical terms for secondary school students and a practice mode for published papers.
- Journal-permission step kept and adapted: the Claude chat itself is the AI tool whose use the journal must permit; web search is optional for checking current policies.
- PDF hidden-text scan (`scan_pdf_layers.py`, `check_pdf_injection.py`) replaced by an in-chat reading checklist using the original's instruction-phrase list, with the student confirming what is visible on the page.
- Review gates `check_review_length.py`, `check_review_boxes.py`, `check_review_request_types.py`, `check_self_improvement_claims.py` and the response-claims check from the sibling `revise` skill turned into in-chat checklists with the same thresholds and verdict logic.
- Removed workspace folders, file paths, slash-command links to other skills, CI tests, challenge fixtures and maintainer notes.
- References condensed: 24 domain-probe modules merged into one file with one entry per probe; reviewer calibration, compliance floor and tone patterns merged; five journal profiles condensed (links to journal pages removed; page names kept); eight exemplar reviews condensed to four worked examples plus short notes.
- The AI-overclaiming exemplar's suggestion to reframe as "comparable to" was aligned with the original's stricter AO2 probe (a non-significant difference is not equivalence without a pre-specified margin).
