# Notice

This skill is adapted from **Prepare Artifacts** by ShaishavMaisuria — https://github.com/ShaishavMaisuria/research-paper-lifecycle-skills/tree/HEAD/skills/prepare-artifacts
Source path `skills/prepare-artifacts` at commit `cf30d6452cc6fd0570dd760eb65696f4a3485398`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the student shares the file list and key files instead of a folder path.
- `check_artifact.py` replaced by an in-chat checklist with the same checks, severities and PASS / PASS-WITH-WARNINGS / FAIL verdict; `badge_advisor.py` replaced by an explanation and table of the ACM badge families and the 2020 Reproduced/Replicated swap; `venue_profile.py` (local venue YAML loader) dropped.
- Web search made optional for checking the live Call for Artifacts; otherwise the student pastes it and rules are marked "to verify".
- The three reference files merged and condensed into `references/badges-and-hosting.md`.
- Dropped the shared `.paper-memory/` convention, workspace file paths and links to sibling skills; added a note for school projects.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
