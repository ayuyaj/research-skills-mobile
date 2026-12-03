# Notice

This skill is adapted from **Medical Study Design Review** (`design-study`) by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/design-study
Source path `skills/design-study` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `medsci-design-study` and rewritten for the Claude app with no installed tools.
- The DAG adjustment-set helper (`adjustment_set_helper.py`) and its challenge fixtures are replaced by a step-by-step reachability check Claude carries out in the chat, with the fixtures kept as a table of worked test cases; the dagitty R code is kept for the student to run in Google Colab or the dagitty.net web tool.
- Kept the core review questions, the four phases and gates, leakage, reference-standard, time-origin and clinical-framing checks, failure modes, minimal-fix principle and output format.
- References: target-trial emulation, reader-elicitation design and venue-tier recipe kept with links to other skills in the original collection removed; the three model-comparator references (combine/ablation, multi-model comparison, segmentation usability) condensed into one file.
- Cross-skill hand-offs (`/define-variables`, `/analyze-stats`, `/check-reporting`, `/self-review`, `/design-ai-benchmarking`, `/model-assessment`, `/find-journal` and others) and script-based review probes were replaced by plain descriptions of the check or next step.
- Added short explanations of technical terms for secondary school students.
