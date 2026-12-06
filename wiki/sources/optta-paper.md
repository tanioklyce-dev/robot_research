---
title: "Adapt for Planning, Not Just Prediction: Optimistic Test-Time World Model Adaptation (Mete, Kalathil, Kumar, 2026)"
type: source
url: https://arxiv.org/abs/2610.35636
local_path: raw/2610.35636v1.pdf
sha256: 2d421d862e9f1e6256bea7b6db19764cb3d91c374b10aaf297cac1d9e1b8c9f3
author: Akshay Mete, Dileep Kalathil, P. R. Kumar
published: 2026-10-26
ingested: 2026-12-05
venue: "arXiv (cs.LG), v1. Accepted at the CoRL 2026 Workshop on Pretrain to Adapt."
format: "paper, 23 pp (9 main + appendices). Affiliation: ECE, Texas A&M University. Webpage and code linked from the paper."
tags: [jepa, world-model, test-time-adaptation, optimism, rbmle, adaptive-control, objective-mismatch, leworldmodel, dino-wm, temporal-straightening, cem, gradient-based-planning, pusht, reacher, two-room, distribution-shift, texas-am]
---

# OpTTA: Optimistic Test-Time Adaptation (Mete, Kalathil, Kumar, 2026)

## Summary

Prediction-only test-time adaptation ([AdaJEPA](../entities/adajepa.md)) fits the world model to the outcomes of the agent's *own* actions. The model can therefore stay wrong about the actions that would reach the goal, and low prediction error need not mean better planning. OpTTA borrows **reward-biased maximum likelihood estimation (RBMLE)** from adaptive control (Kumar & Becker 1982; the senior author is that Kumar). The adaptation objective becomes

`L = L_pred(observed transitions) + α_k · L_plan(candidate rollouts)`

where `L_plan` is the planner's goal-distance cost on CEM's final-iteration candidates, differentiated with respect to **predictor parameters** (actions held fixed). This biases the model toward parameters under which reaching the goal looks achievable, while `L_pred` anchors it to what was observed. `α_k` is set so the planning gradient has a scheduled magnitude (ratio ρ, ramped by k/K_max) relative to the prediction gradient. `α = 0` recovers AdaJEPA exactly. Everything else (planner, buffer, adapted parameters, schedule) is held identical, so the comparison isolates the objective.

## Key claims

- **Across 15 shifted settings, 3 JEPA world models (LeWM, DINO-WM, temporal straightening):** final success over frozen **+13.5 pts vs +6.9 for AdaJEPA** (predictor only) and **+13.5 vs +7.5** (predictor + encoder). OpTTA has higher final success in **14 of 15** settings and higher mean-over-replans in 13 of 15.
- **PushT visual corruptions:** about **2.5×** AdaJEPA's gain (predictor-only) for LeWM and temporal straightening, about 2× with encoder adaptation. TS PushT blur +32.3 vs +20.8; salt-and-pepper +39.1 vs +22.4. With DINO-WM's frozen DINOv2 encoder the gap narrows (+13.4 vs +11.8).
- **PushT recolors (TS):** +17.1 vs +2.7. Per shift: red agent +34.0 vs +24.0; **red anchor +16.8 vs +1.2; red block −0.4 vs −6.0.**
- **PushObj shapes:** both large and similar (+23.6 vs +20.5). **Maze dynamics:** frozen already 85.6%, little headroom.
- **In-distribution:** both TTA methods improve PushT for every model (AdaJEPA +0.7…+14.8; OpTTA +4.7…+23.2). Reacher is at ceiling.
- **TwoRoom is a failure for both.** Under visual corruptions both *reduce* final success (LeWM: frozen 61.0 → AdaJEPA 57.6, OpTTA 57.2; blur −9.3/−8.5, contrast −7.2/−5.4). In-distribution both end slightly below frozen (93.6 → 93.2 / 91.2, within about 1–2 s.e.). The authors leave this task dependence open.
- **The gain comes from optimism itself:** reversing the sign (ρ = −0.1, pessimism) drops below AdaJEPA (32.7% and 60.7% vs 44.7% and 70.7%). Robust over ρ ∈ {0.5, 1, 2}. Using only the top-1 candidate is worst; all 200 candidates is best.
- **Mechanism (Fig. 4):** OpTTA does **not** fit the agent's own transitions better. Its own-trajectory prediction loss is not consistently lower. It is more accurate on a goal-reaching trajectory the agent *never generated* (clearly on Reacher, similar on PushT), and it expects its plan to close more of the remaining distance. *"Planning with an optimistic model either reaches the goal or produces transitions that the prediction loss then uses to correct the model."*
- **Cost (Table 2, RTX PRO 6000):** the AdaJEPA update adds **+10 to +23 ms** per replan on TS/LeWM PushT, OpTTA **+31 to +47 ms** (5–16% more per replan). Compute per *solved task* is lower for OpTTA because it solves earlier. On DINO-WM the planning term costs nearly as much as planning (2.3 s/replan; 0.35 s using only the 30 elites).
- With a gradient-based planner on TS PushT, gains are similar to CEM (App. A.5).

