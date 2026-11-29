---
title: RoboTrack
type: entity
subtype: benchmark
created: 2026-11-29
updated: 2026-11-29
sources: 1
tags: [robotrack, point-tracking, benchmark, ai2, synthetic-data, perception, manipulation]
---

**Blog:** [allenai.org/blog/robotrack](https://allenai.org/blog/robotrack)

**RoboTrack** — [Ai2](ai2.md)'s benchmark, synthetic training set and pair of models for **point tracking in robotic manipulation video**, released 2026-11-23 ([Ai2 blog](../sources/ai2-robotrack-blog.md)). Point tracking follows a chosen location through a video, including when it is hidden and where it reappears.

## The three parts

| Part | What it is |
|---|---|
| **RoboTrack-Bench** | 307 real videos, 2,522 human-verified tracks, from DROID, Ego-Exo4D, MolmoAct 2 and EgoVerse; 33 synchronized two-view pairs |
| **RoboTrack-15M** | 3,000 simulated videos from 300 homes, 5,000 tracks each, generated in MolmoSpaces |
| **RoboTracker / RoboTracker-Warp** | AllTracker (17M parameters) and CoWTracker (~1B) fine-tuned on the synthetic set; the larger one is non-commercial |

## What it found

- Every leading tracker scores **3.0 to 6.6 AJ lower** than on RoboTAP, and the ordering between trackers changes.
- Training on the synthetic set recovers **0.8 to 2.1 AJ**.
- The first synthetic set gave no gain because most sampled points never moved; matching the motion distribution of real video fixed it.
- On a pipetting task learned from one demonstration, point tracking succeeded in 17 of 20 trials, against 8 for object masks and 5 for optical flow.

## Why it matters here

Point tracks are a common intermediate representation for learning from video and for guiding motion. The result is the same pattern the wiki records for other benchmarks: scores on an older, narrower benchmark overstated readiness, and a simulated benchmark favoured simulated training ([robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)).

## Related

- [Ai2](ai2.md), [MolmoAct 2](molmoact2.md), [DROID](droid.md)
- [Laboratory automation](../concepts/robotics/laboratory-automation.md)

## Mentioned in

- [RoboTrack: Point tracking for real-world robotic manipulation](../sources/ai2-robotrack-blog.md) — the release post.
