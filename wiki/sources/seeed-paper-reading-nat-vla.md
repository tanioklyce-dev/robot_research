---
title: "NAT VLA: Moving Before the Full Action Chunk Is Ready (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_nat_vla/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_nat_vla/
local_path: raw/2026-12-06-seeed-paper-reading-nat-vla.md
sha256: 524d0552b8fe255b54a60d1c729cf6d415b739c7ce20a3b0b5ec13bcc2ab43df
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-12-01
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, nat-vla, action-tokenization, causal-tokenizer, streaming-decoding, real-time-chunking, fsq, fast, inference-latency, lightweight-vla, lerobot]
---

## Summary

A teaching walkthrough of **NAT** ("NAT: Scaling Causal Neural Action Tokenizers Across Embodiments", Ahad Jawaid, Alexander Swerdlow and Yu Xiang, arXiv 2611.28873v1), from Part 2 of [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives series](seeed-paper-reading-getting-started.md). NAT is a learned discrete action tokenizer whose tokens are **ordered by when their actions can be decoded**. A policy that emits NAT tokens can hand the first eight steps of a 32-step chunk to the robot after four tokens, while it is still generating the rest. The paper pairs the tokenizer with a 450M-parameter VLA and reports **19.0 ms to first actions** against 97.5 ms for a [FAST+](../entities/fast-action-tokenization.md) policy on the same backbone.

> [!note] Secondary source; the primary is not in the wiki
> No page in the wiki cites arXiv 2611.28873, NAT, or the `nat_vla` LeRobot policy (searched by arXiv id, name and author). Every figure below is as relayed by Seeed, which cites the paper's table numbers. Seeed states the experiments follow arXiv v1 and the integration follows LeRobot main.

## Key claims

### The tokenizer
- NAT builds on the Neural Action Codec (NAC). An encoder compresses an action chunk into continuous latents. **Multi-scale finite scalar quantization (MS-FSQ)** turns them into discrete codes. A decoder with a linear output layer reconstructs the trajectory. The training loss is mean squared reconstruction error on normalised chunks.
- **Causality is what enables streaming.** The encoder uses left-padded convolutions and a forward LSTM. Decoder convolutions, attention and normalisation are limited in time, so the output for latent `t` depends only on quantised latents up to `t`.
- The multi-scale quantizer starts with a coarse time window and lets finer stages encode the residual.
- Action dimensions are split into **groups of up to seven**, zero-padded, with padding masked out of the loss. A 14-dimensional bimanual robot is two groups. A 17-dimensional robot is three (7, 7, 3).

### How 32 steps become 14 tokens (Universal NAT, one group)
Four latents of eight steps each. The coarsest stage uses one token per two latents. The other three stages use one token per latent.

| Tokens generated | Steps that become available | Tokens so far |
|---|---|---|
| 1–4 | 1–8 | 4 |
| 5–7 | 9–16 | 7 |
| 8–11 | 17–24 | 11 |
| 12–14 | 25–32 | 14 |

Later tokens do not change steps already decoded. At 30 Hz, 32 steps is about 1.07 s.

### Training data and stages
| Stage | Data | What is trained |
|---|---|---|
| Tokenizer | **156 datasets**, about **49,000 hours** of motion from robots, simulation, handheld grippers and human hands | NAT, by reconstruction |
| VLA pretraining | A seven-robot mixture of about **1,843 hours**, including SO-100/101, bimanual YAM and DROID | **LFM2-VL-450M** predicting action tokens, with NAT frozen |
| Fine-tuning | Target robot and task demonstrations | The VLA |

### Token-prefix real-time chunking
- Streaming shortens the wait inside a chunk. Real-time chunking (RTC) handles the boundary between chunks.
- Method: take the actions still to be executed from the old chunk, place them at the start of a new chunk, encode their tokens, **hold those tokens fixed**, and generate the remaining tokens from a fresh observation.
- The prefix is an approximate reconstruction because quantisation is lossy.
- Continuity (paper Appendix Table XVII, mean absolute change in normalised actions): RTC lowers the jump across a chunk boundary **from 0.126 to 0.065**. The change between adjacent steps inside a chunk is 0.031. Seeed notes this is a smoothness measure, not task success.

### Results (paper)
**Tokenizer transfer to held-out embodiments (Table I).** The evaluation robots are held out of tokenizer training. The downstream policies still train on the benchmark's demonstrations.
- Four-benchmark average: **NAT 47.0%, FAST 43.4%**. NAT leads on LIBERO-Long and RoboCasa. **FAST leads on Meta-World, and OAT leads on RoboMimic.**
- This table uses standard NAT at 28 tokens per group. The VLA experiments use Universal NAT at 14.
- Training the tokenizer on **human hand motion only** changes LIBERO-Long from 77.9% to 74.4% (Table II).

**NAT VLA against FAST+ VLA, same LFM2-VL-450M backbone (Table V).**
- Four simulation benchmarks, executing through tokens: **NAT 61.4%, FAST+ 37.4%**.
- Fine-tuning NAT straight from the base VLM gives 54.9%, so robot pretraining adds 6.5 points.

