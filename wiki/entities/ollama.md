---
title: Ollama
type: entity
subtype: tool
created: 2026-05-07
updated: 2026-12-22
sources: 11
tags: [ollama, llm-runtime, local-llm, edge-inference, uav]
---

Open-source local-LLM runtime / server (ollama.com). Used by [ROSOrin](rosorin.md)'s offline curriculum (chapter 10.5) to run [qwen3:1.7b](qwen.md) on a Jetson Orin Nano. Invocation pattern: `ollama serve` starts the local HTTP server; client code wraps it via a thin class (`speech.OllamaAPI`).

## Why it matters
The dominant on-device LLM runtime for hobbyist / educational robotics in 2026. Bridges the cloud-LLM agent pattern down to edge devices without requiring custom inference engineering — `ollama pull qwen3:1.7b && ollama serve` is essentially the whole story.

## In NVIDIA's Jetson catalogue (2026-12-22)

The [Jetson AI Lab models catalogue](../sources/jetson-ai-lab-models-catalogue.md) ticks Ollama for **13 of 58 models**. vLLM is ticked for 52 and llama.cpp for 16. Twelve of the 13 are older entries: Gemma 3, Llama 3.x, Ministral 3 Instruct and Nemotron3 Nano 30B-A3B. Each has a one-shot `ollama run <tag>` command, for example `ollama run llama3.1:70b`. The same command is shown for **all five modules**, Thor T5000 down to Orin Nano 8GB, with no check that the model fits. The 13th, Nemotron 3 Nano Omni, runs a Q4_K_M GGUF under Ollama on Thor and AGX Orin 64GB. Newer entries in the catalogue use vLLM or llama.cpp recipes rather than Ollama.

## Related
- [Qwen](qwen.md) — common model family served via Ollama.
- [Gemma 4](gemma4.md) — supported on the edge (E2B/E4B on Jetson Orin Nano) + workstation via Ollama.
- [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) — Ollama is one of several runtimes that support this pattern locally.
- [On-device / on-robot / local-server agents](../syntheses/agents/on-device-and-on-robot-agents.md) — Ollama is the dominant edge + workstation runtime in the deployment-tier analysis.

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — Ollama ticked for 13 of 58 models, mostly one-shot `ollama run` commands on older entries.
- [Hiwonder ROSOrin Documentation](../sources/hiwonder-rosorin-docs.md)
- [Taking Flight with Dialogue (Lim et al. 2025)](../sources/taking-flight-with-dialogue-px4-drone-agent.md) — a ROS 2 wrapper encapsulates Ollama to serve interchangeable LLMs + VLMs for onboard drone control on a Jetson Orin Nano.
- [Seeed jetson-examples](../sources/seeed-jetson-examples.md) — Ollama as one of the LLM-serving recipes.
- [NVIDIA RTX AI Garage — Hermes Agent](../sources/nvidia-rtx-ai-garage-hermes-agent.md) — supported runtime (via NVIDIA blog).
- [Hermes Agent GitHub README](../sources/hermes-agent-github.md) — supported runtime.
- [EmbeddingGemma 2 launch blog](../sources/embeddinggemma-2-blog.md) — listed as a day-one serving path for the 740M multimodal embedder.
- [sparkDash README](../sources/sparkdash-github.md) — detected by its own endpoint in sparkDash's engine probe (no live tok/s counters).
