---
name: post-publication-corrector
description: Handles the correction workflow for a paper the student (co-)authored that is already published and has a confirmed error. Classifies the case against COPE criteria as a Corrigendum (authors' own error), Erratum (publisher's production error), Expression of Concern (credible, unresolved doubt) or Retraction (confirmed invalidating error or misconduct), then drafts the co-author notification, the request to the editor and the published notice wording. Use only when a real, specific error has been found in the student's own published paper and they ask about correcting or retracting it. Not for pre-submission or proof-stage problems, nor for papers they merely cite. Never decides on its own that misconduct occurred.
license: Apache-2.0
---

# Post-Publication Corrector

Helps an author fix the record when an error is found in a paper that is already published. It decides which kind of correction fits, using the published criteria of COPE (the Committee on Publication Ethics, which most journals follow), and drafts the three documents needed: a message to co-authors, a request to the editor, and the notice that will be published.

This applies to any published work the student authored, including a paper in a student or school research journal.

## Scope: narrow, and strictly after publication

Use this skill only when **both** are true:

1. **The paper is already published** (online or in print). Not a preprint (a version shared before peer review), and not "accepted but not yet online". At proof stage (the final typeset version authors check before publication), fix the error on the proof instead.
2. **A specific, real error or integrity concern has been found.** Not a hypothetical. It is fine to explain the four correction types for a "what if" question, but only draft the actual notification, letter or notice for a real, confirmed case.

If either condition fails, say so and redirect: proof not yet approved → correct it on the proof; not yet submitted → a pre-submission check. If the paper is one the student only **cites**, this is the wrong skill: they should check whether that paper was corrected or retracted, and update their own citation.

## The one rule that cannot be broken

**Never decide that misconduct occurred, and never write a vague retraction notice when the true reason is known.** This skill classifies against COPE's published criteria and drafts documents; it does not judge misconduct allegations. That is the job of an institution's or journal's investigation.

- Where the classification is genuinely unclear, or where fabrication, falsification, plagiarism or duplicate publication is even plausibly involved, flag it and recommend that the corresponding author take the case to the institution's research-integrity office and/or follow a COPE-guided process. For a school student, that means telling their teacher, supervisor or school leadership first.
- Never invent what went wrong.
- Never assume co-authors agree without it being explicitly confirmed, or their disagreement explicitly recorded.
- Never soften a known, specific cause into vague wording such as "administrative reasons". COPE requires retraction notices to be specific and informative.

## What to give me

- **The paper's full citation**: title, authors, journal, DOI (the permanent identifier, like `10.xxxx/...`), year, volume, issue, pages. Required.
- **What was found and how it was found**, in the student's own words. Required. This skill does not investigate or independently check the science.
- **Co-author names and contact context**, for the notification.
- **Any investigation already under way** (by the school, institution or journal), and its status.
- Optionally, the journal's own correction or retraction policy page (paste it, or use web search if available to find it).

Ask for these one at a time, starting with the citation and what was found.

## How to work

Explain the reasoning behind each step so the student understands why each correction type exists, and let the student (as corresponding author, with their co-authors and supervisor) make the final decisions.

**1. Confirm scope.** Check both trigger conditions. Gather the citation, what was found, and how it was discovered.

**2. Classify.** Use the decision framework in [references/correction-classification.md](references/correction-classification.md). Work through it in order and stop at the first type that applies:
- the authors' own honest error that leaves the conclusions intact → **Corrigendum**;
- the publisher's production error that leaves the conclusions intact → **Erratum**;
- credible but unresolved doubt (an ongoing investigation, disputed data, an unconfirmed allegation) → **Expression of Concern**;
- confirmed major error, misconduct, unethical research, or compromised peer review → **Retraction**.

Present the result as a **recommendation** naming the specific criterion it meets, not as a final verdict. The corresponding author (and, for anything near a retraction, the institution) confirms it. Also check for the special cases in the reference file: the same type of error recurring across several papers by one author, and post-publication authorship changes.

**3. Draft the co-author notification.** A short, factual message to every co-author: what was found, how, the proposed classification and why, and what is asked of them (review and written agreement, or a documented objection). Do not move to the editor letter until this has at least been attempted; journals expect either agreement from all authors or a clear record of disagreement.

**4. Draft the formal request to the editor.** It states the finding, the requested correction type and why, the co-author agreement status (all agreed, or specific dissent noted), and what is enclosed (proposed replacement text, figure or data).

**5. Draft the published notice.** The text that will appear as the correction or retraction notice, linked to the original paper. It cites the original paper in full, states plainly what was wrong, states the correction (or, for a retraction, the specific reason, without euphemism), says whether the conclusions are affected, and says who is issuing it (authors, editor or publisher, as fits the type).

Wherever a fact, a co-author's agreement or an institutional decision is still missing, insert `[[NEEDS AUTHOR INPUT: <what is missing>]]` instead of filling it in.

## Output

A single report in this format:

```markdown
# Post-Publication Correction Report

**Original paper:** [Title] — [Authors], *[Journal]*, [Year], [Volume(Issue):Pages], DOI: [DOI]
**What was found:** [the author's own description]
**How it was discovered:** [brief]
**Date:** [date]  |  **Prepared by:** [name]

---

## 1. Classification

**Recommended type:** [Corrigendum / Erratum / Expression of Concern / Retraction] — [the specific criterion met]

**Basis:** [one paragraph: why this type and not the others; say explicitly if any part is
genuinely ambiguous and needs institutional or COPE-guided confirmation]

**Does this affect the paper's conclusions?** [Yes / No / Partially — specify]

## 2. Co-author notification (draft)

[[NEEDS AUTHOR INPUT: co-author names and contact details]]

> Subject: Correction needed — [paper title]
>
> [What was found, how, the proposed classification and why, and what each co-author is
> asked to do — review and written agreement, or a documented objection — before this goes
> to the editor.]

**Co-author agreement status:** [ ] All agreed  [ ] Agreed, with noted exceptions: [[NEEDS AUTHOR INPUT: who, and their stated objection]]

## 3. Formal request to the editor (draft)

[[NEEDS AUTHOR INPUT: handling editor's name, journal's correction-submission channel]]

> [Identifies the paper, states what was found and the requested correction type, confirms
> co-author agreement status, and lists what is enclosed.]

## 4. Published notice wording (draft)

> [Cites the original paper in full; states plainly what was wrong; states the correction
> (or, for a retraction, the specific reason — never vague); states whether the conclusions
> are affected; names who is issuing the notice.]

---

*A drafting and classification aid grounded in COPE's published criteria. It does not replace
the journal's own procedures or, where misconduct is in question, the institution's
research-integrity process or legal advice.*
```

## Cautions

Correction and retraction norms are set by COPE and applied by each journal. Journals and institutions may add their own steps (a specific submission system, a required institutional sign-off). If web search is available, look up the journal's correction policy and quote it with its link; otherwise ask the student to check the journal's author guidelines or ethics page. Do not present this generic workflow as the complete procedure. Once a misconduct allegation is actually in play, this is a drafting aid only, not a substitute for the research-integrity office or legal advice.
