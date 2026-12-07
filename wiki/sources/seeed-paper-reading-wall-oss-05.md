---
title: "WALL-OSS-0.5: Bridging Vision-Language Learning and Continuous Actions (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_wall_oss_05/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_wall_oss_05/
local_path: raw/2026-12-06-seeed-paper-reading-wall-oss-05.md
sha256: 55415adef4182edb9af2917be1e006eb6a50dba5038ede5a1fa5069877c842b6
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, wall-oss-0.5, x-square-robot, gradient-bridge, rvq, action-tokenization, flow-matching, knowledge-insulation, qwen2.5-vl, lerobot]
---

## Summary

A short walkthrough of the **WALL-OSS-0.5 technical report** (arXiv 2605.30877v2), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. Seeed names no authors. The report's question is whether continuous-action supervision alone is enough to organise a VLM backbone around control. Its answer is no: it co-trains three objectives at once (multimodal text, discrete action tokens from a **vision-aligned RVQ tokenizer**, and continuous flow matching) and **lets flow-matching gradients reach the VLM backbone**. That is the opposite of stop-gradient [knowledge insulation](../concepts/learning/knowledge-insulation.md), and the report's ablation has stop-gradient as the worst of four variants.

> [!note] Secondary source; no primary in the wiki
> The wiki has no WALL-OSS-0.5 report page and no entity page. The model appears as a baseline in the [Cosmos 3 technical report](cosmos-3-technical-report.md) and as a shipped policy in the [LeRobot v0.7.0 release notes](lerobot-v0-7-0-release.md). Every number below is Seeed's paraphrase and is unchecked. This is a separate report from the first [WALL-OSS](seeed-paper-reading-wall-oss.md) paper, not a revision of it.

## Key claims

All figures in this section are as relayed by Seeed.

### Model
- About **4B parameters**: [Qwen](../entities/qwen.md)2.5-VL-3B plus an action expert.
- Vision, language, state and discrete action tokens pass through the VL expert. Noisy continuous actions pass through the action expert. Shared attention carries context between them. The discrete and continuous action targets cannot see each other, which prevents answer leakage.
- Seeed's framing: routing (which parameters process which tokens) and gradient flow (which losses update which parameters) are separate questions. Separate experts do not imply stopped gradients.

| Objective | Role in training | Role at deployment |
|---|---|---|
| Multimodal text cross-entropy | Preserve grounding and semantics | Understanding and text generation |
| Action-token cross-entropy on RVQ targets | Make the backbone action-aware | Mainly a training bridge |
| Continuous flow matching | Learn trajectories, with gradients into the backbone | Default executable output |

### RVQ tokenizer
- Residual vector quantization: early codebooks carry coarse motion and later ones carry corrections. An observation-conditioned encoder compresses delta actions and a state-conditioned decoder reconstructs them.
- Extra training objectives: visual-action alignment, next-frame *feature* prediction (not image synthesis) and DCT-domain reconstruction.
- This replaces the [FAST](../entities/fast-action-tokenization.md) tokens used in the first WALL-OSS.

### Joint training
- Action and multimodal samples are mixed **9:1**. Loss: `L = L_flow + 0.01 · L_act-CE + 0.01 · L_mm-CE`.
- **Action-space supervision:** the network predicts velocity, but the loss compares the reconstructed clean action with the true one. That equals a velocity loss weighted by `(1 − τ)²`, which emphasises the high-noise end of the path (weight 0.64 at τ = 0.2, 0.04 at τ = 0.8).
- Pre-training covers more than twenty embodiments and over a million trajectories per epoch. Instructions are given at goal and step level with paraphrases, and state is perturbed.

### The 26D action interface
- Per arm: 3D relative position, 6D relative rotation, one gripper channel. Two arms give 20. Base velocity adds 3, lift 1, head 2.
- The paper uses a one-second, source-dependent horizon.

### Results (paper)
- **Zero-shot suite:** twelve seen and five held-out tasks, ten trajectories each, scored by a progress rubric. At 400k steps: seen 50.0, held-out 53.6, overall 51.1 out of 100. **These are progress scores, not success rates.** The seen and held-out groups are not matched for difficulty.
- **Matched fine-tuning, fifteen real tasks, about 500 demonstrations each (progress):**

| Model | Manipulation (10 tasks) | Reasoning (5 tasks) | Overall |
|---|---|---|---|
| WALL-OSS-0.5 | 61.1 | 59.3 | 60.5 |
| [π0.5](../entities/pi-zero-5.md) | 35.0 | 58.9 | 43.0 |
| [DreamZero](../entities/dreamzero.md) | 33.7 | 32.7 | 33.4 |

  The lead over π0.5 is 17.5 points overall but 0.4 on reasoning tasks. Object matching and fruit-basket placement still favour π0.5.
- **Gradient ablation, trained from scratch, five real tasks (progress):**

| Variant | Progress |
|---|---|
| Full co-training | 57.00 |
| Two-stage warm-up (stop-gradient first, then co-training) | 49.58 |
| Flow plus multimodal, no action-token loss | 36.68 |
| Stop-gradient | 31.93 |

- **Tokenizer ablation, four tasks:** RVQ raises continuous-execution progress from 29.3 to 48.1. Seeed does not say what the 29.3 baseline tokenizer is.
- The five-task and four-task subsets are not the fifteen-task comparison and should not be merged with it.

### LeRobot integration (v0.7.0)
- `--policy.type=wall_oss_05`. `wall_x` targets the earlier WALL release.
- `--policy.path=lerobot/wall-oss-0.5` loads the base for adaptation. `--policy.dtype=bfloat16`.
- The release uses the canonical **26D layout, 32-step chunks, q01/q99 normalisation and ten Euler steps**. The 32-step setting is the adapter's, separate from the paper's one-second horizon.
- Narrower robots are normalised and zero-padded to 26D, and outputs are cropped before unnormalisation. Padding does not convert joint commands into end-effector coordinates.
- **The adapter supports continuous actions and text objectives only. It does not expose the autoregressive RVQ action path**, so fine-tuning with it does not reproduce the three-objective pre-training.
- Users must align `camera_key_mapping`, physical units and statistics.
- Seeed gives no reproduction score for WALL-OSS-0.5.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Qwen](../entities/qwen.md) · [π0.5](../entities/pi-zero-5.md) · [DreamZero](../entities/dreamzero.md) · [FAST](../entities/fast-action-tokenization.md) · [LeRobot](../entities/lerobot.md) · WALL-OSS-0.5, X Square Robot (no wiki pages)

## Concepts touched

[Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md)

## Open questions

- **This result runs against Knowledge Insulation as the wiki records it.** Physical Intelligence's recipe stops the action expert's gradients from reaching the VLM. Here stop-gradient scores 31.93 against 57.00 for full gradient flow. The settings differ in at least two ways Seeed states: the ablation trains from scratch on five tasks, and the stop-gradient variant's other losses are not described. Whether it kept the action-token loss decides whether this is a like-for-like test of insulation. It needs the primary.
- All headline numbers are rubric progress scores over ten trajectories per task, with no intervals reported.
- With the RVQ path not exposed in LeRobot, the released adapter cannot test the report's central claim.
