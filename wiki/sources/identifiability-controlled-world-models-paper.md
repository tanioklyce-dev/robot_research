---
title: "On the Identifiability of Controlled World Models (Zhang, Guan et al., 2026)"
type: source
url: https://arxiv.org/abs/2607.22430
local_path: raw/identifiability-controlled-world-models_2607.22430v2.pdf
sha256: 13c6419e236cb2c91492840d3c80da5952ef28e002c39c93a57bbf65c038ad51
author: Xiangteng Zhang, Yang Guan (equal contribution), Bo Zhang, Hongyang Li, Ya-Qin Zhang, Shengbo Eben Li
published: 2026-07-24
ingested: 2026-12-06
venue: "arXiv (cs.LG), v2 of 2026-07-27"
format: "paper, 12 pp (7 main + references + appendices A–D with full proofs). Affiliations: School of Vehicle and Mobility, Tsinghua; Didi Voyager Labs; University of Hong Kong; Institute for AI Industry Research and College of AI, Tsinghua."
tags: [identifiability, controlled-world-model, action-conditioned, jepa, lejepa, system-identification, persistent-excitation, behavior-policy, counterfactual-prediction, planning, theory, data-coverage]
---

## Summary

The extension of [LeJEPA's identifiability theory](when-does-lejepa-learn-a-world-model-paper.md) from passive observation pairs to **action-conditioned** world models, which is the case robotics needs. It separates two problems that are usually run together: recovering the latent **state**, and recovering **how that state responds to actions**. Each gets its own margin. A *representation margin*, set by the spectrum of the predictable signal, decides whether the encoder finds the true state up to a rotation. A *transition margin*, the weakest action variation left **after conditioning on the state**, decides whether the predictor finds the true action response. When both are positive, every global minimiser of a LeJEPA-style objective recovers state and controlled dynamics under one common rotation.

The result with practical weight is the third theorem. **Low prediction error on the training distribution does not bound error on other actions.** A predictor can have on-policy excess error δ and error δ/ρ on untried actions, where ρ is the transition margin. For a policy with exploration noise σ the factor is 1/σ², and at σ = 0 the controlled transition is not identifiable at all.

Everything is proved for **linear-Gaussian latent dynamics under an invertible nonlinear observation map**, and tested in two dimensions.

## Key claims

### Setting (§3.1)
- Latent state `z_t ~ N(0, I_d)`, observation `x_t = g(z_t)` with `g` unknown and **invertible**. Dynamics `z_{t+1} = A z_t + B a_t + ξ_t`, stationary, Gaussian noise independent of state and action.
- Data come from a **behavior policy** `π(a|z)`, which with the dynamics defines the training distribution. State and action are jointly Gaussian and may be dependent; the conditional action covariance may be singular.
- Learner: encoder `h` constrained to `h(x) ~ N(0, I_d)` (the LeJEPA-style Gaussian constraint), and a continuous deterministic predictor `F(h(x_t), a_t)` trained by squared error. **Squared error targets the conditional mean**, not the conditional distribution.
- *"A state-only predictor sees only the transition averaged over the behavior policy."*

### The two margins (§3.2, Eqs. 2–3)
- Predictable-signal covariance `R_π = Cov(A z_t + B a_t)`. Stationarity forces noise covariance `I − R_π`.
- **Representation margin** `γ_rep = λ_min(R_π) − λ_max(R_π)²`. First-order (linear) components of the encoder have predictable energy given by the eigenvalues of `R_π`; any higher-order nonlinear component has at most `λ_max²` times its variance. Positive margin means every true latent direction is more predictable than any nonlinear feature.
- **Transition margin** `ρ_tr = λ_min(E_z[Cov_π(a | z)])`: the weakest conditional action excitation.
- Both depend on the **behavior policy**, not on the environment alone.

### Theorem 1: exact identification
If `γ_rep > 0` and `ρ_tr > 0`, every global minimiser satisfies `h(g(z)) = Qz` and `F(y, a) = QAQᵀy + QBa` for **all** `(y, a)`, for one orthogonal `Q`. Positive excitation gives full state-action support, and continuity of `F` extends an almost-sure on-policy statement to the whole space. The proof is a Hermite expansion of `h∘g`.

### Theorem 2: approximate identification
With encoder excess risk `Δ_enc` and predictor error `Δ_pred`: representation error is `O(Δ_enc / γ_rep)`, and on-policy transition error is `O(Δ_pred) + O((1 + ‖A‖²) Δ_enc / γ_rep)`. As the spectral gap narrows, *"nonlinear features become nearly as predictive as the true latent directions."* Requires `Δ_enc ≤ c·γ_rep`.

### Theorem 3: counterfactual error amplification (§3.4)
- For every δ > 0 the predictor class contains a continuous predictor with on-policy excess risk **δ** and error **δ/ρ_tr** under a distribution with the same conditional mean action and identity conditional covariance.
- The construction is a rank-one perturbation along the least-excited action direction.
- *"Exact transition identifiability does not imply well-conditioned approximate identification."*
- **This is an attainable lower bound for a constructed predictor, not an upper bound over the class**, and not a statement about what gradient descent finds.
- **Corollary 1.** For `a_t = √(1−σ²)·K z_t + σ η_t`: `ρ_tr = σ²`, amplification `1/σ²`. At σ = 0 the data constrain only the closed-loop map `A + BK`, and distinct predictors agree exactly on-policy while differing by a fixed amount off it.

### Experiments (§4, App. D)
- 2-D state, observation and action. Four nonlinear observation maps (spiral, parabolic, sinusoidal, wave). 8-layer SiLU MLPs of width 512, 100,000 transitions, a sliced characteristic-function Gaussian regulariser at weight 50. Five runs each.
- **Representation sweep:** spectrum `{0.6, q}`, so `γ_rep = q − 0.36`, with actions independent of state (`ρ_tr = 1`). Both errors fall as `q` rises. **The error changes smoothly through `γ_rep = 0`**, which the authors read as the condition being sufficient only.
- **Coverage sweep:** σ from 0 to 1 with the action marginal held standard Gaussian, so only *conditional* coverage changes. At σ = 0, on-policy prediction is accurate, counterfactual error is large, and the `A` and `B` components cannot be separated. `γ_rep` stays between 0.118 and 0.140 throughout.
- Counterfactual actions are drawn once from `N(0, 2²I)` and shared across coverage levels, so the experiment tests the **trend**, not the `1/ρ` factor.
- **Planning:** a fixed bank of 210 constant-action sequences over horizon 6, picking the one whose predicted endpoint is nearest the encoded goal. Mean terminal error over 180 reachable goals falls sharply with coverage and is *"nearly eliminated in the well-excited regime."* No figures appear in the text; results are plots.

### Stated limits (§5)
Invertible observations, linear-Gaussian latent dynamics, an exact representation constraint, identification of the conditional mean only, population-level. Finite-sample, nonlinear and partially observed cases are future work.

## What it does and does not settle for this wiki

- **It fills the gap the [identifiability](../concepts/world-models/identifiability.md) page marked "not proved"**: action-conditioned dynamics, for the linear-Gaussian case.
- **It does not address whether actions substitute for a latent variable `z`.** The wiki's [open-questions synthesis](../syntheses/world-models/open-questions-and-research-direction.md) pointed here for that. The loss targets a conditional mean and treats all remaining variation as irreducible noise `ξ`. Multiple futures are outside its scope.
- **Its "counterfactual" is not [Balestriero, LeCun & Varaku's](counterfactual-world-models-paper.md).** Here it means the conditional mean under an action the policy rarely takes, an interventional quantity, and it *is* identified given excitation. There it means the outcome under another action in the same realised disturbance, which is never identified from factual data. The two results are compatible.

## Entities mentioned

[LeWorldModel](../entities/leworldmodel.md) · [V-JEPA 2](../entities/v-jepa-2.md) (V-JEPA 2-AC), both named as the action-conditioned JEPAs motivating the theory; neither is tested.

## Concepts touched

[Identifiability](../concepts/world-models/identifiability.md) · [JEPA](../concepts/world-models/jepa.md) · [SIGReg](../concepts/world-models/sigreg.md) · [World model](../concepts/world-models/world-model.md) · [Counterfactual world model](../concepts/world-models/counterfactual-world-model.md) · [Slow-feature collapse](../concepts/world-models/slow-feature-collapse.md) · [Gradient-based planning](../concepts/world-models/gradient-based-planning.md) · [Learned latent space](../concepts/world-models/latent-space.md)

## Open questions

- **What is `ρ_tr` for a real demonstration dataset?** Teleoperated demonstrations are close to deterministic given the state. Nobody has estimated the conditional action covariance of DROID, LIBERO or a community SO-101 set, and it is measurable without training anything.
- Does amplification appear in practice at anything like `1/ρ`, or does training find well-behaved predictors that the constructed one is not? The paper's own experiment cannot say.
- The condition `λ_min > λ_max²` fails whenever one direction is far more predictable than another. Is that the same phenomenon as [slow-feature collapse](../concepts/world-models/slow-feature-collapse.md)? The paper does not make the link.
- Nothing here covers a latent smaller or larger than the true state, non-invertible observations (occlusion), or nonlinear dynamics, which together are every real robot.
