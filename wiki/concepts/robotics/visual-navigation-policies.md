---
title: Visual navigation policies (GNM → ViNT → NoMaD → LogoNav → OmniVLA)
type: concept
created: 2026-09-11
updated: 2026-12-13
sources: 12
tags: [navigation, far-1-navigation, pretraining-scaling, visual-navigation, goal-conditioned, topological-memory, gnm, vint, nomad, logonav, omnivla, berkeley, rail, cross-embodiment, sidewalk-robot, normalized-actions, modality-dropout]
---

# Visual navigation policies

**Visual navigation policies** are end-to-end networks that map a monocular camera stream and a goal — a **goal image**, a **relative 2-D pose / GPS waypoint**, or **language** — to short-horizon waypoint or velocity commands, with no map, [LiDAR](lidar.md), or explicit localization. The dominant open line is Berkeley RAIL's ([Shah](../../entities/dhruv-shah.md), [Hirose](../../entities/noriaki-hirose.md), [Levine](../../entities/sergey-levine.md)), 2022–2025, now fully ingested.

## The lineage

| Model | Venue | Params / data | Goal | What it added | Headline number |
|---|---|---|---|---|---|
| **[GNM](../../sources/gnm-paper.md)** | ICRA 2023 | MobileNetv2 / 60–70 h, 6 robots | image | **normalized waypoint action space** + **embodiment context** (k = 5 past frames) → one policy drives any ground robot | LoCoBot 0.96 vs 0.62 single-robot; drives a Tello quadrotor with no aerial data |
| **[ViNT](../../sources/vint-paper.md)** | CoRL 2023 oral | 31M Transformer / >100 h, 8 robots | image (+ soft-prompt adaptation to GPS, routing) | goal-fusion token; **318M subgoal-image diffusion** + physical search for exploration; fine-tune in <1 h; emergent road/hallway preference | 1.27 km GPS-guided, 0.95 success; Go1 zero-shot 45 m |
| **[NoMaD](../../sources/nomad-paper.md)** | ICRA 2024 | 19M / GNM + SACSoN >100 h | image or **none** | **goal masking** + **action diffusion** — one policy explores and goal-reaches; deletes the image-diffusion subgoal model | exploration 98% / 0.2 collisions vs 77% / 1.7 at 335M |
| **[MBRA / LogoNav](../../sources/mbra-paper.md)** | RA-L 2025 | EfficientNet+Transformer / +700 h FrodoBots | **GPS pose (~50 m)** | **model-based relabeling** of noisy crowdsourced actions; 300+ m routes | 0.857 vs 0.619 GS; raw-action imitation 0.000 |
| **[LeLaN](../../sources/lelan-paper.md)** | CoRL 2024 | ~50M ResNet-FiLM+Transformer / 130 h **action-free** video (82.5 h YouTube, 32 countries) | **language** (object) | labels *and* actions synthesized (SAM → CogVLM → GPT-3.5; NoMaD + depth for actions); 54 ms on Orin | 0.89 vs 0.67 best baseline over 1,050 trials; YouTube data never saturates |
| **[CAST](../../sources/cast-paper.md)** | arXiv 2025-08 | PaliGemma 3B / GNM + 86K counterfactual chunks | language (complex) | **counterfactual labels** to defeat posterior collapse; audited labels ~60–70% correct | +27 pts over the same VLA on hindsight labels; 2× on manipulation with distractors |
| **[OmniVLA](../../sources/omnivla-paper.md)** | arXiv 2025-09 | OpenVLA 7B (LoRA) / 9,500 h, 10 platforms (91% BDD-V dashcam) | image, pose, **language**, any combination | **modality dropout**; composed "where + how" goals; satellite adaptation by swapping one encoder | language 0.73 vs 0.43; composed task 0.80; 50M edge model ties on pose/image |

Adjacent RAIL work the papers cite: RECON and ViKiNG (latent-goal exploration; kilometer-scale with geographic hints), FastRLAP / SELFI / lifelong-improvement (RL on navigation models), SACSoN (social navigation data), ExAug (the forward-model objective MBRA reuses), LeLaN and CAST are now ingested (rows above). CityWalker (Feng, CVPR 2025) is the parallel web-video line; NaVILA the legged-robot VLA that OmniVLA found prompt-incompatible.

