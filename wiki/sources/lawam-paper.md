---
title: "LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies (Chen et al., CoRL 2026)"
type: source
url: https://arxiv.org/abs/2606.15768
local_path: raw/lawam_2606.15768v2.pdf
sha256: 3b1008b1497441e5472a047bb52ee7fd167c60ed745eb1582e4f0566b1654471
author: Jialei Chen, Kai Wang, Kang Chen, Shuaihang Chen, Feng Gao, Wenhao Tang, Zhiyuan Li, Weilin Liu, Zhuyu Yao, Boxun Li, Yuanbo Xu, Chao Yu
published: 2026-06 (arXiv v1; v2 dated 2026-10-25)
ingested: 2026-12-06
venue: "CoRL 2026 (10th Conference on Robot Learning, Austin); arXiv cs.RO v2"
format: "paper, 28 pp (9 main + appendices A–F). Affiliations: Tsinghua, Jilin, Nankai, Peking, Harbin Institute of Technology, Zhongguancun Academy, Striding.AI, Infinigence AI. Project page: rlinf.github.io/LaWAM."
tags: [lawam, world-action-model, latent-actions, latent-world-model, dinov3, knowledge-insulation, flow-matching, libero, robotwin, inference-latency, physical-time-encoding, quanta-x1, corl-2026]
---

## Summary

**The primary source for [LaWAM](../entities/lawam.md).** LaWAM keeps a predicted future inside the control loop but predicts it as one **latent visual subgoal** in frozen DINOv3 feature space, at the endpoint of the action chunk, in a single forward pass. The world model is the **forward decoder of a latent action model**, a component earlier latent-action VLAs trained and then threw away. A 2B VLM predicts a latent action, the 230M decoder (LaWM) expands it into the subgoal, and an action expert conditions on it. Reported: 98.6% on LIBERO and 91.22% on RoboTwin with a 2.3B policy at **187 ms and 6 GB** per action chunk, and the best real-robot results among five methods on six conditions.

Its position against [Fast-WAM](fast-wam-paper.md) is explicit: making future prediction auxiliary *"weakens the role of predicted dynamics as an explicit conditioning signal"*. Its ablation supports keeping the subgoal at inference, by 1.8 points on LIBERO-10.

## Key claims

### Formulation (§3.1)
- A WAM models `p(o_{1:T}, a_{1:T} | o, l)`. LaWAM keeps only the **horizon observation** and factors `p(a, o_T | o, l) = p(o_T | o, l) · p(a | o, l, o_T)`. The second term is an inverse-dynamics model.
- Everything lives in a frozen encoder's feature space: `u = f(o)`, `u_T = f(o_T)`. The deployed model is three deterministic maps (Eq. 3): a policy prior `ẑ = p_θ(o, l)`, the world model `û_T = LaWM(u, ẑ)`, and the action expert `p_η(a | o, l, u, û_T)`.

### Stage 1: the latent world model (§3.2, App. E.2, E.6)
- Features come from the **distilled DINOv3 ViT-B/16**. The inverse-dynamics encoder and the decoder are each 24-layer transformers. The encoder follows a V-JEPA 2 style spatiotemporal design over both frames' patches.
- The decoder takes the latent action through **adaptive layer norm**, not Genie-style additive injection, which *"can make fluctuations in the latent-action norm induce global shifts of visual tokens and cause sharp loss spikes"*.
- Loss (Eq. 4): feature MSE, an auxiliary end-effector state predictor `g(s, z) → s_T` (discarded afterwards), and a KL term to N(0, I) at **β = 1e-5**.
- Horizon is fixed in **physical time**: 1.2 s for robot teleoperation video, 0.4 s for egocentric human video.
- Data: about 3,000 h of robot video and 1,500 h of egocentric human video, all open source (EgoDex, Ego4D, AgiBot World, RoboMIND, RoboCOIN, Open X-Embodiment, DROID among the citations).
- Encoder and decoder views get different random crops and colour augmentations, to stop LaWM memorising pixel layouts.
- Cost: 100k steps on 16 H100s, **400 H100 GPU-hours**.

