---
title: "π0.5: How Joint Training Supports Open-World Generalization (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_pi05/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_pi05/
local_path: raw/2026-12-06-seeed-paper-reading-pi05.md
sha256: 8120de2dbc2a8519f30df6c5ffb907c24e1b422ebbb1a06e62710785afb27e9d
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, pi-zero-5, pi05, physical-intelligence, co-training, hierarchical-inference, fast-tokenizer, flow-matching, mobile-manipulation, lerobot]
---

## Summary

A teaching walkthrough of the [π0.5 paper](pi-zero-5-paper.md) ("π0.5: a Vision-Language-Action Model with Open-World Generalization", arXiv 2504.16054v1), from Part 3 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It explains the two-level inference (pick a subtask, then generate actions for it), the two training stages (discrete FAST tokens first, a flow-matching expert added after), and what each data source contributes. It ends with a side-by-side comparison of π0 and π0.5. Its value to the wiki is the training recipe in numbers and a set of cautions about how to read the paper's scores.

> [!note] Secondary source; the primary is already in the wiki
> The [π0.5 paper page](pi-zero-5-paper.md) is the authority and the PDF is in `raw/`. Seeed's figures agree with it. Items marked "checked" below were confirmed against the PDF text. They are details the primary page does not carry.

## Key claims

### Robot and control interface
- Two mobile bimanual platforms. Each arm has six DoF plus a gripper (14 dimensions), the base has two translational and one rotational velocity, and the lift adds one or two. State and action are **18 or 19 dimensions** (checked).
- **Four cameras:** front, rear and two wrists. High-level inference uses all four. Low-level action generation uses the front and wrist views (checked).
- Outputs are target positions for arms, grippers and lift, plus base velocities, **tracked by a simple PD controller at 50 Hz** (checked). There is no separate trajectory planner or collision checker. The 50 Hz figure is the control rate, not the model's call rate.

### Training recipe
- **Pre-training: 280,000 steps** from [PaliGemma](../entities/paligemma.md), on robot actions as [FAST](../entities/fast-action-tokenization.md) tokens, subtasks, object locations and web image-text tasks. No continuous-action loss (checked).
- **Post-training: 80,000 steps.** A randomly initialised action expert of about 300M parameters is added. The loss is token cross-entropy plus **10 ×** the flow-matching loss (checked: `α = 10.0`). Laboratory cross-embodiment action data is dropped. Successful household mobile and stationary-arm demonstrations, subtasks and web data are kept, and expert language demonstrations are added.
- Actions are normalised to [−1, 1] by each dimension's 1st and 99th percentiles. Lower-dimensional robots are zero-padded.
- Attention is arranged so the continuous expert cannot read the FAST action tokens for the same chunk.
- **Unlike π0, state is discretised and enters the VLM as text tokens**, not as a continuous projection into the expert.
- VLM backbone: width 2048, 18 layers. Action expert: width 1024, 18 layers. Chunk of 50 control points, ten flow updates.
- "Language demonstrations": an expert picks the next subtask instruction while an already trained low-level policy executes it. These supervise what to do next.

### Data
- About 400 hours of mobile demonstrations from about 100 homes. In stage 1, **97.6% of training samples** come from outside the target household mobile-manipulation data. Seeed stresses this is a share of samples, not of hours.
- What each source adds, per Seeed's reading: stationary arms in many homes add environments and objects; lab cross-robot data adds skills; subtask annotations teach next-step choice; web data retains recognition and language; language demonstrations teach high-level sequencing.

