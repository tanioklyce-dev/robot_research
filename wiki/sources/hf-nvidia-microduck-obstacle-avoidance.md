---
title: "Microduck Obstacle Avoidance: A Sim2Real Workflow with Isaac Lab and Newton (NVIDIA on Hugging Face)"
type: source
url: https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance
local_path: raw/2026-11-24-hf-nvidia-microduck-obstacle-avoidance.txt
sha256: 29bd6bdb680b00dfc339ace64336214ce4892547e41107e3fe565cd879587b5d
author: Oluwaseun Doherty, Oyindamola Omotuyi, "Richard" (HF handle AntRi31; presumably Antoine Richard) — NVIDIA
published: 2026-11-24
ingested: 2026-11-29
venue: Hugging Face blog (NVIDIA org, "Community Article")
format: "hands-on tutorial (~1,600 words body) with shell commands and one config excerpt; 5 figures/GIFs not captured; body text extracted from HTML"
tags: [microduck, isaac-lab, newton, time-of-flight, vl53l5cx, obstacle-avoidance, hierarchical-control, sim-to-real, simready, openusd, onnx, rsl-rl, ppo, dgx-spark, pollen-robotics, nvidia, tutorial, vendor-source]
---

# Microduck Obstacle Avoidance: A Sim2Real Workflow with Isaac Lab and Newton (2026-11-24)

## Summary

The follow-up to NVIDIA's [first Microduck tutorial](hf-nvidia-microduck-isaac-lab-sim-to-real.md). It adds local obstacle avoidance to [Microduck](../entities/microduck.md) **without retraining the walker**. A separate navigation policy reads the head's 8×8 time-of-flight (ToF) sensor and rewrites the operator's gamepad velocity command before the frozen walking policy sees it. Training is in [Isaac Lab](../entities/nvidia-isaac-lab.md) on [Newton](../entities/newton-physics-engine.md), with the ToF sensor modelled by Newton's raycaster.

This is the first source in the wiki where the **real 8×8 ToF is emulated in simulation and a ToF-conditioned policy is shown on a physical Microduck**. The earlier tutorials used a rendered head-camera depth image and showed only a plain walker on hardware.

Two things the post states briefly matter a lot: the navigation policy **runs on a laptop**, not on the robot, and the code lives on an **`exp/microduck` branch**, not on `main`.

## Key claims

### Architecture (§3)
- Task: **`IsaacContrib-ObstacleAvoidance-Flat-MicroDuck`**. It *"separates obstacle avoidance from balance."*
- The navigation policy adjusts **forward, lateral and yaw commands at 50 Hz**. The frozen walker converts them to joint actions.
- **Asymmetric actor-critic.** The actor gets ToF history plus body and controller state available on the real robot. The critic gets extra simulation state and is not needed for deployment.
- **Rewards**: progress toward the goal, safe arrivals, movement around obstacles. Following the commanded motion earns credit *only when the robot makes progress with sufficient clearance*. Penalties for fast approaches, abrupt command changes, collisions and falls.
- The walker is the same backlash checkpoint as the first tutorial (`IsaacContrib-Velocity-Rough-MicroDuck`, `presets=backlash`), downloaded pretrained and exported once.

### The ToF model (§3)
- `MicroDuckToFCamera` extends Newton's `LegacyMultiMeshRayCasterCamera` to model the **VL53L5CX**: an **8×8 grid at 15 Hz**, **45° field of view, 0.12–4 m range**, mounted on the head.
- *"Real recordings informed the sensor placement and floor readings in simulation."*
- Training adds noise, delays and missing measurements, including near the grid's edges.
- Randomization in the config excerpt: mount pitch ±10°, mount height ±2 cm, a floor-validity midpoint offset of 0–0.13 m, and a 0.5 probability of near-floor edge impairment. Out-of-range returns clip to zero.

### The course (§2)
- Simple primitives (cones, barriers) plus three OpenUSD assets from **SimReady Central** on Hugging Face: a cardboard box, an office bin and a bedside cabinet, pinned to dataset revision `9d4556bf…`.
- Every reset samples a layout, shuffles props, varies placement and rotation, mirrors layouts and mixes aligned and staggered rows. Most courses scatter obstacles ahead; a smaller share are clear paths, barriers and passages.

### Training (§4)
- PPO (`rsl_rl`), **16,384 parallel environments, 1,500 iterations**, seed 42. Actor, critic, normalizers and optimizer start fresh.
- 16,384 is *"configurable, not a minimum requirement."*
- **On a [DGX Spark](../entities/dgx-spark.md): about 6 hours at 4,096 environments for 3,000 PPO updates.** No time or GPU is given for the 16,384-env run.

