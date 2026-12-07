---
title: "LingBot-VLA 2.0: Cross-Embodiment Actions and Future Perception (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_lingbot_vla2/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_lingbot_vla2/
local_path: raw/2026-12-06-seeed-paper-reading-lingbot-vla-2.md
sha256: 34ca033619ace6b7cf3d5e7edb4aeddf1944df21bdfe9fbfcf09a63288101044
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-06
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, lingbot-vla, robbyant, cross-embodiment, mixture-of-experts, canonical-action-space, future-prediction, distillation, dino-video, egocentric-video, flow-matching, mobile-manipulation, robotwin, lerobot]
---

## Summary

A teaching walkthrough of **LingBot-VLA 2.0** ("From Foundation to Application: Improving VLA Models in Practice", arXiv 2607.06403v1), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. The page names no authors or lab. The [LeRobot v0.7.0 release](lerobot-v0-7-0-release.md) attributes the model to [Robbyant](../entities/robbyant.md). The paper changes three things at once relative to LingBot-VLA 1.0: a filtered **60,000-hour** pretraining set (50,000 h robot, 10,000 h egocentric human), a **55-dimensional canonical state and action vector** that adds head, waist, base and dexterous-hand slots, and **future-perception supervision** in which learnable query tokens are trained to match depth and video-feature teachers at the current time and at the end of the action horizon. The action expert uses a **sparse mixture of experts**. On real robots it beats π0.5 on averages, but full-task success stays low and falls sharply out of distribution.

> [!note] Secondary source; no primary in the wiki
> The paper (arXiv 2607.06403) is not ingested. Every paper figure below is Seeed's paraphrase and is unchecked. The only other wiki coverage of LingBot-VLA 2.0 is two lines in the [LeRobot v0.7.0 release page](lerobot-v0-7-0-release.md). The backbone, expert count, action width and RoboTwin clean score agree with that release blog.

## Key claims

### Data (as relayed by Seeed)
- **60,000 h is the filtered set.** The raw pools are about 90,000 h of robot data and about 20,000 h of egocentric video. The robot data covers **20 robot configurations**.
- **Robot filtering:** embodiment-specific thresholds on velocity, acceleration and jerk; trajectories stationary for more than 95% of their duration are dropped; URDF projections into the images are checked by people for misalignment, blur, occlusion and dropped frames.
- **Egocentric filtering:** a VLM removes clips with only walking, no hand-object interaction, third-person views or another person's hands. Where no hand trajectory exists, SLAM estimates camera motion and MANO recovers hand pose. Clips are dropped if valid hand frames fall below 20%.
- Hand trajectories are stored in world coordinates and re-expressed in the **camera frame of the current observation**, so head motion is not read as hand motion.
- **Qwen3.6-27B** writes task and subtask instructions. Labels use 15 manipulation classes plus transit, idle and other. **Move and transit make up about 88.7% of subtasks**; idle is excluded from training.

### The 55-dimensional canonical vector
| Part | Dimensions |
|---|---|
| Dual-arm joints | 14 (up to 7 per arm) |
| Dual-arm end-effector poses | 14 (xyz + quaternion per arm) |
| Grippers | 2 |
| Dexterous hands | 12 |
| Waist / head | 4 + 2 |
| Base motion | 3 |
| Reserved | 4 |

- Used for both state and action. Missing parts are zero-padded and masked out of the action loss. Joint and end-effector slots are two representations of the same arms, not 28 independent degrees of freedom.
- The released implementation predicts **50-step chunks**, so one chunk is 50 × 55.

