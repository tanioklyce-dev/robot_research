---
title: SO-ARM101 (SO-ARM100 lineage)
type: entity
subtype: robot
created: 2026-05-10
updated: 2026-12-06
sources: 47
tags: [so-arm, so-arm100, so-arm101, the-robot-studio, low-cost-arm, open-source, lerobot, leader-follower, teleoperation]
---

**Open-source hardware:** [github.com/TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) — BOM, CAD, and firmware for both SO-ARM100 and SO-ARM101 designs. Apache 2.0.

**SO-ARM101** — open-source low-cost manipulator arm, successor to the **SO-ARM100** lineage from [The Robot Studio](the-robot-studio.md). The standard arm option across most LeRobot-compatible mobile manipulators in this wiki, including [LeKiwi](lekiwi.md) and [XLeRobot](xlerobot.md). Designed to be sourced primarily from off-the-shelf servos + 3D-printed brackets; supports **leader–follower teleoperation** (two arms wired together; the user moves the leader, the follower mirrors) — the canonical data-collection mode for the [LeRobot](lerobot.md) framework.

## Why it matters in this wiki

SO-ARM100/101 is the **dominant low-cost arm in the LeRobot ecosystem**. It plays an analogous role to what Franka Panda plays in the high-cost / research-lab tier:

| Tier | Arm | Typical cost | Default IL framework |
|---|---|---|---|
| Research lab | [Franka Panda](franka-panda.md) | $20k+ | research code (Diffusion Policy etc.) |
| Mid-cost integrated | [Stretch](stretch.md) | ~$20k | [Stretch AI](stretch-ai.md), LeRobot |
| **Low-cost open** | **SO-ARM101** | **sub-$500** | **[LeRobot](lerobot.md)** |
| Educational | [ROSOrin Pro arm](rosorin-pro-arm.md) | bundled in kit | OpenClaw |

Its low cost is the load-bearing assumption behind **[XLeRobot](xlerobot.md)**'s $660 dual-arm price point — two SO-ARM101s are the largest expense and still keep the total under $700.

## Variants in use

- **SO-ARM100** — original generation; commonly built around STS3215-class servos.
- **SO-ARM101** — current generation; default option for new LeRobot builds.
- **Dynamixel ROBOTIS Koch v1.1 + XL430 motors** — alternative arm available for [LeKiwi](lekiwi.md) for builders who prefer Dynamixel servos.

## Teleoperation pattern

In LeRobot deployments, SO-ARM101 is typically used in pairs:
- **Leader arm** — moved by the human; provides kinesthetic input and feedback
- **Follower arm** — mirrors the leader; performs the task

The leader-follower convention is the dominant data-collection pattern for imitation learning across [LeKiwi](lekiwi.md), [XLeRobot](xlerobot.md), and similar platforms.

## Related

- [The Robot Studio](the-robot-studio.md) — origin / design authority
- [LeRobot](lerobot.md) — primary software framework
- [FeeTech](feetech.md) — motor bus servo lineage
- [LeKiwi](lekiwi.md) — default mobile-base companion
- [XLeRobot](xlerobot.md) — dual-SO-ARM101 composition
- [Franka Panda](franka-panda.md) — research-tier counterpart
- [NexArm](nexarm.md) — Hiwonder's commercial leader-follower competitor (6-DOF, from $279.99; LeRobot-native)
- [Imitation learning](../concepts/learning/imitation-learning.md)

## Mentioned in
- [FLUX 3 Action (Seeed deep-dive)](../sources/seeed-paper-reading-flux-3.md) — `black-forest-labs/flux-3-action-so101`: 42 actions predicted, 32 executed at 30 Hz.
- [Cosmos3-Edge SO-101 on Thor (HIL repo)](../sources/so101-cosmos-edge-thor-hil.md) — first Cosmos 3 policy scored on the SO-101 (5.1% in simulation); `so101_bench` ported to Isaac Lab 3.0.

