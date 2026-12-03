# Notice

This skill is adapted from **PhD Skills: Debug** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/debug
Source path `plugin/skills/debug` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-debug` and rewritten for the Claude app with no installed tools: the student runs the probe commands on their own training machine (Colab, Kaggle, lab computer) and pastes the output; Claude no longer runs them.
- Removed the reference to the plugin's agentic Stop hook and slash-command routing.
- Smoke-test list turned into a table; added Colab-specific probes (session timeout, RAM/GPU meter).
- Plain-language explanations of traceback, GPU, checkpoint, OOM and smoke test for secondary school students.
- Added an explicit rule not to assume output the student has not pasted.
