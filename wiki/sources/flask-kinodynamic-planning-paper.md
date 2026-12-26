---
title: "Ultrafast Sampling-based Kinodynamic Planning via Differential Flatness (FLASK)"
type: source
url: https://arxiv.org/abs/2603.16059
local_path: raw/FLASK_UltrafastKinodynamicPlanning_2603.16059v4.pdf
sha256: 0f693245d6c8284860fc410abb42bc532d47d0a8037281ec37c10fb5fa261ba2
project_page: https://kavrakilab.org/flask/
author: "Thai Duong, Clayton W. Ramsey, Zachary Kingston, Wil Thomason, Lydia E. Kavraki (Rice University)"
published: 2026-03-17
ingested: 2026-12-25
venue: "arXiv 2603.16059 (v4, 2026-09-17); published in IEEE Transactions on Robotics 42, 4021–4040 (2026)"
format: pdf
tags: [motion-planning, kinodynamic-planning, differential-flatness, sampling-based-planning, simd, vamp, rrt-connect, sst, franka-panda, ur5, quadrotor, cpu, rice, kavraki-lab]
---

# Ultrafast Sampling-based Kinodynamic Planning via Differential Flatness (FLASK)

## Summary

FLASK plans **time-parameterized, collision-checked trajectories** in microseconds to milliseconds on a CPU, where its predecessor VAMP plans only geometric paths. The obstacle to doing this before was the two-point boundary value problem (BVP): connecting two robot states under nonlinear dynamics has no closed form in general, so planners either sampled controls and integrated forward (slow, wandering) or approximated. For **differentially flat** systems the problem can be moved into a space where the dynamics are linear and the connection is a polynomial. A polynomial can be evaluated at any time directly, so many states along it can be collision-checked at once with **SIMD** (single instruction, multiple data) instructions. The paper supplies the two subroutines (extend, collision-check) that turn a geometric sampling-based planner into a kinodynamic one, with proofs of probabilistic exhaustivity and an outline of asymptotic optimality.

## How it works

1. **Flat outputs.** A system is differentially flat if its state and controls are functions of some outputs `y` and their derivatives (Def. 1). Fully actuated arm: `y = q`, the joint angles. Unicycle: `y` = position. Quadrotor: `y` = position and yaw.
2. **Linear dynamics.** The flat state `z = (y, ẏ, …)` obeys `ż = Az + Bw`, with `w` a high-order derivative of `y`.
3. **Closed-form connection.** Minimizing control effort plus `ρ` × duration between two flat states gives a polynomial. For the acceleration-controlled case it is a cubic, and the best duration is a root of a quartic (Eq. 28).
4. **Vectorized check.** Sampled states along the polynomial are mapped back to the robot's state and checked in batches (8 at a time with AVX2) for collision and for state and control limits. A path that breaks a limit is **rejected, not repaired**.
5. **Shortcutting** (Alg. 4) uses the same connection.

## Results

All CPU results are on an Intel i7-6900K; Kino-PAX ran on an RTX 4070.

**Low-DoF systems (DynoBench, Table I): planning time in ms**

| Problem | FLASK-RRTConnect | iDb-A* | SST* (OMPL) | Kino-PAX (GPU) |
|---|---|---|---|---|
| Unicycle, bugtrap | 6.0 | 375 | 126 | **5.8** |
| Unicycle, wall | **0.6** | 77 | 67 | 2.6 |
| 2D quadrotor, bugtrap | **2.7** | 10,746 | 28,667 | 19.7 |
| 2D quadrotor, hole | **0.4** | 353 | 17,602 | 124.9 |
| 3D quadrotor, block | **0.9** | 4,573 | 46,289 | 21.4 |
| 3D quadrotor, window | **0.5** | 2,667 | 45,798 | 178.6 |

For iDb-A* and SST*, which keep improving a solution, the time is to the *first* solution.

**The ablation separates the two ingredients.** On the 3D "block" problem, vectorized checking without the BVP connection takes 4,752 ms; adding the BVP only as a shortcut to the goal takes 1.4 ms. The closed-form connection does most of the work there, not SIMD alone.

**7-DoF Franka Panda, simulated (MotionBenchMaker, 7 environments × 100 problems, Table II)**

