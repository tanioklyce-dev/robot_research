---
title: Test-time adaptation
type: concept
created: 2026-08-26
updated: 2026-12-05
sources: 17
tags: [test-time-adaptation, test-time-training, distribution-shift, world-model, mpc, planning, robustness, self-supervised]
---

**Test-time adaptation (TTA)** — updating a pretrained model *during deployment*, using a self-supervised signal available from the deployment stream itself, with no labels and no expert demonstrations. Distinct from fine-tuning (offline, labeled, before deployment) and from in-context adaptation (no weight change).

The wiki's entry point is [AdaJEPA](../../entities/adajepa.md), which applies it to a **latent world model inside the MPC loop** — and that closed-loop framing is what makes TTA interesting for robotics rather than a generic robustness trick. Two autumn-2026 successors split the design space: [JEPA-TTT](../../sources/jepa-ttt-paper.md) makes adaptation **persistent** across episodes, and [OpTTA](../../sources/optta-paper.md) makes the objective **task-aware** ([below](#three-design-axes-the-2026-papers-separate-2026-12-05)).


## The extreme-low-data end: 1–10 gradient steps

[GEN-1.5](../../sources/generalist-gen-1-5-blog.md) ([Generalist AI](../../entities/generalist-ai.md), 2026) invokes test-time training explicitly for a regime below the one this page usually covers: *"Test-time training commonly uses tens of gradient steps; GEN-1.5 learns a new physical task in **1–10 steps on 5 minutes of data**."* One step on one minute of data reportedly gives **66.5%** on a held-out task; ten steps on five minutes gives **83% ± 9%**.

The number worth keeping is the one about *where the change lands*: **ten steps move the weights on held-out tasks by less than 0.15%**, which they read as *"fine-tuning slightly reconfigures knowledge already present rather than building new representations."* Adaptation as **retrieval rather than learning** — *"closer to reminding the model of something it nearly knows."*

> [!note] And a trade-off this page has no other instance of
> Generalist report that **improvisation strengthens as the number of adaptation steps decreases** — *"lightly adapted models stay closer to their pretrained priors and can draw on a broader repertoire of behaviors when the situation departs from the demonstrations."* If that holds, adaptation is not free even at 10 steps: it buys task competence by narrowing the behavioral repertoire, and the right amount of test-time training is **as little as the task tolerates**, not as much as fits.
>
> Vendor blog, no ablation, no counts. Recorded as a hypothesis with a mechanism.

## Why control is the natural home for it

In classification, TTA has to invent a proxy objective — entropy minimization, an auxiliary task — because no ground truth arrives at test time. **In closed-loop control, the ground truth arrives for free and immediately.** The agent predicts what will happen, acts, and observes what actually happened. That transition is exactly the training signal the world model was pretrained on:

> "Each execution leads to the next observation, which serves as a self-supervised prediction target for adaptation." ([AdaJEPA](../../sources/adajepa-paper.md))

So a world model in a control loop is in the unusual position of generating labeled training data about its own errors, continuously, at no cost. **One gradient step per replanning step** is reported as sufficient.

## What it fixes, and what it cannot

From [AdaJEPA](../../sources/adajepa-paper.md)'s shift taxonomy — the most useful part of the result, because the failures are as informative as the successes:

| Shift type | Adaptation helps? | Why |
|---|---|---|
| **Unseen object shape** | **Strongly** — "nearly doubles" planning success | Dynamics of the new shape are observable from the transitions being generated |
| **In-distribution** | Yes where the frozen model is suboptimal (>20%); **no harm** where it is already near-optimal | Adaptation specializes a broadly-trained model to the current instance |
| **Blur / noise / lighting** | Clearly | The task-relevant signal survives the corruption; the model just needs recalibrating to it |
| **Recoloring the block or the anchor** | **Only modestly** | The model used color to tell the fixed anchor from the manipulated object — **the identity signal itself is destroyed**, and no amount of transition data restores information that is no longer in the observation |
| **Dynamics change** | Some, on top of an already-strong frozen baseline | Attributed to *in-context* adaptation over the history window — the model was partly handling this without weight updates |

> [!note] The generalizable rule
> **Test-time adaptation repairs a model whose predictions are miscalibrated; it cannot repair observations that no longer carry the needed information.** Recoloring the anchor is not a harder version of blur — it is a different failure, and the fix is offline (augmentation, invariance regularization), not online. Any claim that TTA "handles distribution shift" should be read against which of these two it is facing.

