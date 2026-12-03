# Search Strategy and Support Grading

## Turn a claim into searchable concepts

Break each sentence into:

- **phenomenon**: what is being claimed;
- **entity**: gene, protein, pathway, compound, intervention, technology, population or ecosystem;
- **relationship**: increases, decreases, predicts, regulates, causes, associates with, improves, detects;
- **context**: species, tissue, disease, cell type, place, time period, device, method or dataset;
- **boundary**: "in cancer cells", "after treatment", "in older adults", "under drought".

Write queries at three levels:

1. **precise**: entity + relationship + outcome + context;
2. **synonym**: alternative names and abbreviations;
3. **broad**: field context, if no direct paper turns up.

For non-English claims, translate the scientific concepts, not the sentence word for word. Keep acronyms and standard names unchanged. Search in English unless the topic is specifically about one country's research or language.

## Support grades

Use the smallest grade you can defend:

| Grade | Meaning | Good use |
|---|---|---|
| strong support | Directly tests the same core relationship in a similar context | Experimental, mechanistic or quantitative claims |
| partial support | Supports one part, or a narrower setting | Carefully qualified claims |
| background support | Establishes field context or an earlier observation | Introduction or background sentences |
| contradictory/limiting | Conflicts with or narrows the claim | Discussion or limitations; avoid citing as support |
| metadata-only candidate | Title or metadata suggests relevance; abstract or full text not checked | Screening only |

## Evidence note template

```text
Claim: [original claim]
Paper: [first author / year / title / journal / DOI]
Support grade: [grade]
Evidence basis: [title / abstract / publisher page / full text]
Reasoning: [why the result does or doesn't support the exact claim]
Citation wording: [how to phrase the sentence if this citation is used]
```

## Common failure modes

- The paper is about the same disease but tests a different mechanism.
- The paper shows an association, but the sentence claims causation.
- The evidence comes from a different species, cell type or patient group.
- A review is used as primary evidence when original research exists.
- The claim is too broad for one citation.
- The journal title contains "Nature" but the journal is not in Nature Portfolio.

## Better search moves

- Add the method or model when results are too broad: single-cell, CRISPR screen, organoid, randomized, cohort, meta-analysis, cryo-electron microscopy.
- Add context terms when there are many irrelevant hits: tissue, species, cell type, disease subtype, exposure, intervention, outcome.
- Search the opposite direction if the claim may be overconfident: inhibits vs activates, resistance vs sensitivity, risk vs protective.
- Use recent-year limits in fast-moving areas, but remove them if no in-scope paper appears.
