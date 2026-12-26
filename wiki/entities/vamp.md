---
title: VAMP
type: entity
subtype: software-framework
created: 2026-12-25
updated: 2026-12-25
sources: 4
tags: [vamp, motion-planning, sampling-based-planning, simd, collision-checking, cpu, edge-ai, open-source, rice, kavraki-lab]
---

**VAMP** (Vector-Accelerated Motion Planning) — an open-source library from [Lydia Kavraki](lydia-kavraki.md)'s lab at Rice that plans collision-free arm paths in microseconds on an ordinary CPU. It checks several robot configurations at once with SIMD instructions ([VAMP paper](../sources/vamp-motions-in-microseconds-paper.md)).

## What it does

| Capability | Result | Source |
|---|---|---|
| Path planning, known obstacles | Panda median 0.04 ms, 95th percentile 0.43 ms, one desktop core | [VAMP](../sources/vamp-motions-in-microseconds-paper.md) |
| The same on an Arm board | Panda median 0.29 ms on an Orange Pi 5B, up to 7 W | [VAMP](../sources/vamp-motions-in-microseconds-paper.md) |
| Planning from a depth camera | Panda median 6.1 ms from point cloud to simplified path, on a desktop | [CAPT](../sources/capt-collision-affording-point-trees-paper.md) |
| Timed motion with dynamics | Panda median 0.24 ms; code not in this library | [FLASK](../sources/flask-kinodynamic-planning-paper.md) |
| Motion generator inside a planner for uncertain worlds | Used online by ROP-RAS3 | [ROP-RAS3](../sources/think-fast-and-far-rop-ras3-paper.md) |

## Limits to plan around

- Paths have **no timing**. FLASK found that retiming such paths left 33% in collision on its Franka benchmark, because the timing step ignores obstacles ([FLASK](../sources/flask-kinodynamic-planning-paper.md)).
- With point clouds, **space the camera cannot see is treated as free** ([CAPT](../sources/capt-collision-affording-point-trees-paper.md)).
- No task constraints such as keeping a cup level. See the [constrained planning survey](../sources/kingston-2018-constrained-motion-planning.md).

## Using it

From the [repository](https://github.com/KavrakiLab/vamp), read 2026-12-25: Apache-2.0, C++ with Python bindings, `pip install vamp-planner`, last pushed 2026-11-24. It ships with precompiled robots; adding another means generating its code with a separate tool, [cricket](https://github.com/CoMMALab/cricket). The library now also includes planners that improve path length over time (FCIT*, AORRTC, G-RRT*), whose papers are not ingested.

## Compared with cuRobo

[cuRobo](curobo.md) needs an NVIDIA GPU and returns smooth, timed trajectories, averaging 50 ms on an RTX 4090. VAMP needs only a CPU and returns an untimed path far sooner. The outputs differ, so the times are not a like-for-like ranking, and no ingested source compares them on the same problems.

## Mentioned in

- [VAMP paper](../sources/vamp-motions-in-microseconds-paper.md)
- [CAPT paper](../sources/capt-collision-affording-point-trees-paper.md)
- [FLASK paper](../sources/flask-kinodynamic-planning-paper.md)
- [Think Fast and Far — ROP-RAS3](../sources/think-fast-and-far-rop-ras3-paper.md)
- [cuRobo technical report](../sources/curobo-technical-report.md)
