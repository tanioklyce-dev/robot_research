---
title: Evo-1
type: entity
subtype: model
created: 2026-08-04
updated: 2026-12-06
sources: 2
tags: [evo-1, vla, lightweight-vla, efficient-inference, libero]
---

**Evo-1** (Lin et al., CVPR 2026) — a **0.8 B-parameter lightweight [VLA](../concepts/learning/vla-models.md)**; one of the compact-architecture line that reduces model scale while **retaining** a pretrained multimodal backbone.

_Stub — known here only through the [TurboVLA](turbovla.md) comparison table._

| | Params | VRAM | Latency | LIBERO avg |
|---|---:|---:|---:|---:|
| Evo-1 | 0.8 B | 1.7 GB | 137.2 ms | 94.8 |
| [TurboVLA](turbovla.md) | 0.2 B | 0.9 GB | 31.2 ms | 97.7 |

> [!note] The one lightweight comparison that actually separates
> TurboVLA's 97.7 vs Evo-1's 94.8 at n = 2,000 gives **p < 0.001 — it survives** ([audit](../syntheses/platforms/vla-success-rate-audit.md)), unlike its ties with π0.5 and OpenVLA-OFT at the top of the table. Evo-1 is also the sharpest illustration that **small ≠ fast**: at 4× the parameters it is 4.4× slower, because it keeps a pretrained multimodal backbone in the loop. Parameter count and latency are separate axes.

> [!warning] Contradiction
> The latency and memory in the table above (1.7 GB, 137.2 ms) are **TurboVLA's measurements of Evo-1**. Evo-1's own Table 2, as relayed by [Seeed](../sources/seeed-paper-reading-evo-1.md), reports **2.3 GB and 16.4 Hz (about 61 ms)** on an RTX 4090d, faster than π0 and SmolVLA on that card. Hardware and protocol differ and neither paper is ingested as a primary here. "Small ≠ fast" rests on the competitor's number.

## Related
- [SmolVLA](smolvla.md) — the other lightweight reference in this wiki
- [LLM-free VLA](../concepts/learning/llm-free-vla.md) — the alternative Evo-1 does *not* take

## Mentioned in
- [Evo-1 (Seeed deep-dive)](../sources/seeed-paper-reading-evo-1.md) — architecture, two-stage training, and Evo-1's own speed figures.
- [TurboVLA paper](../sources/turbovla-paper.md)
