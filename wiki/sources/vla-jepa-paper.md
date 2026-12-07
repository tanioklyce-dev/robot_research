---
title: VLA-JEPA Paper
type: source
url: https://arxiv.org/abs/2602.10098
local_path: raw/vla-jepa_2602.10098v2.pdf
sha256: 5deec841d5a7da63e5bab3593798e1741d44d354507586bec8a2f9b576f12677
author: Jingwen Sun, Wenyao Zhang, Zekun Qi, Shaojie Ren, Zezhi Liu, Hanxin Zhu, Guangzhong Sun, Xin Jin, Zhibo Chen
affiliations: USTC; Zhongguancun Academy; Shanghai Jiao Tong University; Tsinghua University; Eastern Institute of Technology, Ningbo; UCAS; Nankai University
published: 2026-02-10
revised: 2026-02-14
ingested: 2026-05-07
rechecked: 2026-12-06
venue: "arXiv (cs.RO), v2"
format: "paper, 18 pp. Code: github.com/ginwind/VLA-JEPA; weights: huggingface.co/ginwind/VLA-JEPA."
tags: [vla-jepa, jepa, vla-models, latent-actions, v-jepa-2, human-video, libero, libero-plus, simplerenv, world-model, flow-matching]
---

> [!note] Rebuilt from the full paper on 2026-12-06
> This page was first written from the arXiv abstract. The PDF is now in `raw/` and everything below is read from it.

## Summary
**VLA-JEPA — "Enhancing Vision-Language-Action Model with Latent World Model."** A [VLA](../concepts/learning/vla-models.md) whose VLM emits **latent action tokens** from the current observation alone. Those tokens condition a small world model that predicts future **frozen [V-JEPA 2](../entities/v-jepa-2.md)** features, and the prediction error trains the VLM. The paper calls this *leakage-free state prediction*: future frames are targets, never inputs, so the latent action cannot collapse into a copy of the future. A flow-matching head produces robot actions from a further set of action tokens. Human video (no actions) and robot data train the same backbone.

**The abstract's "consistent gains" is stronger than the paper's own tables.** Human-video pretraining adds 16.6 points on LIBERO-Plus, 1.1 on LIBERO, nothing on SimplerEnv WidowX, and **costs 13.2 points on SimplerEnv Google Robot**. The authors say so in §4.5: human video *"primarily enhances the robustness and stability"* of existing skills *"rather than introducing new action execution capabilities."*

## Key claims

### The argument (§1)
Four failure modes of learning latent actions from video: pixel objectives bias toward appearance; in-the-wild video is dominated by camera and background motion; feeding the future frame into the latent-action module lets it encode the future as a shortcut; and the usual fix is a fragile pipeline of three or more stages.

### Architecture (§3, App. A)
- **VLM:** Qwen3-VL-2B (SigLIP-2 vision encoder), images at 224 × 224. Two kinds of learnable tokens are added to its vocabulary: `⟨latent_i⟩`, one per future step, and `⟨action⟩`.
- **Latent actions (Eq. 2):** computed from the multi-view observation at the initial step and the instruction only. Each `⟨latent_i⟩` is repeated `K = 24/T` times.
- **World-state encoder (Eq. 1):** frozen V-JEPA 2 on 256 × 256 clips, per-view features concatenated. Exactly two views are used: one view is duplicated, and extra views are dropped.
- **Latent world model (Table 5):** an autoregressive transformer, 12 layers, 8 heads, 256 image tokens of width 2048 per step, 3 action tokens per step, **future horizon T = 8**. Attention is bidirectional within a step and causal across steps. The predictor is randomly initialised.
- **Loss (Eqs. 3–5):** teacher-forced prediction of the next state chunk. The paper frames it as an ELBO whose KL term vanishes because the frozen encoder is deterministic. **Equation 5 is written without a norm.**
- **Action head (Table 6):** DiT-B, 16 layers, width 1024, conditioned on the `⟨action⟩` token repeated 32 times; state dimension 8, action dimension 7, horizon 7, **4 denoising steps**. Conditional flow matching with uniform time sampling (Eqs. 7–8).
- **Robot-data objective (Eq. 9):** `L_FM + β·L_WM`. The paper does not give β; the [LeRobot port](lerobot-main-vla-jepa-docs.md) defaults to 0.1.
- The action queries read the latent-action tokens inside the VLM. **The decoded future prediction is not passed to the action head**, and the world model is not needed at inference.