| Overall | FLASK-RRTConnect | VAMP path + TOPP-RA timing |
|---|---|---|
| Median planning time | **0.24 ms** | 4.19 ms |
| Mean | **3.49 ms** | 4.43 ms |
| 95th percentile | 14.65 ms | **7.16 ms** |
| Mean trajectory length | 6.50 rad | **5.26 rad** |
| Trajectories in collision | **0** | 33% |

**Real UR5, overhead RealSense camera.** Planning about 90 µs plus about 40 µs for simplification, 0.13 ms in total, in a pick, place and reset loop with a foam obstacle moved by hand. In a separate narrow-passage task, the FLASK trajectory was tracked cleanly, while a VAMP geometric path played at constant speed overshot and hit boxes.

## Reading the numbers

- **The collision result is the practical finding.** Retiming a collision-free path with TOPP-RA, a common recipe, produced a colliding trajectory in about a third of these problems, because the retiming step does not check collisions.
- **The mean and the tail tell different stories from the median.** FLASK is slower on average in 2 of 7 environments: *cage* (12.96 vs 5.81 ms) and *bookshelf small* (7.80 vs 4.11 ms). Its 95th percentile there is about 40 ms, and it is worse than the baseline overall. For a replanning loop, the tail is the number to budget for.
- **90 µs is one real scene**, not a benchmark average.
- **"Within 10–20% of the shortest length"** does not hold everywhere: on the unicycle wall problem Table I gives 4.82 m against 3.89 m, 24% longer.
- **No comparison with cuRobo or GCS.** Both are discussed in related work only, and the authors' later [Viewpoint](kinodynamic-planning-viewpoint-science-robotics.md) says a comprehensive comparison is still needed. The conclusion's claim to outperform "optimization-based" planners rests on iDb-A*.

> [!warning] "Dynamically feasible" is only as strong as the limits checked
> For a fully actuated arm, flatness is nearly free: any twice-differentiable joint trajectory corresponds to *some* torque. What makes it executable is the actuator limits. The method can check torque limits, but the paper does not state which velocity, acceleration or torque limits were used in the Franka and UR5 experiments, and it reports no torque data. This is a reading of the paper, not a claim it makes.

## Limits

- Differentially flat systems only. The arm example assumes full actuation, and contact is not treated.
- Collision checks are sampled along the path. The authors name the failure: "tunneling effects with thin obstacles". Continuous-time checking is left for future work. "Collision-free" means up to the sampling resolution.
- No task constraints that confine motion to a manifold, such as keeping a cup upright or two arms holding one object ([Viewpoint](kinodynamic-planning-viewpoint-science-robotics.md), opportunity 5).
- Obstacles and robots are modelled as spheres in the experiments.
- The hardware section reports demonstrations and one tracking comparison, with no trial counts or success rate.
- The code is not yet out: the project page says it "will be released with the OMPL motion planning library" (read 2026-12-25).

## Entities mentioned

- [Lydia Kavraki](../entities/lydia-kavraki.md) — senior author.
- [VAMP](../entities/vamp.md), [cuRobo](../entities/curobo.md).
- Thai Duong, Clayton Ramsey, Zachary Kingston, Wil Thomason; OMPL, Kino-PAX — no entity pages.

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md) — the kinodynamic member of the VAMP line.
- [Optimal control](../concepts/robotics/optimal-control.md) — the connection is a linear-quadratic minimum-time problem.
- [Graphs of convex sets](../concepts/robotics/graphs-of-convex-sets.md) — cited as avoiding local minima at the cost of "expensive precomputation".

## Related sources

- [Science Robotics Viewpoint](kinodynamic-planning-viewpoint-science-robotics.md) — the authors' follow-up research agenda; [Rice News](rice-news-kinodynamic-planning-viewpoint.md) is the press account.
- [Think Fast and Far — ROP-RAS3](think-fast-and-far-rop-ras3-paper.md) — uses VAMP, the geometric predecessor, inside a POMDP solver.

## Open questions

- What limits were enforced on the arms, and how does planning time change when torque limits bind?
- How does it compare with cuRobo on the same problems, counting total time to an executable trajectory?
- Does it run at useful rates on an Arm edge board? The paper tests only a desktop x86 CPU. Its geometric predecessor does run on one ([VAMP](vamp-motions-in-microseconds-paper.md): 0.29 ms median on an Orange Pi 5B).
