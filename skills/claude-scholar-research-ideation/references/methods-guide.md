# Methods guide: 5W1H, search, gaps, questions, methods, planning

## 1. 5W1H brainstorming

| Question | Core question | Think about |
|---|---|---|
| **What** | What problem or phenomenon? | The exact object of study, the core problem, scope and boundaries, expected outcome |
| **Why** | Why does it matter? | Academic value, practical value, limits of current work, why now. Judge by importance, real-world impact, timeliness, feasibility |
| **Who** | Who cares and who benefits? | Researchers, practitioners, end users, affected groups, collaborators (teacher, mentor, experts) |
| **When** | Time scope and context? | How long the study takes, when data and tools are available, when results are due. Short (weeks–3 months): exploration and proof of concept; medium: full study and write-up; long: extended or multi-part study |
| **Where** | Where does it apply? | Specific settings, fields, geographic or cultural context, where the work is done |
| **How** | First idea of method? | Approach (theory, experiment, survey, system, data analysis), data and resources needed, how to test the hypothesis, expected difficulties |

Example: *What*: how light duration affects bean seedling growth. *Why*: plants respond to day length; useful for indoor growing. *Who*: students, home growers. *When*: 4 weeks of growth. *Where*: a classroom windowsill and a box with an LED lamp. *How*: controlled experiment with 3 light durations, measuring height every 2 days.

Best practice: go through all six quickly, then iterate. Early on focus on What, Why, Who; later on How, When, Where. Discuss the 5W1H with a teacher or mentor. Keep the 5W1H notes as the base of the proposal.

## 2. Literature search

**Keywords**
1. Pick the core concepts (e.g. "Transformer" and "interpretability").
2. List synonyms for each (Transformer: attention mechanism, self-attention, BERT, GPT; interpretability: explainability, transparency).
3. Combine with Boolean operators (AND, OR, quotes for exact phrases):
   ```text
   (Transformer OR "attention mechanism" OR BERT) AND (interpretability OR explainability)
   ```
4. Add field terms: method words, application areas, evaluation measures.

**Where to search**

| Database | Strength | Use for |
|---|---|---|
| Google Scholar | Widest coverage | General search; time filter; quotes for exact phrases |
| Semantic Scholar | AI-assisted, citation analysis | "Highly influential citations", related papers |
| arXiv | Preprints, newest | Latest work in physics, maths, computing |
| Field databases | Depth | e.g. PubMed (medicine), ERIC (education), ACL Anthology (language technology), IEEE Xplore (engineering) |

Default time window: the last 3 years, plus classic older papers.

**Techniques**: iterate (search → read top results → add new terms → repeat); backward citation tracking (what a key paper cites); forward tracking (who cited it since); follow key authors.

**Screening**
- From title and abstract: include if directly relevant and from a reputable venue, with reasonable citations for its age; exclude if off-topic, low quality, or outdated (unless a classic).
- From full text: method novelty, experiment quality, clarity, reproducibility (code and data available); relevance: direct, indirect, or background.

**Organising** a reading list in five groups: Core papers · Methods · Applications · Baselines · To-Read. Record DOI (a permanent ID beginning `10.`) or arXiv ID for each; arXiv DOIs have the form `10.48550/arXiv.<id>`. A reference manager such as Zotero can import papers from these IDs later.

## 3. Gap analysis

**Five gap types**

| Type | Meaning | How to spot it |
|---|---|---|
| Literature gap | Topic or question little studied | Few papers on a sub-area; "future work" sections; new technologies or settings |
| Methodological gap | Limits of existing methods | Where methods fail, are slow or do not scale; theory–practice mismatch |
| Application gap | Theory not yet tried in practice or a new setting | Methods proven in one field but untested in another; real needs not addressed |
| Interdisciplinary gap | Opportunity where fields meet | Similar problems in different fields; methods that could transfer |
| Temporal gap | New needs from change over time | New technology, new rules, changing data or society |

**Five dimensions to analyse**
1. **Coverage of the topic**: roughly how many quality papers and active groups. Rough guide: well studied (100+ quality papers), moderately (20–100), under-studied (under 20), unstudied (almost none). Only state counts that come from an actual search.
2. **Strengths and weaknesses of existing methods**: shared limitations, failure cases.
3. **Completeness of experiments**: missing settings, narrow metrics, weak baselines, missing ablations.
4. **Datasets and benchmarks**: missing data for a domain, biased datasets, no standard benchmark.
5. **Theory vs practice**: assumptions that do not hold, methods not used in practice.

