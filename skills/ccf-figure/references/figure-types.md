# Figure types: paper type × diagram structure

## 1 · Master table

| Paper type | Typical signals | Primary diagram | Secondary options | Visual focus |
|---|---|---|---|---|
| **A · Method** | new model / framework / loss / training strategy | Method overview / Model architecture | Layered pipeline, Contrastive method | core module hierarchy + information flow |
| **B · Mechanism** | ablation, probing, attention, module analysis | Mechanism zoom-in / Contrastive | Multi-panel, Ablation matrix | innovation mechanism + before/after contrast |
| **C · Benchmark** | new dataset / evaluation suite / leaderboard | Evaluation pipeline / Data construction | Multi-panel comparison, Taxonomy tree | task construction + metric aggregation |
| **D · Scaling law** | compute curves, performance trend, law fitting | Trend panel / Experimental matrix | Variable-relationship diagram | variable relationships + design implications |
| **E · Robot / embodied** | perception-action loop, manipulation, navigation | **Closed-loop feedback diagram** | System framework, State diagram | full sensing → planning → acting → feedback cycle |
| **F · AI for X** | medical AI, AI for science, smart manufacturing, cybersecurity | Cross-domain application framework | System architecture with domain labels | domain data + AI model + task + validation |
| **G · Survey** | literature taxonomy, roadmap, comparison | Taxonomy tree / Timeline / Comparison matrix | Multi-panel historical overview | coverage breadth + classification logic |

## 2 · The 11 diagram types

**1. Method overview.** For method papers showing the full pipeline from input to output. Multi-stage horizontal or vertical flow with labelled modules. Core innovation: accent-colour background and larger text; support modules: neutral grey; arrows directional, labelled with data type or format where useful; never give everything equal visual weight. Typical: most method papers (Transformer variants, diffusion models).

**2. System framework.** For end-to-end systems with several distinct components. Layered or hierarchical blocks. Group components by function with subtle background zones; interfaces as dashed lines or connectors; data storage as a cylinder or stacked cards. Typical: retrieval-augmented generation systems, multi-agent frameworks, production ML pipelines.

**3. Model architecture.** For neural networks where internal structure matters. Layer-by-layer vertical or modular block diagram. Encoders, decoders and attention heads as labelled blocks; skip connections and residuals as bypass arrows; dimension labels optional but encouraged for transformers. Typical: ViT and U-Net variants, LLM architecture papers.

**4. Mechanism diagram.** When a specific sub-mechanism (attention, routing, gating) is the key contribution. Zoom in on one module showing its internal operations step by step. Use a "magnifying glass" metaphor to show the zoom context; show the mechanism's input/output interface with the wider model; show operations (softmax, cross-attention) symbolically, not as full formulas. Typical: sparse attention, mixture-of-experts routing, new normalisation methods.

**5. Closed-loop feedback diagram.** For robots, embodied AI, RLHF, active learning: any system with cyclical feedback. Circular or elliptical flow: perceive → understand → plan → act → observe → repeat. **The loop must visually close.** Show the environment as a distinct external element (background zone); the agent as a central entity; each phase labelled and colour-coded.

**6. Multi-panel composite.** For papers with several distinct contributions, modalities or settings. 2×2, 3×1 or asymmetric grid. Each panel labelled (a), (b), (c); consistent palette and font sizes; thin borders or background zones rather than heavy frames; one panel visually dominant if there is a primary contribution.

**7. Experimental trend summary.** For scaling laws, empirical analysis, sensitivity studies. Trend-line panels, scatter plots or annotated curves. Axes labelled with units; inflection points or law boundaries annotated with callouts; multiple curves differ in line style **and** colour (so they survive black-and-white printing); summary conclusion as a text box or banner at the bottom.

**8. Evaluation pipeline.** For benchmark and evaluation papers. Sequence: data source → preprocessing → task construction → model input → model output → metric computation → result aggregation. Sample examples as small inline cards; metric formulas referenced symbolically.

**9. Contrastive method diagram.** When the paper contrasts its method with prior work. Left (prior) vs right (proposed), or top vs bottom. Same module notation on both sides for a fair comparison; problems in the prior method shown with warning marks or crossed-out elements; improvements with check marks or accent colour. Do not make the prior method look "wrong": it was state of the art in its time.

**10. Data construction pipeline.** For dataset and data-centric papers. Source → collection → filtering → annotation → quality control → final dataset. Volume numbers at each stage (only numbers the paper states); filtering criteria as diamond decision nodes; human annotation as person icons; final dataset statistics in a small table or badge.

**11. Cross-disciplinary application framework.** For medicine, climate, biology, chemistry, materials science + AI. Zones: domain data → AI model → specialist task → impact/validation. Domain data symbols must fit the field (MRI scans, molecular graphs, sensor readings); the AI component in the middle, clearly connected to domain inputs and outputs; validation with domain-appropriate metrics, not just accuracy/F1; application value as the final zone.

## 3 · Five common failure modes

1. **Abstract-only input.** The abstract summarises results, not structure; the figure becomes random boxes joined by arrows. Fix: get the method section, module descriptions or contribution bullets. Say: "I can start from the abstract, but the figure will be more accurate if you also give me the method section or describe the key modules and how they connect. Shall I go ahead with the abstract, or can you add more?"
2. **Vague style words.** "High-end", "sci-fi", "technological look" push image tools toward 3D renders, glow and dark cyberpunk backgrounds. Fix: name a venue and format instead, e.g. "IEEE TPAMI-style mechanism diagram: flat vector, white background, clean lines" or "NeurIPS-quality method overview: 2D, functional colour only, no decoration".
3. **Paper type not declared.** Method, evaluation and system papers have different visual logic; without a type the default is a generic left → centre → right flow. Fix: always state the type and include the matching Section B block.
4. **Information overload.** Top-venue figures are dense but have one clear storyline. Fix: ask "What is the one thing this figure must communicate?", build around that thread, demote support modules (smaller or grey), move extra detail to the caption or appendix. Capacity guide:

   | Figure size | Max primary modules | Max arrows |
   |---|---|---|
   | Single column | 5–7 | 6–10 |
   | Full page | 8–12 | 12–18 |

5. **Decoration overload.** Academic quality comes from order and restraint (precise structure, correct symbols, white space, unified colour logic), not gradients, shadows, glow or textures. Fix: enforce the flat-vector specification and add the negative constraint from the prompt template.

## 4 · Quick diagnosis flow

```
Paper content provided
        │
        ▼
Only an abstract? ── yes → ask for method / modules first
        │ no
        ▼
Classify paper type (A–G)
        │
        ▼
Select diagram structure (table above)
        │
        ▼
Draft layout (Mermaid / text) and assemble prompt:
  Section A + Section B block + paper content
        │
        ▼
Five-failure self-check
        │
        ▼
Deliver; on feedback: structural change → reselect structure,
cosmetic change → adjust prompt (max 3 rounds)
```
