---
title: "ACT: How Action Chunking Enables Low-Cost Bimanual Manipulation (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_act/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_act/
local_path: raw/2026-12-06-seeed-paper-reading-act.md
sha256: 5afd69aedac070742316be422498f23f85329853befc68adf72aadd8f99f0bf8
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, act, aloha, action-chunking, temporal-ensembling, cvae, imitation-learning, lerobot]
---

## Summary

A teaching walkthrough of **ACT** ("Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware", Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn, arXiv 2304.13705), from Part 1 of [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives series](seeed-paper-reading-getting-started.md). About a third of the page is an imitation-learning primer (observation, state, action, training, inference, evaluation) written for the [reBot Arm](../entities/rebot-arm-b601.md). The rest covers the paper's two contributions: the [ALOHA](../entities/aloha.md) teleoperation rig and the [ACT](../entities/act.md) policy, which combines action chunking, temporal ensembling and a conditional VAE. The page gives the network's token arithmetic but **no results table**.

> [!note] Secondary source; the primary is not in the wiki
> The 2023 ACT paper has not been ingested. The wiki's account of ACT comes from the [Mobile ALOHA paper](mobile-aloha-paper.md) and LeRobot sources. Every figure below is as relayed by Seeed. Several of the page's lists (the five ALOHA design principles, the camera list, the task categories) are in figures that were not captured, so they are absent here.

## Key claims

### Paper background (as relayed)
- Affiliations given: Zhao and Finn at Stanford, Levine at UC Berkeley, Kumar at Meta. Published 2023.
- Platform: the ALOHA bimanual system. Two **ViperX 6-DoF arms as followers**, each costing about **US$5,600** with positioning accuracy of roughly **5–8 mm**. The whole rig costs **less than US$20,000**. **Four RGB cameras**.
- Teleoperation is leader-follower in **joint space**. Stated advantages: no frequent inverse kinematics, more stable behaviour near singularities, lower latency, a direct mapping from operator to robot.
- Headline result: with **about 10 minutes, or roughly 50 demonstrations**, the robot learns **six real-world tasks**, and "some tasks achieve 80–90% success". Seeed gives no per-task numbers and no baselines.

### Action chunking
- The policy changes from `π(a_t | s_t)` to `π(a_{t:t+k} | s_t)`. Predicting `k` steps at once shortens the effective decision horizon by a factor of `k`, which reduces compounding error.
- The paper credits the idea to action chunking in psychology.
- Chunking also helps with pauses in human demonstrations. A pause is explained by the motion around it, not by a single observation.
- Seeed's caveat: longer chunks are not always better, because distant predictions go stale if the scene changes.

### Temporal ensembling
- With temporal ensembling, ACT **predicts a new chunk at every timestep**. Each future instant then has several overlapping predictions, which are combined by a weighted average.
- Weights are exponential: `w_i = exp(−m·i)`.
- Purpose: smooth execution, avoiding the jumps that come from following only the newest prediction.

### The conditional VAE
- Demonstrations of one task differ in approach angle, speed and ordering. Regressing to a single trajectory averages distinct strategies (the "go around left" and "go around right" average passes through the obstacle).
- The CVAE encoder takes **robot state and the demonstrated action sequence** and outputs the mean and variance of a latent "style" variable `z`. **Images are left out of the CVAE encoder to speed up training.** Images still enter the policy.
- At deployment the CVAE encoder is removed and **`z = 0`**.

### Network arithmetic
| Quantity | Value |
|---|---|
| Input image | 480 × 640 RGB per camera |
| Backbone | ResNet18, producing a 15 × 20 × 512 feature map |
| Visual tokens | 300 per camera, **1,200** for four cameras |
| Encoder input | 1,200 visual + 1 joint-position + 1 latent `z` = **1,202 tokens** of width 512 |
| Joint-position input | 14-dimensional (two arms) |
| Decoder | `k` positional queries, one per future step, with cross-attention to the encoder output |
| Output | `k × 14`; with `chunk_size = 100`, 100 steps of 14 values |
| Loss | L1 reconstruction plus a KL term on the latent |

### LeRobot integration
- `--policy.type=act` selects ACT for `lerobot-train`.
- `--policy.chunk_size=100` predicts 100 actions per chunk. `n_action_steps` separately controls how many are executed.
- `--policy.temporal_ensemble_coeff=0.01 --policy.n_action_steps=1` enables temporal ensembling and re-predicts every control step. **Ensembling requires `n_action_steps=1`.**
- Seeed names no checkpoint and reports no reproduction score. On the reBot Arm, state and action are both seven-dimensional (six joints plus gripper).

## How this relates to what the wiki already says

- The [ACT entity page](../entities/act.md) describes execution as "Executes the first k action steps before re-predicting". That is one of two modes. Per Seeed's account of the paper, the original method re-predicts **every step** and averages the overlaps. LeRobot exposes both, selected by `n_action_steps` and `temporal_ensemble_coeff`.
- The mode matters for deployment. Two LeRobot sources already in the wiki say the ensembling mode is the restricted one: ACT with temporal ensembling **cannot be exported** to a compiled runtime ([Jetson benchmark](lerobot-compiled-policies-jetson-benchmark.md)), and ACT can be served through remote inference **only with ensembling disabled** ([remote inference docs](lerobot-remote-inference-docs.md)).
- The `chunk_size=100` default and the `z = 0` deployment rule are consistent with the entity page's "k typically 50–100" and its description of a CVAE trained from scratch.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [ACT](../entities/act.md) · [ALOHA](../entities/aloha.md) · [ViperX 300](../entities/viperx-300.md) · [Tony Z. Zhao](../entities/tony-zhao.md) · [Chelsea Finn](../entities/chelsea-finn.md) · [Sergey Levine](../entities/sergey-levine.md) · [LeRobot](../entities/lerobot.md) · [reBot Arm B601](../entities/rebot-arm-b601.md)

Vikash Kumar has no entity page.

## Concepts touched

[Imitation learning](../concepts/learning/imitation-learning.md) · [Variational autoencoder](../concepts/learning/variational-autoencoder.md) ([VAE paper](vae-paper.md))

## Open questions

- Seeed gives no per-task success rates, no baselines and no ablations (chunk length, ensembling on or off, CVAE on or off). Those need the paper.
- The value of `m` in the ensembling weights is not given. LeRobot's `temporal_ensemble_coeff=0.01` is presumably the same constant, but the page does not say so.
- Seeed names only the ViperX followers. The leader arms are not named in the captured text, so this page cannot confirm the wiki's description of ALOHA as four ViperX 300 arms.
- "Four RGB cameras" is the original ALOHA. The [ALOHA entity page](../entities/aloha.md) lists three for Mobile ALOHA. These are different rigs, not a contradiction.
