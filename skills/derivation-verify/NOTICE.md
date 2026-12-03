# Notice

This skill is adapted from **Derivation Verify** by fkguo (Feng-Kun Guo) — https://github.com/fkguo/nullius/tree/HEAD/skills/derivation-verify
Source path `skills/derivation-verify` at commit `1cbf67694c59033b3b288d91310c9ed8afad3d61`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools.
- The two executors (the native Workflow script and the multi-backend CLI runner) replaced by a manual protocol: blind lanes are run in fresh chats, by other people or by other models, from a neutral lane packet Claude writes; at most one in-chat lane can count as input-independent.
- The comparator logic (equivalence clustering, independent recomputation with veto, five-axis independence assessments with exact-quote evidence, method-risk assessments, tie-break iteration, acceptance rules and matrix fields) kept as in-chat steps and templates; automated capture, hashing, read-coverage and byte/token budgeting dropped.
- Published-expression comparison and the suspected-typo procedure kept, with web search optional for errata.
- The whole-notebook review command, test suite and references to sibling skills dropped; routing advice for transcription checks and implementation claims kept in general terms.
- Plain-language explanations added for secondary school students.
