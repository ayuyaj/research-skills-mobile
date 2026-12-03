# Notice

This skill is adapted from **Verify Results** by ShaishavMaisuria — https://github.com/ShaishavMaisuria/research-paper-lifecycle-skills/tree/HEAD/skills/verify-results
Source path `skills/verify-results` at commit `cf30d6452cc6fd0570dd760eb65696f4a3485398`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the student pastes or attaches the write-up, run output and file list.
- Scripts replaced by in-chat procedures with the same rules: `extract_claims.py` by a claims-ledger step; `audit_repo.py` by a completeness table with the same checks and severities; `compare_metrics.py` and `verifylib.py` by the tolerance formula, percent normalization rule and MATCH/MISMATCH/MISSING/UNCLAIMED labels.
- Added a Google Colab version of the clean-run recipe; the student runs all code.
- Web search made optional for checking live venue rules; otherwise items are marked "to verify".
- Dropped the shared `.paper-memory/` convention, workspace file paths and links to sibling skills.
- References condensed; plain-language explanations added for secondary school students.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
