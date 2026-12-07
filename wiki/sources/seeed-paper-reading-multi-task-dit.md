---
title: "LBM and MultiTask DiT: How Multitask Pretraining Helps Robots Learn (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_multi_task_dit/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_multi_task_dit/
local_path: raw/2026-12-06-seeed-paper-reading-multi-task-dit.md
sha256: 7a32463934e714a791d27c4b4b227104830d0df5b19c56601030c72be708a7ba
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, lbm, tri, multi-task-dit, diffusion-transformer, adaln, multitask-pretraining, evaluation, data-efficiency, lerobot]
---

## Summary

A teaching walkthrough of the [TRI LBM paper](tri-lbm-paper.md) ("A Careful Examination of Large Behavior Models for Multitask Dexterous Manipulation", arXiv 2507.05331v1), from Part 1 of [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives series](seeed-paper-reading-getting-started.md). It explains the conditional diffusion transformer, the pretraining and fine-tuning recipe, and the evaluation method, then compares the paper's configuration with **LeRobot's `multi_task_dit` policy** setting by setting. Seeed is careful to separate three things that are often merged: the TRI paper, the LeRobot implementation "inspired by" it, and the Boston Dynamics Atlas application.

> [!note] Secondary source; the primary is already in the wiki
> The [TRI LBM paper page](tri-lbm-paper.md) is the authority, but it was built from the project page and abstract, not the full PDF. This Seeed page supplies detail that page lacks: the training-configuration table, the dataset demonstration counts, the action and observation dimensions, the normalization bug, and the LeRobot defaults. Items marked "checked" below were verified against the arXiv v1 HTML during this ingest.

## Key claims

### Architecture (as relayed; DiT size checked)
- Vision: a CLIP image encoder, one CLS token per image, weights trainable and shared across cameras. Text: a CLIP text encoder, backbone frozen, projection trainable.
- Observation: two frames, up to six RGB views (missing cameras zero-padded). Proprioception is end-effector poses relative to the base and to the other end-effector, plus gripper widths. It is not a joint-angle vector.
- Action: per hand, 3 translation + 6D rotation + 1 gripper width, so **20 dimensions** for two hands, expressed relative to the current observation. The network outputs **16 steps × 20**.
- Conditioning: **6,732 observation features** across the two frames, concatenated into one vector that modulates action tokens through **adaLN**. **Eight DiT blocks, hidden dimension 768.** (Checked.)
- Inference: DDIM sampling. **16 steps generated, 8 executed**, policy loop at 10 Hz. Seeed's caution: 10 Hz does not mean ten new chunks per second.
- The paper "does not provide a systematic comparison across VLA architectures or establish that DiT always outperforms VLAs."

### Data (checked)
| Source | Hours | Tasks | Demonstrations |
|---|---|---|---|
| TRI-Ramen-Real | 468 | 362 | 46,063 |
| TRI-Ramen-Sim | 45 | 41 | 7,348 |
| TRI-Ramen-UMI | 32 | 129 | 10,851 |
| OXE-Ramen | about 1,150 | not given | not given |

- The three internal sources total about 545 hours, 532 tasks and 64,262 demonstrations. With OXE-Ramen the total is about 1,695 hours.
- Single-arm data is converted to bimanual format by zero-padding the missing arm and randomly swapping sides. Weighted sampling stops large sources dominating.
- **Normalization** is by quantile, computed separately per feature dimension, per relative timestep and per data source. The 2nd to 98th percentile maps to [−1, 1], clipped to [−1.5, 1.5]. The 6D rotation is excluded.

### Training configuration (as relayed by Seeed)
| Stage | Learning rate | Global batch | Steps |
|---|---|---|---|
| Multitask pretraining | 3e-4 | 2,560 | 48,000 |
| Real-world fine-tuning | 2e-5 | 320 | 30,000 |
| Simulation fine-tuning | 2e-5 | 320 | 10,000 |
| Real-world single-task baseline | 2e-5 | 320 | 100,000 |
| Simulation single-task baseline | 2e-5 | 320 | 25,000 |

