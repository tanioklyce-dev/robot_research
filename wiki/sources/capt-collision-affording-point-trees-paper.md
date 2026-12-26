---
title: "Collision-Affording Point Trees: SIMD-Amenable Nearest Neighbors for Fast Collision Checking (CAPT)"
type: source
url: https://arxiv.org/abs/2406.02807
local_path: raw/CAPT_CollisionAffordingPointTrees_2406.02807v1.pdf
sha256: 7c9bbfda05c67af865e6f1e5a13dc5aa8b8a9f6ee294ef0a0b7424d899264894
code: https://github.com/KavrakiLab/vamp
author: "Clayton W. Ramsey, Zachary Kingston, Wil Thomason, Lydia E. Kavraki (Rice University)"
published: 2024-06-04
ingested: 2026-12-25
venue: "Robotics: Science and Systems (RSS) 2024; arXiv 2406.02807v1"
format: pdf
tags: [motion-planning, collision-checking, point-cloud, k-d-tree, simd, capt, vamp, depth-camera, realsense, ur5, franka-panda, fetch, perception, rice, kavraki-lab]
---

# Collision-Affording Point Trees (CAPT)

## Summary

CAPT lets [VAMP](../entities/vamp.md) plan directly against a **depth-camera point cloud** instead of hand-modelled obstacles. An ordinary k-d tree search backtracks unpredictably, which defeats SIMD. A CAPT leaf instead stores every point that a robot sphere centred in that cell could touch, so one straight descent and one short scan answer the query. The tree is rebuilt for each frame, after a filter thins the cloud. From observation to simplified path the median is **6.1 ms for a Panda** and **8.6 ms for a UR5** on one desktop CPU core.

## Key claims

- **Under 10 ns per query on average** (9.89 ns), against 309 ns for the nanoflann k-d tree library and about 0.01 ms for OctoMap.
- **The tree is exact for its input** when robot sphere radii lie within the range it was built for. Error enters through the filter and the sensor.
- **Total time from observation to simplified path** (Table I; MotionBenchMaker problems with simulated clouds; milliseconds):

| Robot | OctoMap median | nanoflann median | **CAPT median** | CAPT mean | CAPT 95% | CAPT success |
|---|---|---|---|---|---|---|
| Panda | 103.4 | 13.7 | **6.1** | 7.4 | 14.7 | 100% |
| UR5 | 179.2 | 15.8 | **8.6** | 9.5 | 15.5 | 100% |
| Fetch | 375.2 | 102.7 | **12.6** | 21.2 | 58.2 | 99.7% |

- **Planning is no longer the bottleneck.** For the Panda, planning averages 0.20 ms. Filtering takes 2.7 ms and building the tree 4.3 ms.
- **The filter sets the budget.** On 300 real depth frames, mean total time was 37.8 ms at a 1 cm filter radius and 9.1 ms at 2 cm (Table III).
- **Real robot.** A UR5 with a RealSense D455 planned in a static scene in a median 7.2 ms end to end. In a second demonstration it replanned at 60 frames per second or more while people swung pool noodles at it.

## Limits

- **Unseen space counts as free.** A point cloud holds only surfaces the camera saw, and the method does not mark the occluded region behind them. The authors name this. For a robot near people it is the limit that matters most.
- The moving-obstacle demonstration is qualitative, with no success count and no prediction of where obstacles are going.
- No model of sensor noise or perception uncertainty.
- The filter radius used in the experiments is larger than the paper's correctness lemma allows. The authors checked the resulting paths and found them valid, which is evidence rather than a guarantee.
- Build time and memory grow faster than linearly on dense clouds.
- Tested on a desktop Ryzen 9 7950X. No Arm result is given.

## Entities mentioned

- [VAMP](../entities/vamp.md) — the planner it plugs into; the code ships in the same repository.
- [Lydia Kavraki](../entities/lydia-kavraki.md) — senior author.

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md) — planning from raw perception.

## Related sources

- [VAMP](vamp-motions-in-microseconds-paper.md) — the planner. [FLASK](flask-kinodynamic-planning-paper.md) — the extension to dynamics.
- [cuRobo](curobo-technical-report.md) — takes depth through nvblox, a GPU distance field, and likewise assumes a complete world.

## Open questions

- What would treating occluded space as blocked cost in planning time and success?
- How long do filtering and tree building take on an Arm board? They dominate, and are the parts not measured there.
