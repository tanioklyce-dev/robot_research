---
title: "GR00T 2: How World-Action Modeling Supports Generalization and Adaptation (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_gr00t_2/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_gr00t_2/
local_path: raw/2026-12-06-seeed-paper-reading-gr00t-2.md
sha256: c80f9e8278e8cbd1f888aa6c611a231826119311df3b536fac6c378c4a783149
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-10
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, gr00t-2, world-action-model, nvidia-gear, human-video, x-adapt, umi, lora, grpo, agentic-robotics, gr00t-2-turbo, sonic, jetson-thor]
---

## Summary

A teaching walkthrough of NVIDIA's [GR00T 2 whitepaper](gr00t-2-whitepaper.md), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series, published the day after the whitepaper. It follows one path from joint video-action training, through cross-embodiment transfer and few-shot adaptation, to agentic control and onboard whole-body execution. Its recurring discipline is to separate what the foundation model contributes from what the surrounding system contributes (alignment, post-training, a reasoning agent, a whole-body controller).

> [!note] Secondary source; the primary is already in the wiki
> The [whitepaper page](gr00t-2-whitepaper.md) is the authority for every number here. This page adds little new fact. Its value is the cross-check below and a clean statement of which results are selected, combined-system, or progress rather than success.

## Key claims

- **Joint prediction.** One shared transformer generates future video latents and an action chunk. Action tokens attend to video tokens, including the future being generated. History in NVIDIA's demonstration is 0.8 s. Video-only samples still supervise the video branch, which is how human footage trains a robot policy.
- **Data.** 402,730 h of filtered [Human-1M](../entities/human-1m.md) video, 10,184 h of [UMI](../entities/umi.md) demonstrations over 2,897 tasks, about 23,500 h of robot teleoperation.
- **Three training stages:** single-view video pretraining from a video diffusion model, multi-view video-action training with per-embodiment modules, then robot-upweighted video-action training.
- **Human-video scaling (72 Dexter tasks):** mean *task progress* rises from 64% to 77% in generated rollouts and from 50% to 70% on the robot as human video goes from 0% to 100%. Seeed notes that training amount also changes across the settings, so data and compute are not separated.
- **X-Adapt:** the target task is demonstrated only by a person or a handheld device, and the robot contributes task-agnostic play data. Filter-paper setup succeeds in 65% of 20 trials. **The four lab tasks range from 10% to 65%.** A UMI-only toy dump-truck assembly transfers to [YAM](../entities/yam.md) at 6/10.
- **Few-shot (Dexter-50):** 40% / 71% / 95% trial success with 0 / 1 / 5 demonstrations. Five demonstrations are under three minutes of data, and the LoRA run takes about 30 minutes on one RTX 5090. Seeed repeats the selection caveat: the 50 tasks were drawn from those that reached at least 80% after five demonstrations.
- **Real-world RL:** on fixed-pipe fittings, cable insertion and charger insertion, supervised fine-tuning gives 66%, 76% and 40%. GRPO-induced self-imitation gives 88%, 94% and 96%, at 50 trials each.
- **Agentic GR00T 2:** a reasoning agent calls the model through a WAM API on a shared tool server, with [code-as-policy](../concepts/agents/code-as-policy.md) recovery tools. Long-horizon assembly: SFT 69 / 51 / 23, with DAgger corrections 84 / 71 / 78, with agentic recovery 98 / 97 / 97 (out of 100, toy plane / tractor / Hot Wheels car). Some runs were marked complete with screws not fully tightened.
- **Visual steering (YAM, 90 trials per setting):** task instruction alone 40%, planner step instructions 66%, step instructions plus visual marks 92%. Long-horizon: 17/20 waste sorting, 3/10 board disassembly.
- **Turbo on the [Unitree G1](../entities/unitree-g1.md):** about 38 ms per prediction on an RTX 5090 and 124 ms on the onboard [Jetson Thor](../entities/jetson-thor.md) in the optimised configuration. It plans about once per second in 1.6 s chunks, and [SONIC](../entities/gear-sonic.md) tracks them at 50 Hz. Results: 48/48 popcorn serving, 28/30 table clearing, 14/30 whole-body cleaning. Adding simulated demonstrations raises out-of-distribution G1 success from 6.7% to 63.3% (GR00T 1.7 reaches 40.0%).
- **Turbo versus GR00T 2, task by task:** Turbo wins two of six YAM tasks (fixed-pipe fittings, circuit-breaker wire insertion) and trails on four. On Dexter it trails on five of six and ties one.
- **Digital twins:** over 25 YAM tasks and 14 policies, simulated and real success correlate at Pearson 0.92.

## Cross-check against the primary

| Point | Seeed | [Whitepaper](gr00t-2-whitepaper.md) | Verdict |
|---|---|---|---|
| Turbo's size | "a smaller joint video-action Transformer with 2B parameters" | *"Turbo keeps the 2B transformer that models video and actions jointly but encodes video with a higher-compression VAE"* | **Seeed's "smaller" is wrong.** The transformer is the same size; the saving is fewer visual tokens |
| Human-only lab tasks | four tasks, 10% to 65% | 65%, 30%, 10% and 50% of 20 trials on four tasks | Seeed is right. The wiki's [WAM page](../concepts/world-models/world-action-model.md) said three and has been corrected |
| Human-video scaling | task progress only (50% → 70% real) | also reports *success* 18% → 41%, at 3 rollouts per task | Omission: the lower success figures are dropped |
| Real-world RL | three tasks | four tasks; the fourth goes 58% → 98% | Omission |
| Truck assembly | 6/10 UMI-only on YAM | the 65% few-shot figure used an easier revised scene set (35% on the original) | Different result; Seeed does not mention the scene revision |
| Latency | 38 ms / 124 ms, "full inference setup" | G1 checkpoint with fewer denoising steps and FP8; 720 ms unoptimised on Thor | Consistent, less specific |

> [!warning] Contradiction
> Seeed describes GR00T 2 Turbo as a *smaller* transformer. The whitepaper says Turbo **keeps** the 2B transformer and changes only the video VAE. The primary wins.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [NVIDIA GEAR](../entities/nvidia-gear.md) · [Human-1M](../entities/human-1m.md) · [UMI](../entities/umi.md) · [YAM](../entities/yam.md) · [Unitree G1](../entities/unitree-g1.md) · [Jetson Thor](../entities/jetson-thor.md) · [GEAR-SONIC](../entities/gear-sonic.md) · [VLA-JEPA](../entities/vla-jepa.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Flow matching](../concepts/learning/flow-matching.md) · [RL for flow-matching VLAs](../concepts/learning/rl-for-flow-matching-vlas.md) · [Code as policies](../concepts/agents/code-as-policy.md)

## Open questions

- Seeed places GR00T 2 in a design lineage: VLA-JEPA uses future prediction to improve representations, LingBot-VA uses it for control, GR00T 2 scales joint modelling. LingBot-VA has no page in this wiki.
- None of the experiments isolates how much gain comes from future prediction itself, a point Seeed makes twice and the whitepaper concedes.