**Procedure**
1. Collect representative papers and group them by topic, method and application.
2. Build a comparison matrix:

   | Study | Method | Data | Result | Limitation |
   |---|---|---|---|---|

3. Look for patterns: topics nobody covers, limitations everyone shares, missing settings or data.
4. Rate each gap for importance, novelty and feasibility.
5. Check it is real: search the last few months and preprints for new work.

Do not invent gaps to have one. Combine types for ideas: literature + method gap → new method; application + interdisciplinary → new setting.

## 4. Research question formulation

**SMART**
- **Specific**: names the object, the change, the setting and the goal ("How does adding a sparse attention pattern change Transformer accuracy on long documents?" rather than "How can models be better?").
- **Measurable**: a clear measure (a score, a time, a count, a rating).
- **Achievable**: fits the time, equipment, data, skills and help available. Is there similar work to build on? Is the data available? Is the cost affordable?
- **Relevant**: has academic or practical value.
- **Time-bound**: fits a stated time frame.

**Question types**: exploratory (discover patterns in something poorly understood), confirmatory (test a hypothesis), applied (solve a practical problem under constraints).

**Scoring (1–5 each)**

| Score | Importance | Novelty | Feasibility |
|---|---|---|---|
| 5 | Breakthrough, affects a whole field | New question or breakthrough method | Fully feasible, resources ready |
| 4 | Important, many groups care | New question or clearly improved method | Feasible, enough resources |
| 3 | Valuable to some | New angle or new combination | Challenging, needs effort |
| 2 | Marginal | Small increment | Hard, needs a breakthrough |
| 1 | Trivial | Repeats existing work | Almost impossible |

**Decision matrix**

| Importance | Novelty | Feasibility | Advice |
|---|---|---|---|
| High | High | High | Do first |
| High | High | Medium | Worth trying |
| High | Medium | High | Safe choice |
| Medium | High | High | Can consider |
| Low | any | any | Rethink |

Every question must state what would support it and what would weaken or falsify it.

## 5. Method selection

| Method | Best for | Strengths | Weaknesses | Needs |
|---|---|---|---|---|
| Theoretical analysis | Questions needing proof or guarantees | General, deep understanding, few experiments | Needs strong maths; may differ from practice | Maths background |
| Empirical (experimental) study | Testing a hypothesis or comparing methods | Direct, convincing, reproducible | Needs equipment or compute; may overfit one setup | Data, equipment, measures |
| System building | A working tool or product | Solves a real problem | Large effort; smaller academic contribution | Engineering skill, user feedback |
| Data analysis | Exploring a phenomenon, understanding behaviour | Low cost, insightful, visual | Can be shallow or subjective | Statistics, visualisation, domain knowledge |

Match type to method: theory question → analysis; performance question → experiment; practical need → system; understanding a phenomenon → data analysis.

Constraints: little compute → lightweight methods, pre-trained models, small datasets; little time → mature methods and existing tools; little data → transfer learning, data augmentation, few-shot methods, public datasets.

## 6. Research planning

**Phases (example for a 6-month project; scale to the student's deadline)**

| Phase | Share of time | Tasks | Deliverable |
|---|---|---|---|
| 1 Preparation | ~15% | Literature, define the question | Literature summary, proposal |
| 2 Exploration | ~30% | Pilot test, check the method works | Proof of concept, first results |
| 3 Development | ~35% | Full experiments, refine | Complete results |
| 4 Completion | ~20% | Write-up, tidy data and code | Report or paper draft |

**Principles**: 80% of time on core work, 20% on supporting work; keep about 20% buffer in each phase; read literature throughout; start writing the introduction and background early.

**Milestones** with success criteria: proposal complete (core papers read, question defined, method chosen, plan written); proof of concept (pilot done, at least one usable result, main challenges known); full experiments (all runs done, ablations or controls, analysis and figures); submission (draft complete, reviewed by a teacher or mentor).

**Check-ins**: weekly progress review and plan adjustment; monthly milestone and risk review.

**Risks and responses**

| Risk | Examples | Response |
|---|---|---|
| Technical | Method fails, results poor, equipment unavailable | Backup plan, early pilot, ask for help |
| Time | Delays, dependencies late | Buffer time, parallel tasks, priorities |
| Resource | Data problems, equipment, people | Alternative sources, backup datasets, document everything |

Status levels: 🔴 red (act now: core method failed, key resource missing, serious delay), 🟡 yellow (watch: some results weak, resources tight, small delay), 🟢 green (on track).
