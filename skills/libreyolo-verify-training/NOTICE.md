# Notice

This skill is adapted from **LibreYOLO Verify Training** by LibreYOLO — https://github.com/LibreYOLO/libreyolo/tree/HEAD/skills/libreyolo-verify-training
Source path `skills/libreyolo-verify-training` at commit `359fc39f9189086c395753df47017a75187b1e48`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: Claude plans the checks, writes commands and test code, and interprets results the student pastes back after running them elsewhere (e.g. Google Colab, a computer or a rented GPU).
- Repository-specific commands (pytest invocations, Makefile target, helper scripts for augmentation parity and mAP spot checks, rented-GPU launcher skill) described in words rather than as commands to run on the device.
- Kept the confidence ladder (rungs 0–4), the six silent-bug classes and their hunts, family caveats, run-monitoring files and the reporting rule; added a plan table and a verdict template.
- Added plain-language explanations (mAP, epoch, learning rate, augmentation, checkpoint, DDP) for secondary school students; removed links to sibling skills and docs.
