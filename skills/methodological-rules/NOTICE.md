# Notice

This skill is adapted from **Methodological Rules & Saturation** (`methodological-rules`) by linxule (Xule Lin, Kevin Corley) — https://github.com/linxule/interpretive-orchestration/tree/HEAD/plugin/skills/methodological-rules
Source path `plugin/skills/methodological-rules` at commit `76ddef35e7c2efc57646772b8edc6ac52d880f04`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools. The ten Node.js scripts (generate-rules, check-phase, update-rules, phase, strain-check, apply-preset, saturation-tracker, workspace-branch, researcher-team, viz-dashboard), the config.json state, `.claude/rules/` files and the PostPhaseTransition hook are replaced by a Methods Log the student keeps and Claude updates in the chat.
- Kept the logic of the scripts as in-chat steps: phase order and relax rule, friction levels, override log and 3-override strain review with its prompts, preset defaults, proactive prompts with cooldowns, the four-dimension saturation score and its thresholds and levels, branch fork/merge/abandon rules (50-character synthesis memo), team roles, attribution and ICR outcomes, and dashboard views.
- The JSON presets and prompts became markdown tables (references/presets-and-prompts.md); the three rule templates became fill-in rule texts (references/rule-texts.md).
- The refinement count uses "changes while coding the last 5 documents" instead of the original's timestamp approximation (last 10 changes within five days).
- Added plain-language explanations for secondary school students; removed references to other plugin commands and agents.
