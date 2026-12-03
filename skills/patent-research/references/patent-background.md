# Patent background

Load when the student needs concepts, search technique or strategy. US law is the baseline; other jurisdictions differ.

## Patentability criteria

| Criterion | US | Europe | Test |
|---|---|---|---|
| Novelty | 35 USC 102 | EPC Art. 54 | Does any single earlier reference disclose every element of the claim? If yes, not novel |
| Non-obviousness / inventive step | 35 USC 103 | EPC Art. 56 | Would a person of ordinary skill find it obvious? Most rejections are here, not on novelty |
| Utility / industrial applicability | 35 USC 101 | — | Useful for at least one specific purpose (US: low bar) / capable of industrial application |
| Subject-matter eligibility | 35 USC 101 | EPC Art. 52 | Not an abstract idea, law of nature or natural phenomenon (US); technical character (EU) |
| Enablement | 35 USC 112 | — | The description lets a skilled person make and use it without undue experimentation |
| Definiteness | 35 USC 112 | — | Claim wording makes the scope clear |

**US non-obviousness (Graham v. Deere factors):** scope and content of prior art; differences between claim and prior art; level of ordinary skill; secondary considerations (commercial success, long-felt need, unexpected results).
**European problem-solution approach:** identify the closest prior art; find the differences and their effect; define the objective technical problem; ask whether a skilled person would have solved it this way.
**US eligibility (Alice/Mayo two-step):** (1) is the claim directed to an abstract idea, law of nature or natural phenomenon? (2) if so, does it add "significantly more" (a specific implementation, an improvement to how a computer works, a real-world transformation)? Software claims usually pass only when they improve computer technology or solve a technical problem in a particular way, not by automating a known process. Europe is generally friendlier to software with technical character.

## Prior-art categories

