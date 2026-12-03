# Notice

This skill is adapted from **Academic Figure Drawing (TikZ)** by nanoAgentTeam — https://github.com/nanoAgentTeam/research-claw/tree/HEAD/config/.skills/figure-drawing
Source path `config/.skills/figure-drawing` at commit `ce3a4acd65d81f5f7681a90df0bf4abab288cc7d`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `research-claw-figure-drawing` and rewritten for the Claude app with no installed tools.
- Compilation with `pdflatex` and PDF-to-PNG conversion (`pdftoppm`, `convert`, `sips`) replaced by instructions to compile in a browser LaTeX editor; the visual check uses a screenshot the student sends back.
- Writing files into the paper project replaced by code in the chat, with an optional download.
- Added a pre-handover code check, a pgfplots note for data charts with a no-invented-data rule, and plain-language explanations for secondary school students; removed the tool permissions metadata.
