# Notice

This skill is adapted from **Proof Writer** by wanshuiyin — https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/tree/HEAD/skills/proof-writer
Source path `skills/proof-writer` at commit `ae2e4ae49d12ed8cce01f4927c43c7ade97271df`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `aris-proof-writer` and rewritten for the Claude app with no installed tools.
- The proof package is written in the chat (optionally as a downloadable file) instead of `PROOF_PACKAGE.md` in a project folder; local file lookups replaced by asking the student to paste or photograph material.
- Removed the optional Lean formalization route and the tool permissions metadata.
- Broadened from ML/AI theory to any mathematical statement; added plain-language explanations of terms and optional counterexample testing with a code tool.
