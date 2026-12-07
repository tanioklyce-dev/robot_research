---
title: "Praxis-1: How a Video Model Generates Robot Actions (Seeed technical-report deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_praxis_1/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_praxis_1/
local_path: raw/2026-12-06-seeed-paper-reading-praxis-1.md
sha256: d463228dc4c88c763ef23abc5827aa4084b26547b39f3f3369ccf1672004a4cf
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-12-01
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, praxis-1, runway, world-action-model, chunk-causal, real-time-chunking, droid, lerobot, so-101]
---

## Summary

A teaching walkthrough of Runway's [Praxis-1 technical report](runway-praxis-1-technical-report.md), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. The report material matches the primary. The new content is the **LeRobot `main` integration**, checked by Seeed on 2026-12-01: a Praxis policy now exists in [LeRobot](../entities/lerobot.md), with converted DROID, YAM and base checkpoints, and with limits that the Runway repository does not have.

> [!note] Secondary source; the primaries are already in the wiki
> The [technical report](runway-praxis-1-technical-report.md) and the [praxis-1-oss README](praxis-1-oss-github.md) are the authorities. The LeRobot facts below come from Seeed's reading of the [LeRobot documentation](lerobot-main-praxis-docs.md), ingested later the same day, which confirms all of them.

## Key claims

### The report, as relayed
- **Backbone:** frozen Wan2.2 VAE, frozen Qwen3.5-2B text encoder, a diffusion transformer of about 26.9B parameters with about 2.8B active per token. Seeed adds the practical point: *"Loading the checkpoint still requires the entire backbone."*
- **Chunk-causal attention:** the noised current chunk attends to itself and to earlier clean chunks. Training uses real earlier video; default deployment uses real frames from the previous executed chunk.
- **Action expert:** about 314M, 16 layers alternating self- and cross-attention; eight cross-attention layers read different depths of the video encoder, including the chunk being denoised.
- **Sampling:** two Euler steps for both streams, independent noise levels in training, equal loss weights. Released DROID settings use text CFG 4 for video and 1 for actions, flow shift 12.5.
- **Four stages:** general video pretraining, embodied video mid-training, joint video-action mid-training (about 30% video-only tasks), target-robot fine-tuning. DROID fine-tune: about 277 h, 50,000 updates.
- **Timing:** 15 Hz, 24 commands per 1.6 s chunk (21 real commands in the first chunk of a context window). Median DROID server time on one H100 is 522 ms by default and 124 ms with native RTC and streaming. On a YAM bagging task RTC cuts median time to success from 15.2 s to 9.1 s while success goes from 28/30 to 24/30.
- **Results:** RoboLab-120 555/1,200 (46.2%); Franka FR3 hardware 88/100 against FLUX 3 Action's 80/100; RT-1 in SimplerEnv 80.0% against published RT-1's 52.4%. The RT-1 curve across mid-training checkpoints rises from 56.3% to 80% but not monotonically.
- **Oracle test:** end-effector error on 32 held-out DROID windows falls from 5.71 cm to 1.14 cm when the true future video replaces the imagined one.
- **Failure mode Seeed leads with:** two similar mugs. If the predicted video shows the gripper approaching the wrong one, the action expert accurately executes the wrong motion.

### LeRobot `main` integration (checked 2026-12-01)
| Checkpoint | Use | Check |
|---|---|---|
| `runwayml/praxis-1-droid-lerobot` | single-arm Franka inference; start for single-arm fine-tuning | exterior + wrist cameras, DROID pose convention, 15 Hz |
| `runwayml/praxis-1-yam-lerobot` | bimanual YAM inference | scene + two wrist cameras, arm order |
| `runwayml/praxis-1-base-lerobot` | start for a new single-arm rig | run `compute_norm_stats.py` and `init_heads.py` |

- **Hardware:** the official DROID evaluation uses an **80 GB GPU**, and the weights take about **54 GB**. Install with `pip install -e ".[praxis,dataset]"`.
- **Action formats:** LeRobot DROID data carries seven values per absolute flange target (position, Euler angles, gripper). The model uses **ten internal values** (relative position, 6D rotation, gripper). Processors convert.
- **Observation history is the integration hazard.** `n_obs_steps=1`, but the policy keeps the last 25 observations internally, so `select_action` must be called with a fresh observation at **every 15 Hz tick, including ticks with queued actions**. Setting `n_action_steps` below 24 changes context behaviour by starting a fresh window per chunk.
- **What the adapter does not do:** it exposes in-process inference and single-arm training only. **The generic LeRobot remote policy runner does not support the observation history Praxis needs.** The RTC and streaming optimisations belong to Runway's native server.
- **No SO-101 path through LeRobot.** Runway's own repository has an SO-101 checkpoint with a joint-space head (five joint offsets plus gripper). The LeRobot Praxis interface is DROID Cartesian, so the checkpoint and client must match the robot.
- **Simulation:** the released DROID policy scores **54/56** on the `droid_guard` suite on an H100, per the LeRobot documentation. That suite runs in the external `praxis-sim` environment and is not RoboLab-120.

## Cross-check against the primaries

- All report figures match the [technical report page](runway-praxis-1-technical-report.md). RTC server time is 124 ms here and "about 125 ms" there.
- The 80 GB requirement matches the [README page](praxis-1-oss-github.md). The 54 GB weight size and the `droid_guard` 54/56 score are new to the wiki.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [Praxis-1](../entities/praxis-1.md) · [Runway](../entities/runway.md) · [LeRobot](../entities/lerobot.md) · [DROID](../entities/droid.md) · [YAM](../entities/yam.md) · [RT-1](../entities/rt-1.md) · [FLUX 3](../entities/flux-3.md) · [RoboLab](../entities/nvidia-robolab.md) · [SimplerEnv](../entities/simplerenv.md) · [Qwen](../entities/qwen.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Mixture of experts](../concepts/learning/mixture-of-experts.md) · [Flow matching](../concepts/learning/flow-matching.md)

## Open questions

- Will LeRobot's remote policy runner gain observation history? Until it does, a Praxis policy cannot be served to a small on-robot computer through LeRobot, only through Runway's server.
- Still no published SO-101 success rate.
- Answered by the [LeRobot docs](lerobot-main-praxis-docs.md) for everything except latency, which they do not give.
