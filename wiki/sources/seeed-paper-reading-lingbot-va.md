---
title: "LingBot-VA: A Causal World Model from Future Images to Robot Actions (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_lingbot_va/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_lingbot_va/
local_path: raw/2026-12-06-seeed-paper-reading-lingbot-va.md
sha256: 3d326bcb9441cfb0cbf194785a77a516dc3de0f2faf015d38820ccf66da3cdcd
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-06
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, lingbot-va, world-action-model, mixture-of-transformers, wan2-2, kv-cache, asynchronous-inference, flow-matching, libero, robotwin, lerobot]
---

## Summary

A teaching walkthrough of **LingBot-VA** ("Causal World Modeling for Robot Control", arXiv 2601.21998v2), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. LingBot-VA is an autoregressive video-action model built on the Wan2.2 video generator. Each cycle it predicts a block of future video latents, generates an action chunk conditioned on those latents, executes, and then writes the **real** observation and executed actions back into a KV cache before predicting again. Seeed gives the paper's simulation and hardware tables, the asynchronous-execution ablation, and a list of places where the released checkpoint and the LeRobot adapter differ from the system the paper describes. The page names no authors or lab.

> [!note] Secondary source; no primary in the wiki
> The LingBot-VA paper is not ingested. Every paper figure below is Seeed's relay. Two other primaries in the wiki quote LingBot-VA as a baseline ([Fast-WAM](fast-wam-paper.md), [LaWAM](lawam-paper.md)), and those figures are compared under *Cross-check*.

## Key claims

### Mechanism
- **Two-step generation.** Future video latents are sampled from history, past actions and the instruction. Actions are then sampled conditioned on those predicted latents plus the same history. Predicted latents are used at inference, not only as a training loss. There is no candidate-trajectory search or cost function.
- **"Causal" means temporal attention visibility**, not interventional causality. Attention is bidirectional inside a generation block and causal across blocks.
- **Video tokenisation.** The Wan2.2 causal VAE compresses about 4 × 16 × 16 (time, height, width), followed by 2 × 2 patchification. Multi-camera latents are concatenated along width. The paper's configuration has 192 spatial tokens per frame.
- **Rates.** Each retained video time point pairs with τ = 4 actions. A block of K = 4 video time points covers 16 action positions.
- **Mixture-of-Transformers (paper).** The video branch is Wan2.2-5B (width 3072, 30 layers). The action branch has the same depth at width 768 and adds about 350M parameters, for about **5.3B total**. Action weights are initialised by interpolating video weights and scaling by √(3072/768) = 2. A frozen T5 encoder supplies text through cross-attention. Seeed distinguishes this from the sparse [MoE](../concepts/learning/mixture-of-experts.md) routing in LingBot-VLA 2.0.
- **The released checkpoint is a different architecture.** It uses a shared backbone with separate input and output mappings for the two streams. Seeed states that the paper's 3072/768 split and 5.3B total "cannot directly estimate the shared-backbone checkpoint's size or computation".
- **Training.** Two [flow-matching](../concepts/learning/flow-matching.md) losses, video dynamics and inverse dynamics, summed with λ = 1 in pretraining. Teacher forcing on real history. With probability 0.5 the video history is noised (noise level sampled from [0.5, 1]) so that actions can be inferred from partly denoised video.
- **Three denoising settings that must not be merged:** Algorithm 1 illustrates video integration to 0.5; the paper's experiments use **3 video steps to 0.6 and 10 action steps**; LeRobot defaults are **20 video steps and 50 action steps** with early truncation disabled.
- **Asynchronous execution with FDM grounding.** Predicting the next block while the current one executes leaves stale imagined frames in context. The paper's fix re-predicts the outcome of the in-flight actions from the latest real observation before predicting further. The authors report roughly 2× speed for asynchronous execution. Seeed notes the table lists neither timings nor test hardware.
- **Data.** About 16,000 hours of robot manipulation data from AgiBot, RoboMind, InternData-A1, the OpenVLA subset of OXE, the UMI family (excluding DexUMI), RoboCOIN and internal trajectories, split 90/10. Pretraining is reported as 1.4T tokens.
- **Action space.** 30 channels: per arm, 7 end-effector pose, up to 7 joint, 1 gripper. The released LIBERO checkpoint uses 7 channels (end-effector deltas and gripper). The RoboTwin checkpoint uses 16 (two arms of XYZ, quaternion, gripper), converted to joint trajectories by CuRobo inverse kinematics. Neither predicts joint positions directly.

