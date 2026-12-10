---
title: "FlowDPG: Deterministic Policy Gradient on Flow Matching Policies for Real-World Manipulation (Skild AI / CMU / UPenn, CoRL 2026)"
type: source
url: https://arxiv.org/abs/2606.22303
fetch_url: https://arxiv.org/pdf/2606.22303v2
local_path: raw/2606.22303v2.pdf
sha256: c549f6a353a81182dbd9f07046713f532cc18430e176c56e9b533a87bd13e23c
author: "Kexin Shi, Junyao Shi, Poorvi Hebbar, Zhuolun Zhao, Tarun Amarnath, Yifan Su, Shikhar Bahl†, Deepak Pathak† († equal advising)"
affiliations: Skild AI; Carnegie Mellon University; University of Pennsylvania
venue: CoRL 2026 (10th Conference on Robot Learning, Austin TX)
published: 2026-09-30
ingested: 2026-12-10
tags: [flowdpg, flow-matching, ddpg, deterministic-policy-gradient, actor-critic, iql, offline-to-online-rl, real-world-rl, critic-gradient, sarm, dual-arm, franka, yam, skild-ai, primary-source]
---

## Summary

**FlowDPG** is a DDPG-style actor-critic update for **flow-matching policies** that never back-propagates
through the denoising ODE. At a random intermediate step it estimates the clean action in one forward pass,
`â = x_t + (1 − t)·v_θ(x_t, t, s)`, takes the twin critics' action gradient there, scales that step to the local
velocity, and **regresses the velocity field onto the nudged target** alongside the ordinary flow-matching
(behaviour-cloning) loss. Inference is unchanged: a plain multi-step ODE solve, no critic. The paper shows the
update equals the vanilla deterministic policy gradient under three explicit approximations. On real hardware,
dual-arm AirPods assembly (8 stages, Franka) goes from **64% (BC) to 88% offline and 92% after online
fine-tuning**, end-to-end; 14-stage scrambled-egg cooking (YAM arms) goes from a **64.2% to an 85.8%** rubric
score offline (paper abstract and §4; v2 of 30 Sep 2026).

## Key claims

### The problem (§1)

- Off-policy actor-critic needs `∇_a Q` propagated back through the actor; for a flow or diffusion head that means
  back-propagation through every solver step — cost linear in the steps, and numerically fragile (compounding
  Jacobians), *"particularly severe when the velocity field is not yet well-trained."*
- Prior work either discards the critic's gradient or replaces the multi-step policy with a one-step actor.

### The method (§3)

- **Value estimation (§3.1):** IQL with twin critics (TD3 style) and EMA targets; `V_ψ` by expectile regression so
  value learning never queries out-of-distribution actions; chunk-level TD with horizon H.
- **Reward:** from **SARM**, a frozen stage-aware reward predictor: progress gain `φ(o_{t+H}) − φ(o_t)` + a bonus
  per predicted stage advance + a terminal success term (Eq. 3).
- **Policy extraction (§3.2):**
  1. one-step clean-action estimate `â` (Eq. 4), computed without gradient;
  2. `g = ∇_â min_i Q_i(s, â)` (Eq. 5), critic parameters stop-gradient;
  3. **adaptive shift** `Δ = α·‖u_t‖/(‖g‖+ε)·g` (Eq. 6): the critic step normalised to the local velocity scale;
  4. target `a* = â + Δ`, `u*_t = a* − x_0` (Eq. 7);
  5. loss `λ‖v_θ − u*_t‖² + (1 − λ)‖v_θ − u_t‖²` (Eq. 8), λ warming up linearly from 0 so the early critic does
     not dominate;
  6. **consistency regulariser** `E‖â − x₁‖²` (Eq. 9), which reduces to a `(1 − t)²`-weighted velocity error and
     keeps the one-step estimate on the data, where the critic is reliable.
- Cost: one extra forward pass and one critic-gradient evaluation per update.
- **Relation to vanilla DPG (Eq. 10–11):** DPG through the ODE needs the sensitivity matrix `Φ(1, t)`; FlowDPG's
  gradient recovers it under (i) the critic evaluated at `â` instead of the ODE terminus (`Φ` → identity),
  (ii) a single Monte Carlo `t`, (iii) the normalised step in place of `‖g‖`.
- **Offline-to-online (§3.3):** offline, backbone + action head + value head trained jointly on demonstrations;
  online, rollouts appended asynchronously, mini-batches ~1:1 demonstrations : rollouts, backbone and SARM
  frozen, the BC anchor computed only on demonstrations and successful rollouts.

### Results (§4)

- **Tasks:** dual-arm AirPods assembly on two Franka arms (randomised case and pod poses; 8 stages incl.
  millimetre-tolerance pod insertion; four cameras); scrambled eggs on two YAM arms (14 stages; tool use, fluid;
  three cameras). One policy runs all stages end-to-end. Demonstrations by GELLO teleoperation.
