---
title: "Jetson AI Lab models catalogue (snapshot 2026-12-22)"
type: source
url: https://www.jetson-ai-lab.com/models/
fetch_url: https://www.jetson-ai-lab.com/models/
local_path: raw/2026-12-22-jetson-ai-lab-models-catalogue.txt
sha256: 8e6b1867afb01020a8012fde4334e58321917756d1432b1b10fb14b8163f6c43
capture: bundle
author: NVIDIA (Jetson AI Lab)
published: "undated; living page (no 'last updated' or version shown; site build of 2026-12-22 per HTTP Last-Modified)"
ingested: 2026-12-22
venue: Jetson AI Lab
format: "server-rendered web catalogue; visible text, the embedded recipe and benchmark JSON, the 58 linked model pages and their one-shot snippets captured; icons and charts not captured"
tags: [jetson, jetson-ai-lab, model-catalogue, jetson-thor, jetson-agx-orin, jetson-orin-nx, jetson-orin-nano, vllm, llama-cpp, ollama, tensorrt-edge-llm, nvfp4, w4a16, gguf, speculative-decoding, vendor-source, primary]
---

# Jetson AI Lab models catalogue (snapshot 2026-12-22)

## Summary

NVIDIA's Jetson AI Lab site ("2.0" redesign) keeps a **models catalogue**: 58 models, each with a page that gives a copy-paste serve command per Jetson board. It is the vendor's own list of what it says runs on Jetson, not a benchmark study. The catalogue groups models as **20 LLM, 35 VLM and 3 VLA**. Audio-capable models are counted as VLMs. For each model it ticks the boards (Thor T5000, Thor T4000, AGX Orin 64GB, Orin NX 16GB, Orin Nano 8GB) and the engines (vLLM, Ollama, llama.cpp, TensorRT Edge-LLM) it offers. Almost every serve command is a `docker run` of a public **vLLM** or **llama.cpp** image. A **"Performance on Jetson"** chart gives vendor output-token rates for 22 models on AGX Thor, AGX Orin and Orin Nano, with and without speculative decoding. The page changes often. This snapshot is what the HTML held on 2026-12-22.

> [!note] How this was read
> The page is server-rendered, so a plain fetch returned the full list: 58 table rows and 58 model links. The serve commands come from the page's embedded recipe data (`<script id="recipe-data">`, 51 models). The speeds come from the embedded benchmark data (`data-bm-data`, 227 results). Parameters, precision and memory come from the 58 linked model pages. All of these are in the raw bundle. Nothing here was run.

## Key claims

### What the catalogue says, per model

Columns as the page gives them. "Boards ticked" and "Engines ticked" are the catalogue table's check marks. "Memory stated" is left empty unless a model page states a figure, usually in a family table headed "Memory".