### Architecture
- **Backbone Qwen3-VL-4B; action expert on a Qwen2 architecture.** Current and future query groups sit after the image and text tokens. The action branch reads state, noisy actions and the multimodal context including the queries.
- **Sparse MoE in the action expert.** Each feed-forward layer becomes one shared expert plus routed experts. The released configuration has **32 routed experts, top-4 per token**. Experts are selected on bias-adjusted scores and mixed on the original scores. Pretraining balances load without an auxiliary loss, by nudging each expert's bias toward the mean load. The released post-training configuration adds a sequence-balancing loss and a router z-loss, which is a different setting from the paper's pretraining.
- **Dense vs MoE at matched active size:** a dense 0.6B expert against an MoE with 1.6B total and 0.6B active parameters. The MoE has lower training loss and lower GM-100 validation action error. This is plotted against training steps, not inference latency.
- **Dual-query distillation.** Teachers are **LingBot-Depth** (geometry, L1 loss) and **DINO-Video** (motion-aware features, squared-error loss), applied to both the current and the future query group. Teachers see future frames during training. The student never does, and **the teachers do not run at inference**.
- **DINO-Video** starts from [DINOv3](../entities/dinov3.md), adds temporally causal attention and 3D rotary position embeddings, and is trained on 5 million clips at 16 frames each. On LARYBench it leads on three of four metrics and scores 80.21 on Composite Human classification against 80.35 for [V-JEPA 2](../entities/v-jepa-2.md).
- Action generation is flow matching with 10 Euler updates.

### Seeed's comparison with LingBot-VA
Seeed's own page on that model is [LingBot-VA (Seeed deep-dive)](seeed-paper-reading-lingbot-va.md).

| Aspect | LingBot-VA | LingBot-VLA 2.0 |
|---|---|---|
| Foundation | Wan2.2 video-generation prior | Qwen3-VL understanding backbone |
| Future representation | Predicted video VAE latents condition actions | Queries predict depth and DINO-Video features; no RGB video is generated |
| Robot data | About 16,000 h; 30-dimensional dual-arm space | About 50,000 h robot + 10,000 h human; 55 dimensions |
| Extra inference compute | Video-latent generation is in the control path | None from the future branch |

- Seeed states that neither paper gives a matched comparison, and that LingBot-VA's paper RoboTwin means (92.93% easy / 91.55% hard) and the LingBot-VLA 2.0 release figures below "cannot establish that VLA 2.0 is better in every respect."

### Real-robot results (as relayed; values are progress score / success rate, %)
**Nine GM-100 tasks, one jointly trained policy per embodiment:**

| Platform | GR00T N1.7 | π0.5 | LingBot-VLA 1.0 | LingBot-VLA 2.0 |
|---|---|---|---|---|
| AgileX Cobot Magic | 36.3 / 17.8 | 59.1 / 32.2 | 58.2 / 30.0 | **66.2 / 34.4** |
| Galaxea R1 Pro | 16.4 / 5.6 | 27.4 / 8.9 | 32.7 / 15.6 | **34.6 / 15.6** |

- On [Galaxea R1 Pro](../entities/galaxea-r1.md) success does not move between 1.0 and 2.0. Seeed notes the section gives no per-task trial counts or confidence intervals.
- **Per-task regressions:** on Cobot Magic block sorting, 2.0 scores 56.8 / 0 against π0.5's 90.4 / 60. On Galaxea microwave bowl retrieval, 1.0 scored 97.5 / 100 and 2.0 scores 65 / 30.

**Long-horizon mobile manipulation, 15 trials per cell:**

| Platform and task | Setting | LingBot-VLA 2.0 | π0.5 |
|---|---|---|---|
| Astribot S1: sort objects into refrigerator (11 subtasks) | In-domain | 77.1 / 60.0 | 65.3 / 46.7 |
| Astribot S1: sort objects into refrigerator | OOD | 37.0 / 13.3 | 30.3 / 6.7 |
| Cobot Magic-ARX X5: stove cleaning (7 subtasks) | In-domain | 84.3 / 66.7 | 79.9 / 60.0 |
| Cobot Magic-ARX X5: stove cleaning | OOD | 67.5 / 40.0 | 62.5 / 33.3 |

- OOD shifts the robot's start position by about ±10 cm. The refrigerator task also swaps in unseen fruit and bottle categories; the stove task does not. Refrigerator success falls from about 9/15 to 2/15. One trial is 6.7 points, so every gap over π0.5 in this table is one or two trials.

