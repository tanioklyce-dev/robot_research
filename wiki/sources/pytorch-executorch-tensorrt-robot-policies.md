---
title: "ExecuTorch-TensorRT: PyTorch Robot Policies at NVIDIA TensorRT Speed (PyTorch blog)"
type: source
url: https://pytorch.org/blog/executorch-tensorrt-pytorch-robot-policies-at-nvidia-tensorrt-speed/
local_path: raw/2026-11-24-pytorch-executorch-tensorrt-robot-policies.txt
sha256: 1f4019eee731ae8b6b00ca719d207a770451b01c972781360b801f0bf130f1d6
author: the Torch-TensorRT team at NVIDIA and the PyTorch team at Meta (no individual byline)
published: 2026-11-24
ingested: 2026-11-29
venue: PyTorch Foundation blog
format: "engineering blog post (~2,800 words) with code and four benchmark tables; article body extracted from HTML, two SVG diagrams and one video not captured"
tags: [executorch, tensorrt, torch-tensorrt, jetson, orin-nano, thor, lerobot, act, smolvla, pi05, gr00t, edge-inference, deployment, benchmark, cuda, jetpack, vendor-source]
---

# ExecuTorch-TensorRT: PyTorch Robot Policies at NVIDIA TensorRT Speed (2026-11-24)

## Summary

NVIDIA and Meta announce a production-ready route from a PyTorch policy to a TensorRT-speed program that runs **without PyTorch on the robot**. Torch-TensorRT 2.15 compiles the model with TensorRT and saves it as an [ExecuTorch](../entities/executorch.md) 1.6 program (`.pte`). Parts TensorRT cannot convert go to ExecuTorch's CUDA backend in the same program instead of failing the build. The post benchmarks four [LeRobot](../entities/lerobot.md) policies five ways on a [Jetson Orin Nano](../entities/jetson-orin-nano.md) Super 8 GB and a [Jetson Thor](../entities/jetson-thor.md).

The result that matters for this wiki: **[π0.5](../entities/pi-zero-5.md) (3.6B) and [GR00T](../entities/nvidia-groot.md) 1.7 (3B) run on the 8 GB Orin Nano**, at 467 ms and 215 ms per action chunk, where PyTorch eager runs out of memory. [SmolVLA](../entities/smolvla.md) drops from 765 ms eager to 120 ms.

The tables are copied from a benchmark README in a LeRobot fork, which is ingested separately as the primary for the numbers: [Compiled LeRobot policies on an NVIDIA Jetson](lerobot-compiled-policies-jetson-benchmark.md).

## Key claims

### The route (§ "Why is it hard…", "How it works")
- Four existing ways to get a PyTorch model into TensorRT, each with a cost:
  - **ONNX**: fast and proven, but the model must pass two converters you don't own. An unknown op means writing a C++ TensorRT plugin.
  - **Hand-written network definition** (tensorrtx, early TensorRT-LLM): full control, new work per model.
  - **TensorRT Model Connect** (NVIDIA, public preview): builds engines straight from supported Hugging Face checkpoints, no ONNX, no PyTorch at run time. Covers only its supported list.
  - **Torch-TensorRT inside PyTorch**: no ONNX, but its output needs libtorch, *"more than 1 GB of libraries, and a process that loads it holds hundreds of MB that inference never uses."*
- **The new route**: `torch.export` captures the graph → TensorRT claims every part it can convert → the CUDA backend compiles the rest with AOTInductor → engines go into a `.pte`, CUDA-backend weights into a `.ptd` next to it. The compiler reports which ops did not go to TensorRT and why.
- Tensors passed between the two backends stay on the GPU, on one CUDA stream. `use_cuda_graphs=True` records each engine's GPU work once and replays it with a single launch.
- **Custom ops without a C++ plugin**: write the op as a Triton kernel and register it with `torch.library.triton_op`; the CUDA backend compiles it in. The robot needs neither Triton nor PyTorch.
- Saving ExecuTorch programs from Torch-TensorRT already existed (`output_format="executorch"`). What is new is that the workflow is called production ready: one install, prebuilt C++ libraries, a torch-free Python runtime.

