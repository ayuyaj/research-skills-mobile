# Notice

This skill is adapted from **Typst Paper** by bahayonghang — https://github.com/bahayonghang/academic-writing-skills/tree/HEAD/academic-writing-skills/typst-paper
Source path `academic-writing-skills/typst-paper` at commit `3f908f9866b9d086909494c3acdb46fd61a66054`.
Original license: PolyForm-Noncommercial-1.0.0, from the repository's root LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: Claude reads pasted or attached `.typ`, `.bib` and `.yml` files and applies the checks in the chat.
- Removed every command-line instruction (the `uv run` script calls, Typst CLI as the main workflow, CI and evaluation notes). The logic of the bundled checkers (format, references, tables, pseudocode, bibliography, grammar, sentences, expression, de-AI, logic/literature, experiment, abstract, title) was turned into in-chat checklists with the scripts' thresholds and severities.
- Compilation is done by the student (for example in the browser-based Typst web app); Claude diagnoses pasted errors. A table of common errors was added.
- Online bibliography verification (CrossRef / Semantic Scholar API, Exa search set-up) replaced by optional web search in the chat or details pasted by the student.
- The module documents and references, several written in Chinese, were translated into English and condensed into four reference files; Chinese-specific content (GB/T 7714, Chinese fonts, Chinese AI-tone terms and academic phrasing) kept with English glosses.
- `Meaning-Check: NEEDS-LLM` renamed `NEEDS-REVIEW`; script/LLM provenance tags renamed `[Rule]`/`[Judgement]`.
- Pointers to rules held in the sibling `latex-paper-en` skill (method-section contract, literature and experiment checks) were filled in from the Typst copies of those rules only.
- Dropped: example files, evaluation fixtures, template package details beyond short snippets, journal-abbreviation list, external links and source attributions to individual writing advisers; added plain-language explanations for a secondary school audience.

Use of this skill is limited to non-commercial purposes under its license.
