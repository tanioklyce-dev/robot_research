---
title: Embo
type: entity
subtype: company
created: 2026-11-29
updated: 2026-11-29
sources: 1
tags: [embo, world-model, humanoid, startup, funding, dreamer, a16z, nvidia]
---

**Site:** [embo.com](https://embo.com/)

**Embo** — a robotics-AI startup that came out of stealth on 2026-11-23 with a **$110M seed round** led by Andreessen Horowitz, building a world-model "robot brain" for humanoids ([launch post and a16z announcement](../sources/embo-introducing-embo.md)).

## What it says it is building

- **One unified model**, *"pretrained from scratch at internet scale, finetuned on robot experience from our humanoid fleet, and post-trained by reinforcement learning."*
- Video prediction is the pretraining task. The learned world model is then the practice ground: the model rehearses motor skills in imagined scenarios.
- The stated target is generalization: robots that *"work out of the box in unfamiliar scenarios."*

## People and backers

- Founders, per a16z: [Danijar Hafner](danijar-hafner.md), author of the [Dreamer](dreamer.md) line, and Wilson Yan (VideoGPT).
- Team background claimed: Dreamer, VideoGPT, Diffusion Forcing; Google DeepMind, Meta Superintelligence Labs, NVIDIA Cosmos, UC Berkeley, MIT.
- Investors: Andreessen Horowitz (lead), Khosla Ventures, DST Global, [NVIDIA](nvidia.md), unnamed strategics.

## Where it sits

- **A world-model-first bet, with no VLM backbone.** Most generalist policies in this wiki start from a vision-language model ([VLA models](../concepts/learning/vla-models.md)). Embo starts from video.
- **Generative, not joint-embedding.** It predicts video, which puts it with [world-action models](../concepts/world-models/world-action-model.md) and against the [JEPA](../concepts/world-models/jepa.md) position that pixels are the wrong prediction target.
- **RL in imagination as the reliability stage**, the Dreamer recipe scaled up.

> [!note] Nothing to evaluate yet
> No model, benchmark, robot, customer, valuation, headcount or location has been disclosed. Everything above is the company's description of its plan.

## Related

- [Dreamer](dreamer.md), [Danijar Hafner](danijar-hafner.md)
- [World model](../concepts/world-models/world-model.md)
- [The Robot AI industry map](../syntheses/society/robot-ai-industry-map.md)

## Mentioned in

- [Introducing Embo / Investing in Embo](../sources/embo-introducing-embo.md) — the launch post and lead investor's announcement.
