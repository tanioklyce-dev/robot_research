---
title: Identifiability (linear identifiability of latent variables)
type: concept
created: 2026-07-26
updated: 2026-12-06
sources: 19
tags: [identifiability, linear-identifiability, latent-space, jepa, lejepa, theory, causal-representation-learning, nonlinear-ica, planning, generalization-theory]
---

# Identifiability

**Identifiability** asks whether a learned representation recovers the *actual* latent variables generating the observations — not merely a representation that performs well downstream. **Linear identifiability**, the form proved for [LeJEPA](../../sources/lejepa-paper.md), is recovery **up to simple symmetries**: the learned encoder equals the true latents composed with an orthogonal rotation, `h(z) = Qz`, `Q ∈ O(n)`. The practical signature is that the true latents become recoverable by a **linear probe**.

## Why it matters for world models

Every [JEPA](jepa.md)-style system plans in a [learned latent space](latent-space.md). Whether that planning is *principled* or merely *empirically lucky* turns on identifiability:

- **Without it**, a latent space might encode task-useful correlations that are arbitrarily warped relative to the world's actual state variables. Planning still sometimes works, but there's no reason a straight line in latent space corresponds to anything sensible in the world.
- **With it**, latent-space geometry mirrors world geometry up to rotation — so straight-line planning in latents decodes to sensible trajectories. [Klindt, LeCun & Balestriero (2026)](../../sources/when-does-lejepa-learn-a-world-model-paper.md) demonstrate exactly this: on DMC Reacher, straight-line latent planning yields **oracle-quality joint trajectories once linear identifiability exceeds R² > 0.93**, and control cost tracks identifiability monotonically.

This is the strongest formal argument the JEPA program has made for latent prediction over pixel reconstruction — it moves the case from "representation space is more efficient" to "under these conditions, representation space is *the world's*, rotated."

## The conditions (and how restrictive they are)

The guarantee is **conditional**, and the conditions do most of the work:

