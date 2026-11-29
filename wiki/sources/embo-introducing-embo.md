---
title: "Introducing Embo (company post) and Investing in Embo (a16z)"
type: source
url: https://embo.com/introducing-embo
investor_url: https://a16z.com/announcement/investing-in-embo/
local_path: raw/2026-11-23-embo-introducing-embo-and-a16z.txt
sha256: 6f04f0de14bc94526d99b9ae3bbeeddbf6ec69219fc4d145771c4901ce2d966f
capture: bundle
author: Embo; Justine Moore, Raghu Raghuram and Matt Bornstein (Andreessen Horowitz)
published: 2026-11-23
ingested: 2026-11-29
format: "company launch post (~500 words) and the lead investor's announcement (~2,300 words with page chrome), text extracted and bundled"
tags: [embo, world-model, humanoid, funding, seed-round, a16z, nvidia, dreamer, danijar-hafner, video-pretraining, reinforcement-learning, vendor-source]
---

# Introducing Embo (2026-11-23)

## Summary

[Embo](../entities/embo.md) came out of stealth with a **$110M seed round led by Andreessen Horowitz**, with Khosla Ventures, DST Global, NVIDIA and other strategic investors. It is building one model, a "robot brain" for humanoids, on the world-model recipe: pretrain on internet video, practise in imagination, fine-tune on a robot fleet. The founders, named by a16z, are [Danijar Hafner](../entities/danijar-hafner.md) ([Dreamer](../entities/dreamer.md)) and Wilson Yan (VideoGPT).

It is a statement of approach. There is no model, result, robot or customer in either post.

## Key claims

### The company's post
- The problem as Embo states it: *"Today's robot skills are fragile."* Demonstrations *"cannot cover every object or situation a robot will encounter."*
- **The recipe:** *"one unified model, pretrained from scratch at internet scale, finetuned on robot experience from our humanoid fleet, and post-trained by reinforcement learning."*
- World models serve two jobs: video prediction teaches objects, physics and how tasks unfold; and they *"provide a training ground for self-improvement at scale"*, with the model practising motor skills *"in diverse imagined scenarios."*
- The architecture is said to handle *"the information density of streaming video and high-frequency motor skills that language models lack."*
- Team background: Dreamer, VideoGPT and Diffusion Forcing; Google DeepMind, Meta Superintelligence Labs, NVIDIA Cosmos, UC Berkeley and MIT; infrastructure to train multimodal models *"across 70,000 GPUs."*
- Round: $110M seed, led by a16z, with Khosla Ventures, DST Global and NVIDIA.

### The a16z post
- Names the founders: Danijar Hafner, for whom *"world model agents have been a decade-long pursuit"*, and Wilson Yan.
- Cites Dreamer 4 learning to obtain diamonds in Minecraft from previously collected data, *"training its behavior entirely through imagined experience."*
- Describes the product as *"the brain for the humanoid workforce."*

> [!note] What is not disclosed
> Valuation, headcount, location, which humanoid hardware the "fleet" is, its size, and any timeline. "Pretrained from scratch" means no VLM backbone, which sets Embo apart from the VLA-based stacks in this wiki, but nothing is shown.

## Entities mentioned

- [Embo](../entities/embo.md) — new entity page.
- [Danijar Hafner](../entities/danijar-hafner.md), [Dreamer](../entities/dreamer.md)
- [NVIDIA](../entities/nvidia.md) — investor; [NVIDIA Cosmos](../entities/nvidia-cosmos.md) — team background.

## Concepts touched

- [World model](../concepts/world-models/world-model.md) — imagination training as the route to robustness.
- [World-action models](../concepts/world-models/world-action-model.md) — a from-scratch unified video-and-action model.
- [Real-world robot RL](../concepts/learning/real-world-robot-rl.md) — RL as the post-training stage.

## Open questions

- Dreamer's results are in games and simulation with collected data. Whether imagination training transfers to contact-rich humanoid manipulation is the bet, and the wiki's evidence on video world models as policy trainers is mixed ([what world models are measurably good for](../syntheses/world-models/what-world-models-are-measurably-good-for.md)).
- Generative video prediction, not a joint-embedding approach: Embo sits on the opposite side of the pixel-versus-latent argument from [JEPA](../concepts/world-models/jepa.md)-based work.
- Does Embo build humanoids or buy them?
