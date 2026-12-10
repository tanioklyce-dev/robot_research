---
title: Real-world robotic reinforcement learning
type: concept
created: 2026-07-05
updated: 2026-12-10
sources: 35
tags: [reinforcement-learning, real-world-rl, manipulation, human-in-the-loop, off-policy-rl, sample-efficiency]
---

**Real-world robotic RL** is the practice of training reinforcement-learning policies *directly on physical robots* (rather than in simulation), where every environment step costs real wall-clock time and hardware wear. The central problem is **sample efficiency**: an RL method that needs millions of steps is a non-starter when each step is a real robot motion. The field's answer is a stack of system-level choices — off-policy algorithms that reuse data, human demonstrations to seed exploration, human corrections to guide it, sparse learned rewards to avoid reward engineering, and pretrained vision backbones to shrink the input problem.

## Definition

Formally the same MDP framing as any RL (states, actions, transitions, reward, discount γ), but constrained by real-world economics: data is expensive, resets are manual or scripted, reward functions must be cheap to specify, and exploration must be *safe* (random actions can't damage hardware or the environment). These constraints select for a characteristic recipe rather than a single algorithm.

## The canonical recipe (as crystallized by HIL-SERL)

The [HIL-SERL paper](../../sources/hil-serl-paper.md) (Luo, Xu, Wu, Levine — UC Berkeley, 2024) is the wiki's anchor for the mature form of this recipe. Its components:

- **Off-policy base algorithm — [RLPD](../../entities/rlpd.md), rooted in [SAC](../../entities/sac.md).** [HIL-SERL](../../sources/hil-serl-paper.md) builds on **[RLPD](../../entities/rlpd.md)** (Reinforcement Learning with Prior Data; [Ball et al. 2023](../../sources/rlpd-paper.md)), which is itself **[SAC](../../entities/sac.md)** ([Soft Actor-Critic](../../sources/sac-paper.md); Haarnoja et al. 2018 — the max-entropy off-policy actor-critic whose replay-buffer sample efficiency and seed-stability are the reason real-world RL is feasible at all) plus three design choices: **symmetric 50/50 sampling** from a prior-data (demo) buffer and an on-policy RL buffer; **LayerNorm in the critic** to bound value over-extrapolation (what stops off-policy-with-offline-data from diverging); and **large critic ensembles + Clipped Double Q at high UTD** for sample efficiency. Off-policy sampling is what makes real-world RL data-efficient — every transition is reused many times, and demo data is re-weighted by relevance to the current objective. RLPD alone gives ~2.5× over prior offline-to-online methods on sim benchmarks; its real-robot payoff comes through the SERL family.
- **Demonstrations to seed.** A small offline buffer (20–30 demos in HIL-SERL) removes the cold-start global-exploration problem — an old idea in robot RL ([Kober, Bagnell & Peters 2013](../../sources/kober-rl-robotics-survey-2013.md) §5.1: demonstrations remove global exploration).
- **Human-gated online corrections.** During training a human supervises and **intervenes** (via a SpaceMouse) when the policy is about to fail or is stuck; the correction is fed into the *RL* update, not supervised imitation. This is the "HIL" in HIL-SERL and its key advance over its demo-only predecessor **[SERL](../../sources/serl-paper.md)** (Luo et al. 2024). Intervention rate trending to 0% is the convergence signal. Contrast with **[HG-DAgger](dagger.md)** (Kelly et al. 2018), which uses the same human-takeover mechanic but trains a supervised policy — HIL-SERL beats HG-DAgger by ~+101% success because RL self-corrects and optimizes the task reward instead of merely copying corrections. **[AutoSERL](../../sources/autoserl-paper.md)** (Liu et al. 2026) then shows this human-gating can be *automated from a single demonstration* (sliding-window guidance + safety recovery + intervention termination), matching HIL-SERL without a live operator.
- **Sparse classifier reward.** Rather than engineer a shaped reward, train a **binary success classifier** offline from a few minutes of teleop frames; it emits reward 1 on success, 0 otherwise. Sidesteps the reward-design bottleneck for contact-rich tasks where shaping is infeasible.
- **Pretrained vision backbone.** A frozen/pretrained encoder (ResNet-10 on ImageNet in HIL-SERL) turns raw pixels into a compact embedding, improving optimization stability and exploration efficiency on top of the usual robustness benefit.
- **Egocentric relative frames + safe controllers.** Expressing proprioception/actions relative to the episode-start end-effector frame buys spatial generalization; impedance controllers with reference limiting keep exploration safe during contact.

## The lineage (all on the [RLPD](../../entities/rlpd.md) core)

The wiki's real-world-RL systems form a clean ladder, each adding one thing to the last:

| System | Adds | Human cost | Result |
|---|---|---|---|
| **[SAC](../../sources/sac-paper.md)** (2018) | max-entropy off-policy actor-critic (replay buffer, stochastic actor, seed-stable) | — (sim benchmarks) | SOTA continuous control incl. 21-dim Humanoid |
| **[RLPD](../../sources/rlpd-paper.md)** (2023) | SAC + symmetric sampling + LayerNorm + ensembles | — (sim benchmarks) | ~2.5× over prior offline-to-online |
| **[SERL](../../sources/serl-paper.md)** (2024) | reward classifier + forward-backward auto-reset + impedance control, out-of-the-box | ~20 demos, no live supervision | 25–50 min/policy, near-perfect, single-arm precision |
| **[HIL-SERL](../../sources/hil-serl-paper.md)** (2024) | *online* human corrections | continuous SpaceMouse operator | 100% in 1–2.5 hr; unlocks dual-arm + dynamic tasks |
| **[AutoSERL](../../sources/autoserl-paper.md)** (2026) | automated intervention from **one** demo | one demonstration, no operator | matches HIL-SERL; 100% on insertion |

The through-line: **[Jianlan Luo](../../entities/jianlan-luo.md)** (SERL, HIL-SERL) and **[Sergey Levine](../../entities/sergey-levine.md)** (all three Berkeley papers); AutoSERL is the first *external* group (CAS / PKU / PsiBot) to extend the ladder.

## Why RL beats imitation here

The [HIL-SERL analysis](../../sources/hil-serl-paper.md) (§5) argues RL's reliability comes from **self-correction through policy sampling**: the policy learns from its own failures and forms a "funnel" of high-value states from start to goal, whereas interactive imitation ([imitation learning](imitation-learning.md), including DAgger variants) has no mechanism to improve beyond the human's own suboptimality. RL also produces **faster** policies — with discount γ<1 it is incentivized to reach reward sooner, beating human-teleop cycle times that imitation can only match. And the *same* recipe yields both closed-loop reactive policies (visual servoing) and open-loop predictive ones (dynamic whipping/flipping via feedforward wrenches).

## Key references

- **[SAC paper](../../sources/sac-paper.md)** (Haarnoja, Zhou, Abbeel, Levine — ICML 2018) — the max-entropy off-policy actor-critic at the root; sample-efficient and seed-stable continuous control.
- **[SAC Applications paper](../../sources/sac-applications-paper.md)** (Haarnoja et al. 2018) — the *practical* SAC (automatic temperature α) + the earliest real-robot RL results (Minitaur walking in ~2 hr, dexterous-hand valve from images).
- **[RLPD paper](../../sources/rlpd-paper.md)** (Ball, Smith, Kostrikov, Levine — ICML 2023) — SAC + symmetric sampling + LayerNorm + ensembles.
- **[SERL paper](../../sources/serl-paper.md)** (Luo et al. 2024) — the open-source reference implementation; RLPD + reward classifier + auto-reset + impedance control; 25–50 min/policy.
- **[HIL-SERL paper](../../sources/hil-serl-paper.md)** (Luo et al. 2024) — 100% success in 1–2.5 hr real-world training across 7 dexterous/dual-arm tasks; the mature recipe (SERL + online human corrections).
- **[AutoSERL paper](../../sources/autoserl-paper.md)** (Liu et al. 2026) — automates the human away using one demonstration; matches HIL-SERL.
- **[Kober, Bagnell & Peters 2013 — RL in Robotics survey](../../sources/kober-rl-robotics-survey-2013.md)** — classical framing; demonstrations-remove-global-exploration.
- **[π*0.6 / RECAP](../../sources/pistar06-paper.md)** — the VLA-scale successor: RL-from-deployment with human-gated (DAgger-style) corrections and a distributional value function on top of a large pretrained VLA. Shares HIL-SERL's human-in-the-loop-correction lineage at foundation-model scale.

## The reset problem, solved by policy rather than by hardware

Every recipe on this page pays a reset cost: after each trial something must return the robot and the scene to a startable state, and on real hardware that is usually a human or a purpose-built reset jig.

[Microduck](../../entities/microduck.md) takes a different route — it ships **fall recovery as one of its learned policies**, and its makers name reset automation as an explicit design goal rather than a demo:

> "A failed behavior usually ends with a little robot on the floor, not a major incident. … **Self-recovery also means you do not have to pick it up after every failed attempt.**" ([Microduck launch](../../sources/pollen-robotics-microduck.md))

The `VelStand` task trains **walking and fall recovery in a single policy**, so the robot never needs an operator to hand control between "trying" and "recovering." Combined with 800 g of mass — failure is cheap because the robot is light, not because the environment is protected — this is a **hardware-scale answer to the reset problem**: make the robot small enough that falling is free, then learn getting up.

Note the limit: this is reset for *locomotion*, where the failure mode is the robot's own pose. It says nothing about resetting a *scene* — the objects a manipulation policy displaced — which is the harder half and remains unsolved across everything ingested here.

## The low-budget end of the same problem

Everything above attacks real-world sample efficiency with machinery: off-policy replay, learned reward classifiers, pretrained backbones, human corrections in the loop. [Oriyama et al. 2025](../../sources/hitl-transfer-learning-collision-avoidance.md) attacks it with a **prior written by hand**, on a **262 g Arduino robot with four ultrasonic sensors** — pre-train a 4→30→4 network on sensor data labelled by a four-branch rule (*move away from whichever sensor reads closest*), transfer those weights into a 12→4 online learner, and a working collision-avoidance behavior appears in **50 steps** where the un-seeded control collides.

It is worth having next to [HIL-SERL](../../sources/hil-serl-paper.md) because it isolates the variable that recipe bundles. HIL-SERL's human supplies **corrections during learning**; here the human supplies **the initialization and nothing else**, and the online phase is a one-step reactive rule with no value function. The comparison is not fair on capability — HIL-SERL does RAM insertion and timing-belt assembly — but it is informative on *where the human's contribution enters*.

> [!note] And it measures the limit that the rest of this page assumes away
> The prior is statistically significant in the **matched** environment and under motor faults, and **not significant** in a **dynamic** environment (p = 0.441) or in three of four **sensor-fault** conditions. The authors' own reading: the prior *"was not designed for a dynamic environment… leaving the robot in a state similar to starting from random actions."*
>
> **A prior is worth what its distribution match is worth** — the same mechanism as [SafeVLA](../../sources/safevla-paper.md)'s elicitation ablation and [PACS](../../sources/pacs-paper.md)'s path-consistency result, at 1/10⁶ the scale. Caveat: the t-tests are computed over timesteps within a **single trajectory per condition**, so the p-values are pseudoreplicated and far stronger than the design supports.

## The sim-first, human-optional cousin (2026-09-07)

[Larchenko's LeHome loop](../../sources/larchenko-lehome-part1-rl-for-vlas.md) is this page's recipe with the human made optional and the hardware replaced by Isaac Lab: a trainer and any number of rollout workers that **never communicate except through Hugging Face Hub repositories** — checkpoints one way, rollout datasets the other, advantages computed from stored returns. Teleop / DAgger is a third client of the same bus that pulls tagged hard states; he reports it *"wasn't so important for simulation"* and *"very, very important"* in the real final. The RL method is [AWR + RECAP](rl-for-flow-matching-vlas.md) on a π0.5 flow head, and the reported ceiling is HIL-SERL's inverse: **zero exploration**, so the human is the only source of new behaviour when one is present. One H200 for training, one RTX PRO 6000 for rollouts, 10–20 s episodes. On the real robot ([report](../../sources/larchenko-learning-to-fold-tech-report.md) §9.10) there was no value model at all, so the DAgger **intervention signal became the advantage**: human-correction frames weighted highest, the five seconds before a takeover ramped to zero — *"a deliberately crude replacement for a real advantage function."* Rig: two leaders, two followers, three-pedal foot switch, leaders tracking followers during autonomy so a human can grab control mid-motion.

## RL on a world-action model, with an agent-found recipe (2026-11-09)

[GR00T 2](../../sources/gr00t-2-whitepaper.md) applies GRPO to a pretrained WAM on real robots, then fine-tunes on the successful rollouts. Success on four contact-rich tasks rises from 40–76% to 88–98%, 50 trials per bar. Only task-level success signals drive it. Residual RL also improves results, without updating the base model.

**Most of the final gain comes from the supervised step.** GRPO alone reaches 72–94%, and the authors call only two of its four gains significant at 50 trials. One round of self-imitation, which fine-tunes on GRPO's own successful rollouts with the original video and action loss, takes finger placement from 72% to 98%. In this setup, RL finds successful behaviour and supervised learning makes it reliable (Sec. F.4).

**Exploration without a stochastic policy.** A flow or denoising policy has no tractable action likelihood. GR00T 2 adds noise only to the action-denoising steps (Coefficients-Preserving Sampling) and scores the policy on those Gaussian transitions. A per-context running average of past returns joins the GRPO baseline, so groups that all succeed or all fail still produce a signal (Sec. F.1).

The basis of the recipe came from **AutoRL, a research agent that ran for about 35 days** on simulated RoboCasa365 with an early checkpoint, starting from standard PPO. It dropped the critic for a group-relative baseline after the critic's explained variance stayed near zero. Its stage-progress rewards were simulation-only, and the robots used binary success.

**RL inside a learned simulator.** A second route trains in the DreamDojo world model. Ten RoboLab tasks rise from 51% to 71% over 5,000 episodes, and four real tasks from 42.5% to 71.7% over 60 trials each. The world model isn't free: it needs about 300 physical rollouts per task to adapt, plus a learned success detector. Each configuration is a single run.

## Learning alone on cheap hardware (2026-11-09)

[Physical Atari](../../sources/physical-atari-paper.md) drops the demonstrations, the human corrections and the pretrained backbone. A value-based agent learns Atari through a camera and a $400 joystick robot, about 5.5 hours per game, with 145 hours of runs and no intervention.

Its most portable finding is that **two identically built robots aren't interchangeable.** Policies lost performance on all six games when moved to a second unit. The cause wasn't measured.

The setup avoids what makes the recipe above necessary. The emulator supplies reward, nothing needs resetting and the agent picks among preset poses. It shows that unattended learning can be made reliable mechanically, and it doesn't show the recipe's other components are unnecessary for manipulation.

## Real-world residual on a simulated base (2026-11-10)

[NVIDIA's GB300 connector insertion](../../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) used SPARR. A state-based policy is trained with RL in Isaac Lab, then a residual policy is trained with RL on the real robot, bootstrapped from the base policy's rollouts for safer exploration. Because the connector is hidden during insertion, the residual takes force-torque input rather than images. The authors' summary: *"there is no substitute for real-world data."*

**A sim-only residual, for contrast** (2026-11-16): [ProxFly](../../sources/proxfly-paper.md) trains its residual entirely in simulation, with randomized disturbances standing in for downwash physics, and deploys it zero-shot on a quadcopter. Same shape as SPARR (a trusted base controller plus a learned correction), with the real-world learning step removed. Against an aerodynamics-modelled controller it wins on attitude and loses on position.

## Related concepts

- [continual learning](continual-learning.md) — the weight-update branch, and where forgetting lives.
- [Imitation learning](imitation-learning.md) — the baseline family; BC / DAgger / HG-DAgger. Real-world RL uses IL data to *seed* but surpasses it.
- [VLA models](vla-models.md) — where RL-from-deployment (π*0.6) is now being applied at scale.
- [Diffusion Policy](../../entities/diffusion-policy.md) — strong IL policy class that HIL-SERL shows underperforms on reactive contact-rich tasks.
- Curriculum [Module 8 — RL vocabulary](../../syntheses/curriculum/curriculum-08-rl-vocabulary.md) — MDP / value / policy / off-policy background.

## Current state

Real-world RL for manipulation went from "considered infeasible" to **100% success in a couple of hours** over the SAC(2018)→RLPD(2023)→SERL→HIL-SERL(2024) arc, provided a human is in the loop to gate corrections. Two frontiers are now open. (1) **Amortize the human**: [AutoSERL](../../sources/autoserl-paper.md) (2026) replaces continuous supervision with automated interventions derived from a single demonstration, directly attacking the skilled-operator cost that the "1–2.5 hr" figure hides. (2) **Scale via foundation models**: compose the correction loop with large pretrained [VLA models](vla-models.md) so effort amortizes across tasks — [π*0.6 / RECAP](../../sources/pistar06-paper.md) is the wiki's first instance. Remaining open problems: cross-instance/scene generalization (these policies are task-specific), reward-classifier reliability, and whether one-demo automation (AutoSERL) holds up on the multi-modal, long-horizon, dual-arm tasks that so far still need a human (HIL-SERL).

## Mentioned in

- [Introducing Embo](../../sources/embo-introducing-embo.md) — RL named as the post-training stage of a humanoid foundation model, with practice done in a learned world model.
- [ProxFly](../../sources/proxfly-paper.md) — residual RL trained in simulation only, on a cascaded quadcopter controller.
- [Human-in-the-loop transfer learning in collision avoidance](../../sources/hitl-transfer-learning-collision-avoidance.md) — the hand-written-prior counterpart, and the measurement of when a prior stops paying.

- [Microduck — Pollen Robotics launch](../../sources/pollen-robotics-microduck.md) — self-recovery as reset automation; walk + fall-recovery trained as one policy.

- [SAC paper](../../sources/sac-paper.md) — algorithmic root.
- [SAC Applications paper](../../sources/sac-applications-paper.md) — practical SAC + first real-robot demos.
- [RLPD paper](../../sources/rlpd-paper.md) — base algorithm.
- [SERL paper](../../sources/serl-paper.md) — reference implementation.
- [HIL-SERL paper](../../sources/hil-serl-paper.md) — the mature recipe.
- [AutoSERL paper](../../sources/autoserl-paper.md) — one-demo automation.
- [`pollen-robotics/microduck` — the onboard runtime](../../sources/microduck-runtime-repo.md) — The mechanism behind the reset-automation claim: `VelStand` trains walking and fall recovery in one policy, and a separate rate-based detector (`ġ = −ω × g`) goes limp ~0.3 s ahead of the fall so the stand-up starts from a still robot.
- [Larchenko — LeHome deep dive, Part 1](../../sources/larchenko-lehome-part1-rl-for-vlas.md) — the asynchronous Hub-mediated train/rollout/teleop loop; curriculum on success rate; success and semi-success replay.
- [Learning to Fold — tech report](../../sources/larchenko-learning-to-fold-tech-report.md) — DAgger proximity weighting as a stand-in advantage; the three-pedal leader/follower rig; recovery came only from human interventions, and only on the real robot.
- [Robot Self-Improvement via Human-Video Dynamics Models](../../sources/robot-self-improvement-human-video-dynamics-paper.md) — advantage-conditioned extraction (CFGRL / RECAP form) with no online human corrections; the gain over RECAP-without-interventions on π0.5 is +20 points and comes entirely from repairing failed states rather than down-weighting them.
- [Physical Atari paper](../../sources/physical-atari-paper.md) — long unattended learning on cheap hardware; policies differ between identical robots.
- [NVIDIA — The Machines that Make the Machines (GB300)](../../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) — SPARR: sim RL base policy plus a real-world force-torque residual.
- [FlowDPG paper](../../sources/flowdpg-paper.md) — offline-to-online critic-gradient RL on a flow-matching policy, real dual-arm Franka (AirPods, 64% → 92%) and YAM (eggs, rubric 64.2% → 85.8% offline); dense stage-aware learned reward; terminal-only reward falls below BC.