## Structural facts that recur

- **Normalized waypoints are the whole cross-embodiment trick.** GNM's ablation: normalized waypoints 1.0 / 0.95 vs raw velocities 0.73 / 0.54 vs unnormalized waypoints 0.42 / 0.26. Every successor keeps it, which is why a wheeled-trained policy drives a [Go1](../../entities/unitree-go1.md) with no adaptation — the legs are the robot's own controller's problem. This is the property manipulation lacks, and why it needs [latent action tokens](../learning/latent-action-tokens.md) instead.
- **Short horizon + topological memory.** Image-goal policies reach ~3 m; longer routes chain subgoal images recorded at ~1 Hz, with the policy's predicted temporal distance as the graph edge weight (ViNG → GNM → ViNT → NoMaD → MBRA all use it). LogoNav's contribution is GPS subgoals ~80 m apart instead.
- **3–4 Hz, 5–8 step chunks, 85×64 to 96×96 images, EfficientNet-B0 tokens** — the shared discretization from GNM through OmniVLA-edge. OmniVLA keeps 8 steps at 3 Hz even on a 7B backbone.
- **Data grew 60 h → 100 h → 800 h → 9,500 h**, and almost all of the growth is **relabeled or synthesized actions** (LeLaN's 130 h via NoMaD + depth, FrodoBots via MBRA, BDD-V via a custom relabeler) with **synthesized language** on top (LeLaN's 20M VLM prompts; CAST's Gemini labels, the only ones audited: **60–70% correct**). The human-labeled core never exceeded ~100 h. The wiki's [crowdsourcing](../learning/crowdsourced-robot-training-data.md) page records the consequence: crowdsourced *actions* were worth zero.
- **Generic visual pretraining keeps losing.** GNM: ImageNet init "improves a bit"; ViNT: ImageNet / SimCLR / VC-1 backbones 0.19–0.22 vs ViNT 0.82 on CARLA; OmniVLA: manipulation-pretrained MiniVLA / SmolVLA far below a 50M navigation model. What transfers is *navigation* data, and, for language only, an LLM.
- **Generation targets, in order of abandonment:** ViNT generated subgoal *images* (318M, often invalid) → NoMaD generated *actions* (19M, 98%) → MBRA relabels actions with a *forward model* → OmniVLA drops any generation. Same direction as the [world-action model](../world-models/world-action-model.md) page's pixels-are-the-wrong-target thread.
- **Dropout as the unification device.** NoMaD's goal mask (p = 0.5) → OmniVLA's modality mask; one model for with-goal and without-goal, then for every goal type.

## The other lineage: MLLM-based vision-language navigation (added 2026-09-12)

Everything above is the RAIL image-goal line: ~50M-parameter models, normalized waypoints, 3–4 Hz. A second line grew up on the Habitat VLN-CE benchmarks (R2R-CE, RxR-CE) and does not cite the first — NaVid, NaVILA, StreamVLN, InternVLA-N1 — 7B multimodal LLMs emitting **discrete** actions (0.25 m forward, 15° turns, STOP), trained on hundreds of thousands of simulated trajectories plus DAgger augmentation. [GA-VLN](../../sources/ga-vln-paper.md) is the wiki's first primary from this side, and its contribution is an efficiency one: replace the video-frame tokens the MLLM reads with an agent-centric **BEV grid** of depth-projected SigLIP features plus frozen VGGT-1B features, cutting tokens per step **4,003 → 514**, MLLM compute 32.2 → 8.7 TFLOPs, and raising R2R-CE success 51.5 → 61.0% without DAgger. Explicit projection does most of the work (+7.7); the 3D foundation model adds +1.8. Deployed zero-shot on a Stretch 3 with no obstacle avoidance, it hugs walls. The two lineages measure different things — kilometre-scale real-world routes versus instruction-following in simulated homes — and nothing in the wiki yet compares them on one robot.

**[Robostral Navigate](../../sources/robostral-navigate-paper.md)** ([Mistral AI](../../entities/mistral-ai.md), 2026-07) now tops this lineage's scoreboard: **77.4% R2R-CE / 75.1% RxR-CE** val-unseen SR from a single RGB camera, vs GA-VLN's 61.0 and the strongest monocular prior (Qwen-RobotNav-4B) at 66.9. It connects the two lineages in one respect. Its action is **pointing at a pixel**, the VLM-scale restatement of GNM's lesson that an embodiment-free action space is the cross-embodiment trick; here it's image-space rather than normalized metric. Same weights drive a [Galaxea R1](../../entities/galaxea-r1.md) and a Hiwonder JetAuto through a 121M diffusion head and per-robot tracker. Two cautions before comparing it with the discrete-action rows: the benchmark runs use **Habitat's pathfinder between its waypoints** (a waypoint-track setting), and the reported checkpoint equals the run's peak on the reported split. Its reusable contribution is a training trick: **episode packing behind a prefix-tree attention mask**, which cuts tokens 22× and applies to any history-conditioned policy.

## A third approach: navigation inside base-model pre-training (FAR-1 Navigation, 2026-12)

[Amazon FAR](../../entities/amazon-far.md)'s **FAR-1 Navigation** ([blog](../../sources/amazon-far-1-navigation-blog.md)) sits between the two lineages. Like the MLLM-VLN line it is a large multimodal model; like the RAIL line it covers several goal types (point, image, object, human tracking, language) from one camera, here a single **90° pinhole RGB** view. What is new is where navigation enters: **in the base model's pre-training**, with more than 100,000 hours of real-world navigation video mixed into a general VLM mixture, rather than post-trained onto a finished VLM. Then SFT on curated expert demonstrations and GRPO RL with one reward shared across tasks.

The SFT recipe is a catalogue of fixes for imitation's known failure modes: **clearance-aware** expert paths (shortest paths graze obstacles and the student then collides), **prompt-conditioned** routes ("avoid traffic", "avoid gardens"), and **scripted mistakes with only the corrections supervised**, a DAgger-like widening of state coverage without an online expert. RL then covers what SFT cannot: the policy's own late turns and early STOPs.

Company-reported results on 10 simulated benchmarks: average 66.7% (SFT only) → 72.6% (+ navigation pre-training) → 78.7% (+ VLM mixture) → 87.6% (+ RL); after RL above the best prior model on every benchmark, including **R2R-CE 82.1 / RxR-CE 82.6**. Pre-training scaling from 0.05T to 4.50T tokens moved the SFT average 71.2% → 76.0%. Frontier VLMs at high reasoning effort are already strong navigators on the same suite (GPT-6.2 Astra at maximum effort averages 89.0) at roughly 70 times FAR-1's estimated cost per decision. No real-robot results and no released weights ([blog](../../sources/amazon-far-1-navigation-blog.md)).

> [!warning] Contradiction: who "tops" VLN-CE
> This page said [Robostral Navigate](../../sources/robostral-navigate-paper.md) "now tops this lineage's scoreboard" at 77.4% R2R-CE / 75.1% RxR-CE, with Qwen-RobotNav-4B at 66.9 as the strongest monocular prior. The [FAR-1 Navigation post](../../sources/amazon-far-1-navigation-blog.md) lists higher numbers from others: **LightNav-0.5 79.5 / 80.8** (panoramic RGB; FAR reproduced the RxR number under the official "non-sliding" protocol), a Qwen RobotNav 8B (panoramic) variant at 72.1 / 76.5, and its own **82.1 / 82.6** from one 90° camera. Protocols differ: Robostral runs Habitat's pathfinder between its waypoints, and several of the others use panoramic input. Read "tops" as "tops among single-camera results in the sources ingested before December 2026"; FAR-1's single-camera number is higher still, but it is company-reported without episode counts or intervals.

> [!note] Generic pre-training is not losing here
> The "generic visual pretraining keeps losing" pattern above compared ImageNet-style or manipulation backbones against navigation data. FAR's ablation is a different comparison: adding a **general VLM pre-training mixture on top of navigation video** raised the SFT average from 72.6% to 78.7%. Both can be true: generic pre-training alone does not replace navigation data, but at this scale it adds to it.

## Where it meets the rest of the wiki

- **Evaluation.** The [Earth Rover Challenge](../../sources/earth-rover-challenge-frodobots-2k.md) is the standing multi-city benchmark for this class; MBRA's six-country deployment and ViNT's kilometer runs are the research-side versions. Metrics worth keeping: mean progress (GNM), max displacement without intervention (ViNT), SPL (ViNT), coverage rate (MBRA) — all partial-credit, all on the [robot policy evaluation](robot-policy-evaluation.md) page.
- **Soft prompts.** ViNT's swap-the-goal-encoder adaptation (2023) is the task-modality twin of [X-VLA's](../learning/soft-prompt-cross-embodiment.md) per-embodiment soft prompts (2025).
- **Diffusion policies.** NoMaD is the first goal-conditioned [Diffusion Policy](../../entities/diffusion-policy.md) on a real robot, with the autoregressive-collapses-to-the-mean comparison in the same table.
- **VLA backbones.** OmniVLA's edge-vs-7B split is the cleanest evidence for *where* a VLM earns its cost in a policy: out-of-distribution language, not control ([VLA models](../learning/vla-models.md)).