### Stage 2: the policy (§3.3, App. E.3, E.6)
- A "Qwen-GR00T" layout: the **first 16 layers of Qwen3-VL-2B**, and four **Alternate-DiT** blocks (16 layers, width 1024) that alternate attention between VLM context and the dynamics stream `(u, û_T)`.
- Loss (Eq. 5): `λ_distill·‖ẑ − z‖² + λ_wm·‖û_T − u_T‖² + L_act`, with **both λ = 0.1**. The teacher `z` comes from the frozen Stage 1 encoder.
- **[Knowledge Insulation](../concepts/learning/knowledge-insulation.md)** passes `sg[û_T]` to the expert, so the action loss cannot reshape the world model.
- Token order with a causal mask: main view, instruction, latent-action queries, optional other views, action queries. The latent action is therefore predicted from the **main view only**.
- **No proprioceptive state input**, RGB only at 256 × 256, actions in end-effector space.
- Human video is used in Stage 1 only.
- Cost: 200k steps on 64 H100s, **3,000 H100 GPU-hours**. Post-training: 40 GPU-hours for LIBERO, 1,200 for RoboTwin (Table 7).

### Physical-time alignment (App. E.4–E.5)
- A chunk at control rate `h` has `T = round(τh)` steps, and step `i` gets a sinusoidal encoding of `t_i = i/h` added to its action query. Chunks are padded and masked.
- Controlled test: one set of 20 Hz LIBERO demonstrations downsampled to 10 and 5 Hz and trained together. Without the encoding success drops well below the 20 Hz-only reference; with it performance is *"largely"* recovered. **Fig. 10 is a bar chart with no numbers in the text.**

### Results
**LIBERO (Table 1), with model-only latency on one A100:**

