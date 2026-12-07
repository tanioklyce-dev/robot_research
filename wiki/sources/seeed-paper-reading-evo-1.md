---
title: "Evo-1: How Lightweight VLA Models Preserve Semantic Alignment (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_evo1/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_evo1/
local_path: raw/2026-12-06-seeed-paper-reading-evo-1.md
sha256: e641a2db5e0ade63cfe5f2bb7d9151fde4084dfef3990a5e9f018b53ce97bda0
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, evo-1, lightweight-vla, internvl3, cross-attention, flow-matching, two-stage-training, metaworld, libero, robotwin, inference-rate, lerobot]
---

## Summary

A teaching walkthrough of **Evo-1** ("Evo-1: Lightweight Vision-Language-Action Model with Preserved Semantic Alignment", arXiv 2511.04555), from Part 2 of [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives series](seeed-paper-reading-getting-started.md). [Evo-1](../entities/evo-1.md) is a **0.77B-parameter** VLA with **no robot-data pretraining**. It truncates an InternVL3-1B backbone at layer 14, conditions an eight-layer flow-matching action expert on those features through cross-attention at every layer, and trains in two stages (action modules first with the VLM frozen, then everything). Seeed's page is unusually careful about what the paper does not report, and those gaps are recorded below.

> [!note] Secondary source; the primary is not in the wiki
> The Evo-1 paper has not been ingested. The wiki's [Evo-1 entity](../entities/evo-1.md) is a stub built from one row of the [TurboVLA paper](turbovla-paper.md)'s comparison table. Every figure below is as relayed by Seeed, with the paper's table and page numbers where Seeed gives them. Seeed names no authors.

## Key claims

### Architecture
| Path | Processing |
|---|---|
| Vision | Each RGB view resized to 448 × 448. InternViT-300M features. Pixel-unshuffle cuts the visual token count to one quarter. |
| Language | Tokenised and passed through the **first 14 layers** of the Qwen2.5-0.5B language branch. Later layers are removed. |
| State | Padded to 24 dimensions by default. A state encoder appears in the paper's Figure 1. |
| Action | Noisy chunk of default shape **50 × 24**, processed by an **eight-layer** transformer expert. |

- The complete model is **0.77B parameters**. The "1B" in InternVL3-1B is the untruncated backbone.
- **Integration (Module A):** layer-14 image-text features concatenated with state serve as keys and values for **every** action-expert layer. The noisy action tokens are the queries. The expert uses stacked cross-attention, with no alternating self-attention.
- **Objective:** flow matching on a linear path between noise and the demonstrated chunk. The internal time `τ` is drawn from a Beta distribution and restricted to [0.02, 0.98]. No semantic-preservation loss is added. Retention relies on initialisation and training order.
- **Two stages:** Stage 1 freezes the VLM and trains the integration module and action expert. Stage 2 unfreezes everything, from the Stage 1 checkpoint.
- Training hardware: **eight A100 GPUs**. Meta-World: 10,000 steps in Stage 1, 65,000 in Stage 2, learning rate 1e-5, batch 16, 1,000 warm-up steps, gradient clip 1.0, weight decay 0.001, expert dropout 0.2.

### What the paper leaves unspecified (per Seeed)
The visual token count, the hidden widths, the Beta parameters, the number of denoising steps, the solver, how many of the 50 steps are executed before re-observing, and wall-clock training cost.

### Simulation results (paper Table 1)
| Benchmark | Protocol | Evo-1 | Main comparison |
|---|---|---|---|
| Meta-World, 50 tasks | 50 demonstrations per task; 10 evaluations per task, mean of 5 runs | **80.6%** | SmolVLA 68.2% (+12.4 points) |
| LIBERO, 40 tasks | 10 evaluations per task, mean of 5 runs | **94.8%** | π0 94.2% (+0.6 points) |
| RoboTwin 2.0, four selected tasks | 50 demonstrations per task; easy and hard; "100 evaluation trials" | **37.8%** | π0 30.9% (+6.9 points) |

