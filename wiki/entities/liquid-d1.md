---
title: d1 (Liquid AI decision model)
type: entity
subtype: model
created: 2026-10-13
updated: 2026-12-22
sources: 4
tags: [d1, liquid-ai, decision-model, classification, vision, api, single-forward-pass]
---

**d1** is [Liquid AI](liquid-ai.md)'s **decision model**, launched with vision on 2026-10-05. Its input is text and/or images plus questions. Its output is **a probability per possible answer from a single forward pass, with no generated tokens** ([d1 blog](../sources/liquid-ai-d1-decision-model-blog.md)).

> [!note] Updated 2026-12-16: open weights exist
> This page first described d1 as API-only with no size given. Open versions have been available since 2026-10-07 ([open d1](../sources/liquid-ai-open-d1-models.md)). The API model's own size is still undisclosed, so the API results below do not transfer to the open models.

## Open models

| Model | Parameters | Inputs | Latency, one text question / one 384 px image |
|---|---|---|---|
| **d1-3B** (2026-10-07) | 3B | text, image | **AGX Thor 16 / 35 ms**; AGX Orin 64 GB 26 / 83 ms; Orin Nano 50 / 202 ms |
| **d1-2B** (with LFM3) | 1.92B (3.84 GB) | text, image, video frames | H100 5.7 / 12.3 ms; no Jetson figure |
| d1-Omni-2B (with LFM3) | 2.17B | adds audio | H100 5.8 / 12.1 ms; no Jetson figure |
| d1-omni-600M (2026-10-07) | 0.6B | text with image or audio | described as experimental |

Sources: [open d1](../sources/liquid-ai-open-d1-models.md), [LFM3 report](../sources/liquid-ai-lfm3-technical-report.md).

- **Licence** (d1-2B): LFM Open License v1.0, which excludes commercial use by entities with $10M or more in annual revenue.
- **Calibration**: one temperature, fitted on held-out task domains. The best value ranged from 0.94 to 1.75 by task set, and no calibration error is reported in the sections read ([LFM3 report](../sources/liquid-ai-lfm3-technical-report.md)). Set thresholds on your own data.
- The Transformers path runs model code from the repository (`trust_remote_code=True`).
- **On Jetson (NVIDIA's guide, 2026-12-22):** the [Jetson AI Lab catalogue](../sources/jetson-ai-lab-models-catalogue.md) has pages for d1-3B (**3.12B**, BF16, 32K context) and d1-omni-600M (**587M**, FP16, 16K context). Both are under the LFM Open License v1.0. They run with Transformers 5.18.0 inside `nvcr.io/nvidia/pytorch:26.09-py3` on AGX Thor, AGX Orin 64 GB or Orin Nano, with JetPack 7.2 / Jetson Linux 39.2. d1-3B is described as built on LFM2.5-VL-3B, and d1-omni-600M on LFM2.5-Encoder-350M with vision and audio encoders. d1-omni-600M takes up to 30 s of 16 kHz English speech, and **cannot combine image and audio in one request**. The pages give no Jetson latency, and the catalogue table ticks no board or engine for either model.

## API interface
- Question types: **noul** (yes/no → p), **choice** (distribution over labels), **score** (probability-weighted scale position). Several questions per request.
- **200–300 ms** per text decision (API). **$0.04 / M input tokens**, no output billing; images cost 1.5 tokens per 32×32 patch.
- Available on the Liquid API (vision), Vercel and OpenRouter (text only for now). Size and architecture of the API model are not disclosed.

## Results (vendor, n = 1 per app)
Ties or beats GPT-6.1 Sol on 4/6 applications. Against Claude Opus 5.5 it **ties 2 and loses 4**, worst on Code Search (80 vs 100). Cost is 19–200× lower. Zero-shot VisA defect sorting scores 85–97% with a good-part reference shown. Full table and caveats are on the [source page](../sources/liquid-ai-d1-decision-model-blog.md#the-comparison-chart-as-data).

## Why it matters in this wiki
Robot agent loops contain many cheap classification sub-decisions: success detection, routing, hazard yes/no, context pruning. A model that returns probabilities directly could do those in place of a chat model, if the probabilities are calibrated. At 16 to 35 ms on a Thor, speed is no longer the obstacle; accuracy on robot questions is unmeasured. See [decision models](../concepts/agents/decision-models.md).

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — NVIDIA's run guides for d1-3B and d1-omni-600M on Jetson (PyTorch container); parameter counts and context lengths.
- [Open d1 (blog, model card, licence)](../sources/liquid-ai-open-d1-models.md)
- [LFM3 Technical Report](../sources/liquid-ai-lfm3-technical-report.md)
- [Introducing d1 (Liquid AI blog)](../sources/liquid-ai-d1-decision-model-blog.md)
