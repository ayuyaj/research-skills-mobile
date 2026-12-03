# Extraction schema and report templates

## Benchmark record (one per paper)

Keep this in the chat and update it as more of the paper is read.

**Paper**

| Field | Value |
|-------|-------|
| ID | arXiv ID or a short local ID |
| Title | |
| Links | arXiv page, PDF (only links actually opened or supplied) |

**Benchmarks** (one row per evaluated dataset; the row below only illustrates the format, it is not a fact about any paper)

| Dataset | Dataset link | Task (ability evaluated) | Metrics (name, ↑/↓/?, meaning) | Protocol | Compared methods (name: relationship) | Evidence | Assets | Notes |
|---------|--------------|--------------------------|--------------------------------|----------|----------------------------------------|----------|--------|-------|
| AudioCaps | to check | text-to-audio generation quality | FAD ↓ (distance between real and generated audio statistics); KL ↓; IS ↑ | test split, 10 s clips | AudioLDM: baseline; Make-An-Audio: outperform | Table 2 rows 1–6 | Table 2 | training data in notes |

- **Metric direction:** `↑` higher is better, `↓` lower is better, `?` unknown (say so).
- **Relationship** of a compared method: `baseline`, `compare_with`, `outperform`, `ablation` (a cut-down version of the paper's own method) or `other`, each with short evidence.
- **Protocol:** split, prompt setting, length, zero-shot or few-shot, human evaluation, and so on.
- **Assets:** tables or figures that hold the evidence (e.g. "Table 3", "Fig. 4").
- **Notes:** uncertainty, caveats, training-only datasets.

**Evaluation scripts**

| Name | URL (found / to check) |
|------|------------------------|

**Related-work edges**

| Source | Target | Reason |
|--------|--------|--------|
| Paper A | Method B | compared on AudioCaps with FAD/KL |

## Search plan (Mode 2)

```markdown
**Task:** text-to-audio generation
**Seed queries:** text-to-audio generation; text guided audio generation; audio generation from text; controllable audio generation; instruction following audio generation; anything-to-audio generation
**Benchmark queries:** text-to-audio generation benchmark; audio generation evaluation metrics; audio generation dataset FAD KL IS
**Ranking preference:** 1. method/system papers with experiments 2. papers with result tables 3. benchmark papers 4. project pages or datasets only for links
**Excluded words:** survey, review, workshop
**Limits:** 15 papers, depth 2
```

Candidate ranking table:

| Rank | Paper | Date | Title hits ×2 | Abstract hits ×0.5 | Queries matched ×0.7 | Experiment words ×0.25 | Score | Seed? |
|------|-------|------|---------------|--------------------|----------------------|------------------------|-------|-------|

## Single-paper report

```markdown
# Benchmark Analysis: [Paper Title]

[arXiv](link) | [PDF](link)

## Conclusion
[One sentence: what benchmark/evaluation set-up this paper uses and what ability it evaluates.]

## Benchmark Table
| Dataset | Link | Evaluated Ability | Metrics | Compared Methods | Evidence |
|---|---|---|---|---|---|
| AudioCaps | to check | ... | FAD↓, KL↓, IS↑ | AudioLDM, ... | Table 2 |

## Datasets And Metrics
### AudioCaps
- Purpose:
- Metrics:
- Compared methods:
- Evidence:
- Notes:

## Experiment Figures/Tables
[Only if requested: which table or figure, what it shows, key numbers as printed.]

## Related Work / Baselines
- Method A: comparison baseline on AudioCaps
```

If nothing could be extracted, say: "No evaluated benchmark datasets were found in the text read so far," and list what is still needed.

## Direction survey report

```markdown
# Benchmark Survey: [Direction]

Generated: [date]

## TL;DR
[Which benchmarks are most useful, what they evaluate, and what gaps remain.]

## Basic Metrics
- **FAD↓**: ...
- **KL↓**: ...
- **IS↑**: ...
- Open evaluation scripts: ...

## Benchmark Overview
| Dataset | Link | Suitable Task | Common Metrics | Representative Work |
|---|---|---|---|---|

## Representative Works
### [Paper title](link)
- **[Dataset]**: [task]; metrics: ...; compared methods: ...
  - Evidence: ...
  - Notes: ...

## Grouped By Benchmark
### AudioCaps
- **Paper A**: uses AudioCaps; metrics: FAD, KL; compared with: B, C.

### Clotho
...

## Experiment Figures/Tables
[Only if requested.]

## Related Work Discovery Path
- Paper A -> compare_with B, C -> expanded to B, C (on AudioCaps)
```

When no explicit edges were recorded, build the discovery path from the compared methods: "Paper -> compare_with Method -> related candidate on Dataset".