| Method | Size | Latency | Average |
|---|---|---|---|
| π0.5 | 3.5B | 220 ms | 96.9 |
| GR00T N1.6 | 3.3B | 259 ms | 97.0 |
| VLA-JEPA | 3B | n/a | 97.2 |
| Fast-WAM | 6B | 486 ms | 97.6 |
| Motus | 8B | 3,231 ms | 97.7 |
| Cosmos-Policy | 2.1B | 1,413 ms | 98.5 |
| LingBot-VA | 5.5B (about 5.3B per [Seeed's reading of the LingBot-VA paper](seeed-paper-reading-lingbot-va.md)) | 4,482 ms | 98.5 |
| **LaWAM** | 2.3B | **187 ms** | **98.6** |

- LaWAM by suite: Long 97.0, Goal 98.4, Object 99.6, Spatial 99.4.
- **Latency protocol (App. F.1).** Same A100, BF16, 10 denoising steps, matched batch size and compilation settings, mean of 1,000 CUDA-synchronised runs. **Each method keeps its own input resolution and prediction horizon.**
- **Peak memory: 6.04 GB for LaWAM, 23.68 GB for Fast-WAM**, same conditions.
- **Parameter counts for WAMs exclude the video VAE and the text encoder**, *"which can contain more than 5B parameters"*.
- The "24×" is against LingBot-VA.

**RoboTwin 2.0 (Table 2, Table 5):** LaWAM 92.64 clean / 89.80 randomized. Fast-WAM 91.98 / 90.52 and LingBot-VA 91.50 / 90.92, **both re-evaluated by the LaWAM authors from open weights**. Under randomization LaWAM is third of those three. Weak tasks: Open Microwave 41 / 43 (Motus 95 / 91), Turn Switch 47 / 56, Hanging Mug 51 / 43.

**Real robots (Table 3, success %):**

| Method | Pick-place | Drawer | Fold towel | Fold towel, light | Clean table | Clean table, light |
|---|---|---|---|---|---|---|
| π0.5 | 86.7 | 80.0 | 83.3 | 46 | 28 | 10 |
| GR00T N1.6 | 83.3 | 76.7 | 46.7 | n/a | n/a | n/a |
| Fast-WAM | 56.7 | 63.3 | 70.0 | 14 | 6 | 0 |
| LingBot-VA | 76.7 | 83.3 | 0.0 | n/a | n/a | n/a |
| **LaWAM** | 93.3 | 86.7 | 90.0 | 68 | 42 | 24 |

- First three columns are 30 trials; the last three are 50. Franka Panda with one external RGB camera for the first two tasks; Quanta X1 bimanual for the others. 150 demonstrations per Franka task, 280 for towel folding, 302 for table clearing.
- **Wilson 95% intervals (Table 8):** clean table LaWAM [29.4, 55.8] vs π0.5 [17.5, 41.7], which overlap. With coloured light LaWAM [14.3, 37.4] vs π0.5 [4.3, 21.4], which also overlap. Fold towel under light, 68 [54.2, 79.2] vs 46 [33.0, 59.6], overlaps slightly.
- "Light" is an added red, green or purple lamp at evaluation. Checkpoints were trained with colour augmentation.
- **LingBot-VA's 0% on towel folding is attributed to latency**: the towel keeps moving while the 4.5 s inference runs, so the action is conditioned on a stale state.

**Ablations on LIBERO-10 (Table 4, Table 6).** All rows but the first omit Stage 2 pretraining.

| Setting | SR |
|---|---|
| Full LaWAM | 97.0 |
| Without Stage 2 pretraining (reference) | 96.4 |
| LA distillation only (no decoder, no future loss) | 95.2 |
| Without subgoal conditioning (both losses kept) | 94.6 |
| Direct future-feature prediction, no latent action | 94.4 |
| Without KI | 94.2 |
| Without LA distillation | 93.4 |
| Future prediction only (the VLA-JEPA / Mantis style) | 93.4 |
| Without KI and LA distillation | 93.2 |
| Capacity-matched adapter (decoder reinitialised, action loss only) | 91.4 |
| Base VLA | 91.0 |

- Feeding the predicted subgoal to the expert is worth **1.8 points** over training with the same losses and not feeding it.
- **A row the paper does not discuss:** distillation alone (95.2) beats distillation plus an unused future-prediction loss (94.6). The future loss helps only when its output is consumed.
- The capacity control rules out parameter count: the same path without predictive supervision is worth 0.4 points over the base VLA.

### Limitations stated (§5)
- **Moving cameras.** *"When camera motion dominates the observed transition… LaWM can fail to learn a coherent latent action space. This limits the present formulation for humanoid or mobile robots whose observations are strongly shaped by self-motion."*
- Cloth: fine deformation is rare in the data, and the LaWM feature resolution is too coarse for it.

## Cross-check against the secondary

[Seeed's deep-dive](seeed-paper-reading-lawam.md) is accurate on every figure it gives (its 28, 26 and 27 of 30 and 21 and 12 of 50 are the percentages above). What it leaves out changes the reading:
- **The real-robot baselines.** Seeed presents the drop from 21/50 to 12/50 under coloured light as a weakness. In the paper every method drops, and LaWAM drops least.
- The 6 GB versus 24 GB memory figure, the training costs, and the no-proprioception design.
- That the Fast-WAM and LingBot-VA RoboTwin numbers are LaWAM's own re-runs. Fast-WAM's paper reports 91.88 / 91.78 for itself, so its randomized score is 1.3 points lower in LaWAM's hands.
- The moving-camera limitation is relayed, but not the authors' statement that it limits mobile and humanoid robots.

## Entities mentioned

[LaWAM](../entities/lawam.md) · [Fast-WAM](../entities/fast-wam.md) · [VLA-JEPA](../entities/vla-jepa.md) · [DINOv3](../entities/dinov3.md) · [Qwen](../entities/qwen.md) · [V-JEPA 2](../entities/v-jepa-2.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [π0.5](../entities/pi-zero-5.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) · [UniVLA](../entities/univla.md) · [DROID](../entities/droid.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Latent action tokens](../concepts/learning/latent-action-tokens.md) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) · [JEPA](../concepts/world-models/jepa.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md)

## Open questions

- **Would it survive a moving base?** The limitation is stated for exactly the mobile-manipulator case. A wrist or head camera on a moving robot is the regime where the latent action is said to fail.
- The latency comparison is at each method's native resolution and horizon, so it compares deployed configurations, not architectures at matched workload.
- LIBERO at 98.6 against 98.5 is not a difference. The evidence that carries weight is the latency, the memory, and the real-robot table, and the real-robot baselines were fine-tuned by the authors.
- The paper cites [Garrido et al.](latent-action-world-models-in-the-wild-paper.md) for the observation that a latent action model's decoder already is a latent-action-conditioned world model, and [Nilaksh et al., "Reconstruction or Semantics?"](latent-space-robotic-world-models-paper.md) for semantic latents beating reconstruction latents as policy-facing dynamics spaces. LaWAM is a deployed-policy instance of that paper's claim, and it uses a DINO-family encoder, the case on which that paper and the [SNU probe study](action-relevant-latents-paper.md) disagree.
- Uncovered baselines: LingBot-VA, Motus, Cosmos-Policy, GigaWorld-Policy, Mantis, LDA-1B, Being-H0.7.
