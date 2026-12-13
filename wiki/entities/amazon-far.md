---
title: Amazon FAR (Frontier AI & Robotics)
type: entity
subtype: lab
created: 2026-12-13
updated: 2026-12-13
sources: 2
tags: [amazon-far, amazon, far-1, foundation-model, navigation, robot-learning, research-lab]
---

**Amazon FAR (Frontier AI & Robotics)** — Amazon's robotics research group, publishing at far.amazon. Its stated mission is "to build general-purpose robots that can be safe and useful everywhere in the world, including in environments that were not mapped beforehand" ([FAR-1 Navigation](../sources/amazon-far-1-navigation-blog.md)).

## FAR-1

**FAR-1** is FAR's base model, described as "a strong base omni model to build robot policies on top of" in a post that preceded FAR-1 Navigation by about a week ([FAR-1 Navigation](../sources/amazon-far-1-navigation-blog.md)). That base-model post is **not ingested**, so what "omni" covers, the model size, and whether weights are available are not established here. What the navigation post does say about the base model:

- Its pre-training already includes **more than 100,000 hours of real-world navigation video** mixed with a general VLM mixture; FAR chose to put navigation into pre-training rather than post-train an existing VLM.
- Both mixtures help navigation: navigation-only pre-training + SFT averages 72.6% on FAR's 10-benchmark suite, full pre-training + SFT 78.7%.
- Scaling pre-training from 0.05T to 4.50T tokens raised mean success after SFT from 71.2% to 76.0%.

### FAR-1 Navigation (2026-12-11)

A generalist navigation model on FAR-1: point, image and object goals, human tracking and language instructions from **one 90° pinhole RGB camera**, trained by pre-training → SFT on curated expert demonstrations (clearance-aware paths, prompt-conditioned routes, scripted mistakes with supervised corrections) → GRPO RL with one shared reward. FAR reports higher success than the best prior navigation model on all 10 of its benchmarks after RL, and near-parity with the best frontier VLM setting (GPT-6.2 Astra at maximum effort, 89.0 vs 87.6 average) at about 1/70 of the estimated cost per decision. All results are simulated benchmarks; real-robot deployment is the stated next step. No weights or code ([FAR-1 Navigation](../sources/amazon-far-1-navigation-blog.md)). Detail: the [source page](../sources/amazon-far-1-navigation-blog.md) and [visual navigation policies](../concepts/robotics/visual-navigation-policies.md#a-third-approach-navigation-inside-base-model-pre-training-far-1-navigation-2026-12).

## Other work in the wiki

- **[RPG](rpg.md)** (Reconstruct, Practice, Go Real; arXiv 2610.02204) — a [UC Berkeley](uc-berkeley.md) and Amazon FAR paper that improves an agent-as-policy robot system by rewriting its skill library and system prompt through practice in simulation ([RPG paper](../sources/rpg-guided-self-improvement-paper.md)).

## Stated direction

"Next, we will bring our navigation capabilities to power real robots at scale", and navigation "should be deeply integrated with locomotion and manipulation in a unified policy" ([FAR-1 Navigation](../sources/amazon-far-1-navigation-blog.md)). The post names Amazon's fulfillment-network mobile robots as an example of the pre-mapped, single-purpose navigation FAR wants to move beyond.

## Related

- [Amazon Astro](amazon-astro.md) — Amazon's consumer home robot (separate product line; no stated link to FAR in the sources).
- [Visual navigation policies](../concepts/robotics/visual-navigation-policies.md) · [Flexion Robotics](flexion.md) (another company arguing for RL post-training, Dec 2026).

## Open questions

- **The FAR-1 base-model post** (far.amazon/blog/far-1-base/) is un-ingested; see [backlog](../backlog.md).
- Team, size, leadership and history of the group are not established by anything ingested.
- Whether FAR-1 or FAR-1 Navigation weights are or will be released.

## Mentioned in

- [FAR-1 Navigation: an open-world generalist navigator](../sources/amazon-far-1-navigation-blog.md) — primary.
- [Reconstruct, Practice, Go Real (RPG)](../sources/rpg-guided-self-improvement-paper.md) — affiliation.
