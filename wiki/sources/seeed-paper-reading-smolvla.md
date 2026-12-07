---
title: "SmolVLA: How Lightweight Models Learn Robot Actions Efficiently (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_smolvla/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_smolvla/
local_path: raw/2026-12-06-seeed-paper-reading-smolvla.md
sha256: da2bb6aacdb78c7e97b1a274fac71c94c9442c2d92a436a2cc6191b0e430c6b0
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, smolvla, lightweight-vla, flow-matching, async-inference, community-datasets, ablations, so-arm100, lerobot]
---

## Summary

A teaching walkthrough of the [SmolVLA paper](smolvla-paper.md) (arXiv 2506.01844), from Part 2 of [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives series](seeed-paper-reading-getting-started.md). It covers the three contributions in order: the truncated-VLM architecture with an alternating cross-attention and causal self-attention action expert, pretraining on cleaned community data, and asynchronous inference. Its most useful part for this wiki is the **ablation and async results**, which the existing paper page does not record. Several of the page's results tables are images and were not captured, so some results appear only as prose.

> [!note] Secondary source; the primary is already in the wiki
> The [SmolVLA paper page](smolvla-paper.md) is the authority and the PDF is in `raw/`. Every number Seeed quotes was checked against the PDF during this ingest and matches. The cross-check found one error, and it is in the wiki's paper page, not in Seeed's text (see below).

## Key claims

### Architecture
- A VLM plus an action expert. The VLM supplies conditioning features. The action expert turns a noisy action chunk into actions by flow matching.
- **64 visual tokens per frame.** SmolVLM-2's image tiling is disabled, the global image is kept, and pixel shuffle reduces the token count. Seeed notes this may lose small-object detail.
- **Only the first half of the VLM's layers is run** (`N = L/2`, the first 16 language-model layers in the main model). Seeed stresses this keeps the first half, not alternating layers, and that the ablations favour it over swapping in a smaller VLM because width is preserved.
- The action expert **alternates cross-attention** (action tokens query VLM features) **and causal self-attention** (action tokens attend to earlier action tokens only).
- About **450M parameters, of which about 100M are the action expert**. The VLM is frozen during training.

### Community-data pretraining
- Selection is by robot type, episode count, quality and frame coverage. The total is about **23,000 trajectories**, which the paper puts at roughly an order of magnitude below other VLAs.
- Task labels such as "task desc", "Hold" and "Up" are rewritten by **Qwen2.5-VL-3B-Instruct** from sampled frames into short sentences that begin with an action verb.
- Camera names are remapped by hand to a fixed order, **top, wrist, side** (`OBS_IMAGE_1..3`). The same name (`images.laptop`) can mean an overhead camera in one dataset and a wrist camera in another. Extra views are dropped.

### Asynchronous inference
- A `RobotClient` executes actions from a queue. A `PolicyServer` computes chunks. The client requests a new chunk **when the fraction of the chunk remaining falls below `g`**: `|A_t| / n < g`.
- `g = 0` waits for an empty queue (synchronous, with pauses). `g = 1` requests nearly every cycle. The paper illustrates `g = 0.7`.
- Near-duplicate observations (joint-space distance below `ε`) are skipped, except when the queue is empty.

### Training configuration
| Item | Setting |
|---|---|
| Image resolution | 512 × 512 |
| Pretraining steps | 200K |
| Global batch size | 256 |
| Optimizer, learning rate | AdamW, 1e-4 decaying to 2.5e-6 |
| Action chunk | 50 steps |
| Flow-matching steps | 10 |
| Total project compute | about 30K GPU hours |

Pretraining used four GPUs for batch size. The authors say the model can be trained on one.

### Results (paper)
- **LIBERO:** the 0.45B model's average is above 3.3B π0 and 7B OpenVLA. The 2.25B variant is higher again by a smaller margin.
- **Meta-World:** 57.3 at 0.45B, 68.24 at 2.25B.
- **SO100 real robot:** π0 scores 100 on pick-and-place, and SmolVLA is ahead on stacking and sorting and on the average.
- **SO101:** no SO101 data in pretraining. After fine-tuning, SmolVLA beats ACT.
- **What pretraining adds (SO100, average success):** single-task 40.0, multi-task 51.7, multi-task with community pretraining **78.3**.

**Synchronous against asynchronous inference (SO100):**

| Mode | Pick-Place | Stacking | Sorting | Average | Mean completion time | Tasks completed in a fixed time |
|---|---|---|---|---|---|---|
| Sync | 75 | 90 | 70 | 78.3 | 13.75 s | 9 |
| Async | 80 | 90 | 50 | 73.3 | 9.70 s | 19 |

