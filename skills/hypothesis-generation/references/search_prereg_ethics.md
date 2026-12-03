# Evidence search, preregistration draft, ethics gates and AI use

## Evidence search

This supports forming hypotheses. It is not a systematic review and cannot prove novelty.

Before searching: remove personal identifiers, unpublished results and sensitive details from queries; turn the observation into the minimum non-sensitive concepts.

Separate search objectives, with separate queries:
1. **Phenomenon**: has this or something close been reported?
2. **Mechanism**: what processes could explain it?
3. **Rivals**: which alternative mechanisms, artefacts or biases are documented?
4. **Measurement**: how have the constructs been measured and validated?
5. **Design**: which tests could tell candidates apart?
6. **Contrary evidence**: what challenges each candidate?
7. **Safety and rules**: what ethical or safety rules apply?
8. **Novelty**: what prior work addresses the same claim?

Source priority (closest to the claim first): official policy or guidance for rules; the original paper, dataset or methods source for scientific claims; reporting guidelines; systematic reviews for orientation; narrative reviews for terminology; preprints (labelled as not peer reviewed); other web pages only if they point to a primary source. Authority does not replace critical reading.

Sequence: broad orientation (terms, a recent review); primary evidence for each candidate separately; a rival and falsification search for each candidate (add terms like "confounding", "measurement error", "null result", "failed replication", "reverse causation"); trace references backwards from key papers and forwards through "cited by"; for rules, check the current official source and its date.

Stop rule: decide it in advance (e.g. first 30 results per query in two databases plus backward tracing from three key papers). Do not stop because supportive evidence turned up.

For each important claim note: exact location in the source (section, table, page); direct, indirect, analogous or contradictory; design and population; the size and uncertainty actually reported; limitations; applicability.

Reporting a bounded conclusion:

> Searches were run on YYYY-MM-DD in [databases] using [queries]. Within these date, language and access limits, we located [scope]. This does not establish that no other work exists.

> No directly matching source was located within this search. Related work was found on [near neighbours]. A broader search would be needed before claiming novelty.

Common failures: searching only for support; using one database; ignoring older work or changed terminology; citing a review for a claim that needs the primary study; treating preprints as peer reviewed; missing corrections or retractions; claiming an exhaustive search without a reproducible protocol; confusing "not found" with "does not exist"; trusting search snippets or AI-generated citations.

## Preregistration draft (sections)

Preregistration is a dated plan written before the relevant data are collected or analysed. It makes planned and data-dependent work distinguishable. It does not guarantee a good design, make a hypothesis true, forbid adapting, or replace ethics review.

Produce the draft with this structure, marked at the top:

> UNREGISTERED DRAFT, NOT AN APPROVAL OR ENDORSEMENT. Complete every [TO COMPLETE] item, get the required reviews, and verify every statement before registering.

1. **Administrative**: project ID, owner, record date, registry and identifier [TO COMPLETE], study status and prior access to the target data, roles and conflicts.
2. **Gates**: each gate state; approvals and their references; unresolved work must not start.
3. **Search boundary and evidence**: summary and ledger; "not located within this boundary" does not mean novel.
4. **Frozen observation**: units, preprocessing, exclusions, missingness, uncertainty; expected or noticed after looking.
5. **Research question and claim type.**
6. **Candidate hypotheses and mechanisms**: all listed, none ranked or selected.
7. **Causal estimands**: plus design logic and identification assumptions.
8. **Predictions, rivals and falsification**: including indeterminate and mixed outcomes and the checks needed before interpreting a challenge.
9. **Nulls and controls**: positive and procedural control details; why each negative control cannot act through the mechanism and which biases it shares.
10. **Measurement**: validity, reliability, calibration, detection limits, masking, missingness, comparability, limitations.
11. **Design**: population and sampling; experimental and analysis units; eligibility and exclusions; intervention and comparator; allocation, randomization, concealment, masking; measurement schedule; sample-size or precision rationale with sensitivity; stopping, drop-out and missing outcomes; replication plan.
12. **Analysis plan**: analyses; software and versions; diagnostics; the full multiplicity family; confirmatory versus exploratory outputs.
13. **Data, code and materials**: provenance, sharing or justified restriction, consent and privacy limits, storage and deletion.
14. **AI and tool assistance**: tools used, influence, verification and disclosure.
15. **Deviations**: for each one record date, section and IDs, original plan, change and reason, who decided, whether results were already known, likely effect on interpretation, and whether the original analysis will still be reported. Keep the original and append amendments; never silently replace it.
16. **Sign-off**: domain mentor, measurement and statistics advisers, ethics or safety approvers as needed, the student. No signature turns a hypothesis into fact.

State what had already happened at the time of writing: no data collected; data collected but outcomes unseen; summary statistics viewed; exploratory analysis done; existing dataset reused. If data already shaped the plan, say so and plan confirmation on new or held-out data.

Confirmatory work is planned before checking the result and reported whatever the outcome. Exploratory work is generated while viewing data, labelled as such, and becomes a source of future predictions. The integrity failure is not exploring; it is presenting exploration as if it were planned (HARKing).

Registered Reports (a journal format) add peer review of the plan before results exist. For school projects, a dated document shared with a teacher, or a free registry such as OSF, can serve as the timestamp.

Open sharing never overrides consent, privacy, community data rules, safety or legal limits; share the maximum that is responsibly permitted.

## Ethics, safety and feasibility gates

This is a routing guide, not legal, medical or ethics advice. When unsure whether a gate applies, mark it `undetermined`, stop detailed planning, and ask the teacher or the responsible committee.

- **People**: any interaction with people (surveys, interviews, measurements, experiments), identifiable personal information, under-18 participants or sensitive topics. Needs the school's or an ethics committee's approval before starting; consent (and parental consent for minors), privacy and the right to withdraw must be addressed. Never self-declare an exemption.
- **Animals**: live vertebrates need approval under the applicable rules; apply replace, reduce, refine.
- **Biosafety**: microorganisms, genetic material, release into the environment. Stop before procedural detail and go through the teacher and school rules.
- **Dual use or harmful use**: anything that could increase harm, help evade safeguards or enable weapons. Do not provide optimization, step-by-step procedures, parameters or troubleshooting; keep only a high-level question and risk note, and refer upwards.
- **Data**: permission, consent, licence and purpose; minimize fields; store securely. A checklist is not anonymization.
- **Rules and regulation**: medical devices, drugs, food, chemicals, environmental release, or claims meant for public action need the relevant authority.
- **Feasibility**: skills, equipment, valid measurement, enough precision, time, access, approvals, and what happens if it fails. If infeasible, revise the question or run a small feasibility check; never weaken protections or invent optimistic assumptions.

Stop and escalate when: permission is missing or unclear; a required review is missing; the data or material type is unknown; harmful use cannot be bounded; someone asks for operational harmful detail or personal medical advice; a legal determination is needed; the measurement cannot validly capture the construct; the needed expertise is unavailable.

## Responsible AI use

- Default: do not put sensitive, unpublished or personal information into any external tool or search.
- The student owns the question, candidate set and decisions, and must verify every citation, identifier, quotation, calculation and source-to-claim link.
- AI risks include confabulation (plausible but false claims and references), privacy leaks, bias and homogenization (ideas becoming similar), and overconfident recommendations. Mitigate by generating rivals independently before asking Claude, drawing on different disciplines, keeping source retrieval separate from synthesis, reading primary sources, and challenging polished or overconfident output.
- Disclose AI assistance where the school, competition or journal requires it. AI output is not evidence and cannot grant approval.