- The vision encoder trains at one tenth of the learning rate of the rest.
- **"From scratch" means without robot pretraining. CLIP initialisation is kept**, and the single-task baselines get more target-task steps than the fine-tuned models.

### Evaluation method
- Two metrics: success rate (SR) and task completion (TC), the fraction of rubric milestones reached.
- Evaluators are blind to policy identity. Policies run in random order from matched initial conditions. Real-world resets use an image overlay of the target scene. Simulation uses matched seeds.
- Real world: **3 seen and 5 unseen tasks**. Simulation: **16 seen and 8 unseen tasks**. Each task, policy and condition gets 50 real or 200 simulated rollouts, with a few simulated combinations short of 200. Totals: about 1,800 real and over 47,000 simulated rollouts.
- Violin plots show Bayesian posteriors of the success probability. Compact Letter Display marks which groups differ significantly. A shared letter means no difference was detected, not that the policies are equal. (Checked.)

### Results (paper)
- **Unseen real-world tasks, nominal:** of five complex tasks, fine-tuned LBM has significantly higher TC on four and significantly higher **SR on only two**.
- **Unseen simulation tasks under distribution shift:** of five complex tasks, significantly higher TC on four and **SR on one**.
- **Seen simulation tasks:** the number where fine-tuned LBM has significantly higher SR rises from **3/16 nominal to 10/16 under distribution shift**. (Checked.) Absolute performance falls for most tasks under shift.
- **Data efficiency:** on real-world SetBreakfastTable, an LBM fine-tuned on **15%** of the target data has significantly higher TC than the baseline trained on all of it. In simulation, interpolated aggregate curves suggest **less than 30%** of the from-scratch data is needed for comparable performance. (Both checked.) Seeed notes these are two experiments and neither fixes a ratio for every task.
- **Scale:** more diverse pretraining helps most when target data is scarce. Seeed adds that these subset experiments "establish neither a universal scaling law nor benefits from increasing model parameter count".

### Limitations (as relayed)
- Pretrained LBMs without fine-tuning do not consistently beat single-task policies. The authors suggest weak language guidance from the small language encoder. Seeed notes the paper has no ablation isolating this.
- Violin plots capture evaluation uncertainty for fixed checkpoints, not variation across training runs. (Checked.)
- **Pretraining had a normalization bug**: some data used another source's parameters, and the main experiments were not all rerun. In the paper's supplementary check on seen simulation tasks, the corrected model was not significantly different under nominal conditions and was better on 4/16 tasks and in aggregate under distribution shift. (Checked.)
- Filtering stationary initial frames helped some single-task simulation policies and made some pretrained models pick the wrong task more often, so it was not applied uniformly.

### LeRobot integration (pinned to commit `f5c9bc0`)
`--policy.type=multi_task_dit`, which Seeed describes as "an implementation inspired by LBM rather than an exact reproduction of the paper's system".

| Component | TRI paper | LeRobot defaults |
|---|---|---|
| Objective | Diffusion noise prediction, DDIM sampling | `diffusion`; `flow_matching` also supported |
| Backbones | CLIP, vision trainable, text frozen | Same approach, `openai/clip-vit-base-patch16` |
| DiT size | 8 layers, hidden 768 | **6 layers, hidden 512, 8 heads** |
| Observation history | 2 frames | `n_obs_steps=2` |
| Action output | 16 steps × 20 dimensions | `horizon=32`, dimension from the dataset |
| Executed per chunk | 8 steps | `n_action_steps=24` |
| Cameras | 6 views, zero-padded | Count inferred from the dataset |
| Normalization | Quantiles by source, timestep and dimension | MIN_MAX for state and action, MEAN_STD for images |

