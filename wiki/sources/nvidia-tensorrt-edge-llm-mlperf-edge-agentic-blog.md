---
title: "TensorRT Edge-LLM Completes the MLPerf Edge Agentic Benchmark 6.4x Faster on Jetson AGX Thor (NVIDIA blog)"
type: source
url: https://developer.nvidia.com/blog/tensorrt-edge-llm-completes-the-mlperf-edge-agentic-benchmark-6-4x-faster-on-jetson-agx-thor/
fetch_url: https://developer.nvidia.com/blog/tensorrt-edge-llm-completes-the-mlperf-edge-agentic-benchmark-6-4x-faster-on-jetson-agx-thor/
local_path: raw/2026-09-16-nvidia-tensorrt-edge-llm-mlperf-edge-agentic.txt
sha256: 747559f1b64427e039286e1642c82c4aaad3e07a51a23bee684894b5fd9881c8
author: Luxiao Zheng, Palanivel Guruva reddiar, Maximilien Breughe, Zhihan Jiang, Zhijia Liu, Lin Chai (NVIDIA)
published: 2026-09-16
ingested: 2026-12-16
venue: NVIDIA Technical Blog
format: "engineering blog post; text and table captured, two figures not captured"
tags: [tensorrt-edge-llm, mlperf, jetson-thor, qwen, nvfp4, speculative-decoding, kv-cache, agent, llm-inference, llama-cpp, benchmark, vendor-source, primary]
---

# TensorRT Edge-LLM Completes the MLPerf Edge Agentic Benchmark 6.4x Faster on Jetson AGX Thor

## Summary

NVIDIA ran [Qwen](../entities/qwen.md)3.6-27B on one [AGX Thor](../entities/jetson-thor.md) Developer Kit with [TensorRT Edge-LLM](../entities/tensorrt-edge-llm.md) and submitted it to **MLPerf Inference v6.1 Edge Agentic**, a benchmark that replays multi-turn tool-calling sessions. It produced **52.33 tokens/s** and finished the workload in **24 min 36 s**, against 2 h 37 min for the llama.cpp reference run: 6.4× less time. It is the wiki's best-documented figure for a 27B local agent model on Thor.

## Key claims

| Metric | Result |
|---|---|
| Output throughput | 52.33 tokens/s |
| Median time to first token | 247.12 ms |
| Median time per output token | 14.68 ms |
| BFCL v4 overall accuracy (single-turn, reasoning off) | 87.94% |

- **Conditions**: 128 GB Thor, MAXN, single stream, concurrency 1, temperature 0, reasoning disabled.
- **Workload**: 20 recorded software-engineering conversations, 1,007 turns, input growing to about 23.5K tokens.
- **Precision**: NVFP4 weights and activations, including the output head; FP8 KV cache.
- **Cache reuse does much of the work**: about 96% of prompt tokens come from cache, so only about 0.5M of 13.6M are prefilled. Qwen3.6 is a hybrid model, so recurrent state has to be restored as well as attention cache.
- **Tree speculative decoding** (8 draft steps, top-2, 16-node tree) adds about 40% decoding speed over a linear 3-step draft *on this workload*, where tool names and JSON are predictable.
- **Published**: the calibrated checkpoint (`centml/Qwen3.6-27B-NVFP4-W4A4-mlpinf`) and the `release/0.9.1-mlpinf` branch.

## Reading it critically

> [!warning] 6.4× is stack against stack, not runtime against runtime
> The reference run used a different 4-bit format (Q4_K_M), and the post does not give its cache or speculative-decoding settings. The ratio combines precision, kernels, cache reuse and drafting. It should not be quoted as "TensorRT is 6.4× faster than llama.cpp".

- **The speed is workload-specific.** Predictable tool calls favour speculative decoding, and long shared histories favour caching. Free-form text or a fresh long prompt should be slower.
- **Reasoning was off**, so this is not the latency of a thinking planner.
- **No runtime memory or power figure**, and no measurement beside a running robot policy. An LLM and a [VLA](../concepts/learning/vla-models.md) on one Thor share the same GPU and memory bandwidth.

## Entities mentioned
- [TensorRT Edge-LLM](../entities/tensorrt-edge-llm.md) · [Jetson Thor](../entities/jetson-thor.md) · [Qwen](../entities/qwen.md) · [NVIDIA](../entities/nvidia.md)

## Concepts touched
- [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) · [Local model harness design](../concepts/agents/local-model-harness-design.md)

## Open questions
- Throughput with reasoning on, and with images in the prompt (the published export skips the vision part).
- Power draw, and the slowdown when a robot policy shares the GPU.
- The same stack against a llama.cpp run with matching cache and drafting settings.
