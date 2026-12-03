# Notice

This skill is adapted from **MinerU Skill** by nebutra — https://github.com/nebutra/mineru-skill/tree/HEAD/skills/mineru
Source path `skills/mineru` at commit `02433d814f3da2a81b59cf9b8f3b8430aa05b21b`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: instead of uploading files to the MinerU cloud API with a command-line script, Claude reads the attached PDF pages or photos itself and writes the Markdown.
- Kept the goals and output of the original: clean Markdown with tables, LaTeX formulas and structure; page ranges and OCR for scans; language selection; optional HTML/LaTeX output; splitting large PDFs into parts and merging them with `---`; heading-aware chunking with the same rules, size limit (2000 characters) and record fields as `chunking.py`; a status summary like the script's `--json` output.
- Added: explicit Markdown conventions (reading order, headings, tables with merged cells, formulas, figures, footnotes), uncertainty marks instead of guesses, a quality checklist, a worked chunking example, and a privacy reminder.
- `local_engine.py` (offline conversion of born-digital PDFs), `splitter.py` (PDF splitting) and `chunking.py` re-expressed as Google Colab cells; the chunker additionally ignores `#` lines inside code blocks.
- The competitive comparison reduced to neutral guidance on when a dedicated tool is the better choice.
- Dropped: API endpoints, tokens, rate limits and error codes, batch processing with workers and resume, DOCX export, the MCP wrapper, the 17 delivery integrations (note and chat apps), installation instructions, links and promotional material.
- Plain-language explanations for secondary school students.
