---
title: "LaWAM: Predicting Scene Changes Before Generating Robot Actions (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_lawam/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_lawam/
local_path: raw/2026-12-06-seeed-paper-reading-lawam.md
sha256: 6e70e11a9a7fc927ec6c8e733c3a2b5fc46379ce0c93430ab3b14a0cfb781c30
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-16
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, lawam, world-action-model, latent-actions, dinov3, knowledge-insulation, flow-matching, libero, robotwin, inference-latency, lerobot]
---

## Summary

A teaching walkthrough of **LaWAM** ("Latent World Action Models for Efficient Dynamics-Aware Robot Policies", Jialei Chen et al., arXiv 2606.15768v2, CoRL 2026), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. [LaWAM](../entities/lawam.md) keeps a predicted future inside the control loop but moves it out of pixel and video-latent space: the policy predicts a **latent action**, a small world model turns it into **one spatial subgoal in frozen DINOv3 feature space**, and the action expert reads that subgoal. It reports 98.6% on LIBERO at **187 ms per action chunk**, against 486 ms to 4.5 s for video-generating WAMs.

> [!note] Secondary source; the primary is now in the wiki
> The [LaWAM paper](lawam-paper.md) was ingested the same day and confirms every figure here. It also shows what this page omits: the real-robot baselines (every method drops under coloured light, and LaWAM drops least), the 6 GB memory figure, and the authors' statement that moving cameras limit the method on mobile robots. The LeRobot reproduction figure matches the [v0.7.0 release notes](lerobot-v0-7-0-release.md).

## Key claims

### Stage 1: a latent world model from frame pairs
- A frozen **[DINOv3](../entities/dinov3.md)** encoder maps a current and a future frame to spatial features. An inverse-dynamics encoder sees both and infers a **continuous latent action `z`**. A forward decoder takes current features plus `z` (injected by adaptive layer norm) and predicts the endpoint features.
- Loss: squared error on features, plus a KL term pulling the latent-action posterior toward a standard normal. Where end-effector state exists, an auxiliary head predicts the endpoint state from the current state and `z`. It is discarded after pretraining.
- Data: about **3,000 h of robot video and 1,500 h of egocentric human video**. Horizon is **1.2 s** for robot video and **0.4 s** for human video.
- After Stage 1 the forward decoder becomes the **Latent World Model (LaWM, about 230M parameters)**, and the frozen inverse-dynamics encoder becomes a teacher.

### Stage 2: the policy predicts the latent action before seeing the future
- A Qwen3-VL backbone estimates `ẑ` from the current observation and instruction. **One LaWM forward pass** maps it to a spatial subgoal `û_T`.
- The **Alternate-DiT** action expert alternates attention between the VLM's semantic context and the pair (current features, predicted subgoal). It is trained by flow matching and uses 10 denoising steps.
- Three losses: latent-action distillation to the teacher, future-feature regression driven by the policy's own `ẑ`, and action flow matching.
- **[Knowledge Insulation](../concepts/learning/knowledge-insulation.md)** blocks the action loss's gradients from the subgoal branch. Human video is used in Stage 1 only.
- **The subgoal is used at deployment**, unlike [VLA-JEPA](../entities/vla-jepa.md)'s world model.

### Physical-time action encoding
- Each dataset keeps its native control rate. A chunk spanning `τ` seconds at `h` Hz has `round(τh)` steps, and step `i` is position-encoded at its elapsed time `i/h`. Step 3 at 5 Hz and step 12 at 20 Hz share an encoding.
- In a controlled LIBERO test (the same 20 Hz demonstrations downsampled to 5 and 10 Hz), mixing rates without the encoding lowers success and adding it recovers much of the loss. Seeed gives no figures.

### Results (as relayed)
| Method | LIBERO mean, 4 suites | Latency per action chunk |
|---|---|---|
| π0.5 | 96.9% | 220 ms |
| Fast-WAM | 97.6% | 486 ms |
| Cosmos-Policy | 98.5% | 1,413 ms |
| LingBot-VA | 98.5% | 4,482 ms |
| **LaWAM** | **98.6%** | **187 ms** |

- Per suite: Spatial 99.4, Object 99.6, Goal 98.4, Long 97.0. Timing is model inference only, on one A100 at BF16 with 10 denoising steps, each method at its native resolution and horizon. The full policy is about **2.3B parameters**.
- **[RoboTwin](../entities/robotwin.md) 2.0** (50 bimanual tasks, 100 trials each): 92.64% clean and 89.80% randomized, 91.22% combined. [Fast-WAM](../entities/fast-wam.md) scores 91.98% and 90.52%, so LaWAM **trails slightly under randomization**. On microwave opening LaWAM scores 41% / 43% against Motus's 95% / 91%.
- **Real robots:** Franka pick-and-place 28/30, drawer opening 26/30; Quanta X1 towel folding 27/30. Eight-subtask table clearing: **21/50 under normal lighting, 12/50 with added coloured lighting**, same checkpoint.
- **Ablations on LIBERO-10** (reference without Stage 2 policy pretraining: 96.4%; with it: 97.0%):

| Change | Success |
|---|---|
| Remove subgoal conditioning from the action expert | 94.6% |
| Remove Knowledge Insulation | 94.2% |
| Remove latent-action distillation | 93.4% |
| Predict future features directly, no latent action | 94.4% |
| Parameter-matched adapter | 91.4% |
| Base VLA | 91.0% |

- Latent actions extracted from one video can be replayed on other scenes and embodiments. Seeed marks this as qualitative and open loop.
- **Stated limits:** large camera motion disturbs latent-action learning, and subtle cloth deformation is rare in the data.

### LeRobot integration
- Checkpoint `jialei02/lawam-libero-sft-lerobot`; `action_horizon=8`, `n_action_steps=8`, internal padding to `chunk_size=50`, `flow_num_inference_steps=10`. The authors' original `.pt` weights need conversion.
- **LeRobot reports 1,970 / 2,000 (98.5%)** on the four LIBERO suites with MuJoCo 3.3.2, against the paper's 98.6%.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [LaWAM](../entities/lawam.md) · [Fast-WAM](../entities/fast-wam.md) · [LeRobot](../entities/lerobot.md) · [DINOv3](../entities/dinov3.md) · [Qwen](../entities/qwen.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) (Cosmos-Policy baseline)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [Flow matching](../concepts/learning/flow-matching.md) · [JEPA](../concepts/world-models/jepa.md)

## Open questions

- The subgoal ablation is worth 1.8 points on a benchmark near its ceiling. Is the predicted future doing more work on harder tasks, or is most of the gain from the training losses? The paper's own table has distillation (3.0 points) mattering more than the subgoal input.
- The latency table mixes native resolutions and horizons, so 187 ms versus 486 ms is a deployed-configuration comparison, not a matched one.
- A 9-of-50 drop from coloured lighting on a frozen-DINOv3 pipeline is a robustness result worth reading in the paper itself.
- Seeed gives no numbers for the mixed-frequency test, and neither does the [paper](lawam-paper.md): it is a bar chart.
