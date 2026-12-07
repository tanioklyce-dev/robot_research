---
title: "FineART-VLA: Connecting Long-Horizon Goals to Bimanual Actions Through Subtasks (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_fineart_vla/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_fineart_vla/
local_path: raw/2026-12-06-seeed-paper-reading-fineart-vla.md
sha256: 6a364484f510c3c04dc7d3e288225c2de10c9bdac77a81f32433b1f40fdf449d
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, fineart, fineart-vla, subtask-annotation, hierarchical-policy, knowledge-insulation, pi05, fast-tokens, bimanual, aloha, yam, lerobot]
---

## Summary

A teaching walkthrough of **FineART** ("Fine-Grained Annotated Robotic Trajectory Dataset and Vision-Language-Action Model for Bimanual Manipulation", arXiv 2609.36416v3), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. The page names no authors or lab. The [LeRobot v0.7.0 release](lerobot-v0-7-0-release.md) attributes the dataset to Scale AI and Hugging Face. FineART is a bimanual dataset whose episodes carry **temporally aligned subtask labels**. FineART-VLA extends [π0.5](../entities/pi-zero-5.md) so that one policy first predicts the next subtask in words and then generates actions conditioned on it. The clearest result is a spatial-language test: with subtask training, success at placing a donut in the left, middle or right bin goes from 32% to 100%.

> [!note] Secondary source; no primary in the wiki
> The paper (arXiv 2609.36416) is not ingested. Figures below are Seeed's paraphrase and are unchecked, except the dataset totals, which agree with the [LeRobot v0.7.0 release blog](lerobot-v0-7-0-release.md) ("40k+ bimanual episodes (1,718 hours) with 533k+ subtask annotations"). This Seeed page is short and gives few numbers.

## Key claims

### Dataset
- **40,543 episodes, 1,718 hours, 151 tasks, 533,913 subtasks.** That is about 13 subtasks per episode.
- Content: repeated pick-and-place and semantic organisation, plus a long tail of cloth manipulation, tool assembly, cable routing and precise insertion.
- Mid-training samples each task with weight proportional to the **square root of its frame count**, which flattens the imbalance between large and small tasks.

### Model
- **Configuration in the paper:** ALOHA, overhead and two wrist cameras, 14-dimensional joint and gripper state, 50-step chunks of 14-dimensional actions. SigLIP + Gemma backbone with a separate Gemma-style action expert, as in π0.5.
- **Three paths in one policy:** autoregressive subtask prediction from observation and goal; FAST-token prediction of actions, which supervises the backbone; a flow-matching expert that outputs the executed chunk from observation, state, subtask and noisy actions.
- **Loss:** `L = 10·L_flow + L_FAST + λ_text·L_text`.
- **Sampling split with subtask training on:** 30% of samples train goal-to-subtask prediction, 70% train subtask-conditioned actions.
- **[Knowledge insulation](../concepts/learning/knowledge-insulation.md):** the backbone keys and values read by the action expert are detached, so the flow loss does not update the backbone. Text and FAST losses still train it.
- **The runtime does not detect subtask completion.** It re-queries the subtask on a fixed, configurable interval from fresh observations and the original goal. A person can also supply the subtask.

### Results (as relayed by Seeed; ALOHA, 25 rollouts per task)
| Test | Without | With |
|---|---|---|
| Donut into left / middle / right bin, subtask training off vs on (insulation off in both) | 32% | 100% |
| Breakfast task (unseen full sequence), autonomous vs step-by-step human subtask guidance | 16% | 76% |
| Overall success, contact-rich long-tail data removed vs kept (steps fixed) | 14.0% | 24.7% |

- All 17 donut failures without subtask training chose the wrong bin.
- **The 76% breakfast figure includes a human supplying each subtask.** It does not measure autonomous planning. The autonomous figure is 16%.
- **2×2 ablation of subtask training and knowledge insulation** (25 trials per task, 50 per regime, 150 overall): the combination is best out of distribution. On simple shelf placement, insulation alone beats enabling both. Seeed gives no numbers for this ablation; it is a bar chart.
- An ALOHA-to-YAM study measures data efficiency after adaptation. Seeed gives no numbers.

### LeRobot integration (v0.7.0)
- `--policy.path=lerobot/fineart_vla_base` starts from the FineART mid-trained checkpoint. `--policy.type=fineart_vla --policy.pretrained_path=lerobot/pi05_base` is a different route that starts from π0.5 weights.
- Other fragments: `--policy.dtype=bfloat16`, `--policy.gradient_checkpointing=true`, `--policy.tokenizer_max_length=256`.
- **Datasets need temporally aligned subtask annotations** in `language_persistent` and `language_events`. An episode-level task string does not supply the supervision. Memory and VQA recipes need their own annotations.
- `lerobot-rollout` runs interactive execution; `--autosteer_interval_s=3` sets the planning-query interval.
- Seeed gives **no LeRobot reproduction score** and states that the integration settings "do not by themselves reproduce the paper's evaluation protocol."

> [!note] Two names, one checkpoint
> Seeed writes `lerobot/fineart_vla_base`. The LeRobot release blog writes `lerobot/FineART-VLA-subtask-midtrained`. On 2026-12-06 the Hugging Face URL for the first redirected to the second, so they are the same repository.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [π0.5](../entities/pi-zero-5.md) · [LeRobot](../entities/lerobot.md) · [ALOHA](../entities/aloha.md) · [YAM](../entities/yam.md) · [FAST](../entities/fast-action-tokenization.md) · [SigLIP](../entities/siglip.md) · [PaliGemma](../entities/paligemma.md) (the SigLIP + Gemma backbone family)

No pages: FineART, FineART-VLA, Scale AI.

## Concepts touched

[Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [Chain of thought](../concepts/learning/chain-of-thought.md) · [VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Imitation learning](../concepts/learning/imitation-learning.md)

## Open questions

- Autonomous success on the recombined breakfast task is 16%. The gap to 76% with human subtasks says the bottleneck is the model's own subtask prediction, not low-level control. Does the paper report planner accuracy directly?
- Absolute success is low throughout: 24.7% overall in the long-tail ablation's configuration. Seeed warns that this number belongs to that comparison only. What is the best configuration's overall figure?
- With no completion detection, a 3 s query interval can leave the policy on a finished subtask or switch it early. Is the interval ablated?
- Knowledge insulation combined with subtask training is best out of distribution, but insulation alone wins on simple shelf placement. The per-task numbers are needed before drawing a rule from it.