> [!warning] Contradiction (2026-12-05): the rule is partly an artifact of the objective
> [OpTTA](../../sources/optta-paper.md) reruns AdaJEPA's update on the same recoloring shifts (temporal-straightening PushT, predictor-only) with a planning-aware term added. **Red anchor: AdaJEPA +1.2 → OpTTA +16.8.** **Red block: −6.0 → −0.4**, so it still fails. Part of what AdaJEPA read as destroyed information was recoverable once the adaptation objective asked about the goal-relevant distinction. The narrower rule that survives: *prediction-only* TTA cannot repair it, and red-block resists both objectives. Whether the residual failure is information loss or something else is not settled.

## Three design axes the 2026 papers separate (2026-12-05)

AdaJEPA, [JEPA-TTT](../../sources/jepa-ttt-paper.md) and [OpTTA](../../sources/optta-paper.md) all use the same plan → act → observe → adapt loop on LeWM-class models. They vary different things, so they compose rather than compete:

| Axis | AdaJEPA (June) | JEPA-TTT (Sept, Honda/JHU) | OpTTA (Oct, Texas A&M) |
|---|---|---|---|
| **Memory** | episodic: reset model + buffer each task | **persistent**: weights, optimizer and buffer carry across 500 episodes | episodic (AdaJEPA protocol) |
| **Objective** | prediction loss | prediction loss | prediction **+ α·planning cost** (RBMLE optimism) |
| **Task signal** | goal image | **frozen reward head**, no goal image | goal image |
| **What's adapted** | last predictor + encoder layers | predictor only | predictor, or predictor + encoder |
| **Shift type** | shape / visual / dynamics / layout | one fixed **dynamics** shift | visual, recolor, shape, mass/damping |

- **Persistence is worth more than anything else measured.** In JEPA-TTT's matched control, retaining state across episodes lifts best score **0.289 → 0.729** with the same number of updates. Re-implemented in JEPA-TTT's goal-free setting, episode-local adaptation barely moves the frozen model (mean 0.267 → 0.297).
- **Optimism roughly doubles the episodic gain.** Final success over frozen is +13.5 vs +6.9 points. Reversing the sign (pessimism) drops below plain prediction. The model does not fit its own transitions better. It becomes more accurate on goal-reaching trajectories it never generated.
- **Untested combination:** optimistic *and* persistent. RBMLE's classical analysis is for exactly that persistent setting, which is also where an optimistic bias could accumulate across episodes.

## Relation to the wiki's other uses of prediction error

[Runtime failure detection](../robotics/runtime-failure-detection.md) consumes the same quantity — the mismatch between predicted and observed — but **as an alarm**: [Sentinel](../../sources/sentinel-paper.md) and [FAIL-Detect](../../sources/fail-detect-paper.md) train on successful data only and flag deviation so a rollout can be stopped. TTA consumes it **as a gradient**. The same signal is either evidence that the policy is failing or evidence that the model needs correcting, and nothing in the signal distinguishes those two readings.

That matters, because the wiki already records the failure mode this creates in the detection direction: embedding-similarity OOD detectors score **TNR = 0.00** — they flag every unfamiliar rollout including the ones where the policy generalizes and succeeds. A TTA system makes the opposite error available: it will happily adapt toward a transition that was anomalous because the *policy* did something wrong, not because the *model* was wrong.

## The circularity it introduces

> [!warning] An adapted world model cannot evaluate the episode it adapted to
> The wiki's [train-and-judge](sim-to-real-transfer.md#the-learned-simulator-failure-mode-teaching-to-a-flawed-test) warning — using one learned model to both train and score a system means "the score would reflect an error in the model, not readiness" — acquires a sharper form under TTA. A world model fitted online to the current trajectory has been fitted to the very rollout under test. AdaJEPA measures planning success in the real environment, so its own results are clean; but an adaptive world model used as a [policy-evaluation harness](../robotics/robot-policy-evaluation.md) would be uninterpretable.

## Open questions

- ~~**Cost.** No source here reports the latency or compute of a gradient step inside a replanning step.~~ **Answered 2026-09-02** — presenting AdaJEPA at the [Chicago Booth workshop](../../sources/chicago-booth-world-modeling-workshop-2026-day2.md), Ying Wang gives **~0.3 s added per replanning step**, *"very small compared to the planning time."* Latent world models' appeal is partly [48× faster planning](../../entities/leworldmodel.md), and 0.3 s does not obviously spend that — but the figure comes from a talk, covers only the 2D simulation settings, and has no real-robot counterpart.
  > [!warning] Contradiction (2026-12-05): an order of magnitude apart
  > [OpTTA](../../sources/optta-paper.md) Table 2 times the AdaJEPA update at **+10 ms (TS PushT) to +23 ms (LeWM PushT)** per replan on one RTX PRO 6000, and the optimistic update at +31–47 ms. On DINO-WM the planning term costs ~2.3 s/replan, nearly as much as planning itself. The talk's 0.3 s and the paper's ~20 ms may differ in GPU, model, number of update steps U, or in whether encoding is counted. Neither source says, so the wiki cannot reconcile them. Both say adaptation is cheap relative to planning for LeWM-scale models.
