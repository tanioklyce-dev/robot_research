---
title: "GR00T N1: How a Dual-System Architecture Supports Generalist Humanoid Control (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_gr00t_n1/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_gr00t_n1/
local_path: raw/2026-12-06-seeed-paper-reading-gr00t-n1.md
sha256: e03d0e70d9dd91f6eeeb64f40c5200f039a024593e3431992aa274b1215bad79
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, groot, gr00t-n1, nvidia, dual-system, data-pyramid, flow-matching, neural-trajectories, latent-actions, gr00t-n1-7, lerobot]
---

## Summary

A teaching walkthrough of the [GR00T N1 paper](groot-n1-paper.md) ("GR00T N1: An Open Foundation Model for Generalist Humanoid Robots", arXiv 2503.14734), from Part 4 ("Generalist VLA & Cross-Embodiment Adaptation") of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It is written for readers who have trained ACT with LeRobot and frames N1 as the same learning loop with a pre-trained foundation, a language input and an embodiment-specific interface. It is a qualitative summary: it relays the architecture and data-scale figures but **none of the paper's success rates**.

> [!note] Secondary source; the primary is already in the wiki
> The [GR00T N1 paper page](groot-n1-paper.md) is the authority and the PDF is in `raw/`. Every number Seeed quotes matches it. The primary page is the more detailed of the two. This page adds the benchmark task counts and the post-training settings, both confirmed against the PDF, and a warning that the page's LeRobot commands are for **N1.7, not N1**.

## Key claims

### Architecture
- **System 2** is the [Eagle](../entities/eagle-vlm.md)-2 VLM. Images enter at 224×224 and yield 64 tokens per frame. Features are taken from **layer 12**, not the final layer, which the authors found faster and better for downstream success. It runs at about 10 Hz on an NVIDIA L40.
- **System 1** is a diffusion transformer trained with [flow matching](../concepts/learning/flow-matching.md). Chunk length **H = 16**, and **K = 4** forward-Euler steps at inference.
- The two are joined by cross-attention and trained jointly.
- The VLM and DiT are shared across robots. The **state encoder, action encoder and action decoder are embodiment-specific**. Seeed's point: zero-padding vectors to equal length is not cross-robot learning unless each dimension's meaning is known.
- **GR00T-N1-2B: 2.2B parameters, about 1.34B in the VLM. A 16-step chunk takes about 63.9 ms on an L40.**

### Data
- The data pyramid: web data and human video at the base, simulation and neural trajectories in the middle, real robot data at the top.
- Action-less video is made usable two ways: **latent actions** (codes learned from visual change) and an **inverse dynamics model** that infers pseudo-actions between frames.
- **Neural trajectories:** 88.4 hours of internal teleoperation expanded to **827.3 hours** of generated video, filtered by a language model and rules.
- **Simulation:** DexMimicGen produces about **780,000 trajectories, roughly 6,500 hours**.
- Pre-training corpus: **8,375.7 hours, 592.9M frames**. About **50,000 H100 GPU hours**.

| Setting | Pre-training | Post-training |
|---|---|---|
| Batch size | 16,384 | 128 or 1,024 |
| Gradient steps | 200,000 | 20,000 to 60,000 |
| Data | Multiple embodiments | One embodiment or task |

### Experiments
- Simulation: [RoboCasa](../entities/robocasa.md) Kitchen (**24 tasks**), DexMimicGen cross-embodiment suite (**9 tasks**), GR-1 Tabletop (**24 tasks**). Post-training uses 30, 100 or 300 demonstrations per task. Baselines are BC-Transformer and [Diffusion Policy](../entities/diffusion-policy.md).
- Real [Fourier GR-1](../entities/fourier-gr-1.md) tasks: pick-and-place, articulated objects, industrial manipulation, multi-robot cooperation.
- Trend as Seeed states it: the pre-trained prior helps most when data is scarce, Diffusion Policy narrows the gap with more data, and "in some settings, about 10% of task data approaches Diffusion Policy trained with all data".
- Neural trajectories improve some tasks. IDM labels "often" connect more directly to real action spaces than latent codes.
- **Catastrophic forgetting:** the pre-trained model performs a spontaneous left-to-right handover that can disappear after narrow post-training.
- Limits: mostly short tabletop tasks, limited spatial reasoning, physically inconsistent synthetic video, forgetting in post-training.

