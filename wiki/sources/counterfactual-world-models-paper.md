---
title: "Counterfactual World Models: JEPAs That Reason About \"What If\" (Balestriero, LeCun, Varaku, 2026)"
type: source
url: https://arxiv.org/abs/2611.24778
local_path: raw/2611.24778v1.pdf
sha256: a102cc06aa6bbbd1fa4ab0ba08027661e82e212162a92bdb49cc21fd02fda23c
author: Randall Balestriero, Yann LeCun, Kerda Varaku
published: 2026-11-18
ingested: 2026-12-05
venue: arXiv (cs.LG), v1
format: "paper, 78 pp (30 main + appendices). Affiliations: Brown University (Balestriero), NYU (LeCun), independent researcher (Varaku). Code: github.com/galilai-group/counterfactual-WM (MIT)."
tags: [jepa, world-model, counterfactual, causal-inference, identifiability, additive-noise-model, disturbance-observer, residual-reuse, hindsight-planning, dinov2, dinov3, mae, siglip, frozen-encoder, minimax, theory, lecun, balestriero]
---

# Counterfactual World Models (Balestriero, LeCun, Varaku, 2026)

## Summary

A world model trained on factual transitions predicts the **average** outcome of an action over hidden disturbances. Once an outcome has been observed, a different question arises: *what would have happened under another action, in the same disturbance?* This is an **individual counterfactual**, and the paper proves no factual world model can answer it on its own, whatever its data or capacity: distinct counterfactual worlds induce identical factual distributions. For physical systems, structure fills the gap. *Natura non facit saltus*: when the action and the disturbance enter as separate force-like channels, their interaction is second-order in the transition duration. To first order, then, the counterfactual is the observed outcome plus the world model's predicted difference between the two actions:

`ẑ_{t+1}(a′) = z_{t+1} + μ(z_t, a′) − μ(z_t, a_t)`

This rule, **residual reuse**, needs two predictor calls and one addition, with no counterfactual data, extra parameters or retraining. The paper proves an O(h²) error bound and a matching minimax lower bound from unpaired factual data, and names the failure cases: contacts, folded coordinates, and disturbances that scale the command. It validates all of this from pixels with JEPA predictors on **frozen** DINOv2/MAE features (plus DINOv3, SigLIP 2, CLIP, EVA-02) across seven rendered simulators.

## Key claims

### Theory (§2–3)
- **Nonidentification (Thm 2.2, H.2):** an unpaired factual dataset never records two actions under the same realised disturbance, so even a perfect factual model does not fix how alternative outcomes are coupled. There is an explicit **gauge ambiguity**: a generative model's latent noise can be relabelled separately per action without changing any factual prediction. *"Neither a more accurate predictor nor a more expressive generative model resolves this ambiguity, and no factual test can reveal it."*
- **Residual reuse is exact in additive worlds and the only rule that is (Prop 3.2).** If `F(z,a,ε) = m(z,a) + q(z,ε)`, it is exact for every transition, even when `q` is nonlinear or non-injective. The disturbance itself is not identified, but the counterfactual is.
- **Error = variance of the individual action effect across disturbances** (eq. 10): the gap between ITE and CATE. It is governed by the mixed derivative of the dynamics (Thm 3.3).
- **Short transitions:** with separate smooth channels the interaction is O(h²), leaving an O(h²) fraction of disturbance variance unexplained (Thm 3.4). **Minimax lower bound with sharp constant** (Thm 3.6): no estimator using unpaired factual data plus one outcome does uniformly better.
- **Factual squared-loss training is sufficient** under shared-input conditions; no propensity weighting or encoder retraining is needed (Thm 3.7, Cor 3.8, Prop 3.9).
- Lineage, credited by the paper: **disturbance observers, offset-free MPC and iterative learning control** in control, and **additive-noise structural causal models** (Pearl) in causal inference. The contribution is showing *why* the construction holds for learned world models and from pixels.