### Install and platform requirements (§ "Getting started")
- Compile side: `pip install "torch_tensorrt[executorch]"`. Wheels are built for **CUDA 13.2** on Linux x86-64 and Arm64, *"which on an NVIDIA Jetson means JetPack 7.2 or newer."*
- **It cannot reuse JetPack's TensorRT.** Torch-TensorRT 2.15 needs **TensorRT 11.4**; JetPack 7.2 ships TensorRT 10. On Arm64 the first install pulls about **2.6 GB** of TensorRT libraries from NVIDIA.
- Run side, Python: ExecuTorch 1.6's runtime no longer needs `torch` (NumPy in, NumPy out). The runtime-only install is about **4.6 GB against 11 GB** for the full install:
  `pip install --no-deps executorch==1.6.0 torch-tensorrt-executorch-runtime==0.2.1 nvidia-cuda-runtime==13.2.86 tensorrt-cu13-libs==11.4.0.106 numpy`
- On the Orin Nano, *"just importing PyTorch takes about 2.2 s and 550 MB."*
- Run side, C++: `executorch::extension::Module`; CMake packages ship with the pip install. Device inputs and outputs let a camera pipeline hand over a GPU pointer with no CPU copy.
- The CUDA backend needs `nvcc` at export time.

### Performance (§ "Performance")
Same weights, same inputs, nothing quantized. Median of three runs of 100 chunks after 20 warm-up chunks; maximum power, GPU clock locked.

**Orin Nano Super 8 GB, ms per action chunk:**

| Policy | ExecuTorch-TensorRT | ONNX-TensorRT | Torch-TensorRT | `torch.compile` | PyTorch eager |
|---|---|---|---|---|---|
| ACT (52M) | 26 | 25 | 26 | 42 | 48 |
| SmolVLA (450M) | 120 | 121 | 120 | 159 | 765 |
| π0.5 (3.6B) | 467 | 452 | OOM | OOM | OOM |
| GR00T 1.7 (3B, fine-tuned) | 215 | 208 | 215 | OOM | OOM |

**Orin Nano, process memory (CPU + GPU), MiB:**

| Policy | ExecuTorch-TensorRT | ONNX-TensorRT | Torch-TensorRT | `torch.compile` | PyTorch eager |
|---|---|---|---|---|---|
| ACT | 407 | 415 | 1083 | 1642 | 1435 |
| SmolVLA | 1146 | 1178 | 2615 | 4125 | 3095 |
| π0.5 | 5538 | 5429 | OOM | OOM | OOM |
| GR00T 1.7 | 5301 | 5272 | 6464 | OOM | OOM |

**Jetson AGX Thor, ms per action chunk / MiB (ExecuTorch-TensorRT vs eager):**

| Policy | ET-TRT ms | Eager ms | ET-TRT MiB | Eager MiB |
|---|---|---|---|---|
| ACT | 3.9 | 9.9 | 443 | 1793 |
| SmolVLA | 29.6 | 165.1 | 1185 | 3344–3568 |
| π0.5 | 80.5 | 218.9 | 5617 | 7421 |
| GR00T 1.7 | 59.7 | 94.3 | 5314 | 7042 |

- The post's reading: on the Orin Nano, ExecuTorch-TensorRT is *"within 4% of ONNX-TensorRT on every policy, and up to 6.4x faster than PyTorch eager mode."* Running the same engines inside PyTorch (the Torch-TensorRT column) costs 0.7 to 1.4 GB more.
- A 26B Gemma 4 with 4-bit weights on an A100 was split the same way; output tokens matched the CUDA backend alone exactly.

> [!note] "Within 4%" is an Orin Nano claim
> It holds on the Orin Nano (worst case ACT, 26 vs 25 ms). On Thor, ACT is 3.9 ms against 3.4 ms, about 15% slower, a 0.5 ms gap the post describes only as *"similar performance."* The other three Thor rows are within 2%, and π0.5 is 7% *faster* than ONNX-TensorRT.

> [!note] The speedup depends heavily on the policy
> Against eager on the Orin Nano: SmolVLA 6.4×, ACT 1.8×. On Thor: SmolVLA 5.6×, π0.5 2.7×, ACT 2.5×, GR00T 1.6×. The 6.4× headline is the best row, not a typical one.

> [!warning] Contradiction: Orin Nano price
> The post calls the Orin Nano Super *"8 GB, about $250."* NVIDIA's own FAQ lists the dev kit at **$399** since the July 2026 increase ([Jetson FAQ pricing](nvidia-jetson-faq-pricing.md)). $249 was the launch price.

