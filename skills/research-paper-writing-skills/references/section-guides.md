# Section guides

Load only the section you are working on. Sentence patterns and examples for each template are in examples.md.

## Abstract

Three habits: think through the logic first, follow one template, revise many times.

**Pre-writing questions**
1. What technical problem do we solve, and why is there no well-established solution? (important)
2. What is our technical contribution?
3. Why does the method work, in essence?
4. What technical advantage and new insight do we provide? (important)

**Version 1: Challenge → Contribution**
1. Task. 2. Technical challenge for previous methods. 3. One or two sentences presenting the contribution that solves it. 4. Benefits of the contribution. 5. Experiment summary.
- Discuss previous work only around the challenge you actually solve.
- Name the contribution (its technical term) without explaining every step; the term must be easy to understand so the reader doesn't feel a jump.

**Version 2: Challenge → Insight → Contribution** (the original author's preferred version)
1. Task. 2. Technical challenge. 3. One sentence for the insight that solves it. 4. One or two sentences for the contribution that implements the insight. 5. Benefits. 6. Experiment summary.

**Version 3: Multiple contributions**
1. Task. 2. (If needed) one contrast sentence about prior methods. 3–5. Each contribution in one sentence together with its technical advantage. 6. Experiment summary.
- Saying "contribution + advantage" in one sentence is the key skill here.

**Checklist**
1. Can a reader find task, challenge, insight/contribution and results in one pass?
2. Are all major claims supported by experiments?
3. Are technical names self-contained and readable?
4. Does any sentence mix too many messages?

## Introduction

Think **backward**, then write **forward**.

**Logic map**

```mermaid
graph LR
  L1[Task] --> L2[Metrics the task needs to improve]
  L2 --> L3[State-of-the-art methods fall short]
  L3 --> L4[Root technical reason]
  L4 --> L5[Our solution and pipeline]
  L5 --> L6[Why it works]
  L6 --> L7[Additional contributions]
```

Parts: (1) task, applications and target metrics; (2) how state-of-the-art methods fail and the root issue; (3) proposed solution and why it works; (4) additional contributions and impact; (5) experiments.

**Backward questions (answer first)**
1. What technical problem do we solve, and why is there no well-established solution? (important)
2. What are our contributions (a new valuable task, metric, technical problem or technique)?
3. What are their benefits, why do they solve the challenge, and what new insight do they bring? (important)
4. How can prior methods lead the reader to our challenge and insight?

**Forward story (write in this order)**
1. Introduce the task. 2. Use prior methods to lead to the challenge we solve. 3. Present the contributions that solve it. 4. Explain their technical advantages and state the new insight explicitly.

Skeleton: task and application → technical challenge for previous methods (limitation + technical reason) → our pipeline → experiments → contributions list.

### Part A: opening (task and application)

- **Version 1** (niche task): define the task (what output from what input), optionally its scope, then 2–3 applications.
- **Version 2** (familiar task): open directly with the applications; optionally add the target requirement (accuracy, efficiency, robustness).
- **Version 3** (newer setting; recommended): applications of the general task, then narrow to this paper's specific setting with exact input, output and boundaries.
- **Version 4** (familiar task, less common): applications, then immediately how representative previous methods work and where they fail and why, all in the first paragraph. Typical flow: Part 1 (task + application + challenge via methods 1) → Part 2 (methods 2 try but still fail) → Part 3 (our method). The more common flow: task + application → methods 1 + limitation → methods 2 + limitation (target challenge appears) → our method.

### Part B: technical challenge for previous methods (very important)

Purpose: focus on the exact challenge you solve, build curiosity, make the method's motivation clear. A technical challenge includes both the limitation and its technical reason.

**Warning:** do not first present a naive solution and then describe your improvement over it. It makes the work look like a low-value incremental patch and kills the reader's curiosity, even if the work really is incremental.

- **Challenge Version 1** (existing task): general challenge of the task → traditional methods and their limitation → recent methods (1) with limitation and reason → recent methods (2) with limitation and reason. The final limitation must be exactly the challenge you solve.
- **Challenge Version 2** (existing task, insight rooted in classical work): mainstream methods and their limitation → a classical line that already holds an insight like yours → why that line is still insufficient → modern methods and the unresolved reason → bridge to your method.
- **Challenge Version 3** (novel task, no direct prior methods): state the goal and that it is hard for N reasons; give each reason ("First…", "Second…", "Finally…") with the observable limitation and its technical reason; transition to your pipeline.

### Part C: our pipeline

Questions first. Existing task: which challenge does it solve; what is the contribution; why does it work; what benefits over previous methods? Novel task: the first three.

- **Pipeline Version 1** (one contribution, several advantages, teaser figure): propose the framework → point to the teaser figure → key novelty in one sentence → implementation ("Specifically, …") → advantages ("In contrast to previous methods…", "Another advantage…").
- **Pipeline Version 2** (two contributions): framework and key novelty → teaser figure → contribution 1 and its advantage → a remaining challenge ("However, …") → contribution 2 as the response.
- **Pipeline Version 3** (new module on an existing pipeline): start from the prior pipeline → the new module as key innovation → an observation that motivates it → how it works → why it beats generic alternatives.
- **Pipeline Version 4** (observation-driven): key innovation first → an intuitive observation as motivation → implementation → technical advantage and gain.
- **Not recommended:** hiding a simple method's concrete design and describing only abstract insights with many new terms to make it look novel. Reviewers may read this as shallow. Explain how the core contribution is implemented.

**Checklist**
1. Does each paragraph's first sentence state its message?
2. One message per paragraph?
3. Are the technical challenge, its reason and the solving mechanism all explicit?
4. Are Introduction claims aligned with experimental evidence?
5. Is terminology stable?

## Related Work

Goal: position the work against the most relevant research and make the novelty easy to verify.

1. List directly competing and recent baseline papers first.
2. Group by technical topic, not by year.
3. For each topic: the common approach, then its key limitation relevant to your challenge.
4. End each topic by stating your distinction.

Use 2–4 focused topics, e.g. mainstream methods for the task; methods closest to your idea; auxiliary techniques you build on.

Paragraph template: topic sentence defining the scope → compact summary of representative methods → limitation tied to your challenge → transition to your method.

Do compare mechanisms, assumptions and failure modes, and name the exact gap. Don't make it a citation dump or hide the strongest baselines. Never invent references; if a needed citation is unknown, mark it for the student to find.

Checklist: strongest and recent competitors covered? Each topic connected to the problem? Difference explained in technical, not marketing, terms? Citations complete for core claims?

## Method

Sequence: answer the design questions → sketch the pipeline figure → write step by step.

**Pre-writing questions:** (1) What modules are in the method? (2) For each module: how does it run, why is it needed, why does it work? Put the answers in a table or mind map.

**Writing steps**
1. Sketch the pipeline figure.
2. Map subsections from the sketch (one per module).
3. For each subsection plan three parts: motivation, design, technical advantage.
4. Write the module design first, as a concrete backbone.
5. Then add motivation and technical advantages.

**Three elements of a module**
1. **Design:** the representation, network or data structure, and the forward process: given input → step 1 → step 2 → step 3 → output.
2. **Motivation:** problem-driven: because problem X exists, we design module Y. Typical openings: "A remaining problem is…", "However, …", "Previous methods have difficulty in…". State the specific failure before introducing the module.
3. **Technical advantage:** why it beats alternatives, tied to measurable behaviour where possible.

```mermaid
flowchart TB
    M1["Motivation (challenge)"] --> M2["Design (representation / network)"]
    M2 --> M3["Forward process (input → steps → output)"]
    M3 --> M4["Technical advantage and verifiable gains"]
```

**Overview subsection:** 1–2 sentences on the setting; 1–2 on the core contribution; point to the overview figure if the pipeline is new; a map of what each subsection covers.

**Implementation details** (hyperparameters, layer counts, feature sizes, coordinate transforms, normalisation) go at the end of Method or in a separate section.

**Clarity check at three levels**
1. Logic: after finishing, summarise the Method's logic again; is it smooth?
2. Paragraph: does the first sentence say what the paragraph is about; one message each?
3. Sentence: is it clear why each sentence is needed; does each follow from the last; are key terms used consistently?

Common issues to troubleshoot after drafting: unclear motivation, broken flow, missing implementation details, inconsistent terms.

## Experiments

Goal: convince reviewers with complete evidence on effectiveness, cause and practical value.

**Three core questions**
1. **Is the method better than strong baselines?** Compare with strong, recent and state-of-the-art methods on standard metrics and the main benchmarks, under a fair protocol (same data split, preprocessing and evaluation).
2. **Which modules or design choices cause the gain?** Ablations (remove, replace or disable each key module; report the change from the full model), including interaction ablations when modules are coupled.
3. **How far does it generalise?** Harder or out-of-distribution settings and stress tests (more complex scenes, rarer cases, noisier inputs, stricter constraints). Report both gains and failure modes.

**Planning:** list each claimed contribution → one validation experiment per contribution. From the pipeline figure, list key modules and parameters → one ablation per module or parameter. Section order: setup → validation experiments → ablations.

```mermaid
flowchart TB
    A["Key claims"] --> C1["Contribution 1"] --> D1["Validation experiment 1"]
    A --> C2["Contribution 2"] --> D2["Validation experiment 2"]
    E["Pipeline figure"] --> G1["Module 1"] --> H1["Ablation 1"]
    E --> G2["Key parameter 1"] --> H2["Ablation 2"]
```

**Recommended ablation package:** one core ablation table covering all major contributions; focused mini-ablations for module-level choices; matching qualitative visuals for each important ablation.

**Table and figure rules**
- Captions above tables; figure and table captions matter equally.
- No vertical lines; no double rules or stacks of `\hline`. Use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) and as few horizontal rules as possible (separate groups, not every row).
- Highlight key numbers (best, second best, or target rows) with restrained colour; never colour too many cells.
- Show metric direction in headers (`PSNR ↑`, `LPIPS ↓`) and units when needed.
- Text columns left-aligned; numbers consistently aligned with the same decimal places per metric.
- Group datasets or settings with `\multicolumn` and `\cmidrule`, not vertical separators.
- One table, one message. Make row meanings explicit (row names or attribute columns for ablations).
- Captions describe setting, protocol and notation; if there is little to explain, one sentence summarising the main result.
- In two-column papers, place single-column figures and tables in the right column when possible so the reader enters the page at the top-left text.
- LaTeX preamble: `\usepackage{booktabs}`, `\usepackage{colortbl,xcolor}`, optionally `\usepackage{siunitx}`; put `\caption{}` before `\label{}`.

**Rigour checklist:** baselines recent and relevant? Metrics standard and sufficient? An ablation for every key design claim? Abstract and Introduction claims supported by reported numbers? Limits of the evaluation stated?

## Conclusion

Structure: (1) restate the solved problem and core technical idea; (2) summarise the strongest evidence; (3) state practical impact or new insight; (4) a limitation paragraph; (5) a concrete future direction.

Prefer limitations tied to the task's goal or setting: data regime (e.g. only short sequences), assumptions (e.g. controlled viewpoints only), deployment scope (e.g. a specific sensor). Avoid framing the conclusion around fixable implementation flaws unless they define the method's scope.

Distinguish a **technical defect** (underperforms strong baselines on key metrics, or an unacceptable trade-off) from a **scope limitation** (bounded by the current setting but still competitive with the state of the art).

Template:
1. This paper addresses [problem] by proposing [method].
2. The key idea is [core insight], which enables [main benefit].
3. Experiments show [main gains] across [datasets/settings].
4. A current limitation is [scope boundary], and extending to [future setting] is an important next step.
