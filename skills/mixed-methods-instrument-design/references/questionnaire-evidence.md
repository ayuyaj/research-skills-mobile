# Questionnaire evidence: pretesting, validation, sampling, translation, ethics, outputs

Use with `questionnaire-design.md`. Read the matching section whenever planning tests, validation, samples, translation, consent and privacy, or organising the final survey package.

## 1. Pretesting, cognitive interviews and field trials

Pretesting is not one step. The U.S. Census Bureau's quality standard requires new or substantially changed instruments to be pretested with people from the target population, and notes that several methods complement each other. Expert review finds possible problems but cannot replace testing with respondents.

| Stage | Method | Main question |
|---|---|---|
| Concept forming | focus discussions, exploratory interviews, document review | How do people understand the field and its words? |
| Item drafting | expert review, cognitive interviews | Are items understood and answered as intended? |
| Interface build | usability tests, path tests | Can people see, find and get through everything? |
| Small field run | pilot, behaviour coding, debriefing | Are recruitment, timing, non-response and running feasible? |
| Version comparison | split-panel / randomised experiment | Which version performs better on pre-set criteria? |

### Cognitive interviews
A cognitive interview asks a few target-group members to answer the draft while explaining their thinking. Choose people who match the survey population and cover its key differences. The sample is for finding problems, not estimating proportions; the number of rounds and people depends on item risk, diversity, language and whether revisions converge, not a fixed number.

Set probe goals for each key item:
- **comprehension**: how keywords, object, time window and task are understood;
- **retrieval**: what events or records came to mind, how the boundary was decided;
- **judgement**: how they estimated, classified, handled exceptions or sensitivity;
- **response**: whether their real answer fitted the options and the labels felt natural;
- **usability**: whether they saw instructions, errors and skips, and whether the device was easy.

Combine think-aloud with retrospective or concurrent probes. Never use "Is this question clear?" as the only probe; ask people to repeat in their own words, give an example, explain their choice and the options they did not pick.

### Recording and revision matrix
For each item record: original version, participant characteristics, observation or summary of words, problem stage, severity, frequency (frequency alone does not decide), proposed revision and reason, new version and retest status. Severity levels: cannot answer / construct changed; systematic misunderstanding; option or flow obstacle; minor wording or experience issue. A serious problem in a small key group is not ignored because few people had it. After revising, retest the item, its neighbours, its skips and all language and mode versions.

### Usability and technical tests
Watch completion on real devices: first-screen understanding, scrolling, tapping, typing, error recovery, help, going back, progress, interrupt-and-resume and submission. Passing usability does not mean the item meaning is understood; record both separately.

### Field pilot
Cover real recruitment, contact, consent, questionnaire, platform, incentives, support and data export. Define criteria in advance: recruitment and completion path, time distribution, drop-off points, item non-response, answer distributions, extremes, open-answer quality, skip errors, device or mode differences and complaints. A pilot does not prove representativeness and cannot estimate complex psychometric models stably. If it shows floor or ceiling effects, redundancy or low quality, decide with cognitive evidence and theory, not correlations alone.

### Split-panel
Define "better" before comparing versions (correct understanding, valid answers, non-response, completion time, agreement with an outside source). Random assignment, sample size and analysis must match the expected difference; never pick favourable indicators after seeing results.

### Deliverables
Pretest protocol, recruitment matrix, item-by-item probes, usability tasks, pilot indicators, revision log and open issues. Label each as "planned", "done" or "to retest". Never present a generated plan as completed evidence.

## 2. Measurement evidence and validation

Following the AERA/APA/NCME *Standards*: validity is not a permanent certificate of a questionnaire but an accumulating argument supporting a particular score interpretation and use. High reliability cannot fix a misaligned construct; good model fit cannot fix missing content. Plain fact surveys do not need factor analysis by default; only multi-item latent scales, tests, indices or tools with decision consequences need evidence matched to their model and use.

