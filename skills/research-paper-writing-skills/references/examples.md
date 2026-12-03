# Sentence patterns and annotated examples

Reuse the sentence logic, not the exact wording. The short example sentences below are paraphrased from well-known computer vision papers that the original example bank used (e.g. Neural Body, Deep Snake, ManhattanSDF, PVNet-style pose estimation); fill the brackets with your own content.

## Abstract

**Version 1 (Challenge → Contribution)**
1. `[Task sentence].`
2. `However, previous methods suffer from [technical challenge].`
3. `To solve this challenge, we propose [contribution name].`
4. `[One more contribution sentence if needed].`
5. `This contribution brings [technical benefit].`
6. `Experiments show [main result].`

**Version 2 (Challenge → Insight → Contribution)**, illustrated with a sparse-view human rendering paper:
1. Task: "This paper addresses novel view synthesis of a human performer from a very sparse set of camera views."
2. Challenge: learning implicit 3D representations works with dense views but becomes ill-posed when views are highly sparse.
3. Insight: "Our key idea is to integrate observations over video frames."
4. Contribution: a body representation whose per-frame neural representations share one set of latent codes anchored to a deformable mesh.
5. Benefit: observations across frames are naturally integrated, and the mesh gives geometric guidance for learning.
6. `Experiments show [main result].`

**Version 3 (multiple contributions, each with its advantage)**, illustrated with a contour-based segmentation paper:
1. Task: a contour-based approach for real-time instance segmentation.
2. Contrast: unlike methods that directly regress boundary-point coordinates from the image…
3. Contribution + advantage: a network iteratively deforms an initial contour to match the boundary, a learning-based version of classic "snake" algorithms.
4. Contribution + advantage: circular convolution for features on the contour, which exploits its cycle-graph structure better than generic graph convolution.
5. Contribution + advantage: a two-stage pipeline (contour proposal, then deformation) that tolerates localisation errors.
6. `Experiments show [main result].`

## Introduction openings

- Task then application: `[Task] targets at recovering/estimating [output] from [input].` → `[Task] has a variety of applications such as [A], [B] and [C].` (e.g. object pose estimation recovers an object's orientation and translation from a single image; applications include augmented reality, autonomous driving and robotic manipulation.)
- Application first: `[Task] has a variety of applications such as [A], [B] and [C].`
- General to specific: `[General task] has a variety of applications such as …` → `This paper focuses on the specific setting of [output] from [input].`
- Open with the challenge: `[Importance sentence].` → `Given input …, previous methods usually …` → `Although they work in many cases, they fail at … because …` (e.g. multi-view stereo reconstruction works in most cases but struggles on low-texture regions such as floors and walls, because stereo matching is unreliable there.)

## Technical-challenge chains

**Existing task**
1. `This problem is particularly challenging due to [reason], [reason] and [reason].`
2. `To overcome these challenges, traditional methods [how they work]. However, they [limitation].` (e.g. hand-crafted features are not robust to image variation and clutter.)
3. `Recently, [methods] [how they work]. However, they [limitation], because [technical reason].` (e.g. end-to-end networks may not learn representations that generalise.)
4. `To overcome this, [methods] [how they work]. However, they [limitation], because [technical reason].` (e.g. keypoint-based two-stage methods fail on occluded or truncated objects because some keypoints are invisible.) ← this must be the challenge you solve.

**Insight backed by classical work**
1. `[Methods] [how they work]. However, they [limitation], because [reason].`
2. `To overcome this problem, a typical approach is [insight], which has long been explored in the literature.` (e.g. the Manhattan-world planar assumption for indoor scenes; contour-based "snakes" for segmentation.)
3. `However, they [limitation], because [reason].` (e.g. hand-crafted objectives get stuck in local optima.)
4. `Newer methods [how]. However, they still [limitation], because [reason].`

**Novel task**
1. `In this work, our goal is to [goal]. This problem is challenging for three reasons.`
2. `First, [point + why].` (e.g. only a single image is available, so the problem is highly under-constrained.)
3. `Second, [point + why].` (e.g. instances vary in pose and lighting, which are not annotated.)
4. `Finally, [point + why].` (e.g. the target is a distribution, not a single answer.)

## Pipeline paragraph

1. `In this paper, we propose a novel [framework/representation], named [name], for [task].`
2. `The basic idea is illustrated in Figure [n].`
3. `Our innovation is in [one-sentence key novelty].`
4. `Specifically, [how it works].`
5. `In contrast to previous methods, [advantage 1].`
6. `Another advantage of the proposed method is that [advantage 2].`

Two contributions: insert `However, [remaining challenge].` → `Specifically, [contribution 2].`
New module on an existing pipeline: `Inspired by previous methods, …` → `Our innovation is introducing …` → `We observe that …` → `Considering that …, we introduce …` → `In contrast to …, our module …`
Observation-driven: `Our innovation is …` → `We observe that …` → `Considering that …, we …` → `This leads to … and achieves …`

## Method

**Overview**
1. Setting: `Given [input], our task is to [output].`
2. Core contribution: `Inspired by [prior work], we [approach]. Our innovation is in [novelty].`
3. Figure pointer: `The overview of the proposed model is illustrated in Figure [n].`
4. Map: `We first describe [X] (Section 3.1). Then, Section 3.2 discusses [Y]. Finally, we introduce [Z] (Section 3.3).`

**Module paragraph starters**
- Motivation: `A remaining challenge is … because …`
- Data structure: `We represent … with …`
- Forward process: `Given [input], we first … then … finally …, which produces [output] used for …`
- Advantage: `Compared with previous methods, this design … because …`

**Annotated pattern (how a published method section splits its paragraphs)**
- Subsection 1 (structured latent codes): *design (data structure)*: what is built and where it is anchored → *technical advantage*: why anchoring to a deformable model lets observations from different frames be integrated.
- Subsection 2 (code diffusion): *motivation*: sparse codes interpolate to near-zero vectors at most 3D points → *design (forward process)*: build sparse volumes, run sparse convolutions, interpolate codes at query points, feed them to prediction networks.
- Subsection 3 (density and colour): *design (forward process)* for density → *design (data structure)* for colour inputs → *design (forward process)* for colour prediction.
- Subsection 4 (rendering): *design (forward process)*: sample points along each camera ray and integrate.

The same split works for an encoding module: motivation (what the encoding should improve), data structure (levels, table size, feature dimensions and how resolutions grow), forward process (scale the input, find surrounding grid vertices, look up features, interpolate, concatenate across levels, pass to the network), and the trade-off it controls (table size vs speed, memory and quality).

## Conclusion

1. `This paper addresses [problem] by proposing [method].`
2. `The key idea is [insight], which enables [benefit].`
3. `Experiments show [gains] across [datasets/settings].`
4. `A current limitation is [scope boundary], and extending to [future setting] is an important next step.`
