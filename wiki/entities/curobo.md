---
title: CuRobo
type: entity
subtype: software-framework
created: 2026-08-13
updated: 2026-12-25
sources: 12
tags: [curobo, motion-planning, gpu, cuda, nvidia, inverse-kinematics, collision-checking, robotwin, trajectory-optimization]
---

**CuRobo** — NVIDIA's **CUDA-accelerated robot library**: GPU-parallel inverse kinematics, collision checking, and trajectory optimization, fast enough to run motion planning inside a data-generation or control loop rather than offline. [NVlabs/curobo](https://github.com/NVlabs/curobo) — **1,769★ / 329 forks**, Apache-2.0, Python, created Oct 2023.

## Performance, from the primary

All figures are NVIDIA's, from the [2023 technical report](../sources/curobo-technical-report.md). They describe version 1; no source on version 2's performance is ingested.

| Measure | Result |
|---|---|
| Full motion planning, RTX 4090 | mean 50 ms, 98th percentile 0.26 s |
| Full motion planning, [Jetson AGX Orin](jetson-agx-orin.md) | mean 0.22 s at 60 W, 0.48 s at 15 W |
| Success, Franka Panda, 2,600 problems | 99.8% with retries; about 85% on a single attempt |
| Inverse kinematics, 1,000 poses at once | 37,134 per second; 7,611 with collision checks |
| Inverse kinematics, one pose | 2.7 ms, slower than TracIK's 0.9 ms |

It starts from rest, assumes a fully known world, and treats collision and joint limits as heavy penalties rather than guarantees. Keeping a cup level was tried but not evaluated. [VAMP](vamp.md) is the CPU alternative: far quicker, but its paths carry no timing.

## Why it matters in this wiki

**It is the planner underneath [RoboTwin 2.0](robotwin.md)'s data generator**, and therefore underneath the wiki's sharpest cross-embodiment finding. Configuring a new embodiment in RoboTwin is *mostly* configuring CuRobo ([source](../sources/robotwin2-paper.md), [docs](https://robotwin-platform.github.io/doc/usage/new-embodiment.html)): a `curobo_tmp.yml` naming `base_link`, `ee_link`, `cspace/joint_names`, a `retract_config`, and hand-authored **collision spheres**.

> [!warning] CuRobo solves IK as optimization — which matters for kinematically deficient arms
> This is the detail flagged in the [5-DoF experiment plan](../syntheses/projects/five-dof-arms-in-robotwin.md). Against a full SE(3) pose target, a **5-DoF arm has no exact solution**. Pose error is a cost to be minimized, so the optimizer settles on a **best-effort pose with residual orientation error**. The solver does judge success against a tolerance (the [technical report](../sources/curobo-technical-report.md) uses 5 mm and 5% orientation error), so such an arm shows up as failures that look like any other. The report tests no 5-DoF arm. Anyone running it on such an arm must **log the residual explicitly**, or near-misses get silently counted as planning failures and the informative signal is lost.
>
> This is also the mechanism behind RoboTwin's headline DoF result: grasp-candidate augmentation works by giving the optimizer *more reachable targets to choose from*, which is worth **+22.7 pts** on a 6-DoF Piper and **−0.1** on a 7-DoF Franka that never needed the help.

## As the embodiment-agnostic half of a pick-and-place stack

[GraspGen-X](../sources/graspgenx-paper.md) uses CuRobo (with nvblox, on a Jetson) as the planner behind its real UR10 experiments, and builds its whole argument on what CuRobo *is*: **model-based, so moving it to a new robot is a one-time config file**. That is precisely the property the grasp model lacks, which is why the paper calls grasp generation *"the least transferable component in cross-embodiment settings."* The grasp generator hands CuRobo its **top-100 ranked poses**; CuRobo rejects those in collision or without an IK solution.

This inverts the usual reading of the [5-DoF warning](../syntheses/projects/five-dof-arms-in-robotwin.md) above. There, CuRobo's best-effort IK silently absorbs deficiency into residual error. Here, IK rejection is the **selection mechanism** — and GraspGen-X's clutter result (85.7% isolated → 71.4% on a shelf) is attributed not to worse grasps but to the planner rejecting most of them, making **spatial coverage** of the candidate set the binding constraint. On a 5-DoF arm the rejection rate rises everywhere, not just in clutter.

## Related

- [RoboTwin 2.0](robotwin.md) — the data generator built on it · [RoboTwin 2.0 paper](../sources/robotwin2-paper.md)
- [5-DoF arms in RoboTwin](../syntheses/projects/five-dof-arms-in-robotwin.md) — where its IK behavior becomes the experiment
- [Drake](drake.md) — the model-based alternative; optimization-first but CPU/structure-oriented rather than GPU-parallel
- [Motion planning](../concepts/robotics/motion-planning.md) · [Optimal control](../concepts/robotics/optimal-control.md) · [6-DOF grasp generation](../concepts/robotics/six-dof-grasp-generation.md)

## Open questions

- **GPU memory** is not reported in the technical report. How much does it take beside a policy on a Jetson?
- **What changed in version 2**, and does it still need to start from rest?
- How does it compare with [VAMP](vamp.md) plus retiming, or with [FLASK](../sources/flask-kinodynamic-planning-paper.md), on the same problems?
- How does it behave on **redundant** arms (7-DoF) versus **deficient** ones (5-DoF)? The RoboTwin result implies the answer indirectly and nobody has measured it directly.

## Mentioned in

- [cuRobo technical report (2023)](../sources/curobo-technical-report.md) — the primary source: method, timings and limits.
- [VAMP (Thomason et al. 2024)](../sources/vamp-motions-in-microseconds-paper.md) — CPU counterpart.
- [CAPT (Ramsey et al. 2024)](../sources/capt-collision-affording-point-trees-paper.md) — depth-camera counterpart.
- [GraspGen-X: Cross-Embodiment 6-DOF Diffusion-based Grasping](../sources/graspgenx-paper.md)
- [RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation (Chen et al., Jun 2025)](../sources/robotwin2-paper.md)
- [allenai/agentic_robotics](../sources/allenai-agentic-robotics-github.md) — cuRobo v2 plans ToyBlocks's scripted ("oracle") vecgen skills behind the MCP tools.
- [allenai/ToyBlocks](../sources/allenai-toyblocks-github.md) — cuRobo v2 (NVRTC-compiled, no CUDA toolkit) as a batched IK/trajectory-optimization solver pool with per-environment collision worlds inside ToyBlocks's vecgen engine.
- [NVIDIA — The Machines that Make the Machines (GB300)](../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) — run as a containerised motion-planning service in the GB300 stack.
