# Notice

This skill is adapted from **Grant Proposal Skill** by borghei (Amin Borghei) — https://github.com/borghei/Claude-Skills/tree/HEAD/research/grants
Source path `research/grants` at commit `8af464db1719d78007b18bb60079f805ab857739`.
Original license: MIT with the Commons Clause License Condition v1.0 ("MIT + Commons Clause" in the skill's frontmatter; full text in LICENSE.txt). The frontmatter here says `MIT` because only SPDX identifiers are accepted, but the Commons Clause still applies to this adapted skill.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

Commons Clause notice, as required by the license: the Software is provided under the MIT License subject to the Commons Clause License Condition v1.0, which does not grant the right to Sell the Software (to provide, for a fee or other consideration, a product or service whose value derives entirely or substantially from the Software). Software: Claude Skills Library. License: MIT. Licensor: Amin Borghei (borghei).

## Changes
- Rewritten for the Claude app with no installed tools.
- The three Python tools (`funder_fit_scorer.py`, `proposal_structure_validator.py`, `budget_realism_checker.py`) are replaced by in-chat workflows with the same point tables, cut-offs, section lists, page limits, thresholds, severities and verdicts; the JSON samples became fill-in tables.
- Three reference files condensed into one background reference; a specific salary-cap figure was replaced by "check the current cap".
- Exit codes, CLI options and links to other skills in the original library removed; web search made optional.
- Added guidance for school-scale grants (foundation or generic structure; institution-only budget checks marked not applicable), a never-fabricate rule, and plain-language explanations for secondary school students.
- Use of this skill is limited by the Commons Clause: it may not be sold or offered as a paid product or service.
