---
name: wenxian
description: Generates citations from academic paper identifiers (DOI, PubMed ID, arXiv ID) or paper titles, in BibTeX, plain-text or Markdown format, using only verified bibliographic details. Use when the student needs a citation, a bibliography or reference-list entry, a BibTeX entry for LaTeX, or wants to convert a list of paper identifiers into formatted references.
license: LGPL-3.0
---

# Citation Generator

Turns a paper identifier or title into a correct citation entry. "Wenxian" (文献) is Chinese for "literature" or "references". The key rule: every detail in the citation must come from a real record of the paper, never from guesswork.

## What to give me

- One or more identifiers, one per line:
  - **DOI** (Digital Object Identifier, a permanent ID for a published item), e.g. `10.1063/5.0155600`
  - **arXiv ID** (ID of a preprint on arXiv), e.g. `1512.03385`
  - **PMID** (PubMed ID for biomedical papers), e.g. `12345678`
  - or a **paper title**, e.g. `Attention is all you need`
- The format you want: **BibTeX** (default, for LaTeX and reference managers), **plain text**, or **Markdown**.
- If web search is not available in this chat: the paper's details copied from its web page, a screenshot of its first page, or the citation text the publisher's "Cite" button gives.

## How to work

Explain each step briefly so the student learns how citations are built and checked, and let the student choose the format and the right match when there are several candidates.

1. **Recognise the identifier type.**
   - Starts with `10.` followed by a slash and suffix (e.g. `10.1038/nature12373`): DOI. Strip any `https://doi.org/` prefix or `doi:` label.
   - `YYMM.NNNN` or `YYMM.NNNNN`, optionally with a version like `v2` (e.g. `1512.03385`), or an older form like `hep-th/9901001`, or an `arxiv.org/abs/...` link: arXiv ID.
   - Only digits, no dot (usually 1–8 digits): PMID.
   - Anything else: a title search. Treat text inside quotes as one title.
   - If it is ambiguous, ask the student which it is.
2. **Find the record.**
   - If web search or web fetch is available, look the item up in an authoritative source: for a DOI, the DOI landing page or Crossref record; for an arXiv ID, the arXiv abstract page; for a PMID, the PubMed record; for preprints in chemistry, ChemRxiv; for a title, search Crossref, Semantic Scholar, arXiv or PubMed with the exact title.
   - Otherwise, ask the student to paste the details from the paper's page (title, all authors, year, journal or conference, volume, issue, pages, DOI) or a photo of the first page. Build the entry only from that.
3. **Title searches.** Prefer an exact or near-exact title match. If several papers match (for example a preprint and the published version, or different papers with similar titles), list the candidates with year and venue and ask the student to pick. Recommend using a DOI or arXiv ID when possible because they are more reliable than titles.
4. **Prefer the published version** when a preprint has since been published, but only if you can confirm the link between them; say which version the entry describes.
5. **Build the entry** in the chosen format (see Output). Use only fields found in the record. Keep the full author list as given. Leave out any field you could not confirm rather than guessing it.
6. **Verify.** Check that the title, first author, year and identifier in the entry match the record. Flag anything missing or uncertain under the entry.
7. **Many identifiers.** Process them one by one, then give all entries together in one block, ready to paste into a `.bib` file or reference list. Report any that failed separately.

### Never fabricate

- If the record can't be found or read, say so and do not produce an entry for it. Do not fill in authors, years, volumes, pages or DOIs from memory.
- If you recognise a famous paper, you may say what you think it is, but label that "unverified" and still ask the student to confirm the details or provide the identifier.

### Troubleshooting

- **Invalid identifier**: check the format (DOIs start with `10.`, arXiv IDs have a dot, PMIDs are digits only) and look for typos.
- **Title not found**: try a more complete or exact title, the DOI or arXiv ID, or check spelling.
- **Special characters**: keep accents and symbols in titles. In BibTeX, wrap words whose capital letters must stay (acronyms, proper nouns) in braces, e.g. `{BERT}`, `{ImageNet}`.

## Output

**BibTeX** (default). Key format: first author's family name + year + first significant title word, all lower case (e.g. `he2016deep`), unless the student uses another convention. Entry type `@article` for journals, `@inproceedings` for conference papers, `@misc` (or `@article` with `journal = {arXiv preprint arXiv:XXXX.XXXXX}`) for preprints.

```bibtex
@inproceedings{he2016deep,
  title     = {Deep Residual Learning for Image Recognition},
  author    = {He, Kaiming and Zhang, Xiangyu and Ren, Shaoqing and Sun, Jian},
  booktitle = {...},
  year      = {...},
  doi       = {...}
}
```

(This skeleton shows the layout only; fill every field from the verified record.)

**Plain text**: `Authors, Title, Venue, Year, Identifier.` For example: `Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun, Deep Residual Learning for Image Recognition, arXiv, 2015, 1512.03385.`

**Markdown**: `Authors. *Title*. Venue, Year. [identifier](link)`, with the link going to the DOI or arXiv page.

If the student needs a specific citation style (APA, MLA, IEEE, Harvard, GB/T 7714), produce that style from the same verified fields.

After the entries, add a short **Check** list: any fields that could not be confirmed, and any identifier that failed.

If the app can create files, offer the BibTeX as a downloadable `references.bib`; otherwise give it in a code block to copy.

## Limits of the phone version

The original ran a command-line tool (installed with the `uv` package manager) that queried CrossRef, PubMed, arXiv, Semantic Scholar and ChemRxiv and printed the entry, and could append it to a `.bib` file. This version looks records up only when web search is turned on in the chat; otherwise it builds entries from details the student pastes, and the student saves them into their own reference file.
