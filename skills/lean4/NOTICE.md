# Notice

This skill is adapted from **Lean 4 Theorem Proving** by cameronfreer — https://github.com/cameronfreer/lean4-skills/tree/HEAD/plugins/lean4/skills/lean4
Source path `plugins/lean4/skills/lean4` at commit `3f913c66251b8712bb58e6ce83a453fa96e3f94f`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE (full text in LICENSE.txt; copyright 2025 Lean 4 Theorem Proving Skill Contributors).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with nothing installed: Claude writes, explains and repairs Lean 4/mathlib code, and the student runs it in the free browser-based Lean 4 web editor and pastes back errors, goal states and `#print axioms` output. Claude never calls a proof complete without that pasted evidence.
- Removed everything that needs the plugin runtime: language-server tools, helper scripts and wrappers, hooks, slash-command parsing, operating profiles, subagent dispatch, run store and handoff contracts, autonomous multi-cycle budgets, checkpoint commits, build and cache commands, and the contribution plugin prompts.
- The plugin commands became workflows inside SKILL.md (learn, formalize, prove, repair, disprove, review, golf/refactor), keeping the core principles, sorry-filling method, automation cascade, blocked-goal triage, stuck rule, salvage lemmas, quality gate and the three-way disprove verdict.
- The 48 reference files were condensed into four (tactics and patterns; errors and repair; mathlib search, style, review and golfing; counterexamples and axiom checks). Not carried over: metaprogramming, custom syntax, FFI, JSON, linter authoring, compiler internals, Verso docs, profiling, and most measure-theory and instance-pollution detail.
- Added: phone setup and what to paste back, free search sites in place of the language-server search tools, symbol-typing tips, plain-language explanations for secondary school students, output templates and worked examples (unverified until run).
- This adapted skill is distributed under the same license as the original.
