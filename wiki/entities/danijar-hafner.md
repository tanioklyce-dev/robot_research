---
title: Danijar Hafner
type: entity
subtype: person
created: 2026-07-09
updated: 2026-11-29
sources: 7
tags: [hafner, dreamer, planet, daydreamer, mbrl, world-model, rssm, deepmind]
---

# Danijar Hafner

The researcher whose through-line **is** the imagination-training branch of model-based RL — first author or co-first across the whole [Dreamer](dreamer.md) arc (DeepMind / U. Toronto / UC Berkeley collaborations). Creating this page closes the TBD on the [Dreamer entity](dreamer.md).

## The arc (all first-/co-first-authored, all ingested)

| Year | Work | Contribution |
|---|---|---|
| 2019 | [PlaNet](../sources/planet-paper.md) | the **RSSM** + planning (CEM) in latent space; ~200× sample-efficiency vs A3C |
| 2020–21 | Dreamer V1/V2 | actor-critic **in imagination** on the RSSM (not separately ingested; see [Dreamer](dreamer.md)) |
| 2022 | [DayDreamer](../sources/daydreamer-paper.md) | Dreamer on **4 real robots, no simulator** — A1 walks in 1 hour |
| 2023–25 | [DreamerV3](../sources/dreamer-v3-paper.md) | one config across 150+ tasks; Minecraft diamonds from scratch |

The consistent bet: a learned generative dynamics model + policy learning inside it beats both model-free RL (sample cost) and simulators (fidelity/adaptation) — the position [DayDreamer](../sources/daydreamer-paper.md) states most sharply.

## Embo (2026-11)

Hafner is a co-founder of [Embo](embo.md), which announced a $110M seed round on 2026-11-23 to build a world-model "robot brain" for humanoids: video pretraining, practice in imagination, RL post-training ([launch post and a16z announcement](../sources/embo-introducing-embo.md)). It is the Dreamer recipe aimed at physical robots; nothing has been shown yet.

## Related

- [Dreamer / DreamerV3](dreamer.md) — the method family; [World model](../concepts/world-models/world-model.md) — the concept his line anchors.
- Downstream of his RSSM: [S5WM](../sources/s5wm-paper.md) (replaces it), [EAWM](../sources/eawm-paper.md) (re-targets its objective).

## Mentioned in
- [Introducing Embo / Investing in Embo (2026-11-23)](../sources/embo-introducing-embo.md) — named by a16z as co-founder of Embo, a $110M-seed world-model robotics startup.
- [Third World Modeling Workshop, Chicago Booth 2026](../sources/chicago-booth-world-modeling-workshop-2026.md) — *"Predict Everything"* keynote on Dreamer 4, plus the panel where he reports that explicitly representing the full belief state lost to sampling from a probabilistic model.

- [PlaNet paper](../sources/planet-paper.md) — first author.
- [DayDreamer paper](../sources/daydreamer-paper.md) — co-first author.
- [DreamerV3 paper](../sources/dreamer-v3-paper.md) — first author.
