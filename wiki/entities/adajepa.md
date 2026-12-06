---
title: AdaJEPA
type: entity
subtype: model
created: 2026-08-26
updated: 2026-12-05
sources: 8
tags: [adajepa, jepa, world-model, test-time-adaptation, mpc, distribution-shift, planning, lecun]
---

**AdaJEPA** — a latent [world model](../concepts/world-models/world-model.md) that **adapts at test time inside the MPC loop**. Plan; execute the first action chunk; use the observed next-state transition as a self-supervised signal; take **one gradient step**; replan. The adaptation loss is the *same next-embedding prediction loss used in pretraining* — no demonstrations, no reward, no new objective. Wang, Bounou, [LeCun](yann-lecun.md), [Mengye Ren](mengye-ren.md) (NYU), June 2026 ([paper](../sources/adajepa-paper.md)).

> [!note] Pre-announced as "not conceptually challenging," five months earlier
> At [AI House Davos, January 2026](../sources/ai-house-davos-2026-lecun-embodied-ai.md), LeCun was asked whether learning-in-the-loop is coming for embodied systems: *"clearly yes, and I actually don't think it's a particularly challenging conceptual problem. I don't think we need to invent anything new."* His mechanism was this paper's: *"my prediction was wrong, I observe what occurred, I adjust my predictor… no task, no reinforcement, no value function, just prediction error"* — and, against his host, *"absolutely not"* RL. AdaJEPA (June 2026) is that statement instantiated, with the caveat he did not give: it repairs miscalibration, not destroyed information.

## Why it matters here

It is the wiki's first **online** answer to learned-world-model fragility. Everything else here is offline — better regularization ([SIGReg](leworldmodel.md), [SMWM](smwm.md)), better data ([R2S2R](../concepts/robotics/real-to-sim-to-real.md) randomization), better measurement ([stable-worldmodel](../sources/stable-worldmodel-paper.md), [WorldArena](worldarena.md)). AdaJEPA repairs the model *during the episode*.

And it targets the wiki's sharpest counter-result directly: [stable-worldmodel](../sources/stable-worldmodel-paper.md) measured [LeWM](leworldmodel.md) collapsing **50.8% → 6–26%** on Push-T under color/size/shape shift. AdaJEPA tests those exact shift families (shapes T→L/Z/+/I/smallT/square; visual blur/noise/darkening/red-agent/red-block/red-anchor) and reports substantial recovery — *"nearly doubles the planning success rate"* on unseen shapes.

## Findings

- **In-distribution it is safe**: >20% gain where the frozen model is suboptimal, **no harm** where it is already near-optimal.
  > [!warning] Contradiction (2026-12-05)
  > [OpTTA](../sources/optta-paper.md) runs AdaJEPA's own update across three world models and finds clear **harm** on LeWM TwoRoom under visual corruption (61.0 → 57.6 mean final success; blur −9.3) and on temporal-straightening red-block (16.0 → 10.0). In-distribution TwoRoom dips (−0.4 / −1.2) are within noise, so "safe in-distribution" survives narrowly. "No reported failure mode" (below) does not.
- **Success keeps rising over MPC steps** while the frozen model **saturates early** — adaptation lets a planner recover from initially wrong predictions instead of committing to them.
- **Visual shifts split by kind.** Gains under blur, noise, lighting; **modest under red-block / red-anchor**, and the reason is precise: the model uses color to distinguish the fixed anchor from the manipulated object, so the *identity* signal itself is destroyed — adaptation cannot repair what is no longer present. That needs augmentation or invariance regularization instead.
- **Dynamics shifts:** the frozen baseline is already strong, attributed to **in-context** adaptation over the 3-frame history. AdaJEPA still adds gains.
- **Layout shifts:** adapting **earlier predictor layers** beats the default last-layer update; adapted trajectories run closer to the shortest path.
- **Model-agnostic** across world-model variants.

## Mechanism

Replay buffer with recency-focused sampling and hard-N retention; **stop-gradient as the default anti-collapse stabilizer during online adaptation** (notable — single-sample online updates are exactly where a JEPA could collapse); updates restricted to a small subset of encoder/predictor parameters. Frameskip 5, history 3. Both GD and CEM planners.

