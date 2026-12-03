# Notice

This skill is adapted from **Guided Statistical Analysis** (`statistical-analysis`) by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/statistical-analysis
Source path `skills/statistical-analysis` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE.md (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `kdense-statistical-analysis` and rewritten for the Claude app with no installed tools, for secondary school students.
- The bundled `assumption_checks.py` module became a written assumption-checking procedure (same thresholds: IQR 1.5, |z| > 3, Shapiro-Wilk only for 3 to 5000 values, Cook's distance 4/n, VIF 5 and 10, Welch by default) plus hand-calculation methods.
- Code examples rewritten to use SciPy and statsmodels, which are preinstalled in Google Colab; pingouin and PyMC are optional.
- Added hand formulas (Welch t and df, Cohen's d and its CI, chi-square, odds ratio CI, a normal-approximation power formula) so small analyses can be done without code.
- Five references condensed into four; installation steps, package version notes, API source links and the citation request for the skill library removed.
