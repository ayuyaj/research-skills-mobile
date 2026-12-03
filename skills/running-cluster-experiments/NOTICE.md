# Notice

This skill is adapted from **Running Cluster Experiments** by chgagne — https://github.com/chgagne/claude-skills-research/tree/HEAD/running-cluster-experiments
Source path `running-cluster-experiments` at commit `dcec1ae0c9184adc04ce040013b90f78364f527a`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: Claude plans, does the cost arithmetic, writes and reviews job scripts, and diagnoses output the student pastes, instead of running cluster commands itself.
- Kept all rules: no compute on login nodes, per-stratum cost model and walltime, one resource class per job, adapt-or-abort with ordered pre-flight gates, timeouts and self-matching polls, flush granularity, staged submission with pre-written triggers, derived identifiers, verifying tracked state, common red flags.
- `reference/cost-model.md` and `reference/incidents.md` condensed into one reference file.
- Removed references to the companion cluster skill, the monitoring hook and internal evaluation notes; merged the common-mistakes table into the red-flag list.
- Plain-language explanations of walltime, login node, stratum and flushing for secondary school students.
