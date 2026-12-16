---
title: "Isaac GR00T 1.7 on Jetson Thor (Jetson AI Lab tutorial)"
type: source
url: https://www.jetson-ai-lab.com/tutorials/groot_n17_on_thor/
fetch_url: https://www.jetson-ai-lab.com/tutorials/groot_n17_on_thor/
local_path: raw/2026-12-16-jetson-ai-lab-groot-n17-on-thor.txt
sha256: 1e196adbd80ba6abb754a1442b265153651520a34cc770da9b2cf99d8b9ec3ab
author: Aditya Sahu, Anqi Liu (NVIDIA Jetson AI Lab)
published: "2026 (undated; pins an Isaac-GR00T commit of 2026-07-08)"
ingested: 2026-12-16
venue: Jetson AI Lab
format: "web tutorial; text and tables captured, embodiment GIFs and trajectory plots not captured"
tags: [groot, gr00t-n1-7, jetson-thor, tensorrt, nvfp4, fp8, quantization, vla, latency, jetpack-7-2, libero, deployment, vendor-source, primary]
---

# Isaac GR00T 1.7 on Jetson Thor (Jetson AI Lab tutorial)

## Summary

NVIDIA's recipe for compiling the whole [GR00T](../entities/nvidia-groot.md) N1.7 policy with TensorRT on an [AGX Thor](../entities/jetson-thor.md), using mixed NVFP4/FP8 precision and a restructured action head. End-to-end inference falls from about **126 ms in eager PyTorch to 39.9 ms (25.1 Hz)**. It is the first NVFP4 path for the GR00T N1 line in the wiki, and it reaches the rate that previously needed [hand-written community kernels](nvidia-forum-thor-realtime-vla-inference.md).

## Key claims

Conditions: AGX Thor Developer Kit, JetPack 7.2, **MAXN**, `GR00T-N1.7-LIBERO/libero_10`, 4 denoising steps, **1 camera**, batch 1, median of 20 iterations after 5 warm-up.

| Backend | Backbone | Action head | End to end | Rate | Speed-up |
|---|---|---|---|---|---|
| PyTorch eager | 47.7 ms | 68.2 ms | ~126 ms | 8.0 Hz | 1.00× |
| `torch.compile` | 48.6 ms | 46.8 ms | ~105 ms | 9.5 Hz | 1.20× |
| TensorRT BF16, full pipeline | 27.0 ms | 45.0 ms | ~81 ms | 12.3 Hz | 1.54× |
| TensorRT optimized + FP8 | 14.1 ms | 21.1 ms | ~44 ms | 22.6 Hz | 2.84× |
| **TensorRT optimized + mixed NVFP4** | 13.6 ms | 17.2 ms | **~40 ms** | **25.1 Hz** | **3.10×** |

- **Two separate gains.** Quantization shrinks the backbone (vision FP8, language model mostly NVFP4). Graph restructuring shrinks the action head: cross-attention keys and values are computed once for all 4 denoising steps, timestep terms are precomputed, linear layers are fused and the head runs as one captured CUDA graph.
- **Calibration uses 10 samples.**
- **Action agreement with PyTorch**: cosine similarity 0.999743. Over five trajectories, mean squared error is 0.001458 against 0.001390, and mean absolute error **0.015795 against 0.013069**.
- **JetPack 7.2 is about 13% faster than 7.1** across every unoptimized configuration.
- **Cost**: about 60 GB of free disk. Engines are specific to one GPU architecture and batch size.

## Reading it critically

> [!warning] Success rate is claimed, not shown
> The page says closed-loop task success is *"on par with the PyTorch baseline"*, with "no measurable loss", but gives **no success rates or episode counts**. The action-error table shows mean absolute error about 21% higher than PyTorch.

- **25 Hz is an inference benchmark, not a control rate.** The policy emits action chunks, and camera capture, transport and the robot loop are outside the measurement. A second camera would add vision work.
- **The optimized path is a patch, not upstream.** It is downloaded from the Jetson AI Lab and applied to a pinned commit (13 files, +2720/−217 lines).
- **The bundled policy server cannot serve these engines**: it accepts only the PyTorch model, so a networked setup needs its own server.
- **Not directly comparable with the 59.7 ms** in the [PyTorch blog](pytorch-executorch-tensorrt-robot-policies.md): different checkpoint, runtime, precision and measurement boundary.
- The page is a deployment guide. It has no fine-tuning procedure and does not mention the [SO-101](../entities/so-arm101.md).

## Entities mentioned
- [NVIDIA GR00T](../entities/nvidia-groot.md) · [Jetson Thor](../entities/jetson-thor.md) · [JetPack](../entities/jetpack.md) · [LIBERO](../entities/libero.md) · [NVIDIA](../entities/nvidia.md)

## Concepts touched
- [VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md)

## Open questions
- Closed-loop success rates with counts, PyTorch against NVFP4.
- Latency with two cameras, and at the 120 W, 90 W and 70 W power modes.
- Whether the patch is merged into Isaac-GR00T.
