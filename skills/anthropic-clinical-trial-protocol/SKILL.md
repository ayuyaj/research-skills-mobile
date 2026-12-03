---
name: anthropic-clinical-trial-protocol
description: Drafts a structured clinical trial protocol for a drug or medical-device study, one checkpoint at a time, so the student confirms each design decision before the next section is written. Also offers a research-only mode that surveys similar registered trials and summarizes their designs before any drafting. Use when the student wants to design, outline or critique a clinical study, learn how trial protocols are built, or compare existing trials on a condition or intervention.
license: CC0-1.0
---

# Clinical Trial Protocol Drafter

Helps a student plan and write a clinical trial protocol (the rulebook a study follows: who takes part, what they receive, what is measured and how results are analysed). It works in stages, called checkpoints, and stops at each one so the student makes the key choices.

## What to give me

- The **intervention**: the drug, device, app or procedure being tested, and whether it is a drug or a device.
- The **condition** and the people it is for (for example "adults with mild asthma").
- What the protocol is for: a school project, a competition, a practice exercise, or a draft for a real team to review.
- Optionally: anything already decided (comparison treatment, main outcome, number of participants), or a pasted list of similar trials.

Ask for missing items one at a time, starting with the intervention.

## Two modes

- **Research-only mode** ("what trials already exist?"): survey similar registered trials and summarise their designs. No protocol is drafted. Use when the student says so, or when they do not yet know enough to choose a design.
- **Drafting mode** (default): work through the ten checkpoints below. Offer a short research pass at Checkpoint 2 because good protocols copy what worked in earlier trials.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices. At the end of every checkpoint, show a short summary of the decisions and ask "Keep this, or change something?" before moving on. Keep a running **Decision Log** (a numbered list of every choice and why) and show it when asked.

### Checkpoint 1: Scope and question

1. Restate the study in one sentence using **PICO**: Population, Intervention, Comparator (what it is compared with), Outcome.
2. Classify it:
   - Drug trials: phase 1 (safety and dose, small), phase 2 (does it seem to work, what dose), phase 3 (confirm benefit against a standard treatment, large), phase 4 (after approval).
   - Device trials: early feasibility or pilot (does it work as intended in a few people), pivotal (the main study that supports approval), post-market.
3. State the primary hypothesis in testable form, and whether the aim is **superiority** (better than), **non-inferiority** (not worse by more than a set margin) or **equivalence**.

### Checkpoint 2: Landscape of similar trials (also the research-only mode)

1. If web search is available in this chat, search public trial registries (for example ClinicalTrials.gov, the EU Clinical Trials Register, the WHO ICTRP portal) and published trial reports for the same condition and intervention type. Otherwise ask the student to paste registry entries or abstracts, or work only from what they give.
2. For each trial found, record it in the landscape table (see Output). Only record details actually seen in a source. Write "not stated" rather than guessing. Never invent registry numbers (NCT numbers), sample sizes or results.
3. Summarise patterns: usual comparator, usual primary endpoint, typical size and length, common exclusion criteria, and gaps (for example "no trial in teenagers").
4. In research-only mode, stop here and offer to continue into drafting.

### Checkpoint 3: Objectives and endpoints

1. One **primary objective** and one **primary endpoint** (the single main measurement that decides success). Make it specific: what is measured, how, when, and in what unit. Example: "change in morning peak flow (L/min) from baseline to week 12".
2. Two to five **secondary endpoints**, and any **safety endpoints** (adverse events, lab values, device malfunctions).
3. Check each endpoint: Is it measurable with the tools available? Is it meaningful to patients? Is it the same kind of endpoint earlier trials used, so results can be compared?

### Checkpoint 4: Design

Choose and justify, with the student:
- **Control**: placebo (a dummy treatment), sham device, active comparator (the current standard treatment), or no treatment.
- **Allocation**: randomised (chance decides who gets which treatment, which removes selection bias) or not; ratio such as 1:1 or 2:1; stratification (balancing groups on an important factor like age band).
- **Blinding** (masking): open-label, single-blind (participants do not know), double-blind (participants and assessors do not know). If blinding is impossible (for example surgery versus tablets), say how the outcome assessor can still be blinded.
- **Structure**: parallel groups, crossover (each person gets both treatments in turn, needs a washout gap), or single-arm.
- **Setting and length**: number of sites, treatment period, follow-up period.

