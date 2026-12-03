# Notice

This skill is adapted from **Paper2Code** by PrathamLearnsToCode — https://github.com/PrathamLearnsToCode/paper2code/tree/HEAD/skills/paper2code
Source path `skills/paper2code` at commit `96ba0796f558627d91471b88ffd9901ba0ef4e83`.
Original license: MIT (from the repository's LICENSE file, "Copyright (c) 2025 paper2code contributors"; the SKILL.md frontmatter names no license). Full text in LICENSE.txt.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with nothing installed: the dependency install step and the two helper programs that downloaded the arXiv PDF and extracted its structure are replaced by Claude reading an attached PDF, pasted text, or the arXiv HTML/PDF through web search when available; if none works, the student is asked for the text.
- The working directory of intermediate files (contribution statement, ambiguity audit) becomes stage summaries in the chat, with a pause for the student to adjust scope after stages 2 and 3.
- Generated project files are delivered as code blocks (or downloadable files if the chat supports them); the `.ipynb` walkthrough becomes numbered cells to paste into Google Colab. Claude runs the sanity checks only if a code tool is available and otherwise says the code has not been run.
- The five pipeline stages, the three guardrail files, the four knowledge files and the scaffold templates are condensed into `references/pipeline.md`, `references/guardrails.md`, `references/knowledge.md` and `references/templates.md`. The SPECIFIED / PARTIALLY_SPECIFIED / UNSPECIFIED audit, the `§`, `[UNSPECIFIED]`, `[PARTIALLY_SPECIFIED]`, `[ASSUMPTION]` and `[FROM_OFFICIAL_CODE]` tags, modes, frameworks, scope rules and final summary format are kept.
- Corrected a typo in the original DDPM noise-schedule example (`torch.sqrt(1, - alphas_cumprod)`), and reworded the label-smoothing note: the original's "paper-exact" function computes the same uniform smoothing as PyTorch's built-in.
- Removed the README template's promotional links, the worked example source files (their review table is summarised as an example) and cleanup instructions.
- Added plain-language guidance for secondary school students (term explanations, one question at a time, educational mode suggested for learners, a PAPER_GUIDE.md skeleton).
