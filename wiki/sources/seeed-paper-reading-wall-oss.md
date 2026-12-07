---
title: "WALL-OSS: How Vision-Language Understanding Connects to Embodied Actions (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_wall_oss/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_wall_oss/
local_path: raw/2026-12-06-seeed-paper-reading-wall-oss.md
sha256: c0c4b74b9917e3a6f7645a372d479722c29413a098d00b56923d2cd002d2bd1f
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, wall-oss, x-square-robot, uni-cot, embodied-vqa, discrete-to-continuous, fast-tokenizer, flow-matching, qwen2.5-vl, mixture-of-experts, lerobot]
---

## Summary

A teaching walkthrough of **WALL-OSS** ("Igniting VLMs toward the Embodied Space", arXiv 2509.11766v1), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. Seeed names no authors. The LeRobot checkpoint is published under the `x-square-robot` organisation. WALL-OSS turns [Qwen](../entities/qwen.md)2.5-VL-3B into a VLA in two stages: **Inspiration** (embodied VQA plus discrete FAST action tokens through the language head) and **Integration** (a flow-matching action branch, trained first with the VLM frozen and then jointly). **Uni-CoT** trains one model to go from instruction to reasoning to subtask to continuous action, with the intermediate steps optional. Seeed's page is as much an audit as a summary: it lists what v1 of the paper leaves unspecified and where it contradicts itself.

> [!note] Secondary source; no primary in the wiki
> The wiki has no WALL-OSS paper page and no entity page. The name appears as a baseline in the [GR00T 2 whitepaper](gr00t-2-whitepaper.md) (RoboDojo) and `wall_x` is in the [LeRobot](../entities/lerobot.md) entity's policy list. Every number below is Seeed's paraphrase and is unchecked. This is the first release. [WALL-OSS-0.5](seeed-paper-reading-wall-oss-05.md) is a separate report with a different training recipe.

## Key claims

All figures in this section are as relayed by Seeed.

### Architecture
- Backbone Qwen2.5-VL-3B. Tokens share self-attention. After attention, **static routing** sends vision-language features to one feed-forward network and action features to another. The branch is chosen by token type, not by a learned gate. This is the pathway kind of [mixture of experts](../concepts/learning/mixture-of-experts.md).
- Four output paths: text (reasoning, subtasks), discrete FAST action tokens, and a continuous `T × d` velocity field from the flow head, conditioned on vision-language features and robot state.
- "3B" names the backbone. Total parameters, hidden widths, token counts, the action dimension and the chunk length are not reported. The architecture figure's `(a₁, …, a₂₀)` is schematic.

### Training
| Stage | Supervision | What trains |
|---|---|---|
| Inspiration | Embodied VQA, text, subtasks, CoT, [FAST](../entities/fast-action-tokenization.md) tokens | The VLM path |
| Integration, phase 1 | Continuous flow matching | Action branch and flow head; VLM frozen |
| Integration, phase 2 | Flow matching, joint | VLM unfrozen |

- **Uni-CoT with "path-drop":** training mixes samples that include intermediate reasoning with samples that go directly from instruction to action. The drop rate and the inference-time rule for choosing a path are not reported.
- The FAST configuration, objective weights, step counts, batch size, learning rates and hardware are not reported. Seeed's verdict: "Figure 4 alone cannot reproduce training."

