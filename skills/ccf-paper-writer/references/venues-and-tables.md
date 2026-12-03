# Venues and tables

## What every CCF-A reviewer looks for

1. **Contribution**: what new knowledge, capability, method, result or insight is added?
2. **Significance**: why should this venue's audience care now?
3. **Soundness**: are assumptions, derivations, implementation and experiments credible?
4. **Evidence**: does each major claim have an experiment, proof, analysis or study?
5. **Clarity**: can an expert reconstruct problem, method and evidence without guessing?
6. **Positioning**: are the strongest prior methods, baselines and limitations handled honestly?
7. **Reproducibility**: are datasets, metrics, protocols, hyperparameters and settings specified?

## CCF-A venue families (CCF 2026 list as seen when the original was written; re-check official pages)

| Family | Venues |
| --- | --- |
| Artificial intelligence | AAAI, NeurIPS, ACL, CVPR, ICCV, ICML, ICLR |
| Data, mining, retrieval | SIGMOD, SIGKDD, ICDE, SIGIR, VLDB |
| Architecture, parallel/distributed, storage | PPoPP, FAST, DAC, HPCA, MICRO, SC, ASPLOS, ISCA, ACM SIGOPS ATC, EuroSys, HPDC |
| Networks | SIGCOMM, MobiCom, INFOCOM, NSDI |
| Security | CCS, EUROCRYPT, IEEE S&P, CRYPTO, USENIX Security, NDSS |
| Software, systems, programming languages | PLDI, POPL, FSE, SOSP, OOPSLA, ASE, ICSE, ISSTA, OSDI, FM |
| Theory | STOC, SODA, CAV, FOCS, LICS |
| Graphics and multimedia | ACM MM, SIGGRAPH, IEEE VR, IEEE VIS |
| HCI and ubiquitous computing | CSCW, CHI, UbiComp, UIST |
| Interdisciplinary | WWW, RTSS |

## Writing emphasis by family

**AI, ML, CV, NLP**: state the core challenge and contribution early (reviewers shouldn't wait until the Method); connect insight to mechanism and to the actual evidence; for vision and multimodal work, figures and qualitative results are primary evidence; for NLP, clarify task and data assumptions, annotation quality, evaluation validity and ethics; for ML, separate empirical from conceptual, theoretical or algorithmic novelty. Typical questions: new enough? gains meaningful across settings? fair, recent comparisons? enough ablations? scales and generalises? limitations acknowledged?

**Data, mining, retrieval**: make the setting concrete (workload, data scale, query or user scenario, deployment constraint); show effectiveness and efficiency when both matter; describe indexes, structures and pipelines reproducibly; match workload scale to the claim.

**Systems, architecture, networks, storage**: start from a real bottleneck or constraint; state design goals before the design; explain trade-offs with simple alternatives without assuming they fail; give implementation detail, overheads, failure modes and operating limits.

**Security and cryptography**: define threat model, attacker capability, defender assumptions and scope before claims; attacks show real-world impact and responsible disclosure; defences cover guarantees, bypasses, false positives/negatives; crypto prioritises definitions, proof structure, assumptions and readable theorems.

**Software engineering, PL, formal methods**: define the program, property, language or tool problem precisely; empirical work describes datasets, tasks, baselines, metrics and threats to validity; formal work gives an intuitive proof roadmap before dense formalism; make soundness, completeness, scalability and usability trade-offs explicit.

**HCI, CSCW, ubiquitous computing**: state the human problem, population, context and design goal before system details; link research questions to study design; report participants, procedure, measures, analysis, limitations and ethics; for qualitative work explain coding, themes, triangulation and reflexivity.

**Graphics, visualisation, multimedia**: make the visual or perceptual improvement inspectable with high-quality figures; combine metrics with qualitative examples and user or perceptual studies.

**Theory**: state problem, model, assumptions and result precisely; theorem contributions early, intuition before proof; explain why the result is hard or surprising; relate to known bounds, barriers and open problems.

Venue plan (internal unless asked):

```text
Target venue:
Venue family:
Audience expectation:
Likely reviewer questions:
Contribution type:
Evidence package:
Risk points:
Writing priorities:
```

## LaTeX table style

Venue rules and the student's existing style come first. Defaults:

1. No vertical rules; use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`, `\cmidrule(lr){2-4}` for partial rules).
2. Consistent precision for comparable numbers, as supported by the source; never round away meaningful differences or small values.
3. Each table has one clear purpose; related comparisons may share grouped columns.
4. Caption: what is shown, the setting, and the takeaway only if results support it. "Results." is too weak.
5. Alignment: `l` for text, `c` for symbols/maths, `r` for numbers.
6. Bold the real best per column (or underline second best), one convention only; never highlight unknown cells.
7. Standard deviations as `27.3 $\pm$ 0.2`; percentages with `\%`.
8. Too wide: shorten or wrap headers (`\newcolumntype{P}[1]{>{\raggedright\arraybackslash}p{#1}}`), adjust widths, or use `table*` in two-column layouts; shrink font only if allowed and still readable.
9. Placement `[t]` for most tables.

```latex
\newcommand{\emptycell}{\textemdash} % once, in the preamble
\begin{table}[t]
  \centering
  \caption{Translation quality (BLEU) on the test set.}
  \label{tab:example}
  \begin{tabular}{l r}
    \toprule
    Model & BLEU \\
    \midrule
    Baseline A & \emptycell \\
    Ours       & \emptycell \\
    \bottomrule
  \end{tabular}
\end{table}
```

Table note under the body:

```latex
\bottomrule
\multicolumn{2}{p{0.9\columnwidth}}{\small \textit{Note:} Single-model results. Bold marks the best in each column.}
\end{tabular}
```