- Latents evolve under **stationary, additive-noise transitions** with an independence structure.
- Latents are **Gaussian** — and the converse theorem shows the Gaussian is *uniquely* the distribution for which every optimum is linear. This is why [SIGReg](sigreg.md)'s isotropic-Gaussian target is more than an anti-collapse trick.
- The learned dimension equals the true latent dimension (**m = n**). Behavior otherwise is explicitly "an important open problem" — and every real system is in that regime.
- Results are **population-level** (infinite data), covering the **encoder only**. Action-conditioned dynamics `p(z'|z,a)`, the part a control world model needs, were not covered. They now are for the linear-Gaussian case: see [the controlled case](#the-controlled-case-two-margins-and-a-data-requirement-2026-12-06) below.

> [!warning] Proved identifiability has not produced robust models
> Five days before the identifiability paper, largely the same group published [stable-worldmodel](../../sources/stable-worldmodel-paper.md), showing that [LeWorldModel](../../entities/leworldmodel.md) — which scales the LeJEPA recipe — drops from **50.8 % to 6–26 %** on Push-T under color/size/shape shifts, with quadratic decay under distractors. The two results are not reconciled by either paper. The honest reading is that they occupy different regimes: a color-shifted environment plausibly violates the theory's generative assumptions outright, so the theorem is not contradicted — but neither does it yet buy robustness in practice. **Identifiability under-assumption and generalization-in-practice are separate problems.**

> [!warning] The geometry that makes an encoder identifiable may not be the geometry that makes dynamics predictable
> [LpWM](../../sources/lpwm-paper.md) (Aug 2026, overlapping author cluster) deliberately targets a **non-Gaussian** latent distribution — a Rectified Generalized Gaussian, yielding sparse non-negative codes — and reports that it **lowers the predictor capacity required to plan**: +24–57% over dense [LeWM](../../entities/leworldmodel.md) on PushT at intermediate predictor capacity, and 84.7% vs 65.3% on a piecewise-affine navigation task.
>
> **This is not a formal contradiction**, and the reason is exactly the scope limit recorded above: the uniqueness theorem is about the **encoder**, at population level, under stationary additive-noise transitions with m = n. LpWM is about the **predictor's** job — modeling `p(z′|z,a)` — which this page already notes is *"not proved"* and "would require interventional causal representation learning."
>
> But the practical tension is real, and it sharpens what the scope limit costs. The Gaussian is uniquely optimal for **recovering the latents**. Sparse codes appear better for **modeling how the latents move**. LpWM's structural result says why they might diverge: sparse codes come out **mode-factored**, with the *support* encoding the discrete dynamics regime (94–99% decodable) and the *magnitudes* the continuous within-regime state. A representation organized around dynamical regimes is not the same object as one organized to be linearly decodable, and there is no reason a single distribution should be optimal for both. **Neither paper cites the other on this point.**

> [!note] Three criteria for a good planning latent space, from one orbit, in one year
> This page argues a latent space should be **identifiable** (Gaussian latents, recovery up to rotation). [Temporal Straightening](../../sources/temporal-straightening-paper.md) argues it should be **straight** (low curvature, so Euclidean distance proxies geodesic distance and the planning Hessian is well conditioned). [LpWM](../../entities/lpwm.md) argues it should be **sparse and mode-factored**. All three come from overlapping LeCun-affiliated groups within twelve months; none cites the others on this point; and they are not obviously compatible — an isotropic Gaussian code is not obviously straight, and a sparse mode-factored code is not obviously either. See [gradient-based planning](gradient-based-planning.md) for the comparison.

## The controlled case: two margins, and a data requirement (2026-12-06)

[Zhang, Guan et al.](../../sources/identifiability-controlled-world-models-paper.md) extend the LeJEPA result to **action-conditioned** predictors, `F(h(x_t), a_t)`. The setting is linear-Gaussian latent dynamics `z' = Az + Ba + ξ` seen through an invertible nonlinear map, with data collected by a behavior policy. Identification splits into two problems with two separate margins, and both depend on the **policy that collected the data**, not on the environment alone.

| | Representation | Transition |
|---|---|---|
| Question | Does the encoder recover the state? | Does the predictor recover what actions do? |
| Margin | `γ_rep = λ_min(R) − λ_max(R)²`, with `R = Cov(Az + Ba)` the predictable signal | `ρ_tr = λ_min(E[Cov(a | z)])`, the weakest action variation **left after conditioning on the state** |
| Fails when | one direction is far more predictable than another, so a nonlinear function of the strong one beats the weak one | the policy is (nearly) a deterministic function of the state in some action direction |
| Guarantee | `h(g(z)) = Qz`; error `O(Δ_enc / γ_rep)` | `F(y, a) = QAQᵀy + QBa` for **all** actions, in the same rotation |

**The practical content is the third theorem.** A predictor can have on-policy excess error δ and error **δ/ρ_tr** on actions the policy rarely takes. For exploration noise σ the factor is **1/σ²**. At σ = 0 the data pin down only the closed-loop map `A + BK`: the state's effect and the action's effect cannot be separated, and predictors that agree exactly on the data disagree off it. The paper's planning experiment shows goal-reaching error falling to near zero only as conditional coverage rises.

**What this means for collecting data.**
- **Low validation loss on a world model says nothing about its response to other actions.** The quantity to check is the spread of actions *at a given state*, not the marginal action range. The coverage experiment holds the marginal fixed and varies only the conditional spread.
- **Clean teleoperated demonstrations are near the worst case** for a model you intend to plan with, because an expert's action is close to a function of the state. Play data, perturbed demonstrations or injected action noise raise `ρ_tr`.
- This is a stated reason for what the planning line of JEPA work already does in practice (random-policy data for [LeWorldModel](../../entities/leworldmodel.md)-style models). A *policy* trained on demonstrations never asks the off-policy question, which is why [world-action models](world-action-model.md) can train on demonstrations and a latent planner cannot do so safely.
- `ρ_tr` is measurable on an existing dataset without training anything. Nobody in the wiki has measured it.

**Limits.** Linear-Gaussian latent dynamics, invertible observations, an exact Gaussian constraint, population level, conditional mean only. Experiments are two-dimensional. The amplification theorem is an attainable worst case for a *constructed* predictor, not a bound on what training finds, and the experiment tests its trend, not its factor. The representation condition is sufficient only: measured error passes smoothly through `γ_rep = 0`.

> [!note] The wiki's reading: the representation margin looks like slow-feature collapse, stated as a theorem
> `γ_rep > 0` requires `λ_min > λ_max²`. A direction that barely changes within the data has predictability near 1, so `λ_max² ≈ 1` and the margin goes negative unless every other direction is almost as predictable. The theory then permits the optimum to spend capacity on **nonlinear functions of the slow direction** in place of a weakly predictable true one. That is the mechanism of [slow-feature collapse](slow-feature-collapse.md): the scene is kept and the arm is dropped. The same formula says why action conditioning helps: `R` includes `B·Cov(a)·Bᵀ`, so directions the actions drive strongly become more predictable *given the action*, which raises the eigenvalues belonging to the controllable part of the state. The paper draws neither connection, and its stationary, ergodic setting does not literally contain a feature that is constant within an episode.

> [!note] "Counterfactual" means two different things on this page
> In the controlled-identifiability paper it is the **conditional mean under an action the policy rarely took**, an interventional quantity, identified whenever `ρ_tr > 0`. In the [outcome-couplings result](#a-second-identifiability-question-outcome-couplings-2026-12-05) below it is the outcome under another action **in the same realised disturbance**, which is never identified from factual data. The two results do not conflict.

**What it leaves untouched.** Whether actions can stand in for a latent variable describing multiple futures. The loss targets a conditional mean and files everything else under irreducible noise.

## The too-small-latent case: predictive closure (2026-10-22)
The identifiability results assume a latent big enough to hold all the true factors. [Predictive Closure](../../sources/predictive-closure-jepa-feature-selection-paper.md) (Levy, Lidayan, Goldberg) covers the opposite regime. When latent entropy is fixed and too small, the ideal encoder keeps the *set* of features that best predicts its own next values. That answers *what content* survives, not *how it is laid out*, so it complements identifiability rather than competing with it. The two remain unbridged.

## A second identifiability question: outcome couplings (2026-12-05)
Everything above concerns recovering the **latents**. [Balestriero, LeCun & Varaku](../../sources/counterfactual-world-models-paper.md) prove a flat negative for a different object. The **individual counterfactual**, the outcome under another action *in the same realised disturbance*, is **never identified from factual transitions**, at any data size or model capacity. Distinct counterfactual worlds give the same factual law, with an explicit per-action gauge freedom in a generative model's noise. Identification comes back only with physical structure: separate action and disturbance channels, which make the interaction O(h²). This is the same authors' program, now meeting [interventional](#the-conditions-and-how-restrictive-they-are) territory that this page had marked "not proved." See [counterfactual world model](counterfactual-world-model.md).

> [!note] Decodable is not the same as plannable
> [Ren et al.](../../sources/content-geometry-tradeoff-paper.md) find a latent that **localises best by linear readout** across ten city scenes (SIGReg-BN) but whose leading components **form no map**. Separately, the global rank correlation of latent with true distance fails to predict planning, while *local* path smoothness does. Linear decodability, the quantity identifiability results certify, is not what a distance-following planner uses.

## Related concepts
- [Learned latent space](latent-space.md) — identifiability is a property of one.
- [JEPA](jepa.md) — the architecture family the result applies to.
- [Spectral theory of SSL](../learning/spectral-theory-of-ssl.md) — the shared mathematical frame; identifiability (recoverability) and generalization are the two formal guarantees built on it.
- [World model](world-model.md).
- [LpWM](../../entities/lpwm.md) — sparse latent geometry for dynamics; the counterweight above.
- [Test-time adaptation](../learning/test-time-adaptation.md) — the empirical attack on the robustness gap this page flags.
- [Gradient-based planning](gradient-based-planning.md) — where the three competing latent-space criteria are set side by side.

## Key references
- [On the Identifiability of Controlled World Models (Zhang, Guan et al., 2026)](../../sources/identifiability-controlled-world-models-paper.md) — the action-conditioned extension: two margins, and counterfactual error amplification under weak action coverage.
- [When Does LeJEPA Learn a World Model? (Klindt, LeCun, Balestriero, 2026)](../../sources/when-does-lejepa-learn-a-world-model-paper.md) — the theorems.
- [LeJEPA (Balestriero & LeCun, 2025)](../../sources/lejepa-paper.md) — the method analyzed; SIGReg.
- [stable-worldmodel (Maes et al., 2026)](../../sources/stable-worldmodel-paper.md) — the empirical counterweight.
- [A Generalization Theory for JEPA-Based World Models (Cui et al., 2026)](../../sources/jepa-generalization-theory-paper.md) — the sibling formal result: where identifiability asks *can the model recover the true latents*, this asks *does low pretraining error provably transfer to downstream planning* (finite-sample bound). Both use spectral-graph language.

## Mentioned in
- [On the Identifiability of Controlled World Models](../../sources/identifiability-controlled-world-models-paper.md) — joint state and transition identifiability; error on untried actions scales as 1/σ² in the exploration noise.
- [Counterfactual World Models](../../sources/counterfactual-world-models-paper.md) — nonidentification of individual counterfactuals from factual data.
- [Content–Geometry Tradeoff](../../sources/content-geometry-tradeoff-paper.md) — decodability without map structure.
- [When Does LeJEPA Learn a World Model?](../../sources/when-does-lejepa-learn-a-world-model-paper.md)
- [stable-worldmodel paper](../../sources/stable-worldmodel-paper.md)
- [A Generalization Theory for JEPA-Based World Models](../../sources/jepa-generalization-theory-paper.md) — complementary generalization guarantee.
- [LpWM paper](../../sources/lpwm-paper.md) — non-Gaussian latents, better dynamics.
- [AdaJEPA paper](../../sources/adajepa-paper.md) — recovers a large part of the OOD collapse by adapting online, without touching the geometry question.
- [Critique of World Model](../../sources/critique-of-world-model-paper.md) — asserts that *"any latent representation of real-world signal intrinsically suffers from issues of identifiability and stability"* and uses it to argue for observation-grounded supervision; no proof offered for that sentence, and [LeJEPA](../../sources/lejepa-paper.md)'s linear-identifiability result is the standing counter.
- [Predictive Closure paper](../../sources/predictive-closure-jepa-feature-selection-paper.md)
