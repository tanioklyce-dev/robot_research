---
title: Mengye Ren
type: entity
subtype: person
created: 2026-12-05
updated: 2026-12-05
sources: 3
tags: [person, mengye-ren, nyu, agentic-learning-ai-lab, jepa, world-model, planning, test-time-adaptation, latent-geometry, lecun]
---

**Mengye Ren** is a faculty member at **NYU** and runs the **Agentic Learning AI Lab** (agenticlearning.ai; GitHub `agentic-learning-ai-lab`), which publishes its own technical-report series (AGL-TR). In this wiki he is the senior author of a run of NYU JEPA-world-model papers with [Yann LeCun](yann-lecun.md) and first author Ying Wang. Taken together they work through **what makes a latent world model plannable**: first the latent's shape, then adapting it online, then the anti-collapse objective underneath both.

## The NYU line, in order

| Date | Paper | Contribution |
|---|---|---|
| 2026-03 | [Temporal Straightening](../sources/temporal-straightening-paper.md) (ICML 2026) | Curvature penalty so latent trajectories are straight; better-conditioned gradient planning |
| 2026-06 | [AdaJEPA](../sources/adajepa-paper.md) | Test-time adaptation of the world model inside the MPC loop |
| 2026-11 | [Content–Geometry Tradeoff](../sources/content-geometry-tradeoff-paper.md) (AGL-TR-2026-04, first author) | SVReg / Slow SVReg; argues SG's poor geometry is a target-design problem, and plain SVReg beats SG + straightening on hard navigation |

> [!note] A lab correcting its own earlier fix
> The November report is partly a revision of the March one. Temporal straightening was a curvature penalty on a stop-gradient model. The content–geometry report says the stop-gradient target itself is what makes paths jagged, and removing it (with a variance floor) gets smooth paths without a curvature term ([report §5.2](../sources/content-geometry-tradeoff-paper.md)). Both lines are cited as baselines by outside groups ([OpTTA](../sources/optta-paper.md) uses temporal straightening as one of its three base models; [JEPA-TTT](../sources/jepa-ttt-paper.md) and OpTTA both extend AdaJEPA).

## Related

- [Yann LeCun](yann-lecun.md) (co-author on all three), [AdaJEPA](adajepa.md), [content–geometry tradeoff](../concepts/world-models/content-geometry-tradeoff.md), [test-time adaptation](../concepts/learning/test-time-adaptation.md), [gradient-based planning](../concepts/world-models/gradient-based-planning.md).

## Mentioned in

- [Temporal Straightening paper](../sources/temporal-straightening-paper.md)
- [AdaJEPA paper](../sources/adajepa-paper.md)
- [Content–Geometry Tradeoff paper](../sources/content-geometry-tradeoff-paper.md)
