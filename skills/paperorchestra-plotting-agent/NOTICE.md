# Notice

This skill is adapted from **PaperOrchestra: Plotting Agent** by Ar9av — https://github.com/Ar9av/PaperOrchestra/tree/HEAD/skills/plotting-agent
Source path `skills/plotting-agent` at commit `bd37acd31b96be75df0ac93f97070aa80c354c2c`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The method and the caption rules follow Song et al., "PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing", arXiv:2604.05018, 2026 (§4 Step 2, App. F.1). Please cite the paper when using this method.

## Changes
- Renamed to `paperorchestra-plotting-agent` and rewritten for the Claude app with no installed tools.
- Rendering scripts (`render_matplotlib.py`, `render_diagram.py`) replaced by ready-to-run matplotlib code that Claude writes for the student (runnable in Google Colab) or runs itself if a code tool is available.
- The PaperBanana backbone (`paperbanana_render.py`, `paperbanana-cookbook.md`), which needs a cloned repo and an API key, dropped.
- `figure_lint.py` (PNG header, caption coverage and LaTeX cross-checks) replaced by an in-chat error and warning checklist with the same thresholds and finding codes; its test file dropped.
- The vision critique loop now uses images rendered by the code tool or shared by the student.
- `chart-patterns.md`, `diagram-patterns.md`, `aspect-ratios.md`, `plotting-pipeline.md` and `caption-prompt.md` condensed into SKILL.md and one reference file; a Mermaid sketch option added for diagrams.
- Workspace file paths and `captions.json` on disk replaced by chat output (captions as a JSON block).
- Added plain-language explanations for secondary school students.
