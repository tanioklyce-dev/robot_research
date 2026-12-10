---
title: Flow matching
type: concept
created: 2026-05-25
updated: 2026-12-10
sources: 35
tags: [flow-matching, generative-model, ode, continuous-actions, vla, action-head, pi-zero, smolvla, molmoact2, dit, lipman, esser, xvla]
---

**Flow matching** — a continuous-time generative-modeling technique that learns a **vector field** `v_θ(x_τ, τ)` whose flow transports samples from a noise distribution to a data distribution. Trained by regressing on a closed-form target vector field along straight-line (or other) interpolants between noise and data, without the score-matching detour DDPM-class diffusion models take. **The dominant continuous-action-head technique in 2025+ VLAs** — used by [π0](../../entities/pi-zero.md), [π0.7](../../entities/pi07.md), [π*0.6](../../entities/pistar06.md), [SmolVLA](../../entities/smolvla.md), [GR00T N1](../../sources/groot-n1-paper.md) (DiT action head, Beta(1.5,1) timestep prior following π0, only **K=4 Euler steps** at inference), and [EgoScale](../../sources/egoscale-paper.md). Sibling-not-subclass of [DDPM](../../entities/ddpm.md): both are continuous-action approaches that avoid action-tokenization quantization, but flow matching trains a deterministic vector field rather than a noise-prediction network.

## Mechanics (per π0 / SmolVLA conventions)

Given target distribution over actions `A_t` and noise `ε ~ N(0, I)`:

- Sample `τ ~ Beta(α, β)` (both π0 and SmolVLA use a Beta distribution for the flow-matching time variable, rather than uniform).
- Interpolate: `A^τ_t = τ · A_t + (1 − τ) · ε` (linear interpolant; "rectified flow" / straight-line).
- Target vector field: `u(A^τ_t | A_t) = ε − A_t` (closed form for the straight-line case).
- Train `v_θ` (the **action expert**) to regress on `u` via conditional flow-matching loss:
  ```
  L_τ(θ) = E[ || v_θ(A^τ_t, o_t) − u(A^τ_t | A_t) ||² ]
  ```
  where `o_t` are the VLM features extracted from the observation.

At inference, integrate the learned vector field from noise to data over `τ ∈ [0, 1]` — typically with **10 ODE steps** for the wiki's reference implementations.

## Action-head taxonomy in VLAs

| Family | Reference | Continuous? | How actions are produced |
|---|---|---|---|
| **Autoregressive tokens** | OpenVLA | No (discretized to bins) | LLM-style next-token prediction |
| **DDPM** | [Diffusion Policy](../../entities/diffusion-policy.md) | Yes | Iterative noise prediction + denoising |
| **Flow matching** | [π0](../../entities/pi-zero.md), [π0.7](../../entities/pi07.md), [π*0.6](../../entities/pistar06.md), [SmolVLA](../../entities/smolvla.md), [X-VLA](../../entities/x-vla.md), [EgoScale](../../sources/egoscale-paper.md) | Yes | Learned vector field + ODE integration |

The flow-matching family is winning the 2025 action-head contest — every major late-2025 VLA primary source ingested in this wiki uses flow matching. **All three families are instances of a [Fenchel-Young loss](../../entities/mathieu-blondel.md)** with different convex-conjugate regularizers — [Blondel & Roulet 2025](../../sources/blondel-roulet-differentiable-programming.md) (chs. 13 + 18) gives the unifying math.

## Architectural variation across flow-matching VLAs

The flow-matching head is a small transformer ("action expert") that attends to VLM-backbone features. Three distinct attention patterns have been published:

| Model | Action-expert attention |
|---|---|
| [π0](../../entities/pi-zero.md) | **Full bidirectional self-attention** — all action tokens attend to each other |
| [π0.7](../../entities/pi07.md) / [π*0.6](../../entities/pistar06.md) | Full bidirectional SA + **[Knowledge Insulation (KI)](knowledge-insulation.md) training** — VLM trained via next-token prediction with [FAST](../../entities/fast-action-tokenization.md) tokens; action expert gets **stop-gradient** to VLM |
| [SmolVLA](../../entities/smolvla.md) | **Interleaved cross-attention + causal self-attention** — each block is either CA (action tokens cross-attend to VLM keys/values) or SA (causal masked, action tokens attend only to past tokens) |
| [X-VLA](../../entities/x-vla.md) | **No separate action expert at all** — action tokens are ordinary tokens in one 24-layer bidirectional self-attention stack shared with the multimodal tokens and the [soft prompts](soft-prompt-cross-embodiment.md). Proprioception, noisy action chunk, and flow time `t` are concatenated and projected by a single linear layer, fusing *early*. Uses `t ~ U(0,1)` and the OT/rectified-flow path — **not** the Beta prior π0 and SmolVLA adopt. |
| [MolmoAct2](../../entities/molmoact2.md) | **DiT-style expert (36 layers, matching VLM depth) with [per-layer KV conditioning](per-layer-kv-conditioning.md)** — each expert block does SA → CA to the *corresponding VLM layer's* keys/values → MLP, with DiT shift/scale/gate from the flow-time embedding. KI-style stop-gradient in post-training, dropped in fine-tuning. |

SmolVLA's interleaved CA+SA pattern empirically wins on real-world SO-100 multi-task at smaller scale; whether it scales to π0.7's regime is open. MolmoAct2's per-layer-KV design ablates **+1.9 over final-hidden-state conditioning** on LIBERO — evidence that *where* in the backbone the expert reads from matters, not just the attention pattern.

## Why VLA designers picked flow matching over DDPM

