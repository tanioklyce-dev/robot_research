---
title: "FLUX 3 Action: Balancing Joint Video-Action Prediction and Runtime Cost (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_flux3/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_flux3/
local_path: raw/2026-12-06-seeed-paper-reading-flux-3.md
sha256: d01461d5f5d1d1210b21a9f3cc579d6cbca16cbf7fd07785e9d5f95a5a0850f6
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, flux-3, flux-3-action, black-forest-labs, world-action-model, classifier-free-guidance, distillation, real-time-factor, robolab, droid, so-101, lerobot]
---

## Summary

A short teaching walkthrough of the **FLUX 3 Action report** from [Black Forest Labs](../entities/black-forest-labs.md) (`bfl.ai/models/flux-3-action`; no arXiv id is given), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. As relayed, [FLUX 3](../entities/flux-3.md) Action is an approximately **7B** model that **jointly denoises future video latents and continuous actions in one shared transformer**, after video-heavy pretraining and an action mid-training stage. The report studies action formats, noise schedules, separate guidance scales for video and action, weight averaging and distillation. Seeed's main point is that the base, guidance-distilled and single-step checkpoints have different scores and speeds, and that their best numbers cannot be combined.

> [!note] Secondary source; the report itself is not in the wiki
> The wiki holds the July 2026 [FLUX 3 launch posts](flux-3-launch.md), which describe **FLUX-mimic**: a light action decoder reading a frozen FLUX 3 backbone. The FLUX 3 Action report that Seeed walks through is a different document about a different design, and it is not ingested. Other FLUX 3 Action numbers in the wiki come from a competitor's report ([Praxis-1](runway-praxis-1-technical-report.md)).

## Key claims

- **Architecture.** A frozen video VAE encodes observations and a frozen text encoder supplies the instruction. One transformer denoises video and action representations together, and the two are decoded separately. Skipping RGB decoding does not remove future-latent prediction. Seeed contrasts this with [Fast-WAM](../entities/fast-wam.md), which drops future-video tokens at inference.
- **Data.** Video is over 95% of pretraining **tokens**. Action mid-training adds gameplay, egocentric hands, handheld grippers and teleoperation, and keeps multimodal data in the mix.
- **Action format "EE50".** 25 channels for each of a primary and secondary effector: position, 6D rotation and hand or gripper values, padded where unused. Some data uses joint-space heads instead. The SO-101 adapter uses six absolute joint/gripper commands and does not execute the first six EE50 values.
- **Noise schedules.** Video and actions have different signal-to-noise structure, so the report adjusts training-time noise distributions per modality.
- **DROID fine-tuning.** Larger-batch joint fine-tuning eventually exceeds end-effector fine-tuning. Existing end-effector heads help at smaller budgets. No figures are given.
- **Split guidance.** Classifier-free guidance is set separately for video and action. On a full RoboLab-120 sweep the peak is **42.00% at video guidance 4 and action guidance 1**. Raising both is worse.
- **Weight averaging.** In the DROID comparison raw weights score **36.50%** and the selected online Power EMA **42.00%**. The SO-101 integration reports mixed EMA benefits.
- **Distillation.** Guidance distillation removes the paired conditional/unconditional passes. Step distillation then reduces sampling to one update, with an accuracy cost.
- **Real-time factor (RTF)** is processing time divided by the duration of predicted motion. Seeed stresses that RTF and per-query latency rank configurations differently. The report's RTF advantage over π0.5 depends on precision and GPU class. Seeed quotes no latency or RTF values.

### Report results (as relayed by Seeed)

| Configuration | RoboLab-120 success |
|---|---|
| Raw weights, no EMA (DROID comparison) | 36.50% |
| Single-step distilled checkpoint | about 38.3% |
| Selected online Power EMA (DROID comparison) | 42.00% |
| Guidance sweep peak: video 4, action 1 | 42.00% |
| Guidance-distilled checkpoint | about 42.2% |
| "The authors' release article separately lists" | 42.92% |

