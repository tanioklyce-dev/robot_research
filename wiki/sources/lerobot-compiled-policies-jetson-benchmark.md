---
title: "Compiled LeRobot policies on an NVIDIA Jetson (shoumikhin/lerobot, examples/export README)"
type: source
url: https://github.com/shoumikhin/lerobot/blob/53bcdad3e4/examples/export/README.md
fetch_url: https://raw.githubusercontent.com/shoumikhin/lerobot/53bcdad3e4/examples/export/README.md
local_path: raw/2026-11-13-shoumikhin-lerobot-export-readme-53bcdad3e4.md
sha256: 27e17a38d7ad57e93353d90547a445ac38d63232805b97b177d19592b379f083
author: shoumikhin (GitHub; fork of huggingface/lerobot, `export` branch)
published: 2026-11-13
ingested: 2026-11-29
venue: GitHub (personal fork, not upstream LeRobot)
format: "README at pinned commit 53bcdad3e4, fetched raw (16 KB). `published` is the later of the two measurement dates the README states; the commit date was not checked."
tags: [lerobot, executorch, tensorrt, torch-tensorrt, jetson, orin-nano, thor, so-101, act, smolvla, pi0, pi05, gr00t, benchmark, edge-inference, deployment]
---

# Compiled LeRobot policies on an NVIDIA Jetson (benchmark README, commit 53bcdad3e4)

## Summary

The benchmark method and full tables behind the [ExecuTorch-TensorRT post](pytorch-executorch-tensorrt-robot-policies.md), which links here as *"Benchmark method and full tables."* It lives in a personal fork of [LeRobot](../entities/lerobot.md), on an `export` branch, not upstream. It adds three things the post leaves out: an **accuracy table** against float32 PyTorch, the fact that the **out-of-memory cells and the accuracy numbers come from an earlier pre-release run**, and practical limits (which checkpoints cannot be exported, which folders are locked to one task).

The time and memory tables match the post cell for cell (checked 2026-11-29).

## Key claims

### Setup
- Hardware: an [SO-101](../entities/so-arm101.md) arm with scene and wrist cameras; a [Jetson AGX Thor](../entities/jetson-thor.md) to train, export and run; a [Jetson Orin Nano](../entities/jetson-orin-nano.md) Super to export and run in 8 GB.
- Both boards on **[JetPack](../entities/jetpack.md) 7.2.1**, Python 3.12, `uv pip install "torch_tensorrt[executorch]"`.
- Three export scripts: `to_executorch_tensorrt.py` (`.pte`, no PyTorch at run time), `to_onnx_tensorrt.py` (`.engine`, no PyTorch), `to_torch_tensorrt.py` (AOTInductor `.pt2`, needs PyTorch).
- The exported folder runs with the ordinary `lerobot-rollout --policy.path=<folder>`.
- Supported: [ACT](../entities/act.md), [SmolVLA](../entities/smolvla.md), [π0](../entities/pi-zero.md), [π0.5](../entities/pi-zero-5.md), [GR00T](../entities/nvidia-groot.md) N1.7.

### What is measured
- **Chunk sizes: ACT 100, SmolVLA and π0.5 50, GR00T 16.** *"`lerobot-rollout` plays the whole chunk, then runs the policy again while the arm holds still, so this time is the pause between chunks."*
- Time and memory were measured **2026-11-12 and 11-13** at commit `d8afb0f5c1` on released packages: PyTorch 2.15.0, Torch-TensorRT 2.15.0, ExecuTorch 1.6.0, runtime 0.2.1, TensorRT 11.4.0.106.
- The `torch.compile` and PyTorch columns *"run the same parts the export compiles, through the same engine as the compiled folders, so only what runs the parts differs."* So the eager column is not stock `lerobot-rollout` on a checkpoint.
- Memory counts the process's own memory, what it swapped out, and its GPU memory. Files it only reads are excluded.