Patents (granted and published applications); non-patent literature (papers, conference talks, theses, technical reports); commercial products sold before filing; public disclosures (talks, demos, blog posts, including the inventor's own); sales activity (offers for sale). Inventors most often miss non-patent prior art. Capture the disclosure date (must be before filing), the URL with an archived copy, and the exact page or section.

## Databases

Free: USPTO Patent Public Search (ppubs.uspto.gov), EPO Espacenet (worldwide.espacenet.com; largest worldwide collection), Google Patents (patents.google.com), WIPO PATENTSCOPE (patentscope.wipo.int), JPO J-PlatPat, CNIPA, Lens.org (patents plus scholarly works). Core set for most searches: Espacenet + Google Patents + USPTO, plus regional databases as needed. Paid tools (PatBase, Derwent, PatSnap, Orbit) exist for professionals.

## Classification

- **CPC** (Cooperative Patent Classification): used by USPTO and EPO; sections A–H and Y; e.g. H04L63/02 (network security).
- **IPC** (International Patent Classification): WIPO standard, used by JPO, CNIPA and others; similar but broader.
- Find classes with Espacenet's classification search, by noting the classes of the best keyword hits, or by browsing the CPC scheme. A class search finds art that a keyword search misses.

## Query syntax (varies by database)

- Boolean: `(A AND B) OR (A AND C)`, `A NOT B`, `"exact phrase"`, `term*` (truncation).
- Fields: `TI=` title, `AB=` abstract, `CL=` claims, `CPC=` class, `IN=` inventor, `AS=` assignee, `PD=` publication date.
- Examples: `TI=("neural network") AND CPC=G06N`; `(CL=("battery") AND CL=("solid state")) AND PD>=2020`.

## Systematic search process

1. Define what is claimed as new. 2. Keywords and synonyms (thesaurus, translations, inventor input). 3. Classes. 4. Broad search (about 100–500 hits per query). 5. Refine by date, class, jurisdiction. 6. Screen abstracts. 7. Read relevant documents fully, mapping claim by claim. 8. Walk citations backward and forward. 9. Non-patent search on the same concepts. 10. Document everything in the search log.

Pitfalls: keyword-only searches; one database; English only; recent only (old patents still bar patentability even if expired); no non-patent search; no log. AI search tools help with ideas but do not replace a systematic search; verify against the databases.

## Reading claims

- The **claims** define the legal protection; the rest of the patent supports them. The abstract cannot be used to interpret claims.
- **Independent** claims stand alone and are broadest; **dependent** claims add features ("the system of claim 1, wherein…").
- Types: method ("A method for X comprising: step a, step b"), system, apparatus, composition, use (not allowed everywhere).
- Structure: `[Preamble], comprising: [element 1]; [element 2]; and [element 3].` All elements must be present for literal infringement.
- "Comprising" = open (extra elements allowed, broader); "consisting of" = closed (narrower); "consisting essentially of" = open only to things that do not affect essential features.
- **Doctrine of equivalents:** an element that does substantially the same function, in substantially the same way, for substantially the same result can still infringe. "We use Y instead of X" is not automatically safe.

### Claim mapping matrix

| Claim element | Reference | Where (column/line or page) | Verdict |
|---|---|---|---|
| A | Smith 2018 | col 3:14–22 | Discloses |
| D | (none found) | | Novel |

One reference disclosing all elements → anticipated. Elements spread across references → possible obviousness combination.

## Landscape analysis

Dimensions: by owner (leaders, new entrants, exits, acquisitions); by technology cluster (CPC groups: crowded vs sparse); by recency (rising or falling filings); by geography; by claim type (hints at business model); by assignee transfers.

**White space candidates:** few patents in a relevant class; existing patents old (filed over 10 years ago, near expiry); narrow existing claims; weak prior art behind existing patents. White space is not always opportunity: there may be no market, it may be unpatentable, or older broad art may cover it. Check with market evidence.

**Patent strength signals:** claim breadth; prosecution history (many narrowing amendments = weaker); citations; family size; continuations; litigation history; sophistication of the owner.

**Visualisations:** filing timeline by assignee; bubble chart (year × citations, size = family); citation network; heatmap of class × assignee.

**Report structure:** executive summary (top 3 takeaways); market context; key players; technology subareas (hot/cold); white-space candidates; top risk patents; next steps.

Pitfalls: treating counts as importance; ignoring quality; ignoring pending applications and continuations; no market context; never refreshing.

## Freedom to operate (FTO)

| | Patentability | FTO |
|---|---|---|
| Question | Can I get a patent? | Can I make, use or sell my product without infringing? |
| Looks at | All prior art before filing | Only patents in force (usually up to 20 years from filing) in the countries where you sell |
| Output | Claims granted or not | Risk register and a legal opinion |

Process: (1) find candidate blocking patents (in force, competitors and patent assertion entities, every target country); (2) read each claim carefully (ordinary meaning, definitions in the description, narrowing during prosecution); (3) map every element to the product, including equivalents; (4) classify risk: high (likely infringes a valid claim), medium (design-around possible), low (product lacks key elements), cleared; (5) mitigations: design around, license, challenge validity (US inter partes review, post-grant review within 9 months, ex parte reexamination; EPO opposition within 9 months of grant), wait for expiry, leave the market, or accept risk with an opinion; (6) formal opinion from a patent attorney.

## Strategy and alternatives

- **New algorithm, should we patent?** Check eligibility first, then prior art, strategic value and cost (get quotes); often a trade secret is the better answer.
- **Trade secret vs patent:** secret lasts indefinitely, costs no filing fees and stays private, but is lost to independent invention or reverse engineering; a patent lasts up to 20 years, is published after 18 months and excludes everyone. Formulas and processes suit secrecy; products whose workings are visible suit patents.
- **Defensive publication:** publish so the idea becomes prior art and nobody can patent it.
- **Provisional application (US):** cheaper 12-month placeholder, no examination or claims needed, gives "patent pending"; use strategically.
- **By company stage:** pre-seed capture inventions and consider provisionals; seed/Series A strategic provisionals and key filings; later PCT international filings and continuations; mature companies manage, license and enforce portfolios.

Anti-patterns: keyword-only or USPTO-only searches; ignoring non-patent art; disclosing before filing; filing without a search; no FTO before launch; patenting everything; filing without a commercial reason.
