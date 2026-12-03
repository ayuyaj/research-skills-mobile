# Notice

This skill is adapted from **Anti-Autoresearch** (`anti-autoresearch` orchestrator) by wanshuiyin — https://github.com/wanshuiyin/Anti-Autoresearch/tree/HEAD/workflows/anti-autoresearch
Source path `workflows/anti-autoresearch` at commit `af7f6d24372ba8be93d2c535d45145e649697e92`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Retitled "Paper Integrity Forensics" and rewritten for the Claude app with no installed tools. The pipeline (ingest, evidence ledger, auditors, advisory memos, refutation pass, rule-based adjudication, presentation), its six hard rules, observability levels, coverage gate and verdict rules are kept, carried out in the chat.
- Removed: arXiv download and `pdftotext` ingestion, the Python tools (`build_manifest.py`, `build_claim_ledger.py`, `check_numeric_consistency.py`, `check_presentation.py`, `check_stat_consistency.py`, `check_ai_style.py`, `adjudicate_findings.py`, `attach_refutation.py`, `select_primary_pdf.py`), JSON schemas and files, hashing, run traces, the re-entrancy probe, and cross-model reviewing through the Codex MCP server and DBLP MCP lookups. Auditors become separate in-chat passes; citations and novelty use optional web search.
- The sub-skills' checklists (not in the source folder) are represented by `references/auditor-checklists.md`: pattern IDs and the auditor-to-pattern assignment are taken from the orchestrator; the one-line pattern descriptions and the arithmetic-check procedures (GRIM, GRIMMER, variance bounds, test-statistic recomputation, delta and display-precision checks) were written for this adaptation from the pattern names and the orchestrator's description of its deterministic checks.
- Added plain-language framing for secondary school students and an explicit statement of what one-model, in-chat auditing cannot guarantee.
