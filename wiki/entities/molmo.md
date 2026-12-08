---
title: Molmo
type: entity
subtype: vlm
created: 2026-07-17
updated: 2026-12-07
sources: 14
tags: [molmo, molmo2, molmo3, vlm, allen-institute, ai2, pixmo, open-weights, open-data, pointing, vla-backbone]
---

# Molmo

**Molmo** (*Multimodal Open Language MOdel*) is a family of **[vision-language models](../concepts/learning/vla-models.md)** from the **Allen Institute for AI (Ai2)** ([Deitke et al. 2024](../sources/molmo-pixmo-paper.md)), distinguished by being **fully open** — open *weights and* open training *data* (the PixMo datasets) — rather than open-weights-but-closed-data. It is the VLM backbone under **[MolmoAct](molmoact.md)**.

> [!note] Successor: [Molmo 3](molmo3.md) (2026-12-03)
> The third generation (4B and 8B) adds a pointing head, native segmentation, depth, normals, camera FoV, 3D boxes and multi-view correspondence. It does not predict robot actions itself ([model card](../sources/molmo3-8b-model-card.md)).

## Why it matters in this wiki

Molmo appears here as the **backbone of [MolmoAct](molmoact.md)**, the Allen Institute VLA baseline in the wiki's [LIBERO](libero.md) table. Two properties make Molmo a natural VLA backbone:

- **Pointing.** Molmo's signature capability is **pointing to pixels** — outputting 2D image coordinates to reference objects. That is directly action-grounding-relevant: a VLM that can point at "the mug" is a short step from a policy that can act on it, which is the lineage MolmoAct's "reason in space" framing builds on.
- **Fully-open provenance.** PixMo training data is **human-collected, not distilled from proprietary VLMs** (dense captions via speech, free-form Q&A, 2D point annotations). This puts Molmo in the same "open-data" spirit as the wiki's other reproducibility-first VLA work ([SmolVLA](smolvla.md), [LeRobot](lerobot.md)), and contrasts with the closed-data backbones (PaliGemma, Gemma3) used by π0 / π0.7.

Among the wiki's [VLM backbones for VLAs](../concepts/learning/vla-models.md), Molmo is the **Allen-Institute open-data** option, sitting alongside NVIDIA's [Eagle](eagle-vlm.md), Google's [PaliGemma](paligemma.md)/[Gemma3](gemma3.md), and Hugging Face's [SmolVLM-2](smolvlm.md).

The distillation-free data recipe pays off: the **Molmo-72B** model **tops academic benchmarks** in its openness class and ranks **2nd by human preference behind GPT-4o**, beating Claude 3.5 Sonnet and Gemini 1.5 Pro/Flash ([Deitke et al. 2024](../sources/molmo-pixmo-paper.md)).

## Family

- **MolmoE-1B** — **[OLMoE-1B-7B](olmoe.md)** mixture-of-experts backbone; ~GPT-4V.
- **Molmo-7B-O** — **[OLMo-7B](olmo.md)** backbone (the fully-open one).
- **Molmo-7B-D** — **Qwen2-7B** backbone (the "demo" model); 7B-O/7B-D land between GPT-4V and GPT-4o.
- **Molmo-72B** — **Qwen2-72B** backbone; the flagship / top scorer.
- Common design: **preprocessor (multi-crop) → ViT vision encoder → connector (pool + project) → decoder LLM**. Default encoder is **OpenAI CLIP ViT-L/14@336**; a 100%-open variant swaps in **MetaCLIP + OLMo**. Trained on the **PixMo** data suite.
- **Molmo2** (Clark et al. 2026) — the next-generation VLM (4B, **SigLIP2 ViT** encoder). Its embodied-reasoning fine-tune **[Molmo2-ER](molmo2-er.md)** is the backbone of **[MolmoAct2](molmoact2.md)**, and (per the [MolmoAct2 paper](../sources/molmoact2-paper.md)) surpasses GPT-5 and Gemini-ER 1.5 on 13 embodied-reasoning benchmarks. The Molmo2 primary is not yet directly ingested.
- **[Molmo 3](molmo3.md)** (2026-12-03) — 4B (Qwen3-4B-Instruct-2507) and 8B (Qwen3-8B), both with a SigLIP 2 so400m encoder. Replaces text-coordinate pointing with an attention-based pointing head (from MolmoPoint), adds a native segmentation head with a presence confidence, and outputs depth, surface normals, camera FoV, 3D boxes, multi-view correspondence, affordances, DoPoints and trajectories. Keeps Molmo2's general image and video scores except long video ([Ai2 blog](../sources/ai2-molmo3-blog.md); [model card](../sources/molmo3-8b-model-card.md)).