> [!warning] It inherits the train-and-judge problem in a new form
> A world model fitted to the current episode cannot also be a neutral evaluator of that episode. AdaJEPA's own results are measured in the real environment so this is not a flaw in the paper — but an adaptive world model used as an [evaluation harness](../concepts/robotics/robot-policy-evaluation.md) would construct precisely the circularity [sim-to-real transfer](../concepts/learning/sim-to-real-transfer.md#the-learned-simulator-failure-mode-teaching-to-a-flawed-test) warns about.

## Open questions

- **Results are curves, not tables** — "over 20% gain," "nearly doubles"; few extractable point estimates, no intervals.
- ~~**No reported failure mode**~~ — answered by [OpTTA](../sources/optta-paper.md): TwoRoom and red-block (above). No collapse case reported.
- ~~**No compute or latency accounting.**~~ Two conflicting figures now exist: ~0.3 s/step (workshop talk) vs +10–23 ms/replan ([OpTTA](../sources/optta-paper.md) Table 2). See [TTA open questions](../concepts/learning/test-time-adaptation.md#open-questions).
- **Not run against the stable-worldmodel benchmark**, despite testing the same shifts on the same environment — so the fraction of that collapse recovered is unknown.
- PushT and PointMaze only; no real robot.

## Successors (autumn 2026)

Two outside groups built directly on AdaJEPA within four months, each changing one axis:

- **[JEPA-TTT](../sources/jepa-ttt-paper.md)** (Honda Research Institute USA + JHU, Sept): **persistent** adaptation across episodes, goal-free planning via a frozen reward head, dense replay. In its matched control, persistence lifts best score 0.289 → 0.729. Its AdaJEPA baseline is re-implemented without a goal image, so its near-zero AdaJEPA gains are not a test of AdaJEPA as published.
- **[OpTTA](../sources/optta-paper.md)** (Texas A&M, Oct): same protocol, **planning-aware optimistic objective** (RBMLE). +13.5 vs +6.9 points over frozen; 14 of 15 shifted settings; recovers red-anchor (+16.8 vs +1.2), the shift AdaJEPA's paper called unrepairable.

The same NYU group's [content–geometry report](../sources/content-geometry-tradeoff-paper.md) describes AdaJEPA as adapting "under SG". Its finding that stop-gradient targets give jagged latent geometry is therefore a question about the base AdaJEPA adapts, not just about pretraining.

## Related

- [Test-time adaptation](../concepts/learning/test-time-adaptation.md) — the concept.
- [LeWorldModel](leworldmodel.md) / [DINO-WM](dino-wm.md) — the frozen tradition it departs from.
- [Identifiability](../concepts/world-models/identifiability.md) — the robustness gap.
- [Runtime failure detection](../concepts/robotics/runtime-failure-detection.md) — same signal, opposite use.
- [Temporal Straightening](../sources/temporal-straightening-paper.md) — sibling from the same NYU group (Wang, Bounou, LeCun, Ren); fixes the latent *geometry* where AdaJEPA fixes the model *online*.
- [Gradient-based planning](../concepts/world-models/gradient-based-planning.md) — AdaJEPA tests both GD and CEM planners.

## Mentioned in

- [Third World Modeling Workshop — Day 2](../sources/chicago-booth-world-modeling-workshop-2026-day2.md) — presented as a lightning talk; adds the **~0.3 s per replanning step** adaptation cost the paper does not report.
- [AdaJEPA paper](../sources/adajepa-paper.md)
- [JEPA-TTT](../sources/jepa-ttt-paper.md) — persistent successor; baseline.
- [OpTTA](../sources/optta-paper.md) — optimistic successor; finds failure cases.
- [Content–Geometry Tradeoff](../sources/content-geometry-tradeoff-paper.md) — same lab; cites AdaJEPA as SG-based.
- [Embodied AI — AI House Davos 2026](../sources/ai-house-davos-2026-lecun-embodied-ai.md) — the pre-announcement: online adaptation *"clearly yes… we don't need to invent anything new"*; *"absolutely not"* RL.
