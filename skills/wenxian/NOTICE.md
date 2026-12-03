# Notice

This skill is adapted from **Wenxian** by njzjz — https://github.com/njzjz/wenxian/tree/HEAD/skill
Source path `skill` at commit `3b1c0a856a552ea1f06a1c77196fa91fefe802dc`.
Original license: LGPL-3.0, declared in the skill's frontmatter and the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: the `uvx wenxian` command-line tool and its install steps were removed.
- Lookups against CrossRef, PubMed, arXiv, Semantic Scholar and ChemRxiv now happen through the chat's web search when available, or from details the student pastes.
- Added identifier-recognition rules, candidate selection for title searches, a verification step and explicit no-fabrication rules.
- Output formats (BibTeX, plain text, Markdown) kept; added a note on other citation styles.
- Removed frontmatter metadata (compatibility, author, version, repository).

This adapted skill is distributed under the same license as the original.