| Evidence | Core question | Typical sources/methods | Limit |
|---|---|---|---|
| Content | Are items relevant, complete, understandable? | literature, target-group concept interviews, expert judgement, cognitive interviews | expert-ratio indices alone do not prove content validity |
| Response process | Do people understand and answer as intended? | cognitive interviews, process data | cannot be inferred from final distributions |
| Internal structure | Does the data fit the scoring model? | EFA, CFA, IRT/Rasch | depends on item type, model and sample; no universal fit cut-offs |
| Reliability/precision | How much random error in scores for this use? | omega/alpha, test-retest, rater agreement, conditional standard error | must match dimensionality, stability and scoring design |
| Relations to other variables | Do results match pre-stated theory or criteria? | convergent/discriminant, known groups, predictive/concurrent | correlation is not causation or criterion validity |
| Fairness/equivalence | Do scores mean the same across groups or times? | invariance, DIF, bias review | check before comparing means |
| Consequences/decisions | Are misclassification and use consequences acceptable? | accuracy, utility, fairness, benefit/risk | cut-offs need field evidence and external standards |
| Responsiveness | Can it detect the target change? | longitudinal hypotheses, change scores, anchors | only for measuring change |

(EFA/CFA: exploratory/confirmatory factor analysis, which check whether items group into the expected dimensions. DIF: differential item functioning, when an item behaves differently across groups with the same trait level.)

COSMIN mainly concerns health patient-reported outcome measures, and FDA guidance concerns regulatory use; borrow their fit-for-purpose and content principles, but do not impose their field standards on every survey.

### New scale development path
1. Define the construct, use and neighbouring constructs; build a wide enough content domain.
2. Generate candidate items from theory, target-group material and literature, not expert brainstorming alone.
3. Assess content, understanding, culture and ethics; several rounds of cognitive testing.
4. Trial in a sample covering the target variation; keep information on how the sample was obtained and on missing data.
5. Decide dimensions using content, item performance and model checks; never drop items mechanically by one statistic.
6. Confirm the structure in an independent sample or proper cross-validation.
7. Assess reliability, relations, equivalence and decision consequences matching the use.
8. Freeze the version, scoring and instructions; later uses still need evidence.

### EFA/CFA and item analysis
- EFA explores unclear structure; CFA tests a pre-specified model. Exploring repeatedly on the same data and then claiming confirmation overstates the evidence.
- Ordered items need correlation and estimation methods suited to their distribution and level; record software, estimator and missing-data handling.
- Decide the number of factors with theory, parallel analysis, scree plot, interpretability and stability, not "eigenvalue above 1" alone.
- Judge items by loadings, cross-loadings, residuals, information and content coverage together; never delete items only to raise alpha.
- Sample size depends on communalities, how well factors are over-determined, item categories, model complexity, parameters, missingness and needed precision. MacCallum et al. explicitly reject a fixed "people per item" ratio as a general rule.

### Reliability and measurement error
Alpha depends on model assumptions; passing a threshold does not prove reliability. Consider omega according to structure and give intervals. Test-retest suits stable constructs; rater agreement suits human scoring; change studies need measurement error and precision at individual or group level. "Higher alpha is better" is wrong.

### Cross-group and longitudinal comparison
Before comparing latent means or change, assess the relevant level of measurement equivalence or DIF, together with translation, content and response-process evidence. If not equivalent: modify the model, use partial equivalence, interpret by group, or drop the direct comparison, and say so openly.

### Analysis readiness
Before data collection, freeze: main and secondary variables, scoring, reverse items, minimum valid items, missing and refusal handling, composite-score conditions, outliers, weights, clustering/stratification, main models, group comparisons, sensitivity analyses and multiple-testing strategy.

Without real data, deliver only a validation plan and a mock data structure. **Never produce alpha, omega, EFA/CFA, AVE, CR, ROC or "invariance passed" results.**

## 3. Sampling, non-response and data quality

