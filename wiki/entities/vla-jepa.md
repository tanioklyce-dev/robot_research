---
title: VLA-JEPA
type: entity
subtype: model
created: 2026-05-07
updated: 2026-12-06
sources: 7
tags: [vla-jepa, vla-models, jepa, world-model, libero, simplerenv]
---

> [!warning] Name collision — not the same as [VL-JEPA](vl-jepa.md)
> **VLA-JEPA** (this page) is a USTC robot-policy paper (Sun et al., arXiv 2602.10098, Feb 2026) that adds a JEPA *auxiliary* objective inside a vision-language-**action** policy. **[VL-JEPA](vl-jepa.md)** is a separate Meta/LeCun **vision-language** model (Chen et al., arXiv 2512.10942, Dec 2025) that reframes the whole VLM by predicting text embeddings. Different groups, different ideas.

**VLA-JEPA** — "Enhancing Vision-Language-Action Model with Latent World Model." Augments a [VLA](../concepts/learning/vla-models.md) policy with a **JEPA-style latent world-model auxiliary objective**. Introduced in [Sun et al. (Feb 2026)](../sources/vla-jepa-paper.md) (USTC + collaborators).

## Approach
- "Leakage-free state prediction": a target encoder produces latent representations from future frames; the student pathway sees only the current observation.
- Aim: dynamics abstractions "robust to camera motion and irrelevant background changes" (paper abstract).
- JEPA serves as auxiliary representation-learning objective inside a VLA policy, **not as the policy itself**.

## Environments
- **LIBERO** — manipulation benchmark.
- **LIBERO-Plus** — extended LIBERO.
- **SimplerEnv** — Sapien-adjacent mid-weight simulator suite.
- **Real-world manipulation** — Franka Research 3, Robotiq gripper, three D435 cameras ([Seeed deep-dive](../sources/seeed-paper-reading-vla-jepa.md)).

## What the paper says (read from the PDF, 2026-12-06)

From the [paper](../sources/vla-jepa-paper.md), with implementation details from [Seeed's deep-dive](../sources/seeed-paper-reading-vla-jepa.md) where marked.

- **Modules:** Qwen3-VL-2B (latent actions and action conditioning), a frozen [V-JEPA 2](v-jepa-2.md) target encoder, a world-model predictor, and a DiT [flow-matching](../concepts/learning/flow-matching.md) action head (four Euler steps, 7 × 7 chunks).
- **Leakage-free means the VLM never sees a future frame.** Latent actions are computed from the initial observation and instruction only. Future frames enter as stop-gradient targets.
- **The world model is a training-time teacher.** The video encoder and predictor are dropped at deployment.
- **Data:** about 220k Something-Something-v2 human videos plus 76k [DROID](droid.md) trajectories; world-model loss weighted 0.1 against the action loss (the paper does not give the weight; it is the LeRobot port's default).
- **Where human video helps and where it doesn't:**

| Evaluation | With human video | Without |
|---|---|---|
| LIBERO | 97.2% | 96.1% |
| LIBERO-Plus (perturbations) | 79.5% | 62.9% |
| SimplerEnv, Google Robot | 65.2% | 78.4% |
| SimplerEnv, WidowX | 57.3% | 57.3% |

- **Real robot:** best in distribution and under shuffled layouts, second to π0.5 on unseen tasks. The scores are in a bar chart only; Seeed reads them as 0.70, 0.47 and 0.17 (π0.5: 0.20). Ten trials per task.
- **Regrasping from human video.** After a failed grasp VLA-JEPA reopens the gripper and retries; π0 and π0.5, fine-tuned on the same 100 demonstrations, do not. The authors' reading: human video teaches *when* to act, not new dynamics.
- **It picks the wrong object more often than π0.5**, which the authors attribute to weak reasoning over the instruction.
- **The paper overstates itself.** The abstract claims consistent gains; its own SimplerEnv table shows human video costing 13 points on Google Robot, and §4.5 concedes that human video strengthens existing skills and adds no new ones.
- **Not isolated:** the JEPA objective itself is never ablated, only the human video.
- **In LeRobot `main`** as the `vla_jepa` policy, Apache 2.0, with LIBERO, DROID-pretrain and SimplerEnv checkpoints ([LeRobot docs](../sources/lerobot-main-vla-jepa-docs.md)). It reproduces about 96.5% on 400 LIBERO episodes; the docs table is internally inconsistent.
- **The port's own guidance is that the world model is optional for fine-tuning**: `enable_world_model=False` *"is sufficient for good action performance."* No number is given.
- **"Leakage-free" has a hole in the default configuration.** A `causal_world_model_context` flag, off by default, exists so that V-JEPA 2's bidirectional attention *"can't leak future frames into the predictor input."* The VLM still never sees the future; the predictor's context does.
- **Gripper post-processing is LIBERO-specific.** With a gripper measured in degrees or millimetres the two binarize options turn the command into a constant. They default to off.

## Why it matters
- **A "training signal only" world model**, the same position [Fast-WAM](fast-wam.md) takes with video and the opposite of [LaWAM](lawam.md), which keeps a latent subgoal at inference. See the [WAM page](../concepts/world-models/world-action-model.md).
- **Third design point** in the JEPA-for-robotics taxonomy (alongside the V-JEPA 2 / LeWM / JEPA-WMs lines): JEPA-as-auxiliary-objective inside a VLA, not standalone world model.
- **Mid-weight sim choice (SimplerEnv)** — sits between LeWM-style classic benches and JEPA-WMs' RoboCasa.
- Strengthens the case in [the revised synthesis](../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md) that the JEPA literature is **fragmenting across sim weight classes** rather than skipping sim wholesale.

## Related
- [Joint-Embedding Predictive Architecture](../concepts/world-models/jepa.md) — auxiliary objective.
- [VLA models](../concepts/learning/vla-models.md) — wraps JEPA into a VLA policy.
- [VL-JEPA](vl-jepa.md) — **different paper, similar name** (Meta vision-language JEPA; see warning above).
- [FLARE](../concepts/world-models/flare.md) — the **closest wiki analogue**: NVIDIA GEAR's JEPA-as-auxiliary-inside-a-VLA (future-latent alignment at λ=0.2, adopted by GR00T N1.5). Same "add a latent-prediction auxiliary loss to a VLA policy" pattern from a different lab.
- [World-model simulators](../concepts/world-models/world-model-simulators.md) — latent-prediction paradigm.

## Mentioned in
- [VLA-JEPA Paper](../sources/vla-jepa-paper.md)
- [LeRobot docs (main): VLA-JEPA](../sources/lerobot-main-vla-jepa-docs.md) — the port: defaults, the causal-context flag, the gripper trap, a 400-episode LIBERO reproduction.
- [VLA-JEPA (Seeed paper deep-dive)](../sources/seeed-paper-reading-vla-jepa.md) — architecture, data, the human-video ablation and the LeRobot flags.
- [GR00T 2 (Seeed paper deep-dive)](../sources/seeed-paper-reading-gr00t-2.md) — named as the representation-learning precursor to joint video-action modelling.
