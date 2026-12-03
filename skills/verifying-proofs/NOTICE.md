# Notice

This skill is adapted from **Verifying Proofs** by chgagne — https://github.com/chgagne/claude-skills-research/tree/HEAD/verifying-proofs
Source path `verifying-proofs` at commit `dcec1ae0c9184adc04ce040013b90f78364f527a`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; accepts pasted text, PDFs and photos of handwritten work.
- The proofcheck script (step segmentation, symbol-domain provenance, three-state side conditions, exact-rational sampling, SymPy/Z3/finite-difference engines, composition rules, severity ladder, two-translation adjudication, coverage-first report) replaced by in-chat rules in references/checking-rules.md; the second translation is done by Claude itself rather than by two sub-agents.
- Lean certification kept as an option: Claude writes the file and the student compiles it in a browser-based Lean editor; the lean-certify script's "clean" criteria kept as a checklist.
- `reference/structural-audit.md` adapted; `engines.md`, `step-ledger.md`, `design-notes.md`, `lean.md` and `false-alarms.md` condensed (parser-specific details and benchmark tables dropped, transferable false-alarm lessons kept).
- Removed script options, file paths, evaluation details and cross-references to companion skills. Plain-language explanations for secondary school students.
