---
title: "LeRobot v0.7.0: From Terabytes to Prompting Robots (release notes + release blog)"
type: source
url: https://github.com/huggingface/lerobot/releases/tag/v0.7.0
blog_url: https://huggingface.co/blog/lerobot/lerobot-release-v070
local_path: raw/2026-11-05-lerobot-v0-7-0-release-notes-and-blog.md
sha256: 9c7045eb2f2dc74d15132cb1fb8d16949af3a52ae6ef3a80d5e6dd3d2a303555
capture: bundle
author: Hugging Face LeRobot team
published: 2026-11-05
ingested: 2026-11-29
venue: GitHub release + Hugging Face blog
format: "GitHub release notes (42 KB, 308 PR lines, verbatim) and the release blog (~4,600 words, text extracted), bundled in one raw file"
tags: [lerobot, release, hugging-face, remote-inference, world-action-model, vla-models, trackio, fsdp, feetech, dynamixel, so-101, yam, rebot, unitree-g1, sonic, cosmos, flux, datasets, breaking-changes]
---

# LeRobot v0.7.0 (2026-11-05)

## Summary

The largest [LeRobot](../entities/lerobot.md) release since v0.6.0 (2026-07-06). The release notes say it *"rebuilds installation, training, inference and the hardware layer."* Three themes: **language in the loop** (talk to a running policy), **scale** (disk-less dataset streaming, FSDP2/HSDP training for 5–20B world action models) and **remote inference** as a first-class path. It also breaks a lot: the motor bus, the async-inference module, experiment tracking and the torch build all change.

Read the breaking changes before upgrading a working robot setup.

## Key claims

### Breaking changes (release notes)
- **Install.** On Linux, `torch` and `torchvision` are now **CUDA 13 builds** from PyPI and need **NVIDIA driver 580.65 or newer**; the `cu128` index is gone. macOS needs 14+.
- **Motor bus.** Feetech and Dynamixel now run on one **rustypot-backed `SerialMotorsBus`**. `lerobot[feetech]` installs `rustypot` instead of the vendor SDK. `FeetechMotorsBus` and `DynamixelMotorsBus` are deprecated aliases; control tables, `encoding_utils`, `scan_port` and `broadcast_ping` are removed. **Calibration files are unchanged.**
- **Async inference is removed.** `lerobot.async_inference` and `lerobot[async]` give way to `lerobot[remote]`, `lerobot-policy-server` and `lerobot-rollout --inference.type=remote`.
- **Tracking.** Weights & Biases is replaced entirely by **Trackio**. `--wandb.*` becomes `--trackio.*`; checkpoints are no longer uploaded as artifacts by default.
- **Training.** FSDP1 is replaced by FSDP2/HSDP. **FSDP checkpoints from ≤0.6.x cannot be resumed** (the weights still load).
- **Two silent bugs fixed.** `--policy.use_peft=true` alone *"now trains LoRA instead of silently fully fine-tuning."* Seven image transforms (`GaussianNoise`, `MotionBlur`, `GaussianPatchBrightness`, `RandomShadow`, `CoarseDropout`, `GammaCorrection`, `PlanckianJitter`) *"were silent no-ops on uint8 frames and now apply."*
- **API.** `select_action` may return a `PolicyOutput` dict instead of a tensor. `dtype` is the single precision key for every policy. `lerobot.envs.<sim>` moved to `lerobot.sim.integrations.<sim>`.
- reBot B601 config is now driven by `motor_family` (`dm`, `rs`).

### Language in the loop (blog)
- `lerobot-rollout --interactive=true` keeps robot, weights and processors loaded between instructions. Terminal commands: `/subtask`, `/vqa`, `/autosteer`, `/stop`.
- `/vqa` and `/autosteer` need a text-generating policy (FineART-VLA, Wall-OSS-0.5) or an **external VLM planner** behind any OpenAI-compatible API.
- **FineART** (Scale AI + Hugging Face): 40k+ bimanual episodes, 1,718 hours, 533k+ subtask annotations. FineART-VLA extends [π0.5](../entities/pi-zero-5.md) with a language head.

