---
title: ExecuTorch
type: entity
subtype: software
created: 2026-11-29
updated: 2026-11-29
sources: 2
tags: [executorch, pytorch, tensorrt, torch-tensorrt, edge-inference, deployment, jetson, meta, nvidia, runtime]
---

**Site:** [executorch.ai](https://executorch.ai/) · **Code:** [`pytorch/executorch`](https://github.com/pytorch/executorch) · [`pytorch/TensorRT`](https://github.com/pytorch/TensorRT) (Torch-TensorRT)

**ExecuTorch** — PyTorch's runtime for edge devices. A model is compiled ahead of time into a program (`.pte`), and a small runtime runs it **without libtorch**, from C++ or Python ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)). It enters this wiki through **ExecuTorch-TensorRT** (2026-11-24), the route that puts TensorRT engines inside an ExecuTorch program and makes 3B-class VLAs run on an 8 GB [Jetson Orin Nano](jetson-orin-nano.md).

## How it works

- **Backends** supply the hardware support: TensorRT and CUDA (NVIDIA), OpenVINO (Intel), QNN (Qualcomm), Core ML and MLX (Apple), Arm Ethos-U, Vulkan, and XNNPACK for CPUs ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)).
- **Capture and split.** `torch.export` turns the model into a graph of PyTorch ops. Each backend claims the parts it can run. With TensorRT plus CUDA, whatever TensorRT cannot convert is compiled by the CUDA backend (via AOTInductor) instead of failing the build.
- **Pack.** Engines go into the `.pte`; large weights go into a `.ptd` data file beside it.
- **Run.** Tensors passed between backends can stay on the GPU on one CUDA stream. Since version 1.6 the Python runtime does not import `torch`.

## ExecuTorch-TensorRT (Torch-TensorRT 2.15 + ExecuTorch 1.6)

Written by the Torch-TensorRT team at NVIDIA and the PyTorch team at Meta ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)).

**Why it exists.** The older routes each cost something: ONNX means two converters you don't own and C++ plugins for unknown ops; plain Torch-TensorRT needs libtorch, over 1 GB of libraries; TensorRT Model Connect covers only a supported list.

**What it needs on a Jetson:**
- [JetPack](jetpack.md) 7.2 or newer (wheels are built for CUDA 13.2).
- **Its own TensorRT 11.4**, about 2.6 GB downloaded on first install. JetPack 7.2's bundled TensorRT 10 is not used.
- A runtime-only install of about 4.6 GB, against 11 GB with PyTorch.

**Measured on an Orin Nano Super 8 GB**, ms per action chunk ([benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)):

| Policy | ExecuTorch-TensorRT | PyTorch eager | Memory (MiB) |
|---|---|---|---|
| [ACT](act.md) (52M) | 26 | 48 | 407 |
| [SmolVLA](smolvla.md) (450M) | 120 | 765 | 1146 |
| [π0.5](pi-zero-5.md) (3.6B) | 467 | out of memory | 5538 |
| [GR00T](nvidia-groot.md) 1.7 (3B) | 215 | out of memory | 5301 |

It is within 4% of ONNX-TensorRT on that board. On [Jetson Thor](jetson-thor.md) the same four run in 3.9, 29.6, 80.5 and 59.7 ms.

**How the big ones fit.** An 8 GB board cannot build a 3.6B policy's engine in one piece, so π0.5 and GR00T are split into a chain of programs, each built in its own process. The denoising step is one program looped ten times (π0.5) or four times (GR00T).

**Sharing one GPU.** Loading the same program twice keeps one copy of its engines (76 MiB for the second load instead of 805 MiB). CUDA green contexts give each policy a fixed set of streaming multiprocessors, but an Orin Nano has only 8 and a Thor 20.

## Limits worth knowing before relying on it

From the [benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md) unless noted:

- **No task-success numbers.** The evidence is latency, memory and numerical agreement with float32 PyTorch (95th-percentile joint error 0.1° for ACT, 0.8–1.5° for the VLAs on the Orin Nano).
- The out-of-memory cells and the accuracy table come from a **pre-release run** and were not repeated on the released packages.
- Compiled folders run only on the kind of GPU that built them.
- SmolVLA and π0 folders are locked to the task they were exported with.
- ACT with temporal ensembling and π0.5 with memory cannot be exported.
- The LeRobot integration is a personal fork's `export` branch, not upstream, as of 2026-11-29.
- Numbers in the [tracking issue](https://github.com/pytorch/executorch/issues/24353) differ from the post's (SmolVLA 170 ms on the Orin Nano against 120 ms); see the note on the [post's source page](../sources/pytorch-executorch-tensorrt-robot-policies.md).

## Related

- [LeRobot](lerobot.md) — the policy library being exported
- [Jetson Orin Nano](jetson-orin-nano.md), [Jetson Thor](jetson-thor.md) — the measured targets
- [JetPack](jetpack.md) — the platform floor
- [Isaac GR00T TensorRT deployment docs](../sources/isaac-gr00t-tensorrt-deployment-docs.md) — NVIDIA's older route, which compiles only GR00T's action head through ONNX
- [Heterogeneous edge SoCs](../concepts/robotics/heterogeneous-edge-soc.md)

## Mentioned in

- [ExecuTorch-TensorRT: PyTorch Robot Policies at NVIDIA TensorRT Speed](../sources/pytorch-executorch-tensorrt-robot-policies.md) — the announcement: the route, the install, four policies on two Jetsons.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — the benchmark method, the accuracy table and the export limits.
