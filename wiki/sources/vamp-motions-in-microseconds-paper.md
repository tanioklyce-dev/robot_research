---
title: "Motions in Microseconds via Vectorized Sampling-Based Planning (VAMP)"
type: source
url: https://arxiv.org/abs/2309.14545
local_path: raw/VAMP_MotionsInMicroseconds_2309.14545v2.pdf
sha256: 5b17cc8987f44866bc85fc85d41b055c9589139e8039696ddfcf3c15a00e2fb0
code: https://github.com/KavrakiLab/vamp
author: "Wil Thomason, Zachary Kingston, Lydia E. Kavraki (Rice University)"
published: 2023-09-25
ingested: 2026-12-25
venue: "ICRA 2024, pp. 8749–8756; arXiv 2309.14545 (v2, 2023-09-28)"
format: pdf
tags: [motion-planning, sampling-based-planning, vamp, simd, avx2, neon, collision-checking, forward-kinematics, rrt-connect, prm, cpu, edge-ai, franka-panda, fetch, baxter, rice, kavraki-lab]
---

# Motions in Microseconds via Vectorized Sampling-Based Planning (VAMP)

## Summary

[VAMP](../entities/vamp.md) finds collision-free paths for a 7-joint Panda arm in **tens of microseconds on one CPU core**, with no GPU and no change to the planning algorithm. Planners such as RRT-Connect spend most of their time on forward kinematics and collision checks. VAMP runs those for several robot configurations at once using the CPU's SIMD (single instruction, multiple data) instructions. A compiler traces a robot's URDF and emits branch-free kinematics code for it. On a desktop the authors report about 500× over PyBullet/OMPL and 100–200× over MoveIt/OMPL. The output is a geometric path with no timing, and the world must be given as known shapes.

## Key claims

- **Check spread-out points first.** A "raked" motion validator tests several configurations spaced along an edge at once, rather than neighbours in order. Collisions show up sooner, so bad edges are rejected early.
- **Interleaved work.** Kinematics and collision checks alternate link by link, with coarse spheres before fine ones, so the check stops as soon as something hits.
- **RRT-Connect planning time** (Table I; milliseconds; simplification is separate):

| Robot | Planner | Mean | Median | 95% | Simplify (mean) | Success |
|---|---|---|---|---|---|---|
| Panda (7 DoF) | PyBullet/OMPL | 58.47 | 21.21 | 224.41 | 121.38 | 99.6% |
| | MoveIt/OMPL | 23.51 | 16.58 | 63.08 | 46.95 | 100% |
| | VAMP, Arm board | 0.70 | 0.29 | 2.73 | 1.03 | 100% |
| | **VAMP, desktop** | **0.10** | **0.04** | **0.43** | 0.12 | 100% |
| Fetch (8 DoF) | MoveIt/OMPL | 788.68 | 243.80 | 3107.80 | 137.14 | 100% |
| | VAMP, Arm board | 28.24 | 5.76 | 116.74 | 3.93 | 99.5% |
| | **VAMP, desktop** | **6.25** | **1.12** | **25.16** | 0.52 | 99.5% |
| Baxter (14 DoF) | MoveIt/OMPL | 668.80 | 362.34 | 2267.35 | 96.81 | 100% |
| | VAMP, Arm board | 32.54 | 13.93 | 104.57 | 9.77 | 100% |
| | **VAMP, desktop** | **6.68** | **2.32** | **22.97** | 1.22 | 100% |

- **It runs on a small Arm board.** The Arm rows are an **Orange Pi 5B** (Cortex-A76 at 2.4 GHz, up to 7 W). The authors put it at 20–50× faster than the baselines running on the desktop.
- **Desktop hardware:** AMD Ryzen 9 7950X, one core, AVX2. AVX-512 was slower in their tests.
- **Roadmaps gain less on hard cases.** With PRM, the Panda median is 0.37 ms and the mean 11.12 ms (99.7% success). Fetch averages 337 ms at 94.7% success.

## Limits

- **Geometric only.** No velocity, acceleration or torque limits. [FLASK](flask-kinodynamic-planning-paper.md) is the later extension to dynamics.
- **Known geometry.** Robots are modelled as spheres and obstacles as primitive shapes. Perception is not in the timings. [CAPT](capt-collision-affording-point-trees-paper.md) adds point clouds.
- Sphere models are generated automatically but were tuned by hand.
- Edges are checked at a fixed resolution, so contact between samples can be missed.
- Evaluation is on a simulated benchmark. No physical robot experiment is reported.

## Entities mentioned

- [VAMP](../entities/vamp.md) — the planner and its library.
- [Lydia Kavraki](../entities/lydia-kavraki.md) — senior author.
- [MoveIt](../entities/moveit.md) — baseline.
- [Rockchip RK3588](../entities/rockchip-rk3588.md) — the chip family of the Arm test board (the paper names the board and its cores, not the chip).

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md) — sampling-based planning with vectorized checks.

## Related sources

- [cuRobo](curobo-technical-report.md) — the GPU counterpart, which cites VAMP's 0.1 ms mean but did not compare, because the code was not yet public.
- [ROP-RAS3](think-fast-and-far-rop-ras3-paper.md) — uses VAMP to generate candidate motions inside a planner for uncertain worlds.

## Open questions

- How does it perform on an Arm board that is also running perception and a policy? The paper tests the planner alone.
- How often does fixed-resolution edge checking miss a thin obstacle?
