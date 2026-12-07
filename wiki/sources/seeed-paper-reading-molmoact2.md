---
title: "MolmoAct2: From Discrete Action Learning to Layer-Wise Continuous Control (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_molmoact2/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_molmoact2/
local_path: raw/2026-12-06-seeed-paper-reading-molmoact2.md
sha256: 2e000b487a1a06510ee60db90dfc81b8fc5e5cb23be9407dab3e6fd1d79dd02c
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, molmoact2, per-layer-kv-conditioning, adaptive-depth, knowledge-insulation, fast-tokenizer, flow-matching, libero, lerobot]
---

## Summary

A short teaching walkthrough of the [MolmoAct2 paper](molmoact2-paper.md) (arXiv 2605.02881v2), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It covers the staged training (discrete action tokens first, then a continuous flow expert that reads the backbone's keys and values at every layer), the target-masking and gradient settings, and the Think variant's depth-token reuse. Its one piece of new information is the **LeRobot v0.7.0 checkpoint**, which was trained for a further 10k steps and scores **98.25% on LIBERO against the paper's 97.20%**.

> [!note] Secondary source; the primary is already in the wiki
> The [paper page](molmoact2-paper.md) and the [MolmoAct2 entity page](../entities/molmoact2.md) are the authority. Every paper figure Seeed quotes matches them. Seeed leaves out almost all of the paper's results: the Think score, the real-world and zero-shot evaluations, the latency figures and the datasets' sizes. What is new is the LeRobot checkpoint table and the adapter's limits.

## Key claims

- **Why stages.** Fitting a new state interface, an action encoding and a randomly initialised expert at once is a hard optimisation problem. Discrete pretraining first makes the VLM action-aware with its usual next-token objective.
- **Chunks cover one second:** 30 steps for 30 Hz YAM and SO-100/101, 15 for DROID, 10 for the 10 Hz LIBERO setup. Actions are padded to width 32 and masks exclude padded dimensions and steps. Setup and control strings tell the model whether values are absolute joints or relative end-effector poses.
- **Tokenizer:** FAST-style, frequency transform then quantisation then BPE, 2,048-token action vocabulary.
- **Expert:** a 36-layer DiT matching the backbone's depth. Each block does action self-attention, cross-attention to projected keys and values from the corresponding VLM layer ([per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md)), and a feed-forward step.
- **Target masking.** Post-training supervises discrete and continuous outputs together, and the ground-truth action tokens are masked from the expert's context so it cannot read the answer.
- **Gradients by stage.** Post-training detaches the KV path ([knowledge insulation](../concepts/learning/knowledge-insulation.md)). Embodiment-specific fine-tuning removes the detach and lets flow gradients into the backbone.
- **Think.** A 10×10 depth-token grid is generated before actions. The first query fills all 100 cells. Later queries regenerate only cells whose RGB region changed and replay cached codes elsewhere ([adaptive depth reasoning](../concepts/learning/adaptive-depth-reasoning.md)). Seeed adds that these are predicted codes, not sensor depth, and that change detection can fail.

### LeRobot integration (v0.7.0)
**Paper result vs LeRobot checkpoint, LIBERO success:**

| Suite | Paper (authors' checkpoint) | LeRobot checkpoint, additionally trained |
|---|---|---|
| Spatial | 97.8% | 98.4% |
| Object | 100.0% | 100.0% |
| Goal | 97.8% | 98.0% |
| Long | 93.2% | 96.6% |
| Mean | 97.20% | 98.25% |

- **The LeRobot checkpoint is not a conversion.** It starts from the authors' LIBERO checkpoint and trains **another 10k steps on eight H100 GPUs at batch 32 per GPU**. Seeed: the 1.05-point difference "cannot be attributed to format conversion alone because training changed."
- Seeed does not state the episode count behind the LeRobot column.
- `--policy.type=molmoact2 --policy.checkpoint_path=allenai/MolmoAct2` initialises from the authors' format. `--policy.path=allenai/MolmoAct2-LIBERO-LeRobot` loads a saved LeRobot checkpoint with its processors.
- LIBERO recipe: `--policy.action_mode=continuous --policy.norm_tag=libero --policy.chunk_size=10 --policy.n_action_steps=10`, relative end-effector control.
- **The adapter supports standard MolmoAct2 only, not MolmoAct2-Think.** Think must be studied through the authors' code.
- Use the released `norm_stats.json`: quantiles recomputed from a dataset are approximate and not identical to the authors' statistics. Camera order, augmentation and gripper handling must also match.
- **SO-100/101 joint signs and zero offsets need a physical frame conversion.** Padding does not do it.

## Cross-check against the primary

- Paper per-suite LIBERO (97.8 / 100.0 / 97.8 / 93.2, mean 97.2), the 36-layer expert, the 2,048-token vocabulary, width-32 padding, one-second chunks, the 10×10 depth grid, target-token masking, and insulation in post-training but not in fine-tuning: all match the [paper page](molmoact2-paper.md) and the PDF.
- **The LeRobot checkpoint (98.25%) scores above the paper's MolmoAct2-Think (98.1%)**, with no depth reasoning, after 10k more fine-tuning steps. On the Long suite the extra training adds 3.4 points, more than the 2.2 points the [entity page](../entities/molmoact2.md) credits to Think there. The entity page already notes that Think's +0.9 mean gain is not statistically established. This table is further reason to doubt it: a modest change in training recipe moves LIBERO by more than the depth mechanism does.
- For scale, the paper's own LIBERO fine-tune was 50K updates on 32 H100s at global batch 64, with the best checkpoint at 40K. The LeRobot run adds 10k steps at a global batch of 256.
- Seeed does not mention the naming differences recorded on the paper page (Molmo2-ER, OpenFAST), the 55.79 Hz inference figure, or any real-robot result.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [MolmoAct2](../entities/molmoact2.md) · [Ai2](../entities/ai2.md) · [LeRobot](../entities/lerobot.md) · [LIBERO](../entities/libero.md) · [FAST](../entities/fast-action-tokenization.md) · [YAM](../entities/yam.md) · [SO-ARM101](../entities/so-arm101.md) · [DROID](../entities/droid.md)

## Concepts touched

[Per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md) · [Adaptive depth reasoning](../concepts/learning/adaptive-depth-reasoning.md) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [Flow matching](../concepts/learning/flow-matching.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- How many episodes per suite back the 98.25%? Without that, the 1.05-point gain over the paper cannot be tested.
- Would the same 10k extra steps applied to MolmoAct2-Think-LIBERO lift it too, or does the Think advantage disappear once the baseline is trained longer?
- Seeed says SO-100/101 needs a joint sign and zero-offset conversion. The [SO-100/101 model card page](molmoact2-so100-101-model-card.md) is where that convention should be checked before running the checkpoint on an arm.
