# Reconstruction and audit

Reconstruct the paper in linked views before criticizing it. During the first pass record uncertainties without turning them into findings.

## 1. Paper map

List every section, subsection, appendix component, table, figure, numbered equation, proposition, substantive footnote cluster, reference list and data/code statement, in paper order, with a readable location (section, page, exhibit). For each record whether it was read, readable, or bounded (unreadable, missing). Keep apart: manuscript text, your transcription of an image, your own observation, a checked absence, a computation, an external source. Only manuscript text may be shown as a quotation later.

## 2. Claim inventory (two passes)

Group every occurrence of the same economic assertion (abstract, introduction, model or design, results, mechanism, policy, exhibits, appendix, conclusion) into a claim family.

1. **Intent pass:** restate the author's intended claim, scope, qualifiers and intended evidence faithfully. Support stays "inconclusive from text" until verified. Do not narrow the claim yet.
2. **Support pass (after the audits):** replace it with the strongest statement the verified evidence supports, then classify every occurrence against it.

| Field | Content |
|---|---|
| Claim ID | CLM-01 ... |
| Supported claim | Strongest faithful statement the verified evidence supports |
| Occurrences | Exact statements and locations |
| Scope | Population, period, margin, equilibrium or counterfactual |
| Claim type | Descriptive, causal, structural, theoretical, mechanism, external validity, policy, novelty |
| Evidence | Equation, proposition, table column, figure panel, estimate, calibration or citation |
| Support state | Supported / partially / in conflict / inconclusive / not assessed |
| Gap | Exact difference between claim and evidence |
| Load-bearing qualifiers | Minimum conditions needed to prevent a broader reading |
| Occurrence relation | Consistent, safe compression, qualifier loss, scope expansion, strength inflation, definition drift, numerical conflict, contradiction, inconclusive |

A shorter abstract or conclusion is fine when it is a safe compression. Flag inflation only in the support pass.

## 3. Derivation check (theory, structural models, estimators, indices, welfare formulas, key equations)

