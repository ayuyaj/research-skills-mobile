# Protocol template and completeness check

## Section order

1. **Title page**: full title (states intervention, condition, design), short title, version and date, protocol ID, registry ID [TO CHECK], sponsor, lead investigator.
2. **Synopsis**: one-page table (see below).
3. **Background and rationale**: the condition, current treatments and their limits, what is known about the intervention, why this trial is needed now (link to the landscape from Checkpoint 2).
4. **Objectives and endpoints**: primary, secondary, safety, each objective paired with its endpoint.
5. **Trial design**: type, control, allocation, blinding, structure, sites, duration, a flow diagram.
6. **Participants**: inclusion, exclusion, recruitment, screening.
7. **Interventions**: description, dose or settings, administration, adherence checks, concomitant medicines, supply and storage (drug) or training and maintenance (device).
8. **Schedule of assessments**: table.
9. **Randomisation and blinding procedures**: how the sequence is generated, concealed, and how unblinding works in an emergency.
10. **Safety monitoring and reporting**: definitions, recording, reporting timelines [TO CHECK local rules], stopping rules, monitoring committee.
11. **Statistics**: sample size with working, analysis populations, primary and secondary analyses, missing data, interim analyses.
12. **Data management and monitoring**: forms, storage, confidentiality, quality checks.
13. **Ethics and consent**: approvals, consent process, vulnerable groups, insurance, registration.
14. **Dissemination**: how results will be shared, including negative results.
15. **References**: only real, verified sources supplied by the student or found by search; otherwise placeholders marked [TO CHECK].

## Synopsis table

| Item | Content |
|---|---|
| Title | |
| Phase / device stage | |
| Population | |
| Intervention | |
| Comparator | |
| Design | (randomised, blinded, parallel, ...) |
| Primary endpoint | (what, how, when, unit) |
| Secondary endpoints | |
| Sample size | (n per group, total, with dropout allowance) |
| Duration | (treatment + follow-up) |
| Sites | |
| Main analysis | |

## Schedule of assessments

| Procedure | Screening (day −14 to 0) | Baseline (day 0) | Week 4 | Week 8 | Week 12 (end of treatment) | Follow-up (week 16) |
|---|---|---|---|---|---|---|
| Informed consent | X | | | | | |
| Eligibility check | X | X | | | | |
| Medical history | X | | | | | |
| Randomisation | | X | | | | |
| Intervention given | | X | X | X | | |
| Primary endpoint measured | | X | X | X | X | |
| Adverse events recorded | | X | X | X | X | X |
| Adherence check | | | X | X | X | |

Replace visits and procedures with the student's own. Allow a visit window (for example ±3 days) and say so.

## Flow diagram (Mermaid)

```mermaid
flowchart TD
  A[Assessed for eligibility] --> B[Excluded: reasons]
  A --> C[Randomised]
  C --> D[Intervention group]
  C --> E[Control group]
  D --> F[Followed up / lost to follow-up]
  E --> G[Followed up / lost to follow-up]
  F --> H[Analysed]
  G --> H
```

## Completeness check

Mark each item Present / Missing / Weak and list fixes.

- [ ] PICO question stated in one sentence
- [ ] Exactly one primary endpoint, with measurement method, time point and unit
- [ ] Comparator chosen and justified
- [ ] Randomisation method and allocation concealment described (or reason for no randomisation)
- [ ] Blinding described, including who is blinded
- [ ] Inclusion and exclusion criteria each have a reason
- [ ] Sample size working shows every assumption and the dropout allowance
- [ ] Intervention described precisely enough to repeat
- [ ] Schedule of assessments matches the endpoints (every endpoint is measured at the right visits)
- [ ] Adverse event definitions, reporting route and stopping rules present
- [ ] Analysis population and primary analysis match the endpoint type
- [ ] Missing data plan present
- [ ] Consent process and ethics approval described
- [ ] Registration before enrolment planned
- [ ] No invented citations, registry IDs or results; all uncertain items marked [TO CHECK]
