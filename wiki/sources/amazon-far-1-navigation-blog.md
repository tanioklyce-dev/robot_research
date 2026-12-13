---
title: "FAR-1 Navigation: an open-world generalist navigator (Amazon FAR blog)"
type: source
url: https://far.amazon/blog/far-1-navigation/
fetch_url: https://far.amazon/blog/far-1-navigation/
capture: bundle
local_path: raw/2026-12-13-amazon-far-1-navigation-blog.md
sha256: 289cf0425f23ed9bae419f45894b34c8261dac09795e21852626165d90ebc592
author: "FAR Technical Staff (Amazon FAR, Frontier AI & Robotics); no individual names"
published: 2026-12-11
ingested: 2026-12-13
venue: "Amazon FAR blog (far.amazon). Follows the FAR-1 base-model post (far.amazon/blog/far-1-base/, not ingested)"
format: "blog post with interactive charts. Capture = visible post text plus the chart data the page loads from its own data files (benchmark table, stage ablation, pre-training scaling, inference-cost comparison), transcribed to tables. Videos, rollout viewer and the 'Can you beat FAR-1 Navigation?' game not captured"
license: "not stated; no weights, code or licence mentioned in the post"
tags: [amazon-far, far-1, navigation, visual-navigation, vln, objectnav, imagenav, pointnav, human-tracking, generalist-navigation, monocular-rgb, pretraining-scaling, sft, grpo, rl-post-training, frontier-vlm-baselines, sim-only-evaluation]
---

# FAR-1 Navigation: an open-world generalist navigator (Amazon FAR)

## Summary

[Amazon FAR](../entities/amazon-far.md) (Frontier AI & Robotics) presents **FAR-1 Navigation**, a navigation model built on its FAR-1 base "omni model", which an earlier post introduced. One model handles five navigation task types (point goal, image goal, object goal, human tracking, language-instruction following) from **one standard pinhole camera with a 90° horizontal field of view**, with no pre-built map. It is trained in three stages: **pre-training** that already mixes in more than 100,000 hours of real-world navigation video alongside a general VLM mixture; **supervised fine-tuning** on curated expert demonstrations (clearance-aware paths, prompt-conditioned behaviour, scripted mistakes with supervised corrections); and **on-policy RL with GRPO** under one reward shared across tasks. On 10 benchmarks the post reports higher success than the best prior navigation model on every one after RL, and already competitive results after SFT alone. It also benchmarks frontier VLMs (GPT and Claude models at several reasoning-effort settings) on the same suite and reports them strong navigators, with FAR-1 Navigation near their best scores at a small fraction of their estimated per-decision cost. **All results are company-reported and from simulated benchmarks.** The post names no model size, releases no weights or code, refers to a technical report it does not link, and shows no real-robot results: deployment on real robots is listed as the next step.

## Key claims

**Framing** (§ Open-world and generalist navigation)
- Deployed navigation systems "oftentimes 1/ require pre-mapping of the operating environment, and 2/ generally only perform one specific type of navigation." FAR's target is **open-world** (navigate a new environment by exploring and integrating information on the fly) and **generalist** (language destinations, following a person, finding an object specified by an image, behaviour adjusted by a prompt).
- Mission statement: "build general-purpose robots that can be safe and useful everywhere in the world, including in environments that were not mapped beforehand."

**Benchmarks and headline results** (§ FAR-1 Navigation is a new SoTA navigation model; chart data)
- 10 benchmarks in 5 categories: ABot-N indoor and outdoor (PointNav), Gibson (ImageNav), HM3D (InstanceImageNav), OVON seen and unseen (ObjectNav), EVT-Bench STT and DT (human tracking), R2R-CE and RxR-CE English (VLN).
- Success after SFT → after RL, against the best prior navigation model the post lists:

| Benchmark | After SFT | After RL | Prior best (model, conditions per the post) |
|---|---:|---:|---|
| ABot-N indoor | 95.8 | 99.2 | 95.4 (ABot-N1, three RGB views) |
| ABot-N outdoor | 77.8 | 93.3 | 92.9 (ABot-N1, three RGB views) |
| Gibson ImageNav | 97.0 | 96.7 | 93.1 (AnyImageNav, RGB-D + pose) |
| HM3D InstanceImageNav | 87.7 | 92.5 | 82.6 (AnyImageNav, RGB-D + pose) |
| OVON seen | 61.0 | 71.7 | 64.8 (Alpamayo 2 Edge, monocular RGB) |
| OVON unseen | 58.2 | 65.8 | 63.3 (Alpamayo 2 Edge, monocular RGB) |
| EVT STT | 91.7 | 97.9 | 92.1 (CoMaTrack, multi-view RGB) |
| EVT DT | 79.0 | 90.0 | 82.8 (LightNav-0.5, panoramic RGB) |
| R2R-CE | 71.8 | 82.1 | 79.5 (LightNav-0.5, panoramic RGB) |
| RxR-CE (English) | 67.4 | 82.6 | 80.8 (LightNav-0.5, panoramic RGB; reproduced by FAR with the official "non-sliding" protocol) |

- "After RL, FAR-1 Navigation outperforms prior SoTA across all 10 benchmarks." Several prior bests use more sensing than FAR-1's single 90° camera (three views, panoramic RGB, RGB-D + pose); the post marks them. Gibson is the one benchmark where RL scored slightly lower than SFT (96.7 vs 97.0).
- Other prior models on the radar chart: ABot-N0, Qwen RobotNav (best variants 4B and 8B), and [Robostral](robostral-navigate-paper.md) (77.4 R2R-CE / 75.1 RxR-CE, "pathfinder execution").
- No confidence intervals, episode counts or seeds are given for FAR-1's numbers in the post; the prior-best episode counts it quotes are Gibson 4,200, HM3D 1,000, RxR-CE 3,669.

**Training stages** (§ How FAR-1 Navigation is built; stage chart)
- Average success over the 10 benchmarks by stage: SFT only **66.7%**, navigation-only pre-training + SFT **72.6%**, full pre-training (navigation + VLM mixtures) + SFT **78.7%**, full pre-training + SFT + RL **87.6%**. Both pre-training sources help ("complementary navigation skills").
- The FAR-1 base model "that we released last week already included both sources of data."

**Pre-training scaling** (§ Scaling navigation pre-training)
- Navigation is baked into base-model pre-training rather than post-trained onto an already pre-trained VLM, which the post says ABot-N0, ABot-N1, Qwen RobotNav and LightNav-0 do. Two stated beliefs: diverse data at scale is critical for open-world generalization; pre-training navigation together with other data integrates capabilities better.
- "Learning navigation from more than 100,000 hours of navigation video", "real-world navigation footage spanning diverse indoor and outdoor settings."
- Mean success after SFT rose with pre-training tokens: **71.2% (0.05T), 72.1% (0.13T), 73.4% (0.45T), 74.6% (1.34T), 76.0% (4.50T)**. The chart's data file gives estimated video hours per arm of 2.8k, 7.4k, 25.1k, 74.5k and 249.4k. "We plan to continue scaling up."

**SFT details** (§ Imitation learning goes a long way)
- "At FAR, we have a bias towards simpler methods"; even without RL the model is competitive.
- **Clearance-aware expert paths**: shortest paths graze obstacles, and a student imitating them collides after small errors, so experts plan with a clearance cost.
- **Promptable behaviour**: the same goal yields different expert routes under conditions such as "avoiding traffic" or "avoiding traffic and gardens"; this mattered for benchmarks that penalize socially inappropriate behaviour.
- **Scripted recovery**: experts deliberately make common mistakes (wrong turn, wrong object, losing the tracked person), per-action noise emulates controller error, the expert replans from the robot's actual pose every frame, and **only the corrective actions are supervised**.

**RL** (§ On-policy optimization with RL)
- SFT trajectories all come from experts, so the policy never sees where its own choices lead (a late turn, a STOP a meter short, re-searching a room). RL uses "a simple GRPO formulation … with a unified reward function for all navigation tasks"; task instances whose attempts all succeed or all fail are resampled to get groups with mixed outcomes.

