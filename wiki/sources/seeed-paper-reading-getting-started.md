---
title: "Physical AI Paper Deep-Dives and Hands-on Reproduction: series index (Seeed)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_getting_started/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_getting_started/
local_path: raw/2026-12-06-seeed-paper-reading-getting-started.md
sha256: a4e59ab8bef98e0afea2ab37731f142022467460be3025a0a0bcb40146592cfa
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-12-01
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, series-index, rebot-arm, sensecraft-robotics, lerobot, course]
---

## Summary

The landing page of [Seeed Studio](../entities/seeed-studio.md)'s course "Physical AI Paper Deep-Dives and Hands-on Reproduction". It is a table of contents, not a paper reading. It states the course's terms (free, paired with the open-source [reBot Arm](../entities/rebot-arm-b601.md)), advertises Seeed's no-code SenseCraft Robotics app, and lists two tracks: a seven-step **Hands-on Deployment** track built around [ACT](../entities/act.md), and a **Paper Deep-Dives** track of 27 readings in five parts plus an empty sixth part.

> [!note] Series index, not a paper reading
> This page carries no technical claims about any paper. Its value to the wiki is the list of what the series covers and how Seeed groups the papers. Individual readings have their own source pages (linked below where they exist).

## Key claims

### Scope and terms, as Seeed states them
- The course is "completely free" and "will always be free", developed by the "SeeedStudio AI Robotics team".
- It is "paired with the 100% open-source reBot robotic arm, available for commercial use and reproduction". The page links the `Seeed-Projects/reBot-DevArm` GitHub repository and asks for a star.
- The stated aim is to "explore cutting-edge Physical AI research, break down key models and algorithms with Seeed robotic arms".

### SenseCraft Robotics (advertised on the page)
- Seeed's no-code platform for the **[SO-ARM101](../entities/so-arm101.md)**, the **reBot Arm 102 + B601-RS** and the **B601-DM**.
- A six-step guided workflow: connect, calibrate, collect demonstrations, train, run inference. Seeed says no Python environment or terminal is needed.
- Cloud training with no local GPU. Windows and macOS clients.

### Track 1: Hands-on Deployment (seven steps)
1. Hardware & Software Setup ([source page](seeed-paper-reading-hardware-and-teleoperation.md))
2. Task Design & Demonstration Planning
3. Multi-View Data Collection
4. Data Quality: Structure, Synchronization & Validation
5. ACT Model Training
6. On-Robot Deployment & Performance Evaluation
7. Policy Switching & Task Execution

Seeed's framing: train and deploy ACT first, then "learn to switch from ACT to other policies".

### Track 2: Paper Deep-Dives (as listed on 2026-12-01)

| Part | Theme | Papers listed |
|---|---|---|
| 1 | Action Chunking & Multi-Task Policies | [ACT](seeed-paper-reading-act.md) · [LBM / MultiTask DiT](seeed-paper-reading-multi-task-dit.md) |
| 2 | Lightweight VLA Models & Efficient Deployment | [SmolVLA](seeed-paper-reading-smolvla.md) · [Evo-1](seeed-paper-reading-evo-1.md) · [NAT VLA](seeed-paper-reading-nat-vla.md) |
| 3 | π Robot Foundation Models | π0 · π0-FAST · π0.5 |
| 4 | Generalist VLA & Cross-Embodiment Adaptation | NVIDIA GR00T · EO-1 · WALL-OSS · LingBot-VLA 2.0 · DM0.5 · G0.5 · FineART-VLA · MolmoAct2 · X-VLA · WALL-OSS-0.5 |
| 5 | World Models & Video-Action Learning | [VLA-JEPA](seeed-paper-reading-vla-jepa.md) · LingBot-VA · [GR00T 2](seeed-paper-reading-gr00t-2.md) · [LaWAM](seeed-paper-reading-lawam.md) · [Fast-WAM](seeed-paper-reading-fast-wam.md) · Long-WAM · FLUX 3 Action · [Cosmos 3](seeed-paper-reading-cosmos-3.md) · [Praxis-1](seeed-paper-reading-praxis-1.md) |
| 6 | Unified Evaluation & Research Summary | none yet; marked "Ongoing Updates" |

- Count: 2 + 3 + 3 + 10 + 9 = **27 readings** across Parts 1 to 5. Part 6 has no pages.
- The stated ordering is "from basic imitation learning policies to vision-language-action models".

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [reBot Arm B601](../entities/rebot-arm-b601.md) · [Star Arm 102](../entities/star-arm-102.md) (as "reBot Arm 102") · [SO-ARM101](../entities/so-arm101.md) · [LeRobot](../entities/lerobot.md) · [ACT](../entities/act.md)

SenseCraft Robotics has no entity page.

## Concepts touched

[Imitation learning](../concepts/learning/imitation-learning.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- Part 6 ("Unified Evaluation & Research Summary") is empty. Whether it will report results on the reBot Arm itself is not stated. None of the readings ingested so far reports a reBot result.
- The page does not say which LeRobot version the series tracks. Individual pages cite "LeRobot main", v0.7.0, or a pinned commit.
- SenseCraft Robotics' cloud training terms (cost, data retention, which policies it trains) are not described here.
