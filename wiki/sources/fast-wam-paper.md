---
title: "Fast-WAM: Do World Action Models Need Test-time Future Imagination? (Yuan et al., 2026)"
type: source
url: https://arxiv.org/abs/2603.16666
local_path: raw/fast-wam_2603.16666v2.pdf
sha256: 4eea24883dcc4d8a5c0f760870f501baabb07db4eb65e5fd6c3b4b500601be8d
author: Tianyuan Yuan, Zibin Dong, Yicheng Liu, Hang Zhao
published: 2026-03-17
ingested: 2026-12-06
venue: "arXiv (cs.CV), v2 of 2026-03-23"
format: "paper, 13 pp (9 main + references + one appendix table). Affiliations: IIIS, Tsinghua University; Galaxea AI. Project page: yuantianyuan01.github.io/FastWAM."
tags: [fast-wam, world-action-model, video-co-training, wan, mixture-of-transformers, flow-matching, libero, robotwin, galaxea, inference-latency, towel-folding]
---

## Summary

**The primary source for [Fast-WAM](../entities/fast-wam.md).** The paper asks one question: does a [world-action model](../concepts/world-models/world-action-model.md) gain from *learning* to predict future video, or from *generating* it at test time? Existing WAMs entangle the two. Fast-WAM separates them with an attention mask. It co-trains a Wan2.2-5B video DiT on future video, but action tokens can never attend to future-video tokens, so at inference the future branch is removed and the video DiT runs **once** as an encoder of the current frame. Three controlled variants in the same framework (joint denoising, video-then-action, no video co-training) isolate the factors. Removing test-time imagination changes little. Removing video co-training costs 4.1 points on LIBERO, 8.0 on RoboTwin, and drops a real towel-folding task to 10% success.

The authors' own conclusion is hedged: the value of video prediction *"may lie"* in training-time representations.

## Key claims

### Method (§3)
- **Formulation.** Imagine-then-execute WAMs factor the policy through a sampled future, `p(a|o,l) = ∫ p(v|o,l) p(a|o,l,v) dv`. Fast-WAM models `p(a | z(o,l))` directly, where `z` is one forward pass of the video backbone (Eqs. 2–4).
- **Architecture.** Wan2.2-5B video DiT, its T5 text encoder and its video VAE, plus an action-expert DiT with the same architecture at hidden width 1024. **1B expert, 6B total.** The two are joined as a Mixture-of-Transformers with shared attention.
- **Three token groups and the mask (Fig. 2b).** Clean first-frame latents are the shared anchor and attend to nothing else. Noisy future-video tokens attend among themselves and to the anchor. Action tokens attend among themselves and to the anchor. *"Crucially, action tokens cannot attend to future video tokens."*
- **Loss.** `L = L_act + λ·L_vid`, both flow matching on the path `y_t = (1−t)y + tε` with velocity target `ε − y` (Eqs. 5–9). The paper does not state λ.
- **Inference.** Only the clean first-frame latents are kept. No future tokens are instantiated.
- **Variants (§3.3).** Fast-WAM-Joint allows attention between video and action tokens and denoises both. Fast-WAM-IDM generates video first and conditions actions on it, with noise augmentation on ground-truth video at p = 0.5 following LingBot-VA. A fourth variant keeps the Fast-WAM architecture and drops the video loss.

### Setup (§4.1–4.2)
- Action horizon 32. Video downsampled 4× in time, so 9 frames per chunk. Multiple cameras are concatenated into one image before the VAE.
- 10 denoising steps, CFG 1.0, logit-normal noise schedule. AdamW at 1e-4, mixed precision.
- **All latencies are on one NVIDIA RTX 5090D V2 (32 GB).**
- LIBERO: 20k steps, 2,000 evaluation trials. RoboTwin 2.0: 2,500 clean plus 25,000 randomized demonstrations, 30k steps, 100 trials per task per setting. Real: towel folding on a [Galaxea R1 Lite](../entities/galaxea-r1.md), 60 hours of teleoperation, 30k steps.
- **"Without embodied pretraining"** means no robot-data pretraining stage. The video backbone is pretrained.

### Results
**Controlled variants (Tables 1–2):**