### Results and how to read them
- Training-location scaling uses **3, 12, 22, 53, 82 and 104 locations**. The 104-location model approaches a model that has seen the evaluation setting.
- With the same robot data and similar steps, π0.5 beats π0 and **π0-FAST+Flow**. The latter already combines FAST and flow matching but has no subtask or web co-training, so the action-training change alone does not explain the gain.
- A variant trained on the full data but run **without explicit subtask inference is second best**. Removing language demonstrations or web data lowers performance. So saying the subtask before acting is not the whole effect.
- Removing other-robot data lowers controlled-task performance. Removing web data causes no significant drop there but hurts instruction following on unfamiliar objects.
- **Most figures report task-progress scores, not full-task success.** About ten trials per policy per task. Dishes-to-sink has eight possible points. Half the score does not mean half the trials succeeded.
- Quantitative real-home tests cover **three unseen homes** (checked). The 10 to 15 minute behaviours are demonstrations. Many quantitatively evaluated tasks last about 2 to 5 minutes.
- "New homes" mainly means new layouts, backgrounds and objects, not new task categories.

### π0 against π0.5 (Seeed's comparison table, condensed)

| Aspect | π0 | π0.5 |
|---|---|---|
| Action training | Continuous expert in pre- and post-training | FAST tokens in pre-training; expert added in post-training, both kept |
| Executed actions | Flow-matching chunks | Flow-matching chunks; FAST is a training signal |
| Long tasks | Follows a person or an external high-level VLM | The same model selects subtasks |
| State input | Continuous, projected into the expert | Discretised as tokens in the VLM |

Both use PaliGemma, an expert of about 300M parameters, 50 control points and ten flow updates. Seeed's caution on data: π0's "over 10,000 hours" is total robot demonstrations, while π0.5's "about 400 hours" counts only household mobile manipulation. The two figures do not show π0.5 wins with less data.

### LeRobot integration
- `--policy.type=pi05 --policy.pretrained_path=lerobot/pi05_base`. `pretrained_path` loads weights without restoring every checkpoint setting.
- `--policy.train_expert_only=true` freezes the VLM.
- `--policy.gradient_checkpointing=true --policy.dtype=bfloat16`. The default quantile normalisation needs `q01` and `q99` dataset statistics.
- Seeed gives no reproduction score for π0.5.

## Cross-check against the primary

- **Agree:** about 400 hours and about 100 homes, 97.6%, the 104-location result, the 300M expert, the web-data ablation, the π0 and π0-FAST+Flow comparison, ten trials per policy per task, and the drawer open-and-close failure.
- **Wording on the 104-location result.** The [primary page](pi-zero-5-paper.md) says the model "matches a control trained directly on data from the test homes". Seeed says it "approaches" that model and adds that this is "not a guarantee for every new home".
- **The primary page's open question is partly answered by the paper.** It says there are "No latency/control-rate numbers for the hierarchical inference loop". The paper does give the control rate: targets are tracked at 50 Hz with action chunking (PDF, checked). It gives no inference latency, so that half stands.
- **A parameter-count inconsistency inside the paper.** Seeed notes Figure 3 labels Gemma as 2.6B while Appendix E calls it a "2B VLM". Both labels appear in the PDF text (checked). Seeed declines to compute a total.
- **Chunk length notation.** The appendix writes `H = 49` with an inclusive endpoint (checked). That is 50 control points.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [π0.5](../entities/pi-zero-5.md) · [π0](../entities/pi-zero.md) · [Physical Intelligence](../entities/physical-intelligence.md) · [FAST](../entities/fast-action-tokenization.md) · [PaliGemma](../entities/paligemma.md) · [Open X-Embodiment](../entities/open-x-embodiment.md) · [LeRobot](../entities/lerobot.md)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [Control abstraction levels](../concepts/robotics/control-abstraction-levels.md) · [Imitation learning](../concepts/learning/imitation-learning.md)

## Open questions

- The paper gives no execution fraction for the 50-step chunk and no model-call rate, so the closed-loop rate of the deployed system is not recoverable from it.
- The LeRobot `pi05` policy takes a task string. Seeed does not say whether the adapter exposes the subtask-prediction step or only the action path.
- If the no-subtask-inference variant is second best, how much of the high-level benefit comes from training on subtask labels and how much from running the step at inference?