**Real robot (Table VII).** Trossen AI Solo arm, four tasks, 10 trials each: **NAT 55%, FAST+ 35%** on average. **On placing grapes on a plate NAT scores 20% and FAST+ 70%.**

**Latency (Table VI; RTX 4090, batch size 1, CUDA Graphs).**

| Inference path | First actions available | Full chunk available |
|---|---|---|
| NAT tokens | **19.0 ms** | 39.5 ms |
| FAST+ tokens | 97.5 ms | 97.5 ms |
| Experimental NAT VLA flow-matching expert | 42.0 ms | 42.0 ms |

- The experimental flow-matching expert raises the four-benchmark mean to **73.6%**, against 61.4% for the token route. Seeed notes the flow experiments add mid-training and change the recipe, so this compares two routes and not one variable.
- **LeRobot's released `nat_vla` policy exposes the token route only.**

### LeRobot integration (LeRobot main)
- `--policy.type=nat_vla` initialises from **`ahad-j/nat-vla-450m`**. Install with `pip install -e ".[nat_vla,training,libero]"`.
- `--policy.setup` and `--policy.control_mode` are **text descriptions** of the robot and control convention (for example `"single franka robotic arm in libero"` and `"delta end-effector pose"`).
- The default tokenizer has `chunk_size=32`. `n_action_steps` sets how many steps are consumed per prediction.
- LIBERO example: `--dataset.repo_id=lerobot/libero --batch_size=64 --steps=50000`. On a 24 GB GPU: `--batch_size=16`, four gradient-accumulation steps, `--steps=200000`.
- Normalisation: actions need min and max. State uses the 1st and 99th percentiles by default.
- **Limits of the default tokenizer:** token-prefix RTC supports **at most seven action dimensions** and prefix lengths of 8, 16 or 24 steps. Synchronous RTC needs `rtc_steps ≤ n_action_steps ≤ chunk_size − rtc_steps`, for example `n_action_steps=16`, `rtc_steps=8`. **Multi-group actions arrive as a full chunk. Streaming is available for a single group only.**
- Licences: the base model card lists the **LFM Open License v1.0** for the weights. The LeRobot integration is Apache 2.0.
- The official example uses an SO-100. Seeed says a checkpoint fine-tuned on the target robot is needed for hardware.
- **Seeed reports no LeRobot reproduction score.** The example evaluates one LIBERO suite, and Seeed notes the paper's joint experiment spans four different benchmarks.

## How this relates to what the wiki already says

- The wiki's FAST figure for decode time is about **750 ms** per 1 s chunk for π0-FAST on an RTX 4090 ([FAST entity](../entities/fast-action-tokenization.md), from the Knowledge Insulation paper). NAT's FAST+ baseline here is **97.5 ms**. These are not in conflict: the backbones differ by about a factor of seven in size (π0-FAST's 3B-class VLM against a 450M VLM), and this measurement uses CUDA Graphs.
- LeRobot already has an RTC module with "guided" and "trained" modes for flow-matching policies ([LeRobot entity](../entities/lerobot.md)). NAT's token-prefix RTC is a third mechanism, for discrete-token policies: it fixes a token prefix where the others guide or inpaint a continuous prefix.
- The seven-dimension limit means the default checkpoint can stream for a single arm with a gripper (the [reBot Arm B601](../entities/rebot-arm-b601.md) and [SO-ARM101](../entities/so-arm101.md) are within it) and cannot stream for a bimanual or mobile-base action space.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [FAST / π0-FAST](../entities/fast-action-tokenization.md) · [Liquid AI](../entities/liquid-ai.md) (maker of the LFM2-VL-450M backbone) · [LeRobot](../entities/lerobot.md) · [LIBERO](../entities/libero.md) · [RoboCasa](../entities/robocasa.md) · [Meta-World](../entities/metaworld.md) · [DROID](../entities/droid.md) · [YAM](../entities/yam.md) · [SO-ARM101](../entities/so-arm101.md) · [reBot Arm B601](../entities/rebot-arm-b601.md)

NAT, NAC, OAT, RoboMimic and the Trossen AI Solo have no entity pages. Seeed gives no affiliation for the authors.

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) (one tokenizer across action widths) · [Flow matching](../concepts/learning/flow-matching.md) (the experimental expert) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) (related by name only: NAT tokenises recorded robot actions, not actions inferred from video)

## Open questions

- 19.0 ms is time to the first eight steps at batch size 1 on an RTX 4090 with CUDA Graphs. No edge-device figure is given.
- The token route scores 61.4% and the flow route 73.6% on the same benchmarks. Streaming's latency advantage comes with a 12-point success gap in the paper's own comparison, and LeRobot ships only the slower-scoring route.
- NAT loses to FAST+ by 50 points on the grape task at 10 trials. Seeed's explanation is that low offline reconstruction error can still leave a consequential offset at the gripper. Whether this is a general weakness on fine contact is not tested.
- The held-out-embodiment comparison averages 47.0% against 43.4% with the lead changing by benchmark. Seeed gives no trial counts, so whether the average gap is significant cannot be judged here.
- Which benchmarks make up the "four simulation benchmarks" in Table V is not stated in Seeed's text.
