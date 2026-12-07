---
title: LaWAM (Latent World Action Model)
type: entity
subtype: model
created: 2026-12-06
updated: 2026-12-06
sources: 3
tags: [lawam, world-action-model, latent-actions, dinov3, knowledge-insulation, libero, robotwin, inference-latency, lerobot]
---

**LaWAM** — "Latent World Action Models for Efficient Dynamics-Aware Robot Policies" ([Jialei Chen et al., arXiv 2606.15768, CoRL 2026](../sources/lawam-paper.md); Tsinghua, Zhongguancun Academy and others; code at `RLinf/LaWAM`). A [world-action model](../concepts/world-models/world-action-model.md) that keeps a predicted future in the control loop but predicts it as **one spatial subgoal in frozen [DINOv3](dinov3.md) feature space**, not as video.

The world model is the forward decoder of a latent action model, the part that earlier latent-action VLAs trained and discarded ([paper](../sources/lawam-paper.md)).

## How it works

1. **Stage 1, video only.** An inverse-dynamics encoder sees a current and a future frame and infers a continuous latent action. A forward decoder predicts the future DINOv3 features from the current features and that latent action. About 3,000 h of robot video and 1,500 h of egocentric human video. The decoder becomes the Latent World Model (**LaWM, about 230M parameters**).
2. **Stage 2, policy.** A Qwen3-VL backbone predicts the latent action from the current observation and instruction, distilled from the Stage 1 encoder. One LaWM pass turns it into a subgoal. An Alternate-DiT [flow-matching](../concepts/learning/flow-matching.md) expert reads the subgoal and the VLM context. [Knowledge Insulation](../concepts/learning/knowledge-insulation.md) keeps action gradients out of the subgoal branch.

The full policy is 2.3B parameters, takes RGB at 256 × 256 with **no proprioceptive input**, and outputs end-effector actions. Training cost: 400 H100 GPU-hours for the world model and 3,000 for policy pretraining ([paper](../sources/lawam-paper.md), App. E–F).

## Results (self-reported)

- **LIBERO: 98.6% at 187 ms per action chunk** on one A100, against Fast-WAM 97.6% / 486 ms, Cosmos-Policy 98.5% / 1,413 ms and LingBot-VA 98.5% / 4,482 ms. Each method ran at its native resolution and horizon. LeRobot reproduces **98.5%** (1,970 / 2,000).
- **Peak memory 6.04 GB**, against 23.68 GB for Fast-WAM under the same conditions.
- **RoboTwin 2.0: 91.22%** combined. It leads [Fast-WAM](fast-wam.md) on clean scenes and trails it under randomization.
- **Real robots:** best of five methods on all six conditions. 87 to 93% on three 30-trial tasks. Eight-subtask table clearing: 42%, against π0.5 at 28% and Fast-WAM at 6%; with a coloured lamp added, 24% against 10% and 0%. The 50-trial Wilson intervals for LaWAM and π0.5 overlap. Baselines were fine-tuned by the LaWAM authors.
- **Ablation:** removing the subgoal input costs 1.8 points on LIBERO-10. Removing latent-action distillation costs 3.0. A future-prediction loss whose output is not fed to the expert scores below distillation alone (94.6 vs 95.2).

All from the [paper](../sources/lawam-paper.md); the LeRobot figure is via [Seeed](../sources/seeed-paper-reading-lawam.md).

## Stated limitation: moving cameras

*"When camera motion dominates the observed transition… LaWM can fail to learn a coherent latent action space. This limits the present formulation for humanoid or mobile robots whose observations are strongly shaped by self-motion"* ([paper](../sources/lawam-paper.md), §5). The latent action is always predicted from the main view, and the real Franka tasks use one fixed external camera; the paper reports no result with a moving main camera. That is the first thing to test before putting LaWAM on a mobile manipulator.

## Why it matters

- It sits between two positions on the [WAM page](../concepts/world-models/world-action-model.md). [Fast-WAM](fast-wam.md) and [VLA-JEPA](vla-jepa.md) drop the predicted future at inference. Video WAMs such as [Praxis-1](praxis-1.md) and [GR00T 2](nvidia-groot.md) generate it in full. LaWAM keeps a future, but a cheap one.
- It is the closest thing in the wiki to a **JEPA-style predictor inside a deployed policy**: prediction in a frozen self-supervised feature space, conditioned on a latent action. It is not called a JEPA and has no anti-collapse term, because the target encoder is frozen.
- **Physical-time position encoding** lets datasets at 5, 10 and 20 Hz share one action expert.

## Related

- [Fast-WAM](fast-wam.md) — the baseline it is closest to on both benchmarks.
- [Latent action tokens](../concepts/learning/latent-action-tokens.md) — LaWAM's latent actions are continuous and KL-regularised.
- [LeRobot](lerobot.md) — ships LaWAM since v0.7.0 (`jialei02/lawam-libero-sft-lerobot`).

## Mentioned in

- [LaWAM paper](../sources/lawam-paper.md) — the primary.
- [LaWAM (Seeed paper deep-dive)](../sources/seeed-paper-reading-lawam.md)
- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md) — LaWAM added, 98.5% on LIBERO.