- ~~**Stability.** [AdaJEPA](../../entities/adajepa.md) uses stop-gradient as an anti-collapse stabilizer during online updates and reports no case where adaptation hurts.~~ **Partly answered 2026-12-05: there are cases where it hurts.** [OpTTA](../../sources/optta-paper.md) finds both prediction-only and optimistic TTA **reduce** success on LeWM TwoRoom under every visual corruption but translation and gamma (blur −9.3 / −8.5; contrast −7.2 / −5.4). In-distribution TwoRoom dips are within noise. AdaJEPA also loses 6 points on red-block. The authors leave the task dependence open. *Wiki inference:* in [JEPA-TTT](../../sources/jepa-ttt-paper.md)'s *persistent* setting Two-Room adapts well (best 0.799 on both shifts vs frozen 0.557/0.211), so episodic budgets may be the problem on a task where one episode carries little dynamics information. That reading is untested. No collapse case has been reported.
- **Forgetting is unmeasured.** JEPA-TTT's persistence result and the [catastrophic-forgetting](continual-learning.md) risk are the same property, and its limitations section says it does not test a return to training dynamics.
- **No real-robot instance in this wiki.** All TTA world-model results are 2D/3D simulation.

## Related concepts

- [continual learning](continual-learning.md) — where TTA sits among the three things called continual learning.
- [JEPA](../world-models/jepa.md) — the architecture; its self-supervised loss is what makes online adaptation free.
- [Identifiability](../world-models/identifiability.md) — the gap between proved recovery and practical robustness that TTA attacks empirically.
- [Sim-to-real transfer](sim-to-real-transfer.md) — the offline family of answers to the same problem.
- [Runtime failure detection](../robotics/runtime-failure-detection.md) — the same signal used as an alarm.
- [Robot policy evaluation](../robotics/robot-policy-evaluation.md) — what adaptation breaks if the model is also the judge.

## Mentioned in

- [GEN-1.5](../../sources/generalist-gen-1-5-blog.md) — test-time training at 1–10 steps; the <0.15% weight-change number; adaptation-vs-improvisation trade-off.

- [AdaJEPA paper](../../sources/adajepa-paper.md)
- [JEPA-TTT](../../sources/jepa-ttt-paper.md) — persistent, goal-free adaptation under dynamics shift; dense replay; persistence as the main lever.
- [OpTTA](../../sources/optta-paper.md) — RBMLE optimism added to the adaptation objective; finds AdaJEPA failure cases (TwoRoom, red-block) and recovers red-anchor.
- [Counterfactual World Models](../../sources/counterfactual-world-models-paper.md) — the fresh-disturbance counterpart: spends the residual on the current event instead of folding it into weights. See [counterfactual world model](../world-models/counterfactual-world-model.md#three-uses-of-one-residual).
- [stable-worldmodel paper](../../sources/stable-worldmodel-paper.md) — the collapse TTA is responding to.
- [Third World Modeling Workshop — Day 2](../../sources/chicago-booth-world-modeling-workshop-2026-day2.md) — AdaJEPA presented; the ~0.3 s/step latency figure.
- [Embodied AI — AI House Davos 2026 (LeCun)](../../sources/ai-house-davos-2026-lecun-embodied-ai.md) — the cerebellum argument: adaptation in milliseconds from prediction error alone, *"not reinforcement learning, absolutely not."*
- [Entropy-SGD (2017)](../../sources/chaudhari2017-entropy-sgd.md) — a Gibbs distribution with a *moving prior* centred on the current iterate; noted on the source page as structurally akin to online adaptation, not developed.
- [RoboTTT](../../sources/robottt-paper.md) — a boundary case for this page's definition: "test-time training" there means **gradient descent on fast weights that *are* the recurrent state**, meta-initialised and discarded after the rollout, with the model parameters untouched. From outside it is in-context learning; the gradients are the context-compression mechanism, not adaptation of the model. Filed on the [in-context page](in-context-robot-learning.md).