### Big policies on a small board (§)
- A TensorRT engine is built on the kind of GPU it runs on, and building needs the whole model in memory. An 8 GB Orin Nano cannot build a 3.6B policy in one piece.
- So π0.5 and GR00T are **split into a chain of smaller programs**, each built in its own process from its own weights. The denoising step is one program that runs **ten times for π0.5 and four times for GR00T**.
- The TensorRT backend loads engines through ExecuTorch's shared GPU allocator. Without it *"pi0.5's second engine wouldn't load on the Orin Nano at all."* Engines can exceed 2 GB and live in a `.ptd`.

### Several policies on one GPU (§)
- Loading the same program twice in one process (one policy per arm) keeps engines in GPU memory once: the second load took **76 MiB instead of 805 MiB** on the Orin Nano.
- Compute isolation uses **CUDA green contexts**: each model gets a fixed set of streaming multiprocessors (SMs), one stream and one thread per policy (`CallerStreamGuard`).
- Stated limits: memory bandwidth is still shared; Jetsons have few SMs (**8 on the Orin Nano, 20 on AGX Thor**); engines are built for the whole GPU and can fail on a green context with too few SMs.

### What's next (§)
- NVIDIA is working on compiling big policies without hand-splitting, so the Orin Nano can build π0.5 and GR00T as one program.
- ExecuTorch export is being upstreamed with the LeRobot team. Coverage is tracked in [pytorch/executorch#24353](https://github.com/pytorch/executorch/issues/24353).

> [!note] The tracking issue reports different numbers (read 2026-11-29, not ingested)
> The issue lists about 30 LeRobot policies across H100, A100, DGX Spark, Thor, AGX Orin and Orin Nano, on newer builds and a lighter method (median of 30 chunks after 3 warm-up). Its Orin Nano cells: ACT 14.0 ms, SmolVLA **170 ms**, π0.5 426 ms, GR00T 195 ms, π0 558 ms. SmolVLA is 42% slower there than in the post and ACT 46% faster. Checkpoints, dtypes and builds differ, and the issue is edited in place. Treat the post's tables as the released-package measurement and the issue as a moving one.

## Entities mentioned

- [ExecuTorch](../entities/executorch.md) — the runtime; new entity page.
- [Jetson Orin Nano](../entities/jetson-orin-nano.md), [Jetson Thor](../entities/jetson-thor.md) — the two boards measured.
- [JetPack](../entities/jetpack.md) — 7.2 is the floor, and its bundled TensorRT 10 is not used.
- [LeRobot](../entities/lerobot.md) — source of the four policies; export support in progress.
- [ACT](../entities/act.md), [SmolVLA](../entities/smolvla.md), [π0.5](../entities/pi-zero-5.md), [NVIDIA GR00T](../entities/nvidia-groot.md) — the benchmarked policies.
- [Gemma 4](../entities/gemma4.md) — the 26B non-robot check.
- [NVIDIA](../entities/nvidia.md), [Hugging Face](../entities/hugging-face.md).

## Concepts touched

- [VLA models](../concepts/learning/vla-models.md) — onboard latency and memory for three VLAs on an 8 GB board.
- [Flow matching](../concepts/learning/flow-matching.md) — the repeated denoising step is compiled as one program and looped.
- [Heterogeneous edge SoCs](../concepts/robotics/heterogeneous-edge-soc.md) — unified memory, SM counts and shared bandwidth as the binding constraints.

## Open questions

- **Task success is not measured.** The tables are latency and memory. The linked README adds numerical agreement with float32 PyTorch, not robot success rates.
- "Time per action chunk" is the policy call. It is not the camera-to-action latency measured in [Cutting the Cord](cutting-the-cord-untethered-xlerobot.md) (SmolVLA 714 ms, ACT 36 ms on the same board, FP16). The eager columns here (765 ms, 48 ms) are in the same range but slower, and the two were not measured the same way.
- π0.5 holds 5.5 GB of an 8 GB board. What is left for cameras, SLAM and a second model is not shown.
- Which power mode is "maximum power" on each board (MAXN_SUPER on the Nano?) is not named.
- Does the Orin NX 16 GB work? It is in neither the post nor the tracking issue's columns.
- When does JetPack ship TensorRT 11, removing the 2.6 GB side-install?
