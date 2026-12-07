---
title: Counterfactual world model
type: concept
created: 2026-12-05
updated: 2026-12-06
sources: 2
tags: [counterfactual, world-model, causal-inference, identifiability, additive-noise-model, residual-reuse, disturbance-observer, hindsight-planning, jepa]
---

# Counterfactual world model

A **counterfactual world model** answers *"what would have happened had I done a′ instead, in the event that actually occurred?"* That means under the **same realised hidden disturbance** (gust, current, miscalibrated servo), not on average over disturbances. An ordinary world model `μ(z, a)` trained on factual transitions estimates the **conditional average** outcome (in causal terms, the CATE). The counterfactual question asks for the **individual** effect (the ITE). The term was introduced in this sense by [Balestriero, LeCun & Varaku (2026)](../../sources/counterfactual-world-models-paper.md).

> [!note] Name collision
> Bear et al. use "counterfactual world modeling" for *masked prediction in visual perception*, which is unrelated. The 2026 paper flags this in a footnote.

## The two results that define it

**1. You cannot learn it from factual data.** An unpaired factual dataset never records two actions under one realised disturbance, so the *coupling* between outcomes under different actions is unconstrained. Distinct counterfactual worlds induce identical factual distributions. For generative models this is an explicit gauge freedom: latent noise can be relabelled per action with no change to any factual prediction. **Better predictors and better likelihoods do not help** ([paper](../../sources/counterfactual-world-models-paper.md), Thm 2.2).

This is the formal version of [Airoldi's](../../entities/edoardo-airoldi.md) workshop argument, recorded on the [taxonomy page](world-model-functional-taxonomy.md#a-fourth-cut-what-people-mean-by-the-phrase): *"Realism does not imply validity… many mechanistic models are compatible with… match[ing] the observables."* He reserved "world model" for systems that can produce counterfactuals. The theorem says factual training alone never gets you there.

**2. Physics supplies the missing structure, cheaply.** If the action and the disturbance enter through **separate force-like channels**, their interaction is second-order in the step duration h. To first order, then:

`ẑ(a′) = z_observed + μ(z, a′) − μ(z, a)`

*"The residual carries the event, the world model carries the action."* This is **residual reuse**. It is exact under additive responses, and it is the only rule exact in every additive world. The error equals the variance of the action effect across disturbances. That variance is O(h²) for smooth separate channels, with a matching minimax lower bound.

## Key references

- [Counterfactual World Models](../../sources/counterfactual-world-models-paper.md) (Balestriero, LeCun, Varaku, 2026-11): theory plus pixel-level validation on frozen encoders.
- [counterfactual-WM repo](../../sources/counterfactual-wm-github.md): code; ~150 GPU-h to reproduce.
- Lineage the paper credits: **disturbance observers, offset-free MPC, iterative learning control** (control); **additive-noise SCMs** (Pearl; causal inference).

## When it works, when it fails

The diagnostic is the **interaction ratio ρ**: residual reuse beats any outcome-blind predictor iff ρ < 1.

| Works (ρ ≪ 1) | Fails (ρ ≥ 1) |
|---|---|
| Actuator **offsets** (ρ ≤ 0.033) | **Gain faults**, where the disturbance scales the command (ρ ≈ 2) |
| External loads entering via a force Jacobian (ρ ≤ 0.001) | **Contacts** (Push-T block velocities: reuse R² 5.6 / −15.5 / −44.4%) |
| Servoed setpoints **after settling** (ρ falls with duration) | **Folded coordinates** (BlueROV2 cos(pitch) ρ = 1.67 vs sin(pitch) ρ = 0) |
| Physical readout coordinates | Raw feature vectors when they are not additive (boat MAE-B ρ = 1.92) |

> [!warning] The diagnostic cannot be computed before deployment
> ρ needs **paired** outcomes. Factual logs can *flag* a large interaction (outcomes spreading more under larger commands) but cannot *certify* a small one. Certifying needs a simulator, knowledge of where the disturbance enters, or paired trials under a persistent disturbance.

## Current state

One paper, one lab cluster, seven rendered simulators, all with calibrated disturbances. From pixels with frozen DINOv2/MAE features, counterfactual R² goes from **38–46% → 86–96%** using the same predictor. That beats an oracle that knows the simulator but not the outcome (~50%). **Hindsight planning** (which action would have reached the goal *this time*) reaches 35–69% vs 14–23% for that oracle. The benefit carries forward only when the disturbance **persists**. Under fresh i.i.d. disturbances it vanishes, and with no disturbance it costs 4–15 points.

## Three uses of one residual

The quantity `z_observed − μ(z, a)` now has three distinct consumers in this wiki:

| Use | What the residual becomes | Pages |
|---|---|---|
| **Alarm** | evidence the rollout is going wrong | [runtime failure detection](../robotics/runtime-failure-detection.md) |
| **Gradient** | evidence the model is wrong; folded into the weights | [test-time adaptation](../learning/test-time-adaptation.md) |
| **Event state** | evidence about *this* disturbance; spent on this event's counterfactuals, weights untouched | this page |

*Wiki inference:* the dividing line between the last two is **persistence**. A disturbance that persists across episodes is a model error, and [persistent TTA](../../sources/jepa-ttt-paper.md) absorbs it. A disturbance redrawn every transition is not, and adapting to it would chase noise. Only residual reuse can use it. The counterfactual paper measures exactly this split (§4.4), but neither literature cites the other.

## Why it matters for a household robot

Failure attribution ("bad decision or bad luck?"), retry selection after a miss, and credit assignment from a single attempt are all individual-counterfactual questions. The method is nearly free on any existing JEPA world model. **But the household case is dominated by contact, where the paper shows the rule fails**, so the useful extension is the one the paper names and does not build: transport rules that switch with contact mode.

## Related concepts

- [Identifiability](identifiability.md): a different identifiability question. That page asks whether *latents* are recovered. This one asks whether *outcome couplings* are, and the answer here is a flat no without structure.
- [World model](world-model.md), [world-model functional taxonomy](world-model-functional-taxonomy.md), [JEPA](jepa.md).
- [World-model evaluation](world-model-evaluation.md): counterfactual R² against paired simulator branches is a new evaluation axis.
- [Test-time adaptation](../learning/test-time-adaptation.md), [runtime failure detection](../robotics/runtime-failure-detection.md).

## Mentioned in
- [On the Identifiability of Controlled World Models](../../sources/identifiability-controlled-world-models-paper.md) — uses "counterfactual" for the conditional mean under a rarely taken action, which is interventional and identifiable given action coverage. A different object from the individual counterfactual on this page.

- [Counterfactual World Models paper](../../sources/counterfactual-world-models-paper.md)
- [counterfactual-WM repo](../../sources/counterfactual-wm-github.md)
