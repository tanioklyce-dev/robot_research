---
title: Qwen
type: entity
subtype: product
created: 2026-05-07
updated: 2026-12-22
sources: 25
tags: [qwen, llm, alibaba, open-weights]
status: stub
---

Open-weights LLM family from Alibaba (Tongyi Qianwen). Frequently deployed in robotics agent stacks because the smaller Qwen variants (1.5–3B params) fit on edge compute.

## Qwen 3.8 27B as a local-agent model (Aug 2026)

The 27B member is the wiki's best-measured local agent model. NVIDIA claims **131 tok/s on a single RTX 5090** — though the config qualifies it: **Q4_K_M on llama.cpp with multi-token-prediction speculative decoding** (`MTP n_max=3`), not a raw figure ([source](../sources/nvidia-local-ai-blog-series-2026-08.md)).

More useful, because it is task-level: [Perplexity](../sources/perplexity-local-first-agent-research.md) runs it on a [DGX Spark](dgx-spark.md) as the local model for [Portable Computer](perplexity-portable-computer.md), scoring **82.6%** on their 53-task knowledge-work benchmark and **59.6%** on Terminal Bench 2.1 (rising to 73.0% with a frontier advisor, against 82.4% frontier-only). Their post-trained variant, **PPLX 27B**, reaches 85.4% for ~30% more tokens.

One measurement worth carrying beyond Qwen: they report a **260K advertised context window** but that the model *"begins to struggle beyond 100K tokens."*

## Qwen 3.6 27B on a Jetson Thor (Sept 2026)

On one [AGX Thor](jetson-thor.md), [TensorRT Edge-LLM](tensorrt-edge-llm.md) runs Qwen3.6-27B at **52.33 tokens/s** in MLPerf v6.1 Edge Agentic, with 87.94% on the BFCL v4 function-calling check (reasoning off). The llama.cpp reference took 6.4× longer, under a different 4-bit format ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)).

## Qwen on the Jetson AI Lab catalogue (snapshot 2026-12-22)

NVIDIA's [models catalogue](../sources/jetson-ai-lab-models-catalogue.md) lists **16 Qwen models**. Its featured entry is **Qwen4 35B-A3B**, a multimodal MoE with 3B active, a 20B n-gram embedding table and a 1M native context. The catalogue calls it "day-0" on Jetson and says it uses *"about 24 GiB of memory"* (42.5 GiB on disk) on AGX Thor or AGX Orin 64 GB. The other entries are Qwen3 (4B, 8B, 30B-A3B, 32B, VL 4B, VL 8B), Qwen3.5 (0.8B, 4B, 9B, 27B, 35B-A3B), Qwen3.6 (27B, 35B-A3B) and Qwen3.8 (27B, Flash Next, which is 125B MoE with 6B active). All are served with vLLM; Qwen3.8 27B can also use llama.cpp.

The catalogue's vendor chart gives **Qwen3.6 27B 10.8 output tok/s on AGX Thor** (vLLM, 2K in / 128 out, one request, no speculative decoding). With MTP on SPEED-Bench the figure is 28.8 tok/s. No power mode is stated.

> [!note] Not comparable with the 52.33 tok/s above
> The 52.33 tok/s figure is TensorRT Edge-LLM on MLPerf Edge Agentic at MAXN. The catalogue figure is vLLM with NVFP4 weights on its own throughput benchmark, with unstated settings. The two differ in runtime, workload and conditions.

## Versions seen in this wiki

- **Qwen3-VL-4B** — the backbone of [Unitree](unitree.md)'s [UnifoLM-ER-1 / ER-Flow / WLA-1.0](unifolm.md) ([project page](../sources/unifolm-wla-1-project-page.md)); the specialized ER model beats the base on every embodied column but trails it on MME, MMMU, RealWorldQA and VSI-Bench.
- **`qwen3:1.7b`** — used by [ROSOrin](rosorin.md)'s offline curriculum via [Ollama](ollama.md) ([Hiwonder ROSOrin Documentation](../sources/hiwonder-rosorin-docs.md)).
- **`qwen25-3B-Instruct`** — default local LLM in [stretch_ai](stretch-ai.md)'s LLM agent ([Stretch AI LLM Agent Documentation](../sources/stretch-ai-llm-agent-docs.md)).
- **`Qwen-plus-latest`** — cloud variant accessed via OpenRouter in ROSOrin's chapter 10 cloud curriculum.
- **`Qwen2.5-VL-3B`** — the unmodified VLM backbone of **[VLA-0](vla-0.md)**, NVIDIA's action-as-text VLA ([VLA-0 paper](../sources/vla-0-paper.md)). A robotics use of Qwen's *vision-language* variant (vs. the text-only variants above).

- **Qwen3 4B/8B/14B** — the main backbones of [LatentMAS](../sources/latentmas-latent-collaboration-paper.md)'s latent multi-agent experiments.
- **Qwen2.5-1.5B-Instruct** — the frozen receiver/coordinator in [Universal Neuralese](../sources/universal-neuralese-kv-cache-swarms-paper.md), which takes KV-cache messages from three other model families.

## Why it matters
Qwen has become a default open-weights LLM for agentic robotics on edge devices because of (a) permissive license, (b) small variants that fit on Jetson-class hardware, (c) good multilingual support including Chinese. The fact that two unrelated robot stacks ([stretch_ai](stretch-ai.md) and [ROSOrin](rosorin.md)) independently default to Qwen 1.5–3B variants is itself a signal.

## Related
- [Ollama](ollama.md) — common runtime.
- [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) — the dominant use pattern.

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — 16 Qwen entries with serve commands per board; Qwen4 35B-A3B featured; vendor tok/s on Thor and AGX Orin.
- [TensorRT Edge-LLM MLPerf Edge Agentic blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md) — Qwen3.6-27B in NVFP4 on an AGX Thor.
- [LatentMAS](../sources/latentmas-latent-collaboration-paper.md) — Qwen3 backbones.
- [Universal Neuralese](../sources/universal-neuralese-kv-cache-swarms-paper.md) — Qwen2.5-1.5B as the KV receiver.
- [EO-1 (Seeed deep-dive)](../sources/seeed-paper-reading-eo-1.md) — EO-1: a single Qwen2.5-VL backbone with no separate action expert.
- [Hiwonder ROSOrin Documentation](../sources/hiwonder-rosorin-docs.md)
- [Stretch AI LLM Agent Documentation](../sources/stretch-ai-llm-agent-docs.md)
- [VLA-0 paper](../sources/vla-0-paper.md) — Qwen2.5-VL-3B as the VLA backbone.
- [UnifoLM-WLA-1.0 project page](../sources/unifolm-wla-1-project-page.md) — Qwen3-VL-4B as a humanoid-VLA backbone.
- [Robostral Navigate paper](../sources/robostral-navigate-paper.md) — Qwen-RobotNav-4B/8B and Qwen-VLA are its strongest VLN-CE baselines (Qwen-RobotNav-8B with depth still leads RxR-CE SR).
- [Praxis-1 technical report](../sources/runway-praxis-1-technical-report.md) — frozen Qwen3.5-2B as the text encoder of a 27B WAM.
- [Sparks of Weight-Space Programming](../sources/sparks-of-weight-space-programming.md) — GPT-6 Astra removes a thinking-loop direction from Qwen3.5-0.8B (0.016% of the weights), and MATH-500 rises from 7.9 to 48.1 without gradients.
