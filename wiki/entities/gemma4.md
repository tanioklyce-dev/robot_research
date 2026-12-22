---
title: Gemma 4
type: entity
subtype: model
created: 2026-07-04
updated: 2026-12-22
sources: 13
tags: [gemma4, vlm, google, multimodal, moe, edge-ai, on-device, vla-backbone-candidate]
---

**Gemma 4** — Google's 2026 open multimodal + multilingual model family; successor to [Gemma3](gemma3.md). Introduces the family's **first Mixture-of-Experts variant** and a size ladder spanning cloud to on-device, with native reasoning, code generation, **structured tool use (function calling)**, and interleaved multimodal input. Apache 2.0. In this wiki it matters as an **edge/on-robot reasoning-layer candidate** — the concrete model behind NVIDIA's on-device pitch ([edge blog](../sources/nvidia-gemma-4-edge-blog.md)).

## Variants
| Variant | Type | Params | Context | Multimodal |
|---|---|---|---|---|
| Gemma-4-31B | dense | 31B (256K ctx, 1024 sliding window) | 256K | — |
| Gemma-4-26B-A4B | **MoE (128 experts)** | 26B total / 3.8B active | 256K | — |
| Gemma-4-E4B | dense | 7.9B w/ emb / 4.5B effective | 128K | ✅ |
| Gemma-4-12B | dense | 11.95B | 256K | ✅ (incl. audio) |
| Gemma-4-E4B | dense | 8B w/ emb / 4.5B effective | 128K | ✅ |
| Gemma-4-E2B | dense | 5.1B w/ emb / 2.3B effective | 128K | ✅ |

## Edge deployment (via NVIDIA)
- **[Jetson Orin Nano](jetson-orin-nano.md)**: E2B + E4B; **[Jetson Thor](jetson-thor.md)** scales up; **[DGX Spark](dgx-spark.md)** runs the 31B in BF16; RTX/RTX PRO for desktop.
- Runtimes: [Ollama](ollama.md), vLLM, llama.cpp, NVIDIA NIM. **NVFP4** 4-bit quantization for the 31B via NVIDIA Model Optimizer.

## Measured on-device throughput ([LiteRT](litert.md)-LM card)

E2B under LiteRT-LM, 1024 prefill / 256 decode:

| Device | Backend | Prefill (tok/s) | Decode (tok/s) | TTFT (s) | Memory (MB) |
|---|---|---|---|---|---|
| Raspberry Pi 5 16GB | CPU | 133 | **7.6** | 7.8 | 1546 |
| [Jetson Orin Nano](jetson-orin-nano.md) | CPU | 109 | 12.2 | 9.4 | 3681 |
| [Jetson Orin Nano](jetson-orin-nano.md) | **GPU** | 1,142 | **24.2** | **0.9** | 2739 |
| Qualcomm Dragonwing IQ8 | **NPU** | 3,747 | 31.7 | 0.3 | 1869 |
| [Rockchip RK3588](rockchip-rk3588.md) ¹ | **NPU** (RKLLM w8a8) | — | **11.1** | 0.6 ¹ | 2499 |

¹ From [Rockchip's own benchmark](../sources/rknn-llm-github.md), **not** the LiteRT card: 128-token prompt / 64 new tokens, w8a8, max clocks. Decode is comparable; TTFT is not (Google's rows are a 1,024-token prefill). RK3576 at w4a16: 9.2 tok/s in 1.5 GB.

Model size 2583 MB. Quantization is a QAT mix of **2/4/8-bit** weights — text-only weight footprint as low as **0.8 GB**, with 1.12 GB of embeddings memory-mapped and the vision/audio encoders loaded on demand. **On-device context is 32K** under LiteRT-LM, below the architecture's 128K.

The gap between the CPU and GPU rows on the *same* Orin Nano — ~10× prefill, ~9× TTFT — is the number to carry into any edge-agent sizing. And a Pi 5 has no GPU row: its 7.6 tok/s decode means a 45-token spoken reply takes ~6 s.

## On the Jetson AI Lab catalogue (vendor, snapshot 2026-12-22)

NVIDIA's [models catalogue](../sources/jetson-ai-lab-models-catalogue.md) lists all five sizes plus **DiffusionGemma 26B-A4B**, a text-only diffusion LM with an 8K context, served with vLLM. Weights are W4A16 QAT for vLLM and Q4_0 (QAT) GGUF for llama.cpp; 26B-A4B also has NVFP4 and AWQ-4bit. Memory from the page's family table: **E2B 8 GB, E4B 8 GB, 12B 16 GB, 26B-A4B 24 GB, 31B 32 GB**. E2B and E4B are ticked for all five boards down to the Orin Nano 8GB. 12B, 26B-A4B and 31B are ticked for Thor and AGX Orin 64GB only.

