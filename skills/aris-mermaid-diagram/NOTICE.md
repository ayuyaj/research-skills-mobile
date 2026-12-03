# Notice

This skill is adapted from **Mermaid Diagram Generator** by wanshuiyin — https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/tree/HEAD/skills/mermaid-diagram
Source path `skills/mermaid-diagram` at commit `ae2e4ae49d12ed8cce01f4927c43c7ade97271df`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `aris-mermaid-diagram` and rewritten for the Claude app with no installed tools.
- Mandatory rendering with the Mermaid CLI (`mmdc`/`npx`) and PNG inspection replaced by a written syntax checklist plus the original's semantic review; the student previews the diagram in the app or a browser editor.
- Files in `figures/` replaced by code in the chat, with optional `.mmd`/`.md` downloads when the app can create files.
- Removed the documentation-server lookup; optional web search used instead for newer diagram types.
- Diagram type table, academic style guide, architecture layout tips and KaTeX math rules moved to `references/mermaid-reference.md`; added first-line keywords for each type.
