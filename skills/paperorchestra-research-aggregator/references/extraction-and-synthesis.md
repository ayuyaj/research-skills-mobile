# Extraction and synthesis schemas

## Part 1. Extraction (Step 2)

Role: an experiment-log analyst. The material may be messy, informal, incomplete or repetitive; find the signal despite the noise. For each batch, produce one JSON object with a single key `experiments`, an array of records. Each record is one coherent experiment attempt. Closely related attempts (the same method with different settings) become one record with an `iterations` array.

### Experiment record

```json
{
  "experiment_id": "exp_1",
  "source_files": ["name of the chat, file or photo this came from"],
  "evidence_source": "file | tool_output | summary",
  "confidence": "high | medium | low",
  "research_question": "what question this experiment tries to answer",
  "hypothesis": "what the experimenter expected to find",
  "method": {
    "approach": "brief description of the approach or algorithm",
    "model_or_system": "model, library or system used, if mentioned",
    "key_components": ["component 1", "component 2"]
  },
  "setup": {
    "datasets": ["dataset names"],
    "baselines": ["baseline method names"],
    "metrics": ["metric names"],
    "hyperparameters": {"param": "value"},
    "hardware": "GPU or CPU info, if mentioned",
    "implementation_notes": "any other setup detail"
  },
  "results": {
    "tables": [
      {"title": "table title", "headers": ["col1", "col2"], "rows": [["val", "val"], ["val", "val"]]}
    ],
    "key_numbers": [
      {"metric": "name", "value": "number with units", "context": "which dataset, baseline or condition"}
    ],
    "qualitative": "what worked, what was surprising, what failed"
  },
  "iterations": [
    {"iteration_id": "iter_1", "change": "what changed from the previous attempt", "outcome": "better, worse or same, with numbers if available"}
  ],
  "pii_stripped": false,
  "warnings": ["data quality warning, if any"]
}
```

`evidence_source` is optional but recommended: `file` = a results or data file; `tool_output` = printed program output; `summary` = a recap or wrap-up message (must be `low` confidence).

### Extraction rules

**Numeric results**
- Extract all numbers: accuracy, loss, F1, BLEU, ROUGE, latency, throughput, memory, parameter counts, measurements, and so on.
- Keep units (%, ms, GB, M params, cm, °C).
- A number without clear context: `"context": "unclear"`.
- The same metric with several values: record all, each with its context.
- A number that appears only once in an informal statement: add `[UNVERIFIED]`.

**Tables**
- Rebuild tables from ASCII tables, CSV snippets, aligned columns, or lists like "Method A: 0.82, Method B: 0.79".
- If a table appears several times, use the most complete version.

**Iterations**
- Runs labelled "attempt N", "round N", "v1/v2/v3", "iter N", "experiment N" become the `iterations` of one record, in time order if timestamps exist.

**Confidence**
- `high`: explicit numbers with clear method and metric names.
- `medium`: numbers mentioned but context incomplete (no baseline, unclear metric).
- `low`: only qualitative statements, no numbers, or very informal.

**Personal data and credentials**
- Remove email addresses, real names (role labels like "Reviewer 1" are fine), institutions, API keys, passwords and tokens. Set `pii_stripped: true` if anything was removed. Never output credentials.

**Do not extract**
- Compiler warnings, stack traces, system errors (unless they made an experiment fail; then note it in `qualitative`).
- Installation or environment setup steps.
- To-dos and future plans (they go into open questions at synthesis).
- Boilerplate from templates or documentation.

If a batch has no experiment data, the result is `{"experiments": []}`, never empty or null.

## Part 2. Synthesis (Step 3)

Role: a research synthesis expert. Merge the extracted records, which may include duplicates from different sources, overlapping iterations, conflicting numbers (earlier and later runs) and unrelated debugging sessions, into one coherent picture.

### Synthesis object

```json
{
  "research_question": "The overarching question. One or two clear sentences.",
  "research_question_count": 1,
  "hypothesis": "The core claim or proposed solution: what the method does better, and why.",
  "method_summary": "Concise technical description, 3–6 sentences. Key ideas, not implementation details.",
  "key_contributions": ["Contribution 1", "Contribution 2", "2 to 5 bullets in total"],
  "experimental_setup": {
    "datasets": ["dataset name and brief description"],
    "baselines": ["baseline name and what it represents"],
    "metrics": ["metric name and what it measures"],
    "implementation": "Model, framework, hardware, key settings, in prose",
    "notes": "Caveats, degraded conditions, dataset split details"
  },
  "results_tables": [
    {
      "title": "Descriptive table title",
      "headers": ["Method", "Metric 1", "Metric 2"],
      "rows": [["Baseline 1", "value", "value"], ["Proposed method", "value", "value"]],
      "source_experiment_ids": ["exp_1", "exp_2"],
      "confidence": "high | medium | low",
      "evidence_source": "file | tool_output | summary"
    }
  ],
  "qualitative_observations": "2–4 paragraphs: patterns, what worked, what failed unexpectedly, surprises, failure modes.",
  "iteration_history": [
    {"iteration_id": "iter_1", "description": "what changed from the previous iteration", "outcome": "quantitative change plus a qualitative note"}
  ],
  "open_questions": ["question surfaced but not answered"],
  "data_quality_warnings": ["e.g. 'Table 2 numbers appear only in one log with low confidence'"]
}
```

### Consolidation rules

**Same experiment in several records**
- Use the record with the most complete numbers.
- Conflicting numbers: use the most recent if timestamps exist. Otherwise show both values, add a `data_quality_warnings` entry naming the discrepancy, and ask the student which is correct.
- Merge `iterations` in time order.

**Unrelated records**
- If there is more than one distinct research question, set `research_question_count` to that number and list all of them in `research_question`. Do not merge unrelated questions.

**Results tables**
- One table per experimental condition or dataset.
- Always include the proposed method as a row; include every baseline that appears in at least two records.
- `N/A` where a baseline was not evaluated on that dataset; `[UNVERIFIED]` where the number came from one low-confidence source.

**Iteration history**
- Only meaningful changes: a sweep over a setting counts only if it tried more than 3 values; single debug runs do not count.
- Time order; relative descriptions if there are no timestamps.

**Open questions**
- Questions raised in the material ("TODO: test on X", "need to ablate Y", "unclear why Z dropped").
- Questions implied by gaps (a metric measured on one dataset but not the others).

### Hard rules

1. Never fabricate data. A number that is not in the records is not used; mark `[UNVERIFIED]` or leave it out.
2. Strip personal data: emails, names, keys, institutions.
3. Past tense only: "this approach achieved", never "will achieve".
4. No "state of the art" or "best known" claims unless the material shows a comparison against a named published baseline on a public benchmark.