> [!warning] The OOM cells were not re-run on the released packages
> *"These cells come from the earlier run with pre-release builds (see Accuracy) and were not tried again on the released packages."* The claim that π0.5 and GR00T do not fit in PyTorch on the 8 GB board therefore rests on PyTorch 2.15.0.dev20261005 and its contemporaries, not on the versions the timing tables use.

### Accuracy (not in the blog post)
Largest per-frame difference from the original policy in full float32, on 50 SO-101 frames with the same noise; mean / 95th percentile, in degrees (gripper in %). From the earlier pre-release run, *"not repeated on the released packages."*

| Orin Nano | ExecuTorch-TensorRT | ONNX-TensorRT | `torch.compile` | PyTorch |
|---|---|---|---|---|
| ACT | 0.03 / 0.10 | 0.04 / 0.12 | 0.03 / 0.08 | 0.03 / 0.07 |
| SmolVLA | 0.36 / 1.44 | 0.36 / 1.35 | 0.24 / 0.78 | 0.40 / 1.49 |
| π0.5 | 0.49 / 0.83 | 0.46 / 0.70 | OOM | OOM |
| GR00T | 0.60 / 1.51 | 0.71 / 1.98 | OOM | OOM |

- The compiled columns sit about as far from the float32 reference as the PyTorch column does. The reference is defined as *"full float32 (no bfloat16, no TensorFloat-32)"*, so the likely reading (this wiki's inference, not the README's statement) is that most of the error is reduced-precision math common to every column, not the compiler.
- `torch.compile` is not deterministic across compiles: SmolVLA's 95th percentile on Thor ranged from 0.9° to 1.4° over four compiles.
- The float32 reference ran on Thor, because π0.5 and GR00T do not fit on the Orin Nano in float32.
- *"The checks show that the compiled policy matches PyTorch. They do not show that the robot is safe or that it does the task."*

### Limits
- **Task locking.** A SmolVLA or π0 folder runs only the task it was exported with. π0.5 and GR00T folders take any task; changing it costs about **2 s** on the Orin Nano while the arm holds still. GR00T tasks are capped at 32 tokens unless exported with `--max_task_tokens`.
- **Not exportable:** ACT with temporal ensembling; π0.5 with visual or proprioceptive memory.
- **Not portable:** a compiled folder runs only on the kind of GPU that built it.
- Compiling SmolVLA, π0.5 or GR00T on the 8 GB board *"may need swap space."* A float32 π0 program is about 10 GB and must be exported on a larger board.
- π0 was measured only on an H100: 42.9 ms against 176.4 ms eager, on pre-release builds.
- Before the robot moves, the rollout checks that the compiled policy reproduces the actions PyTorch computed at export time.

## Entities mentioned

- [LeRobot](../entities/lerobot.md), [ExecuTorch](../entities/executorch.md)
- [Jetson Orin Nano](../entities/jetson-orin-nano.md), [Jetson Thor](../entities/jetson-thor.md), [JetPack](../entities/jetpack.md)
- [SO-ARM101](../entities/so-arm101.md)
- [ACT](../entities/act.md), [SmolVLA](../entities/smolvla.md), [π0](../entities/pi-zero.md), [π0.5](../entities/pi-zero-5.md), [NVIDIA GR00T](../entities/nvidia-groot.md)

## Concepts touched

- [VLA models](../concepts/learning/vla-models.md) — numerical agreement of compiled VLAs with their float32 originals.

## Open questions

- The fork is one person's branch. Whether upstream LeRobot merges the same scripts and method is open (the post says work with the LeRobot team is under way).
- The rollout holds the arm still between chunks. With GR00T at 215 ms per 16-action chunk on the Orin Nano, how much of each cycle is a pause depends on the control rate, which the README does not state. Real-time chunking would remove the pause; it is not mentioned.
- Which SO-101 dataset and checkpoints were used is not given, so the tables cannot be reproduced exactly.