### Inference boundary
A questionnaire cannot create representativeness. Record target population, survey population, sampling frame, sampling unit, respondent, unit of analysis, inclusion probabilities, coverage gaps and collection period. A big sample reduces some random error but cannot fix coverage, selection or measurement bias.

### Probability and non-probability samples
- Probability samples (everyone has a known chance of selection): describe each selection stage, stratification or clustering, replacement rules, design weights and design effect.
- Non-probability samples (such as volunteers or classmates who happen to reply): describe recruitment channels, platforms or panels, screening, quotas, repeat participation and model assumptions. Do not apply a probability "margin of error".
- Quotas, weighting and propensity adjustment reduce only some bias, and only when assumptions and auxiliary variables are adequate.
- When combining sources, record overlap, source variables and weighting or calibration.

### Non-response
Use AAPOR Standard Definitions to separate response, cooperation, refusal and contact rates, and keep each sampled unit's final disposition (outcome). A low response rate does not necessarily mean high non-response bias; a high one does not prove no bias. Compare respondents and non-respondents where possible, contact effort, waves, benchmarks and sensitivity. Separate unit non-response, item non-response, active refusal, don't know, not applicable, technical loss and "not shown because of skips"; never code them all as blank.

### Reducing burden and non-response
Ask only what is needed; control length, repetition, complex calculation and sensitive items. The invitation states, truthfully, the purpose, length, confidentiality, incentive and contact. Number, timing and mode of contacts and incentives need ethics and coverage review, and must not pressure vulnerable or dependent people (for example students asked by their own teacher).

### Online samples and low-quality answers
Pre-design a multi-evidence quality framework: identity/eligibility consistency, duplicate submissions, device/network information, CAPTCHA or human checks, total and per-item time, straight-lining, long identical strings, logical contradictions, open-answer quality, attention checks, rare answer combinations and signs of bots or generated text.

Any single indicator can wrongly exclude real respondents: speed may come from familiarity, short paths or assistive technology; straight-lining may be a genuinely consistent attitude; attention checks may measure language or cognitive load; shared IPs may come from families, schools or institutions; similar open answers may use fixed terms. So pre-define combined rules, human review blind to hypotheses, keep the raw flags, and compare results with and without exclusions. Never adjust rules afterwards to get significance.

### Data processing and transparency
Keep a read-only raw copy, cleaning steps, derived variables, codes, de-duplication, exclusions, imputation, weights, versions and logs. Disclose any human, software or AI coding method, settings and quality checks. The AAPOR Transparency Initiative asks for disclosure of population, sample construction, recruitment, mode/language, achieved sample, precision, weights, quality checks and limitations; prepare these fields at the design stage.

### Quality dashboard
Monitor overall and by key group, mode, device and language: contacts and completes, drop-offs, time, item non-response, refusals, don't knows, routing errors, open-answer quality, outliers, quality flags, complaints and technical faults. Thresholds come from the pilot and design, not fixed cross-project cut-offs.

## 4. Translation and cross-group equivalence

Cross-language surveys aim for **functional equivalence**: the construct, meaning, use and answering task work the same way in the target culture. Literal translation, one back-translation or machine translation alone do not prove it.

Before starting, check: whether an official target-language version and licence exist; the language variety, literacy and specialist terms of the group; whether the construct, behaviour and options have the same boundaries in each culture; whether mode, dates, numbers, education or job categories need localising; whether the aim is single-language use or cross-group comparison (which needs more evidence).

**TRAPD team process** (Cross-Cultural Survey Guidelines): Translation (independent or parallel drafts by translators with language and survey skills) → Review (language, subject and survey-method members together) → Adjudication (a documented decision on disputes) → Pretesting (cognitive interviews and mode tests in the target language) → Documentation (problems, solutions, decisions, versions and retest evidence). Back-translation can help find differences but is not a gold standard. LLM or machine translation can only produce candidates for comparison, must be reviewed by people with language, cultural and method skills, and its use disclosed.

