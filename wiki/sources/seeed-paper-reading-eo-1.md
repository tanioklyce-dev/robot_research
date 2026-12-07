---
title: "EO-1: How to Unify Embodied Reasoning and Robot Control (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_eo1/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_eo1/
local_path: raw/2026-12-06-seeed-paper-reading-eo-1.md
sha256: 606d7ee597af3f4f8f21682dbf7ca249b2c61dc73985685960c5c454cd0819fc
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, eo-1, eo-robotics, eo-data1.5m, interleaved-pretraining, embodied-reasoning, flow-matching, qwen2.5-vl, libero, simplerenv, erqa, lerobot]
---

## Summary

A teaching walkthrough of **EO-1** ("EO-1: An Open Unified Embodied Foundation Model for General Robot Control", arXiv 2508.21112), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. Seeed names no authors or lab. EO-1 is a single decoder-only transformer, initialised from [Qwen](../entities/qwen.md)2.5-VL, that generates text autoregressively and action chunks by [flow matching](../concepts/learning/flow-matching.md) from the same backbone, with no separate action-expert tower. It is trained on sequences that **interleave** images, reasoning text and actions over time, so the model learns to reassess after acting. The paper reports 98.2% on LIBERO and gains over π0 on SimplerEnv.

> [!note] Secondary source; no primary in the wiki
> The wiki has no EO-1 paper page and no EO-1 entity page. `eo1` appears only in the [LeRobot](../entities/lerobot.md) entity's list of upstream policies. Every number below is Seeed's paraphrase and is unchecked. Seeed itself flags several places where the paper's counts and equations disagree. Those are listed under Key claims because they bear on how far the numbers can be trusted.

## Key claims

All figures in this section are as relayed by Seeed.

### Architecture
- One decoder-only transformer from Qwen2.5-VL. The pre-trained visual encoder handles images and video, and the tokenizer handles text. Robot state and noisy action chunks are linearly projected into the same feature space.
- Two output heads on one backbone: a language-model head for text and a flow head for continuous actions. "No additional action-specific parameters" means no separate action-expert backbone. The projections and heads still have parameters.
- **Action chunk of 16 steps, ten denoising updates.** Flow time is sampled from a Beta distribution weighted toward the noisy end. The text loss and the flow loss both have weight one.
- Modalities are delimited by boundary tokens: `[BOI]/[EOI]` for images, `[BOR]/[EOR]` for state, `[BOA]/[EOA]` for actions. Attention is causal.
- EO-1 generates text and actions. It does not predict future images or state.

### Interleaved rectifying sampling
- Problem: the action being generated must be noised for the flow loss, but later text should condition on actions as they were executed.
- Method: a sequence with `N` action segments is split at action boundaries into `N + 1` training prefixes. In each, earlier actions are clean and only the current action is noisy.
- Seeed's limits: the extra prefix passes cost compute that the paper does not measure, there is no ablation removing the technique, and clean history in training does not match a deployment history that contains the model's own errors.

