# Notice

This skill is adapted from **Mixed Methods Instrument Design** by Lambenthan — https://github.com/Lambenthan/mixed-methods-instrument-design
Source path: repository root, at commit `0ac1f6a500d74ca3226ebc00984cc9995fa7c049`.
Original license: MIT (repository LICENSE, copyright Chanw; the bundled `references/interview-guide-design/` component has its own MIT license, copyright Lambenthan). Both texts are in LICENSE.txt.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Translated from Chinese into English and rewritten for the Claude app with no installed tools. China-specific content (PIPL, the 2023 ethics review measures, the Chinese structured-interview format, Wenjuanxing) is kept and briefly explained.
- The Python validators `scripts/validate_alignment.py` and `references/questionnaire-design/scripts/validate_questionnaire_spec.py` were replaced by in-chat checklists in `references/quality-gates-and-output.md`; the JSON templates (`instrument-map`, `questionnaire-spec`, `interview-guide`) were folded into those checklists and the mapping tables.
- Removed `scripts/prepare_wjx_payload.py` and the Wenjuanxing CLI/API publishing workflow; replaced by a platform-neutral programming table the student enters by hand, with the original's draft-first, test-every-path and publish-only-after-review safeguards.
- Removed the Node.js DOCX generators (`assets/*.js`, `questionnaire-docx-template.js`, `interview-guide-docx-template.js`), the Word template, the diagrams and `scripts/check_interview_parity.py`; a single Word file is offered only if the app can create files, otherwise Markdown.
- Mandatory web verification became optional: with web search Claude verifies sources; without it, only listed or student-provided sources are cited and everything else is marked "to verify".
- References condensed into six files: mixed-methods design and integration; questionnaire design; questionnaire evidence (pretesting, validation, sampling, translation, ethics, outputs); interview guide design; interview quality (trustworthiness, sampling, ethics, Chinese conventions, case studies, analysis readiness); quality gates and output; sources.
- Added notes for school students (teacher or school approval, parental permission and assent for under-18 participants, avoiding pressure when surveying classmates) and plain-language explanations of method terms.