Seeed's reading: async is about 30% faster and more than doubles throughput, but "should not be described as universally more accurate". Sorting falls from 70 to 50.

### Ablations (paper, LIBERO average success)
| Question | Variants | Result |
|---|---|---|
| Attention in the action expert | Cross only / self only / alternating | 79.0 / 74.5 / **85.5** |
| Self-attention mask | Bidirectional / causal | 67.5 / **74.5** |
| Where state enters (with cross-attention) | Prefix, into the VLM / suffix, into the expert | **80.3** / 73.3 |
| Objective, long-horizon suite only | Regression / flow matching | 38 / **53** |
| Steps executed of a 50-step chunk | All 50, open loop | 51.8 |

- Chunk length: 10 to 50 is the useful range.
- Seeed's caveat on state placement: the self-attention-only variant does not show the same trend, so "prefix state works better in the chosen VLM-conditioned design", not in general.
- Predicting 50 and executing 10 before re-observing is the recommended pattern.

### Limitations (as relayed)
- Pretraining is mainly SO100. SO101 transfer is by fine-tuning, not broad cross-embodiment pretraining.
- 23,000 trajectories against close to a million for OpenVLA-class models.
- SmolVLM-2 was pretrained largely on documents and OCR. Whether that suits spatial reasoning is open.
- Real tasks are short. The method is imitation only.

### LeRobot integration
- `--policy.path=lerobot/smolvla_base` loads the pretrained checkpoint for fine-tuning.
- `--rename_map` maps the dataset's camera names onto the `camera1`, `camera2`, `camera3` names the checkpoint expects.
- Seeed reports no reproduction score.

## Cross-check against the primary

Checked against `raw/2506.01844v1.pdf`: Tables 2, 3, 5, 6, 7, the state-placement and objective ablations, Figure 5 (sync and async) and §3.3. All of Seeed's numbers match.

> [!warning] Contradiction: what `g = 0.7` means
> The wiki's [SmolVLA paper page](smolvla-paper.md) says of `g = 0.7`: *"Trigger new chunk when 70% of current chunk consumed; ~30% overlap absorbs prediction errors."*
> Seeed says the client requests a new chunk "when the remaining action proportion falls below g: |A_t| / n < g".
> The paper (§3.3) agrees with Seeed: *"Asynchronous inference (g = 0.7). Allowing the client to consume a fraction of roughly 1 − g = 0.3 of a queue A_{t−1} before triggering inference for a new action queue."*
> So at `g = 0.7` the request fires after about **30%** of the chunk is consumed, with about 70% still queued. The paper page has the fraction inverted.

- The paper page records the pretraining effect as 51.7 → 78.3. Seeed adds the single-task figure (40.0), which is in the paper's Table 5.
- The paper page lists π0 on SO100 as 3.5B and on LIBERO as 3.3B. Both labels are in the paper. Seeed's "roughly one-seventh as many parameters" follows the paper's "∼7×".
- **The async stack described here has since been removed from LeRobot.** `lerobot.async_inference` was replaced in v0.7.0 by `lerobot-policy-server` with a remote rollout client ([release notes](lerobot-v0-7-0-release.md), [remote inference docs](lerobot-remote-inference-docs.md)). Seeed's page describes the paper's design and does not mention the change.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [SmolVLA](../entities/smolvla.md) · [SmolVLM](../entities/smolvlm.md) · [LeRobot](../entities/lerobot.md) · [Hugging Face](../entities/hugging-face.md) · [π0](../entities/pi-zero.md) · [OpenVLA](../entities/openvla.md) · [ACT](../entities/act.md) · [Qwen](../entities/qwen.md) · [LIBERO](../entities/libero.md) · [Meta-World](../entities/metaworld.md) · [SO-ARM101](../entities/so-arm101.md)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Imitation learning](../concepts/learning/imitation-learning.md)

## Open questions

- The async result is a throughput gain with a 5-point lower average and a 20-point drop on sorting. Seeed gives no trial count and no explanation for the sorting drop.
- Executing all 50 steps open loop scores 51.8 on LIBERO. LeRobot's `multi_task_dit` defaults to 24 open-loop steps ([Seeed's reading](seeed-paper-reading-multi-task-dit.md)). Neither source says where the loss begins.
- The ablations are trained without robot pretraining (paper §4.7) and their reference configuration averages about 80 on LIBERO, against 87.3 in the main table. Ablation deltas should not be added to headline scores.