- **Real Franka.** Positronic evaluated ten DROID tasks with **three trials each**, a 240-second limit, matched conditions and a blinded operator. FLUX 3 Action completed **28/30**.
- SO-101 clips show changed objects, containers and camera placements. No trial counts are given.

### LeRobot integration (v0.7.0)
- `--policy.path=black-forest-labs/flux-3-action-so101` loads the SO-101 checkpoint. `--config_path=examples/flux3/lora.json` selects the LoRA recipe.
- The SO-101 checkpoint uses scene and wrist cameras (`observation.images.scene`, `observation.images.wrist`), eight observation ticks, two separately encoded visual snapshots, and historical state/action conditions. It **predicts 42 actions and executes 32 at 30 Hz**. This is separate from the report's evaluation variants of about 2.13 s.
- The adapter supports inference and PEFT adaptation only. LoRA adapts the trunk while the action and conditioning heads train in full. New embodiments and full fine-tuning need the authors' standalone repository.
- The policy must be called every control tick to keep history current. Installation needs compatible PyTorch, CUDA and NATTEN builds.
- **Seeed gives no LeRobot reproduction score.**

## Cross-check against the wiki

- **RoboLab-120.** The wiki quotes FLUX 3 Action at **42.9%** throughout, taken from the [Praxis-1 report](runway-praxis-1-technical-report.md) and the public board. That matches the 42.92% Seeed attributes to BFL's release article. The report's own configurations score 42.00%, 42.2% and about 38.3%, so the board figure is one checkpoint, not the model's score in general.
- **Real Franka, same ten tasks, same operator.** BFL's report: **28/30** (3 trials per task). Runway's [Praxis-1 report](runway-praxis-1-technical-report.md): **80/100** (10 trials per task). The checkpoint used in each is not stated here.
- **Video share.** The [launch post](flux-3-launch.md) says video prediction is "over 95% of total training compute". Seeed says over 95% of pretraining tokens. Compute and tokens are different budgets; one of the two is a loose paraphrase, or the documents differ.
- **LeRobot.** The [v0.7.0 release notes](lerobot-v0-7-0-release.md) list base, SO-101 and DROID checkpoints with "inference and LoRA only". Seeed agrees.
- **A BFL primary for FLUX 3 Action exists.** The [FLUX 3 entity page](../entities/flux-3.md) says of FLUX 3 Action being runnable outside the mimic partnership that "no BFL primary confirms it". Seeed links a BFL report and a BFL-owned Hugging Face checkpoint.

> [!warning] Contradiction
> The [Runway entity page](../entities/runway.md) says: "BFL decodes actions from a frozen backbone, while Runway fine-tunes the whole model with the video loss kept on." As relayed by Seeed from the BFL report, FLUX 3 Action "jointly predicts future video latents and continuous actions" in a shared transformer after "action mid-training", and LoRA "adapts the trunk". The frozen-backbone decoder is FLUX-mimic in the [launch post](flux-3-launch.md). The model Runway benchmarks against is FLUX 3 Action. Seeed is a secondary, so the BFL report should be read before the entity page is changed.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Black Forest Labs](../entities/black-forest-labs.md) · [FLUX 3](../entities/flux-3.md) · [LeRobot](../entities/lerobot.md) · [SO-ARM101](../entities/so-arm101.md) · [RoboLab](../entities/nvidia-robolab.md) · [DROID](../entities/droid.md) · [Franka](../entities/franka-panda.md) · [π0.5](../entities/pi-zero-5.md) · [Fast-WAM](../entities/fast-wam.md) · Positronic has no entity page.

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md) · [Control-rate ladder](../syntheses/platforms/control-rate-ladder.md)

## Open questions

- The BFL report is the primary for every number here and for the RTF and latency values Seeed leaves out. It should be ingested before any FLUX 3 Action figure is used in a decision.
- Which checkpoint produced 42.92% on the board, and which did Runway run for its 80/100?
- Is the SO-101 checkpoint base, guidance-distilled or single-step, and what does it cost per query on a consumer GPU? Seeed says only that consumer GPUs "do not automatically share the workstation/datacenter result".
- How does FLUX 3 Action relate to FLUX-mimic: same backbone weights with two action routes, or separate training runs?