### Ablations (four hardware tasks, mean success)
| Choice | Mean success |
|---|---|
| Relative joint targets | 55.0% |
| Absolute joint targets | 33.7% |
| End-effector space | 56.0% |
| Joint space | 55.0% |
| MeanStd normalisation | 55.0% |
| MinMax | 47.5% |
| Q01–Q99 (no clipping) | 47.4% |
| L2 loss | 55.0% |
| L1 loss | 46.4% |

- The end-effector and joint means hide large per-task swings: ketchup squeezing 81.7% (end-effector) vs 41.7% (joint), barcode scanning 24.0% vs 58.7%.
- **The paper does not ablate the query distillation.** No experiment removes the current or future queries, or the depth or video teacher, and measures control. Seeed says the qualitative feature visualisations "cannot establish how much success-rate improvement distillation causes."
- Pretraining GPU count, duration and the full freezing scope are undisclosed.

### LeRobot integration
- Checkpoints: `lerobot/lingbot_vla_v2_base` (canonical 55-dimensional space, for fine-tuning) and `lerobot/lingbot_vla_v2_robotwin` (14-dimensional dual-arm interface).
- Recommended flags: `--policy.dtype=float32 --accelerator.mixed_precision=bf16`; `--policy.train_expert_only=true --policy.gradient_checkpointing=true` freezes the VLM and trains only the action expert. A new robot needs explicit state-slot, action-slot and camera mappings.
- **RoboTwin 2.0 figures in the LeRobot documentation: 93.52% clean, 92.80% randomized** (50 tasks, 100 episodes each, joint post-training on clean and randomized data, FP32 inference). Seeed states these come from **upstream evaluation of a later author-released checkpoint**, not from the paper's experiments. Seeed reports no separate LeRobot reproduction score, so there is no paper-versus-port comparison to make.
- **LeRobot defaults differ from the paper's ablation winners.** The paper's four-task study favours relative targets and L2. LeRobot defaults disable relative actions and use `L1_fm`, as does the official RoboTwin post-training example.
- LeRobot takes the future-supervision frame at index offset `chunk_size − 1`, and defaults to one observation step.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Robbyant](../entities/robbyant.md) (per the LeRobot release, not this page) · [LeRobot](../entities/lerobot.md) · [Qwen](../entities/qwen.md) · [DINOv3](../entities/dinov3.md) · [V-JEPA 2](../entities/v-jepa-2.md) · [π0.5](../entities/pi-zero-5.md) · [GR00T](../entities/nvidia-groot.md) (N1.7 baseline) · [Galaxea R1](../entities/galaxea-r1.md) (R1 Pro) · [RoboTwin](../entities/robotwin.md)

No pages: LingBot-VLA, LingBot-VA, LingBot-Depth, DINO-Video, GM-100, LARYBench, Astribot S1, AgileX Cobot Magic, ARX X5.

## Concepts touched

[Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Mixture of experts](../concepts/learning/mixture-of-experts.md) · [Flow matching](../concepts/learning/flow-matching.md) · [VLA models](../concepts/learning/vla-models.md) · [World-action model](../concepts/world-models/world-action-model.md) (the LingBot-VA contrast) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)

## Open questions

- With no distillation ablation, how much of the gain over 1.0 comes from future-perception supervision, and how much from the larger filtered dataset and the MoE expert?
- The mobile-manipulation margins over π0.5 are one or two trials out of 15. They do not separate the models.
- The release blog's sentence that LingBot-VLA 2.0 "reports 93.5% success on RoboTwin 2.0 (clean), against 82.7% for π0.5" reads as a paper result. Seeed places it in a later checkpoint release. Which document carries the π0.5 baseline?
- LingBot-VLA 2.0 uses LingBot-Depth as a teacher. That is one piece of evidence that Robbyant's LingBot models are built on each other, a question the [Robbyant page](../entities/robbyant.md) leaves open.
