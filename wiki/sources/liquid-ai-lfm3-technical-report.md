---
title: "LFM3 Technical Report (Liquid AI, 2026)"
type: source
url: https://arxiv.org/abs/2612.00514
fetch_url: https://arxiv.org/pdf/2612.00514v1
local_path: raw/liquidai2026lfm3-2612.00514v1.pdf
sha256: bde71490103b166f7e1e3e03345232c0c07a4aea58c86448575dac9d87910787
author: Liquid AI
published: 2026-11-30
ingested: 2026-12-16
venue: arXiv 2612.00514v1
format: "technical report (PDF). Partial read: abstract, introduction, §11 (decision models), §12 (formats), §13.2.3 (manipulation), §15 (limitations and availability)"
tags: [liquid-ai, lfm3, d1, decision-model, calibration, vla, libero, robocasa, agx-orin, edge-inference, open-weights, vendor-source, primary]
---

# LFM3 Technical Report

> [!note] Partial ingest
> Read for the d1 decision models and the manipulation case study. The pre-training, speech, omni-modal, orchestration and navigation sections were not worked through.

## Summary

LFM3 is [Liquid AI](../entities/liquid-ai.md)'s third model generation: 2B-class models for text, vision, audio, omni-modal input and fast decisions, all built on one 1.73B-parameter backbone and released with open weights. Two parts matter here. Section 11 gives the first technical account of the [d1](../entities/liquid-d1.md) [decision models](../concepts/agents/decision-models.md), including **how their probabilities are calibrated**. Section 13.2.3 turns the 2B vision-language model into a **single-checkpoint [VLA](../concepts/learning/vla-models.md) for 15 embodiments** that produces an action chunk in under 50 ms on an AGX Orin.

## Key claims

### Decision models (§11)
- **Probabilities come from existing outputs, not a new head.** An option's probability is read from the log-probability of the token that labels it.
- **Training**: about 1.57M decision rows for d1-2B, with cross-entropy only on the answer positions.
- **Calibration is a single temperature**, fitted on task domains *held out* from training, because one fitted on the training distribution "under-corrects on new data". It never changes the top answer.
- **The best temperature depends on the task**: **1.75 on Liquid's capability suites against 0.94 on localization**, so *"any single value is a compromise."*
- **Batching questions costs accuracy on text**: against asking one at a time, sets of 16 (the default) lose 1.2 points and sets of 128 lose 5.8. Image questions lose nothing measurable.
- **Formats**: d1-2B ships in BF16, GGUF, MLX and ONNX; no FP8 or NVFP4 (Table 27).

### Manipulation (§13.2.3)
- LFM3-VL-2B plus a 45M-parameter head predicts 8-step chunks in one pass, trained with L1 loss on about **436,000 episodes from 15 embodiments in about 170 GPU-hours**.
- **[LIBERO](../entities/libero.md) 96.2% average** (97.6 / 98.2 / 97.6 / 91.2 on Spatial / Object / Goal / Long) and **45.7% on RoboCasa-GR1**, at 50 episodes per task. The training mixture includes the training splits of both benchmarks.
- The report's table lists [GR00T](../entities/nvidia-groot.md) N1.7 at 97.0 and [π0.5](../entities/pi-zero-5.md) at 96.9 on LIBERO, and N1.7 at 44.5 on RoboCasa-GR1. These are published results with differing protocols.
- **Under 50 ms per chunk on a Jetson AGX Orin** (TensorRT, FP16); a chunk covers 0.4 s of motion.

## Reading it critically

- **The calibration method is described; the calibration error is not reported** in §11. The two temperatures are direct evidence that a probability threshold tuned on one kind of question should not be carried to another.
- **LIBERO differences of about a point are ties** under the wiki's [success-rate audit](../syntheses/platforms/vla-success-rate-audit.md), and [LIBERO-PRO](libero-pro-paper.md) questions what high LIBERO scores measure. No real-robot manipulation result appears in §13.2.3.

## Entities mentioned
- [Liquid AI](../entities/liquid-ai.md) · [d1](../entities/liquid-d1.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [π0.5](../entities/pi-zero-5.md) · [LIBERO](../entities/libero.md)

## Concepts touched
- [Decision models](../concepts/agents/decision-models.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions
- Expected calibration error per question type, and on images from outside the benchmarks.
- Whether the 15-embodiment manipulation checkpoint itself is released; not established in this partial read.
