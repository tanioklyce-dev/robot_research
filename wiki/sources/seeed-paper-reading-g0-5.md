---
title: "G0.5: Reasoning and Action in One Sequence (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_g05/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_g05/
local_path: raw/2026-12-06-seeed-paper-reading-g0-5.md
sha256: 8142e32eb1e81509e087225fe6d8fbbdbbc52140ec25a35abdd82a83a200ac6f
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-11
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, g0-5, galaxea, autoregressive-vla, action-tokenization, residual-vector-quantization, embodied-cot, visual-memory, cross-embodiment, behavior-challenge, droid, so-101, lerobot]
---

## Summary

A teaching walkthrough of **G0.5** ("Galaxea G0.5: One Autoregressive Stream for Robot Reasoning and Action", Galaxea Team, arXiv 2608.11739v1, 2026-08-12), from Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. G0.5 drops the separate flow-matching action expert as its main path. **One Qwen3.5-2B decoder writes optional reasoning (subtask, bounding box, 2D trace, action hint) and then discrete action codes, under a single next-token loss.** A learned cross-embodiment tokenizer, ActionCodec, turns the codes back into continuous chunks. The paper reports seven evaluations, including 76.7% average real-robot success against π0.5's 53.3%. The most direct evidence for the design is a toggle on one checkpoint: turning reasoning on raises stages completed on a five-stage task from 2.4 to 3.8.

> [!note] Secondary source; no primary in the wiki
> The paper (arXiv 2608.11739) is not ingested. Every figure below is Seeed's paraphrase and is unchecked. The wiki's other G0.5 coverage is the [LeRobot v0.7.0 release](lerobot-v0-7-0-release.md) and the [RoboDojo](../entities/robodojo.md) leaderboard. The backbone, the four converted checkpoints and the non-commercial licence agree with that release blog.

## Key claims

### Design
- **Backbone:** initialised from Qwen3.5-2B. Inputs are images, instruction, robot state and an embodiment identifier.
- **Pretraining data:** robot demonstrations from **14 embodiments** plus general and embodied VQA. Each robot example uses one of **eight reasoning formats**, sampled with weights. One format has no reasoning, so the model can also act directly.
- **Reasoning labels are generated.** Subtasks come from temporal segmentation plus a multimodal annotator. Bounding boxes come from a vision model plus tracking. 2D traces come from forward kinematics projected into the head camera.
- **Shared 27-dimensional action layout:** left arm 9 + gripper 1, right arm 9 + gripper 1, lower body 7 (torso and base). The converted LeRobot SO-101 checkpoint uses a 20-dimensional internal layout.
- **ActionCodec.** Actions are grouped by body part and compressed by **residual vector quantization**, with a temporal contrastive objective. Each round emits one group marker plus eight codes per active group. With two rounds, one active arm costs 2 × (1 + 8) = **18 tokens** and two arms cost 36. Idle groups can be omitted. Seeed notes the paper's sequence-template figure shows both arm markers always emitted, while the text allows omission.
- **Visual memory.** Factorised spatial and temporal attention is inserted every four layers of the vision transformer. Only the current-frame representation, which has absorbed earlier frames, reaches the decoder. History frames are randomly dropped in training. BEHAVIOR post-training uses single frames, and the contribution of history is not measured separately.
- An optional flow-matching head reads the backbone's hidden states and can also use the reasoning context.
- Because the autoregressive policy gives token log-probabilities directly, it supports policy-gradient fine-tuning. In a GRPO comparison on four LIBERO tasks the autoregressive head reaches a higher final mean success than the flow-matching variant. Seeed gives no numbers.

### Results (as relayed by Seeed)
**Reasoning toggle, one checkpoint, four settings:**

| Measure | AR, CoT off | AR, CoT on | FM, CoT off | FM, CoT on |
|---|---|---|---|---|
| Air Fryer, stages completed (of 5) | 2.4 | 3.8 | 2.1 | 2.7 |
| Pick-and-place language following (64 trials) | 65.6% | 67.2% | not given | not given |

- The long-horizon tests use **five trials per setting** and the **current subgoal is supplied at runtime**. Effects of rewording a prompt are qualitative.

**Comparisons with other policies:**

