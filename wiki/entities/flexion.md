---
title: Flexion Robotics
type: entity
subtype: company
created: 2026-08-13
updated: 2026-12-13
tags: [flexion, fuse, reflect-v1-5, newton, humanoid, autonomy-stack, sim2real, reinforcement-learning, isaac-lab, zurich, reflect, niantic-spatial]
sources: 5
---

**Flexion Robotics** — Zürich-based company building *"the **autonomy stack** for humanoid robots — from command to control, from manipulation to locomotion, **across any hardware and task**. Leveraging the power of simulation and reinforcement learning, our software scales to the real world with **minimal human involvement**."* Tagline: *"Complex intelligence for simple human tasks."* [flexion.ai](https://flexion.ai/).

## Position — the software layer, deliberately not the robot

Flexion sells **policies and deployment software**, not hardware, and states hardware-agnosticism as a design goal. That places it in a slot this wiki has few entries for: **[Physical Intelligence](physical-intelligence.md)** is the closest (policies as the product), but PI's route is large-scale real teleoperation while Flexion's is **simulation + RL with minimal human involvement** — an explicitly *data-light* bet against the demonstration-collection economics that dominate this wiki's manipulation coverage.

## What is on the record

| Date | Item |
|---|---|
| 2026-12-03 | **[FUSE: A New Post-Training Paradigm for Robot Learning](../sources/flexion-fuse-post-training-blog.md)** — the skill engine; launches **Reflect v1.5** — ingested |
| 2026-07-20 | **[Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids](../sources/niantic-flexion-nvidia-sim2real.md)** — ingested |
| 2026-06-29 | **[Flexion Reflect v1.0](../sources/flexion-reflect-v1.md)** — *"The Path Towards Long-Horizon Autonomous Humanoid Work"* — ingested |
| 2025-11-20 | **[Flexion Reflect v0](../sources/flexion-reflect-v0.md)** — *"Towards Generalizable Robot Autonomy"* — ingested |

Hiring in Zürich, including *"Research Engineer — Generative Humanoid Motion Generation."*

## FUSE and Reflect v1.5 (2026-12)

**FUSE, the Flexion Unified Skill Engine**, is Flexion's pipeline for producing skills by RL in simulation: from a single recording of a person doing a task, the scene is rebuilt in simulation, varied (layout, mass, hinge stiffness, handle, approach angle), practised by "hundreds of thousands of virtual robots" in parallel, deployed zero-shot, and real-world failures are fed back as new variations. **Reflect v1.5** is "the first release of our intelligence model powered by FUSE" ([FUSE](../sources/flexion-fuse-post-training-blog.md)). All of the following are company-reported:

- **Output**: 91 skills in 2026 (51 new, 40 ports to another robot), 44 involving manipulation; about **300 simulated robot-years of practice per day**; more than fifteen platforms (humanoids, mobile manipulators, fixed arms).
- **Real-robot reliability**: eight skills selected by Flexion, 100 trials each, every skill at least 96/100, **98% over 800 trials**.
- **Measured sim-versus-real gap** on tube insertion: a naive simulator predicted 98% and the policy failed every real trial; Flexion's simulation was 12 pp off per pose, 5 pp after one real-to-sim-to-real loop, with real success 85% → 96% (trial counts not given).
- **Compute**: success over representative skills about 26% at 1 GPU-hour, 72% at 10, above 95% at 50. Flexion moved its simulation to **[Newton](newton-physics-engine.md)** and reports training 1.7-4.8× faster than Isaac Lab with PhysX, plus an unnamed learning algorithm with policy updates about twice as fast as rsl_rl.
- **Engineering effort**: share of skills unlocked within three engineer interventions rose from 6% (Q1) to 38% (Q4).
- **Porting**: median port under 10% of the original build time, measured against first builds on a **[Unitree G1](unitree-g1.md)**; a **[Unitree H2](unitree-h2.md)** walked 5 h 54 min after unboxing with 2.7% new code.
- **Lineage claim**: Flexion's founders "helped create" Isaac Gym, Isaac Lab, legged_gym and rsl_rl (founders not named in the post).

This is the step [Reflect v1.0](../sources/flexion-reflect-v1.md) announced: v1.0 ran a teleoperation-trained VLA in its motion layer, called it the hard part, and said the next step was "solving these tasks with RL". FUSE is that RL production line; the post does not say whether the VLA is gone from Reflect v1.5.

## What the Niantic collaboration establishes

In the [Niantic/NVIDIA collaboration](../sources/niantic-flexion-nvidia-sim2real.md), Flexion owns the **sim2real half**: an **RGB-only local-navigation policy** taking camera + proprioception + goal-in-own-frame and emitting a **velocity command**, with a **separate pre-trained locomotion policy** below it converting that to motion. Trained by massively parallel RL inside a Gaussian-splat reconstruction on a single GPU; bridged to reality with **domain randomization plus large-scale offline-trained image encoders** that run both in training and onboard at deployment.

**Results**: zero-shot transfer to a real humanoid in a real office, robust to rearranged furniture; and in simulation at **n=1,024 with matched poses**, RGB-in-3DGS **97.8% vs 93.8%** (easy scene) and **75.0% vs 70.9%** (hard) against a depth baseline — both statistically separating.

> [!warning] "Across any hardware and task" versus a site-specific policy
> The site claims hardware- and task-generality. The ingested demonstration is the opposite kind of thing: a policy **deliberately specialised to one building**, trained inside a digital twin of that building, argued for on the grounds that *"specialization unlocks capability."*
>
> These are reconcilable — the *stack* could be general while each *deployed policy* is site-tuned, which is a coherent product story and arguably the point of making capture cheap. But **the wiki should not read the marketing claim as evidenced by the demonstration**; only the site-specific result is on the record.

> [!note] The bet worth watching
> Almost everything else this wiki tracks in manipulation is **data-bound** — [X-VLA](x-vla.md)'s 1,200 curated cloth-folding episodes, [UME](ume.md)'s 26–157 torque-instrumented demos, [π0](pi-zero.md)'s ~10,000 teleoperation hours. Flexion's stated route is **simulation and RL with minimal human involvement**, which if it holds for manipulation rather than just locomotion and navigation would sidestep the bottleneck the rest of the field is fighting. Until December 2026 the ingested evidence covered navigation only. [FUSE](../sources/flexion-fuse-post-training-blog.md) now claims manipulation too (44 of 91 skills; tube insertion at 96% real; towel folding, ring-on-peg, washing-machine unloading shown in video), but those are company-reported numbers on skills it selected, without trial counts for most of them or any outside replication.

## Related

- [Niantic Spatial](niantic-spatial.md) — supplies the reconstructed training world; [the collaboration](../sources/niantic-flexion-nvidia-sim2real.md)
- [NVIDIA Isaac Lab](nvidia-isaac-lab.md) / [Isaac Sim](nvidia-isaac-sim.md) — the simulator of the Niantic work and Reflect v1.0; [Newton](newton-physics-engine.md) — the physics engine FUSE moved to
- [Real-to-sim-to-real](../concepts/robotics/real-to-sim-to-real.md) — FUSE's loop, with a measured per-pose gap
- [Physical Intelligence](physical-intelligence.md) — the other policies-as-product company, betting on real data instead
- [Sim-to-real transfer](../concepts/learning/sim-to-real-transfer.md) · [Control abstraction levels](../concepts/robotics/control-abstraction-levels.md)

## Open questions

- **Which humanoid?** The Niantic post never names one. [FUSE](../sources/flexion-fuse-post-training-blog.md) names the [Unitree G1](unitree-g1.md) (reference for port times) and the [Unitree H2](unitree-h2.md); the other thirteen or more platforms are unnamed.
- **Real-world success rates**: the Niantic post had none (simulation only). FUSE gives the first (98% over 800 trials on eight selected skills; tube insertion 85% → 96%), all company-reported; how the eight were chosen and the rates for the other 83 skills are not given.
- **What Reflect v1.5 contains** beyond being "powered by FUSE", and whether v1.0's VLA layer remains.
- **Funding, size, founding** — not established by anything read here.

## Mentioned in

- [FUSE: A New Post-Training Paradigm for Robot Learning](../sources/flexion-fuse-post-training-blog.md) — primary; the skill engine, Reflect v1.5, real-robot and porting numbers.
- [Flexion Reflect v1.0](../sources/flexion-reflect-v1.md) · [Flexion Reflect v0](../sources/flexion-reflect-v0.md) — primaries for the Reflect architecture.

- [Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids](../sources/niantic-flexion-nvidia-sim2real.md)
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md) — Isaac Lab + Newton to scale **Reflect**, Flexion's reasoning + whole-body model.
