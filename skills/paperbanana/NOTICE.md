# Notice

This skill is adapted from **PaperBanana** by dwzhu-pku — https://github.com/dwzhu-pku/PaperBanana/tree/HEAD/skill
Source path `skill` at commit `9ceea039be86dd40294361856a4b7bf097d9e2b7`.
Original license: MIT-0, declared in the skill's frontmatter and its clawhub.json (full text in LICENSE.txt). The repository's top-level LICENSE file is Apache-2.0 and the bundled run.py carries an Apache-2.0 header from Google LLC; no code from run.py is included here.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

PaperBanana is described in: Dawei Zhu, Rui Meng, Yale Song, Xiyu Wei, Sujian Li, Tomas Pfister, Jinsung Yoon. "PaperBanana: Automating Academic Illustration for AI Scientists." arXiv:2601.23265.

## Changes
- Rewritten for the Claude app with no installed tools. The original CLI (`run.py`), its `uv`/pip setup, the OpenRouter or Google API keys, Gemini text and image models, and the PaperBananaBench download were removed.
- The five-agent pipeline (Retriever, Planner, Stylist, Visualizer, Critic) is kept as five roles Claude carries out in the chat. Retrieval uses the student's reference figures or optional web search; the Visualizer draws SVG or Mermaid code, or writes a prompt for an image tool the student chooses; the Critic loop keeps the default maximum of three rounds.
- The Stylist's style guidelines and the Planner and Critic checklists were written for this version, since the original agent prompts and synthesized style guides are not in the skill folder.
- The ten parallel image candidates are replaced by two or three layout options compared in words.
- Added a no-invention rule for components and references, and plain-language explanations for secondary school students.
