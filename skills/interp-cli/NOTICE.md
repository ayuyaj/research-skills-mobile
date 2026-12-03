# Notice

This skill is adapted from **Interp CLI** (`interp`) by Azra Bano (azrabano23) — https://github.com/azrabano23/interp
Source path: repository root (`SKILL.md`, `interp/`, `tests/`, `examples/`) at commit `dea060e34539c8e02ebef7686dfcc4867b643931`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: the `run.sh` setup, the Python CLI and its virtual environment are not used.
- The logic of `interp/logit_lens.py`, `dla.py`, `patching.py`, `attention.py`, `sae.py` and `steering.py` re-expressed as self-contained notebook cells in `references/notebook-code.md` for the student to run elsewhere (e.g. Google Colab); `report.py`'s markdown report became the Output template; figure generation (`viz.py`) dropped.
- `tests/test_circuits.py` (published-circuit checks for IOI name movers, induction heads, patching) turned into a sanity-check table.
- The IOI walkthrough in `examples/ioi.md` condensed into a worked example with the reference numbers it reports.
- Added plain-language explanations (token, logit, residual stream, attention head, MLP) for secondary school students.