### Training (§4.1, App. A.2)
- Pretraining: **Something-Something-v2 (220K human videos)** with the world-model loss, jointly with **[DROID](../entities/droid.md) (76K trajectories)** with the joint loss, for 50K steps. All parameters train except the V-JEPA 2 encoder.
- Then 30K steps on simulation data or 20K on real data, both from the pretrained checkpoint. Batch 256 on 8 A100s; learning rate 1e-5 for the VLM and world model, 1e-4 for the head.
- Actions: end-effector delta position and delta axis-angle, min-max normalised, binary gripper.

### Results
**[LIBERO](../entities/libero.md) (Table 1, 500 episodes per suite):**

| Method | Spatial | Object | Goal | LIBERO-10 | Avg |
|---|---|---|---|---|---|
| OpenVLA-OFT | 97.6 | 98.4 | 97.9 | 94.5 | 97.1 |
| π0.5 | 98.8 | 98.2 | 98.0 | 92.4 | 96.9 |
| UniVLA | 96.5 | 96.8 | 95.6 | 92.0 | 95.2 |
| **VLA-JEPA** | 96.2 | 99.6 | 97.2 | 95.8 | **97.2** |
| VLA-JEPA without human videos | 94.8 | 99.6 | 95.8 | 94.0 | 96.1 |

**LIBERO-Plus (Table 3)**, trained on plain LIBERO, seven perturbation types:

| Method | Camera | Robot | Language | Light | Background | Noise | Layout | Avg |
|---|---|---|---|---|---|---|---|---|
| OpenVLA-OFT | 56.4 | 31.9 | 79.5 | 88.7 | 93.3 | 75.8 | 74.2 | 69.6 |
| π0-FAST | 65.1 | 21.6 | 61.0 | 73.2 | 73.2 | 74.4 | 68.8 | 61.6 |
| **VLA-JEPA** | 63.3 | 67.1 | 85.4 | 95.6 | 93.6 | 66.3 | 85.1 | **79.5** |
| without human videos | 40.3 | 55.7 | 72.9 | 88.2 | 70.5 | 38.2 | 74.6 | 62.9 |

Human video helps on all seven. VLA-JEPA is best on five; it loses Camera to π0-FAST and Noise to π0 (79.0) and OpenVLA-OFT.

**[SimplerEnv](../entities/simplerenv.md) (Table 2, visual matching):**

| | Google Robot avg | WidowX avg |
|---|---|---|
| VLA-JEPA | 65.2 | 57.3 |
| without human videos | **78.4** | 57.3 |
| RoboVLMs | 51.7 | 37.5 |
| villa-x | 44.9 | 40.8 |
| LAPA (trained on in-simulator successes) | n/a | 57.3 |

On Google Robot the no-human-video model wins Drawer 75.5 to 59.3 and Place 86.1 to 49.1.

**Real robot (§4.4, App. B).** Franka Research 3, Robotiq 2F-85, three RealSense D435 (two third-person, one wrist). 100 demonstrations over three pick-and-place tasks, 10 trials per task. VLA-JEPA is best in distribution and under shuffled layouts, and second to π0.5 on unseen tasks. **The scores are in Fig. 4 only**; [Seeed](seeed-paper-reading-vla-jepa.md) reads them as 0.70, 0.47 and 0.17 (π0.5: 0.20).
- VLA-JEPA *"is prone to grasping objects that do not align with the command"*, attributed to weak reasoning over the instruction. π0.5 follows instructions better but leaves the arm's safety limits more often.
- **Regrasping.** After a failed grasp VLA-JEPA reopens the gripper and tries again; π0 and π0.5 do not. The authors attribute this to human video, which is full of repeated grasps, and argue it is a *when-to-act* skill that needs no new dynamics.
- Nobody places grapes on the unseen shelf.

**Ablations (§4.5).**
- More human video in pretraining raises LIBERO-Plus robustness steadily (Fig. 5, plot only).
- Future horizon (Table 4, fine-tuned directly on LIBERO): T = 4 gives 94.8, **T = 8 gives 96.1**, T = 16 gives 95.5. Best when the video horizon is near the action horizon.
- Attention maps (Fig. 6): VLA-JEPA's latent tokens attend to the arm, hand and manipulated object; LAPA's attend densely everywhere; UniVLA's attend to static background items.