> [!note] Curated list — **46** source pages link here; the ones below are those that shaped this page.

- [LeRobot v0.7.0 docs: Remote Inference](../sources/lerobot-remote-inference-docs.md) — the SO-101 follower is the worked example and declares position-hold support.
- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md) — the Feetech bus moves to a rustypot-backed `SerialMotorsBus` (calibration files unchanged); a FLUX 3 Action SO-101 checkpoint is published.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — the arm and dataset behind the compiled-policy benchmarks on Orin Nano and Thor.
- [MakerMods homepage](../sources/makermods-homepage.md) — a retail price point: **$299** for a leader + follower kit, $599 bimanual (2026-11-22)

- [NVIDIA Isaac Teleop and GR00T 1.7 in LeRobot (HF blog)](../sources/nvidia-isaac-teleop-gr00t17-lerobot-blog.md) — the reference platform for NVIDIA's first-party [GR00T](nvidia-groot.md) 1.7 fine-tune walkthrough (50-episode teleop → 20k-step fine-tune → rollout), incl. XR-headset teleop via [Isaac Teleop](nvidia-isaac-teleop.md).
- [XLeRobot Documentation](../sources/xlerobot-docs.md)
- [Seeed Studio LeRobot LeKiwi Wiki](../sources/seeed-lekiwi-wiki.md)
- [LeKiwi GitHub](../sources/lekiwi-github.md)
- [LeRobot Worldwide Hackathon 2025 — All Winners](../sources/lerobot-worldwide-hackathon-2025-winners.md) — SO-101 was prize hardware for the 25th–30th tier.
- [LeRobot ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md) — Table 1a price (~€225 single / €550 bimanual); confirms SO-101 ranks **top** for community-contributed datasets (3,965 datasets, 320K downloads, 58K episodes as of Sep 2025) and SO-100 (5,161 datasets, 279K downloads, 79K episodes). **Together SO-10X contributes 50%+ of all community datasets** in the LeRobotDataset format. Cited as Knight et al. 2024.
- [Rosetta GitHub](../sources/rosetta-github.md) — ships `so_101.yaml` (standard manipulator contract: 3 cameras + 6-joint follower state + leader-arm actions, MCAP storage) and `so_101_hil.yaml` (adds button-mapped intervention / success / failure / re-record + reward topic for HIL workflows).
- [lerobot-ros GitHub](../sources/lerobot-ros-github.md) — SO-101 is the simulated quickstart robot (Gazebo + MoveIt) for [lerobot-ros](lerobot-ros.md)'s generic ros2_control / MoveIt-Servo wrapper; ROS 2 Jazzy only.
- [so101_ros2 readthedocs](../sources/so101-ros2-readthedocs.md) — [so101-ros2](so101-ros2.md) is an SO-101-hardware-specific complete workspace (8 packages: URDF/USD, hardware interface, controllers, bringup, teleop, bridge, ros2_externals); MIT; ROS 2 Humble; ships **Isaac Sim 5.0+ integration** and tested SmolVLA + π0.5 deployment. **SO-101 is now the most-tooled platform in the LeRobot↔ROS 2 ecosystem** — all three bridges use it as their reference.
- [MolmoAct2-SO100_101 model card](../sources/molmoact2-so100-101-model-card.md) — **a 2026-class open VLA with a checkpoint fine-tuned specifically for this arm class** (5B, ~16 GB bf16, absolute joint-pose control). [MolmoAct2](molmoact2.md) reports 56.7% zero-shot real-world SO-100 (N unstated).
- [MolmoAct2 GitHub repo](../sources/molmoact2-github-repo.md) — claims out-of-the-box deployment for SO-100; LeRobot-native, so it drops into the stack this wiki's SO-101 projects already use.
- [Gemini Robotics 2 blog](../sources/gemini-robotics-2-blog.md) — **SO101 is a listed supported platform** for the Gemini Robotics 2 family, alongside Apollo 2, Franka Duo, Dexmate and Trossen. With [MolmoAct2's SO-100/101 checkpoint](../sources/molmoact2-so100-101-model-card.md), two frontier labs now target this arm class.
- [Gemini Robotics On-Device 2 model card](../sources/gemini-robotics-on-device-2-model-card.md) — **SO101: 53.3% (v2) vs 6.7% (v1)** — the on-device tier went from unusable to plausibly useful on this arm class in one generation. Three frontier-lab lines now publish SO-10x results (MolmoAct2, GR 2 cloud, GRoD v2).
- [Larchenko — LeHome deep dive, Part 1](../sources/larchenko-lehome-part1-rl-for-vlas.md) — **the designated arm of the [LeHome Challenge 2026](lehome-challenge-2026.md)**, bimanual, folding four garment types; the winner's account of its limits (*backlash; a gripper that sometimes cannot hold fabric; every assembly and calibration behaves slightly differently*) and of a policy that transferred to an organiser-owned unit he had never touched.
- [Learning to Fold — tech report](../sources/larchenko-learning-to-fold-tech-report.md) — **a units gotcha for this arm**: between two LeRobot 0.4.x releases the follower's default state switched from a normalised −100…100 range to **degrees**, visually near-identical and ~10 % off per joint. Also: 30 Hz in sim vs 20 Hz real in the challenge; a competition policy that survived rig drift once cameras, calibration and lighting were deliberately varied during data collection.
- [Post-train Cosmos 3 Edge](../sources/nvidia-cosmos3-edge-post-training-blog.md) — **the Cosmos 3 Edge model card lists LeRobot SO101 as a supported embodiment**, the first NVIDIA world-action-model recipe to name this arm. Named only; no data, config, or score shown.
- [OpenArm documentation](../sources/openarm-docs.md) — [WowRobo](wowrobo.md), which calls itself *"the official manufacturer of the SO-ARM101,"* is also the certified manufacturer of [OpenArm](openarm.md); the $120 and $6,500 open-arm tiers now share a factory.
- [Gemini 4 Argon for Robotics](../sources/gemini-4-argon-robotics-blog.md) — **the arm a frontier lab chose for its self-improvement-on-hardware demo**: Argon measures objects and dry-runs with no motion, hovers and verifies with the wrist camera, executes, then diagnoses its own failures from logs and footage and retries under `AGENTS.md` safety rules. Pick-and-place times 58.9 → 22.9 → 17.4 s across three iterations (n = 1 each). Driven through code, not a VLA.
- [RoboJEPA paper](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — SO-101 is one of RoboJEPA's 12 training embodiments (21.5k LeRobot episodes). Released checkpoints include SO-101 action-space encoders; no SO-101 planning evaluation is reported.

- **Gravity compensation / hand-guiding**: partly feasible. See [Can the SO-101 do gravity compensation?](../syntheses/projects/so101-gravity-compensation.md) (admittance in position mode, and URDF validation by static-load fit).

> [!note] First Cosmos 3 policy scored on this arm (2026-09)
> A community LoRA fine-tune of Cosmos3-Edge-Policy-DROID reaches **5/98 (5.1%)** on the `so101_bench` Isaac Lab bin-placement task, and the Nano variant reaches 3.1%. Failures are almost all time-outs with the object never lifted. The policy runs on a Jetson Thor at ~1.5 s per 32-step chunk. It has not been run on a physical SO-101 ([repo](../sources/so101-cosmos-edge-thor-hil.md)).

## Open questions / TBD

- Payload / reach / repeatability specs for SO-ARM101 (XLeRobot's "~40 cm reach, 600–1000 g payload" is the closest figure we have).
- The SO-ARM100 → SO-ARM101 delta isn't documented in the ingested sources.
- The Robot Studio's own documentation has not been ingested into this wiki; that would resolve the upstream-of-the-upstream questions.
