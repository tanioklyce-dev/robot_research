---
title: TensorRT Edge-LLM
type: entity
subtype: software
created: 2026-12-16
updated: 2026-12-22
sources: 2
tags: [tensorrt-edge-llm, nvidia, jetson, llm-inference, nvfp4, speculative-decoding]
---

**TensorRT Edge-LLM** is [NVIDIA](nvidia.md)'s inference runtime for language models on embedded hardware such as [Jetson Thor](jetson-thor.md). It exports a checkpoint to TensorRT engines and serves them behind an OpenAI-compatible endpoint ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)).

## Capabilities
- NVFP4 weights and activations, FP8 KV cache.
- Prefix cache reuse across agent turns, including the recurrent state of hybrid models.
- Linear and tree-based multi-token speculative decoding.

## Measured
[Qwen](qwen.md)3.6-27B on one AGX Thor at MAXN: **52.33 tokens/s** on MLPerf v6.1 Edge Agentic, vendor-submitted ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)). The 6.4× advantage over the llama.cpp reference compares two whole configurations, not the runtimes alone.

## In the Jetson AI Lab catalogue (2026-12-22)
The [models catalogue](../sources/jetson-ai-lab-models-catalogue.md) offers TensorRT Edge-LLM for **one model of 58**: Nemotron 3.5 Lightning on Thor, with NVFP4. The recipe downloads a helper script from `jetson-ai-lab.com/code-samples/tensorrt_edge_llm/` and runs it in `ghcr.io/nvidia-ai-iot/tensorrt_edge_llm:0.10.0-thor` with `--stage serve`. This is the first version number for the runtime in this wiki: image tag 0.10.0. The catalogue's speed chart has no Edge-LLM figures. Its Qwen3.6 27B figures are vLLM only.

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — one Edge-LLM recipe (Nemotron 3.5 Lightning, Thor, image 0.10.0).
- [TensorRT Edge-LLM MLPerf Edge Agentic blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)
