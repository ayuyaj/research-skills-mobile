# Notice

This skill is adapted from **Draw.io Reconstruction** by HKUSTDial — https://github.com/HKUSTDial/Supervisor-Skills/tree/HEAD/others/drawio-reconstruction
Source path `others/drawio-reconstruction` at commit `364d96236dab51eacbeb45bcfb56ebd7e3938d5c`.
Original license: MIT, from the LICENSE file in the skill's folder (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `hkustdial-drawio-reconstruction` and rewritten for the Claude app with no installed tools.
- Removed the Draw.io desktop CLI export, the batch manifest and verification scripts, parallel workers, and environment/dependency instructions. The XML is written in the chat (or as a download) and rendered by the student in the diagrams.net web app.
- The checker script (`check_drawio.py`) turned into an in-chat technical checklist, including its text-fit estimate, containment, duplicate-icon, SVG-encoding, complex-visual and HTML-leak checks.
- The crop helper (`crop_assist.py`) turned into a procedure for an optional code tool, with a placeholder-and-photo-editor fallback.
- Added `references/drawio-reference.md` (inventory template, XML skeleton, style snippets based on the bundled examples, checklist).
- The example `.drawio` files, images and README promotion (benchmark, recommended model) were not carried over; plain-language definitions added.
