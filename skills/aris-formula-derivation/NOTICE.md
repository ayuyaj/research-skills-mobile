# Notice

This skill is adapted from **Formula Derivation** by wanshuiyin — https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/tree/HEAD/skills/formula-derivation
Source path `skills/formula-derivation` at commit `ae2e4ae49d12ed8cce01f4927c43c7ade97271df`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `aris-formula-derivation` and rewritten for the Claude app with no installed tools.
- The derivation package is written in the chat (optionally as a downloadable file) instead of `DERIVATION_PACKAGE.md` in a project folder; local file lookup steps replaced by asking the student to paste or photograph notes.
- Removed the hand-off to the Lean formalization skill and the tool permissions metadata.
- Translated the Chinese example phrases in the original into English; added plain-language explanations of terms for secondary school students and optional use of a code tool to check algebra.