## Key references

- [GNM](../../sources/gnm-paper.md), [ViNT](../../sources/vint-paper.md), [NoMaD](../../sources/nomad-paper.md), [MBRA / LogoNav](../../sources/mbra-paper.md), [OmniVLA](../../sources/omnivla-paper.md) — all ingested.
- [Earth Rover Challenge site + FrodoBots-2K card](../../sources/earth-rover-challenge-frodobots-2k.md) — data and benchmark.
- [Robostral Navigate](../../sources/robostral-navigate-paper.md) — VLN-CE SOTA claim as of 2026-07; pointing actions, sim-only, prefix-tree SFT + CISPO RL.
- [FAR-1 Navigation](../../sources/amazon-far-1-navigation-blog.md) — five task types, one camera, navigation in base-model pre-training; higher VLN-CE numbers claimed (company-reported, sim-only).

## Related concepts

- [Cross-embodiment transfer](../learning/cross-embodiment.md) — why navigation is the solved scope.
- [Robot policy evaluation](robot-policy-evaluation.md), [visual relocalization and mapping](visual-relocalization-and-mapping.md), [motion planning](motion-planning.md), [control abstraction levels](control-abstraction-levels.md), [imitation learning](../learning/imitation-learning.md), [crowdsourced robot training data](../learning/crowdsourced-robot-training-data.md), [soft prompts](../learning/soft-prompt-cross-embodiment.md), [latent action tokens](../learning/latent-action-tokens.md).