- Meta-World by difficulty: 89.2 / 76.8 / 77.2 / 79.2.
- LIBERO by suite: Spatial 92.7, Object 97.7, Goal 96.3, Long 92.3. **Spatial is below π0's 96.8.**
- RoboTwin: the gain is concentrated in Click Alarmclock (77% / 58% easy / hard, against π0's 63% / 11%). Place Can Basket hard is **1%, below π0's 5%**.
- Baselines are taken from papers or existing reproductions, not retrained uniformly.

### Real robot (xArm6, paper Figure 4 and Table 2)
Six-DoF xArm6 with a parallel gripper, a fixed camera and a wrist camera, LeRobot v2.1 data recorded at 30 Hz, absolute joint angles. 100 demonstrations per task for four tasks. 20 trials per task.

| Task | Evo-1 success |
|---|---|
| Pick and place a can | 95% |
| Pour foam from a cup | 70% |
| Hand a can to a person | 95% |
| Stack cans | 50% |

The mean is 77.5%, reported as 78%.

**Efficiency, on an RTX 4090d:**

| Model | Parameters | Mean inference VRAM | Mean inference rate | Mean real-task success |
|---|---|---|---|---|
| SmolVLA | 0.45B | 2.0 GB | 12.7 Hz | 50.0% |
| OpenVLA | 7.0B | 15.1 GB | 7.9 Hz | 55.0% |
| π0 | 3.5B | 17.9 GB | 11.5 Hz | 73.0% |
| **Evo-1** | 0.77B | 2.3 GB | **16.4 Hz** | 78.0% |

Seeed's cautions: 16.4 Hz is GPU inference frequency, not a robot control rate, and the paper reports no end-to-end latency. The figure and text call one baseline OpenVLA-OFT where the table says OpenVLA.

### Generalization (paper Table 3; can-to-box task, 20 trials per condition)
| Condition | SmolVLA | Evo-1 |
|---|---|---|
| Base scene | 75% | 95% |
| Unseen bottle added | 65% | 80% |
| Yellow tablecloth added | 60% | 75% |
| Target moved back 10 / 20 / 30 mm | 75 / 60 / 60% | 95 / 85 / 80% |
| Target raised 10 / 20 / 30 mm | 75 / 65 / 60% | 100 / 90 / 70% |

At 20 trials, one success is five points. The supplement shows an SO-100 demonstration with no success rate.

### Ablations
- Integration modules A / B / C / D: **92.3% / 89.0% / 87.0% / 84.0%**. B adds self-attention, C reads different VLM depths per layer, D puts actions into the keys and values. Seeed does not name the benchmark for these figures.
- Two-stage against one-stage training on Meta-World: **80.6% against 71.4%**, ahead in all four difficulty groups.
- Evidence for "preserved semantic alignment" is attention maps and task success. There is no quantitative test of language ability or forgetting.

### LeRobot integration
- `--policy.type=evo1 --policy.training_stage=stage1` freezes the VLM and trains the action head.
- `--policy.path=<stage1 checkpoint> --policy.training_stage=stage2` fine-tunes the VLM branches with a fresh optimizer and scheduler.
- `--policy.vlm_model_name=OpenGVLab/InternVL3-1B-hf` selects the native Transformers checkpoint. The `-hf` suffix is required.
- Seeed names no pretrained Evo-1 checkpoint and reports no reproduction score.

## Cross-check against what the wiki has

- LIBERO 94.8 average and 92.7 / 97.7 / 96.3 / 92.3 per suite match the Evo-1 row in the [TurboVLA paper](turbovla-paper.md)'s table.
- The 68.2% SmolVLA Meta-World baseline is the **2.25B** SmolVLA (68.24 in the [SmolVLA paper](smolvla-paper.md)), not the 0.45B model (57.3). Seeed flags that Evo-1's Table 1 labels it 2.25B while the efficiency table uses 0.45B. The SmolVLA paper confirms the two are different models, so the +12.4 points is against a model three times Evo-1's size.
- π0 on LIBERO is 94.2 in Evo-1's table and 86.0 in the SmolVLA paper's. These are different reproductions of the baseline.

> [!warning] Contradiction: Evo-1's inference speed
> The wiki's [Evo-1 entity](../entities/evo-1.md) records, from the TurboVLA paper: *"0.8 B, 1.7 GB, 137.2 ms"* on an RTX 4090, and concludes that Evo-1 "is also the sharpest illustration that **small ≠ fast**".
> Evo-1's own paper, as relayed by Seeed (Table 2), reports **2.3 GB and 16.4 Hz** on an RTX 4090d, about 61 ms per inference, and ranks Evo-1 **faster** than SmolVLA (12.7 Hz) and π0 (11.5 Hz).
> The two measurements differ by a factor of about 2.2 in time, and by 0.6 GB in memory in the opposite direction. The ordering against π0 also reverses: TurboVLA's table has π0 at 84.2 ms, faster than Evo-1, and Evo-1's table has π0 at 11.5 Hz, slower than Evo-1. TurboVLA re-measured every model on one RTX 4090 at batch size 1, input to action chunk. Seeed does not relay how the Evo-1 authors defined one inference or how many denoising steps it used, so the two cannot be reconciled from what is in the wiki. The entity page and the [control-rate ladder](../syntheses/platforms/control-rate-ladder.md) currently carry only the TurboVLA figure.

- The entity page gives the size as 0.8B. The paper's figure is 0.77B.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Evo-1](../entities/evo-1.md) · [SmolVLA](../entities/smolvla.md) · [π0](../entities/pi-zero.md) · [OpenVLA](../entities/openvla.md) · [OpenVLA-OFT](../entities/openvla-oft.md) · [Qwen](../entities/qwen.md) · [Meta-World](../entities/metaworld.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [LeRobot](../entities/lerobot.md) · [TurboVLA](../entities/turbovla.md)

InternVL3, TinyVLA and the xArm6 have no entity pages.

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md) (Evo-1's rejected Module C reads a different VLM depth at each action layer; its chosen Module A reads one depth at every layer) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) (a different answer to the same problem of action gradients damaging the backbone)

## Open questions

- Which inference-speed figure is right for planning: 16.4 Hz from the authors or 137.2 ms from TurboVLA? The Evo-1 paper and the TurboVLA measurement protocol both need to be read.
- [SmolVLA's ablation](seeed-paper-reading-smolvla.md) finds alternating cross- and self-attention best (85.5 against 79.0 for cross only). Evo-1's finds cross-attention only best (92.3 against 89.0 with self-attention added). The backbones, benchmarks and training differ, so neither settles it.
- The two-stage gain (9.2 points) is measured on Meta-World only.
- No denoising-step count is reported, so the 16.4 Hz cannot be converted to a per-step cost.