## Entities mentioned

- [AdaJEPA](../entities/adajepa.md) (the baseline and protocol it extends), [LeWorldModel](../entities/leworldmodel.md), [DINO-WM](../entities/dino-wm.md), [temporal straightening](temporal-straightening-paper.md), [PLDM](../entities/pldm.md) (cited).
- P. R. Kumar, Dileep Kalathil, Akshay Mete (Texas A&M).

## Concepts touched

- [Test-time adaptation](../concepts/learning/test-time-adaptation.md): task-aware vs prediction-only objectives.
- [Gradient-based planning](../concepts/world-models/gradient-based-planning.md): the planning cost differentiated with respect to *model* parameters, not actions.
- Objective mismatch (Lambert et al. 2020) and value-aware model learning, discussed on the TTA page.

## How it bears on the wiki

> [!warning] Contradicts two claims the wiki carried from AdaJEPA
> 1. **"No harm in-distribution" / "no reported failure mode."** OpTTA runs AdaJEPA's own update and finds clear harm on TwoRoom under visual corruption, and harm on red-block. The in-distribution TwoRoom dip is within noise, so the "safe in-distribution" claim survives narrowly. The "adaptation never hurts" reading does not.
> 2. **"TTA cannot repair destroyed identity signals."** The [TTA page](../concepts/learning/test-time-adaptation.md) generalised AdaJEPA's red-anchor/red-block result into a rule. Red-block still fails under both objectives, but **red-anchor goes from +1.2 to +16.8 with a task-aware objective.** At least part of what looked like missing information was an objective that never asked the model to get the goal-relevant distinction right.

> [!note] An optimism term is a deliberate bias, and the wiki should say so
> `L_plan` pulls the model toward believing the goal is reachable. RBMLE's justification is that in closed loop this bias self-corrects, because an over-optimistic model generates the transitions that refute it. That argument needs the agent to *act* on the model. The [train-and-judge warning](../concepts/learning/test-time-adaptation.md#the-circularity-it-introduces) therefore becomes sharper: an OpTTA-adapted model is not only fitted to the episode, it is biased toward predicting success in it. As an evaluator it would be worse than useless.

## Open questions

- **Five seeds × 50 episodes (LeWM/TS); three seeds and one severity for DINO-WM.** Gains are reported with s.e. and paired by seed.
- **Goal-image tasks only.** JEPA-TTT's reward-head setting and the goal-free case are untested.
- **Episodic (reset per task), like AdaJEPA.** Whether optimism helps or hurts under [JEPA-TTT](jepa-ttt-paper.md)-style persistent adaptation, where a biased model would carry its bias into later episodes, is unexamined. RBMLE's classic analysis is for persistent adaptation, so this is the natural next experiment.
- No safety analysis. Optimism in a physical system means trying actions the model was pushed to believe in. In 2D simulation this is free; on a robot it is the part that needs a bound.
