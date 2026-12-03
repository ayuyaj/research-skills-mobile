# Badges, Venue Rules and Archival Hosting

Planning notes only. What a venue offers changes every year: always check the current Call for Artifacts (CFA), and prefer the acceptance email's instructions over anything here. The artifact track is usually a separate process after paper acceptance, with its own deadline weeks later.

## ACM Artifact Review and Badging v1.1

Policy page: ACM "Artifact Review and Badging – Current"; terms history: ACM "badging terms" page.

Three independent families; a paper can earn any subset.

1. **Artifacts Available**: on a public **archival** repository with a DOI or persistent identifier (not a personal or GitHub URL). Independent of evaluation.
   - Bar: deposit to Zenodo, FigShare or Dryad (version DOI) or Software Heritage (SWHID). Use a version DOI for the final; a concept DOI only during evaluation.
2. **Artifacts Evaluated**:
   - *Functional*: documented, consistent, complete, runnable, with evidence of verification. Can be reviewed privately; public availability not required.
   - *Reusable* (higher; includes Functional): also well structured and documented so others can reuse or repurpose it beyond the paper.
3. **Results Validated**:
   - *Reproduced*: main results obtained by a different team **using** (at least partly) the authors' artifacts.
   - *Replicated*: main results obtained by a different team **without** them.
   - Exact match never required: agreement within a tolerance that doesn't change the main claims.

### The era swap

ACM swapped *Reproduced* and *Replicated* on 14 May 2020 (v1.0 to v1.1), on NISO's advice, to match NISO RP-31-2021.

| Era | Reproduced means | Replicated means |
|---|---|---|
| After 14 May 2020 (current) | different team, **with** the artifacts | different team, **without** them |
| Up to 14 May 2020 (v1.0) | different team, **without** the artifacts | different team, **with** them |

### Aligned taxonomies

- **ETAPS / EAPLS** (programming languages and verification): same three families, explicitly based on ACM's.
- **SIGMOD ARI**: awards Available, Evaluated–Reusable and Results Reproduced.

## Venue snapshots (re-verify)

| Venue | Notes |
|---|---|
| USENIX Security 2026 | Same 3 badges. Phase 1 *Artifacts Available* mandatory: Zenodo, FigShare or Dryad (not GitHub or personal sites) with a version-specific DOI. Phase 2 optional: Functional + Reproduced via an artifact appendix PDF of at most 3 pages (hardware/software/config, major claims, per-claim reproduction procedure and comparison method). Concept DOI allowed during evaluation. |
| OSDI '26 | Evaluates only *Artifacts Available* this cycle (OSDI '25 offered all three). Zenodo DOI encouraged. Artifact submission around 8 May 2026, decisions around 1 June 2026. |
| SOSP 2026 | Cooperative, single-blind. Register, submit, "kick the tires", main evaluation, final Zenodo deposit with DOI, badges added to the camera-ready. Artifacts with all badges eligible for a Distinguished Artifact award. |
| SIGMOD ARI | Optional, after acceptance (separate call). Submit prototype/source and build environment, input data or generator, experiment scripts, and graph-generation scripts. "Reproducible" = recreate data and graphs with similar behaviour. Up to 3 Best Artifact awards a year. |
| NeurIPS 2026 | Code not mandatory unless code is the contribution, but the Paper Checklist and a reasonable reproduction route are. Review-phase code as one anonymized ZIP under 100 MB; de-anonymize at camera-ready. |
| ETAPS | ACM-aligned three families; reproduction within tolerance. |

## Checklists (asymmetric failure mode)

- **NeurIPS Paper Checklist**: mandatory, 16 sections, each Yes/No/NA with a 1–2 sentence justification (even for NA). Missing checklist = desk reject; an honest "no" or "n/a" with justification is never grounds for rejection. Not counted in the page limit.
- **NeurIPS Code Submission Policy**: code optional ("no, proprietary" acceptable) unless it is the contribution, e.g. a benchmark.
- **ML Code Completeness Checklist** (Papers with Code): (1) dependency spec; (2) training code; (3) evaluation code; (4) pre-trained models or a documented way to get them; (5) README with a results table and the exact command for each result.
- **ACL Rolling Review "Responsible NLP Research" checklist**: mandatory, 5 sections: A limitations and risks (a limitations section is compulsory); B scientific artifacts (licence, intended use, personal or offensive data, dataset statistics and splits); C computational experiments (parameters, total compute, infrastructure, hyperparameter search, error bars); D human annotators; E AI assistants. Since December 2024, incorrect, incomplete or misleading filings are desk-rejected.
- **CVPR 2026**: code encouraged as supplementary material (reviewers may check it); a mandatory Compute Reporting Form.

Honest is safe; inflated is dangerous.

## Archival hosting

A GitHub, GitLab or Bitbucket URL can change or vanish, so it is not archival.

### Zenodo (extrinsic DOI)

- **Concept DOI**: always resolves to the latest version.
- **Version DOI**: points to one fixed release.
- Committees want a **version DOI for the final** so they evaluate exactly what is published; a concept DOI is fine during evaluation.
- With the Zenodo–GitHub integration switched on, publishing a GitHub *release* deposits a snapshot and creates a version DOI automatically.

### Software Heritage (intrinsic SWHID)

A content-based identifier (`swh:1:dir:...`, `swh:1:rev:...`) computed from the files themselves, resolvable without a registry and able to pin an exact file, folder or revision. Standardized as ISO/IEC 18670 on 23 April 2025. Use Software Heritage's "save reference research software" page to archive a public repository.

DOI and SWHID complement each other: a DOI gives citability and a landing page; a SWHID gives tamper-evident content. CITATION.cff or codemeta.json make both emit correct citation metadata.

| Need | Use |
|---|---|
| Citable DOI, landing page, large files (up to 50 GB), versioned releases | Zenodo |
| Tamper-evident pin of exact source content | Software Heritage SWHID |
| Datasets | Dryad, FigShare, Zenodo |
| Both citability and content integrity | Zenodo version DOI + SWHID |

## Anonymizing a review-phase artifact

Leaks to scrub:

- **Git history**: a `.git` folder exposes names, emails and the original remote. Ship a ZIP without it, or use Anonymous GitHub.
- **Names, emails, institutional paths** in the README, file headers, docstrings, copyright lines and package author fields.
- **Identifying URLs**: personal GitHub or lab pages, internal project names.
- **PDF and appendix metadata**, acknowledgements, funding or grant numbers, first-person self-citations.

**Anonymous GitHub** (anonymous.4open.science) mirrors a repository, scrubs the owner and repository name plus every term you list across file names and contents, refreshes when you push, and can produce a local anonymized ZIP. It removes only the terms you give it plus the obvious repository identity.

At camera-ready: restore the real authors, repository URL, acknowledgements and metadata; deposit the final version with a version DOI (and optionally a SWHID); put the identifier in the paper and README.
