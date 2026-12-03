---
name: paperorchestra-outline-agent
description: Turns raw research materials (an idea or method summary, an experiment log with results, a paper template or required section list, and the submission or assignment guidelines) into one strict JSON paper outline with a figure plan, a literature-search plan for the Introduction and Related Work, and a section-by-section writing plan with citation hints. Use when the student asks to outline a paper or report from their notes and results, plan the structure of a research write-up, or decide which figures and references a paper needs.
license: MIT
---

# Paper Outline Planner

Turns your research idea, results and writing rules into a detailed plan for a paper: which figures to make, what literature to look for, and what goes in every section. The plan is a single JSON object (a structured text format that other tools and people can read), checked against strict rules, plus a short readable summary.

This is Step 1 of a five-step paper-writing method (outline, figures, literature review, section writing, refinement) from the PaperOrchestra paper (Song et al., 2026, arXiv:2604.05018).

## What to give me

Four inputs. Paste them into the chat, attach them as files or PDFs, or photograph printed pages. Ask for them one at a time, in this order:

1. **Idea**: what the project is about. The problem, the method or approach, the core contributions, and any equations or diagrams of the method.
2. **Experiment log**: what was done and what came out. Setup (datasets, tools, conditions), raw numbers and tables, ablations (tests that remove one part to see its effect), and observations.
3. **Template or section list**: the section headings the paper must use. This can be a LaTeX template (a typesetting file whose `\section{...}` lines give the skeleton), a teacher's report format, or a competition's required headings. If there is none, use: Abstract, 1. Introduction, 2. Related Work, 3. Method, 4. Experiments, 5. Conclusion.
4. **Guidelines**: page or word limit, mandatory sections, and the venue or deadline (the conference, journal, competition or class it is for).

If the idea or the log is missing or very thin (a few lines, no numbers), say so and ask whether to continue. If the student has only scattered notes and logs, suggest organising them into an idea summary and an experiment log first.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which figures, which clusters of related work, how to split sections).

**Global rule: do not analyse the inputs one by one in isolation.** Every part of the outline must combine information from all four inputs.

### Step 1. Read and cross-link everything

Read all four inputs. Note: the core claim, the measured evidence for it, the datasets, baselines (existing methods the results are compared against), metrics, models and tools mentioned, the section skeleton from the template, and the length limit.

### Step 2. Work out the cutoff date

The literature plan must not ask for papers published after a **cutoff date**. Derive it from the guidelines: the cutoff is roughly the submission deadline (for example "ICLR 2025, cutoff October 2024"; "CVPR 2025, cutoff November 2024"). If the guidelines give no venue or date, use one month before today's date. State the cutoff to the student.

### Step 3. Plotting plan (Directive 1)

Combine the experiment log and the idea to find the most convincing evidence. Decide which figures are essential to show the claim visually (for example a results comparison, a convergence curve, an overview diagram of the method). For each figure fill all six fields:

| Field | Rule |
|---|---|
| `figure_id` | Meaningful snake_case name (lowercase letters, digits, underscores only), e.g. `fig_framework_overview`, `fig_ablation_study_parameter_sensitivity`. Must not contain the word "figure" (the `fig_` prefix is fine). No `fig_1` or `chart`. |
| `title` | Short human title. |
| `plot_type` | Exactly `"plot"` (a chart of numbers) or `"diagram"` (a concept, pipeline or architecture drawing). |
| `data_source` | Exactly `"idea.md"` (concept from the idea), `"experimental_log.md"` (numbers from the log) or `"both"`. |
| `objective` | What the figure proves. For a plot, name the chart type in it, e.g. "Visual summary (Grouped Bar Chart) showing ...". |
| `aspect_ratio` | Exactly one of: `1:1`, `1:4`, `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`. |

Usual ratios: square grid or radar chart `1:1`; single-column figure in a two-column layout `4:3` or `5:4`; wide figure across both columns `16:9` or `21:9`; tall stacked panels `3:4` or `4:5`; banner or teaser `21:9`.

### Step 4. Introduction and Related Work search plan (Directive 2)

Write search instructions for whoever does the literature review next (the student, or Claude with web search). Do not write the actual paper text here. Keep the two scopes strictly separate so they do not cite the same papers:

**Introduction strategy (big-picture context, about 10–20 papers)**
- `hook_hypothesis`: the broad context that makes the topic matter.
- `problem_gap_hypothesis`: the gap this work fills. Scope it strictly to the datasets and evaluations actually in the experiment log. Do not over-claim that results generalise further.
- `search_directions`: 3–5 specific queries to find (1) papers showing the real-world impact or urgency of the gap, (2) good survey or review papers on the topic, (3) 3–5 foundational papers that started the sub-field.

**Related Work strategy (close technical comparisons, about 30–50 papers)**
- `overview`: one sentence on how the clusters together justify the method.
- 2–4 **methodology clusters** (families of methods that directly compete with or came before this approach). For each:
  1. `subsection_title` and `methodology_cluster`: the technical category.
  2. `sota_investigation_mission`: what recent papers to find for context (SOTA means state of the art, the best current methods). **Timeline rule:** never ask for papers after the cutoff date. Do not ask for new competitors to beat unless they are already in the experiment log.
  3. `limitation_hypothesis`: the suspected weak point of these methods, based on the idea.
  4. `limitation_search_queries`: narrow, specific queries for papers documenting that exact weakness.
  5. `bridge_to_our_method`: how this work fixes that weakness.