1. Record primitives, timing, information, constraints, solution concept, regularity conditions and definitions.
2. State the target equation or proposition.
3. Derive it from the recorded assumptions (assumption-first, without copying the paper's steps).
4. Compare each step with the paper.
5. Classify: reproduced / reproduced with an unstated assumption / not reproduced / inconclusive from text.
6. Identify the load-bearing assumption and whether the interpretation respects it.

Check sign conventions, domains, boundary conditions, equilibrium selection, approximation order and units before alleging an error.

## 4. Methods map ("for a robot")

1. Data sources or model inputs. 2. Unit of observation, period, population, exclusions. 3. Definitions of variables, treatment, instrument, running variable, shock, moment or parameter. 4. Transformations, merges, interpolation, weighting, missing data. 5. Estimand or target object. 6. The variation, assignment, restriction or calibration that identifies it. 7. Estimator or solution algorithm. 8. Fixed effects, controls, timing, lags, normalization, aggregation. 9. Uncertainty or numerical error treatment. 10. Mapping from specification to each headline table column, figure, proposition or counterfactual.

An unmapped element matters only if it blocks evaluation, interpretation or reproduction of a claim that matters.

## 5. Universal questions

1. What exact economic object is the paper trying to learn?
2. What variation, restriction, equilibrium condition, institution or measurement reveals it?
3. Which assumptions connect the observed or modelled object to the claim?
4. What evidence in the paper is most diagnostic of those assumptions?
5. What alternative explanation or model could produce the same evidence?
6. What result would change the main interpretation?
7. Does a requested remedy actually discriminate between the paper's account and the alternative?
8. Are groups, regimes and comparison samples fixed before the outcome, or can treatment, shocks or selection reclassify units?
9. Can every constructed measure and derived number be rebuilt (numerator, denominator, weights, transform, support, inputs, uncertainty)?
10. Does every stated assumption actually appear in the estimator, proof, model or code?
11. What economic chain links the measured object to the claimed decision, equilibrium, welfare or policy endpoint? Is the intermediate object a cause, mechanism, prerequisite, proxy, consequence or just a correlate?
12. What direct channel, reverse ordering or bypass could reach the endpoint without the proposed intermediate step?
13. Does the focal condition differ from its benchmark only in the named component (including every prompt, task, timing and platform feature before each outcome)?
14. Are results used to explain each other comparable in contrast, population, horizon, support, estimand and order?
15. Is every promised, motivated, preregistered, collected or modelled object accounted for?
16. Can every headline magnitude be read against a comparison-specific baseline, feasible support, uncertainty and a meaningful benchmark?
17. What supports moving from the sample, local estimand or model domain to the broader target?
18. Is each load-bearing diagnostic direct evidence, a falsification check, sensitivity, targeted fit, independent validation, a numerical check or an external benchmark, and which failure modes does it share with the headline result?
19. For every requested analysis, which favourable, adverse or inconclusive outcome would change the claim? If none, do not request it.
20. Do facts in the paper activate a governance burden (human participants, registration, sensitive or restricted data, reuse rights, funding, conflicts)?

## 6. Claim-to-burden map

One row per load-bearing claim: claim, object learned, evidentiary bridge, activated burdens, trigger (location), discriminating evidence, boundary. Activation follows the object, including required omissions: an estimate activates an uncertainty burden even if no standard errors are reported; a numerical counterfactual activates computation and sensitivity burdens even if called an illustration. A familiar method name does not activate every conventional diagnostic.

Parent burden categories: logical validity; technical validity; methodological validity; measurement validity; identification validity; uncertainty and inference; formal validity; computational validity; validation and fit; counterfactual validity; scope and transport; source support; reproducibility; research integrity and governance; communication integrity; exhibit integrity. Always keep three views explicit: **logical** (does each conclusion follow, consistently?), **technical** (are formal, numerical and implementation steps correct?), **methodological** (can this way of learning answer the question at the claimed scope?).

For each active burden: state the trigger; reconstruct the benchmark under which the claim would hold; identify the strongest alternative; inspect the paper's most diagnostic existing evidence before requesting more; classify; if adverse, request the minimum repair, saying how each plausible result would change the claim.

## 7. Argument and evidence audit

- **Economic chain:** question → starting object → actors, incentives, constraints → intermediate objects → endpoint. Record each object's role, the warrant for each link, the benchmark, the strongest bypass channel, evidence distinguishing the chain from it, and the strongest contribution that survives if the weakest link is removed. A correct estimate can still leave the contribution unsupported if the measured object is only a proxy. First repair: a clear verbal warrant and faithful claim boundary; recommend a formal model only when it resolves a live ambiguity.
- **Complete comparison:** list every difference between focal and benchmark conditions (content, magnitude, salience, timing, information, task burden, sample support, measurement; for experiments, every screen, prompt and question before each outcome). Classify as component effect, bundled-package effect or compound comparison. Elements after an outcome cannot contaminate it.
- **Related results:** for each result used to explain or validate another, reconcile comparison, population, outcome, horizon, estimand and ordering. Different signs or significance are not automatically inconsistent.
- **Promised objects:** mark each as accounted for, partially, unexplained omission, or bounded. Flag decorative evidence presented as mechanism evidence.
- **Evidentiary force:** failing to reject a placebo or pre-trend test is not proof; matching a targeted moment is fit, not validation; convergence is not optimality or uniqueness; prediction is not causation; checks sharing a failure mode are not independent triangulation.
- **Magnitudes:** baseline, unit, transformation, horizon, support limits, cell support, uncertainty, economic benchmark, extensive vs intensive margin. A pooled mean is not a control mean.
- **Transport:** source population, target, overlap, assumptions, strongest supported scope. Do not mandate reweighting without a declared target, overlap and credible effect modifiers.

## 8. Analytical ledgers

1. **Partitions and regimes:** assignment rule, whether predetermined or outcome-determined, whether units can move between groups, support and overlap.
2. **Measure algebra:** numerator, denominator, population at risk, unit, sign, base period, weights, chaining, zeros and missing values, floors and ceilings, extensive vs intensive margin. Changing weights can move an aggregate level even when component growth is unchanged.
3. **Assumption-to-implementation crosswalk:** map each assumption, restriction, prior or normalization to the equation, proof step, estimator or code that implements it. Flag stated assumptions that are not implemented and constrained objects described as estimated.
4. **Derived numbers:** trace every number not copied from a displayed result (back-of-envelope figures, elasticities, percentage-point conversions, welfare numbers, decompositions) to its source cells and formula.
5. **Comparison harmonization:** before attributing a difference to one method or group, check outcome, estimand, support, sample window, weights, transformations, information set, tuning and priors. If more than the focal component changes, label it compound.
6. **Timing and tests:** timeline from raw event to reporting; for every test, the null, unit, degrees of freedom, covariance and multiplicity family; check that "joint", "causal", "necessary", "sufficient" match the calculation.
7. **Availability and exclusivity:** verify load-bearing "unavailable", "only", "first", "cannot", "no data", "no method".

Recomputation checks (use a code tool if available, otherwise show working):

| Check | Formula |
|---|---|
| t from coefficient | t = β / SE |
| F from t (one restriction) | F = t² |
| Share from count | count / total (×100 for percent) |
| Residual degrees of freedom | n − number of parameters |
| Sum or total | sum of listed values |
| Sample-size drift | observed n − expected n |
| GRIM (mean of integer data) | distance of mean × n from the nearest integer must be within 0.5 × 10^(−decimals) × n |

A mismatch is only a candidate until rounding, weights, missing data and the exact sample are reconciled.

## 9. Reader-centred claim audit

- **Reader map:** for title, abstract, introduction, each section and conclusion: the takeaway, the object, population, benchmark, horizon and uncertainty needed to read it, any term unclear at first use, the supporting evidence.
- **Cross-section ledger:** later summaries may be shorter but may not strengthen the claim, change the object, broaden the population, hide a reversal or drop a load-bearing qualifier.
- **Terminology map:** every load-bearing term, acronym, symbol, index, parameter, group label, transformation: defined at first use? unit, denominator, baseline, domain stated? same label across text, equations, tables, notes? overloaded? Do not demand definitions of standard notation.
- **Claim-strength ladder:** (1) description: "documents", "is associated with"; (2) design-supported effect: "estimates the effect of" only if identified for that population and margin; (3) mechanism: "is consistent with" unless alternatives are distinguished; (4) welfare or incidence: needs utility, prices, transfers, equilibrium responses; (5) policy prescription: needs the policy margin, target population and trade-offs; (6) robustness or generality: state exactly which conclusion survives which alternative. Flag overclaim only above the supported level, and give the wording that is supported.
- **Convincingness:** claim → evidence → warrant → assumptions → bounded takeaway. Say which links convince, which are provisional, and the smallest changes that would persuade.
- **Data-limitation gate:** classify each data candidate as avoidable handling (request a feasible fix), inherent but claim exceeds (narrow the claim), inherent and properly bounded (not a criticism), unclear (ask a disclosure question), or not data-related.
- **Tone:** describe the text before judging it; "the paper does not establish" rather than claims about effort or intent; acknowledge stated caveats; calibrated modals ("may" for a live possibility); no ridicule, motive attribution or labels like "obvious", "fatal", "careless" unless formally established. Titles name the observable mismatch ("The abstract describes the normalization as the treatment", not "The abstract is misleading").

## 10. Internal reconciliation

Reconcile definitions and notation; units, denominators, baselines, percent vs percentage points; signs and timing across equations, text, tables and figures; sample sizes across exhibits; estimand vs interpretation; partial vs general equilibrium; average, local, marginal and heterogeneous effects; calibrated vs estimated objects; statistical vs economic significance; headline vs caveat vs conclusion strength. Record apparent conflicts as questions first; promote them only after checking definitions, notes and appendices.

## 11. Negative and directional claims

Before writing "the paper does not ...": search synonyms and notation variants; check methods and results sections, footnotes, table and figure notes, the relevant appendix, and supplied code; record that scope. If the search was incomplete, turn it into a disclosure question or drop it. For any directional distinction (treatment/control, pre/post, high/low, extensive/intensive, men/women), check both sides, the denominators and base periods.

## Finding threshold

Create a candidate only if: the issue is demonstrated (or the missing information is needed to judge a material claim); the paper-specific consequence is clear; evidence and location are recorded; a plausible author reply was considered; the fix is feasible or the limit is explicitly unfixable; and fixing it would improve validity, interpretation, credibility or readiness. Prefer the smallest repair: exact wording, disclosure, existing-data diagnostic, targeted sensitivity, then new data or redesign.