### Data and training at scale (blog)
- `--dataset.streaming=true` fetches only the video byte ranges training needs; 2.1–2.5× more samples per second with four workers.
- Datasets can be read as LanceDB tables with the original MP4s kept as blobs.
- GPU image augmentation: ACT trains 2.8× faster on an H100, 3.3× on an A100.
- Distributed checkpoints on an 8×H200 node with a 6B FastWAM: saves 3× faster, resume peak 143 GB → 42 GB per GPU.
- The blog counts **300 TB of open Physical AI data** in LeRobot format.

### New policies (blog)
- **World action models**, four added (v0.6.0 had three): [Cosmos 3](../entities/nvidia-cosmos.md) Nano (16.5B) and Edge (4.6B), 97.90% and 97.95% on LIBERO; [FLUX 3](../entities/flux-3.md) Action from Black Forest Labs (base, SO-101 and DROID checkpoints; inference and LoRA only); LaWAM (98.5% on LIBERO); Long-WAM (about 99%).
- **VLAs**: G0.5 (OpenGalaxea, non-commercial licence), LingBot-VLA 2.0, DM0.5, Wall-OSS-0.5.
- LingBot-VLA 2.0: *"CUDA graphs and torch.compile bring an action chunk from about 756 ms down to about 120 ms (bf16, RTX PRO 6000)."*

### Remote inference (blog)
- `lerobot-policy-server` runs the model on a GPU machine; cameras, motors and recording stay on the robot's computer.
- The robot follows buffered actions while the server computes the next chunk; the client discards expired steps and blends overlaps. Compatible checkpoints can use real-time chunking.
- Transport is **Zenoh**, with TLS and access-control configurations provided.

### Hardware and evaluation (blog)
- [YAM](../entities/yam.md) arms, single or bimanual, with a gravity feed-forward term from the inertial model.
- [reBot B601](../entities/rebot-arm-b601.md) on RobStride as well as Damiao motors.
- [Unitree G1](../entities/unitree-g1.md): the decoder half of NVIDIA's [SONIC](../entities/gear-sonic.md) deploy stack. A policy outputs a 64-dimensional motion token per tick; an onboard decoder produces 50 Hz joint targets. A 23-DoF variant is supported.
- One vector-env core for every simulator; NVIDIA's RoboLab (120 DROID-Franka tasks on Isaac Lab) is the first benchmark on it.
- `lerobot-eval` now reports a **95% Wilson confidence interval** at task, suite and overall level.

## Entities mentioned

- [LeRobot](../entities/lerobot.md), [Hugging Face](../entities/hugging-face.md)
- [SO-ARM101](../entities/so-arm101.md) — Feetech bus change; a FLUX 3 Action SO-101 checkpoint
- [YAM](../entities/yam.md), [reBot Arm B601](../entities/rebot-arm-b601.md), [Unitree G1](../entities/unitree-g1.md), [GEAR-SONIC](../entities/gear-sonic.md)
- [NVIDIA Cosmos](../entities/nvidia-cosmos.md), [FLUX 3](../entities/flux-3.md), [π0.5](../entities/pi-zero-5.md)

## Concepts touched

- [World-action models](../concepts/world-models/world-action-model.md) — seven now ship in LeRobot.
- [VLA models](../concepts/learning/vla-models.md) — System 1 / System 2 language heads; steerable rollouts.
- [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md) — confidence intervals in the default eval tool.

## Open questions

- The LIBERO figures are the blog's, per model, with no shared protocol stated beyond episode counts for two of them.
- Whether the earlier "async inference" numbers in this wiki (the SmolVLA server/client pattern) carry over unchanged to the Zenoh-based remote path.
- The policy names in the [ExecuTorch tracking issue](pytorch-executorch-tensorrt-robot-policies.md) (`g05`, `dm05`, `lawam`, `flux3`, `cosmos3`) are these v0.7.0 additions. The fork's export branch predates or tracks this release; which one is not stated.
- The 308 PR lines of the release notes were not read individually.