**Frontier VLMs** (§ Maximizing intelligence with minimum effort; cost chart data)
- "The most surprising finding is that frontier VLMs are already strong navigators … stronger performance than previous SoTA navigation models given sufficient reasoning effort." FAR-1 Navigation and frontier VLMs such as GPT-6.2 Astra "both approach the performance ceiling on most benchmarks", and FAR-1 does so "with a much lower inference budget."
- Cost chart, average over the 10 benchmarks (success %, estimated USD per decision): **FAR-1 87.6 at 0.00116**; GPT-6.2 Astra (max effort) 89.0 at 0.0825; Claude Fable 5.2 (max) 82.9 at 0.247; Claude Opus 5.5 (max) 78.7 at 0.195; GPT-6 Sol and Claude Opus 5 without reasoning about 31. Cost method is deferred to "our technical report", which the post does not link.
- So the best frontier VLM setting averages about 1.4 points above FAR-1 Navigation (the chart data's own gap field says 1.3, presumably from unrounded values), at about 70 times the estimated cost per decision.

**Embodiments and what's next**
- Recorded rollouts "in simulation across 13 different robot embodiments"; an illustrative animation uses a [Unitree G1](../entities/unitree-g1.md).
- "Next, we will bring our navigation capabilities to power real robots at scale"; navigation should ultimately be integrated "with locomotion and manipulation in a unified policy."

> [!warning] Contradiction inside the post: two different "after RL" results
> The stage chart and the cost chart both give FAR-1 an **87.6%** average after RL. The per-benchmark "after RL" values in the SFT-vs-RL comparison average **87.2%**. The cost chart's own per-benchmark FAR-1 values differ from that table (ABot-N indoor 100.0 vs 99.2, ABot-N outdoor 94.5 vs 93.3, Gibson 98.0 vs 96.7, HM3D 93.8 vs 92.5, OVON seen 74.7 vs 71.7, OVON unseen 64.9 vs 65.8, STT 98.3 vs 97.9, DT 87.7 vs 90.0, R2R-CE 83.0 vs 82.1, RxR-CE 81.5 vs 82.6) and average 87.6. The cost comparison was probably run on a different subset or run; the post does not say. The SFT numbers agree (the table averages 78.7, the stage chart's value).

> [!note] The scaling curve and the stage chart do not line up either
> The scaling chart's largest arm (4.50T tokens) reaches **76.0%** after SFT; the stage chart's "Full PT + SFT" is **78.7%**. The post calls the scaling arms "the same pre-training mix" and does not explain the 2.7-point difference (a different SFT budget or checkpoint would explain it, but that is a guess).

## Entities mentioned

- [Amazon FAR](../entities/amazon-far.md) — author; FAR-1 is its base model.
- [Unitree G1](../entities/unitree-g1.md) — illustrative animation only.
- [Habitat](../entities/habitat.md) — R2R-CE / RxR-CE (VLN-CE) are Habitat benchmarks; the post does not name the simulator.
- [Mistral AI](../entities/mistral-ai.md) — Robostral Navigate is a radar-chart baseline.
- [NVIDIA Alpamayo](../entities/alpamayo.md) — "Alpamayo 2 Edge for Robotics" is the OVON baseline (a model card on Hugging Face; not ingested).
- [Qwen](../entities/qwen.md) — Qwen RobotNav is a baseline.
- Named but without wiki pages: ABot-N0 / ABot-N1, AnyImageNav, LightNav-0.5, CoMaTrack.

## Concepts touched

- [Visual navigation policies](../concepts/robotics/visual-navigation-policies.md) — a third approach beside the RAIL and MLLM-VLN lines: navigation inside base-model pre-training.
- [Imitation learning](../concepts/learning/imitation-learning.md) — recovery supervision as a scripted fix for covariate shift.
- [Real-world robot RL](../concepts/learning/real-world-robot-rl.md) — not real-world here; RL post-training with GRPO in simulation.
- [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md) — no intervals or episode counts for the headline numbers.
- [Cross-embodiment transfer](../concepts/learning/cross-embodiment.md) — 13 simulated embodiments.

## Open questions

- **The FAR-1 base-model post** (far.amazon/blog/far-1-base/) is not in the wiki. It should say what "omni model" means, the model size, and what "released" covers (weights or only an announcement).
- **The technical report** the post cites for cost computation is not linked from the post.
- **Model size, inference hardware and control rate** are not stated; "USD per decision" cannot be turned into latency or on-robot feasibility.
- **Real robots.** Every number is from simulated benchmarks; how a single 90° camera holds up on hardware is untested in the post.
- **Which numbers are canonical** for FAR-1 after RL (87.2 or 87.6 average; the per-benchmark values differ between the two charts)?
- **Sensing parity.** Several baselines use panoramic or multi-view RGB, RGB-D or pose; FAR-1 uses less sensing, so the comparison favours the baselines on input, but protocols also differ (FAR reproduced LightNav-0.5's RxR-CE number under the "non-sliding" protocol).
- **Video source and licence** for the >100,000 hours of navigation footage are not described.
