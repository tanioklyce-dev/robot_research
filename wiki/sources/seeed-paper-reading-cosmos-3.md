---
title: "Cosmos 3: From Omnimodal World Modeling to Joint Video-Action Policies (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_cosmos3/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_cosmos3/
local_path: raw/2026-12-06-seeed-paper-reading-cosmos-3.md
sha256: c001d497149270a6b0df387a01d6469fe37c2bffd9f28fb8083aa9cf0f79cc3c
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, cosmos-3, world-action-model, mixture-of-transformers, action-mid-training, robolab, libero, roboarena, lerobot]
---

## Summary

A teaching walkthrough of the robot-relevant parts of the [Cosmos 3 technical report](cosmos-3-technical-report.md) (arXiv 2606.02800v4), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It explains the three action modes (forward dynamics, inverse dynamics, policy) as different choices of which tokens are clean and which are noised, and then spends its second half on the **LeRobot v0.7.0 adapter**: which checkpoints exist, what they score, and which labels must not be merged.

> [!note] Secondary source; the primary is already in the wiki
> The [technical report page](cosmos-3-technical-report.md) is the authority. The figures Seeed quotes from the report match it. What is new here is the full three-column RoboLab table and the adapter details.

## Key claims

- **Three modes from one trajectory.** Forward dynamics keeps actions clean and predicts video. Inverse dynamics keeps the visual transition clean and predicts actions. Policy mode noises and predicts both. Seeed stresses these are alternative generation modes, not stages run in sequence.
- **Architecture.** A causal understanding path handles text and optional ViT vision tokens. A generation path denoises continuous video, audio and action tokens. Each has its own normalisation, projections and feed-forward weights, and shared attention connects them. Understanding queries are masked from generated tokens. Seeed distinguishes this pathway-based [MoT](../concepts/learning/mixture-of-experts.md) from sparse MoE routing.
- **Policy-mode prompts carry frame rate, resolution, view layout and idle frames**, to align visual and action time.
- **Action representation.** Consecutive poses define a relative transform. Translation plus **6D rotation** encode motion, and grasp channels encode manipulation state. Per-domain projections map each body into the shared width. In the adapter recipes DROID uses eight joint/gripper channels and LIBERO uses ten channels with 6D rotation, converted back to the simulator's seven. *"Padding cannot substitute for these conversions."*
- **RoboLab, 120 tasks × 10 trials, by instruction specificity:**

| Model | Vague | Default | Specific |
|---|---|---|---|
| Cosmos3-Nano, action-mid-trained init | 20.6% | 36.8% | 39.7% |
| Cosmos3-Nano, general-pretrained init | 16.7% | 28.1% | 30.2% |
| π0.5 | 15.2% | 28.0% | 28.1% |

- **LIBERO-10 adaptation, 500 rollouts per checkpoint:** mid-trained init reaches 24.6% / 91.4% / 97.4% at 500 / 1,000 / 2,000 updates; general-pretrained init reaches 0.0% / 73.8% / 95.2%. The gap closes with training.
- **RoboArena:** a leading *preference rating* recorded on 2026-05-30, which Seeed notes is neither a success percentage nor a claim about the current ranking.

### LeRobot integration (v0.7.0)
- Two sizes: **Nano at about 16.5B** and **Edge at about 4.6B** (`--policy.type=cosmos3_nano` / `cosmos3_edge`). By default mainly the generation path and action modules train.
- Checkpoints: base, DROID, four-suite LIBERO (`lerobot/Cosmos3-Nano-Policy-LIBERO`), and LIBERO-10 only.
- **Three LIBERO figures that must keep separate labels:** the four-suite Nano / Edge checkpoints average **97.90% / 97.95%** (500 episodes per suite); the LIBERO-10-only Nano checkpoint scores **97.6%**; the report's mid-trained init at 2,000 updates scores **97.4%**.
- `--policy.save_predicted_video=true` decodes and saves the imagined rollout, at extra cost. Video decoding is otherwise optional.
- Adapting a base: `load_action_modules=false` initialises fresh target modules, evaluation must load the trained ones, and EMA recipes need the EMA checkpoint.
- The adapter does not expose the full omnimodal model.

## Cross-check against the primary

- RoboLab specific 39.7% vs π0.5 28.1%, LIBERO-10 24.6% vs 0.0% at 500 updates and 97.4% at 2,000, RoboArena date: all match the [report page](cosmos-3-technical-report.md).
- The Nano size is 16.5B here and in the [LeRobot release notes](lerobot-v0-7-0-release.md), against the report's nominal "16B" tier. Same model, different rounding.
- **Seeed's instruction-specificity framing sharpens a figure the wiki quotes loosely.** The 36.8% that other pages cite for Cosmos 3 Nano on RoboLab is the *default*-instruction score and the 39.7% is the *specific*-instruction score. Comparisons should use matching columns.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) · [LeRobot](../entities/lerobot.md) · [RoboLab](../entities/nvidia-robolab.md) · [RoboArena](../entities/roboarena.md) · [LIBERO](../entities/libero.md) · [DROID](../entities/droid.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- The MolmoSpaces result added in the report's June revision is not mentioned, though Seeed cites v4.
- Nothing here bears on Edge's on-device latency. See the [Thor hardware-in-the-loop measurement](so101-cosmos-edge-thor-hil.md) for that.