| Evaluation | G0.5 | π0.5 | Other |
|---|---|---|---|
| R1-Lite / R1-Pro fine-tuning, 6 task-embodiment settings × 15 episodes, mean success | 76.7% | 53.3% | GR00T N1.7 24.4% |
| R1-Lite pick-and-place after 50 h of task data, 64 trials: language following / task success | 84.4% / 75.0% | 68.8% / 65.6% | |
| DROID, 10 tasks × 10 trials, held-out environments and objects | 82.5% | 57.5% (π0.5-DROID) | MolmoAct2-DROID 52.0% |
| 2025 BEHAVIOR Challenge, 50 tasks × 10 instances, goal-condition score | 0.2904 (1 epoch), 0.3136 (4 epochs) | 0.2626 (4 epochs) | Winning entry 0.2605, using four checkpoints |
| LIBERO, four suites | 98.9% | | |
| RoboTwin 2.0, mean of clean and randomized | 93.3% | | |
| SimplerEnv-Bridge, no robot-state input | 87.3% | | |

- **Where π0.5 wins:** box transport and stacking, 93.3% against G0.5's 80.0%.
- **Low-contrast failure:** placing a towel in a low-contrast drawer succeeds in 60% of trials. Adding high-contrast markers raises it to 100%.
- BEHAVIOR scores average two evaluation runs and count the proportion of goal conditions met, with partial credit. They are not full-task success rates.

### LeRobot integration
| Checkpoint | Action path | Predict / execute | Interface |
|---|---|---|---|
| `lerobot/g05_base` | ActionCodec or FM; CoT supported | 32 / 16 | 27-D whole body; R1 Lite processor with head and two wrist cameras, six frames |
| `lerobot/g05_libero` | FM, System 1 | 32 / 10 | single arm mapped to 20-D |
| `lerobot/g05_robotwin20` | FM, System 1 | 32 / 8 | two arms mapped to 20-D |
| `lerobot/g05_so101` | ActionCodec or FM; CoT supported | 32 / 16 | six controls mapped to 20-D; external and wrist camera |

- `--policy.action_head=actioncodec|flow` selects the head. `--policy.runtime_system=system2` turns on reasoning and needs a checkpoint with `predict_cot=true`. `--policy.runtime_cot_fields='["bbox","subtask"]'` requests both fields. The two settings are independent.
- Training the reasoning outputs on your own data needs subtask and bounding-box labels. Ordinary demonstrations supply only action targets.
- **The converted LIBERO and RoboTwin checkpoints use the flow-matching head without reasoning**, which is not the autoregressive path the paper's design argues for. Seeed gives **no LeRobot reproduction score**; it says the paper's simulation scores come from Galaxea's own evaluation setup.
- Licence: **G0.5 Community License, with non-commercial restrictions.**

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Galaxea R1](../entities/galaxea-r1.md) (R1-Lite and R1-Pro are the evaluation robots) · [LeRobot](../entities/lerobot.md) · [Qwen](../entities/qwen.md) · [π0.5](../entities/pi-zero-5.md) · [GR00T](../entities/nvidia-groot.md) (N1.7 baseline) · [MolmoAct2](../entities/molmoact2.md) (DROID baseline) · [DROID](../entities/droid.md) · [BEHAVIOR](../entities/behavior-benchmark.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [SimplerEnv](../entities/simplerenv.md) · [SO-ARM101](../entities/so-arm101.md) · [FAST](../entities/fast-action-tokenization.md) · [RT-2](../entities/rt-2.md) · [OpenVLA](../entities/openvla.md) · [RoboDojo](../entities/robodojo.md)

No pages: G0.5, G0, Galaxea (the company), ActionCodec, ECoT.

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Chain of thought](../concepts/learning/chain-of-thought.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Flow matching](../concepts/learning/flow-matching.md) · [RL for flow-matching VLAs](../concepts/learning/rl-for-flow-matching-vlas.md) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)

## Open questions

- **MolmoAct2-DROID scores 52.0% here and 87.1% in its own paper.** The [MolmoAct2 paper](molmoact2-paper.md) reports 87.1% real-world DROID zero-shot under its own protocol. Galaxea's ten tasks in held-out environments are a different test, so this is not a contradiction, but it is a 35-point spread on nominally the same checkpoint and embodiment depending on who runs the evaluation.
- The reasoning toggle rests on five trials per setting with the subgoal supplied by hand. Does the gain hold when the model must infer the subgoal itself?
- The wiki's [BEHAVIOR page](../entities/behavior-benchmark.md) cites 12.4% full-task success for the 2025 challenge winner. Seeed relays 0.2605 for the winner on the partial-credit goal-condition score. These are different metrics and should not be compared.
- How fast is autoregressive decoding of 18 to 36 action tokens plus reasoning text on edge hardware? Seeed gives no latency.
- The SO-101 checkpoint supports CoT and both heads. That makes it the one G0.5 checkpoint that can test the paper's main claim on a low-cost arm, within the non-commercial licence.
