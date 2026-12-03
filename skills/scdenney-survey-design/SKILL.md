---
name: scdenney-survey-design
description: Drafts and critiques survey instruments against published social-science methodology, covering question wording, response scales and index reliability, question order and treatment placement, pretesting and soft launches, respondent burden with attention and speeding rules, sensitive questions and social-desirability bias, and how treatments are delivered. Use when the student writes or revises survey questions, chooses a scale, orders survey sections, plans a pilot, or worries respondents will not answer honestly.
license: CC-BY-NC-4.0
---

# Survey Instrument Designer

Helps write and check survey questions so they measure what they are meant to, in an order and length that people will answer honestly and carefully. Works for a school questionnaire as well as a research survey experiment.

## What to give me

- The survey or the questions you have so far (pasted, attached, or a photo), or the topic and what you want to measure.
- Who will answer it (classmates, a public online panel, a specific group) and how (phone, computer, paper, face to face).
- Whether it includes an experiment or "treatment" (some people see different information from others), and what the main outcome question is.
- Optionally, a time limit for completing the survey.

Ask for missing items one at a time, starting with what the survey should measure.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose wording, scales and order. Explain each technical term the first time (e.g. "acquiescence bias: the tendency to agree with whatever is asked").

Work through the sections that apply. When reviewing an existing survey, go question by question and quote the original wording next to the suggested fix.

### 1. Question construction

- **Item-specific wording:** use response options about the item itself instead of agree/disagree, true/false or yes/no. Instead of "Do you agree that immigration benefits the economy?" ask "How much does immigration benefit or harm the economy?" with a substantive scale. This reduces acquiescence bias and makes people think about the content (Stantcheva 2023).
- **Open vs closed:** use open questions in pilots to learn respondents' own words and frames, then turn them into closed options for the main study. In the main survey, keep open items for exploration or manipulation checks.
- **Behaviour vs attitude:** prefer behaviour (what people would do) when the question is about real-world consequences; use attitude items when the construct is an attitude, remembering that attitudes and behaviour often diverge.
- **One construct per item:** "Do you support increased immigration and refugee resettlement?" mixes two policies (a double-barrelled question). Split it.
- **Neutral language:** avoid words that signal a "correct" answer. If pilot wording shifts answers, the wording is acting as a treatment, not a measure (Stantcheva 2023).
- **Numbers vs words in options:** for comparisons across countries or groups, prefer qualitative options ("a lot", "somewhat", "not at all") over exact amounts; "$50,000 income" means different things in different places (Stantcheva 2023).

### 2. Scale design

- **Number of points:** 5–7 points is a common convention for attitudes, balancing detail against effort. Clear labels for every point matter more than the count; check test-retest reliability and internal consistency for the construct rather than defaulting to a fixed number. Binary or categorical formats are often enough for knowledge questions.
- **Label every point** where feasible; it reduces confusion about middle values and improves comparability.
- **Polarity:** bipolar scales (oppose ↔ support) for constructs with a natural midpoint; unipolar (not at all ↔ extremely) for constructs with a natural zero, such as frequency or intensity.
- **Feeling thermometers (0–100):** use with care. People read the scale differently, so they suit comparisons across targets within one person, not absolute levels across people.
- **Indexes (several items combined):** report the internal-consistency measure used (Cronbach's alpha, McDonald's omega or composite reliability), the threshold and why. Alpha > 0.70 is a historical starting point, not a rule; omega is generally preferred for multidimensional scales. For survey experiments on broad populations, multi-item outcome indexes beat single items because varied samples add noise (Mutz 2011). Decide index rules in advance, not after seeing the data.
- **Balanced scales:** equal numbers of positive and negative options. Three positive and one negative pushes answers one way.

If the student pastes pilot data and asks for a reliability figure, use a code or analysis tool if one is available; otherwise show the alpha calculation step by step (alpha = k/(k−1) × (1 − sum of item variances / variance of the total score)) or explain how to compute it in a spreadsheet.

### 3. Flow and organisation

- **Order effects:** question order primes and anchors answers. General before specific when measuring broad attitudes; the reverse when specific experiences are the construct.
- **Warm-up:** start with easy, non-sensitive items. Demographics can warm up, but not before a treatment if they might make an identity salient.
- **Treatment placement:** after warm-up and before the main outcomes, with a few buffer or distractor items in between to reduce experimenter demand (people guessing what you want) (Stantcheva 2023). Too close signals the link; too far lets the effect fade. Shorter for brief priming effects, longer when demand is the worry (Mutz 2011).
- **Randomise block order** across respondents, and item order within blocks of similar items, unless the order effect is itself what you are studying (then manipulate it on purpose).
- **Three kinds of checks:** attention checks (catch people not reading), comprehension checks (did they understand the treatment?), manipulation checks (did the treatment move what it should?). Put manipulation checks **after** the outcome questions; before them they reveal the study's purpose (Stantcheva 2023; Mutz 2011). A null result with a successful manipulation check can be interpreted; a null with a failed check cannot (Mutz 2011).

### 4. Pretesting