### LeRobot integration
- **The commands on this page target N1.7 and, per Seeed, "do not apply to original N1 or N1.5 checkpoints".**
- `--policy.type=groot --policy.base_model_path=nvidia/GR00T-N1.7-3B`.
- `--policy.embodiment_tag=new_embodiment`, the tag from the official SO-101 example.
- `--policy.chunk_size=16 --policy.n_action_steps=16`.
- The paper's appendix extends the LeRobot dataset format with `modality.json`, which records what each state and action dimension means, whether targets are absolute or incremental, and the rotation representation.
- Seeed gives no reproduction score. For hands-on N1.7 work it points to its reBot course.

## Cross-check against the primary

- **Agree:** 2.2B and 1.34B, 63.9 ms on an L40, 224×224 and 64 tokens per frame, layer 12, H = 16, K = 4, 10 Hz for System 2, 88.4 h → 827.3 h, 780k trajectories and 6,500 h, 8,375.7 h and 592.9M frames, 50k H100 GPU-hours, batch 16,384 for 200k steps, the handover forgetting result.
- **New and confirmed in the PDF:** task counts of 24, 9 and 24; post-training batch 128 or 1,024 and 20,000 to 60,000 steps (the default is 1,024 for 60k steps, with 128 for the DexMimicGen suite).
- **Omission that changes the reading.** Seeed gives no success rates. The [primary page](groot-n1-paper.md) has them: 45.0% simulation average at 100 demonstrations against 33.4% for Diffusion Policy, and 76.8% against 46.4% on the real GR-1. Seeed's "about 10% of task data approaches Diffusion Policy trained with all data" is the real-robot result of 42.6% against 46.4%.
- **Omission: 6,500 hours of simulation is not what was trained on.** Seeed quotes 780k trajectories and 6,500 hours next to the 8,375.7-hour corpus without noting that the corpus contains 1,742.6 hours of simulation. The primary page records a 540k-demonstration pre-training set.
- **Omission: the 120 Hz figure.** Seeed says only that the action system outputs "at a higher rate" than System 2. The paper says 120 Hz.
- **LAPA against IDM.** The primary page is more specific than Seeed's "often": latent actions win at 30 demonstrations and IDM pseudo-actions win at 100 to 300.
- **Teleoperation hardware naming.** Seeed lists "Manus, VIVE, Apple Vision Pro, Leap Motion". The primary page lists "VIVE Ultimate Tracker + Xsens Metagloves". Both are in the paper: the body text says Xsens Metagloves and a figure label says "Manus Glove + VIve Ultimate Tracker". This is naming, not a disagreement.
- **Chunk size 16 for N1.7.** The [GR00T entity page](../entities/nvidia-groot.md) records N1.7's action horizon as expanded from 16 to 40 and already notes that the reBot configuration trains at 16. Seeed's `chunk_size=16` is consistent with that note.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [NVIDIA GEAR](../entities/nvidia-gear.md) · [Eagle VLM](../entities/eagle-vlm.md) · [Fourier GR-1](../entities/fourier-gr-1.md) · [RoboCasa](../entities/robocasa.md) · [MimicGen](../entities/mimicgen.md) (DexMimicGen) · [Diffusion Policy](../entities/diffusion-policy.md) · [ACT](../entities/act.md) · [Franka Panda](../entities/franka-panda.md) · [LeRobot](../entities/lerobot.md)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) · [Generative data augmentation](../concepts/learning/generative-data-augmentation.md) · [Continual learning and catastrophic forgetting](../concepts/learning/continual-learning.md) · [Sim-to-real transfer](../concepts/learning/sim-to-real-transfer.md) · [Control abstraction levels](../concepts/robotics/control-abstraction-levels.md)

## Open questions

- Seeed teaches the N1 paper but ships N1.7 commands. N1.7 has a different backbone and action space, so the N1 numbers here (2.2B, 63.9 ms, K = 4) should not be read as N1.7 properties.
- Seeed's evaluation checklist adds "retention of pre-trained capabilities" to on-robot success. Neither Seeed nor the paper gives a way to measure it.
