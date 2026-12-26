---
title: "cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation"
type: source
url: https://arxiv.org/abs/2310.17274
local_path: raw/cuRobo_TechnicalReport_2310.17274v2.pdf
sha256: cffeaf2d4e7a396f0d0ae99b2213688f19a24f756cccb828bd16fca223abc561
project_page: https://curobo.org
code: https://github.com/NVlabs/curobo
author: "Balakumar Sundaralingam, Siva Kumar Sastry Hari, Adam Fishman, Caelan Garrett, Karl Van Wyk, Valts Blukis, Alexander Millane, Helen Oleynikova, Ankur Handa, Fabio Ramos, Nathan Ratliff, Dieter Fox (NVIDIA)"
published: 2023-10-26
ingested: 2026-12-25
venue: "Technical report, arXiv 2310.17274 (v2, 2023-11-03); extends the ICRA 2023 paper, pp. 8112–8119"
license: CC BY-NC-ND 4.0
format: pdf
tags: [curobo, motion-planning, trajectory-optimization, inverse-kinematics, collision-checking, gpu, cuda, l-bfgs, minimum-jerk, nvblox, jetson-agx-orin, franka-panda, ur5e, ur10, nvidia]
---

# cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation

## Summary

[cuRobo](../entities/curobo.md) treats arm motion as one optimization problem and solves many copies in parallel on a GPU. It finds collision-free joint goals (inverse kinematics), seeds a batch of trajectories, improves them with a few random-sampling steps and then L-BFGS, and picks the best. The output is a **smooth, timed trajectory** that respects velocity, acceleration and jerk limits. Planning averages **50 ms** on an RTX 4090 and 0.22 s on a Jetson AGX Orin, against 2.95 s and 6.13 s for the CPU baseline Tesseract. This is the longer 2023 technical report. The library has since moved to a second version, which the report does not cover.

## Key claims

- **Planning time** (2,600 Franka Panda problems; seconds):

| Platform | cuRobo mean | cuRobo 98% | Tesseract mean | Tesseract 98% |
|---|---|---|---|---|
| RTX 4090 + Ryzen 9 7950X | **0.05** | 0.26 | 2.95 | 22 |
| [Jetson AGX Orin](../entities/jetson-agx-orin.md) 64GB, 60 W | **0.22** | 1.34 | 6.13 | 32.3 |
| Jetson AGX Orin 64GB, 15 W | **0.48** | 3.3 | 10.3 | 44.7 |

- **Success: 99.8%** (5 failures) against 98.5% for Tesseract, with retries allowed for up to 60 s. **A single attempt succeeds about 85% of the time.** The five failures were infeasible under cuRobo's box approximation of the obstacles.
- **Smoother motion.** Peak jerk averages 4× lower than Tesseract and 12× lower than Tesseract with time-optimal retiming. The retimed baseline is about 0.3 s faster to execute.
- **Inverse kinematics pays off in batches.** At 1,000 poses it solves 37,134 per second, 23× TracIK, or 7,611 per second with collision checking. **For one pose TracIK is faster**, 0.9 ms against 2.7 ms.
- **A success threshold exists.** A trajectory counts as solved within 5 mm and 5% orientation error, collision-free and inside joint limits. Pose error is a cost to be minimized, not a hard constraint.
- **Its own graph planner** averages 20 ms, 101× faster than OMPL's RRT-Connect inside Tesseract. Seeding with it raises single-attempt success to about 96% and roughly doubles planning time.
- **Parallel seeds are cheap on a big GPU, not on a small one.** Going from 4 to 48 seeds adds 8 ms on the RTX 4090, 158 ms on the Orin at full power and 417 ms at 15 W.
- **Low jerk helps tracking.** On a UR10, mean joint error fell from 0.00250 to 0.00133 rad when jerk was minimized; on a UR5e from 0.00117 to 0.00085 rad. These runs planned on an AGX Orin in about 100 ms, 35 motions per robot.
- **Transfers by configuration.** The same optimizer settings were used on a UR10e, a Kinova Jaco and a simulated pair of UR10e arms. Each robot needed its own collision spheres and rest pose.

## Limits

The authors list these:

- **Starts from rest.** It plans whole motions and is not a reactive controller. Slow cases (98th percentile) rule out a fixed solve rate.
- **Assumes the world is fully known.** Partial views are not handled.
- **Path constraints untested.** Holding a cup level is possible by adding a cost and "showed promise", without rigorous evaluation.
- **No contact or robot dynamics.** Limits apply to position derivatives, not torque.
- **Constraints are penalties.** Collision and joint limits carry large weights rather than hard guarantees.

Also worth knowing when reading the numbers:

- The benchmark used box-shaped obstacles. Mesh and depth-camera collision checking were not benchmarked.
- Seed counts and time steps were tuned per scene.
- Tesseract is the only full-pipeline baseline, and the authors relaxed its collision margins to get it to solve many problems.
- The dataset is described as 800 + 1,800 problems in the main text and 800 + 1,600 in the appendix; the totals match the first.
- GPU memory use is not reported.

## Entities mentioned

- [cuRobo](../entities/curobo.md) · [NVIDIA](../entities/nvidia.md) · [Jetson AGX Orin](../entities/jetson-agx-orin.md) · [nvblox](../entities/nvblox.md) · [Kinova Jaco](../entities/kinova-jaco.md)

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md) — the optimization family, run in parallel.
- [Optimal control](../concepts/robotics/optimal-control.md) — trajectory optimization with soft constraints.

## Related sources

- [VAMP](vamp-motions-in-microseconds-paper.md) — CPU geometric planning. The report cites its 0.1 ms mean and leaves a comparison to future work.
- [FLASK](flask-kinodynamic-planning-paper.md) — timed trajectories on a CPU; also does not compare with cuRobo.
- [GraspGen-X](graspgenx-paper.md) and [RoboTwin 2.0](robotwin2-paper.md) — systems built on cuRobo.

## Open questions

- How do VAMP plus retiming, FLASK and cuRobo compare on the same problems, measured to an executable trajectory?
- What changed in version 2, and does it lift the start-from-rest limit?
- How much GPU memory does it take beside a policy on a Jetson?