## Pointing, arrived at twice

**[Moondream](moondream.md)** — an unrelated Apache-2.0 small-VLM line from M87 Labs — ships **Point** and **Detect** as first-class operations too. Two independent small-VLM programs converged on **pointing as the primitive that makes a VLM useful to a robot**, and neither is a VLA. Worth noting because it suggests the capability is being selected for by the downstream use case rather than by any one lab's taste.

A third, closed program has since built on the same idea: [Mistral AI](mistral-ai.md)'s [Robostral Navigate](../sources/robostral-navigate-paper.md) initializes from an in-house VLM "specialized for grounding tasks such as pointing," then turns **pointing into the navigation action**. Its training recipe (episode packing behind a tree attention mask) credits **Molmo2**'s shared-context masking as the inspiration.

## As a hierarchical planner: ToyBlocks (2026-11-06)

In [ToyBlocks](toyblocks.md), a fine-tuned **Molmo 2** (`allenai/Molmo2-4B-tb`) is the high-level planner. It chooses a skill and **points** at the target block, and ManiFlow executes. This is the same pointing primitive, now used as the interface between planner and controller. On three-letter spelling stacks the hierarchy succeeds in 55.5% of sim episodes and 15/30 real ones (Franka FR3, easiest setting, zero-shot) ([Ai2 blog](../sources/ai2-toyblocks-blog.md)).

## Related

- [MolmoAct](molmoact.md) / [MolmoAct2](molmoact2.md) — the VLAs built on Molmo / Molmo2-ER; the reason this entity exists.
- [Molmo2-ER](molmo2-er.md) — the embodied-reasoning fine-tune of Molmo2.
- [Molmo 3](molmo3.md) — the successor generation (2026-12); spatial and 3D grounding; not an action model.
- [VLA models](../concepts/learning/vla-models.md) — Molmo is a VLM backbone in the VLA taxonomy.
- [PaliGemma](paligemma.md) / [Gemma3](gemma3.md) / [SmolVLM-2](smolvlm.md) / [Eagle](eagle-vlm.md) — the other VLA VLM backbones tracked in the wiki.

## Open questions

- Both open backbones are now filed — dense **[OLMo](olmo.md)** and the MoE **[OLMoE](olmoe.md)** (behind MolmoE-1B); the closed-data [Qwen2](qwen.md) backbones remain the contrast case.
- Does Molmo's pointing capability feed MolmoAct's action grounding directly (point → act), or only indirectly? Resolvable when the [MolmoAct](molmoact.md) paper (2508.07917) is filed.

## Mentioned in
- [Gemini Robotics: Bringing AI into the Physical World](../sources/gemini-robotics-report-2025.md) — pointing comparison: Gemini Robotics-ER beats Molmo 72B on Paco-LVIS and Pixmo-Point; Molmo 72B keeps Where2Place (63.8 vs 45.0).

- [Molmo and PixMo paper (Deitke et al. 2024)](../sources/molmo-pixmo-paper.md) — the primary source.
- [MolmoAct](molmoact.md) — the VLA that uses Molmo as its backbone.
- [MolmoAct2 paper (Fang, Duan et al. 2026)](../sources/molmoact2-paper.md) — Molmo2 / Molmo2-ER lineage.
- [MolmoAct paper](../sources/molmoact-paper.md) — Molmo's VLM pointing generates the visual-trace annotations (box-based detectors collapse to box centers); the ARM line is the robotics application of the Molmo recipe.
- [Robostral Navigate paper](../sources/robostral-navigate-paper.md) — pointing as a navigation action; Molmo2 masking inspired its prefix-tree training.
- [ToyBlocks (Ai2 blog)](../sources/ai2-toyblocks-blog.md) — Molmo 2 as the pointing high-level planner over ManiFlow.
- [Molmo 3 (Ai2 blog)](../sources/ai2-molmo3-blog.md), [Molmo3-8B model card](../sources/molmo3-8b-model-card.md), [Molmo3 tech report](../sources/molmo3-tech-report.md) — the third generation; pointing moves from text coordinates to a pointing head.