## Mentioned in

- [GNM paper](../../sources/gnm-paper.md)
- [ViNT paper](../../sources/vint-paper.md)
- [NoMaD paper](../../sources/nomad-paper.md)
- [MBRA paper](../../sources/mbra-paper.md)
- [OmniVLA paper](../../sources/omnivla-paper.md)
- [Earth Rover Challenge site + FrodoBots-2K card](../../sources/earth-rover-challenge-frodobots-2k.md)
- [LeLaN paper](../../sources/lelan-paper.md)
- [CAST paper](../../sources/cast-paper.md)
- [GA-VLN](../../sources/ga-vln-paper.md) — the MLLM-VLN lineage's first primary here; BEV tokens instead of video frames.
- [Robostral Navigate paper](../../sources/robostral-navigate-paper.md) — Mistral's 8B pointing-based VLN model; tops R2R-CE/RxR-CE under a waypoint + pathfinder protocol.
- [R²D²: mobility and whole-body control](../../sources/nvidia-r2d2-mobility-whole-body-control-blog.md) — COMPASS and X-Mobility, distilled cross-embodiment navigation.
- [FAR-1 Navigation (Amazon FAR blog)](../../sources/amazon-far-1-navigation-blog.md) — generalist navigation from one 90° camera; >100,000 h navigation video in pre-training, SFT with scripted recoveries, GRPO RL; frontier-VLM cost comparison.