Translatability review before freezing the source: idioms, puns, negatives, vague quantifiers, institution names, examples and long sentences. Adaptation may change examples, institution names, units, date formats and categories, but keeps the construct and task. If a concept does not exist or has different social consequences in the target culture, polishing cannot fix it: redefine, add culture-specific items, or limit comparison. Pretest each key language variety in that language.

Levels: translation quality → content equivalence → response-process equivalence → measurement equivalence/DIF → inferential equivalence. Passing one level does not guarantee the next. Version control: source item ID, language code, translator and reviewer, date, status, changes, disputes and decisions; any source change triggers an impact check on all translations; deliver the translation decision log, not just the final text.

## 5. Ethics, privacy and data protection

### Ethics review comes first
When people are the subjects of a survey, or personal data are used, the responsible institution decides before recruitment and launch whether ethics review, registration or exemption applies. This skill cannot replace an ethics committee. For school students, that usually means the teacher or school, and for participants under 18, parental permission. In mainland China, the *Measures for Ethical Review of Science and Technology Activities (Trial)* (2023) cover science and technology activities that use people as subjects of tests, surveys or observation, or that use personal information data; life-science and medical research has its own separate measures. Never declare "no ethics review needed" or skip the institution's judgement because the risk seems low.

### Consent page
In language the group understands, state as required by law and the institution: who the researchers are and the purpose, why the person was invited, expected time, procedure, risks or discomfort, possible benefits, incentives, that participation is voluntary, that items can be skipped and participation stopped, what happens to data after withdrawal, limits of confidentiality, what information is collected and why, how long it is kept, sharing/platform/cross-border transfer, a contact person and an ethics complaint channel. Whether clicking "agree", continuing or returning a paper form is enough depends on risk, jurisdiction and ethics approval.

### Minimum necessary data and purpose limitation
Collect only what is needed. China's Personal Information Protection Law (PIPL) requires lawful, legitimate, necessary and good-faith processing, openness and transparency, the minimum scope, and telling people the purpose, method, types, retention period and how to exercise their rights; similar principles exist in other data protection laws such as the EU's GDPR. For every item ask: is it needed for an RQ, sampling, quality checks or necessary subgroup analysis? If not, delete it. Name, phone, exact location, school or workplace, role, ID, device identifiers and open-answer details can identify someone in combination; demographics can re-identify people in small groups.

### Sensitive information and vulnerable or dependent groups
Health, biometrics, religion, particular identities, financial accounts, location history and information about minors may be sensitive under the applicable rules and need separate consent. In teacher–student, manager–employee, doctor–patient, employer or welfare relationships, state clearly that refusing has no effect on grades, treatment or services; keep recruiters and data viewers separate from the people with power where possible. Minors, people with cognitive limitations and other groups needing extra protection need age-appropriate information, guardian permission plus the young person's own agreement (assent), withdrawal and risk responses, confirmed by the ethics body.

### Anonymous, confidential, de-identified
- **Anonymous**: the research team cannot reasonably identify respondents. Platform logs, tokens, contact details or small-group combinations can break this.
- **Confidential**: researchers can see identities but restrict access and disclosure.
- **De-identified**: direct and indirect identifiers removed or changed; re-identification risk still assessed.

Wording must match the real technical process. If contact details are collected for prizes, follow-up or later interviews, store them in a separate table with separate access, linked only by a random ID, and say when the link will be deleted.

### Data lifecycle
Data inventory, legal basis/consent, roles and permissions, encryption in transit and at rest, backups, platform location, third-party agreements, cross-border assessment, retention period, deletion, breach response and sharing conditions. Keep raw identifiable data apart from analysis data, use least privilege and log exports. Remind people not to write unnecessary names or identity details in open answers. Before publishing, check small cells, extreme combinations, quotes and location details for disclosure risk.

