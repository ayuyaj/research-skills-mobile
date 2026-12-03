# Notice

This skill is adapted from **mpltweak** by shdbl — https://github.com/shdbl/mpltweak/tree/HEAD/skills/mpltweak
Source path `skills/mpltweak` at commit `ffdfe8a7c31bdaeb6059fbe428bb1aaefe6689be`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Translated from Chinese and rewritten for the Claude app with no installed tools.
- The original guides an agent in driving the `mpltweak` desktop tool (interactive drag window, parameter files, write-back with backup, three-layer verification and rollback). Replaced with an in-chat workflow: the student describes layout changes in words, Claude computes exact positions and font sizes and writes a minimal plain-matplotlib edit.
- Kept the iron rules: no tool code in the student's script, layout only, change list shown and explicit confirmation before writing back, in-place edits where a number exists and one marked block otherwise, refusing to write when the target axes cannot be identified, and never calling an unverified result verified.
- Turned the drag gestures (align, distribute, equal size, legend snap, trim margins) into arithmetic, and the tool's `check` command into an in-chat layout checklist.
- Kept the matplotlib pitfalls (tight_layout order, layout-engine conflicts, colorbar locator, discrete-colour clim, fixed-aspect axes, legend rebuild).
- Dropped installation, command reference, GUI backends, keyboard shortcuts, version/update checks, JSON result fields and links.
