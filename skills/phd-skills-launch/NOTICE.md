# Notice

This skill is adapted from **PhD Skills: Launch** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/launch
Source path `plugin/skills/launch` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-launch` and rewritten for the Claude app with no installed tools: the student runs the config diff, path and Git checks on the training machine and pastes the output; Claude compares, judges and writes the launch command.
- Tracker auto-detection from environment variables replaced by asking the student; added Colab/Kaggle session limits and Google Drive mounting to the checks.
- Removed the agentic Stop hook; cleanup deletions now require the student's confirmation.
- `references/tracker-issues.md` condensed: the `gh issue edit --attach` workflow, temp-file paths and links to the plugin's plotting script and CVPR style guide were replaced by pasting the body into GitHub's web editor and uploading images there; the layout, table rules, accordion rules and update checks are kept.
- Plain-language explanations of config, checkpoint, ablation, checksum and confusion matrix for secondary school students.
