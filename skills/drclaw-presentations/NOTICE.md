# Notice

This skill is adapted from **Academic Presentations & Demo Video** by OpenLAIR — https://github.com/OpenLAIR/dr-claw/tree/HEAD/skills/making-academic-presentations
Source path `skills/making-academic-presentations` at commit `37493cd93b12fbf34bed68c6c6402b6e19aaf6d2`.
Original license: AGPL-3.0 for Dr. Claw contributors' additions, as explained in the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `drclaw-presentations` and rewritten for the Claude app with no installed tools.
- Kept the four-stage pipeline, the rule that the human owns the outline, the edit-first slide priority, the deck-style block and the title-slide pattern.
- Gemini CLI image generation becomes image prompts the student can use in any image tool; slides are delivered as slide-by-slide content or, if the app can create files, a .pptx or PDF.
- The `batch_tts_edge.py` and `batch_tts_kokoro.py` scripts and TTS install steps are replaced by narration-text preparation, phone recording or read-aloud options, and a reference listing the voices and formats.
- ffmpeg and LibreOffice commands moved to a reference for use on a computer; on the phone, video is assembled with a slide app or video editor.
- API key setup and install instructions removed; plain-language explanations added for secondary school students.
- This adapted skill is distributed under the same license as the original.