Vendor output tok/s, vLLM, 2K in / 128 out, one request, no speculative decoding: **E2B 69.4 on AGX Thor / 51 on AGX Orin**, E4B 42.7 / 28.6, 12B 20.4 / 13.2, 26B-A4B 43.2 / 25.7, 31B 8.8 / 5.7. On the Orin Nano with llama.cpp: E2B 21.3, E4B 9.5. With MTP drafting from Google's `-it-assistant` drafter models on SPEED-Bench, E2B reaches 182 on Thor and 43.4 on the Orin Nano. No power mode or JetPack is stated.

## Why it matters in this wiki
- **On-robot System-2 candidate**: the multimodal E2B/E4B variants + native function-calling fit the edge-agent-brain slot the wiki tracks ([Taking Flight drone](../sources/taking-flight-with-dialogue-px4-drone-agent.md) on [Ollama](ollama.md); [ROSOrin offline curriculum](../sources/hiwonder-rosorin-docs.md)). See the [on-device/on-robot agents synthesis](../syntheses/agents/on-device-and-on-robot-agents.md).
- **Retrieval companion**: [EmbeddingGemma 2](embeddinggemma-2.md) (740M, Apache 2.0) is built on the Gemma 4 architecture and **shares its text tokenizer and audio encoder**. Google pitches the pair for on-device multimodal RAG at a lower combined footprint ([EmbeddingGemma 2 blog](../sources/embeddinggemma-2-blog.md)). E2B text weights (~0.8 GB) plus the full embedder (~567 MB) is under 1.5 GB; that sum is our arithmetic.
- **Backbone-lineage note**: [Gemma3](gemma3.md) 4B is the [π0.7](pi07.md) VLA backbone; Gemma 4 is the natural next candidate, though no wiki-tracked VLA uses it yet.

## Related
- [Gemma3](gemma3.md) — predecessor; [PaliGemma](paligemma.md) — earlier Gemma-based VLM.
- [VLA models](../concepts/learning/vla-models.md) — VLM-as-System-2 pattern.
- [DGX Spark](dgx-spark.md), [Jetson Orin Nano](jetson-orin-nano.md), [Ollama](ollama.md) — deployment substrate.
- [LiteRT](litert.md) — the runtime behind every on-device figure above.

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — all five sizes plus DiffusionGemma 26B-A4B; memory per size; vendor tok/s on Thor, AGX Orin and Orin Nano.
- [AI-assisted development on Jetson (Jetson AI Lab)](../sources/jetson-ai-lab-ai-assisted-development.md) — E2B as the on-device VLM in a boot-to-kiosk Live VLM WebUI demo on an Orin Nano; no latency or memory figures published.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — a 26B Gemma 4 with 4-bit weights split across TensorRT and the ExecuTorch CUDA backend on an A100, with token-identical output.
- [Gemma 4 edge blog (NVIDIA)](../sources/nvidia-gemma-4-edge-blog.md) — primary source (edge/on-device angle).
- [Gemma 4 E2B model card + LiteRT benchmarks](../sources/gemma-4-e2b-model-card.md) — **the Google primary**: five sizes, the "effective parameters" naming, and the first per-device tok/s figures in this wiki.
- [Gemma 4 Powers Open Duck Mini (explainx.ai)](../sources/explainx-gemma-4-open-duck-mini.md) — a secondary that gets E2B's parameter count and context window wrong; corrections tabulated there.
- [airockchip/rknn-llm](../sources/rknn-llm-github.md) — E2B on the **RK3588 NPU at 11.1 tok/s** (RKLLM v1.3.0 added Gemma 4 support, 2026-06); the rung between the Pi 5 CPU and the Orin Nano GPU.
- [Gemini Robotics On-Device 2 model card](../sources/gemini-robotics-on-device-2-model-card.md) — GRoD 2 is built on "our on-device Gemma models", putting the Gemma line under DeepMind's edge VLA (size class unstated).

- [EmbeddingGemma 2 launch blog](../sources/embeddinggemma-2-blog.md) — the Gemma 4-architecture embedding model; shared tokenizer + audio encoder.

## Open questions
- ~~**Primary Google Gemma 4 release/paper not ingested**~~ — **done**: the [HF model card](../sources/gemma-4-e2b-model-card.md) is ingested and confirms the NVIDIA-sourced sizes, adds the **12B Unified** variant this page was missing, and settles that audio is E2B/E4B/**12B**. The tech report (**arXiv 2607.02770**) is still not ingested.
- ~~No tokens/sec benchmarks per Jetson/Spark tier.~~ **Partly done** — Pi 5 / Orin Nano / Dragonwing figures are above. *2026-12-22:* vendor Thor, AGX Orin and 31B figures now exist from the [Jetson AI Lab catalogue](../sources/jetson-ai-lab-models-catalogue.md), with unstated conditions. Still nothing for **DGX Spark**.
- Whether any VLA adopts a Gemma 4 backbone.
