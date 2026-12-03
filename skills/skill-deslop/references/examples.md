# Before/After Examples

In several "after" versions the writer added a concrete fact (a number, a dataset, a named study). When fixing a student's text, those facts must come from the student. If they are missing, use a placeholder like `[your result]` and ask; never invent one.

## 1. Throat-clearing + binary contrast (scientific)

Before: "Here's the thing: forecasting infectious disease is hard. Not because the models are complex. Because the data is complex. Let that sink in."

After: "Forecasting infectious disease is hard. The models are tractable. The data, collected under shifting surveillance definitions and reporting lags, is not."

Changes: removed the opener, the binary contrast and the emphasis crutch; named the specific problem with the data.

## 2. Grandiose stakes + "landscape" (scientific)

Before: "In today's rapidly evolving genomic landscape, single-cell RNA sequencing has fundamentally reshaped how we think about cellular heterogeneity. This paradigm shift has far-reaching implications for our understanding of disease."

After: "Single-cell RNA sequencing reveals cell-type-specific expression patterns that bulk methods average out. In tumor samples, this distinction matters: rare resistant subpopulations visible in single-cell data disappear in bulk profiles."

Changes: cut "landscape", "paradigm shift", "fundamentally" and the vague stakes claim; replaced them with a concrete reason the method matters.

## 3. Passive voice + false agency (discussion section)

Before: "It was observed that model performance degraded at longer forecast horizons. The uncertainty naturally increased as the prediction window expanded. These results emerged from our analysis of 54 state-level forecasts."

After: "We observed that model performance degraded at longer forecast horizons. Each additional week of lead time added [how much] to the error. We saw this pattern across all 54 state-level forecasts."

Changes: named the actor ("we"); replaced "uncertainty naturally increased" and "results emerged" with a specific claim. The size of the effect must come from the writer's own results.

## 4. Self-posed rhetorical questions (blog post)

Before: "What if I told you that most bioinformatics pipelines break in production? The result? Wasted compute and silent errors. The worst part? Nobody checks the intermediate outputs. Here's why that matters:"

After: "Most bioinformatics pipelines break in production, and the failures are quiet. The file passes quality control. The alignment runs. But the reference genome version changed between runs, and the results shift without warning."

Changes: removed the setup and three self-answered questions; replaced them with a failure the reader can picture.

## 5. "Serves as" + "-ing" tails (abstract)

Before: "The FluSight initiative serves as a foundational framework for influenza forecasting in the United States, contributing to public health preparedness and underscoring the importance of collaborative forecasting efforts."

After: "The FluSight initiative coordinates influenza forecasting across dozens of modeling groups in the United States. Since 2013, it has standardized targets, submission formats, and evaluation metrics."

Changes: said what the initiative does instead of "serves as a framework"; replaced two empty "-ing" phrases with a fact.

## 6. Narrator distance + vague declaratives (blog post)

Before: "Nobody designed the current state of genomic data sharing. The reasons are structural. This is genuinely hard, and the implications are significant."

After: "You inherit a genomic data sharing system that grew piece by piece: one database for controlled access, another for expression data, another for raw reads. Each solves one problem. None talks to the others without custom glue code."

Changes: "you" instead of the distant narrator; named the structural problem instead of announcing it.

## 7. Listicle in a trench coat (limitations paragraph)

Before: "The first limitation of our study is the relatively short evaluation window. The second limitation is the lack of a standardized baseline across all forecasters. The third limitation is the potential for overfitting to the specific characteristics of the 2021-22 and 2022-23 seasons."

After: "Our evaluation covers only two seasons, and both followed unusual post-COVID influenza dynamics that may not generalize. We also lacked a standardized baseline: each forecaster chose their own training data, which makes direct comparison difficult."

Changes: wove the numbered points into prose, combined related points and said why each limit matters.

## 8. One-point dilution (blog post)

Before: "Reproducibility matters. In fact, reproducibility is the most underrated quality in computational biology. When you make your analysis reproducible, you reduce errors. Fewer errors mean more trust. More trust means faster adoption. The lesson? Make it reproducible. Irreproducible analyses are the enemy of science."

After: "Reproducible analyses catch errors earlier. [One specific case you know of, with its source], where papers without shared code could not be re-run."

Changes: seven sentences on one point became two, built around one sourced example. The example must be real and supplied or checked by the writer.

## 9. Anaphora (grant or project proposal)

Before: "We will develop novel computational methods. We will apply these methods to large-scale genomic datasets. We will validate our findings using independent cohorts. We will disseminate our tools through open-source repositories."

After: "We will develop and validate [named method] on [named dataset], test it on an independent cohort, and release it as open-source code with documentation."

Changes: one sentence naming methods, data and deliverables instead of four identical openings.

## 10. Dramatic fragmentation

Before: "Speed. Quality. Cost. You can only pick two. That's it. That's the tradeoff."

After: "Speed, quality, cost: pick two."

## 11. False vulnerability + meta-commentary (blog post)

Before: "And yes, since we're being honest: I've run plenty of analyses where the p-value was borderline and I squinted at it until it cooperated. I want to explore why that impulse is so common. In this post, I'll walk you through what I've learned."

After: "I've nudged a borderline p-value along by trying one more variable. You probably have too. The question is what makes that feel acceptable in the moment, and the answer is usually that the rest of the analysis already 'looks right.'"

Changes: a specific admission instead of a performed one; cut the announcement of what the post will do.

## 12. "It's worth noting" + invented label (scientific)

Before: "It's worth noting that this creates what might be called the 'calibration paradox': models that are well-calibrated at the national level may be poorly calibrated at the state level, reflecting broader trends in the tension between aggregation and granularity."

After: "National-level calibration does not guarantee state-level calibration. A model can produce well-calibrated 90% intervals for the country overall while consistently missing in states with smaller populations and noisier data."

Changes: cut the filler, the invented label and the "-ing" tail; stated the mechanism.

## 13. "Imagine a world" + patronizing analogy

Before: "Imagine a world where every meeting had a clear agenda. Think of it like a recipe: you wouldn't start cooking without knowing the ingredients. That's the promise of async-first communication. Let's unpack why this matters."

After: "Meetings without agendas waste time. Writing the agenda forces the organizer to decide whether the meeting is needed at all."

Changes: removed the "imagine" opener, the cooking analogy and "let's unpack"; kept the mechanism that makes agendas work.
