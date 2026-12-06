---
title: DINO-WM
type: entity
subtype: model
created: 2026-05-07
updated: 2026-12-05
sources: 48
tags: [dino-wm, dinov2, world-model, jepa-adjacent, lecun, pinto, nyu, meta-fair]
---

**DINO-WM** — "World Models on Pre-trained Visual Features enable Zero-shot Planning." From [FAIR](meta-fair.md) (LeCun) and NYU (Lerrel Pinto), introduced in [Zhou et al. (Nov 2024)](../sources/dino-wm-paper.md). Models visual dynamics in **DINOv2 patch-feature space** with a frozen pretrained encoder + learned predictor — JEPA-adjacent (predicts in latent space) but **not strictly JEPA** (encoder frozen, not co-trained).

## Approach
- Frozen DINOv2 encoder produces patch features.
- Learned dynamics model predicts next-step features given action.
- **Zero-shot planning** via action-sequence optimization against observational goals.
- "Without expert demonstrations, reward modeling, or pre-learned inverse models" (paper abstract).

## Environments
Six core environments per the project page (https://dino-wm.github.io/):

- **PushT** — 2D pushing benchmark.
- **Wall** — navigation in walled environments.
- **PointMaze** — point-mass maze navigation.
- **Rope** — deformable rope manipulation.
- **Granular** — multi-particle / granular media.
- **Reacher** — joint-space reaching.

Plus eval variants: **WallRandom, PushObj, GranularRandom, DM Control Reacher**, and **CLEVRER** (unconditioned world modeling).

> [!note] Physics engine
> Secondary research identifies underlying physics as **[MuJoCo](mujoco.md) 2.1**. Project page does not state this; treat as wiki-internal claim until confirmed against paper body.

## The base model for the gradient-based-planning line

Two 2026 papers use DINO-WM as their starting point and their baseline, which makes its planning numbers the wiki's reference point for [gradient-based planning vs CEM](../concepts/world-models/gradient-based-planning.md).

**[Closing the Train-Test Gap](../sources/train-test-gap-world-models-paper.md)** picks it "for its strong performance with CEM," and reports the gap that motivates everything: on PushT / PointMaze / Wall, DINO-WM scores **38 / 12 / 2** with plain gradient descent and **78 / 90 / 74** with CEM. Gradient-based planning through DINO-WM barely works. Their finetuning (Adversarial World Modeling + MPC + Adam) takes it to **92 / 94 / 94**, matching DINO-WM's CEM at ~10% of the compute.

**[Temporal Straightening](../sources/temporal-straightening-paper.md)** reports DINO-WM's spatial-feature configuration (DINOv2 patch, 14×14×384) at **52.67 / 35.33 / 40.83 / 56.00** open-loop across Wall / UMaze / PM-Medium / PushT, and takes it to **90.67 / 94.00 / 82.67 / 77.33** with a trained 14×14×8 projector plus a curvature regularizer.

> [!warning] A failed reproduction of one DINO-WM number, reported
> *"We could not reproduce the Wall environment open-loop CEM success rate reported in DINO-WM (74%)"* ([train-test-gap paper](../sources/train-test-gap-world-models-paper.md)). Recorded here rather than buried — the wiki's [robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md) page collects exactly this, and papers rarely flag a failed reproduction of the baseline they build on.

> [!note] What both papers imply about frozen DINOv2 features
> Neither treats DINO-WM's representation as adequate. One says its **training distribution** doesn't cover where a planner goes; the other says its **geometry is too curved** for Euclidean goal distance to mean anything. Temporal Straightening puts it bluntly: pretrained visual encoders "are not tailored to planning and contain information irrelevant — or even detrimental — to planning." Set against [Patch Policy](patch-policy.md)'s finding that DINOv2 is among the *best* frozen backbones for behavior cloning, the resolution is that **good features for imitation and good features for planning are different objects.**

## Why it matters
- **Lightweight-sim JEPA-adjacent baseline.** Cited as a baseline in both [LeWM](../sources/leworldmodel-paper.md) and [JEPA-WMs (Terver et al.)](../sources/jepa-wms-paper.md) — meaning DINO-WM is the comparison every later JEPA-style robotics paper has to beat.
- **Different design point from LeWM.** DINO-WM uses a frozen pretrained DINOv2 encoder; LeWM trains the encoder end-to-end with SIGReg. The two stake out the "frozen pretrained" vs "end-to-end" axis of the JEPA-style world-model design space.
- **Beaten by JEPA-WMs on every evaluated env** ([Terver et al., TMLR 05/2026](../sources/jepa-wms-paper.md), Table 2): Maze 83.9 vs 81.6, Wall **78.8 vs 64.1**, Push-T 70.2 vs 66.0, MW-R **58.2 vs 44.8**, MW-RW 41.6 vs 35.1, Rc-R 25.4 vs 19.1, Rc-Pl 30.7 vs 21.7, DROID 48.2 vs 39.4. The JEPA-WMs recipe (AdaLN+RoPE predictor + 2-step rollout + proprioception + CEM-L₂ planner; DINOv3-L for photorealistic envs) is the **first published systematic improvement** on the DINO-WM baseline.

## Related
- [Joint-Embedding Predictive Architecture](../concepts/world-models/jepa.md) — JEPA-adjacent architecture.
- [Learned latent space](../concepts/world-models/latent-space.md) — DINO-WM models dynamics in *frozen DINOv2 patch-feature space*; the latent is inherited, not learned.
- [DINO-world](dino-world.md) — sibling DINOv2-feature world-model line from FAIR (Baldassarre et al. 2025).
- [LeWorldModel](leworldmodel.md) — end-to-end JEPA contrast.
- [V-JEPA 2](v-jepa-2.md) — full JEPA contrast.
- [Meta FAIR](meta-fair.md) — co-affiliation.
- [MuJoCo](mujoco.md) — likely physics backend.

## Mentioned in

> [!note] Curated list — **46** source pages link here; the ones below are those that shaped this page.

- [DINO-WM Paper](../sources/dino-wm-paper.md)
- [LeWorldModel Paper](../sources/leworldmodel-paper.md) — cites DINO-WM as baseline
- [LeWorldModel GitHub](../sources/lewm-github.md) — DINO-WM listed as baseline
- [JEPA-WMs Paper](../sources/jepa-wms-paper.md) — cites DINO-WM as baseline
- [DINO-world Paper](../sources/dino-world-paper.md) — sibling DINOv2-feature world-model line
- [VLA-JEPA Paper](../sources/vla-jepa-paper.md) — DINO-WM as comparator
- [HWM — Hierarchical Planning with Latent World Models](../sources/hwm-paper.md) — DINO-WM is the **Push-T base** that HWM's two-level planning wraps (17%→61% at d=75)
- [stable-worldmodel paper (Maes et al., 2026)](../sources/stable-worldmodel-paper.md) — implemented as a baseline in the `swm` platform; benchmarked under controlled visual/physical perturbation (quadratic decay under distractors).
- [WorldDP paper (Goswami et al., 2026)](../sources/worlddp-paper.md) — DINO-WM as a baseline (its raw-DINOv2-patch state is exactly what WorldDP's object-centric encoding is argued to improve on); single-stage, scores 0 on multi-stage tasks.
- [Sensorimotor World Models paper (Ivashkov et al., 2026)](../sources/sensorimotor-world-models-paper.md) — DINO-WM cited as the "freeze the encoder" point in the anti-collapse design space.
- [Robot Self-Improvement via Human-Video Dynamics Models](../sources/robot-self-improvement-human-video-dynamics-paper.md) — cites DINO-WM for the world-state design; DINOv3 tokens plus TAPIP3D point flows beat either alone and beat a video-model latent.
- [RoboJEPA paper](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — cites DINO-WM's ~20M predictor as the small end of the latent-planning lineage that RoboJEPA scales to 8B.
- [AD-E2E-JEPA paper](../sources/ad-e2e-jepa-autonomous-driving-paper.md) — retrained on NAVSIM driving: 68.3 EPDMS at 91.8 s per scene (100-scene subset).

## A caution from the 2026 probe studies

DINO-WM builds its world model on a **frozen image-SSL encoder**. Under a shared inverse-dynamics probe, that class of encoder is the weakest measured: Web-DINO reaches only **0.16** action R² and SigLIP 2 **0.17**, clustered with pixel-reconstruction encoders and far below video-pretrained backbones (V-JEPA 2 at 0.85, VideoMAE at 0.75). A λ sweep across five orders of magnitude leaves them in a 0.1-wide band — "the limitation is representational rather than optimization-related," and image-SSL encoders produce **negative rotation R²** even after action supervision ([action-relevant latents](../sources/action-relevant-latents-paper.md)).

> [!warning] Contradiction — the second study disagrees
> [Reconstruction or Semantics?](../sources/latent-space-robotic-world-models-paper.md) evaluates Web-DINO as the latent space of a diffusion world model on real Bridge V2 data and finds it **strong**: IDM Pearson r = 0.820 against V-JEPA 2.1's 0.829, best encoder-latent success-classifier accuracy (0.906), and comfortably ahead of every reconstruction encoder. It groups Web-DINO *with* V-JEPA as "semantic."
>
> So the two 2026 studies disagree precisely about whether DINO-class frozen features are an adequate control substrate. Candidate explanations — Pearson r vs R², spatial patch latents vs mean-pooled features, real vs simulated data, aggregate vs per-DoF — are laid out in the [source page](../sources/latent-space-robotic-world-models-paper.md#contradiction-with-the-snu-probe-study). Unresolved, and it is the single most consequential open question for this page's design choice.

> [!note] What this does and doesn't say
> It does **not** say DINO-WM plans badly — DINO-WM's own results beat DreamerV3 and TD-MPC2 on goal-conditioned planning, and the probe measures representation quality, not closed-loop success. What it says is that the *encoder choice* is a measurable constraint, and that "frozen DINOv2 features" and "V-JEPA latent prediction" are not interchangeable substrates even though the wiki files both under [JEPA](../concepts/world-models/jepa.md)-adjacent. The paper is explicit: "the data does not support grouping V-JEPA with image-only semantic SSL methods."

## Mentioned in (additional)
- [OpTTA](../sources/optta-paper.md) — one of three base models; frozen DINOv2 encoder, so predictor-only adaptation; the planning term is costly at its latent size (2.3 s/replan).
- [Content–Geometry Tradeoff](../sources/content-geometry-tradeoff-paper.md) — planner protocol and PushT data reused.

- [What Makes Video World Model Latents Action-Relevant](../sources/action-relevant-latents-paper.md)
- [Reconstruction or Semantics?](../sources/latent-space-robotic-world-models-paper.md) — the counter-evidence: Web-DINO latents nearly match V-JEPA as a world-model substrate.
- [Closing the Train-Test Gap in World Models for Gradient-Based Planning](../sources/train-test-gap-world-models-paper.md) — base model and baseline; the GD-vs-CEM gap quantified.
- [Temporal Straightening for Latent Planning](../sources/temporal-straightening-paper.md) — base model and baseline; its latent trajectories are the "highly curved" case.
- [Scaling Language-Free Visual Representation Learning](../sources/webssl-paper.md) — **the Web-DINO primary.** Web-DINO is the DINO member of [Web-SSL](webssl.md), the family [Patch Policy](patch-policy.md) recommends as the best frozen *policy* backbone — so the contradiction above is one encoder measured for three different jobs.
- [LeHami](../sources/lehami-symplectic-latent-dynamics-paper.md) — DINO-LeHami beats DINO-WM on a frozen DINOv2 encoder (pendulum).
- [Toso et al.](../sources/preserving-unstable-modes-inverse-dynamics-paper.md) — DINO-WM 80% CEM / 80% LQR on PointMaze; frozen **DINOv2** never yields a stabilising CartPole LQR, while iBOT + an EP-IDM projector does.
- [LeCun — Brown Lemley Lecture](../sources/lecun-brown-lemley-lecture-2026.md) — DINO-WM and DINO-World on the robot-planning slides.
- [Causal-JEPA](../sources/causal-jepa-paper.md) — Push-T baseline: DINO-WM 91.33% on 196×384 patch tokens against [C-JEPA](c-jepa.md)'s 88.67% on 6×128 object tokens (8.6× faster CEM). Replacing patches with slots under DINO-WM's own autoregressive predictor drops it to 60.67%.
