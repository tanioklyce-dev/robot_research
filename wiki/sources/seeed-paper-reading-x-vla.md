---
title: "X-VLA: Absorbing Embodiment Differences with Learnable Soft Prompts (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_x_vla/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_x_vla/
local_path: raw/2026-12-06-seeed-paper-reading-x-vla.md
sha256: 4b64df4f459b348e016fc40a2acbc486f2ad3a7fa23235162fb3a9d4844212bd
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, xvla, soft-prompt, cross-embodiment, florence-2, flow-matching, parameter-efficient-finetuning, libero, lerobot]
---

## Summary

A short teaching walkthrough of the [X-VLA paper](xvla-paper.md) (arXiv 2510.10274v1), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It explains [soft prompts](../concepts/learning/soft-prompt-cross-embodiment.md) as learned per-domain vectors injected early in action generation, and spends most of its effort on what they do not do: fix units, rotation conventions, arm ordering or gripper direction. Its practical content is a warning about two different LIBERO numbers, the paper's full-adaptation **98.1%** and the **approximately 93%** documented for the LeRobot `lerobot/xvla-libero` checkpoint.

> [!note] Secondary source; the primary is already in the wiki
> The [paper page](xvla-paper.md) and the [X-VLA entity page](../entities/x-vla.md) are the authority. Every paper figure Seeed quotes matches them. Seeed names no authors and omits most of the paper: five of six benchmarks, the ablation path, the pretraining data, and the cloth-folding numbers. What is new here is the LeRobot checkpoint's documented score and the adapter flags.

## Key claims

- **A domain is not a robot model.** A domain identifier selects a set of trainable vectors, and one domain can stand for a camera, controller and dataset configuration. Assigning a new identifier supplies no trained controller.
- **Why not output heads alone.** A per-domain output projection fixes dimensions but does not inform earlier visual interpretation. Per-domain input projections can disturb pretrained representations. Hand-written robot descriptions need manual design. In the paper's comparison under aligned recipes, soft prompts reach the lowest held-out action error late in training. That axis is offline prediction error, not task success.
- **Architecture.** Florence-Large encodes the main view and the instruction. A shared vision backbone encodes auxiliary views. State, noisy actions and time embeddings are projected and fused with the domain prompts through standard Transformer layers. Domain-specific modules are **0.04%** of the architecture.
- **Action representation.** End-effector position, 6D rotation and gripper state. Pretraining predicts **30 trajectory anchors over four seconds**, which Seeed notes is not a deployment control rate.
- **Adaptation.** Warm up new prompts with pretrained weights frozen, then unfreeze for joint training. Separately, a parameter-efficient experiment updates about **9M parameters, 1% of the model**.
- **Results quoted:** full-adaptation X-VLA-0.9B on LIBERO 98.2% / 98.6% / 97.8% / 97.6% (Spatial / Object / Goal / Long), mean about 98.1%. The 9M-parameter experiment: about 93% on LIBERO and 54% on Simpler-WidowX.
- Real-robot cloth manipulation is mentioned without figures.

### LeRobot integration (v0.7.0)
- `--policy.path=lerobot/xvla-base` starts from the cross-embodiment base. `--policy.domain_id` selects the domain prompts and must match the data and control configuration.
- `--policy.action_mode=auto` selects action processing. It cannot repair physical units or coordinate conventions.
- Training fragments: `--policy.dtype=bfloat16 --policy.train_soft_prompts=true --policy.train_policy_transformer=true`.
- **The documented fine-tune is a full fine-tune.** It trains more than the prompts. Reproducing the paper's 1% experiment requires restricting the trainable modules explicitly.
- **`lerobot/xvla-libero` is documented at approximately 93%**, which Seeed keeps "separate from the paper's full-adaptation 98.1%."
- Dedicated LIBERO processors handle wrist-camera rotation and state and action conventions. A bare network call bypasses them.

## Cross-check against the primary

- Per-suite LIBERO, the 98.1 mean, Florence-Large, 0.04% domain-specific parameters, 30 anchors over 4 s, the two-step adaptation, and 93% / 54% at 9M tuned parameters: all match the [paper page](xvla-paper.md) and the PDF (Tab. 2, Tab. 3).
- Seeed says "approximately 9M parameters". The paper page specifies that this is **LoRA**, with per-suite LIBERO of 95.4 / 96.6 / 96.0 / 84.2. Seeed drops the method name and the per-suite spread. The Long suite is where the 1% model loses 13 points to the full model.
- **The LeRobot checkpoint figure and the paper's LoRA figure are both "about 93%".** Seeed presents them in different paragraphs as different things and does not say whether they are related. The LeRobot checkpoint is about 5 points below the paper's full-adaptation result either way.
- Omitted and relevant: the paper's finding that naive heterogeneous pretraining lowered Simpler-WidowX from 39.6 to 25.0, and the full-adaptation Simpler-WidowX score of 95.8. A reader of Seeed's page alone sees only the 54% figure for that benchmark.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [X-VLA](../entities/x-vla.md) · [Florence-2](../entities/florence-2.md) · [LeRobot](../entities/lerobot.md) · [LIBERO](../entities/libero.md) · [SimplerEnv](../entities/simplerenv.md) · [Franka](../entities/franka-panda.md)

## Concepts touched

[Soft-prompt cross-embodiment conditioning](../concepts/learning/soft-prompt-cross-embodiment.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Low-rank adaptation](../concepts/learning/low-rank-adaptation.md) · [Flow matching](../concepts/learning/flow-matching.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- Why does `lerobot/xvla-libero` sit at about 93% when the paper's full adaptation reaches 98.1%? Candidates are a parameter-efficient checkpoint, a different evaluation protocol, or a port gap. The v0.7.0 release notes list two LIBERO-related X-VLA fixes (action-chunk computation and LIBERO processors), so the documented figure may predate them. The LeRobot X-VLA documentation is the place to check.
- Seeed's warning that prompts do not fix physical conventions bears on the [X-VLA entity page](../entities/x-vla.md)'s open question about 5-DOF arms: the conversion work sits in the processors, outside what a new prompt can learn.
