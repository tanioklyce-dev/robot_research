---
title: "π0: How Flow Matching Connects Vision and Language to Robot Actions (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_pi0/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_pi0/
local_path: raw/2026-12-06-seeed-paper-reading-pi0.md
sha256: 1680a72dcbb284379585c1a7b0574a09e271826cde6f0b5c80403f84e15fb005
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, pi-zero, pi0, physical-intelligence, flow-matching, action-expert, paligemma, cross-embodiment, action-chunking, lerobot]
---

## Summary

A teaching walkthrough of the [π0 paper](pi-zero-paper.md) ("π0: A Vision-Language-Action Flow Model for General Robot Control", arXiv 2410.24164), from Part 3 ("π Robot Foundation Models") of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It follows the paper section by section and is most useful for the engineering detail the wiki's primary page does not carry: the data mixture in timesteps, the 18-dimension padded action interface, the chunk length and how much of it is executed, the two experts' widths, and the three-block attention mask.

> [!note] Secondary source; the primary is already in the wiki
> The [π0 paper page](pi-zero-paper.md) is the authority, but it was built from the v1 HTML and records structure more than numbers. Nothing here contradicts it. Most numbers below are **not on the primary page and there is no π0 PDF in `raw/`**, so they are Seeed's paraphrase and unverified locally. Several Seeed sections (Prerequisites, "Conditional Flow Matching", "Combining Pre-Training and Post-Training") are figure-only and came through the text capture as bare headings.

## Key claims

All figures in this section are as relayed by Seeed.

### Model
- [PaliGemma](../entities/paligemma.md) backbone of about 3B parameters (the architecture figure gives about 400M for SigLIP and 2.6B for Gemma), plus an action expert of about 300M. Total about 3.3B.
- VLM expert: width 2048, 18 layers, MLP width 16,384. Action expert: width 1024, MLP width 4096. The narrower expert keeps the ten flow-matching passes cheap.
- The two experts have separate weights and exchange information in each layer's self-attention. Image and language tokens route to the VLM weights. State and noisy-action tokens route to the action-expert weights. Seeed describes this as a two-branch [mixture of experts](../concepts/learning/mixture-of-experts.md).
- **Block attention mask, three blocks:** [images, language] → [robot state] → [noisy action chunk]. Attention is bidirectional inside a block. Earlier blocks cannot read later ones. This keeps the prefix close to PaliGemma's pre-training distribution and lets the image, language and state keys and values be cached across the ten integration steps.
- Each noisy action is combined with a sinusoidal encoding of flow time through a three-layer MLP with a swish activation. State is linearly projected and enters the action expert as its own block.
- Seeed's caution: the PDF does not state an input image resolution or a per-image token count, and Seeed declines to infer them from PaliGemma defaults.

### Action interface
- Chunk length **H = 50**. The robot executes **16 or 25** steps, depending on platform, before observing again.
- Inference runs **ten Euler integration steps** from Gaussian noise.
- State and action are padded to **18 dimensions** (two six-DoF arms, two grippers, a mobile base and a liftable torso). Up to **three image slots**, with absent views masked. Only a robot's valid dimensions go to its controller.
- Design target: dexterous control at up to 50 Hz.

| Platform category | Image inputs | State / action |
|---|---|---|
| Single UR5e | Wrist + shoulder | 7D / 7D |
| Bimanual UR5e | Three views | 14D / 14D |
| Single Franka | Two views | 8D / 8D |
| Bimanual Trossen | Two wrists + base | 14D / 14D |
| Bimanual ARX / AgileX | Two wrists + base | 14D / 14D |
| Mobile Trossen / mobile ARX | Two wrists + base | 14D / 16D (two nonholonomic base controls) |
| Mobile Fibocom | Two arms + omnidirectional base | 14D / 17D (two translation, one rotation) |

Seven configuration categories are not seven physical robots. The added OXE data covers 22 robot types.

