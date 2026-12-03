# Notice

This skill is adapted from **PhD Skills: Compare** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/compare
Source path `plugin/skills/compare` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-compare` and rewritten for the Claude app with no installed tools.
- Tracker auto-detection from environment variables and project folders replaced by asking the student to paste or export the metric history; the wandb export snippet is kept as optional code for Colab.
- Removed the scheduled monitoring job, the plugin notifier script, the agentic Stop hook, slash-command routing and the GitHub tracker-issue workflow; monitoring became a checklist.
- Plain-language explanations of proxy vs downstream metrics, seeds, ablations and hyperparameters for secondary school students.
- Added an explicit rule against filling gaps with guessed numbers.
