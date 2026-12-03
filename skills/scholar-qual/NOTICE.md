# Notice

This skill is adapted from **Scholar Qualitative Toolkit** by joshzyj — https://github.com/joshzyj/open-scholar-skill/tree/HEAD/.claude/skills/scholar-qual
Source path `.claude/skills/scholar-qual` at commit `3b416d2e91ac9ce3a95e86e9bd17a21f9551b1c8`.
Original license: Open Scholar Skill License (Academic Use), a custom non-commercial license from the repository LICENSE (full text in LICENSE.txt). Copyright (c) 2025-2026 Open Scholar Skill Contributors. Commercial use requires separate written permission from the author.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Retitled "Qualitative Analysis Toolkit" and rewritten for the Claude app with no installed tools, for secondary school students.
- The anonymisation gate (Presidio and regex scanners, pseudonym-key scripts, safety sidecar and hooks) replaced by an in-chat Step 0: the student anonymises before pasting, keeps the key offline, and Claude stops and reports identifier types if any remain.
- Workflows 0–8 condensed into four reference files, keeping their steps, tables, memo templates, maps, benchmarks and report templates.
- R and Python code replaced by step-by-step calculations with worked examples (percent agreement, Cohen's kappa, Scott's pi, Krippendorff's alpha, per-code kappa, precision/recall/F1, chi-square goodness of fit with critical values); Fleiss' kappa, Gwet's AC1 and charts pointed to a code tool, spreadsheet or Google Colab.
- API batch coding with Claude and GPT-4 replaced by Claude coding pasted segments in the chat, with the original prompt templates, validation, bias audit and reporting template adapted.
- Process logging, output folders, version checks and file saving removed; CAQDAS exports given as CSV layouts to copy.
- Removed slash-command arguments and the author's citation request.

Use of this skill is limited to non-commercial purposes under its license.