### Export and deployment (§5–6)
- `isaaclab play` writes TorchScript and ONNX into the checkpoint's `exported/` folder. The ONNX may have an external data file that must stay beside it.
- *"These deployment tools run the navigation model on a laptop and send adjusted gamepad commands to the walking policy on the robot."*
- `nav_pad.py --dry-run --seconds 30` streams sensor data and prints proposed commands without moving the robot.
- Operation: hold the stick forward to request movement; release to stop; X toggles navigation.
- **Forward speed is capped at 0.15 m/s by default**, with a close-obstacle brake and stale-input stopping.
- Figure 4 shows a real Microduck passing three cones, beside a 3D replay from its logs, with *"blue shows the policy steering, purple shows the operator intervention."*

### Other tasks (§7)
- The Isaac Lab Microduck collection now includes velocity tracking (flat, rough), stand-up, sit–stand, VelStand, ball kick, ground pick, Roulade, and roller-skating tasks (swizzle, crouch-glide, slope descent, standing up on skates, spins). Figure 5 shows fifteen task views.

## Checked against the repository (2026-11-29)

- **The branch exists**: `exp/microduck` at `802b8d5` (2026-11-20). So this tutorial's clone command works, unlike the first tutorial's `--branch develop`.
- **The task is not on `main`.** `contrib/microduck_obstacle` and `scripts/deploy/microduck_tof_nav` return 404 on `main`. The branch has diverged: 8 commits ahead, 186 behind. The ToF task and deployment tools arrived in PR #8979 (2026-11-16, Seun Doherty).
- The deployment README adds what the post compresses:
  - *"Navigation runs on your laptop; the walking policy runs on the robot."* Laptop is Linux or macOS, over SSH on the same network.
  - The brake *"stops translation for valid central ToF returns within **0.20 m**, excluding the bottom two floor rows."*
  - `--max-vx` raises the cap only **up to 0.2 m/s**.
  - **Pulling the stick back drives backwards without avoidance**, and manual driving bypasses the brake.
  - The walker's ONNX must be merged into one file (no external data) before `robotctl policy load walk`.
  - The head must stay in its *"neutral training pose."* CSV logs go to `runs/`.
  - If the gamepad does not come back after exit: `sudo systemctl start padd`.

> [!note] No success rate, in simulation or on hardware
> The post reports no collision rate, goal-reach rate or number of real runs. The hardware evidence is one GIF with three cones, and its own legend includes operator intervention. Read it as "a ToF-conditioned policy has run on a real duck," not as a measured transfer result.

> [!note] Off-board, so not yet a product behaviour
> The 61→14 walker runs on the robot's RK3566. The navigation policy runs on a laptop that takes over the gamepad path. Whether it would fit the onboard runtime (a second ONNX session at 50 Hz beside the walker) is not addressed.

## Entities mentioned

- [Microduck](../entities/microduck.md) — the robot; [Pollen Robotics](../entities/pollen-robotics.md) — its maker, credited in the acknowledgments.
- [NVIDIA Isaac Lab](../entities/nvidia-isaac-lab.md) — the training framework; the task lives on its `exp/microduck` branch.
- [Newton physics engine](../entities/newton-physics-engine.md) — physics and the raycast ToF sensor.
- [DGX Spark](../entities/dgx-spark.md) — the smaller-scale training run.
- [Microduck Arena](../entities/microduck-arena.md) — linked as the ONNX submission route.
- [Rhoban](../entities/rhoban.md) — BAM actuator modelling, acknowledged.
- [NVIDIA](../entities/nvidia.md), [Hugging Face](../entities/hugging-face.md).

## Concepts touched

- [Sim-to-real transfer](../concepts/learning/sim-to-real-transfer.md) — sensor-side randomization (noise, delay, dropout, mount pose) fitted from real recordings.
- [Safety filters](../concepts/robotics/safety-filters.md) — a learned command filter between operator and locomotion policy, backed by a hand-written distance brake.
- [Control abstraction levels](../concepts/robotics/control-abstraction-levels.md) — a velocity-command policy stacked on a frozen joint-position policy.
- [Actuator fidelity in sim-to-real](../concepts/learning/actuator-fidelity-sim2real.md) — the frozen walker is the backlash/BAM one.

## Open questions

- **Speed mismatch with Pollen's walker.** The cap is 0.15 m/s (0.2 m/s maximum). [Microduck Arena](../entities/microduck-arena.md) reports that Pollen's *mjlab* reference walker does not walk below about 0.2 m/s commanded. This tutorial uses the Isaac Lab backlash walker, a different policy, so the two facts do not conflict, but they suggest the avoidance stack would not work on Pollen's shipped walker without retraining the navigation policy against it.
- The ToF runs at 15 Hz and the navigation policy at 50 Hz, so most steps see a stale grid. How much ToF history the actor gets is in the code, not the post.
- Does the navigation policy have to be retrained whenever the walker changes? The README says to use *"the same walking policy that trained the navigation model."*
- When, or whether, `exp/microduck` merges to `main`.
- The pretrained walker's path contains `Isaac/6.2/`, apparently an Isaac Sim 6.2 asset tree. No ingested source documents that version.