### Step 5. Section writing plan (Directive 3)

Plan every remaining section (Abstract, Method, Experiments, Conclusion, Appendix if allowed), using the template's headings as the skeleton and the page limit to size them.

- **No orphan subsections.** If you create X.1 you must create X.2. If a section does not need dividing, use a single unnumbered block for its content (as in the Abstract example).
- **Be specific.** Each `content_bullets` entry must point at concrete source material. Not "Describe the model", but "Formalise the Temporal-Aware Attention mechanism using Eq. 3 from the idea".
- **Grounded maths.** Propose subsections for formal content (loss functions, core algorithms, proofs) only where the idea or log supports them. Never ask the writer to include variables or maths that are not in the inputs.
- **Exhaustive citation hints.** Every dataset, optimiser, metric, baseline, foundational method, model and framework mentioned in the idea or log needs its own `citation_hints` entry, however obvious (e.g. AdamW, ResNet, ImageNet, CLIP, Transformer, GPT, PyTorch). Each hint points to one unambiguous original paper.
- **Citation hint format.** If you are certain of the author and exact title: `"Author (Exact Paper Title)"`, e.g. `"Vaswani et al. (Attention Is All You Need)"`. Otherwise: `"research paper or technical report introducing '[Exact Name]'"`. **Never guess authors or titles**: a wrong author leads to a wrong citation later. These hints are search leads, not verified references; tell the student they still need checking.

### Step 6. Validate before handing over

Check the JSON against this list (this is what the original validator enforced). Fix every **error** and re-check. Report **warnings** to the student.

Errors:
- [ ] It is one valid JSON object (double quotes, no trailing commas, no comments).
- [ ] It has the three keys `plotting_plan`, `intro_related_work_plan`, `section_plan`.
- [ ] `plotting_plan` has at least one figure, and every figure has all six fields, non-empty.
- [ ] Every `figure_id` uses only `a-z`, `0-9` and `_`, and does not contain "figure" after removing a leading `fig_`.
- [ ] Every `plot_type`, `data_source` and `aspect_ratio` is one of the allowed values exactly.
- [ ] `introduction_strategy` has `hook_hypothesis`, `problem_gap_hypothesis` and 3–8 `search_directions`.
- [ ] `related_work_strategy` has `overview` and 2–4 subsections, each with all six fields and at least one limitation search query.
- [ ] `section_plan` has at least one section; each has `section_title` and a `subsections` array; each subsection has a title, at least one content bullet, and a `citation_hints` array (it may be empty).

Warnings:
- [ ] A `"plot"` whose objective does not name a chart type (radar, bar, line, scatter, box, violin, heatmap, histogram, stacked, grouped, density, training curve, and so on).
- [ ] A section with exactly one subsection (orphan), except a single unnumbered content block such as the Abstract.
- [ ] A dataset, metric, model, optimiser or baseline in the inputs with no citation hint.
- [ ] A search instruction that reaches past the cutoff date.

Then give the counts: figures, related-work clusters, sections, citation hints.

If a code or analysis tool is available, you may also parse the JSON with it to confirm it is valid; otherwise check it by reading carefully.

### Step 7. Write the research brief

Add a short prose summary (below) so the student and later steps know the paper's core claim and weak points.

## Output

1. One sentence each: the cutoff date used, and any input that was missing or assumed.
2. The outline as a single fenced `json` block in exactly this shape (full schema and a worked example in [references/outline-schema.md](references/outline-schema.md)):

```json
{
  "plotting_plan": [
    {"figure_id": "...", "title": "...", "plot_type": "plot", "data_source": "experimental_log.md", "objective": "...", "aspect_ratio": "4:3"}
  ],
  "intro_related_work_plan": {
    "introduction_strategy": {"hook_hypothesis": "...", "problem_gap_hypothesis": "...", "search_directions": ["...", "...", "..."]},
    "related_work_strategy": {"overview": "...", "subsections": [
      {"subsection_title": "2.1 ...", "methodology_cluster": "...", "sota_investigation_mission": "...", "limitation_hypothesis": "...", "limitation_search_queries": ["..."], "bridge_to_our_method": "..."}
    ]}
  },
  "section_plan": [
    {"section_title": "3. Method", "subsections": [
      {"subsection_title": "3.1 ...", "content_bullets": ["..."], "citation_hints": ["..."]}
    ]}
  ]
}
```

3. The validation result: "OK: N figures, N related-work clusters, N sections, N citation hints", plus any warnings.
4. The research brief:

```markdown
## §1 · Core Claim and Narrative

**Core claim:** one-sentence contribution
**Narrative tension:** the gap this paper resolves
**Key novelty framing:** how the contribution is positioned against prior work
**Outline decisions:**
- Plotting plan: N figures
- Related Work clusters: names
- Section structure: section titles
**Potential weaknesses flagged at outline stage:**
- any claim in the idea that the results may not support
```

If the app can create files, offer `outline.json` as a download; the chat version is always enough.

## Limits of the phone version

The original read four files from a workspace folder, ran a Python JSON Schema validator, and wrote `outline.json` and `research_brief.md` to disk for the next pipeline agents. Here the student pastes or attaches the inputs, Claude applies the validator's checks as a checklist, and the outline and brief are given in the chat. The original's separate anti-leakage system prompt was not included in the source and is not reproduced.