| Variant | LIBERO avg | RoboTwin clean | RoboTwin rand. | RoboTwin avg | Latency |
|---|---|---|---|---|---|
| Fast-WAM | 97.6 | 91.88 | 91.78 | 91.8 | 190 ms |
| Fast-WAM-Joint | 98.5 | 90.84 | 90.32 | 90.6 | 580 ms |
| Fast-WAM-IDM | 98.0 | 91.16 | 91.34 | 91.3 | 810 ms |
| Without video co-training | 93.5 | 82.76 | 84.80 | 83.8 | 190 ms |

- LIBERO by suite, Fast-WAM: Spatial 98.2, Object 100.0, Goal 97.0, Long 95.2. Without co-training the loss is concentrated in Spatial (89.2) and Long (90.0).
- **Against pretrained baselines on RoboTwin (Table 1):** π0.5 79.8, Motus 87.8, LingBot-VA 92.2. From Wan2.2 without embodied pretraining, Motus gets 77.3 and LingBot-VA 80.6, against Fast-WAM's 91.8.
- **The "over 4×" latency claim** is 810 ms (the IDM variant) against 190 ms, both the authors' own models. It is not a measurement of another lab's WAM.
- **Real towel folding (Fig. 4, read from the plot).** Pretrained π0.5 is the strongest method on both success and completion time. The three co-trained Fast-WAM variants are close to each other, with IDM highest on success and Fast-WAM fastest to complete. π0.5 without pretraining is clearly below them. **Without video co-training, success is 10%** with the longest completion time. The paper gives no trial counts and no table for this figure.

### What the per-task table shows (Table 3)
The averages hide large, opposite-signed differences between Fast-WAM and the imagining variants on single tasks:

| RoboTwin task (clean / rand.) | Fast-WAM | Joint | IDM |
|---|---|---|---|
| Open Microwave | 62 / 45 | 3 / 14 | 54 / 53 |
| Press Stapler | 90 / 97 | 52 / 50 | 50 / 57 |
| Place Can Basket | 71 / 69 | 50 / 23 | 37 / 28 |
| Place Mouse Pad | 83 / 89 | 96 / 91 | 97 / 93 |
| Move Stapler Pad | 77 / 64 | 85 / 81 | 89 / 85 |
| Hanging Mug | 58 / 62 | 71 / 56 | 66 / 62 |

So "test-time imagination barely matters" is a statement about the mean. On some tasks generating the future loses 40 points and on others it gains 15 to 20.

## Cross-check against the secondary

[Seeed's deep-dive](seeed-paper-reading-fast-wam.md) relays the method, the variant table and the bounded conclusion correctly. Three things it does not carry:
- The latency hardware (RTX 5090D V2) and the 580 / 810 ms figures for the imagining variants.
- The real-robot result that pretrained π0.5 beats every Fast-WAM variant.
- The per-task spread above.

The 190 ms versus 486 ms conflict recorded on that page is resolved: 190 ms is this paper on an RTX 5090D V2, and 486 ms is [LaWAM](lawam-paper.md)'s measurement on an A100, both at 10 denoising steps.

## Entities mentioned

[Fast-WAM](../entities/fast-wam.md) · [Galaxea R1](../entities/galaxea-r1.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [π0.5](../entities/pi-zero-5.md) · [DreamZero](../entities/dreamzero.md) (the source of the term WAM, ref. 4) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) (Cosmos Policy, ref. 32)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- **No seeds, no confidence intervals.** The differences among the three co-trained variants (0.5 to 1.2 points on 5,000 RoboTwin trials per setting) are within what task-level variance could produce.
- Both benchmarks are near ceiling, and the one real task has no trial count. The authors name *"larger-scale pretraining data and model scaling"* as untested.
- The outer autoregressive loop of WAMs such as DreamZero is omitted *"for simplicity"*, so the result covers single-chunk generation only.
- [LaWAM](lawam-paper.md)'s authors fine-tune Fast-WAM on their own real tasks and report it well below π0.5 (6% against 28% on table clearing). That is a competitor's run, but it is the only real-robot evidence on Fast-WAM outside this paper.
- Related work this wiki lacks: VPP (2412.14803) and UVA (2503.00200), which also skip test-time video synthesis; Motus; LingBot-VA.
