---
title: "LG Electronics tests CLOiD robot at washing machine factory using Nvidia AI (Herald Business)"
type: source
url: https://biz.heraldcorp.com/article/10931609
fetch_url: https://biz.heraldcorp.com/article/10931609
local_path: raw/2026-12-22-herald-lg-cloid-groot-nvidia-ai-day-seoul.md
sha256: cd70736f7b12ed38fc200c009cbac0e82113acd822cac2b7acf94b9f2512f8b6
author: Herald Business
published: 2026-11-10
ingested: 2026-12-22
venue: Herald Business (English edition)
format: "newspaper report of a conference talk (NVIDIA AI Day Seoul 2026) by LG's Robotics Intelligence team lead. Text captured via curl; reporter e-mail and chrome trimmed."
tags: [lg, lg-cloid, groot, isaac-sim, cosmos, teleoperation, motion-capture, tennessee, factory, secondary-source]
---

# Herald Business: how LG trained CLOiD for the washing-machine factory (2026-11-10)

> [!note] Secondary source
> A report of a talk, with direct quotes from LG's speaker. The quotes are LG's statements; the framing is the paper's.

## Summary

Reports a talk by Park Jeong-seop, head of LG Electronics' Robotics Intelligence team, at NVIDIA AI Day Seoul 2026 (COEX, Seoul) on training and validating [CLOiD](../entities/lg-cloid.md) for a washing-machine factory task with [Isaac GR00T](../entities/nvidia-groot.md), Isaac Sim and Cosmos.

## Key claims (as reported, quotes are the speaker's)

- Task: "hanging **4-kilogram washing machine top panels on hangers** at the factory", chosen because the repetitive task causes musculoskeletal strain for workers.
- Data: 3D motion extracted from video of skilled workers and converted for the robot; "Data gathered through teleoperation, human task demonstrations and simulation is all used for robot training."
- Model: a VLA built on GR00T, trained on LG's manufacturing processes, integrated with the robot's existing perception, navigation and task-management functions. No GR00T version given.
- Sim-to-real: an Isaac Sim environment "nearly identical to the actual manufacturing site"; Cosmos used to augment data to close the sim-to-real gap.
- Two-site loop: verified at the Yangjae data factory, then deployed on the real floor, with issues fed back into training.
- Training-data target "raised from 100,000 hours to 500,000 hours."
- Stated open problems: consecutive-operation reliability and robustness to layout and part changes. "Securing performance for consecutive operations is critically important if we want to deploy robots on the factory floor right away, not just put on a simple demonstration."

## Reading it critically

- The speaker's own caveats are the most useful content: the robot is not yet reliable for continuous operation or for layout changes.
- Task description differs from the [Korea Times](korea-times-lg-tennessee-plant-10-million.md) report (transporting top panels; aligning and loading drain pumps). The two may describe different tasks of one trial; no source reconciles them.

## Entities mentioned
- [LG CLOiD](../entities/lg-cloid.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [NVIDIA Isaac Sim](../entities/nvidia-isaac-sim.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md)

## Concepts touched
- [Synthetic data flywheel](../concepts/learning/synthetic-data-flywheel.md)
