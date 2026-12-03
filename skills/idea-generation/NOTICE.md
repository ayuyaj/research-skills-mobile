# Notice

This skill is adapted from **Idea Generation** by muye1112 — https://github.com/muye1112/skill/tree/HEAD/skills/idea-generation
Source path `skills/idea-generation` at commit `fa7df033b3d51e2f8774f51a83e91b5aeecd4e55`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The original's reference file collected prompts that it describes as extracted from AI-Scientist, AI-Scientist-v2 and AI-Researcher. This adaptation does not reproduce those prompts; it describes the method (generate, reflect, check novelty, score) in its own words.

## Changes
- Rewritten for the Claude app with no installed tools.
- Script `scripts/novelty_check.py` (multi-round Semantic Scholar search with query generation and de-duplication) replaced by in-chat search rounds using web search when available, or student-run queries otherwise.
- `references/ideation-prompts.md` folded into the steps as paraphrased method; the AI-Scientist-v2 idea fields (short hypothesis, related work, experiments, risks) added to the idea record; JSON output kept as an option.
- Added a "Novel / Not novel / Unchecked" decision and explicit no-fabrication rules for similar papers.
- Removed links to sibling skills; added plain-language guidance for secondary school students.