- **Full sweep (Table 1, one round of 25 cases, offline baselines):** overall AirPods success BC 64%; RA-BC 76%,
  AWR 76%, RECAP 72% (value-conditioning); DSRL 68%, PLD 76%, RLT 80% (auxiliary modules); QAM 80% (critic
  gradient via adjoint matching); **FlowDPG 88% offline, 92% online**. Value-conditioning helps on
  mode-selection stages (open/close case) but stays near BC on the contact-rich insertions.
- **Repeated evaluation (Fig. 4):** BC, QAM and FlowDPG on both tasks, 50 rollouts per cell (10 at each of 5
  checkpoints), plus a 0–3-per-stage rubric as in π0.5. The egg task is evaluated offline only.
- **Recovery under disturbance (Table 2, 50 trials each), offline → online:** re-grasp 78 → 92%, re-open/close
  82 → 94%, re-insert 86 → 92%, tray reshuffled mid-reach 70 → 88%.
- **Ablations (Fig. 5):** without the consistency regulariser 80%; without the adaptive shift 76% (training loss
  oscillates); without both 72%; full 92%.
- **Reward ablation (Fig. 6):** without the progress term 80%; without the stage bonus 76%; **terminal-only 60%,
  below BC** — the policy learns to skip the pod-handling sequence and place the case directly.
- **Diagnostics (Table 3):** critic-gradient alignment with observed progress on BC rollouts, Spearman ρ 0.36
  (AirPods) and 0.28 (eggs). After RL the action distribution narrows slightly and moves slightly further from
  nearby demonstrations (Wasserstein +0.09 / +0.13), and its predicted Q rises above that of demonstration
  actions. The authors: *"higher scores from the critic being optimized against cannot separate genuine gains
  from exploitation of critic errors"*; task success is the independent evidence.

### Positioning (§2)

- Three families of RL fine-tuning for generative policies: **value-conditioning** (RA-BC, AWR, RECAP) — bounded
  by the demonstration support; **auxiliary modules** (DSRL in noise space, PLD residual, RLT token head) — base
  policy frozen, headroom capped; **critic gradient** (Q-score matching, QAM, Diffusion-QL, EDP) — FlowDPG's
  family, closest to EDP's one-step estimate.
- On-policy alternatives (DPPO, ReinFlow, Flow-GRPO) avoid back-propagation by treating denoising steps as
  Gaussian policies, at the cost of on-policy data. One-step actors (FQL, QC-FQL, SSCQL, OFQL, DriftQL) change
  the actor class; the paper argues that a one-step actor re-sampled at each **chunk boundary** makes transitions
  jerky and undeployable at millimetre tolerance, while fixing the noise removes multimodality.

### Limitations (§5, as stated)

The critic's gradient is most reliable near the data; the two stabilisers reduce but do not remove critic error;
online correction only goes as far as the reward model scores new states correctly; the reward assumes tasks
with stages and a dense progress signal; the BC anchor may limit how far the policy improves; two tasks on two
platforms, extension to larger VLAs left open.

> [!note] Reading the numbers
> Table 1 is a single round of 25 cases. With Clopper-Pearson 95% intervals, 23/25 (≈74–99%) and BC's 16/25
> (≈43–82%) overlap, so that table alone does not separate methods; the repeated evaluation (50 rollouts per
> cell) is the stronger evidence, and it compares only BC, QAM and FlowDPG. The paper does not report the number
> of demonstrations, the visual backbone, model size or compute.

## Entities mentioned

- [Skild AI](../entities/skild-ai.md) — first affiliation; equal advising by [Deepak Pathak](../entities/deepak-pathak.md) and Shikhar Bahl.
- [Franka Panda](../entities/franka-panda.md) — dual-arm AirPods platform.
- [YAM](../entities/yam.md) — egg-cooking platform.

## Concepts touched

- [RL for flow-matching VLAs](../concepts/learning/rl-for-flow-matching-vlas.md) — a critic-gradient counterpoint to "reweight the sampler, not the gradient".
- [Flow matching](../concepts/learning/flow-matching.md) — the actor class; the one-step clean-action identity used as the critic's query point.
- [Real-world robot RL](../concepts/learning/real-world-robot-rl.md) — offline-to-online on hardware with a learned stage-aware reward.
- [Reward post-training of diffusion and flow models](../concepts/learning/reward-post-training-diffusion.md) — the image-generation analogue (differentiable rewards there; a learned critic here).

## Open questions

- **How many demonstrations, what backbone, what compute?** None reported; the method's data efficiency cannot be
  judged from the paper.
- **How much of the gain is the reward model?** The reward ablation shows the shaping matters (terminal-only
  falls below BC). Whether FlowDPG with a weaker progress model beats value-conditioning methods is untested.
- **Does it scale to VLA-size policies?** Left to future work by the authors.
- **Exploration:** the measured distribution shift is small; the paper shows better task success, not new
  behaviour far from the demonstrations.
