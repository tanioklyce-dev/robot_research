---
title: Fast-WAM
type: entity
subtype: model
created: 2026-12-06
updated: 2026-12-06
sources: 6
tags: [fast-wam, fastwam, world-action-model, video-co-training, wan, libero, robotwin, lerobot]
---

**Fast-WAM** — "Do World Action Models Need Test-time Future Imagination?" ([Yuan, Dong, Liu and Zhao, arXiv 2603.16666](../sources/fast-wam-paper.md); Tsinghua IIIS and Galaxea AI). A roughly 6B [world-action model](../concepts/world-models/world-action-model.md) built on Wan2.2-5B plus an action expert of about 1B. It is **co-trained on future video but generates none at inference**: the attention mask stops action tokens from ever reading future-video tokens, so those tokens can be deleted at deployment. Written `FastWAM` in code.

At inference the Wan2.2 video DiT runs once, as an encoder of the current frame, and a 1B action expert denoises the chunk in 10 steps ([paper](../sources/fast-wam-paper.md)).

## The result

Within one framework ([paper](../sources/fast-wam-paper.md), Tables 1–2):

| Variant | LIBERO | RoboTwin |
|---|---|---|
| Fast-WAM (no video at inference) | 97.6% | 91.8% |
| Joint video/action denoising | 98.5% | 90.6% |
| Video-then-action | 98.0% | 91.3% |
| No video co-training | 93.5% | 83.8% |

Dropping video *generation* moves the mean by about a point in either direction. Dropping video *training* costs 4.1 and 8.0 points, and on the real towel-folding task it drops success to 10%. The paper reports no seeds or confidence intervals, and both benchmarks are near ceiling.

**The mean hides the tasks.** On single RoboTwin tasks the imagining variants differ from Fast-WAM by tens of points in both directions: Open Microwave 62 vs 3 (joint), Press Stapler 90 vs 52, but Place Mouse Pad 83 vs 96 and Move Stapler Pad 77 vs 85 ([paper](../sources/fast-wam-paper.md), Table 3).

**On the real task, pretrained π0.5 beats every Fast-WAM variant** on both success and completion time. The Fast-WAM variants beat π0.5 trained without pretraining.

## Latency

| Measured by | GPU | Fast-WAM | Imagining variants |
|---|---|---|---|
| [Its authors](../sources/fast-wam-paper.md) | RTX 5090D V2 | 190 ms | 580 ms (joint), 810 ms (video-then-action) |
| [LaWAM's authors](../sources/lawam-paper.md) | A100, BF16 | 486 ms, 23.68 GB peak | n/a |

Both use 10 denoising steps. The difference is the GPU. The paper's "over 4× faster" compares Fast-WAM with its own video-then-action variant.

## Outside its own paper

[LaWAM](lawam.md)'s authors fine-tuned Fast-WAM on their real tasks and report it below π0.5 everywhere: 56.7% pick-and-place, 63.3% drawer opening, 70.0% towel folding, and **6% on eight-step table clearing** (π0.5 28%, LaWAM 42%), with failures traced to distance estimation near the target ([LaWAM paper](../sources/lawam-paper.md), Table 3). It is a competitor's run, and it is the only real-robot evidence on Fast-WAM from another lab.

## In LeRobot

- Shipped by v0.7.0 as `--policy.type=fastwam`. The documented LIBERO checkpoint scores **96.4%** over 2,000 episodes, below the paper's 97.6% ([Seeed deep-dive](../sources/seeed-paper-reading-fast-wam.md)).
- A 6B FastWAM is the model LeRobot used to benchmark its distributed checkpointing ([v0.7.0 release](../sources/lerobot-v0-7-0-release.md)).
- [XPolicyLab](xpolicylab.md) lists a FastWAM adapter ([XPolicyLab repo](../sources/xpolicylab-github.md)).

## Related

- [LaWAM](lawam.md) — keeps a cheap latent future at inference instead of none.
- [VLA-JEPA](vla-jepa.md) — the same "world model as training-time teacher" idea with a latent target instead of video.
- [DreamZero](dreamzero.md) — DreamZero-Flash is another route to cheap WAM inference.

## Mentioned in
- [Long-WAM (Seeed deep-dive)](../sources/seeed-paper-reading-long-wam.md) — Long-WAM: future prediction at inference helps (LIBERO 97.3 without, 99.5 with video-then-action), the opposite direction to Fast-WAM's result.

- [Fast-WAM paper](../sources/fast-wam-paper.md) — the primary.
- [LaWAM paper](../sources/lawam-paper.md) — Fast-WAM re-run as a baseline: latency, memory, RoboTwin and four real tasks.
- [Fast-WAM (Seeed paper deep-dive)](../sources/seeed-paper-reading-fast-wam.md)
- [LaWAM (Seeed paper deep-dive)](../sources/seeed-paper-reading-lawam.md) — baseline on LIBERO and RoboTwin.
- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md)
- [XPolicyLab repo](../sources/xpolicylab-github.md)