| Model | Family | Type | Parameters | In → out | Weights listed | Boards ticked | Engines ticked | Memory stated |
|---|---|---|---|---|---|---|---|---|
| [Qwen3 30B-A3B (MoE)](https://www.jetson-ai-lab.com/models/qwen3-30b-a3b) | Alibaba Qwen3 | LLM | 30B total / 3.3B activated | text → text | W4A16 | T5000, T4000, AGX Orin 64 | vLLM |  |
| [Qwen3 32B](https://www.jetson-ai-lab.com/models/qwen3-32b) | Alibaba Qwen3 | LLM | 32B | text → text | W4A16 | T5000, T4000 | vLLM |  |
| [Qwen3 4B](https://www.jetson-ai-lab.com/models/qwen3-4b) | Alibaba Qwen3 | LLM | 4B | text → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM |  |
| [Qwen3 8B](https://www.jetson-ai-lab.com/models/qwen3-8b) | Alibaba Qwen3 | LLM | 8B | text → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16 | vLLM |  |
| [FunctionGemma](https://www.jetson-ai-lab.com/models/functiongemma) | Google Gemma3 | LLM | 270M | text → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | llama.cpp |  |
| [Gemma 3 1B](https://www.jetson-ai-lab.com/models/gemma3-1b) | Google Gemma3 | LLM | 1B | text → text | FP16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Gemma 3 270M](https://www.jetson-ai-lab.com/models/gemma3-270m) | Google Gemma3 | LLM | 270M | text → text | FP16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [DiffusionGemma 26B-A4B](https://www.jetson-ai-lab.com/models/diffusiongemma-26b-a4b) | Google Gemma4 | LLM | 26B total / 4B active | text → text | NVFP4; AWQ-INT4 | T5000, T4000, AGX Orin 64 | vLLM |  |
| [Llama 3.1 70B](https://www.jetson-ai-lab.com/models/llama3-1-70b) | Meta Llama 3 | LLM | 70B | text → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Llama 3.1 8B](https://www.jetson-ai-lab.com/models/llama3-1-8b) | Meta Llama 3 | LLM | 8B | text → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Llama 3.2 3B](https://www.jetson-ai-lab.com/models/llama3-2-3b) | Meta Llama 3 | LLM | 3B | text → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [MiniMax M2.7](https://www.jetson-ai-lab.com/models/minimax-m2-7) | MiniMax M2.7 | LLM | 229B total / 10B activated | text → text | UD-IQ4_XS GGUF | T5000 | llama.cpp |  |
| [Nemotron 3 Super 120B-A12B](https://www.jetson-ai-lab.com/models/nemotron-3-super) | NVIDIA Nemotron | LLM | 120B total / 12B active | text → text | NVFP4 | T5000 | vLLM, llama.cpp | 128 GB RAM; ~60 GB weights |
| [Nemotron 3.5 Bolt E4B 4GB](https://www.jetson-ai-lab.com/models/Nemotron-3-5-Bolt-E4B-4GB) | NVIDIA Nemotron | LLM | 8B total / 4B effective | text → text | BF16; Q4_K_M GGUF | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | ~4 GB model footprint (Q4_K_M) |
| [Nemotron 3.5 Lightning](https://www.jetson-ai-lab.com/models/nemotron3-5-lightning) | NVIDIA Nemotron | LLM | 30B total / 3B active | text → text | NVFP4; Q4_0 GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp, TRT Edge-LLM |  |
| [Nemotron Nano 9B v2](https://www.jetson-ai-lab.com/models/nemotron-nano-9b-v2) | NVIDIA Nemotron | LLM | 9B | text → text | NVFP4 | T5000, T4000 | vLLM |  |
| [Nemotron3 Nano 30B-A3B](https://www.jetson-ai-lab.com/models/nemotron-3-nano-30b-a3b) | NVIDIA Nemotron | LLM | 30B total / 3B activated | text → text | NVFP4; AWQ | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama | 32 GB RAM |
| [Nemotron3 Nano 4B](https://www.jetson-ai-lab.com/models/nemotron3-nano-4b) | NVIDIA Nemotron | LLM | 4B | text → text | FP8; BF16; Q4_K_M GGUF | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | 4 GB RAM |
| [GPT OSS 120B](https://www.jetson-ai-lab.com/models/gpt-oss-120b) | OpenAI GPT OSS | LLM | 117B total / 5.1B activated | text → text | NVFP4 | T5000, T4000 | vLLM | 64 GB RAM (min. Thor) |
| [GPT OSS 20B](https://www.jetson-ai-lab.com/models/gpt-oss-20b) | OpenAI GPT OSS | LLM | 21B total / 3.6B activated | text → text | W4A16 | T5000, T4000, AGX Orin 64 | vLLM | 16 GB RAM (min. AGX Orin) |
| [Qwen3 VL 4B](https://www.jetson-ai-lab.com/models/qwen3-vl-4b) | Alibaba Qwen3 | VLM | 4B | text, image, video → text | AWQ 4-bit | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM |  |
| [Qwen3 VL 8B](https://www.jetson-ai-lab.com/models/qwen3-vl-8b) | Alibaba Qwen3 | VLM | 8B | text, image, video → text | AWQ 4-bit | T5000, T4000, AGX Orin 64, Orin NX 16 | vLLM |  |
| [Qwen3.5 0.8B](https://www.jetson-ai-lab.com/models/qwen3-5-0-8b) | Alibaba Qwen3.5 | VLM | 0.8B | text, image, video → text | BF16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM |  |
| [Qwen3.5 27B](https://www.jetson-ai-lab.com/models/qwen3-5-27b) | Alibaba Qwen3.5 | VLM | 27B | text, image, video → text | FP8; AWQ-4bit | T5000, T4000, AGX Orin 64 | vLLM |  |
| [Qwen3.5 35B-A3B (MoE)](https://www.jetson-ai-lab.com/models/qwen3-5-35b-a3b) | Alibaba Qwen3.5 | VLM | 35B total / 3B activated | text, image, video → text | NVFP4; AWQ-4bit | T5000, T4000, AGX Orin 64 | vLLM |  |
| [Qwen3.5 4B](https://www.jetson-ai-lab.com/models/qwen3-5-4b) | Alibaba Qwen3.5 | VLM | 4B | text, image, video → text | NVFP4; W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM |  |
| [Qwen3.5 9B](https://www.jetson-ai-lab.com/models/qwen3-5-9b) | Alibaba Qwen3.5 | VLM | 9B | text, image, video → text | NVFP4; W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16 | vLLM |  |
| [Qwen3.6 27B](https://www.jetson-ai-lab.com/models/qwen3-6-27b) | Alibaba Qwen3.6 | VLM | 27B ² | text, image, video → text | NVFP4; AWQ-INT4 | T5000, T4000, AGX Orin 64 | vLLM | "19GB" ¹ |
| [Qwen3.6 35B-A3B (MoE)](https://www.jetson-ai-lab.com/models/qwen3-6-35b-a3b) | Alibaba Qwen3.6 | VLM | 35B-A3B ² | text, image, video → text | NVFP4; AWQ-4bit | T5000, T4000, AGX Orin 64 | vLLM | "24GB" ¹ |
| [Qwen3.8 27B](https://www.jetson-ai-lab.com/models/qwen3-8-27b) | Alibaba Qwen3.8 | VLM | 27B | text, image, video → text | NVFP4; INT4; Q4_K_M GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp |  |
| [Qwen3.8 Flash Next](https://www.jetson-ai-lab.com/models/qwen3-8-flash-next) | Alibaba Qwen3.8 | VLM | 125B MoE / 6B activated | text, image, video → text | NVFP4 | T5000 | vLLM |  |
| [Qwen4 35B-A3B](https://www.jetson-ai-lab.com/models/qwen4-35b-a3b) | Alibaba Qwen4 | VLM | 35B MoE / 3B active (+20B PLE) | text, image, video → text | NVFP4 | T5000, AGX Orin 64 | vLLM | ~24 GiB in use; 42.5 GiB on disk |
| [Gemma 3 12B](https://www.jetson-ai-lab.com/models/gemma3-12b) | Google Gemma3 | VLM | 12B | text, image → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Gemma 3 27B](https://www.jetson-ai-lab.com/models/gemma3-27b) | Google Gemma3 | VLM | 27B | text, image → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Gemma 3 4B](https://www.jetson-ai-lab.com/models/gemma3-4b) | Google Gemma3 | VLM | 4B | text, image → text | W4A16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Gemma 4 12B](https://www.jetson-ai-lab.com/models/gemma4-12b) | Google Gemma4 | VLM | 12B | text, image, video, audio → text, speech recognition | W4A16 QAT; Q4_0 QAT GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp | 16 GB RAM |
| [Gemma 4 26B-A4B](https://www.jetson-ai-lab.com/models/gemma4-26b-a4b) | Google Gemma4 | VLM | 3.8B active (25.8B total, MoE) | text, image, video → text | NVFP4; AWQ-4bit; Q4_0 GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp | 24 GB RAM |
| [Gemma 4 31B](https://www.jetson-ai-lab.com/models/gemma4-31b) | Google Gemma4 | VLM | 31B | text, image, video → text | W4A16 QAT; Q4_0 GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp | 32 GB RAM |
| [Gemma 4 E2B](https://www.jetson-ai-lab.com/models/gemma4-e2b) | Google Gemma4 | VLM | 2.3B effective (5.1B with embeddings) | text, image, video, audio → text, speech recognition | W4A16 QAT; Q4_0 GGUF | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | 8 GB RAM |
| [Gemma 4 E4B](https://www.jetson-ai-lab.com/models/gemma4-e4b) | Google Gemma4 | VLM | 4.5B effective (8B with embeddings) | text, image, video, audio → text, speech recognition | W4A16 QAT; Q4_0 GGUF | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | 8 GB RAM |
| [d1-3B](https://www.jetson-ai-lab.com/models/d1-3b) | Liquid AI d1 | VLM | 3.12B | text, image → classification | BF16 | — | — (Transformers (PyTorch container)) |  |
| [d1-omni-600M](https://www.jetson-ai-lab.com/models/d1-omni-600M) | Liquid AI d1 | VLM | 587M | text, image, audio → classification | FP16 | — | — (Transformers (PyTorch container)) |  |
| [Muse Glimmer 30B](https://www.jetson-ai-lab.com/models/muse-glimmer-30b) | Meta Muse | VLM | 30B | text, image → text | NVFP4; INT4; K-Quant (~4-bit) GGUF | T5000, T4000, AGX Orin 64 | vLLM, llama.cpp | 17 GB K-quant, 24 GB envelope |
| [Ministral 3 14B Instruct](https://www.jetson-ai-lab.com/models/ministral3-14b-instruct) | Mistral AI Ministral 3 | VLM | 14B | text, image → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Ministral 3 14B Reasoning](https://www.jetson-ai-lab.com/models/ministral3-14b-reasoning) | Mistral AI Ministral 3 | VLM | 14B | text, image → text | FP16 | T5000, T4000, AGX Orin 64 | vLLM |  |
| [Ministral 3 3B Instruct](https://www.jetson-ai-lab.com/models/ministral3-3b-instruct) | Mistral AI Ministral 3 | VLM | 3B | text, image → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Ministral 3 3B Reasoning](https://www.jetson-ai-lab.com/models/ministral3-3b-reasoning) | Mistral AI Ministral 3 | VLM | 3B | text, image → text | FP16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM |  |
| [Ministral 3 8B Instruct](https://www.jetson-ai-lab.com/models/ministral3-8b-instruct) | Mistral AI Ministral 3 | VLM | 8B | text, image → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, Ollama |  |
| [Ministral 3 8B Reasoning](https://www.jetson-ai-lab.com/models/ministral3-8b-reasoning) | Mistral AI Ministral 3 | VLM | 8B | text, image → text | FP16 | T5000, T4000, AGX Orin 64, Orin NX 16 | vLLM |  |
| [Cosmos Reason 1 7B](https://www.jetson-ai-lab.com/models/cosmos-reason1-7b) | NVIDIA Cosmos | VLM | 7B | text, image, video → text | FP16 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM | 16 GB RAM |
| [Cosmos Reason 2 2B](https://www.jetson-ai-lab.com/models/cosmos-reason2-2b) | NVIDIA Cosmos | VLM | 2B | text, image, video → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | 8 GB RAM |
| [Cosmos Reason 2 8B](https://www.jetson-ai-lab.com/models/cosmos-reason2-8b) | NVIDIA Cosmos | VLM | 8B | text, image, video → text | FP8 | T5000, T4000, AGX Orin 64, Orin NX 16, Orin Nano 8 | vLLM, llama.cpp | 18 GB RAM |
| [Cosmos3 Nano](https://www.jetson-ai-lab.com/models/cosmos3-nano) | NVIDIA Cosmos | VLM | 16B | text, image, video → text | NVFP4 | T5000, T4000 | vLLM | 16 GB RAM |
| [Nemotron 3 Nano Omni](https://www.jetson-ai-lab.com/models/nemotron-3-nano-omni) | NVIDIA Nemotron | VLM | 30B total / 3B active | text, image, audio, video → text, speech recognition | NVFP4; FP8; BF16; Q4_K_M GGUF | T5000, T4000, AGX Orin 64 | vLLM, Ollama, llama.cpp | 64 GB RAM |
| [Nemotron Nano 12B VL](https://www.jetson-ai-lab.com/models/nemotron-nano-12b-vl) | NVIDIA Nemotron | VLM | 12B | text, image, video → text | NVFP4-QAD | T5000, T4000 | vLLM |  |
| [FLUX 3 Action](https://www.jetson-ai-lab.com/models/flux-3-action) | Black Forest Labs | VLA | 7B | text, image, action → video, actions | BF16 | — | — (LeRobot) |  |
| [Cosmos3 Edge](https://www.jetson-ai-lab.com/models/cosmos3-edge) | NVIDIA Cosmos | VLA | 4B (2.4B reasoner + generator) | text, image, video, action → text, image, video, actions | BF16 | T5000, T4000, AGX Orin 64 | vLLM (+ vLLM-Omni on Thor) | 32 GB RAM |
| [Praxis-1](https://www.jetson-ai-lab.com/models/praxis-1) | Runway Praxis | VLA | 27B / ~3B active | text, image, action → video, actions | NVFP4; BF16 | T5000 | — (own repo (PyTorch)) | T5000 128 GB; ~100 GB NVMe |

¹ On the Qwen3.6 pages, the field labelled **"Parameters"** holds `19GB` and `24GB`. The family table on the same page gives 27B dense and 35B / 3B active. The GB figures look like weight sizes, but the page does not say so.
² From the Qwen3.6 family table on the model page.

**Counts the page shows.** Per board: T5000 55, T4000 50, AGX Orin 64GB 46, Orin NX 16GB 29, Orin Nano 8GB 25. Per engine: vLLM 52, llama.cpp 16, Ollama 13, TensorRT Edge-LLM 1. By output: text generation 54, video generation 3, action generation 3, speech recognition 4, classification/decision 2, image generation 1. The featured model is **Qwen4 35B-A3B**, marked "day-0 support on Jetson". Only three rows carry an "added" date: Nemotron 3.5 Bolt E4B 4GB (2026-10-23), Praxis-1 (2026-11-11) and Qwen4 35B-A3B (2026-12-04). Every row shows a "New" badge.

### What a tick means, and what it does not

- **The board ticks are not memory-fit claims.** The ticks mean "Serve or one-shot on this module" (the tick's tooltip). Twelve older pages (Gemma 3, Llama 3.x, Ministral 3 Instruct, Nemotron3 Nano 30B-A3B) carry a one-shot `ollama run <tag>` snippet that is **identical for all five modules**. That is why **Llama 3.1 70B** and **Gemma 3 27B** are ticked for the **Orin Nano 8GB**, although the 70B page itself says the W4A16 build *"enables deployment on Jetson Thor"*. Nemotron3 Nano 30B-A3B is ticked for the Orin Nano and Orin NX, while the Nemotron family table states 32 GB for it. Use the "Memory stated" column and the model page, not the tick.
- **The serve recipes cover only three boards.** The embedded recipe data defines recipes for AGX Thor (T5000), AGX Orin 64GB and Orin Nano 8GB only. The T4000 and Orin NX 16GB ticks have no recipe of their own.
- **Four models have no ticks at all**, although their pages name hardware. d1-3B and d1-omni-600M: AGX Thor, AGX Orin 64 GB or Orin Nano, JetPack 7.2 / Jetson Linux 39.2. FLUX 3 Action: Jetson Thor, JetPack 7.2. Praxis-1 is ticked for T5000 only.
- **Cosmos3 Edge** is ticked for T5000, T4000 and AGX Orin. Its page says it is *"validated down to the 8GB Orin Nano with Hugging Face Transformers (BF16)"*, and the Cosmos family table on that page states **32 GB**.

### How a model is fetched and started (as the page gives it)

- **vLLM on Thor** (49 recipes): `sudo docker run -it --rm --pull always --runtime nvidia --network host -v $HOME/.cache/huggingface:… vllm/vllm-openai:latest <hf-repo> --max-model-len … --gpu-memory-utilization …`, plus model-specific parser flags. That is the upstream vLLM image, not a Jetson build. Two recipes pin a version: Qwen3.8 Flash Next uses `vllm/vllm-openai:v0.35.0`, and Qwen4 35B-A3B uses a `nightly-<commit>` image (also on Orin).
- **vLLM on Orin** (52 recipes across AGX Orin and Orin Nano): 29 use `ghcr.io/nvidia-ai-iot/vllm:latest-jetson-orin … vllm serve <hf-repo>`, and 23 use the upstream `vllm/vllm-openai` image.
- **llama.cpp:** `ghcr.io/nvidia-ai-iot/llama_cpp:latest-jetson-thor` or `…:latest-jetson-orin`, running `llama-server -hf <gguf-repo>`.
- **Ollama** (13 models): `ollama run <tag>`, for example `ollama run llama3.1:70b`. No container is named.
- **TensorRT Edge-LLM** (Nemotron 3.5 Lightning, Thor only, NVFP4): downloads a helper script from `jetson-ai-lab.com/code-samples/tensorrt_edge_llm/` and runs it in `ghcr.io/nvidia-ai-iot/tensorrt_edge_llm:0.10.0-thor` with `--stage serve`.
- **vLLM-Omni** (Cosmos3 Edge, Thor): `vllm/vllm-omni:cosmos3 … vllm serve nvidia/Cosmos3-Edge --omni`. The page says this serves *"images, video, and action chunks (16 × action-dim)"*, while plain vLLM serves only the text reasoner.
- **NGC checkpoints:** Cosmos Reason 2 2B/8B (FP8) and Cosmos3 Nano (NVFP4) are downloaded with the NGC CLI from the `nim` org. This needs an NGC account and API key.
- **Not containerised serving:** d1-3B and d1-omni-600M run Transformers inside `nvcr.io/nvidia/pytorch:26.09-py3`. FLUX 3 Action runs through **LeRobot** (native venv or `nvidia/cuda:13.0.3-devel-ubuntu24.04`). Praxis-1 runs from Runway's `praxis-1-oss` repository with `pip install -e ".[kernels,flash,nvfp4,thor,serve]"`.
- **Speculative-decoding options** in the recipes: MTP with 3 tokens (Qwen3.5/3.6/3.8; Gemma 4 with Google's `-it-assistant` drafters), DFlash (Muse Glimmer, Nemotron 3.5 Bolt and Lightning), DFlash2 and DSpark.
- Three of the 134 recipes pass `-e HF_TOKEN=$HF_TOKEN`. A few mount a host `vllm` cache for `torch.compile` artefacts. The Qwen4 35B-A3B recipe for **AGX Orin** is labelled **NVFP4**, as on Thor. The page does not explain how NVFP4 runs on Orin.

### Speeds the page states (vendor figures)

The chart's axis reads **"Output tokens/s"**. It has two benchmarks: **Throughput** (*"2K input · 128 output tokens"*) and **SPEED-Bench** (*"Writing and summarization · up to 256 output tokens"*), each at **1 or 8 concurrent requests** (c1, c8). The boards are labelled AGX Thor 128 GB, AGX Orin 64 GB and Orin Nano 8 GB. The page does **not** state the power mode, JetPack version, measurement date, or whether c8 is the total across requests or per request. Empty cells are not given on the page.

**Throughput, no speculative decoding (output tok/s)**

| Model | Thor vLLM c1 | Thor vLLM c8 | Orin vLLM c1 | Orin vLLM c8 | Thor llama.cpp c1 | Thor llama.cpp c8 | Orin llama.cpp c1 | Orin llama.cpp c8 | Orin Nano llama.cpp c1 |
|---|---|---|---|---|---|---|---|---|---|
| Cosmos3 Edge | 57.6 | 251 | 38.9 | 143 |  |  |  |  |  |
| Cosmos3 Nano | 15.1 | 75.3 | 9.6 | 36.4 |  |  |  |  |  |
| Gemma 4 12B | 20.4 | 58.1 | 13.2 | 36.8 | 18.1 | 33.5 | 11 | 21.6 |  |
| Gemma 4 26B-A4B | 43.2 | 122 | 25.7 | 66.6 | 32 | 52.6 | 18.1 | 31 |  |
| Gemma 4 31B | 8.8 | 23.5 | 5.7 | 14.8 | 7.1 | 13.6 | 4.2 | 8.5 |  |
| Gemma 4 E2B | 69.4 | 243 | 51 | 163 | 59.3 | 122 | 38.3 | 80.8 | 21.3 |
| Gemma 4 E4B | 42.7 | 139 | 28.6 | 92 | 36 | 76.1 | 21.9 | 49.8 | 9.5 |
| Muse Glimmer 30B | 10.1 | 29.9 | 7.2 | 19 | 8.1 | 14.6 | 5.4 | 11.9 |  |
| Nemotron 3.5 Bolt E4B 4GB | 22.5 | 115 | 14.4 | 57.5 | 32.3 | 64.6 | 19.9 | 49.3 |  |
| Nemotron 3.5 Lightning | 59 | 149 | 37.9 | 79 | 33.1 | 45.9 | 19.3 | 27.8 |  |
| Nemotron Nano 9B v2 |  |  |  |  |  |  |  |  | 3.7 |
| Nemotron3 Nano 4B | 43.2 | 193 | 19.9 | 72.9 | 44.5 | 69.1 | 26.3 | 40.9 | 12.7 |
| Qwen3 4B |  |  |  |  |  |  |  |  | 12.4 |
| Qwen3 8B |  |  |  |  |  |  |  |  | 7.3 |
| Qwen3.5 0.8B | 110 | 512 | 83.5 | 327 |  |  |  |  |  |
| Qwen3.5 27B | 8.1 | 29.6 | 7.4 | 20.5 |  |  |  |  |  |
| Qwen3.5 35B-A3B (MoE) | 53.1 | 149 | 25.2 | 72.6 |  |  |  |  |  |
| Qwen3.5 4B | 56.1 | 239 | 27.9 | 92.1 |  |  |  |  | 10.2 |
| Qwen3.5 9B | 34.7 | 159 | 16.8 | 55.3 |  |  |  |  | 3.5 |
| Qwen3.6 27B | 10.8 | 33.5 | 7.2 | 19.6 |  |  |  |  |  |
| Qwen3.6 35B-A3B (MoE) | 60.6 | 153 | 25.2 | 72.6 |  |  |  |  |  |
| Qwen3.8 27B | 12.5 | 54.9 | 7.7 | 20.5 | 8.2 | 14.3 | 5.3 | 9.9 |  |

**SPEED-Bench, with the speculative-decoding method named on the chart (output tok/s)**

| Model | Method | Thor vLLM c1 | Thor vLLM c8 | Orin vLLM c1 | Orin vLLM c8 | Thor llama.cpp c1 | Thor llama.cpp c8 | Orin llama.cpp c1 | Orin llama.cpp c8 | Orin Nano llama.cpp c1 |
|---|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 12B | MTP | 49.5 | 216 | 32.8 | 137 |  |  |  |  |  |
| Gemma 4 26B-A4B | MTP | 78.4 | 285 | 52.1 | 179 |  |  |  |  |  |
| Gemma 4 31B | MTP | 21.2 | 88.9 | 13.8 | 55.1 |  |  |  |  |  |
| Gemma 4 E2B | MTP | 182 | 793 | 134 | 531 |  |  |  |  | 43.4 |
| Gemma 4 E4B | MTP | 114 | 509 | 81.3 | 327 |  |  |  |  | 25.7 |
| Muse Glimmer 30B | DFlash | 43.1 | 116 | 26.6 | 64.2 | 21.4 | 26.4 | 16.5 | 20 |  |
| Nemotron 3.5 Bolt E4B 4GB | DFlash | 73.1 | 396 | 47.7 | 215 | 58.7 | 73.1 | 54.3 | 49.7 |  |
| Nemotron 3.5 Lightning | DFlash | 85.2 | 231 | 65.3 | 160 | 63.2 | 48.1 | 38.7 | 31.3 |  |
| Nemotron 3.5 Lightning | DSpark | 118 | 311 | 81 | 194 |  |  |  |  |  |
| Nemotron 3.5 Lightning | MTP | 90.8 | 242 | 70.9 | 167 |  |  |  |  |  |
| Qwen3.5 0.8B | MTP | 123 | 591 | 83.5 | 411 |  |  |  |  |  |
| Qwen3.5 27B | MTP | 20.6 | 112 | 18.7 | 74.2 |  |  |  |  |  |
| Qwen3.5 35B-A3B (MoE) | MTP | 81.7 | 261 | 45.7 | 163 |  |  |  |  |  |
| Qwen3.5 4B | DFlash2 | 110 | 375 | 66.5 | 188 |  |  |  |  |  |
| Qwen3.5 4B | MTP | 76 | 414 | 47.5 | 220 |  |  |  |  | 21.6 |
| Qwen3.5 9B | MTP | 45.7 | 291 | 30.1 | 144 |  |  |  |  |  |
| Qwen3.6 27B | MTP | 28.8 | 121 | 17.9 | 71.4 |  |  |  |  |  |
| Qwen3.6 35B-A3B (MoE) | MTP | 122 | 318 | 46.4 | 165 |  |  |  |  |  |
| Qwen3.8 27B | DFlash2 | 31.4 | 134 | 17.6 | 52.3 |  |  |  |  |  |
| Qwen3.8 27B | DSpark | 30.6 | 130 | 17.9 | 47.3 |  |  |  |  |  |
| Qwen3.8 27B | MTP | 25.9 | 129 | 14 | 56 | 17.2 | 35.3 | 11.6 | 24.2 |  |

**Other figures the model pages state**

- **Praxis-1 on an AGX Thor Developer Kit (T5000, 128 GB), JetPack 7.2.1**, optional MAXN. The built-in benchmark (synthetic frames, `--sessions 2 --calls 6`) gives *"about 1.4 s per call with the default video guidance (4.0), and about 900 ms with `--set sampler.cfg_video_scale=1.0`"*. It needs about 100 GB of free NVMe for the weights and the packed-weight cache. The checkpoint `runwayml/praxis-1-droid-nvfp4` is stored in BF16 and packed to NVFP4 when it loads. The page describes Praxis-1 as 27B / ~3B active, plus the Wan2.2 video autoencoder and a Qwen3.5-2B text encoder.
- **FLUX 3 Action on Jetson Thor, JetPack 7.2, through LeRobot.** The guide loads the DROID checkpoint (`black-forest-labs/flux-3-action-droid`, `variants/gd`). It checks only that a prediction is produced on the GPU: action shape `(1, 32, 8)`, 32 commands of 7 joint positions plus 1 gripper value. No latency is given. The page names three BFL starting checkpoints: **Base, SO-101 and DROID**. It recommends LoRA task adaptation for SO-101 or compatible Franka setups, and full fine-tuning of the base for other robots.
- **Qwen4 35B-A3B:** *"42.5 GiB on disk and uses about 24 GiB of memory (the 19 GiB n-gram table stays on SSD)"*. It needs at least 85 GB of free NVMe. Context is 1M native, and the page says it can be raised to 1M on AGX Thor. The architecture is described as Gated DeltaNet linear attention plus "Qwen Sparse Attention", with a 2B MTP head.
- **Nemotron 3.5 Bolt E4B 4GB:** *"The Q4_K_M GGUF release targets an approximately 4 GB model memory footprint. Total memory use also depends on context length and runtime overhead."*
- **Muse Glimmer 30B:** *"The official 17GB K-quant build is designed for a 24GB memory envelope."* It runs on AGX Orin and Thor.
- **Nemotron 3 Super 120B-A12B:** the NVFP4 checkpoint *"fits in ~60 GB"*. *"the ~60 GB of weights plus KV cache require the 128 GB SKU"* (Thor T5000).
- **Cosmos3 Edge:** vLLM serves the text reasoner on Thor and AGX Orin. vLLM-Omni on Thor serves *"chunked action inference (32 actions per call)"* and video generation. A `Cosmos3-Edge-Policy-DROID` checkpoint is named.
- **d1-3B / d1-omni-600M:** a Thor example run of the model-card example is printed. No latency appears on these pages. d1-omni-600M takes up to 30 s of 16 kHz audio, and cannot combine images and audio in one request.

## Reading it critically

- **It is a recipe index, not a fit test.** The board ticks follow which snippets exist (see above). Where the page states memory, it is a family-table figure with no context length, precision or runtime attached. The one exception is the Bolt note, which says total use also depends on context length and runtime overhead.
- **The speeds have no conditions.** No power mode, JetPack, image tag, measurement date, run count or variance is given, and c8 is not defined as total or per request. They also measure different weights on different boards (for example NVFP4 on Thor against AWQ-INT4 on Orin for Qwen3.6 27B, per that page's resources). Treat a cell as one vendor run of one configuration.
- **The figures disagree with some cards in places.** Qwen3.5 9B is not ticked for the Orin Nano, yet the chart has Orin Nano llama.cpp figures for it (3.5 tok/s throughput) and for Qwen3.5 4B, whose engines list only vLLM. Qwen3.6 27B's header lists video input, while its "Inputs and Outputs" section says text only.
- **The upstream `vllm/vllm-openai:latest` image is the default on Thor.** That is a moving tag. Re-running a recipe later may give a different vLLM.
- **Robot-relevant entries are few.** Three are tagged VLA: Cosmos3 Edge, FLUX 3 Action and Praxis-1. Two more, Liquid AI's d1 classifiers, are decision models. GR00T is not in the catalogue. It is covered by a separate [tutorial](jetson-ai-lab-groot-n17-on-thor.md).

## Entities mentioned
- [Jetson Thor](../entities/jetson-thor.md) · [Jetson AGX Orin](../entities/jetson-agx-orin.md) · [Jetson Orin NX](../entities/jetson-orin-nx.md) · [Jetson Orin Nano](../entities/jetson-orin-nano.md) · [JetPack](../entities/jetpack.md) · [NVIDIA](../entities/nvidia.md)
- Runtimes: [Ollama](../entities/ollama.md) · [TensorRT Edge-LLM](../entities/tensorrt-edge-llm.md) · [LeRobot](../entities/lerobot.md) · [jetson-containers](../entities/jetson-containers.md) (lineage of the `nvidia-ai-iot` images, not named on the page)
- Models: [Qwen](../entities/qwen.md) · [Gemma 4](../entities/gemma4.md) · [Gemma 3](../entities/gemma3.md) · [Nemotron](../entities/nemotron.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) · [FLUX 3](../entities/flux-3.md) · [Praxis-1](../entities/praxis-1.md) · [d1](../entities/liquid-d1.md) · [Mistral AI](../entities/mistral-ai.md) (Ministral 3) · [OpenAI](../entities/openai.md) (GPT OSS)
- Makers: [Black Forest Labs](../entities/black-forest-labs.md) · [Runway](../entities/runway.md) · [Liquid AI](../entities/liquid-ai.md) · [SO-101](../entities/so-arm101.md) (FLUX 3 Action checkpoint) · [DROID](../entities/droid.md)

## Concepts touched
- [VLA models](../concepts/learning/vla-models.md) · [World-action model](../concepts/world-models/world-action-model.md) · [Mixture of experts](../concepts/learning/mixture-of-experts.md) · [Decision models](../concepts/agents/decision-models.md)
- [On-device and on-robot agents](../syntheses/agents/on-device-and-on-robot-agents.md)

## Leads (primary sources named on the page, not ingested)
- Model weights and cards linked as "View on HuggingFace" on each model page, for example `nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB`, `nvidia/Cosmos3-Edge`, `runwayml/praxis-1-droid-nvfp4`, `black-forest-labs/flux-3-action-droid`, `LiquidAI/d1-3B` and `LiquidAI/d1-omni-600M`, and `openai/gpt-oss-20b`.
- The Cosmos Reason 2 GGUFs come from a community Hugging Face account (`Kbenkhaled/Cosmos-Reason2-2B-GGUF:Q8_0`, `…-8B-GGUF:Q4_K_M`), not an NVIDIA one. Check their provenance before use.
- NGC checkpoints: `nim/nvidia/cosmos-reason2-2b:1208-fp8-static-kv8`, `nim/nvidia/cosmos-reason2-8b:1208-fp8-static-kv8`, `nim/nvidia/cosmos3-nano-reasoner:modelopt-nvfp4-full-quantize-final_format_fix`.
- Container images: `ghcr.io/nvidia-ai-iot/{vllm,llama_cpp,tensorrt_edge_llm}`, `vllm/vllm-omni:cosmos3`. GitHub: `runwayml/praxis-1-oss`. The TensorRT Edge-LLM helper script at `jetson-ai-lab.com/code-samples/tensorrt_edge_llm/run_nemotron35_lightning.sh`.
- The site's setup guide (`/tutorials/getting-started-with-jetson`), linked from every recipe.

## Open questions
- What power mode, JetPack and image version produced the chart, and is c8 total or per request?
- Do the T4000 and Orin NX ticks rest on any test, given that there are no recipes for those boards?
- How are the NVFP4 weights in the Qwen4 35B-A3B AGX Orin recipe executed on Orin? The page does not say.
- FLUX 3 Action and Praxis-1 latency on Thor at an action-chunk level, closed-loop.