- `num_inference_steps=None` falls back to `num_train_timesteps=100`, so the default is **100 denoising steps**.
- With two observation frames the 32-step window starts at `t−1`. Indices 1 to 24 are queued for execution and the last seven are unused. The constraint is `n_obs_steps − 1 + n_action_steps ≤ horizon`.
- 24 steps is 0.8 s at 30 Hz and about 2.4 s at 10 Hz. The queued segment runs open loop. A new chunk is generated when the queue empties, unlike [ACT](../entities/act.md)'s temporal ensembling.
- LeRobot gives CLIP initialisation only. It does **not** ship TRI's multitask-pretrained weights, so training this policy on your own data tests the architecture, not the paper's transfer result.
- The Boston Dynamics Atlas blog's **450M parameters, 48-step horizon and 24-step execution** describe the Atlas configuration, not LeRobot's defaults.
- No checkpoint is named and no reproduction score is reported.

## Cross-check against the primary

- Hours by source, the ~1,695 h total, ~1,800 real and 47,000+ simulated rollouts, 16 steps predicted with 8 executed, 10 Hz, 256×342 resize with 224×224 crop: all match the [paper page](tri-lbm-paper.md).
- **Unseen simulation tasks: five evaluated, eight held out.** The [paper page](tri-lbm-paper.md) lists "5 sim unseen long-horizon" tasks, which is what the paper evaluates (*"the same five 'unseen' simulation tasks"*, checked in arXiv v1). The paper also holds eight simulation tasks out of pretraining: the five Kitchen tasks plus one each from three other scenarios. The paper page is not wrong; it omits the three.
- **Data efficiency: "3–5× less data" and "15%" are both in the paper.** The paper page quotes the abstract-level 3–5×. The 15% (about 6.7×) is a single real task measured on TC, and "<30%" (more than 3.3×) is an interpolated simulation aggregate. They do not conflict, but the 3–5× figure should not be read as a per-task result.
- **Statistics.** The paper page names sequential hypothesis testing and Clopper-Pearson intervals. Seeed describes Bayesian posterior violins and Compact Letter Display. The arXiv text confirms Seeed's two. Seeed does not mention the other two, and this ingest did not check them.
- The paper page says the normalization finding is that "subtle design choices like data normalization can have large effects". Seeed adds what that page omits: the pretrained model in the main experiments was itself affected by a normalization error.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [TRI](../entities/tri.md) · [LeRobot](../entities/lerobot.md) · [Diffusion Policy](../entities/diffusion-policy.md) · [CLIP](../entities/clip.md) · [Franka Panda](../entities/franka-panda.md) (FR3) · [UMI](../entities/umi.md) · [Open X-Embodiment](../entities/open-x-embodiment.md) · [Atlas](../entities/atlas.md) and [Boston Dynamics](../entities/boston-dynamics.md) (the 450M configuration) · [ACT](../entities/act.md) · [reBot Arm B601](../entities/rebot-arm-b601.md) · [SO-ARM101](../entities/so-arm101.md)

## Concepts touched

[Large behavior models](../concepts/learning/large-behavior-models.md) · [Imitation learning](../concepts/learning/imitation-learning.md) · [Scaling laws for VLAs](../concepts/learning/scaling-laws-vla.md) · [Flow matching](../concepts/learning/flow-matching.md) (the LeRobot alternative objective) · [Operational space control](../concepts/robotics/operational-space-control.md) (differential IK and joint impedance under the policy)

## Open questions

- LeRobot's default of 24 open-loop steps is three times the paper's 8, with a smaller network and different normalization. No source here measures what that costs.
- 100 denoising steps per chunk is the default. Seeed gives no latency figure for `multi_task_dit`.
- The 20-dimensional end-effector action "cannot directly drive a single-arm joint controller". Seeed says to check dataset states and actions before adapting to the reBot or SO-ARM101 but shows no worked example.
- Seeed pins commit `f5c9bc0` and does not say which LeRobot release contains it.
