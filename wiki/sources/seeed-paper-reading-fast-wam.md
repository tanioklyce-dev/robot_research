---
title: "Fast-WAM: Learning from Future Video Without Generating It at Execution (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_fastwam/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_fastwam/
local_path: raw/2026-12-06-seeed-paper-reading-fast-wam.md
sha256: 8dcced1c09c2bbf1fb8bd7dcabd67d96eb3f3dd2e4372512a62142ffb13f3c1c
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, fast-wam, world-action-model, video-co-training, wan, mixture-of-transformers, libero, robotwin, inference-latency, lerobot]
---

## Summary

A teaching walkthrough of **Fast-WAM** ("Do World Action Models Need Test-time Future Imagination?", arXiv 2603.16666v2), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. [Fast-WAM](../entities/fast-wam.md) asks whether a [world-action model](../concepts/world-models/world-action-model.md) gains from *learning* to predict video or from *generating* video while acting. It co-trains video and actions, then instantiates **no future-video tokens at all** at inference. Within one framework, removing video generation costs little or nothing, and removing video *training* costs 4.1 points on LIBERO and 8.0 on RoboTwin.

> [!note] Secondary source; the primary is now in the wiki
> The [Fast-WAM paper](fast-wam-paper.md) was ingested the same day and confirms the figures here. Cite the paper for results and this page for the LeRobot integration.

## Key claims

### Architecture
- Reuses **Wan2.2-5B**'s video DiT, VAE and text encoder, and adds an action expert of about 1B, for roughly **6B parameters**. The branches are joined by a structured [mixture-of-transformers](../concepts/learning/mixture-of-experts.md) attention pattern.
- Three token groups, with the mask as the whole method:

| Token group | Reads, in training | Kept at deployment? |
|---|---|---|
| Clean current observation | current visual anchor and language | Yes, computed once |
| Noisy future video | current anchor and the future-video group | **No** |
| Noisy action chunk | current anchor, language and actions | Yes, iteratively denoised |

- **Actions never attend to future-video tokens**, and the clean anchor reads neither other group. So nothing the action branch depends on in training is missing at deployment. Video supervision reaches the policy only through shared parameters.
- Loss: `λ_v·L_video + λ_a·L_action`, both flow losses. The prediction horizon is 32 steps, replanned before all are executed.
- "Without embodied pretraining" in the paper means no extra large robot-action pretraining stage. The backbone still starts from pretrained video weights.

### The controlled comparison
| Variant, same framework | LIBERO mean | RoboTwin mean |
|---|---|---|
| **Fast-WAM** (video co-training, no video at inference) | 97.6% | 91.8% |
| Joint video/action denoising | 98.5% | 90.6% |
| Video-then-action (inverse-dynamics style) | 98.0% | 91.3% |
| Without video co-training | 93.5% | 83.8% |

- Direct action inference is **below** the future-generating variants on LIBERO (by 0.4 to 0.9 points) and **slightly above** them on RoboTwin. Seeed's wording: the evidence supports video supervision, not *"universal accuracy superiority for direct inference"*.
- Seeed bounds the claim: it is a result about these models and tasks, and does not show future conditioning is unnecessary for dynamic or out-of-distribution problems.
- **Real robot:** towel folding on a Galaxea R1 Lite, 60 hours of teleoperation and 30k training steps per model, scored on success and completion time. Seeed gives no figures.
- Reported inference latency is about **190 ms** in the authors' configuration.

### LeRobot integration (v0.7.0)
- `--policy.type=fastwam`; checkpoint `lerobot/fastwam_libero_uncond_2cam224`. Camera views are concatenated horizontally. The checkpoint expects IDENTITY visual preprocessing because the model rescales internally.
- **The documented checkpoint scores 96.4% over 2,000 LIBERO episodes** (97.6 / 99.0 / 95.0 / 94.0 by suite). The paper's 97.6% mean is a different run. The suite score of 97.6 and the paper mean of 97.6 are a coincidence of digits.

## Cross-check against other pages

> [!note] Resolved against the primaries
> Fast-WAM's latency is about **190 ms** here and **486 ms** in the [LaWAM](seeed-paper-reading-lawam.md) table. Both are right: 190 ms is on an RTX 5090D V2 ([Fast-WAM paper](fast-wam-paper.md), §4.1) and 486 ms is on an A100 ([LaWAM paper](lawam-paper.md), App. F.1), each at 10 denoising steps.

- RoboTwin: 91.8% mean here (91.88 clean, 91.78 randomized) against 91.98 and 90.52 in the LaWAM table. The second pair is LaWAM's authors re-running Fast-WAM's open weights.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Fast-WAM](../entities/fast-wam.md) · [LaWAM](../entities/lawam.md) · [LeRobot](../entities/lerobot.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [Galaxea R1](../entities/galaxea-r1.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md)

## Open questions

- Both benchmarks are near saturation. Does the result hold where WAMs are far from ceiling, such as [RoboLab](../entities/nvidia-robolab.md) or [RoboDojo](../entities/robodojo.md)?
- [Praxis-1](../entities/praxis-1.md)'s oracle test finds that action error falls fivefold when the true future is supplied, which says the imagined future matters at inference. Fast-WAM says it can be dropped. See the [WAM page](../concepts/world-models/world-action-model.md) for how the two fit.
- Answered by the [paper](fast-wam-paper.md): Tsinghua IIIS and Galaxea AI; towel folding is reported as a plot, with 10% success without video co-training and pretrained π0.5 ahead of every variant.
