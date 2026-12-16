---
title: "Open d1: d1-3B, d1-omni-600M and d1-2B (Liquid AI blog, model card and licence)"
type: source
url: https://www.liquid.ai/blog/open-d1
fetch_url: https://www.liquid.ai/blog/open-d1
local_path: raw/2026-10-07-liquid-ai-open-d1-blog-d1-2b-card.txt
sha256: e102e6ae9eb8cc02a62408fe79541c96d73d203ebd3f983bea664edd7aa46e9e
capture: bundle
author: Liquid AI
published: 2026-10-07
ingested: 2026-12-16
venue: Liquid AI blog; Hugging Face
license: "LFM Open License v1.0 (d1-2B weights)"
format: "bundle: the open-weights launch post (2026-10-07), the d1-2B model card and the d1-2B LICENSE, both at repo revision 8d1a237 (last modified 2026-12-02)"
tags: [liquid-ai, d1, decision-model, open-weights, edge-inference, jetson-thor, agx-orin, orin-nano, latency, licence, vendor-source, primary]
---

# Open d1: d1-3B, d1-omni-600M and d1-2B

## Summary

Liquid AI's [decision models](../concepts/agents/decision-models.md) are **open-weight**. d1-3B and d1-omni-600M were released on **2026-10-07**, two days after the [API launch post](liquid-ai-d1-decision-model-blog.md). **d1-2B** (1.92B parameters, 3.84 GB in BF16) followed with the [LFM3 family](liquid-ai-lfm3-technical-report.md). They take text, JSON, images and (d1-2B) video frames plus named questions, and return typed answers with probabilities from one forward pass. The launch post is the first source in the wiki with **measured decision-model latency on Jetson**: d1-3B answers one text question in **16 ms on an [AGX Thor](../entities/jetson-thor.md)** and reads a 384 px image in 35 ms.

## Key claims

### d1-3B latency at the edge (launch post, Table 2)
One request at a time, end to end, "in collaboration with NVIDIA":

| Device | One question | 3 questions | 3.4K-token state | 384 px image | 64 states, packed |
|---|---|---|---|---|---|
| Jetson AGX Thor | **16 ms** | 20 ms | 220 ms | **35 ms** | 262 / s |
| Jetson AGX Orin 64 GB | 26 ms | 35 ms | 560 ms | 83 ms | 110 / s |
| Jetson Orin Nano | 50 ms | 73 ms | 1,640 ms | 202 ms | 38 / s |
| Apple M5 Pro | 30 ms | 41 ms | 640 ms | 62 ms | 78 / s |

Power mode, precision and runtime are not stated for these rows.

### d1-2B (model card)
- **Build**: post-trained on LFM3-VL-2B; 24 layers (13 gated short convolutions, 5 sliding-window attention, 6 global attention); 128K-token context.
- **Question types**: yes/no ("noul"), single and multiple choice, ordinal score, and also text, number, date, numeric range, `box` and `boxes`. A value or box is returned as missing when its `found` probability is below 0.5.
- **Latency** (BF16, compiled, warm, median of 20 calls): one question 5.7 ms and a 384 px image 12.3 ms on an H100 PCIe; 18.6 ms and 45.2 ms on an Apple M5 Pro. **No Jetson figure is given for d1-2B.**
- **Vendor scores against d1-3B**: average over 25 public benchmarks 70.2 vs 65.4; ImajevBench (decisions about images) 75.5 vs 64.0; ERQA (embodied reasoning) 45.8 vs 39.8. d1-3B stays ahead on AI2D, Fast Decisions and Typed Decisions.
- **Stated limits**: not a chat model; less reliable past about 64K tokens of state; *"Calibrate any decision threshold on data from your own use."*
- **Running it**: the Transformers path uses the repo's own model code, and every example passes `trust_remote_code=True`.

### Licence
The LFM Open License v1.0 does not license **commercial use by a legal entity with annual revenue of $10M or more**. Qualified non-profits are exempt for non-commercial or research use.

## Reading it critically

> [!warning] "Without restrictions" is not what the licence says
> The launch post says *"Download, fine-tune, and deploy without restrictions."* The d1-2B licence has the $10M commercial threshold above. Only the d1-2B LICENSE file was read; check each model's own.

- **"Calibrated" is asserted on the card with no measurement**: no reliability diagram and no expected calibration error. The [LFM3 report](liquid-ai-lfm3-technical-report.md) explains the method and shows why one setting is a compromise.
- **All scores are vendor-run**, without confidence intervals. The card does say that image benchmarks use at most 1,000 rows each and names three as saturated.
- **No success-detection, person-detection or other robot-supervision evaluation** is reported. The launch post mentions d1-3B navigating in Isaac Sim with a Jetson in the loop, with no numbers.
- **`trust_remote_code=True` runs Python from the model repository.** Read and pin the revision before using it near a robot.

## Why it matters here

The [API post's page](liquid-ai-d1-decision-model-blog.md) left one question open: can these run on a Jetson-class device? Yes. At tens of milliseconds, a local yes/no check fits beside a [VLA](../concepts/learning/vla-models.md) that replans at 10 to 25 Hz, where the API's 200–300 ms did not. Whether the answers are good enough for "did the grasp succeed?" is unmeasured.

## Entities mentioned
- [Liquid AI](../entities/liquid-ai.md) · [d1](../entities/liquid-d1.md) · [Jetson Thor](../entities/jetson-thor.md) · [Jetson Orin Nano](../entities/jetson-orin-nano.md) · [NVIDIA](../entities/nvidia.md)

## Concepts touched
- [Decision models](../concepts/agents/decision-models.md)

## Open questions
- d1-2B latency and memory use on any Jetson.
- Calibration error, overall and on robot camera images.
- Grasp-success and human-presence accuracy against a small purpose-trained classifier.
