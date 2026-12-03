# Notice

This skill is adapted from **Dataset Version Manifest** (`version-dataset`) by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/version-dataset
Source path `skills/version-dataset` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `dataset-version-manifest` and rewritten for the Claude app with no installed tools.
- The command-line tool `version_dataset.py` (manifest / verify / diff, `--strict`, `--base`, `--stamp`) is no longer run; a condensed version of its hashing and comparison logic is given as a code block (references/manifest_code.md) for a code tool or Google Colab. Backward compatibility with older manifests (legacy unescaped column hashes) was dropped.
- Kept the lock / verify / diff gates, the rule never to claim "unchanged" without a real verification, the drift categories and the non-deterministic artifact policy.
- Dropped the CI usage, demo lock files and hand-offs to other skills in the original collection.
- Added plain-language explanations of hashing, seeds and determinism for secondary school students.