### Data
| Source | Share (paper's Figure 5) | Content |
|---|---|---|
| Internal robot actions | 57.5% | Kitchen, clothing and storage, mobile pick-and-place, assembly |
| Open robot actions | 33.1% | [DROID](../entities/droid.md), BC-Z, BridgeData V2 and others |
| Multimodal VQA | 9.4% | General and embodied QA |

- The denominator of these shares (hours, samples or mixing weight) is not stated.
- Positions are standardised to metres and angles to radians. A maximum-DoF template with masks handles missing joints.

### Results (paper)
- **Embodied VQA** (Table 2, manually judged):

| Category | Qwen2.5-VL-3B | WALL-OSS |
|---|---|---|
| Object grounding | 46.1% | 91.6% |
| Scene captioning | 57.7% | 87.6% |
| Action planning | 59.8% | 69.0% |

- **Zero-shot Instruction-Pick-Place** (no task fine-tuning): mean progress 85% for seen objects and containers, 61% for new objects. These are progress scores, not success rates.
- **Fine-tuned tasks** use 500 to 1,600 episodes each (Place-by-Color 500, Block-Spell 1,600, Set-Table 1,500, Tidy-Bedroom 1,000, Collect-Waste 900, Pick-Place-Cup 500). Baselines are [π0](../entities/pi-zero.md) and [Diffusion Policy](../entities/diffusion-policy.md).
- Success rates from the prose: waste collection in distribution is 100% for WALL-OSS and π0 and 80% for Diffusion Policy. In a new scene Diffusion Policy falls to zero and both pre-trained models stay above 80%. Cup placement exceeds 90% for both pre-trained models and is below 20% for Diffusion Policy.
- **π0 is higher on cup placement**, and the paper acknowledges π0 remains better at fine manipulation.
- Long-horizon tasks (table setting, bedroom tidying) exceed five stages and average over three and five minutes. Only 1% of long-task training data carries subtask labels.
- **Instructed-block selection accuracy** (Table 3):

| Block type | WALL-OSS, multimodal co-training | WALL-OSS, action-only | π0, action-only |
|---|---|---|---|
| Letters | 87% | 26% | 9% |
| Numbers | 95% | 80% | 35% |

  This compares fine-tuning recipes. Grounding, CoT and subtask supervision change together, so no single one is isolated.
- Evaluation was run blind by a third party. Trial counts, scoring rules and error bars are not fully published.

### Inconsistencies in the paper that Seeed records
- Pre-training data: "over 10,000 hours" in §4, "over tens of thousands" in §4.4.
- Task count: §5.1 says six manipulation tasks, §5.1.1 and Figure 6 list seven.
- Collect-Waste demonstrations: 900 in §5.1.1, 1,000 in the results.
- CoT supervision is given as 1% of "training data" in one place and 1% of "training frames" in another.
- Prose success rates and Figure 7's progress bars are labelled differently and do not line up for waste collection.
- VQA co-training ratios are written 1:15 and 1:100 without units or order.

### LeRobot integration
- `--policy.type=wall_x` is the LeRobot policy type for WALL-OSS.
- `--policy.pretrained_name_or_path=x-square-robot/wall-oss-flow` loads the continuous-action checkpoint.
- `--policy.prediction_mode=diffusion --policy.attn_implementation=eager`. "diffusion" is the implementation's name for the continuous mode.
- Seeed gives no reproduction score for WALL-OSS.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Qwen](../entities/qwen.md) · [FAST](../entities/fast-action-tokenization.md) · [π0](../entities/pi-zero.md) · [Diffusion Policy](../entities/diffusion-policy.md) · [ACT](../entities/act.md) · [DROID](../entities/droid.md) · [LeRobot](../entities/lerobot.md) · WALL-OSS, X Square Robot, BC-Z, BridgeData V2 (no wiki pages)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Chain of thought](../concepts/learning/chain-of-thought.md) · [Embodied reasoning in VLMs](../concepts/learning/embodied-reasoning-vlms.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Mixture of experts / transformers](../concepts/learning/mixture-of-experts.md) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) (phase 1 freezes the VLM, phase 2 does not) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Control abstraction levels](../concepts/robotics/control-abstraction-levels.md)

## Open questions

- The paper has no ablations isolating the Inspiration stage, static routing or path-drop. The only controlled evidence is Table 3, which is about fine-tuning supervision.
- No chunk length, control rate or latency is reported, so nothing here supports a real-time claim.
- Which model is the "WALL-OSS" in the GR00T 2 whitepaper's RoboDojo table? The wiki's [world-action-model page](../concepts/world-models/world-action-model.md) names it WALL-OSS-1.0-lite, which is neither this release nor 0.5.