### Experiments (§4)
- **Interaction ratio ρ** (counterfactual risk with exact means ÷ best risk without the outcome; reuse beats ignoring the outcome iff ρ < 1). Actuator offsets give ρ ≤ 0.033. HandReach fingertips and BlueROV2 body velocities give ρ ≤ 0.12. **Folded pitch (cos) and contact-mediated Push-T block velocities give ρ > 1:** reuse *increases* error even with exact predictions. Interpolating from offset to gain fault matches the predicted ρ = 0 / 0.5 / 2 (measured 0.50/0.48 and 2.01/1.97).
- Pendulum: uncertain damping shows the predicted h² scaling, and an additive force decays as h⁸. Servo settling gives a *second* route to near-additivity at **longer** durations (HandReach ρ 0.19 → 0.0008 from 0.04 s to 0.32 s).
- **From pixels** (1 frame, 8k factual episodes, frozen encoders): correction after a physical readout reaches **85.6–95.7%** counterfactual R² on HandReach, Ball-in-Cup, FetchReach and PassWater. The same trained predictor scores **38.1–45.6%**, and an **oracle with the true simulator but no outcome** scores **49.1–51.1%**. Shuffling outcomes across disturbances drops it to −14.6…6.3%, so the gain comes from the event-specific residual.
- **No labels needed for most of it:** correction in raw feature space reaches 73.4–94.1%. BlueROV2 is the exception: the readout is needed, because full feature vectors are not additive (on the boat, MAE-B features give ρ = 1.92). With 16× data BlueROV2 reaches 90.1–93.5% after readout.
- **Factual predictor quality is the practical bottleneck.** With exact simulator means, reuse explains 98.3–100% of the primary coordinates. 8× more factual data lifts HandReach from 69.8 to 85.6%. Push-T is a cautionary case: lower factual feature loss gave a *worse* action contrast.
- **Hindsight planning (§4.4):** with CEM choosing the action that would have reached a goal in the observed event, success is **35–69%**, against **9–25%** for the trained predictor and **14–23%** for the oracle planner without the outcome. Two retries give 51–97%. Under a *persistent* fault over three transitions, success rises from 4–25% to 11–51%. Under *fresh* disturbances the change is −4 to +6 points. **With no disturbance at all, the correction costs 4–15 points of replanning success.**

### Stated limits
- The interaction ratio **needs paired outcomes to measure**: it is an evaluation diagnostic and cannot be computed from factual logs before deployment. Factual data can *flag* a large interaction (gain faults spread outcomes more under larger commands) but cannot *certify* a small one.
- Contacts and gain faults *"call for transport rules that switch with the contact mode or rescale the [residual]."*

## Entities mentioned

- [Randall Balestriero](../entities/randall-balestriero.md), [Yann LeCun](../entities/yann-lecun.md), Kerda Varaku.
- Frozen encoders: [DINOv2](../entities/dinov2.md), [DINOv3](../entities/dinov3.md), [MAE](../entities/mae.md); also SigLIP 2, CLIP, EVA-02.
- Code: [counterfactual-WM repo](counterfactual-wm-github.md), built on galilai-group's stable-pretraining.

## Concepts touched

- [Counterfactual world model](../concepts/world-models/counterfactual-world-model.md): the concept page this source creates.
- [Identifiability](../concepts/world-models/identifiability.md): a second, distinct identifiability question, about *outcome couplings* rather than latents.
- [World model](../concepts/world-models/world-model.md) / [JEPA](../concepts/world-models/jepa.md).
- [Runtime failure detection](../concepts/robotics/runtime-failure-detection.md) and [test-time adaptation](../concepts/learning/test-time-adaptation.md): the third use of the prediction residual.

## Open questions

- **Rendered simulators only**, with disturbances calibrated so that they carry about half the counterfactual variance. Real actuators mix offset, gain and contact.
- **Push-T, the wiki's default manipulation benchmark, is a "diagnostic" here because it fails (contact).** For a household arm, most interesting events involve contact. The paper names the needed extension (mode-switching transport) but does not build it.
- The name collides with Bear et al.'s *counterfactual world modeling* (masked prediction for perception). The paper flags the collision in a footnote; the wiki should too.
- How this composes with [test-time adaptation](../concepts/learning/test-time-adaptation.md) is open. TTA folds a *persistent* residual into the weights; residual reuse spends a *fresh* one on one event. The paper's persistent-vs-fresh split (§4.4) is the same dividing line, but neither literature cites the other.