### Deception, attention checks, incentives
Deception needs scientific justification, minimal risk, ethics approval and proper debriefing. Attention checks must not humiliate, deceive or become a way to withhold incentives arbitrarily. Incentives fit the time burden, with clear rules for partial completion, screen-outs and quality exclusions.

### Writing for Chinese respondents (when relevant)
Use the group's natural language and appropriate courtesy, avoiding administrative slogans and evaluative statements. Use official categories (administrative regions, ethnicity, education, occupation, income) only when needed for analysis, and check the current official definitions. In internal organisational surveys, be careful with unit, post, rank and small-department combinations ("nominally anonymous but actually identifiable"). If the platform collects IP, device, WeChat, phone or account information, say so truthfully in the consent and data inventory. Check document numbers, legal status, official categories and sensitive-information rules before each launch.

### Ethics deliverables
Ethics review to-do, consent text, item-by-item necessity table, data flow and access roles, contact-data separation plan, retention and deletion plan, platform risks, protection for special groups, and unresolved compliance questions. Legal and ethics content is a design reminder only; the institution's ethics and legal staff decide.

## 6. Survey outputs, variable dictionary and versions

### Default package
**A. Researcher design version**: scope, instrument type, purpose and RQs; population, sample and unit of analysis; total survey error risk map; RQ–construct–variable–item map; item-by-item source, licence, adaptation and evidence status; order, mode, language, sensitivity and design reasons; pretest, validation, sampling, quality and ethics plans; open and to-verify items.

**B. Participant version**: only what respondents see or hear: invitation/consent, screening, instructions, items, options, help, errors and end page. Never show RQs, constructs, hypotheses, scoring keys, reverse-item marks, quality-exclusion rules or researcher notes. Separate versions per group, language and mode, each with version, intended group and date on the first page.

**C. Data and programming version**: data dictionary, codebook, display/skip logic, randomisation, validation, piping, derived variables, missing codes, scoring, test cases, platform notes and export checks.

### Variable dictionary minimum fields

| Field | Content |
|---|---|
| `item_id` / `variable_name` | stable item number and unique machine name |
| `version` / `language` / `mode` | version, language, mode |
| `rq_ids` / `construct_ids` | RQ and construct mapping |
| `population_ids` / `universe` | target group and when the item is asked |
| `question_text` / `instruction` | wording and instructions |
| `response_type` / `values` | type, codes and value labels |
| `recall_period` / `referent` | recall period and reference object |
| `display_logic` / `skip_logic` | display, skip and return |
| `validation` / `error_message` | range, soft/hard checks and messages |
| `randomisation` / `piping` | randomisation and dynamic fills |
| `source_status` / `citation` / `license` | source status, citation and licence |
| `scoring` / `derived_variable` | scoring and derived variables |
| `missing_codes` / `missing_display` | missing codes, and which of "don't know / not applicable / prefer not to say" are shown; system codes such as `not_shown` are never shown |
| `validation_status` | existing evidence, awaiting cognitive test, awaiting pilot, awaiting validation |
| `change_log` | change, reason, date and person |

Formats: Markdown for design logic and review; Word for paper or interviewer-run versions (keep each item and its options on one page; clear skip arrows with target item numbers); spreadsheets for dictionaries, routing, sources and test cases (one field per column, one item/option/test case per row, no merged cells). Before building on a web platform, write a platform-neutral specification so the logic is not locked into one platform.

`required = true` means a response must be submitted, not that a substantive answer is forced; participants can choose a permitted "prefer not to say", "don't know" or "not applicable".

### Version chain
Status: `draft → cognitive-test → pilot → production → retired`. Each release records version number, date, language, mode, item differences, reason, approval or review, data batches it applies to, and comparability impact. Production data keep an unchangeable copy of the version used.

### Delivery statement
State which sources are verified, which licences are pending, which items await cognitive testing, which scales await validation, and which sampling and ethics decisions the student or school must make. Never describe a template, plan or structural check as "the questionnaire is validated".
