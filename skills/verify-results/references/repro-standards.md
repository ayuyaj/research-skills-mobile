# Reproducibility Standards and Badges: a Map to Verify, Not Memorize

Everything here can change per venue and per year. Before telling the student any of it, re-check the venue's current Call for Artifacts (CFA) or checklist and give the link and the access date. A stale badge rule misleads as much as a stale page limit.

## ACM badges (Artifact Review and Badging v1.1)

Three independent families; an artifact can earn any combination.

1. **Artifacts Available**: placed in a public **archival** repository with a DOI or other persistent identifier (not just a personal or GitHub URL). Independent of evaluation.
2. **Artifacts Evaluated**:
   - *Functional*: documented, consistent, complete, runnable, with evidence of verification.
   - *Reusable* (higher): also well structured and documented enough for others to reuse beyond the paper.
   - Public availability is not required for this family.
3. **Results Validated**:
   - *Reproduced*: main results obtained by a different team **using** the authors' artifacts.
   - *Replicated*: main results obtained by a different team **without** them (independent re-implementation).

Source to confirm: the ACM "Artifact Review and Badging – Current" policy page.

### The Reproduced/Replicated swap

ACM swapped the meanings of *Reproduced* and *Replicated* after 14 May 2020 (following NISO RP-31-2021). Papers badged before then use the opposite meanings. Check the badge era before interpreting these words.

## Exact match is never required

ACM, the SIGMOD Availability and Reproducibility Initiative (ARI) and ETAPS/EAPLS all require only agreement within a tolerance that does not change the paper's main claims ("similar behaviour"). Demanding bit-exact reproduction is wrong advice.

## Archival hosting

- USENIX-family *Artifacts Available* explicitly rejects GitHub or personal sites for the permanent copy: it must be Zenodo, FigShare or Dryad, with a version-specific DOI.
- Zenodo gives a **concept DOI** (always points to the latest version) and a **version DOI** (one fixed release). CFAs want a version DOI for the final; a concept DOI is usually fine during evaluation.
- Software Heritage gives content-based identifiers (SWHIDs, `swh:1:...`), standardized as ISO/IEC 18670 in 2025. DOIs and SWHIDs complement each other.

## Venue snapshots (illustrative; re-verify the current cycle)

| Venue (cycle) | What to expect |
|---|---|
| OSDI '26 | Evaluating only *Artifacts Available* this cycle; Zenodo DOI encouraged. Shows offerings change year to year. |
| SOSP 2026 | Cooperative, single-blind: register, submit, "kick the tires", main evaluation, final Zenodo deposit with DOI. Artifacts with all badges eligible for a Distinguished Artifact award. |
| USENIX Security 2026 | Phase 1 *Artifacts Available* mandatory, permanent hosting (Zenodo/FigShare/Dryad, not GitHub) with a version DOI. Phase 2 optional: Functional + Reproduced via an artifact appendix of up to 3 pages. |
| SIGMOD ARI | Optional and after acceptance (separate call). Awards Available, Evaluated–Reusable, Results Reproduced; "similar behaviour" suffices. |
| ETAPS / EAPLS | Same three-family structure, based on the ACM recommendations. |

## Checklists that can cause desk rejection

- **NeurIPS Paper Checklist**: mandatory, 16 sections (claims, limitations, theory, reproducibility, open data and code, experimental setting, statistical significance, compute, ethics, broader impacts, safeguards, licences, assets, human subjects, IRB, LLM use). Each answer Yes/No/NA with a 1–2 sentence justification. A missing checklist means desk rejection, but an honest "no" with justification is never grounds for rejection: answer accurately, don't game every box to "yes".
- **NeurIPS code policy**: code not mandatory unless code is the contribution (e.g. a benchmark), but a reasonable route to reproduction is required. Review-phase code must be anonymized in one ZIP under 100 MB.
- **ML Code Completeness Checklist** (Papers with Code; used by NeurIPS): (1) dependency spec; (2) training code; (3) evaluation code; (4) pretrained models; (5) README with a results table and the exact command for each number.
- **ACL Rolling Review "Responsible NLP" checklist**: mandatory; sections on limitations and risks (limitations compulsory), artifacts (licence, use, personal data), computational experiments (parameters, total compute, infrastructure, hyperparameter search, error bars), annotators, and AI-assistant disclosure. Incomplete or misleading filings are desk-rejected.
- **CVPR 2026**: code strongly encouraged as supplementary material; a mandatory Compute Reporting Form.

## Anonymized artifacts for double-blind review

- Anonymous GitHub (anonymous.4open.science) mirrors a repository and scrubs the owner name and listed identifying terms. Alternatively, submit an anonymized ZIP as supplementary material.
- Anonymization must cover code comments, commit history, config files, LICENSE/AUTHORS files and any embedded emails or URLs, not just the README.