### Paper results (as relayed by Seeed)

**RoboTwin 2.0**, mean success over 50 tasks (Table 1). Training used 50 clean and 500 randomized demonstrations per task.

| Method | Easy | Hard |
|---|---|---|
| π0.5 | 82.7% | 76.8% |
| Motus | 88.7% | 87.0% |
| LingBot-VA | 92.93% | 91.55% |

Weak tasks from the appendix: Hanging Mug 40% / 28%, Turn Switch 44% / 45%.

**LIBERO**, success in %, 3 seeds × 500 evaluations per suite (Table 2). The X-VLA row is copied from the X-VLA paper, not re-run.

| Method | Spatial | Object | Goal | Long | Average |
|---|---|---|---|---|---|
| X-VLA | 98.2 | 98.6 | 97.8 | 97.6 | 98.1 |
| LingBot-VA | 98.5 ± 0.3 | 99.6 ± 0.3 | 97.2 ± 0.2 | 98.5 ± 0.5 | 98.5 |

The paper does not say what the ± values are.

**Real robot**, six tasks, 50 demonstrations each for post-training, 20 evaluations each. Values are progress score / success rate in %.

| Task | LingBot-VA | π0.5 |
|---|---|---|
| Make Breakfast | 97.0 / 75.0 | 73.0 / 70.0 |
| Unpack Delivery | 84.5 / 65.0 | 73.0 / 25.0 |
| Insert Tubes | 85.8 / 40.0 | 79.2 / 30.0 |
| Pick Screws | 82.5 / 70.0 | 74.0 / 50.0 |
| Fold Clothes | 48.8 / 35.0 | 62.9 / 30.0 |
| Fold Pants | 76.7 / 70.0 | 30.0 / 30.0 |

Mean success is about 59.2% against 39.2%. One trial is 5 points.

**Ablations on RoboTwin Easy** (Table 3):

| Setting | All tasks | Horizon = 3 tasks |
|---|---|---|
| LingBot-VA reference | 92.9% | 93.2% |
| Asynchronous with FDM grounding | 90.4% | 85.6% |
| Naive asynchronous | 74.3% | 32.9% |
| Post-training from Wan initialisation only | 80.6% | 67.6% |

- Asynchronous execution costs 2.5 points overall and 7.6 on long tasks even with grounding. Table 3 has no autoregressive-versus-bidirectional comparison.
- **Sample efficiency (progress score):** breakfast with 10 demonstrations 61.1% against π0.5's 45.5%; RoboTwin Easy with 10 demonstrations 58.2% against 50.7%.
- **Memory probes:** wiping a plate exactly six times and a two-box search both score 100%, against 47% and 50% for π0.5. No trial counts are given, and the KV cache is not ablated on them.

### Seeed's corrections to the paper's own text
- The main text claims LingBot-VA leads on both metrics for all six hardware tasks. The appendix shows π0.5 ahead on Fold Clothes progress (62.9 against 48.8).
- The text attributes a 10.3-point RoboTwin gap to 10 demonstrations. The figure puts 10.3 (46.6 − 36.3) at 5 demonstrations, and 7.5 at 10.

