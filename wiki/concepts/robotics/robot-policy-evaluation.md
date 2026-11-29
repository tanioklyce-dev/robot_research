---
title: Robot policy evaluation
type: concept
created: 2026-07-27
updated: 2026-11-29
sources: 84
tags: [evaluation, benchmark, statistics, clopper-pearson, sparc, robolab, methodology, vla, reproducibility, real-to-sim, r2s2r]
---

**Robot policy evaluation** — how you establish that one policy is better than another, and how much of the published record actually supports the rankings it reports. The wiki has flagged this as a gap for months (rliable, robomimic, RoboArena all named and unfiled). [NVIDIA SRL's RoboLab work](../../sources/nvidia-robolab-evaluation-blog.md) is the first ingested source that treats it as the subject rather than the plumbing.

## The four failure modes

From the [RoboLab methodology blog](../../sources/nvidia-robolab-evaluation-blog.md):

1. **Visual domain overlap** — train and eval data drawn from the same visual sources, so models memorize rather than generalize. The standard fix (real2sim via Gaussian Splatting) costs **>1 hour per scene**, pricing out large-scale testing.
2. **Saturation** — fixed task suites plateau above **90%** success, at which point the benchmark no longer discriminates. "Almost every model paper reports results on this benchmark."
3. **The diagnostic gap** — binary success/failure says nothing about *why*. Color confusion, instruction phrasing, and camera placement all produce the same `0`.
4. **Statistical untrustworthiness** — see below. This is the one that generalizes furthest.

## The sample-size problem

Using **Clopper-Pearson** exact binomial confidence intervals, achieving a **±2 percentage-point** band on a success rate requires roughly **1,030 rollouts**. Typical published evaluations run about **70** — roughly **15× short**.

> [!warning] This indicts most success rates in this wiki
> The wiki's VLA tables report real-robot success rates at small N and treat differences between them as meaningful: MolmoAct2's real YAM **50.1%** as "+15 over OpenVLA-OFT," GR00T N1.5's G1 **98.8%**, π0-vs-SmolVLA at **78.3 vs 61.7**. At ~70 rollouts a ±2 pp claim is unsupportable, and differences of a few points are inside the noise.
>
> What survives: **large** gaps (a 30-point spread is robust to this critique), and **LIBERO-style simulation** results where trial counts are high and cheap. What does not: fine-grained rankings among close competitors on real hardware, which is exactly the comparison the [VLA deployability landscape](../../syntheses/platforms/vla-deployability-landscape.md) and the wiki's LIBERO table invite readers to make.
>
> This is a limitation of the *published field*, not of the wiki's reading of it — but the wiki has been repeating point estimates without their uncertainty, and should stop treating small gaps as real.
>
> **Applied 2026-07-27:** the [success-rate audit](../../syntheses/platforms/vla-success-rate-audit.md) works through every headline comparison in the wiki. Result — the **entire top of the LIBERO table (96.5–98.1) is one statistical tie**, while every conclusion the wiki actually reasons from rests on a gap large enough to survive.

## The second failure mode: memorization

Sample size is not the only way a benchmark can fail to measure what it claims. [LIBERO-PRO](../../sources/libero-pro-paper.md) reports that models scoring **>90% on standard [LIBERO](../../entities/libero.md) collapse to 0.0%** when objects, initial states, instructions, or environments are perturbed — because the **evaluation tasks *are* the training tasks**, differing only by imperceptible initial-state variation. Models keep grasping when the target object is swapped and emit unchanged actions under corrupted instructions: the language and object channels are largely inert.

This sharpens RoboLab's **saturation** critique from *"the benchmark stopped discriminating above 90%"* to *"**above 90% it may be measuring recall.**"* Two independent groups reached the conclusion that the field's most-reported robot-learning benchmark is broken, by different routes and in the same year.

**The two failure modes need different fixes.** Small-N is fixed by more rollouts (or by [pairwise preference](#the-real-world-pole-pairwise-preference), below). Memorization is fixed by **held-out** tasks, objects, phrasings, and scenes — more rollouts on a memorized benchmark just measures the memorization more precisely.

## The real-world pole: pairwise preference

[RoboArena](../../entities/roboarena.md) ([paper](../../sources/roboarena-paper.md), CoRL 2025) takes the opposite route from RoboLab: rather than pinning absolute rates with more rollouts, it **stops estimating absolute rates**. Evaluators at seven institutions freely choose tasks and environments but run **double-blind pairwise A/B comparisons** on a shared [DROID](../../entities/droid.md) platform; an extended **Bradley-Terry** model (per-policy ability θ, per-task difficulty τ, policy×task offset ψ, fit by EM) turns preferences into a ranking.

| | Conventional centralized success-rate eval | RoboArena pairwise |
|---|---|---|
| Pearson r with oracle ranking | **≈ 0.60** | **≈ 0.95** |
| Comparisons to converge | — | **~100** |

**Why it works with so few episodes:** a pairwise preference is a richer unit of evidence than a binary success flag, because both policies face the *identical* scene, so scene difficulty cancels — the standard argument for paired experimental designs. **The cost is magnitude**: you get an ordering, never "72% success," and deployment decisions often need the number. RoboLab and RoboArena are complements, not rivals — *collect far more rollouts* vs *measure something else*.

## Metrics beyond binary success

| Metric | What it captures |
|---|---|
| **Graded task score** | Partial credit for subtasks completed within a multi-step instruction — turns a 0 into a diagnostic |
| **SPARC (Spectral Arc-Length)** | Trajectory smoothness from the Fourier spectrum of the velocity profile; imported from human-movement analysis |
| **End-effector velocity** | Execution speed as a human-aligned *preference* signal, not a correctness measure |
| **Failure-event logs** | Frame-level automated detection of wrong-object grasps, drops, gripper collisions |
| **Safe success** | Fraction of rollouts completing the task **while never violating a safety constraint** ([PACS](../../sources/pacs-paper.md)) |
| **Cumulative cost (CC)** | Summed safety violations per episode, across all constraint types, reported alongside SR ([Safety-CHORES](../../entities/safety-chores.md)) — and the *distribution* matters more than the mean: alignment there cut the severity **upper bound to 1/35** while the mean moved 12.4 → 1.9 |

> [!warning] Safe success is the one in that table that can be zero while task success is 0.79
> [PACS](../../sources/pacs-paper.md) ran diffusion policies and a [SmolVLA](../../entities/smolvla.md) on three human-robot-interaction tasks with **no safety filter**: average task success **0.79**, average **safe** success **0.00**, with constraints violated in **56% of all timesteps** and in *every* rollout. Adding a path-consistent filter moved safe success to **0.80** at unchanged task success.
>
> The implication for the rest of this page is uncomfortable and worth stating plainly: **every success rate in this wiki was measured without a safety constraint being checked**, so none of them distinguishes a policy that does the task from one that does the task while repeatedly entering states that would injure a person standing there. Where humans are in the workspace, task success on its own is not a deployment-relevant number.

> [!note] The protocol that follows from this: **evaluate on trials the policy cannot win**
> A success rate characterizes only the fraction of rollouts that succeeded. [SafeVLA](../../sources/safevla-paper.md) makes the omission measurable by constructing environments where the task is *impossible* — novel goals, unfamiliar instructions, success ≈ 0 for everything — so task performance cannot confound the safety measurement. Cumulative cost there: task-only RL fine-tuning **71.68**, its own IL starting point 14.63, the safety-constrained version **2.20**.
>
> Two things fall out. **RL fine-tuning for task performance made the failure behavior ~6× more dangerous than the model it started from** — a cost invisible to every number that pipeline reports. And in ordinary evaluation the unconstrained policy's cost is significantly *negatively correlated* with success (p < 0.01), so its unsafe behavior hides inside its failures; for the constrained policy that correlation is rejected, and it fails safely.
>
> **A policy reported at 60% success is characterized on 60% of its behavior.** The other 40% is where the damage is, and no benchmark on this page looks at it. Cheap to fix: report the failure-trial cost distribution, or at minimum evaluate on a deliberately-impossible set.

**Competency tagging** is the structural counterpart: RoboLab splits tasks into **visual** (color, size, semantics), **procedural** (stacking, reorientation, tool affordances), and **relational** (spatial logic, counting, conjunctions) so that a failure localizes to a capability rather than a task.

## Robustness axes that turn out to matter

- **Language complexity** — each task issued as **vague / default / specific**. Finding: *vague instructions consistently lead to failures.* Instruction phrasing is a policy capability, not a prompt-engineering detail, and single-phrasing benchmarks hide it entirely.
- **Scene complexity** — distractors and clutter.
- **Task horizon** — the blunt result: **no policy managed more than four complex subtasks.** Set against the wiki's ~97% LIBERO scores, this is the sharpest available statement that benchmark saturation is hiding a real ceiling.

## Sensitivity analysis without ablation

**Neural Posterior Estimation (NPE)** infers a posterior `p(θ|x)` over environment variables conditioned on observed outcomes, surfacing which conditions correlate with success or failure **without running exhaustive one-variable-at-a-time ablations**. It converts intuitions ("camera placement matters") into quantified associations. This is a simulation-based-inference technique arriving in robot evaluation; the wiki has no other source using it.

## Two protocols worth knowing by number

The wiki now has confirmed protocols for its two most-cited manipulation benchmarks, which makes their numbers directly comparable in a way most reporting elides:

| Benchmark | Rollouts per model per condition | Base rate | Separating gap |
|---|---:|---:|---|
| [LIBERO](../../entities/libero.md) (4-suite avg) | 2,000 (50/task × 10 tasks × 4) | ~97% | >1.0 pp — and **ten models sit inside 1.2 pp** |
| [RoboTwin 2.0](../../entities/robotwin.md) | **5,000** (100/task × 50 tasks) | ~40% | ~2 pp |

RoboTwin's protocol is confirmed from its [primary source](../../sources/robotwin2-paper.md): 50 clean expert demonstrations per task for training, **100 rollouts per task across all 50 tasks**, Aloha-AgileX, single-task finetuning from released weights. **RoboTwin is the better instrument** — more rollouts *and* a base rate near 50% where the binomial variance is worst but the field's headroom is largest. LIBERO's tie is now wide enough that it discriminates nothing at the top.

> [!warning] Dataset papers routinely report n = 10, and it is not a ranking
> [RoboMIND](../../entities/robomind.md) ([paper](../../sources/robomind-paper.md)) evaluates every model on every task at **ten trials** — *"each model was tested ten times."* At n=10 per cell, a 95% CI spans roughly ±30 points; its reported ACT 55.3% (AgileX) vs 30.7% (Franka) cannot support "AgileX is easier," and its ACT-vs-DP-vs-BAKU ordering cannot support anything.
>
> This is not a criticism of the paper — a dataset paper needs to show the data trains policies at all, and n=10 across 45 tasks does that. It **is** a criticism of citing those tables as comparisons, which is the error to avoid. Read dataset-paper baselines as smoke tests; read benchmark-paper tables as measurements, after checking their n.

## The sixth paradigm: a task-reconstructed simulator as the screening layer

[R2S2R](real-to-sim-to-real.md) ([World Labs / SceniX](../../sources/world-labs-r2s2r.md)) proposes reconstructing each real task as an aligned interactive world and using it to **screen checkpoints before hardware evaluation** — "screen out a significant portion of checkpoints before real-world testing, and reserve costly hardware evaluation for the most promising policies."

Its stated standard is the one this page has been converging on from every other direction:

> "A useful simulation need not match real-world success rates exactly. It must support the same decisions as reality: identify where policies succeed and fail, **rank** which policies are better, and predict whether improvements during training will carry over to hardware."

> [!note] Five paradigms, one conclusion
> [RoboArena](../../sources/roboarena-paper.md) (pairwise preference, r ≈ 0.95 vs ≈ 0.60), the [Veo world simulator](../../sources/veo-robotics-policy-evaluation-paper.md) (r = 0.88, absolute rates low), [WorldArena](../../sources/worldarena-paper.md) (r = 0.986 for [Ctrl-World](../../entities/ctrl-world.md), absolute rates *inflated*), and now R2S2R all land on the same trade: **ranking transfers, magnitude does not.** Three of the four report the correlation; R2S2R does not. *(Added 2026-11-12:* [Runway's GWM-Robotics](../../sources/runway-gwm-robotics-policy-evaluation.md) is a sixth instance. It reports r = 0.95 over eight policies and explicitly *"rather than absolute success-rate prediction"*. It matches PolaRiS's real-to-sim ranking from start images alone, without Gaussian-splat reconstruction. Humans still grade every simulated rollout.) The convergence is the finding — asking a surrogate evaluator for a deployment success rate is asking it for the one thing none of them delivers.

**The bar, restated by a practitioner as a wall-clock question.** In the [companion interview](../../sources/a16z-worldlabs-scenix-conversation.md), Yunzhu Li defines evaluation not as a rate but as a discrimination time: *"the key criterion people use in industry is **how long in wall-clock time does it take for you to distinguish between a checkpoint that is 90% from a checkpoint that is 92%.**"* That 2-point discrimination is precisely the **±2 pp band** this page prices at ≈1,030 rollouts. The statistics and the industry requirement were derived independently and landed on the same number — which is the strongest evidence available that the Clopper-Pearson bar is not an academic nicety but the actual thing that gates robot iteration speed.

**The protocol number, and where it sits against this page's bar.** Each checkpoint is evaluated on **2,000 simulated trials** (1,000 ID + 1,000 OOD) versus **100 real trials** (50 ID + 50 OOD), on an ALOHA bimanual cube-handover task.

- The **simulated** side clears the [~1,030-rollout Clopper-Pearson bar](#the-sample-size-problem) comfortably — which is the entire point of moving evaluation into simulation.
- The **real** side does not: at n=50 per cell the 95% band is roughly ±10 pp, so every sim-vs-real comparison in that post is bounded by the precision of its real half.

That asymmetry is structural, not a flaw in this particular study. **Making simulated evaluation cheap does not make the ground truth it is validated against any cheaper** — so surrogate evaluators will keep being validated at small real-world N, and will therefore keep being defensible as rankers and indefensible as measurers. It also explains why R2S2R's ordinal framing is not merely principled: at n=50 per cell it is forced.

R2S2R also attacks **failure mode #1** on this page at its root. Visual domain overlap's standard fix is real2sim via Gaussian splatting at **>1 hour per scene**, which [RoboLab](../../sources/nvidia-robolab-evaluation-blog.md) says prices out large-scale testing; industrializing that pipeline is exactly what R2S2R claims to do. Whether it does is unverifiable from a blog post with no numbers.

## The runtime pole: detecting failure inside a rollout

Everything above measures a policy **across** rollouts, after the fact. [Runtime failure detection](runtime-failure-detection.md) measures it **during** one, and the wiki's two ingested instances ([Sentinel](../../sources/sentinel-paper.md), [FAIL-Detect](../../sources/fail-detect-paper.md)) both train on **successful data only**, because failure modes are not enumerable — one policy on one pick-and-place task produced six qualitatively different failures.

Two of their findings bear directly on this page:

- **State atypicality is not policy failure.** Embedding-similarity OOD detectors score **TNR = 0.00** on out-of-distribution test cases — they flag every unfamiliar rollout, including the ones where the policy *generalizes and succeeds*. Any evaluation that treats "OOD" as a proxy for "will fail" inherits that error.
- **Conformal calibration bounds false alarms, not misses.** Both methods guarantee `FPR ≤ δ` from successful rollouts alone; guaranteeing detection would need failure data. The statistical guarantee available at runtime protects throughput, not people.

## A standing real-world fleet that scores AI against humans (added 2026-09-11)

The [Earth Rover Challenge](../../sources/earth-rover-challenge-frodobots-2k.md) ([FrodoBots](../../entities/frodobots.md); IROS 2024, ICRA 2025, IROS 2026) is the wiki's one example of a **calibrated multi-city robot fleet used as a shared evaluation instrument**: same rovers and missions at 14 sites, off-board compute through an SDK, 20 h/week of pre-event real-world testing for every team, and a score reported as **a fraction of the best human teleoperator's run** — 37% in 2024, 57% in 2025. Three things it gets right that lab evals do not: the environment is uncontrolled and the same for everyone; the human baseline is *measured in the same conditions* rather than assumed; and the per-edition ceiling number is size-invariant. Two limits: it is sidewalk navigation with four discrete actions at ~500 ms latency, so the ceiling says nothing about manipulation; and missions and human fields change per edition, so cross-edition trends are direction only. It is also the only running instance of the evaluation-fleet idea in the [BitRobot whitepaper](../../sources/bitrobot-network-whitepaper.md). The research-side counterpart is [MBRA](../../sources/mbra-paper.md)'s **six-country, 24-route** deployment of one navigation policy ("the first global evaluation for visual navigation"), which also reports a **coverage rate** — fraction of goal distance reached before failure — as partial credit alongside binary success. The lineage behind it supplies three more partial-credit metrics: **mean progress toward goal** ([GNM](../../sources/gnm-paper.md)), **maximum displacement without intervention** and **SPL** ([ViNT](../../sources/vint-paper.md)), and **collisions per run** alongside success ([NoMaD](../../sources/nomad-paper.md)) — each answering "how far can this policy be trusted" rather than "did it hit one goal."

## A vendor builds the controlled environment (added 2026-09-13)

[OpenArm 2.0](../../sources/openarm-docs.md) ships an **evaluation cell** as hardware: a ~100 kg MISUMI enclosure fixing background, lighting, camera placement and the arm's mount, with a mechanical zero-position calibration jig *"eliminating assembly tolerances from the dataset,"* a 300 mm Z-axis, and an area-sensor power cut-off — sold at $6,200 by its certified manufacturer. The stated motive is this page's complaint verbatim: *"'Model A outperforms Model B' only carries meaning when both were evaluated under the same conditions."* It addresses the visual-domain and calibration drift between labs; it does nothing for the sample-size problem above, and no results from a Cell have been published.

## A lab builds the controlled world (added 2026-11-07)

Ai2's [ToyBlocks](../../entities/toyblocks.md) takes the OpenArm cell's argument further: control the **task distribution and the training data**, not only the visual conditions. It is a deliberately narrow simulated domain (one arm, lettered blocks) whose generator lets a researcher hold out a workspace region or a stack height and measure interpolation against extrapolation. Its metrics include execution speed, **forces exerted on objects** and planner-specified task progress. Oracles at the planner and executor levels attribute failures in a hierarchy, and a zero-shot sim-to-real check on a Franka FR3 gave 80.0% sim vs 81.1% real for atomic skills ([ToyBlocks (Ai2 blog)](../../sources/ai2-toyblocks-blog.md)). The weaknesses are the ones on this page: no seeds or intervals reported, and n = 30 for the real hierarchical result.

At the other end, [RoboDojo](../../entities/robodojo.md)'s port to [Isaac Lab-Arena](../../entities/isaac-lab-arena.md) treats reproducibility as **bookkeeping**. Assets are pinned by hash (38.4 GiB, exact object IDs, no substitution), every multi-env layout is recorded with its SHA-256, CPU tests parse the production code's AST to check control gains, and a task is not `done` unless the per-episode details reconcile with the aggregates. It raises a question this page had not named: **is a benchmark ported to new infrastructure still the same benchmark?** The port ships a native-vs-Arena comparison tool but no comparison ([RoboDojo — IsaacLabArena branch](../../sources/robodojo-isaaclabarena-branch.md)).

The ToyBlocks repo ([allenai/ToyBlocks](../../sources/allenai-toyblocks-github.md)) adds two things this page had not covered:
- **Partial progress with no task-specific code.** Every task's goal is a PDDL conjunction, so the fraction of conjuncts satisfied, with each conjunct's first-true step, is a progress metric for every task by construction.
- **A stated reproducibility trade-off.** All parallel environments share one PhysX scene, so *"one environment's result can depend on which other environments are in the batch."* The GPU solver is nondeterministic, and contact history survives teleport resets. The docs therefore say to compare runs only in aggregate. That makes the sample-size problem above worse in a specific way: the run-to-run spread includes batch-composition noise, and nobody reports how large it is.

## Anti-gaming as protocol: RoboDojo (2026-11-07)

The [RoboDojo paper](../../sources/robodojo-paper.md) adds protocol features this page had not seen together:
- **Hidden verification layouts.** A significant gap from the public layouts invalidates a submission.
- **Official remote evaluation only**, so no self-reported scores.
- **Mandatory release of the evaluated checkpoint, code and config** for the verified board, with closed results on a separate unverified track.
- **3 seeds in sim**, and all three embodiments in the real world.
- **Double-blind three-rater video scoring with appeals.**
- **A human-teleop reference** run under the same horizons.

It also measures its own spread. In sim, ≤ 1.1 pp across GPUs, though only on layout 0. In the real world, the overall spread is ≤ 1.3 pp across three rounds, but single tasks reach 23 pp at 10 trials. That fits this page's sample-size argument: aggregate leaderboard positions are stable, and per-task real-world comparisons are not.

## The harness is part of the measurement: XPolicyLab (2026-11-07)

[XPolicyLab](../../entities/xpolicylab.md) is the adapter layer behind the RoboDojo and RoboTwin leaderboards. It puts **77 policies** behind one websocket interface and one ten-argument eval command ([XPolicyLab GitHub](../../sources/xpolicylab-github.md)). This page needs two lessons from it.
- **Silent preprocessing bugs are an evaluation failure mode.** Stored JPEGs come in two byte formats, one channel-reversed, and they coexist in the same runs. A hand-written decoder looks right on new data and quietly swaps red and blue on old data. The maintainers' answer is one mandatory codec and a grep in the PR checklist. A benchmark score is only as good as the least careful adapter path that fed it.
- **Adapter fidelity is unmeasured.** Each adapter re-implements a model's preprocessing outside its home repo and is checked against a structural checklist (files, keys, debug loop), not against the model's own published numbers. RoboDojo's single-digit scores therefore combine model capability and adapter fidelity. A per-adapter parity check on each model's home benchmark would separate them.

### Same evaluator, different inputs (2026-11-07)
[GPT-6 Astra on RoboDojo](../../sources/gpt-6-astra-robodojo-paper.md) ranks an LLM first against a leaderboard snapshot. The authors list why the comparison is not like-for-like:
- **More information.** The LLM receives a task recipe containing the **process-score ladder**, and the policies were not re-run with it.
- **Thin statistics.** One seed, with DeepSeek-Flash at 10 episodes per task instead of 50.
- **Contamination.** Benchmark-related pretraining material is *"unquantified rather than ruled out"* for a closed-weight model.

Shared metric, unshared inputs is a pattern worth naming. A leaderboard row means the same thing only when the inputs match too.

## What an industrial target costs to verify (2026-11-10)

[NVIDIA's GB300 post](../../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) makes the arithmetic explicit. To support 99.5% success with a one-sided 95% confidence bound, a system must show **zero failures in at least 598 trials**. Parts wear with use, so that test could consume hundreds of duplicate components. The authors contrast this with research practice of 10–20 trials per task.

It agrees with [GR00T 2's](../../sources/gr00t-2-whitepaper.md) own estimate that separating 95% from 99% takes about 285 trials per policy. Their proposed way out is deployment with logged human interventions, accumulating evidence in real conditions. The post doesn't give its own trial counts.

## A vendor runs the competitor's baseline (2026-11-12)

The [Praxis-1 report](../../sources/runway-praxis-1-technical-report.md) shows good and bad practice from one vendor:
- **Good.** It uses the official 10-trial RoboLab protocol, reports n for every comparison, states plainly when differences are not significant (NVFP4 vs bf16), and **runs the real-robot comparison on the competitor's own published task list**.
- **Weak.** Every competitor number was produced by Runway. On RT-1, the baseline was fine-tuned using a recipe written for a different robot. The headline margins (46.2 vs 42.9 at n = 1,200; 88 vs 80 at n = 100) both have p ≈ 0.1.
- **A new runtime-pole result.** A head on the frozen model's *predicted next chunk* separates real successes from failures at **AUROC 0.77** after about 6 s (elapsed time alone gives 0.64). It ranks nine policies at Spearman 0.79, with a wide CI of 0.19–1.00. This is self-prediction as a failure detector, from an earlier, unreleased model.
- **The 0.95 claim, now traced to its source.** Runway's claim that its world model predicts real-world policy results at **0.95 correlation** comes from a [February 2026 study](../../sources/runway-gwm-robotics-policy-evaluation.md). Eight RoboArena policies were simulated, and **humans** graded the rollouts. The result is Pearson 0.95 and MMRV 0.033, for **ranking only**, with a 95% CI of about 0.74–0.99 at n = 8.

## A vendor's in-house arena, and a ceiling for sim–real correlation (2026-11-13)

[GR00T 2's](../../sources/gr00t-2-whitepaper.md#geararena-d) appendix documents **GearArena**, NVIDIA's [RoboArena](#the-real-world-pole-pairwise-preference)-style A/B system on its own YAM stations. It covers 16,044 graded rollouts, 195 campaigns, 10 stations and more than 20 operators. Four design choices go beyond RoboArena:

- **Normalize per pair, not globally.** Each task gets weight one within each head-to-head. Global normalization ranked a checkpoint above the opponent that beat it, and adding one checkpoint shifted others by up to 27 Elo.
- **Bootstrap tasks, not trials.** Trials of one task share a scene, so they aren't independent. Resampling tasks, and re-deriving the weights inside each resample, avoided intervals about 30% too narrow.
- **Inference settings are part of a checkpoint's identity.** Re-serving the same weights with a new inference regime moved the dexterous leader from first of 13 to fifth of 9. *A policy's score includes how it is served*, consistent with [XPolicyLab](#the-harness-is-part-of-the-measurement-xpolicylab-2026-11-07).
- **Audits.** A campaign whose operator could see model labels was withheld. Comparisons that cross sessions are down-weighted to a quarter at most and kept off the default board.

The stated limits fit this page's [sample-size argument](#the-sample-size-problem): the independent units are tasks (16 and 38), ties are 30–35% of matches, and the median interval is 93 Elo.

**A noise ceiling for sim–real correlation.** The same report scores its simulator against an ideal. It draws two binomial samples from each checkpoint's real-world rates, one for the robot and one for a perfect simulator, using the actual trial counts. The median correlation between them is the best any simulator could reach with that evaluation budget. GR00T 2's YAM simulator reaches r = 0.92–0.93, which is **95–99% of that ceiling** over 14 checkpoints and 25 tasks. This answers the [asymmetry above](#the-sixth-paradigm-a-task-reconstructed-simulator-as-the-screening-layer). Small real-world N caps every reported sim–real r, and the ceiling shows how much of the gap is the simulator's fault. Earlier entries on this page report a bare r without one.

## What is still missing

- **No real-world validation.** RoboLab is simulation-only, and whether its scores predict deployment success is precisely the question it exists to answer.
- **The ~1,030-rollout bar is proposed, not met** — including by NVIDIA's own published numbers.
- **rliable / robomimic remain unfiled.** (~~RoboArena has no page~~ — [filed 2026-07-27](../../entities/roboarena.md).) These are the *statistical-reporting* tools (bootstrap CIs, stratified metrics) that would let the wiki report intervals rather than point estimates.
- **No 2026-class model has been run through LIBERO-PRO** — MolmoAct2, OpenVLA-OFT, GR00T N1.7 were not tested. Whether newer models are less memorization-bound is the most consequential open question in this area.
- **SPARC's transfer from human-movement analysis to manipulation is unjustified** in the source.

## Related concepts
- [RoboArena](../../entities/roboarena.md) — the real-world pole.
- [Isaac Lab-Arena](../../entities/isaac-lab-arena.md) — the simulation-infrastructure pole: parallel rollouts, controlled variations, posterior sensitivity analysis.
- [Success-rate audit](../../syntheses/platforms/vla-success-rate-audit.md) — **this page's standard, applied to the wiki's own tables**. Also corrects how the bar is usually quoted: 1,030 rollouts is the requirement at a *90%* success rate; at 50% it is ~2,450.
- [Sim-to-real transfer](../learning/sim-to-real-transfer.md) — RoboLab runs the real-to-sim *evaluation* direction.
- [Real-to-sim-to-real](real-to-sim-to-real.md) — the reconstruct-the-task-then-screen-in-it paradigm, and the sample-size asymmetry it makes structural.
- [VLA models](../learning/vla-models.md) — the policies under test and the tables this page qualifies.
- [Control abstraction levels](control-abstraction-levels.md) — an evaluation result is under-specified without its abstraction level; this page adds *and without its confidence interval*.
- [Detection evaluation metrics](detection-evaluation-metrics.md) — the perception-side analogue (mAP/IoU) the wiki already covers.

> [!note] The language-side version of this wiki's benchmark problem
> Two 2026 results from [Goodfire](../../entities/goodfire.md) describe, for text models, the same failure this page tracks for policies — *a benchmark's score depends on something other than the capability being measured, and the scoring function cannot see it.*
>
> **[Verbalized Eval Awareness](../../sources/goodfire-verbalized-eval-awareness.md)**: across 19 benchmarks and 8 models, models state in their chain of thought that they are being tested and then behave more safely. **95% of that signal appears only in the CoT** — invisible to answer-level scoring. Causally verified: deleting the sentences raises compliance, injecting them raises refusal by up to **12.6 pp**. And **automated paraphrasing of prompts cut eval awareness 75% and lowered measured safety** — part of the score was an artifact of phrasing.
>
> Compare [LIBERO-PRO](../../sources/libero-pro-paper.md): policies at **>90%** drop to **0.0%** under perturbation. Same structure, different confound — there it is distributional and needs a perturbation to expose; here it is stylistic and needs a paraphrase.
>
> **Two cheap moves this suggests, neither of which has been run on a robot benchmark:**
> 1. **Paraphrase / re-render and check whether the tier reorders.** The [VLA success-rate audit](../../syntheses/platforms/vla-success-rate-audit.md) has ten models inside **1.2 percentage points**. Re-rendering the same tasks with different textures, lighting, distractor placement and instruction phrasing is far cheaper than building LIBERO-PRO, and a tier that reorders under paraphrase was never a tier.
> 2. **Report seed variance.** [Locatello et al. 2019](../../sources/locatello2019-challenging-common-assumptions-disentanglement.md) found across >12,000 models that **seeds and hyperparameters mattered more than model choice**, and that good runs could not be identified without labels. Nothing in the VLA literature reports seed spread. A 1.2-point ten-model tier with unreported seed variance is exactly the situation that produced a decade of unreproducible disentanglement results.

## Mentioned in
- [LeRobot v0.7.0 release](../../sources/lerobot-v0-7-0-release.md) — `lerobot-eval` reports 95% Wilson confidence intervals by default.
- [RoboTrack (Ai2)](../../sources/ai2-robotrack-blog.md) — a perception benchmark where every leading tracker scores lower than on its predecessor and rankings change.
- [embodiedreasoning/ERQA (GitHub)](../../sources/erqa-github.md) — a benchmark whose public scorer and whose published headline numbers use different, partly unreleased protocols; small per-category n.
- [Helix 2.5 (Figure AI)](../../sources/figure-helix-2-5.md) — a vendor running a **pre-registered, blind, held-out-environment** protocol: 30 unseen homes, held-out objects checked by an AI model then a human, one fixed checkpoint per task, no rollout data used for checkpoint selection, no partial credit, 140 trials per task with denominators published. Weak points: one metro area, no per-home variance, and error bars that are never defined.
- [Isaac Lab-Arena GitHub](../../sources/isaaclab-arena-github.md) — the **infrastructure pole**: the framework that makes RoboLab's ≈1,030-rollout prescription cheap (2,390 env-steps/s on one RTX 5880 Ada at 1,024 parallel environments, camera-free; 7.95× across 8 GPUs via OSMO) and turns "what failed" into "which factor" with recorded per-episode variations and an `sbi` NPE/MNPE joint posterior conditioned on success. Publishes **no policy success rates** of its own.
- [Verbalized Eval Awareness (Goodfire + UK AISI, 2026)](../../sources/goodfire-verbalized-eval-awareness.md) — the language-side version of the benchmark-validity problem.
- [Locatello et al. 2019](../../sources/locatello2019-challenging-common-assumptions-disentanglement.md) — seeds beat model choice; good runs unidentifiable without labels.

> [!note] Curated list — **80** source pages link here; the ones below are those that shaped this page.

- [RoboArena paper (CoRL 2025)](../../sources/roboarena-paper.md) — the distributed pairwise-preference protocol
- [LIBERO-PRO paper](../../sources/libero-pro-paper.md) — the memorization critique
- [How to Evaluate General-Purpose Robot Policies for Real-World Deployment](../../sources/nvidia-robolab-evaluation-blog.md)
- [RoboLab project page](../../sources/nvidia-robolab-project.md)
- [CaP-X paper](../../sources/cap-x-paper.md) — 100 trials/task across 8 independently controllable tiers; makes the case that a code-as-policy result is uninterpretable without its abstraction tier.
- [ASPIRE paper](../../sources/aspire-paper.md) — **disjoint debug/eval seeds** and one-program-per-task evaluation, a protocol that handicaps the paper's own method relative to its baseline.
- [Evaluating Gemini Robotics Policies in a Veo World Simulator](../../sources/veo-robotics-policy-evaluation-paper.md) — a **third evaluation paradigm**: a video world model as the harness. Pearson 0.88 / MMRV 0.03 against 1600+ real evaluations, but absolute predicted rates run **low**, so it ranks rather than measures — the same trade [RoboArena](../../sources/roboarena-paper.md) makes.
- [Predictive Red Teaming](../../sources/predictive-red-teaming-paper.md) — a fourth: predict degradation per environmental factor without hardware, then use the prediction to target data collection.
- [HAI Issue Brief — The World Model and Spatial Intelligence Era](../../sources/hai-world-model-spatial-intelligence-brief.md) — the same verdict reached from the policy side about *world models* rather than policies: evaluation is "a research patchwork rather than a settled standard," and none of it supports safety-critical deployment decisions. See [world-model evaluation](../world-models/world-model-evaluation.md) and the [scoring synthesis](../../syntheses/society/world-model-policy-vs-wiki-evidence.md).
- [vla-evaluation-harness](../../sources/vla-evaluation-harness-github.md) — Ai2's 18-benchmark, any-VLA evaluation infrastructure (47× throughput; 2,000 LIBERO episodes in ~18 min/H100). Supports LIBERO-Pro with MolmoAct2/GR00T N1.7/π0.5 — the wiki's most consequential open question is no longer blocked on tooling. Its reproduction reports independently verify four LeRobot checkpoints at 96–100% of published LIBERO scores.
- [WorldArena paper](../../sources/worldarena-paper.md) — the **fifth** evaluation paradigm question, turned on the harness itself: when a *world model* is the evaluator, ranking correlates at r = 0.986 (Ctrl-World) or r = 0.483 (Cosmos), and **both inflate absolute success rates** — "partial overfitting to successful trajectories."
- [Building Worlds That Train Robots (R2S2R)](../../sources/world-labs-r2s2r.md) — a **sixth** paradigm: a per-task reconstructed simulator as a high-throughput checkpoint-screening layer. Reports its protocol (2,000 sim / 100 real trials per checkpoint) but **no success rates and no correlation coefficient**, so it cannot be placed next to WorldArena's 0.986 or Veo's 0.88.
- [A Functional Taxonomy of World Models](../../sources/world-labs-functional-taxonomy.md) — the same verdict from a vendor selling into the category: robot demos are "confined to heavily constrained laboratory setups, with narrow object sets and short task horizons" and **"none have been validated at the complexity, variability, or duration that real-world deployment demands."**
- [Fei-Fei Li is Solving the Hardest Problem in Robotics (a16z × World Labs)](../../sources/a16z-worldlabs-scenix-conversation.md) — evaluation as a wall-clock discrimination problem (90% vs 92%), and the reliability asymmetry against LLMs: an LLM's output has a human reading it, *"but for robotic models, out of the box, the robot has to work reliably in the real environment."*
- [Patch Policy paper](../../sources/patch-policy-paper.md) — two textbook instances of this page's failure modes in one paper: **LIBERO Goal sits at 0.93–0.98 for every method** (saturation, discriminating nothing), and the real-robot comparison runs **n = 20 per cell** (~±20 pp), where the headline 0.70-vs-0.30 gap survives and the 0.90-vs-0.70 ones do not. No confidence intervals reported. Its simulated protocol is better than most: **100 trajectories per seed × 3 seeds**.
- [SafeVLA](../../sources/safevla-paper.md) — **cumulative cost** as a co-reported metric, and the **extreme-failure protocol**: evaluate where success is impossible by construction, and the task-only RL baseline's cost is 32× the constrained one and ~6× its own IL starting point.
- [Robot Research Direction (first-party notes)](../../sources/robot-research-direction-notes.md) — carries the ~1,030–2,450 vs ~70 rollout arithmetic as open question #7; the [synthesis](../../syntheses/world-models/open-questions-and-research-direction.md) argues evaluation belongs at the top of the ranking, not seventh.
- [Earth Rover Challenge site + FrodoBots-2K card](../../sources/earth-rover-challenge-frodobots-2k.md) — AI-vs-human scoring on a shared multi-city fleet.
- [MBRA paper](../../sources/mbra-paper.md) — six-country evaluation; coverage rate as a partial-credit metric.
- [GNM paper](../../sources/gnm-paper.md) — mean progress as the success metric.
- [ViNT paper](../../sources/vint-paper.md) — max displacement without intervention; SPL; kilometer-scale runs.
- [NoMaD paper](../../sources/nomad-paper.md) — collisions per run reported next to success.
- [OpenArm documentation](../../sources/openarm-docs.md) — the OpenArm Cell, a standardized evaluation enclosure sold as a product.
- [ToyBlocks (Ai2 blog)](../../sources/ai2-toyblocks-blog.md) — a controlled FoundationWorld; held-out-region extrapolation splits; force and progress metrics; sim-vs-real agreement on atomic skills.
- [RoboDojo — IsaacLabArena branch](../../sources/robodojo-isaaclabarena-branch.md) — hash-pinned assets and layouts, reconciled aggregates; parity with native RoboDojo untested.
- [allenai/ToyBlocks](../../sources/allenai-toyblocks-github.md) — PDDL-conjunct partial progress; oracle substitution; shared-PhysX-scene nondeterminism stated as a design trade-off.
- [RoboDojo paper](../../sources/robodojo-paper.md) — hidden verification layouts, mandatory artifact release, a human-teleop ceiling, and a measured cross-GPU and cross-round spread.
- [XPolicyLab GitHub](../../sources/xpolicylab-github.md) — the serving layer behind two leaderboards: one codec rule, idempotent retries, checkpoint-required submissions, and adapter fidelity left unmeasured.
- [GPT-6 Astra on RoboDojo](../../sources/gpt-6-astra-robodojo-paper.md) — a leaderboard comparison that shares the evaluator but not the inputs; one seed; contamination unquantified.
- [NVIDIA — The Machines that Make the Machines (GB300)](../../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) — the 598-zero-failure bar for 99.5%, and deployment with interventions as the route to it.
- [Praxis-1 technical report](../../sources/runway-praxis-1-technical-report.md) — competitor-run baselines, official-protocol RoboLab, self-predicted success at AUROC 0.77.
- [Runway GWM-Robotics policy evaluation](../../sources/runway-gwm-robotics-policy-evaluation.md) — world-model evaluator; r = 0.95 / MMRV 0.033 over 8 RoboArena policies, human-graded, ranking only.