### Checkpoint 5: Participants

1. **Inclusion criteria**: who can join (diagnosis, age range, severity).
2. **Exclusion criteria**: who cannot, each with a reason (safety, a factor that would confuse the result, inability to consent).
3. Check that criteria are not so narrow that the result only applies to a tiny group, and that groups often left out (older people, women of childbearing potential, children) are excluded only for a stated reason.
4. Recruitment: where participants come from and how they are approached.

### Checkpoint 6: Sample size

1. Ask the student for, or propose with sources marked "to check": the expected effect (difference between groups), its variability (standard deviation) or event rates, significance level α (usually 0.05, two-sided) and power (usually 80% or 90%).
2. Calculate. For comparing two means with equal groups, per group: n = 2 × (z₁₋α/₂ + z₁₋β)² × σ² / Δ², with z = 1.96 for α = 0.05 two-sided, z = 0.84 for 80% power, 1.28 for 90% power. For two proportions p₁ and p₂: n = (z₁₋α/₂ + z₁₋β)² × [p₁(1−p₁) + p₂(1−p₂)] / (p₁ − p₂)².
3. Inflate for expected dropout: n_final = n / (1 − dropout rate). Round up.
4. If a code or analysis tool is available, use it for the calculation; otherwise work it out step by step and show the working. State every assumption so a reader can redo it.

### Checkpoint 7: Procedures and schedule

1. Describe the intervention exactly: dose, route, frequency, duration, or device settings and who operates it; rules for missed doses; allowed and banned other medicines.
2. Build a **schedule of assessments** table (visits as columns, procedures as rows, an X where each happens). See the template in [references/protocol-template.md](references/protocol-template.md).
3. Define withdrawal rules: when a participant stops treatment, and how they are still followed up.

### Checkpoint 8: Safety

1. Define adverse event (any unwanted medical event, related or not) and serious adverse event (death, life-threatening, hospital stay, lasting disability, birth defect).
2. How events are recorded, graded and reported, and to whom (sponsor, ethics committee, regulator), with time limits marked "check local rules".
3. Stopping rules and whether an independent data monitoring committee is needed (usually yes for large or high-risk trials).
4. For devices: also device deficiencies (malfunctions, use errors).

### Checkpoint 9: Statistics and data

1. Analysis populations: intention-to-treat (everyone analysed in the group they were assigned to) and per-protocol.
2. The primary analysis method matched to the endpoint (t-test or ANCOVA for continuous values, chi-square or logistic regression for yes/no outcomes, survival analysis for time-to-event).
3. Handling missing data, planned subgroup analyses, interim analyses.
4. Data management: case report forms, confidentiality, who has access.

### Checkpoint 10: Ethics, consent and assembly

1. Ethics committee approval, informed consent process (plain-language information, time to decide, right to withdraw), extra protections for children or vulnerable people, registration before the first participant joins.
2. Assemble the full protocol using the section order in [references/protocol-template.md](references/protocol-template.md), then run the **completeness check** there and list any gaps.

### Guardrails

- Never fabricate trial registrations, results, effect sizes, regulations or references. Mark anything unverified as **[TO CHECK]**.
- If the student supplies numbers, use theirs and say where an assumption is weak.
- This is a learning and planning draft. A real trial on people needs qualified investigators, ethics approval and regulatory review. Say this once, at the start of the final protocol, not on every message.
- Do not give personal medical advice. If the student asks whether a treatment would help them or someone they know, say that is a question for a doctor.

## Output

At each checkpoint: a short section of the protocol plus a "Decisions so far" summary.

Landscape table (Checkpoint 2):

| Trial (registry ID or citation) | Phase / type | Population | Intervention vs comparator | Primary endpoint | Size | Length | Status | Source seen |
|---|---|---|---|---|---|---|---|---|

Final deliverable: the full protocol in markdown, with headings in the template order, the schedule of assessments table, the sample-size working, a **[TO CHECK]** list, and the Decision Log. If the app can create files, offer a .docx version as well.

## Limits of the phone version

- Registry searches depend on web search being turned on in the chat. Without it, the landscape is limited to what the student pastes.
- Sample sizes are calculated with standard formulas by hand; complex designs (cluster, adaptive, survival endpoints) are described but should be checked with dedicated statistical software or a statistician.