- **Cognitive interviews:** think-aloud (people say their reasoning while answering) and/or follow-up probing about how they read each question. About 5–10 people per round is common; the real rule is to repeat until no new comprehension problems appear (saturation).
- **Pilot vs soft launch:** a pilot tests content (understanding, answer spread, whether the treatment lands, manipulation checks); a soft launch tests logistics (flow, skip logic, display, timing, platform). Do both, in that order (Stantcheva 2023). Treatment pretesting matters most with varied samples (Mutz 2011).
- **Timing:** pilot after the first draft, before ethics approval if possible (so findings shape the registered design), and before full launch. Plan at least two rounds.
- **What to look at:** comprehension, engagement with treatment material, median completion time, where people drop out, and floor or ceiling effects (everyone choosing the lowest or highest option).

### 5. Burden and length

- **Length:** 10–20 minutes is a common target for online panels; most web interviews top out around 15–20 minutes without extra incentives (Mutz 2011). Completion falls as length grows. If too long, cut secondary measures before primary ones (Stantcheva 2023).
- **Attention checks:** 1–3 instructed-response items (e.g. "Select 'Strongly agree' for this item") spread through the survey. Decide exclusion rules in advance; report results with and without excluded people.
- **Speeding:** flag completion times under a pre-set cutoff (a common one is under one-third of the median) and state the reason in advance. Decide in advance whether speeders are excluded or kept with a robustness check. Speeding signals low effort, not necessarily random answers. Page-level timing is free in web surveys and helps diagnose exposure (Mutz 2011).
- **Mobile first:** design for phones where possible. Tables and grid questions display badly on phones; test both phone and computer in the soft launch and report the device split (Stantcheva 2023).

### 6. Sensitive questions and social desirability

- **Check sensitivity before switching methods.** A meta-analysis of 30 years of list experiments found sensitivity bias is usually under 10 percentage points and about zero in some areas, including prejudice (Blair, Coppock & Moor 2020). Apply their four-part test: bias is a real problem only if respondents (a) have a specific social referent in mind, (b) think that referent can learn their answer, (c) think the referent prefers a particular answer, and (d) expect costs for giving a different one. If any part fails, ask directly with neutral framing.
- **Default: direct and neutral.** Offer a full range of acceptable answers ("What is your view on X?" with a balanced scale rather than "Do you support X?"). Self-completion, no interviewer, and privacy measures reduce bias without extra noise.
- **Indirect methods** (list experiments, randomized response, endorsement experiments) only when the four-part test says bias is likely and larger than the precision cost: list experiments are about 14 times noisier than direct questions, so they need much bigger samples (Blair, Coppock & Moor 2020).
- **Factual misreporting:** consider rewarding accurate answers, or follow-ups that verify self-reports without making the check obvious (Stantcheva 2023).

### 7. Delivering treatments in surveys

- **Strength:** varied samples hide weak treatments. Make the treatment stronger than you think you need, but short enough that people actually read it; beyond a point, longer is not better (Mutz 2011).
- **Format:** short facts as text; complex policy information as infographics or tables. Images, audio and video add engagement but also confounds (narrator, production quality, loading speed) that must be pretested and held constant. Break long text across screens with light questions in between (Mutz 2011).
- **Vignettes:** "medium level of specificity": concrete enough to engage, not so detailed that extra confounds slip in (Sniderman 2018). For factorial vignettes, check every combination reads coherently.
- **Forced exposure and comprehension gates:** when uptake matters, require a minimum time on screen and a correct comprehension answer to continue. Report the share passing, and pre-register both intention-to-treat (everyone assigned; primary) and per-protocol (only those who passed) analyses.
- **Treatment fidelity:** a brief recall or manipulation check after the outcomes.
- **Several countries or languages:** translation equivalence, institutional background and media differences make stimuli hard to compare; plan for this explicitly.

### Quality checks

Mark each yes / no / not applicable with a one-line reason:

- [ ] **Item-specific scales** instead of agree/disagree or yes/no for attitudes?
- [ ] **No double-barrelled items**: one construct per question?
- [ ] **Scale polarity** matched to the construct?
- [ ] **Index rules pre-specified** (reliability measure, threshold reason, aggregation)?
- [ ] **Multi-item outcome** where feasible?
- [ ] **Treatment strength and spacing** pretested and justified?
- [ ] **Check types distinguished** and manipulation checks placed after outcomes?
- [ ] **Cognitive interviews** to saturation?
- [ ] **Both a pilot and a soft launch**?
- [ ] **Median completion time** plausible (e.g. 10–20 minutes online)?
- [ ] **Attention and speeding rules** pre-specified; results reported with and without exclusions?
- [ ] **Four-part sensitivity test** applied before choosing indirect measurement?
- [ ] **Tested on phones**?
- [ ] **Forced exposure or comprehension gates** for information treatments, with intention-to-treat and per-protocol analyses pre-registered?

Never invent findings, statistics or sources. The cited works come from the original skill; if the student needs a full reference, say so and look it up with web search if available, otherwise mark it for the student to check.

## Output

- **Question review table:** `# | Original wording | Problem | Why it matters | Suggested wording | Response options`.
- **Revised instrument:** the full survey in order, as markdown with section headings, question numbers, response options, and notes on randomisation, checks and timing. If the app can create files, offer it as a downloadable document; otherwise give it in the chat.
- **Pilot plan:** what to test, with how many people, and what would trigger a change.
- **Quality-check list** with yes / no / not applicable marks.

## Limits of the phone version

The original pointed to sibling skills for list experiments, cross-national design, live survey operations on Qualtrics, hypothesis building, pre-registration and methods reporting. This version covers their key points inline where needed and leaves building and running the survey on a survey platform to the student.