### Data
- Internal data: **903M timesteps**, 106M single-arm and 797M bimanual, over 68 tasks and seven configurations. The paper summarises total robot demonstrations as more than 10,000 hours.
- Open data (OXE, Bridge v2, [DROID](../entities/droid.md)) is **9.1% of the mixture**. It typically has one or two cameras and 2 to 10 Hz control.
- A task-robot group with `n` samples is weighted `n^0.43`, so heavily sampled groups such as laundry do not dominate.
- Language labels cover full tasks and segments of about two seconds, which is what lets a high-level VLM issue sub-task commands.
- Post-training data runs from about 5 hours for simple tasks to 100 hours or more for the hardest.

### Results
- **Direct prompting** on shirt folding, easy and hard table clearing, grocery bagging and toast removal: full π0 (700k steps) has the highest mean progress on all five. A **160k-step "parity" π0** still beats [OpenVLA](../entities/openvla.md) and [Octo](../entities/octo.md). A **π0-small** without VLM initialisation usually beats both baselines too, and full π0 beats π0-small by a wide margin. Seeed gives no per-task numbers.
- Seeed's caution: the full-model comparison is not compute-matched. Only the parity model addresses that.
- **Post-training on new tasks** (bowl stacking, towel folding, microwave loading, paper-towel replacement, Franka drawer loading; ten trials per task): π0 beats training from scratch overall. Gains are not monotonic in data. On microwave loading the five-hour setting is close to baseline and the one-hour setting shows a larger advantage.
- **Long-horizon tasks** of 5 to 20 minutes: pre-training plus post-training exceeds half the maximum score on every illustrated task.
- Stated limits: the authors do not know the ideal pre-training mixture or how much data a new task needs, and transfer to driving, navigation or legged motion is untested.

### LeRobot integration
- `--policy.type=pi0 --policy.pretrained_path=lerobot/pi0_base` loads the base weights for fine-tuning.
- `--policy.gradient_checkpointing=true` trades compute for training memory.
- `--policy.train_expert_only=true` freezes the VLM and trains only the action expert and projection layers.
- Seeed gives no reproduction score for π0.

## Cross-check against the primary

- **Agree:** PaliGemma 3B plus a roughly 0.3B expert for 3.3B total; seven configurations and 68 tasks; about 10,000 hours; OXE, Bridge and DROID in the mix; OpenVLA and Octo as baselines; a high-level VLM issuing sub-task commands.
- **Refines, does not contradict:** the [primary page](pi-zero-paper.md) and the [π0 entity](../entities/pi-zero.md) say the action expert uses a "full bidirectional attention mask". Seeed's account is that attention is bidirectional *within* the action block and blockwise causal across the three blocks. The primary page lists "3 RGB images" as input; Seeed says up to three, with missing views masked.
- **Baseline training length:** the primary page says OpenVLA was trained for 160k steps and Octo for 320k. Seeed says the 160k-step π0 parity model has "updates comparable to the baselines". These are compatible, and Seeed adds that full π0 ran 700k steps.
- **Edition:** Seeed's π0.5 page cites π0 as `2410.24164v4`. The wiki's primary page was built from the v1 HTML.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [π0](../entities/pi-zero.md) · [Physical Intelligence](../entities/physical-intelligence.md) · [PaliGemma](../entities/paligemma.md) · [LeRobot](../entities/lerobot.md) · [OpenVLA](../entities/openvla.md) · [Octo](../entities/octo.md) · [Open X-Embodiment](../entities/open-x-embodiment.md) · [DROID](../entities/droid.md) · [RT-2](../entities/rt-2.md) · [ACT](../entities/act.md) · [Diffusion Policy](../entities/diffusion-policy.md) · [Franka Panda](../entities/franka-panda.md)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [Imitation learning](../concepts/learning/imitation-learning.md)

## Open questions

- The numbers here (903M timesteps, 9.1%, `n^0.43`, widths, 16 or 25 executed steps) need a π0 PDF in `raw/` to be checked. The primary page's own open question about missing per-task figures is still open: Seeed does not give them either.
- Executing 16 or 25 of 50 predicted steps discards half or more of each chunk. Seeed does not say which platforms use which setting.
