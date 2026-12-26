---
title: Motion planning (classical)
type: concept
created: 2026-07-04
updated: 2026-12-25
sources: 22
tags: [motion-planning, sampling-based, rrt, prm, trajectory-optimization, search, ompl, explicit-model, graphs-of-convex-sets, convex-optimization]
---

**Motion planning** — computing a safe (collision-free) nominal path or trajectory to a goal, given an **explicit model** of the world (geometry + dynamics) under full observability. The mature, deployed core of classical robotics: industrial-arm collision-free planning is "reliably addressed today at high speeds," and mobile navigation in semi-structured domains is reliable ([Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) §4).

## The three classical families ([Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) §2.1)

1. **Search-based** — discretize, then UCS/Dijkstra/A*. Optimal on the discrete representation given admissible/consistent heuristics; suffers the curse of dimensionality. Used for autonomous vehicles and single/dual-arm planning; D* Lite for replanning.
2. **Sampling-based motion planners (SBMPs)** — **PRM** (multi-query roadmaps) and **RRT** (single-query trees; no steering function needed, so handles dynamical systems). Base versions are provably suboptimal; **PRM\*/RRT\*** are asymptotically optimal, with recent planners extending asymptotic optimality to kinodynamic problems. Reference implementations in **OMPL**.
3. **Optimization-based** — CHOMP (covariant gradient descent), TrajOpt (sequential convex optimization), KOMO (k-order Markov sparse NLP), factor graphs (STEAP), **[Graphs of Convex Sets](graphs-of-convex-sets.md)** (GCS — convex free-space regions bridging optimization and SBMPs). Fast, high-quality when they work; local minima on non-convex problems.

Plus a fourth, growing family: **ML-for-planning** — learned sampling distributions, collision predictors, distance metrics, infeasibility proofs; Neural Motion Planning approximates a planner with an encoder + planning network trained from simulator data.

> [!warning] The "local minima" summary of family 3 does not survive contact with GCS
> That clause is [Bekris et al.](../../sources/state-of-robot-motion-generation-2024.md)'s, and it is right for CHOMP / TrajOpt / KOMO — all of which locally optimize a nonconvex program. It is **wrong for [GCS](graphs-of-convex-sets.md)**, which the survey lists in the same breath. GCS solves a *single convex program plus a cheap rounding* and, on the [primary source](../../sources/gcs-motion-planning-paper.md)'s benchmarks, returns the **global** optimum on essentially every instance — 95% of 100 random quadrotor problems within 1% of optimal, worst case 2.9%, and all five 7-DoF arm tasks exactly optimal — while **certifying its own optimality gap per query at no extra cost**.
>
> The honest replacement for "local minima" is **"restricted problem class"**: GCS needs the free space handed to it as a union of convex sets, and cannot express dynamics, task-space constraints, or contact. The tradeoff moved from *reliability* to *modelling power* — a different criticism, and a much better one to be making.

### GCS in production

The optimization-based family is no longer only a benchmark story. **[Dexai Robotics](../../entities/dexai-robotics.md) replaced a tuned PRM with GCS in shipping food-assembly robots** ([Tedrake seminar 2024](../../sources/tedrake-gcs-foundation-models-talk.md); [ARM Institute](../../sources/arm-institute-gcs-dexai-project.md)) — a sampling-based incumbent displaced by an optimization-based planner in a system where cycle time is revenue.

Read the regime, not just the headline: fixed workcell, precompute the decomposition once, thousands of queries a day, free-space transit only. That is the *multi-query* column of the taxonomy above, which is exactly where PRM was supposed to be unbeatable. For the mobile-manipulator case Tedrake expects the opposite answer — *"very fast, very approximate covers that can come directly from perception,"* with optimality traded away.

Two related gaps this closes on the page: **the hand-seeded IRIS regions** are now generated automatically by an approximate **minimum clique cover on a visibility graph** (a clique of mutually visible samples ≈ a convex region), and the "no task-space constraints / no contact" limits have research answers (regions built on manifolds via analytical IK; SDP-relaxation spectrahedra as GCS vertices). See [graphs of convex sets](graphs-of-convex-sets.md).

### GCS vs. the sampling-based family it generalizes

The GCS authors' own framing is that their planner **is a PRM whose samples have been inflated into regions**: *"each collision-free sample is expanded to a collision-free convex region, that is inflated as much as the obstacles allow; reducing in this way a dense roadmap to a compact GCS."* On a 7-DoF KUKA iiwa, **8 IRIS regions replaced a 15,000-sample roadmap** and won every task on trajectory length *and* runtime — including against PRM-with-shortcutting, the version practitioners actually deploy ([Marcucci et al. 2022](../../sources/gcs-motion-planning-paper.md) §7.4).

Two structural differences behind that, both worth keeping:

- **Collision-freeness is continuous, not sampled.** SBMPs check collision at finitely many points along an edge; GCS constrains the trajectory to lie in the safe regions *for all* `t`, via the Bézier convex-hull property.
- **The cost of the decomposition is human.** IRIS seed poses in the paper were placed **manually by inverse kinematics**; roadmap construction is automatic. The 53 s region build vs. 16 min roadmap build understates the asymmetry, because only one of them needed a person.

## Planning with dynamics (kinodynamic planning)

A geometric path says where to go, not whether the robot can follow it at speed. The usual recipe is to plan a path and then assign timing. In the [FLASK paper](../../sources/flask-kinodynamic-planning-paper.md)'s simulated Franka benchmark, that recipe (a VAMP path timed by TOPP-RA) left **33% of trajectories in collision**, because the timing step does not check obstacles.

Planning with dynamics directly was slow because joining two states means solving a boundary value problem. **FLASK** solves it in closed form for *differentially flat* robots, whose state and controls can be computed from a few outputs and their derivatives. Joint angles serve for a fully actuated arm; position and yaw for a quadrotor. The joining path is a polynomial, which vectorized collision checking handles in batches on a CPU. Franka median **0.24 ms**, mean 3.49 ms, 95th percentile 14.65 ms; about 0.13 ms per plan in one real UR5 scene.

Limits: flat systems only, no contact, and collision checks at sampled points, so thin obstacles can be missed. The paper does not state the actuator limits used on the arms, and does not compare with cuRobo or GCS. The authors' [Science Robotics Viewpoint](../../sources/kinodynamic-planning-viewpoint-science-robotics.md) adds that the method does not yet handle manifold constraints (a cup kept upright, two arms on one object), that completeness and optimality still need rigorous analysis, and that a broad comparison with other planners is missing. Its GPU, roadmap, edge-device and learned-dynamics directions are proposals, not results.

## Fast planners compared

| Planner | Hardware | Output | Panda time | World model |
|---|---|---|---|---|
| [VAMP](../../entities/vamp.md) | one CPU core | untimed path | mean 0.10 ms, plus 0.12 ms to simplify | known shapes |
| VAMP on an Orange Pi 5B | Arm board, up to 7 W | untimed path | mean 0.70 ms, plus 1.03 ms to simplify | known shapes |
| [VAMP with CAPT](../../sources/capt-collision-affording-point-trees-paper.md) | one CPU core | untimed path | mean 7.4 ms from point cloud to path | depth camera |
| [FLASK](../../sources/flask-kinodynamic-planning-paper.md) | CPU | timed trajectory | mean 3.49 ms, median 0.24 ms | known shapes |
| [cuRobo](../../entities/curobo.md) | RTX 4090 | timed, low-jerk trajectory | mean 50 ms | boxes in the benchmark; meshes or depth supported |
| cuRobo on a Jetson AGX Orin | 60 W | timed, low-jerk trajectory | mean 220 ms | as above |

> [!warning] Not a ranking
> The rows come from separate papers, with different problem sets, outputs and success rules. No ingested source runs VAMP, FLASK and cuRobo on the same problems.

What the table does show is that search time is no longer the obstacle for a single arm. With a depth camera, thinning the cloud and building the tree take about 7 ms and planning 0.2 ms. The open problems are elsewhere: space the camera cannot see (CAPT treats it as free, cuRobo assumes it is known), contact, and task constraints.

## Planning under task constraints

Carrying a full cup, opening a drawer or lifting a tray with two arms confines the robot to a thin surface in its configuration space. Random samples miss that surface and straight lines leave it. The [Kingston, Moll & Kavraki survey](../../sources/kingston-2018-constrained-motion-planning.md) names five remedies: loosen the constraint, project samples back onto the surface, step along its tangent, build a map of flat patches, or change coordinates so every point is valid. In 2018 there was no consensus on which suits what.

The fast planners above largely leave this out. VAMP and CAPT do not treat it, FLASK's authors list it as future work, and cuRobo reports a preliminary trial with a cost term.

## Relation to the learned stack

- The wiki's learned-policy line ([Diffusion Policy](../../entities/diffusion-policy.md), [VLA models](../learning/vla-models.md)) *replaces* explicit planning with implicit models — strongest exactly where explicit models fail (contact-rich manipulation, clutter), weakest on guarantees and out-of-distribution setups ([Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) §4).
- Learned-world-model planning ([LeWM](../../entities/leworldmodel.md), [DINO-WM](../../entities/dino-wm.md), [TD-MPC](../../entities/td-mpc.md)) is the hybrid: sampling-based optimization (CEM/MPPI — SBMP cousins in action space) over a *learned* dynamics model instead of an explicit one.
- Bekris et al.'s recommendation 1 — use explicit-model planners in simulation as **demonstrators** for data-driven policies — is already standard practice in the wiki's corpus ([MimicGen](../../entities/mimicgen.md)/DexMimicGen trajectory generation for [GR00T N1](../../sources/groot-n1-paper.md); [ManiSkill-HAB](../../sources/maniskill-hab-paper.md)-style scripted demos).

## Key references

