# Notice

This skill is adapted from **Gemini Deep Research** by sanjay3290 — https://github.com/sanjay3290/ai-skills/tree/HEAD/skills/deep-research
Source path `skills/deep-research` at commit `c84255839a1bfaa06d681aa528f9b50d70002afb`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the folder name `gemini-deep-research` is kept as the skill id, but the skill no longer calls Gemini.
- `scripts/research.py` (a client for the Gemini Deep Research API with polling, streaming, continuation and a local history cache) is replaced by Claude carrying out the plan, search, read, iterate and synthesize steps that the remote agent performed, using the chat's web search when available or student-provided sources otherwise.
- The script's `--format` option becomes the student's optional report structure; `--continue` becomes follow-up questions in the same chat; `--json` becomes an optional table or JSON block.
- Removed API key setup, `.env` configuration, install steps, cost tables, exit codes and links to Google services.
- Added a default report template, a citation check, explicit no-fabrication rules and plain-language guidance for secondary school students.
- This is a modified version of the original work, as required by section 4(b) of the Apache License 2.0.
