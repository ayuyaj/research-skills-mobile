# Notice

This skill is adapted from **Patent Research** by borghei (Amin Borghei) — https://github.com/borghei/Claude-Skills/tree/HEAD/research/patent
Source path `research/patent` at commit `8af464db1719d78007b18bb60079f805ab857739`.
Original license: MIT with the Commons Clause License Condition v1.0 ("MIT + Commons Clause" in the skill's frontmatter; full text in LICENSE.txt). The frontmatter here says `MIT` because only SPDX identifiers are accepted, but the Commons Clause still applies to this adapted skill.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

Commons Clause notice, as required by the license: the Software is provided under the MIT License subject to the Commons Clause License Condition v1.0, which does not grant the right to Sell the Software (to provide, for a fee or other consideration, a product or service whose value derives entirely or substantially from the Software). Software: Claude Skills Library. License: MIT. Licensor: Amin Borghei (borghei).

## Changes
- Renamed to `patent-research` and rewritten for the Claude app with no installed tools.
- The three Python tools (`prior_art_search_planner.py`, `claim_landscape_mapper.py`, `patentability_scorer.py`) are replaced by in-chat workflows that apply the same rules, thresholds, statuses, messages and verdicts; the JSON input samples became fill-in tables.
- Three reference files condensed into one background reference.
- Exit codes, CLI options and links to other skills in the original library removed; web search made optional.
- Added a warning about public disclosure (such as science fairs) before filing, a never-fabricate rule, and plain-language explanations for secondary school students. Kept the "research aid, not a legal opinion" guardrail.
- Use of this skill is limited by the Commons Clause: it may not be sold or offered as a paid product or service.
