# Note quality checks

## Equation quality

Lesson learned from a real mistake (a note on DreamerV1): an equation must not only be present, it must be **correct**.

### Five errors to check in every equation

| # | Error type | Example | How to check |
|---|---|---|---|
| 1 | **Variable clash** | $v(s_\tau) = \sum_\tau r_\tau$ ($\tau$ is both a free variable and the summation index) | Bound (summed or integrated over) and free variables must have different names |
| 2 | **Equation and text disagree** | The text says "stop-gradient" but the equation has no $\operatorname{sg}(\cdot)$ | Every mathematical property described in words must appear in the equation |
| 3 | **Inconsistent notation** | The text uses $p$ for the posterior, the equation uses $q$ | Use the paper's own notation throughout |
| 4 | **Wrong limits or indices** | $\sum_{n=1}^{H}$ written as $\sum_{n=1}^{H-1}$ | Compare symbol by symbol with the paper |
| 5 | **Missing operator** | $\mathbb{E}$, $\nabla$ or stop-gradient left out | Confirm every operator is present |

### Rendering rules (Obsidian / MathJax-style renderers)

1. Split lines longer than about 80 characters into an `aligned` block.
2. Leave a blank line before and after every `$$` block, or it may not render.
3. Safe commands: `\operatorname{}`, `\text{}`, `\begin{aligned}`, `\underbrace{}`.
4. Prefer `\Big`, `\bigg` over `\left`/`\right` for nested brackets.

### Equation self-check

- [ ] Variable names consistent with the context, no clashes?
- [ ] Properties described in the text shown in the equation?
- [ ] Summation and integration limits match the paper?
- [ ] Long equations split?
- [ ] Blank lines around every `$$`?

## Tables

Extract **all** tables, keeping every row and column:

```markdown
### Table X: {Original caption}

| Method | Metric1 | Metric2 |
|--------|---------|---------|
| Baseline | 45.2 | 78.3 |
| **Ours** | **52.1** | **85.6** |

**Interpretation**: {key finding and evaluation limits}
```

## Figures

Every figure in the paper must appear in the note; none may be skipped. Also check the project page for extra images (e.g. a pre-training pipeline or ablation visualizations).

Each figure has:
1. **Heading**: `### Figure X: Original English caption`
2. **Image**: a verified external link (arXiv HTML, project page, GitHub) if available; otherwise a description and "image not embedded".
3. **Explanation**: what the figure shows and what claim it supports.

## Completeness self-check (zero omissions)

Figures:
- [ ] How many figures does the paper have? Are all in the note?
- [ ] Does each image link point to the right figure (matched by caption, not by `x1.png` number)?
- [ ] Any extra images on the project page added?

Equations:
- [ ] How many equations does the paper have? Are all in the note?
- [ ] Variables consistent, no clashes?
- [ ] Long equations split?

Tables:
- [ ] How many tables does the paper have? Are all in the note, with every row?

## Concept categories (suggested topic folders)

Classify a concept or paper by its **main contribution**, not by a technique it uses. Use the student's existing folder names if they have any.

| Folder | What goes there | Examples |
|---|---|---|
| 1-Generative models | Diffusion, GANs, VAEs, flows, generation methods | DMD, DPM-Solver, SDE, NFE, Score Distillation |
| 2-Reinforcement learning | RL algorithms, policy optimization, value functions, rewards | Actor-Critic, PPO, MBRL, CRL, DrQv2, DAPG |
| 3-Robot policies | Manipulation policies, grasping, dexterous hands, imitation learning, VLA (vision-language-action) | HOI, DexRep, UniDexGrasp, Diffusion Policy |
| 4-Legged locomotion | Quadrupeds, bipeds, locomotion | CPG, Raibert Controller |
| 5-Navigation and localization | SLAM, path planning, navigation | NAVSIM, VPR |
| 6-3D vision | NeRF, 3D Gaussian Splatting, point clouds, depth, stereo | Epipolar Geometry, 4DGS |
| 7-Planning and control | Control theory, optimizers, MPC, PID | PID, SMC, ILC, OSQP, CVXPY, SNOPT |
| 8-Simulators | Simulation platforms, physics engines | IsaacLab, MuJoCo |
| 9-Drones | UAVs, flight control | PX4 |
| 10-Datasets | Datasets and benchmarks | ImageNet, YCB, BridgeV2, FFHQ |
| 11-Deep learning basics | General DL techniques, architecture parts, training tricks | GMM, EMA, MoE, GAT, Transformer, Teacher Forcing |
| 12-Physical simulation | Physical models, biomechanics simulation | OpenSim, SCONE, FEM |
| 13-Robot hardware | Sensors, actuators, robot platforms | Tendon Drive, Tactile Sensor |
| 14-Safety and robustness | Adversarial attacks, safety constraints | CBF, Adversarial |
| 15-Web agents | Web interaction, browser automation | WebAgent |
| 16-Human motion | Human pose, motion generation, motion capture | ViTPose, SMPL, Motion Capture |
| 0-Unsorted | Only when it truly cannot be judged | — |

Classification examples:

| Paper | Wrong | Right | Why |
|---|---|---|---|
| A VLA policy built with flow matching | Flow matching | Robot policies (VLA) | The core is a robot policy |
| SLAM built with 3D Gaussian Splatting | 3DGS | SLAM | The goal is localization and mapping |
| DepthAnything | Deep learning | Depth estimation | It targets a specific task |