- **Fewer inference steps** (10 vs DDPM's 100+ unless DDIM-distilled).
- **Straight-line interpolant** is simpler than DDPM's variance schedule + iteratively-derived posterior.
- **Deterministic vector-field target** is easier to regress on than DDPM's noise-prediction target with the variance-weighting schedule.
- Empirically competitive or better on action-prediction benchmarks ([Lipman et al. 2022](https://arxiv.org/abs/2210.02747); [Esser et al. SD3 2024](https://arxiv.org/abs/2403.03206)).
- Lets the same `v_θ` be **conditioned on VLM features** straightforwardly — the action expert is just a transformer that consumes both `A^τ_t` and the VLM-feature `o_t`.

## Post-training a learned velocity field against a reward

Everything above trains `v_θ` by **regression onto a closed-form target** from demonstration data. A separate question — untouched by any robot source in this wiki — is how to improve an already-trained velocity field against an **outcome reward**, which is what RL post-training of a VLA action head would mean.

The image-generation literature has been working on exactly this object, because [rectified flow](../../sources/diffusionopsd-paper.md) image models use the identical parameterization (their `z_σ = (1−σ)y + σε`, `v = ε − y` is this page's interpolant with the time convention flipped). Its central difficulty is stated cleanly by [DiffusionOPSD](../../entities/diffusionopsd.md): *"endpoint rewards do not specify how an intermediate denoising prediction should change."*

One identity ports directly and is worth having. At a fixed query, the velocity prediction and the **clean-output prediction** are algebraically interchangeable:

```
A₀ = A_τ − τ · v_θ(A_τ, τ)
```

So given a partially-noised action chunk and the action expert's velocity output, you can recover **the clean action chunk the policy currently intends** — which is the quantity a reward would have to be evaluated on, and the quantity a target would be built around. Note the map is not an isometry: `‖δv‖ = ‖δA₀‖ / τ`, so equal action-space displacements mean much larger velocity displacements at low noise.

See [reward post-training of diffusion and flow models](reward-post-training-diffusion.md) for the paradigm space, and the caveat that **no wiki source has RL-post-trained a flow-matching action head against a task reward** — the blocker being that robot rewards are typically non-differentiable where image preference models are not.

> [!note] The caveat above now has a counterexample (2026-09-07)
> [Larchenko's LeHome solution](../../sources/larchenko-lehome-part1-rl-for-vlas.md) RL-post-trains a π0.5 flow-matching head against a task reward (full-fold success) in simulation, on one H200 — and does it **without a gradient estimator at all**. Because the head is a sampler, he changes *what it samples from*: AWR reweights the training distribution by `exp(A)`, RECAP conditions on an advantage indicator, and the flow loss is otherwise untouched. The identity above is not needed. See [RL for flow-matching VLAs](rl-for-flow-matching-vlas.md). The non-differentiable-reward blocker stands; it is routed around, not solved.

> [!note] And a second route, through the gradient (2026-12-10)
> [FlowDPG](../../sources/flowdpg-paper.md) uses the clean-action identity above as the **query point for a learned critic**: `∇_a Q` is taken at the one-step estimate, normalised, added to it, and distilled back into `v_θ` by L2 regression — a DDPG-style update with no back-propagation through the ODE. Real-robot dual-arm assembly 64% → 92% end-to-end. It also argues for keeping the multi-step head: one-step actors re-sampled at each chunk boundary make transitions jerky. See [RL for flow-matching VLAs](rl-for-flow-matching-vlas.md).

## Related lineage (not yet ingested as primary sources)

- **Lipman et al. 2022** — "Flow Matching for Generative Modeling" (arXiv 2210.02747). The foundational flow-matching paper. Referenced as `[102]` in π0.7.
- **Liu et al. 2022** — "Rectified Flow" (arXiv 2209.03003). The straight-line interpolant special case.
- **Esser et al. 2024** — SD3 ("Scaling Rectified Flow Transformers for High-Resolution Image Synthesis"). The image-gen scaling result that made flow matching's empirical case.

## What flow matching is NOT

- **Not a strict subset of diffusion** — DDPM and flow matching are siblings, both descending from continuous-time stochastic / ODE generative modeling. DDPM learns a noise predictor whose inferred score gradient defines a reverse-SDE; flow matching learns a vector field directly. Both can be derived from the same underlying continuity equation under different parameterization choices.
- **Not a separate concept from "diffusion-style" generative modeling** in casual usage — papers often conflate; the wiki uses [DDPM](../../entities/ddpm.md) for the discrete-time-noise-prediction variant and **flow matching** for the continuous-time-vector-field variant.
- **Not specific to VLAs** — also used in image gen (SD3, BAGEL), molecular dynamics, and elsewhere.

## Related

- [DDPM](../../entities/ddpm.md) — sibling continuous-action generative model.
- [Diffusion Policy](../../entities/diffusion-policy.md) — DDPM applied to actions; the policy-class contrast for flow matching.
- [π0](../../entities/pi-zero.md), [π0.7](../../entities/pi07.md), [π*0.6](../../entities/pistar06.md) — π-series flow-matching VLAs.
- [SmolVLA](../../entities/smolvla.md) — Hugging Face flow-matching VLA with interleaved CA+SA action expert.
- [MolmoAct2](../../entities/molmoact2.md) — DiT-style flow-matching expert with [per-layer KV conditioning](per-layer-kv-conditioning.md).
- [EgoScale](../../sources/egoscale-paper.md) — flow-matching DiT action expert.
- [VLA models](vla-models.md) — broader concept.
- [The Elements of Differentiable Programming](../../sources/blondel-roulet-differentiable-programming.md) — ch. 12.6 (continuous adjoint for ODEs), ch. 13 (smoothing), ch. 18 (Fenchel-Young losses) all bear on flow matching.
- [Mathieu Blondel](../../entities/mathieu-blondel.md) — Fenchel-Young framework unifying action-head families.

## Mentioned in

- [Editing π0.5's weights (SII, SJTU and HKU)](../../sources/robotics-weight-editing-pi05.md) — prefix conditioning in Training-Time RTC. Prefix positions are masked out of the flow-matching loss, so their predicted velocity is untrained, and the sampler's final Euler step returns them perturbed (0.095 rad of drift). Restore after the loop, or zero the update.


> [!note] Curated list — 32 source pages link here; the ones below are those that shaped this page.

- [On-Policy Self-Distillation in Diffusion Models](../../sources/diffusionopsd-paper.md) — rectified-flow reward post-training in image generation; the clean-output identity and the step-distillation warning.

- [GR00T N1 paper](../../sources/groot-n1-paper.md) — flow-matching DiT System 1; K=4 Euler steps.
- [π0 paper](../../sources/pi-zero-paper.md)
- [π0.7 paper](../../sources/pi07-paper.md)
- [π*0.6 paper](../../sources/pistar06-paper.md)
- [SmolVLA paper](../../sources/smolvla-paper.md)
- [EgoScale paper](../../sources/egoscale-paper.md)
- [MolmoAct2 paper](../../sources/molmoact2-paper.md) — DiT expert, per-layer KV conditioning, K=4/8 flow samples.
- [Robot Learning: A Tutorial (LeRobot)](../../sources/lerobot-robot-learning-tutorial.md) — covers flow matching in the generative-models chapter.
- [The Elements of Differentiable Programming](../../sources/blondel-roulet-differentiable-programming.md) — rigorous mathematical reference.
- [PAN technical report](../../sources/pan-world-model-paper.md) — the generative supervision of the whole GLP system is a rectified-flow / flow-matching loss on the Wan2.1-VAE latent of the next chunk (1000 steps, shifted schedule).
- [Larchenko — LeHome deep dive, Part 1](../../sources/larchenko-lehome-part1-rl-for-vlas.md) — a flow-matching VLA improved by RL in practice: no likelihoods, no gradient estimator; AWR + RECAP reweight the target distribution and BC does the rest. The *"cannot evaluate probability density"* limitation stated by a practitioner who hit it [24:49].
- [Learning to Fold — tech report](../../sources/larchenko-learning-to-fold-tech-report.md) — the inference contract of a flow-matching VLA as run in a competition: 10 Euler steps, correlated initial noise from the empirical action covariance, **noise temperature 0.7–0.9**, soft inpainting at chunk boundaries active only in the high-noise part of the flow, **CFG on an advantage token at scale 7–9**, best-of-N from a shared prefix — all seven knobs bandit-tuned per task variant.
- [Robot Self-Improvement via Human-Video Dynamics Models](../../sources/robot-self-improvement-human-video-dynamics-paper.md) — velocity-field *composition* (current context + w·(reference − current), w ~ U(0.1, 1)) as a way to generate candidate corrections that stay anchored to the current scene; x-prediction parameterisation.
- [FACTR 2](../../sources/factr-2-paper.md) — a flow-matching DiT policy (chunk 30, DINOv3-Base vision, Beta(1, 1.5) time sampling, 10 Euler steps) as the main policy class, with ACT as the replication; gains from phase up-sampling hold for both.
- [FlowDPG paper](../../sources/flowdpg-paper.md) — DDPG-style RL on a flow-matching policy via the one-step clean-action estimate; no ODE back-propagation; inference unchanged.

## Open questions

- **Lipman / Liu / Esser primary sources** — none ingested directly. If the wiki ever needs a primary source on flow matching itself, those are the obvious targets.
- **Flow matching vs DDPM trade-off in BC** — no head-to-head ablation in the wiki yet. The π0 and SmolVLA papers default to flow matching but don't run a clean DDPM vs flow-matching ablation on the same VLA backbone.
- **Stochastic flow matching for multi-modal action distributions** — π0/SmolVLA flow-matching heads emit deterministic vector fields, so the multi-modality coverage comes from sampling different `ε`s. Whether this is sufficient for genuinely multi-modal action distributions is an open empirical question; the [JEPA-WMs paper §6](../../sources/jepa-wms-paper.md) flags the same limitation for deterministic JEPA predictors.
