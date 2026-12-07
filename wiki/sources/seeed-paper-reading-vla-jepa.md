---
title: "VLA-JEPA: Learning Latent Actions from Video (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_vla_jepa/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_vla_jepa/
local_path: raw/2026-12-06-seeed-paper-reading-vla-jepa.md
sha256: 4e0e4dedd5ddbb497eccf1c9ab78434b28075a764d018d62d13ad30c0f1483ec
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures and table images not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, vla-jepa, jepa, latent-actions, flow-matching, human-video, libero, libero-plus, simplerenv, lerobot, world-action-model]
---

## Summary

A teaching walkthrough of the [VLA-JEPA paper](vla-jepa-paper.md) (arXiv 2602.10098v2), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series, which sits in the [reBot Arm](../entities/rebot-arm-b601.md) course documentation. It reads the paper's body and the pinned [LeRobot](../entities/lerobot.md) implementation, which the wiki's own source page (abstract only) never did. Its main reading: human video teaches *how scenes change*, robot demonstrations still teach *control values*, and the world model is **a training-time teacher that is dropped at deployment**. The evidence for human video is strong under perturbation and mixed elsewhere.

> [!note] Secondary source
> This is a paraphrase of the paper by a hardware vendor. It is careful, and it flags several places where the paper and the released code differ. The [paper page](vla-jepa-paper.md) was rebuilt from the PDF the same day and the table figures below match it. The real-robot scores are read by Seeed from a bar chart.

## Key claims

### Architecture (paper §3, Fig. 2, Table 5)
- **Four modules.** Qwen3-VL-2B reads current images and the instruction and emits latent actions plus action conditioning. A **frozen [V-JEPA 2](../entities/v-jepa-2.md)** encodes video into state features. A world model predicts the next state. A DiT action head generates control chunks.
- **Latent actions come from the initial observation only.** Learnable latent-action query tokens follow the images and language in the VLM. Every latent action is computed from the same initial frames, never from its own future frame. This is the paper's "leakage-free" property.
- **Future frames are targets, not inputs.** They pass through the frozen encoder under stop-gradient. Prediction error flows through the world model into the VLM. Training uses teacher forcing over true history.
- **Caveat stated by Seeed:** the restriction is on what the VLM sees. *"The predictor's temporal mask alone does not guarantee strict causality of the video encoder's historical features."*
- **Action path.** A second set of action queries reads images, language and the latent actions to form conditioning `z_a`. The DiT head cross-attends to it, takes proprioceptive state, and is trained by conditional [flow matching](../concepts/learning/flow-matching.md). Inference is **four Euler steps** for a **7 × 7 chunk** (seven control steps of seven values).
- **Multi-view.** Per-view features are concatenated along the feature dimension, so two 256 × 1024 arrays become 256 × 2048. The token count does not grow with views.

### Training and deployment
- **Joint pretraining data:** about **220,000 Something-Something-v2 human videos** and **76,000 [DROID](../entities/droid.md) trajectories**. Human video trains state prediction only. Robot data adds the action loss: `L_robot = L_FM + β·L_WM`, with **β = 0.1** in both the authors' code and LeRobot.
- **Schedule:** 50,000 pretraining steps, then separate branches of 30,000 steps (simulation) and 20,000 steps (hardware).
- **At deployment the video encoder and world-model predictor are omitted.** Only the VLM's latent-action computation and the action head run.

### Paper-versus-code differences Seeed records
- The world-model loss is **mean L1** in the authors' implementation. The paper's Equation (5) does not name the norm.
- Flow-matching time is sampled **uniformly in the paper** and from a **Beta distribution in the pinned implementation**.

### Results (as relayed)
| Evaluation | With human video | Without | Note |
|---|---|---|---|
| [LIBERO](../entities/libero.md), 4 suites, 2,000 trials | 97.2% | 96.1% | [OpenVLA-OFT](../entities/openvla-oft.md) is at 97.1%. No error bars across training runs |
| LIBERO-Plus, seven perturbation types | 79.5% | 62.9% | All seven categories improve |
| [SimplerEnv](../entities/simplerenv.md), Google Robot | 65.2% | 78.4% | Human video **hurts** |
| SimplerEnv, WidowX | 57.3% | 57.3% | No change |

- **Hardware:** Franka Research 3, Robotiq gripper, three RealSense D435 cameras, ten trials per task. VLA-JEPA scores **0.70** in distribution and **0.47** after layout changes, ahead of both baselines. On unseen tasks it scores **0.17, below π0.5's 0.20**. No model places grapes on the top of an unseen shelf.
- Seeed notes that some baseline means and textual rankings in the SimplerEnv table are inconsistent, so it relies only on the paper's own ablation.
- **What the experiments do not isolate:** the separate effects of the JEPA objective, the information restriction, and the training stages.

### LeRobot integration
- VLA-JEPA has a documentation page on **LeRobot `main`** (`docs/lerobot/main/en/vla_jepa`). Flags: `--policy.freeze_qwen=true` trains only the action head and also disables world-model training; `--policy.enable_world_model=false` drops the JEPA loss; `--policy.reinit_modules` lists the state/action projections to reinitialise for a new embodiment.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [VLA-JEPA](../entities/vla-jepa.md) · [LeRobot](../entities/lerobot.md) · [V-JEPA 2](../entities/v-jepa-2.md) · [Qwen](../entities/qwen.md) · [DROID](../entities/droid.md) · [LIBERO](../entities/libero.md) · [SimplerEnv](../entities/simplerenv.md) · [OpenVLA-OFT](../entities/openvla-oft.md) · [reBot Arm B601](../entities/rebot-arm-b601.md)

## Concepts touched

[JEPA](../concepts/world-models/jepa.md) · [World-action model](../concepts/world-models/world-action-model.md) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) · [Flow matching](../concepts/learning/flow-matching.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- Does the JEPA objective matter, or would any future-feature target do? The paper has a human-video ablation but no ablation of the objective itself.
- Why does human video cost 13 points on SimplerEnv Google Robot? Neither Seeed nor (per Seeed) the paper explains it.
- β = 0.1 is confirmed by the [LeRobot docs](lerobot-main-vla-jepa-docs.md) (`world_model_loss_weight`). The L1 loss, Beta time sampling, and the statement that `freeze_qwen` also disables world-model training are not on that page and still rest on this one.
