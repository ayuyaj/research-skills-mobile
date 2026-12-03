# Notice

This skill is adapted from **FEM/CAE Governance (femis)** by test1card — https://github.com/test1card/femis-skill
Source path: repository root, at commit `ceff46782f8379425162f7de42a46312f07704a5`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The original repository's NOTICE file reads:

> femis
> Copyright 2026 The femis Authors
>
> This product is licensed under the Apache License, Version 2.0 (the "License");
> see the LICENSE file for the full text. You may obtain a copy of the License at:
>
>     http://www.apache.org/licenses/LICENSE-2.0
>
> Unless required by applicable law or agreed to in writing, software distributed
> under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
> CONDITIONS OF ANY KIND, either express or implied. See the License for the
> specific language governing permissions and limitations under the License.

All files in this folder were modified from the original.

## Changes
- Rewritten for the Claude app with no installed tools; the student runs simulations in their own software and pastes the key numbers.
- Kept the core governance method: the four principles, the SMOKE / DEBUG / ENGINEERING / SIGNOFF modes with compulsory checks, the seven-question pre-claim self-check, the never-do-alone list, the canonical eleven-step workflow, units table, sanity checks table, claim templates, escalation cases, failure triage and common mistakes.
- The helper scripts (`gci.py`, `units_check.py`, `yplus.py`, `hourglass_check.py`, `mac.py`, `rainflow.py`) are replaced by step-by-step procedures in `references/checks-and-calculators.md` with the same formulas, thresholds, verdicts and worked examples, plus short optional Python snippets written for this version. The repository tooling (`provenance_coverage.py`, `live_eval.py`, `run_skill_evals.py`, tests) and the run manifest template were dropped; the manifest fields became a run-record checklist.
- Thirty-four reference files condensed into three (`checks-and-calculators.md`, `claims-and-escalation.md`, `physics-quick-reference.md`). Solver-specific material (install and licence discovery, batch commands, vendor scripting and contact pitfalls, platform commands, software landscape, live-session driving, the claims sourcing map and provenance tags) dropped or reduced to tool-neutral rules.
- Executor and automation-boundary material (headless versus GUI classification for professional solvers) replaced by a human-judgment rule addressed to the student.
- Branding images and README removed; plain-language explanations added for secondary school students; a never-fabricate rule added.
