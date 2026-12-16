---
title: TensorRT Edge-LLM
type: entity
subtype: software
created: 2026-12-16
updated: 2026-12-16
sources: 1
tags: [tensorrt-edge-llm, nvidia, jetson, llm-inference, nvfp4, speculative-decoding]
---

**TensorRT Edge-LLM** is [NVIDIA](nvidia.md)'s inference runtime for language models on embedded hardware such as [Jetson Thor](jetson-thor.md). It exports a checkpoint to TensorRT engines and serves them behind an OpenAI-compatible endpoint ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)).

## Capabilities
- NVFP4 weights and activations, FP8 KV cache.
- Prefix cache reuse across agent turns, including the recurrent state of hybrid models.
- Linear and tree-based multi-token speculative decoding.

## Measured
[Qwen](qwen.md)3.6-27B on one AGX Thor at MAXN: **52.33 tokens/s** on MLPerf v6.1 Edge Agentic, vendor-submitted ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)). The 6.4× advantage over the llama.cpp reference compares two whole configurations, not the runtimes alone.

## Mentioned in
- [TensorRT Edge-LLM MLPerf Edge Agentic blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)