### Training data
| Category | Scale (paper's Table 1) | Supervision |
|---|---|---|
| Web multimodal | 5.7M samples, 7.1B tokens | Image QA, video understanding, grounding |
| Robot control | 1.2M trajectories, 127.3B tokens | Continuous actions across robots |
| EO-Data1.5M | 1.5M samples, 1B tokens | Spatial, temporal, physical and task reasoning, plus interleaved operation |

- Only about **122,000** examples are fully interleaved vision-text-action sequences. The 1.5M is the whole embodied-reasoning set.
- Three interleaved formats: temporal reasoning (next-subtask QA, act, verify), spatial reasoning (2D trajectory QA in image coordinates, act, verify), and free-form QA.
- Settings: five pre-training epochs, average packed sequence length 16,384, batch size one, learning rate 5×10⁻⁵ for the language and projection layers and 1×10⁻⁵ for the visual encoder.

### Results (paper)
| Evaluation | EO-1 | Comparison |
|---|---|---|
| RoboVQA, BLEU-4 | 58.5 | Qwen2.5-VL 3B: 55.9 |
| [ERQA](../entities/erqa.md), accuracy | 45.5% | Qwen2.5-VL 3B: 35.3%; Gemini 1.5 Flash: 46.3% |
| EO-Bench, spatial / temporal | 36.4 / 38.9 | Qwen2.5-VL 3B: 20.0 / 22.6 |
| [LIBERO](../entities/libero.md), mean success | 98.2 ± 0.3% | π0: 94.2 ± 0.9%; OpenVLA-OFT: 97.1 ± 0.6% |
| [SimplerEnv](../entities/simplerenv.md), WidowX / Google VM / Google VA | 72.7% / 76.5% / 63.0% | π0: 69.2% / 71.4% / 54.7% |

- EO-1 does not beat Gemini 1.5 Flash on ERQA.
- **Real robots, 28 task settings:** seven [Franka Panda](../entities/franka-panda.md) pick-and-place, 13 WidowX 250 S "out of the box", four [AgiBot](../entities/agibot.md) G-1 long-horizon dexterous tasks, four reasoning-control tasks. SO100 data is also used.
- Long-horizon fine-tuning: 150 demonstrations per task, 25 epochs, subtask and full-task data mixed 9:1, ten evaluations per task. Scores are average completion under **subtask** instructions, not autonomous success from one overall instruction.
- Reasoning-control tasks (completion score): tic-tac-toe 0.76, image-reference rearrangement 0.79, sandwich making 0.84, steak cooking 0.55. On tic-tac-toe, π0 scores 0.24 and GR00T-N1.5 scores 0.36, each paired with an external GPT-4o planner. These tasks use task-specific data (800 rearrangement demonstrations, 450 tic-tac-toe samples).
- Generalisation completion: 0.72 visual, 0.79 language, 0.67 action, 0.73 overall.
- **Ablation (the paper's Table 5).** Four variants: `fast` (fully autoregressive FAST actions), `base` (shared backbone with flow matching, control data only), `llava` (adds generic image-text instructions), `interleaved` (adds the interleaved data).
  - LIBERO: `base` 98.2% against `fast` 88.0%.
  - WidowX overall completion: `base` 0.71, `interleaved` 0.80, **`llava` 0.34**. Adding generic web data hurt badly, and adding task-aligned interleaved data helped.
  - AgiBot sandwich action generalisation: 0.75 for both `base` and `interleaved`.
- About **6 GB of inference memory on one RTX 4090**. No latency or control rate is reported.

### Inconsistencies in the paper that Seeed records
- **Flow-matching sign.** The noising path's derivative is `A − Z`, the loss (Eq. 2) targets `Z − A`, and the sampler (Eq. 1) adds the predicted field. Read literally these do not align. Seeed keeps the equations and advises checking the implementation's convention.
- Web samples: 5.7M in Table 1, 6.2M in Appendix Table 6.
- Spatial-understanding data: 376k in Figure 3(a), 1.5M in §3.2.1.
- EO-Bench size: 648 questions in §3.3, categories that sum to 642, and "700 evenly distributed" in §4.2.
- Text and figures disagree about task totals in the generalisation study.

### LeRobot integration
- `--policy.path=lerobot/eo1-base` loads the converted checkpoint with the released VLM and trained action head.
- `--policy.attn_implementation=sdpa`, `--policy.dtype=bfloat16`.
- **Setting `policy.type=eo1` and initialising from Qwen alone does not load EO-1's pre-training.**
- Seeed gives no reproduction score for EO-1.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Qwen](../entities/qwen.md) · [LeRobot](../entities/lerobot.md) · [LIBERO](../entities/libero.md) · [SimplerEnv](../entities/simplerenv.md) · [ERQA](../entities/erqa.md) · [π0](../entities/pi-zero.md) · [OpenVLA-OFT](../entities/openvla-oft.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) (N1.5 baseline) · [FAST](../entities/fast-action-tokenization.md) · [AgiBot](../entities/agibot.md) · [Franka Panda](../entities/franka-panda.md) · [DROID](../entities/droid.md) · EO-1, EO-Data1.5M, EO-Bench, RoboVQA, WidowX 250 S, SO100 (no wiki pages)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Embodied reasoning in VLMs](../concepts/learning/embodied-reasoning-vlms.md) · [Chain of thought](../concepts/learning/chain-of-thought.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) (EO-1 is the counter-example: one shared backbone, no expert split) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)

## Open questions

- The `llava` variant scoring 0.34 against 0.71 for control-only data is the most striking number on the page. It runs against the common finding that web co-training is neutral or helpful, and it rests on one table relayed second hand. It needs the primary.
- LIBERO `base` already reaches 98.2%, the same as the headline. On LIBERO the interleaved data therefore shows no measurable gain, and the evidence for interleaving is the real-robot completion scores.
- With no ablation of rectifying sampling, its contribution is unmeasured.
- The π0 LIBERO figure of 94.2% matches the value the [LIBERO page](../entities/libero.md) carries for π0. The OpenVLA-OFT figure of 97.1% matches the [OFT entry](../entities/openvla-oft.md).
