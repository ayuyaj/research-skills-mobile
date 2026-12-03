# Notice

This skill is adapted from **NotebookLM Skill** by pleaseprompto — https://github.com/pleaseprompto/notebooklm-skill
Source path: repository root, at commit `c80722d3f27d65e06b6579add201bf69b99101d0`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `notebooklm-skill`, retitled "Source-Grounded Notebook Q&A", and rewritten for the Claude app with no installed tools.
- Browser automation (scripts `ask_question.py`, `auth_manager.py`, `browser_session.py`, `notebook_manager.py`, `cleanup_manager.py`, `run.py` and helpers) removed. Two in-chat modes replace it: answering from sources shared in the chat, and a copy-and-paste relay where the student asks NotebookLM and pastes answers back.
- Kept the original's method: "smart discovery" of notebook content instead of guessing, required descriptions and topics for each notebook (now a source library table), comprehensive self-contained questions, the "Is that ALL you need to know?" follow-up loop, synthesis of multiple answers, and multi-notebook comparison.
- Added explicit citation, coverage-check and "not in your sources" rules, and checks for pasted NotebookLM answers.
- Dropped installation, authentication, virtual environment, configuration, data storage and browser troubleshooting material, the README and the changelog.
- Plain-language explanations for secondary school students.