### Inconsistencies inside the paper
- **Abstract against tables.** *"Consistent gains in generalization and robustness"* against a 13.2-point loss from human video on SimplerEnv Google Robot.
- **§4.3 against Table 2.** The text says villa-X has the highest WidowX average; the table gives villa-x 40.8 and VLA-JEPA and LAPA 57.3. The text says VLA-JEPA has the highest Google Robot average; its own ablation row is 13 points higher.
- **Stage count.** The abstract describes *"a simple two-stage recipe"*; §2.2 and the contributions describe *"single-stage end-to-end pretraining"*.
- A stray placeholder: *"In contrast, A achieves better performance using less training data."*
- **There is no ablation of the JEPA objective.** Every ablation varies data or horizon. Whether latent-space targets beat pixel targets here is asserted from the related work, not measured.

## Cross-check against the secondary

[Seeed's deep-dive](seeed-paper-reading-vla-jepa.md) holds up against the PDF: modules, data, schedule, all table figures, and its remark that Equation 5 names no norm. Three items on that page come from the released code, not the paper, and are confirmed absent here: the L1 loss, β = 0.1, and Beta time sampling. The paper says uniform sampling and gives no β.

## Entities mentioned
- [VLA-JEPA](../entities/vla-jepa.md) · [V-JEPA 2](../entities/v-jepa-2.md) · [Qwen](../entities/qwen.md) · [DROID](../entities/droid.md)
- [LIBERO](../entities/libero.md) · [SimplerEnv](../entities/simplerenv.md)
- Baselines: [OpenVLA-OFT](../entities/openvla-oft.md) · [π0.5](../entities/pi-zero-5.md) · [UniVLA](../entities/univla.md)

## Concepts touched
- [Joint-Embedding Predictive Architecture](../concepts/world-models/jepa.md) — JEPA as an auxiliary objective in a VLA pipeline.
- [VLA models](../concepts/learning/vla-models.md) — policy class.
- [Latent action tokens](../concepts/learning/latent-action-tokens.md) — latent actions as VLM query tokens that never see the future.
- [World-action model](../concepts/world-models/world-action-model.md) — the "world model as training signal only" position.
- [World model](../concepts/world-models/world-model.md) · [World-model simulators](../concepts/world-models/world-model-simulators.md) · [Learned latent space](../concepts/world-models/latent-space.md)
- [Flow matching](../concepts/learning/flow-matching.md)

## Open questions
- **Is the default training really leakage-free?** The [LeRobot port](lerobot-main-vla-jepa-docs.md) has an off-by-default flag to stop V-JEPA 2's bidirectional attention leaking future frames into the predictor's context.
- Does the JEPA target matter? No pixel-target or no-world-model control is run on the same backbone. [LaWAM](lawam-paper.md)'s Table 4 has a "future prediction only" row in this style at 93.4% on LIBERO-10, below latent-action distillation alone (95.2%).
- Why does human video hurt Drawer and Place on Google Robot by 16 and 37 points? The paper offers only that demonstration quality matters more than human video on that benchmark.
- Real-robot numbers exist only as a bar chart, at 10 trials per task.
- LIBERO-Plus has no entity page.

## Why this matters
VLA-JEPA is a **third design point** in the JEPA-for-robotics taxonomy:
- [V-JEPA 2](../entities/v-jepa-2.md) — internet video pretraining → small action-conditioning → real eval.
- [LeWorldModel](../entities/leworldmodel.md) / [DINO-WM](../entities/dino-wm.md) — lightweight benches, end-to-end or DINOv2-feature-based.
- [JEPA-WMs (Terver et al.)](jepa-wms-paper.md) — RoboCasa + Metaworld + real Franka.
- **VLA-JEPA — JEPA-as-auxiliary-objective inside a VLA policy, evaluated on LIBERO + SimplerEnv + real.**

The simulator-environments-of-choice are now **fragmenting across the JEPA literature**, not consolidating. This makes the simple "JEPA skips heavy sim" pattern from the [original synthesis](../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md) hard to defend.

## Cited by
- [VLA-JEPA (Seeed paper deep-dive)](seeed-paper-reading-vla-jepa.md) — a secondary that reads the paper body; answers the real-robot platform question above (Franka Research 3) and gives the results this page lacks.
- [FLARE (Future Latent Representation Alignment)](../concepts/world-models/flare.md)
