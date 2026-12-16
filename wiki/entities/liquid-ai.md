---
title: Liquid AI
type: entity
subtype: company
created: 2026-10-13
updated: 2026-12-16
sources: 3
tags: [liquid-ai, foundation-models, decision-model, d1, efficient-inference]
---

**Liquid AI** is a foundation-model company. In this wiki it appears as the maker of **[d1](liquid-d1.md)**, which it calls a **decision model**: a model that returns answer probabilities in one forward pass instead of generating text ([d1 blog](../sources/liquid-ai-d1-decision-model-blog.md)).

## Products in the wiki
- **[d1](liquid-d1.md)** (2026-10-05): text + image decision model. API at $0.04 / M input tokens, also on Vercel and OpenRouter. Open-weight versions followed from 2026-10-07 ([open d1](../sources/liquid-ai-open-d1-models.md)).
- **LFM3** (report dated 2026-11-30): 2B-class open-weight models for text, vision, audio, omni-modal input and decisions on one 1.73B backbone. A manipulation fine-tune covers 15 embodiments and reports 96.2% on [LIBERO](libero.md) ([LFM3 report](../sources/liquid-ai-lfm3-technical-report.md), partially read).

> [!note] Thin page
> The company's background is not covered by any ingested source. The open d1 models are built on Liquid's LFM line: d1-3B on LFM2.5-VL-3B and d1-2B on LFM3-VL-2B ([open d1](../sources/liquid-ai-open-d1-models.md)). The API model's base is not stated.

## Mentioned in
- [Open d1 (blog, model card, licence)](../sources/liquid-ai-open-d1-models.md)
- [LFM3 Technical Report](../sources/liquid-ai-lfm3-technical-report.md)
- [MeMo: Memory as a Model](../sources/memo-memory-as-a-model-paper.md) — a Liquid AI co-author; LFM2.5-1.2B tested as a memory model, within a few points of Qwen2.5-1.5B and Gemma3-1B.
- [NAT VLA (Seeed deep-dive)](../sources/seeed-paper-reading-nat-vla.md) — NAT weights under the LFM Open License.
- [Introducing d1 (Liquid AI blog)](../sources/liquid-ai-d1-decision-model-blog.md)