- [The State of Robot Motion Generation (Bekris et al. 2024)](../../sources/state-of-robot-motion-generation-2024.md) — the organizing survey for this page.
- [Motion Planning around Obstacles with Convex Optimization (Marcucci, Petersen, von Wrangel & Tedrake 2022 / Science Robotics 2023)](../../sources/gcs-motion-planning-paper.md) — the optimization-based family's strongest result and the page's first primary *method* source.
- [FLASK (Duong et al. 2026)](../../sources/flask-kinodynamic-planning-paper.md) — kinodynamic sampling-based planning via differential flatness and SIMD; primary source.
- [VAMP](../../sources/vamp-motions-in-microseconds-paper.md) and [CAPT](../../sources/capt-collision-affording-point-trees-paper.md) — vectorized planning on a CPU, from known shapes and from point clouds.
- [cuRobo technical report](../../sources/curobo-technical-report.md) — GPU trajectory optimization.
- [Kingston, Moll & Kavraki 2018](../../sources/kingston-2018-constrained-motion-planning.md) — survey of planning under constraints.
- [Kavraki](../../entities/lydia-kavraki.md) et al. 1996 (PRM), LaValle 1998 (RRT), Karaman & Frazzoli 2011 (PRM*/RRT*) — foundational papers, not in `raw/`.
- [MoveIt](../../entities/moveit.md) — the ROS-ecosystem motion-planning framework (OMPL-backed) the wiki already tracks on the platform side.

## Related concepts

- [6-DOF grasp generation](six-dof-grasp-generation.md) — what supplies a manipulation planner its goal poses. [GraspGen-X](../../sources/graspgenx-paper.md) hands the planner **100 ranked candidates** and lets collision/IK rejection choose, which turns "how good is the best grasp" into "how well are the grasps spread over the object" — a planner-side framing of grasp quality this wiki had not carried before.
- [Graphs of convex sets (GCS)](graphs-of-convex-sets.md) — the optimization framework under the family-3 result above; also the wiki's clearest instance of a planner that certifies its own suboptimality.
- [Task and motion planning](task-and-motion-planning.md) — the long-horizon layer above single-query motion planning.
- [Optimal control](optimal-control.md) — trajectory optimization is the shared machinery; MPC is the feedback form.
- [World model](../world-models/world-model.md) — planning over learned rather than explicit models.
- [Imitation learning](../learning/imitation-learning.md) — the implicit-model alternative.

## Mentioned in

- [VAMP (Thomason et al. 2024)](../../sources/vamp-motions-in-microseconds-paper.md) — vectorized planning on one CPU core; Arm-board timings.
- [CAPT (Ramsey et al. 2024)](../../sources/capt-collision-affording-point-trees-paper.md) — the same planner fed by a depth camera; unseen space is treated as free.
- [cuRobo technical report (2023)](../../sources/curobo-technical-report.md) — GPU trajectory optimization; about 85% success on a single attempt.
- [Kingston, Moll & Kavraki 2018](../../sources/kingston-2018-constrained-motion-planning.md) — the five families of constrained planning.
- [The State of Robot Motion Generation (Bekris et al. 2024)](../../sources/state-of-robot-motion-generation-2024.md)
- [Motion Planning around Obstacles with Convex Optimization (GCS)](../../sources/gcs-motion-planning-paper.md) — the family-3 primary source; PRM comparison, maze binary-count argument, 14-DoF dual-arm scaling.
- [Planning with Graphs of Convex Sets (in the age of foundation models)](../../sources/tedrake-gcs-foundation-models-talk.md) — GCS displacing PRM in production; automatic region generation; the roadmap-as-design-complaint framing.
- [Kober, Bagnell & Peters 2013](../../sources/kober-rl-robotics-survey-2013.md) — hierarchical decomposition and operational-space reductions as dimensionality-curse mitigations.
- [Think Fast and Far — ROP-RAS3](../../sources/think-fast-and-far-rop-ras3-paper.md) — **VAMP** (Thomason, Kingston & Kavraki 2024), SIMD-vectorised sampling-based planning at *"kilohertz rates — tens of thousands of plans per second,"* used not as the planner but as an online macro-action generator inside a POMDP solver; robot-specific vector code compiled from a URDF.
- [FLASK](../../sources/flask-kinodynamic-planning-paper.md) — dynamics added to the VAMP approach; retimed geometric paths collide in a third of benchmark problems.
- [Science Robotics Viewpoint (Duong & Kavraki 2026)](../../sources/kinodynamic-planning-viewpoint-science-robotics.md) — seven opportunities, and the gaps they imply.
- [Rice News on the Science Robotics Viewpoint](../../sources/rice-news-kinodynamic-planning-viewpoint.md) — press account.
- [Khatib 1987 — the operational space formulation](../../sources/khatib-1987-operational-space-formulation.md) — names artificial potential fields as the collision-avoidance companion of the task-space controller; the potential-field paper itself is not ingested.
