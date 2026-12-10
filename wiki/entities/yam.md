---
title: YAM (i2RT)
type: entity
subtype: robot
created: 2026-07-04
updated: 2026-12-10
sources: 23
tags: [yam, i2rt, robot-arm, teleoperation, data-collection, affordable, groot, bimanual, molmoact2]
---

**YAM** ("Yet Another Manipulator") — i2RT Robotics' 6-DOF, CAN-bus **tabletop robot arm for embodied-AI data collection**, $2,999–$4,999 ([docs](../sources/i2rt-yam-docs.md)). A low-cost teleoperation/data-collection arm in the same tier as [SO-ARM101](so-arm101.md) and [ALOHA](aloha.md) leader arms — notable here because **a bimanual pair of YAMs supplied teleop training data for [GR00T N1.6](../sources/groot-n1_6.md)**.

## Specs
- **6 DOF**, CAN bus 1 Mbit/s, DM-series brushless motors; joint-position PD / gravity-comp / zero-gravity control; 400 ms timeout safety.
- **Gearing** (from the [Damiao datasheets](../sources/damiao-dm-j4340-2ec-datasheet.md), 2026-11-16): the base YAM's 3× "DM4340" are **40:1** and its 3× DM4310 are **10:1**, the same split as the reBot B601-DM. YAM's SDK ships **model-based gravity plus Coulomb-friction compensation** ([docs](../sources/i2rt-yam-docs.md)), which is what makes 40:1 proximal joints usable for zero-gravity hand-guiding. The docs don't say whether the P (crossed-roller) variant is used.
- Variants: YAM / YAM Pro / YAM Ultra / **BIG YAM** (heavier, DM6248 shoulders) + **YAM Leader** teaching handle for teleoperation.
- 6 interchangeable grippers; Python SDK + MuJoCo sim (URDF/MJCF); MIT-licensed code (`i2rt-robotics/i2rt`).
- Reach/payload/repeatability not published.

## Why it matters in this wiki
- **A GR00T data-source embodiment**: [GR00T N1.6](../sources/groot-n1_6.md) added "several thousand hours" of teleop from **bimanual YAM arms** (with AGiBot Genie1, Galaxea R1 Pro, Unitree G1). YAM is the cheapest of that group — evidence that sub-$5k arms now feed frontier VLA corpora.
- **The bimanual YAM is [MolmoAct2](molmoact2.md)'s flagship deployment platform.** Ai2 collected the **MolmoAct2-BimanualYAM Dataset** — **720 hours, 34.5k demonstrations, 28+ tasks** — on a standardized dual-YAM rig (two YAM arms, RealSense D435/D405 cameras, IKEA table) whose **entire cost is under $6,000** ([MolmoAct2 paper](../sources/molmoact2-paper.md), §3.1). It is **the largest open bimanual manipulation dataset to date**, collected with Cortex AI under strict failure-retry/no-op protocols, and MolmoAct2's real-world eval runs on this exact setup (30 Hz, absolute joint control).
- **The largest robot source in GR00T 2** at 18.7k of 23.5k teleoperation hours, and the platform of NVIDIA's GearArena evaluation. GR00T 2's YAM results therefore come from its best-supported body ([whitepaper](../sources/gr00t-2-whitepaper.md)).
- Fills the "YAM arms" gap flagged during the GR00T N1.6 ingest — and YAM now anchors a released open dataset, not just a proprietary corpus.

## Related
- [MolmoAct2](molmoact2.md) — deploys on bimanual YAM; released the 720-hr open BimanualYAM dataset.
- [GR00T N1.6](nvidia-groot.md) — trained on bimanual YAM teleop data.
- [Galaxea R1](galaxea-r1.md), [Unitree G1](unitree-g1.md), [AgiBot](agibot.md) — the other N1.6 data embodiments.
- [SO-ARM101](so-arm101.md), [ALOHA](aloha.md) — peer low-cost teleoperation arms.
- [Imitation learning](../concepts/learning/imitation-learning.md) — YAM's role is demonstration collection.

## Mentioned in

- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md) — native single and bimanual YAM support with a gravity feed-forward term.
- [DM-J4340-2EC](../sources/damiao-dm-j4340-2ec-datasheet.md) / [DM-J4310-2EC](../sources/damiao-dm-j4310-2ec-datasheet.md) datasheets — the 40:1 / 10:1 gearing behind YAM's gravity-comp mode.
- [Torque-controllable arms](../syntheses/platforms/torque-controllable-arms.md) — YAM is the one arm in the wiki whose vendor documents a gravity-comp mode.
- [i2RT YAM Arm Documentation](../sources/i2rt-yam-docs.md) — primary source.
- [GR00T N1.6 research page](../sources/groot-n1_6.md) — bimanual YAM teleop data.
- [MolmoAct2 paper (Fang, Duan et al. 2026)](../sources/molmoact2-paper.md) — the BimanualYAM dataset + deployment platform.
- [ASPIRE paper](../sources/aspire-paper.md) — the bimanual YAM station is the real-robot testbed for cross-embodiment skill transfer; sim-discovered skills take drawer opening from 0/20 to 11/20 and cut token cost ~4×.
- [MolmoAct2 GitHub repo](../sources/molmoact2-github-repo.md) — a dedicated MolmoAct2-BimanualYAM checkpoint plus a FastAPI serving path (port 8202); ~26 GB float32 / under 16 GB bf16.

- [Building Worlds That Train Robots (R2S2R)](../sources/world-labs-r2s2r.md) — World Labs' cable-manipulation demo platform (sliding, routing, plugging, unplugging through sustained contact); a policy trained with **zero real-world data** in a reconstructed world is claimed to have operated autonomously for one hour without intervention. No success rate reported.
- [RoboTTT paper](../sources/robottt-paper.md) — every experiment runs on a bimanual YAM setup; the five-minute, ten-stage Gear Bot assembly (drilling, chassis flips, bimanual handoffs) is the hardest published YAM task in this wiki.
- [FACTR 2](../sources/factr-2-paper.md) — named alongside the Piper as a low-cost arm NEXT makes force-capable (units loaned by CMU's AIRe Lab); no YAM numbers reported.
- [RPG paper](../sources/rpg-guided-self-improvement-paper.md) — bimanual YAM (2 × 6-DoF, 14-D absolute joint targets) as the practice and deployment robot; 30/30 physical trials after common calibration.
- [AW-0 paper](../sources/agentic-world-action-models-aw0-paper.md) — 1,919 h / 73K episodes / 279 tasks of YAM teleop as WAM pretraining data; 4 real eval tasks; 23-skill YAM library.
- [DreamZero paper](../sources/dreamzero-paper.md) — YAM as the transfer target: 20 min of video-only YAM demos (+17 pts on unseen AgiBot tasks), and 30 min of YAM play data for few-shot embodiment adaptation.
- [Praxis-1 technical report](../sources/runway-praxis-1-technical-report.md) — Runway trains on 1,400–2,600 h of in-house bimanual YAM recordings; a released `praxis-1-yam` checkpoint (and NVFP4 variant); 15.6× faster than GPT-6 Astra on three YAM tasks.
- [praxis-1-oss GitHub](../sources/praxis-1-oss-github.md) — the YAM rig config (top camera + two wrist cameras).
- [Editing π0.5's weights (SII, SJTU and HKU)](../sources/robotics-weight-editing-pi05.md) — the real-robot testbed for a gradient-free weight edit of π0.5. Bimanual, 12 joints plus 2 grippers, a 100 Hz low-level loop, OpenWAM's IK stack (Mink differential IK through i2rt), and 30–40 Hz action execution.
- [FlowDPG](../sources/flowdpg-paper.md) — two YAM arms for 14-stage scrambled-egg cooking (tool use, fluid); rubric score 64.2% → 85.8% offline.

## Open questions
- Bimanual-rig details for the GR00T use (which variant, integration code, leader/follower setup). **Partly answered by [RoboTTT](../sources/robottt-paper.md)**: a bimanual YAM tabletop rig with four RealSense D405 cameras (top, bottom, two wrist) at 480p, 30 Hz control, inference on one RTX 5090.
- Reach/payload/repeatability, LeRobot/ROS 2 support.
