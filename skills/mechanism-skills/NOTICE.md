# Notice

This skill is adapted from **Mechanism Skills** by zjunlp — https://github.com/zjunlp/Mechanist/tree/HEAD/skills/mechanism-skills
Source path `skills/mechanism-skills` at commit `2dfe8801cfafe95573fea717248d02c5f027b4ab`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the routing file kept with its eleven families, premise, signal, cost, advantages and limitations, selection table, practical tips (finding a public SAE, token position, intervention layer, strength calibration, long-response metrics) and the screen-decode-verify-recover-re-base composition.
- The mandatory three-level loading cascade (routing file, family file, submethod file) kept, now pointing to four condensed reference files that merge the eleven family files and their submethod files.
- About 30 submethod demo scripts and their library API references (TransformerLens, SAELens, ROME, ACDC, EAP-IG, tuned lens, CAA, RepE, SHAP, FastSHAP, CLIP-Dissect, Zennit-CRP and others) dropped; their method content summarized from the submethod files and the papers they cite, and replaced by short original Google Colab sketches.
- Paper reference lists folded into the family notes.
- Cross-round memory files (`EXPERIMENT_PLAN.md` "families already settled") replaced by asking the student which families were tried; the settled/inconclusive/pin rules kept.
- A claim-strength table, control requirements, plan and result output formats, and plain-language explanations for secondary school students added.
