---
title: Gemma3
type: entity
subtype: model
created: 2026-05-25
updated: 2026-12-22
sources: 6
tags: [gemma3, vlm, google, vision-language-model, vla-backbone]
status: stub
---

> [!note] Stub entity
> Filed 2026-05-25 during lint (20 mentions across 8 wiki files). Primary source — Google Gemma3 release ([arXiv 2503.19786](https://arxiv.org/abs/2503.19786), Mar 2025) — **not yet ingested**; deepen when filed.

**Gemma3** — Google's 2025 VLM family; successor to [Gemma](paligemma.md) / Gemma2. **Multi-modal-from-the-start** design with a built-in 400M-parameter vision encoder, multiple param-count variants (1B / 4B / 12B / 27B), and 128K-token context. The default backbone for [π0.7](pi07.md) (which uses the **4 B variant**).

## What we know via the wiki's existing references

- **Architecture**: VLM with **built-in 400M-parameter vision encoder** (vs PaliGemma's separate SigLIP encoder).
- **Variants**: 1B, 4B, 12B, 27B (the 4B is used in π0.7).
- **128K-token context** — enabling MEM-style video history encoding in π0.7.
- **On Jetson (vendor catalogue, 2026-12-22)**: the [Jetson AI Lab catalogue](../sources/jetson-ai-lab-models-catalogue.md) lists Gemma 3 270M, 1B, 4B, 12B and 27B plus **FunctionGemma** (270M, llama.cpp). The 4B/12B/27B use W4A16 weights for vLLM, and the 270M/1B are FP16. Each also has a one-shot `ollama run gemma3:<size>` command. The pages give the 4B/12B/27B as text and image input with a 128K context, and the 270M/1B as text only with a 32K context. Every size is ticked for every board down to the Orin Nano 8GB, because the same Ollama command is offered for all five modules. The catalogue states no memory figure.
- **The backbone for [π0.7](pi07.md)** ([paper](../sources/pi07-paper.md)) — Gemma3 4B + 860 M flow-matching action expert + MEM video-history encoder = 5 B total params. The vision encoder is also initialized from Gemma3 and follows the **MEM video history encoder design** (temporal + spatial compression).

## Why it matters in this wiki

- **Backbone of the wiki's strongest 2025 VLA** ([π0.7](pi07.md)). Filing closes 20 mentions across 8 files.
- **Architectural inflection from PaliGemma → Gemma3**: separate-vision-encoder → built-in-vision-encoder. Worth noting as a design-pattern shift in VLA backbones.

## Related

- [Gemma 4](gemma4.md) — successor (2026); first MoE variant + multimodal E2B/E4B edge variants.
- [π0.7](pi07.md), [π*0.6](pistar06.md) — primary downstream users.
- [PaliGemma](paligemma.md) — predecessor; backbone of π0.
- [SmolVLM-2](smolvlm.md) — Hugging Face's smaller alternative for SmolVLA.
- [VLA models](../concepts/learning/vla-models.md) — broader concept.

## Code & weights

- Project page: https://ai.google.dev/gemma
- HF: `google/gemma-3-1b-it`, `google/gemma-3-4b-it`, `google/gemma-3-12b-it`, `google/gemma-3-27b-it`.

## Open questions

- **Primary source not yet ingested.** When it lands, deepen with architecture diagram, vision-encoder specifics, multi-modal training-data mixture, and benchmark numbers.
- **Gemma3 vs PaliGemma 2/3** — relationship and naming clarity needed.
- **Multimodal capabilities specifics** — input modalities, video, audio: not in this wiki yet.

## Mentioned in

- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — five Gemma 3 sizes plus FunctionGemma, with serve and Ollama commands.
- [Bringing AI Closer to the Edge and On-Device with Gemma 4 (NVIDIA blog)](../sources/nvidia-gemma-4-edge-blog.md)
- [Taking Flight with Dialogue: Natural Language Control for PX4-based Drone Agent (Lim et al. 2025)](../sources/taking-flight-with-dialogue-px4-drone-agent.md)
- [π*0.6: a VLA That Learns From Experience (Physical Intelligence, 2025)](../sources/pistar06-paper.md)
- [π0.7: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities (Physical Intelligence, 2025)](../sources/pi07-paper.md)
- [Sparks of Weight-Space Programming](../sources/sparks-of-weight-space-programming.md) — Gemma 3 270M is the sycophancy testbed, where GPT-6 Astra fails from the weights alone, and the null result for math editing.