### LeRobot integration
- Checkpoints: a base model, LIBERO-Long (`lerobot/lingbot_va_libero_long`) and RoboTwin. Only the main transformer's weights are stored. The frozen VAE, text encoder and tokenizer are fetched separately.
- `--eval.batch_size=1`: streaming inference keeps a cache for one environment.
- Training uses `--policy.attn_mode=flex` (required for the block-causal path) and `--policy.use_peft=true`.
- `--policy.save_predicted_video=true` decodes and saves the imagined video.
- Defaults: `frame_chunk_size=4`, `action_per_frame=4`, `action_dim=30`, `attn_window=30`. A chunk is 16 actions, and the first chunk of an episode returns 12.
- **The adapter is synchronous.** `select_action` waits for the queue to empty, updates the cache with real keyframes, then generates video and actions serially. Real feedback between blocks is implemented. Parallel execution and FDM grounding (the paper's Algorithm 2) are not.
- Camera order is part of the input: LIBERO puts the external view before the wrist view, and RoboTwin uses head, left wrist, right wrist in the `robotwin_tshape` layout.
- **Seeed gives no LeRobot reproduction score** for any LingBot-VA checkpoint.

## Cross-check against other primaries in the wiki

- **LIBERO 98.5% average** matches the LingBot-VA row in [LaWAM's latency table](lawam-paper.md).
- **RoboTwin, paper's own numbers.** The [Fast-WAM paper](fast-wam-paper.md) lists π0.5 79.8, Motus 87.8 and LingBot-VA 92.2. These equal the means of Seeed's Easy and Hard columns (79.75, 87.85, 92.24), so Fast-WAM appears to quote the LingBot-VA paper's figures averaged over the two settings.
- **RoboTwin, re-evaluated.** [LaWAM](lawam-paper.md) re-ran LingBot-VA from open weights and got 91.50 clean / 90.92 randomized, against the paper's 92.93 / 91.55 as relayed here. The re-run is 1.4 and 0.6 points lower.
- **Wan-only initialisation 80.6%.** The Fast-WAM page gives the same figure for LingBot-VA "from Wan2.2 without embodied pretraining". As relayed by Seeed this is a RoboTwin **Easy** score, while the 92.2 beside it on that page is an Easy/Hard mean.
- **Latency.** Seeed's LingBot-VA page gives no inference time. LaWAM measured 4,482 ms per chunk on an A100 at "10 denoising steps". Seeed's page shows why that number needs its configuration stated: the paper runs 3 video and 10 action steps, and LeRobot defaults to 20 and 50.

> [!warning] Contradiction
> Parameter count. Seeed, relaying the paper's §4.2: the action branch adds "approximately 350M parameters for a total of about 5.3B". The [LaWAM paper](lawam-paper.md)'s table lists LingBot-VA at **5.5B**. Seeed also says the released checkpoint uses a shared backbone that the 5.3B figure does not describe, and LaWAM evaluated the released weights. Neither source states the released checkpoint's size.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [LeRobot](../entities/lerobot.md) · [π0.5](../entities/pi-zero-5.md) · [X-VLA](../entities/x-vla.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [AgiBot](../entities/agibot.md) · [RoboMind](../entities/robomind.md) · [Open X-Embodiment](../entities/open-x-embodiment.md) · [UMI](../entities/umi.md) · [CuRobo](../entities/curobo.md) · LingBot-VA, Wan2.2, Motus, RoboCOIN and InternData-A1 have no entity pages. The wiki's [Robbyant](../entities/robbyant.md) page covers the LingBot family, but Seeed's page does not name the lab.

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)

## Open questions

- What configuration produced LaWAM's 4,482 ms, and what does the paper's own 3 + 10 step setting cost? Seeed reports no timing from the LingBot-VA paper at all.
- How large is the released shared-backbone checkpoint, and do the paper's results come from it or from the asymmetric MoT?
- What does the LeRobot checkpoint score on LIBERO-Long? Seeed gives a reproduction figure for most Part 5 models and none here.
- The authors' ~2× asynchronous speed-up has no published timings, and the LeRobot adapter does not implement it. [LaWAM](lawam-paper.md) attributes LingBot-VA's 0% on towel folding to latency, which is the case asynchronous execution was meant to address.
- The memory probes have no trial counts.
