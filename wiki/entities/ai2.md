---
title: Ai2 (Allen Institute for AI)
type: entity
subtype: research-lab
created: 2026-07-24
updated: 2026-12-07
sources: 20
tags: [ai2, allen-institute, research-lab, open-source, open-data, seattle, nonprofit, robotics, vla, ai-for-science, ai-for-the-planet, asta, olmoearth]
---

# Ai2 (Allen Institute for AI)

**Ai2** (the **Allen Institute for AI**) is a Seattle-based **nonprofit AI research
institute** (founded 2014 by the late Paul Allen) whose defining stance is
**radical openness** — releasing not just model weights but **training data, code,
recipes, checkpoints, and logs**. Tagline (mid-2026): **"Truly open breakthrough
AI."** It is the single lab behind the wiki's entire "open-everything" thread.

## Three mission pillars

As of its mid-2026 site ([Ai2 homepage](../sources/ai2-homepage.md)), Ai2 organizes
its work around **three missions** — a broader framing than the "open-LLM/VLM/VLA
lab" the wiki initially tracked. The open foundation-model stack (below) is the
means; these are the ends:

- **AI for Science** — [Asta](asta.md), an agentic scientific-discovery ecosystem
  (Asta Agents + AstaBench leaderboards + Asta Resources; AutoDiscovery for
  autonomous hypothesis generation), plus **Semantic Scholar** (paper discovery).
- **AI for the Planet** — [OlmoEarth](olmoearth.md), an open earth-observation
  foundation model, with **Skylight** (ocean intelligence / high-seas protection)
  and **EarthRanger** (wildlife & environmental monitoring) built on top.
- **Embodied AI** — robotics + 3D reasoning: the [Molmo](molmo.md) →
  [MolmoAct](molmoact.md) → [MolmoAct2](molmoact2.md) line.

## ToyBlocks and FoundationWorlds (2026-11-06)

[ToyBlocks](toyblocks.md) is Ai2's first **FoundationWorld**: a narrow simulated domain (one arm, lettered blocks) with automatic TAMP-driven demonstration generation in Isaac Lab, metrics beyond success, and zero-shot transfer to a Franka FR3. Its launch post uses it to test VLA spatial extrapolation, a [Molmo 2](molmo.md) + ManiFlow hierarchy, Claude agents acting through MCP, and video and latent world models (including [LeWM](leworldmodel.md)) against ground-truth state ([Ai2 blog](../sources/ai2-toyblocks-blog.md)). The post also names two Ai2 robotics releases the wiki has not ingested, **MolmoBot** and **MolmoSpaces**. It is a shift in what Ai2's openness means for robotics: from releasing a model to releasing a controllable experimental world.

## RoboTrack (2026-11-23)

[RoboTrack](robotrack.md) is a point-tracking benchmark (307 real videos, 2,522 human-verified tracks), a synthetic training set of 15 million tracks generated in MolmoSpaces, and two fine-tuned trackers ([Ai2 blog](../sources/ai2-robotrack-blog.md)). Leading trackers score 3.0–6.6 AJ lower on it than on RoboTAP; the synthetic data recovers 0.8–2.1. In a pipetting test learned from one demonstration, point tracking completed 17 of 20 trials against 8 for object masks and 5 for optical flow.

## Molmo 3 (2026-12-03)

[Molmo 3](molmo3.md), 4B and 8B, is a VLM with open weights, data and code for spatial and 3D grounding: a pointing head, native segmentation, depth, normals, camera FoV, 3D boxes and multi-view correspondence, plus 11 new datasets and 11 new benchmarks ([Ai2 blog](../sources/ai2-molmo3-blog.md)). The blog calls it the last of four *Beyond the Model* releases. The weights are Apache 2.0, but some training data is restricted to non-commercial research. The card says the model does not predict robot actions directly ([model card](../sources/molmo3-8b-model-card.md)).

## What Ai2 has built (as tracked here)

- **Open LLMs — the [OLMo](olmo.md) family:** dense [OLMo](../sources/olmo-paper.md)
  and [OLMo 2](../sources/olmo-2-paper.md), and the sparse
  [OLMoE](../sources/olmoe-paper.md) MoE — all fully open.
- **Open data:** [Dolma](dolma.md) (the 3T-token pretraining corpus,
  [Soldaini et al. 2024](../sources/dolma-paper.md)) and **PixMo** (the
  distillation-free VLM datasets, [Deitke et al. 2024](../sources/molmo-pixmo-paper.md)).
- **Open VLM / VLA:** [Molmo](molmo.md) (the pointing VLM) and the
  [MolmoAct](molmoact.md) → **[MolmoAct2](molmoact2.md)** action-reasoning VLAs —
  Ai2's move into robotics. MolmoAct2 ([Fang, Duan et al. 2026](../sources/molmoact2-paper.md))
  is the fully-open, **deployable** VLA: a [Molmo2-ER](molmo2-er.md) backbone, three
  released robot datasets (incl. the largest open bimanual dataset to date), an
  open-data [FAST](fast-action-tokenization.md) tokenizer, and top-of-table LIBERO
  scores — Ai2's openness thread reaching a policy that runs on a <$6,000 setup.
- **Open science & planet models:** [Asta](asta.md) (AI-for-Science agent ecosystem)
  and [OlmoEarth](olmoearth.md) (the "Olmo" brand extended to earth observation —
  open models + open pretraining data) — the two newer pillars.
- **Recipes/tools (referenced):** Tülu 3 post-training + **RLVR**, the OLMES eval
  suite, Open Instruct, the **Playground** model-experimentation UI — the
  surrounding open toolchain.

## The wiki-specific connection

Ai2's CEO **Ali Farhadi** is also a **co-author of the original
[YOLO](../sources/yolo-you-only-look-once-2016.md)** (and YOLO's Redmon/Farhadi
work lists the Allen Institute for AI as an affiliation) — so the same lab thread
runs from the founding **single-stage object detector** (2016) to today's
**fully-open LLM/VLM/VLA** stack. Ai2 is the "commodity, but *inspectable*"
counterweight to the closed frontier labs the wiki otherwise tracks.

## Related

- [OLMo](olmo.md) / [OLMoE](olmoe.md) — the open LLMs.
- [Dolma](dolma.md) — the open pretraining corpus.
- [Molmo](molmo.md) / [Molmo2-ER](molmo2-er.md) — the open VLMs (backbones of MolmoAct / MolmoAct2).
- [Molmo 3](molmo3.md) — the 2026-12 spatial and 3D grounding VLM.
- [MolmoAct](molmoact.md) / [MolmoAct2](molmoact2.md) — Ai2's open action-reasoning VLAs (Embodied AI pillar).
- [Asta](asta.md) — the AI-for-Science agentic ecosystem.
- [OlmoEarth](olmoearth.md) — the AI-for-the-Planet earth-observation foundation model.
- [Ultralytics YOLO](ultralytics-yolo.md) — the lineage Ai2's Farhadi helped found.

## Mentioned in

- [RoboTrack blog (2026-11-23)](../sources/ai2-robotrack-blog.md) — benchmark, 15M-track synthetic set and two trackers for point tracking in manipulation.
- [OLMo](../sources/olmo-paper.md), [OLMo 2](../sources/olmo-2-paper.md), [OLMoE](../sources/olmoe-paper.md) — the open LLM releases.
- [Dolma](../sources/dolma-paper.md) — the open corpus.
- [Molmo and PixMo](../sources/molmo-pixmo-paper.md) — the open VLM + data.
- [MolmoAct2 (Fang, Duan et al. 2026)](../sources/molmoact2-paper.md) — the fully-open deployable VLA + three released robot datasets.
- [Ai2 homepage (allenai.org)](../sources/ai2-homepage.md) — the three-pillar (Science / Planet / Embodied) framing + Asta + OlmoEarth.
- [YOLO (Redmon et al. 2016)](../sources/yolo-you-only-look-once-2016.md) — Allen Institute for AI authorship affiliation.
- [MolmoAct2 GitHub repo](../sources/molmoact2-github-repo.md) — the MolmoAct2 codebase; Apache 2.0 under Ai2's Responsible Use Guidelines.
- [SafeVLA](../sources/safevla-paper.md) — **Ai2 as substrate**: AI2-THOR, ProcTHOR (150K scenes), Objaverse (800K assets), plus **SPOC**, **FLaRe** and **PoliFormer** as the base model and baselines. A PKU alignment method built end-to-end on the Ai2 embodied stack, and a good illustration of what radical openness buys the field — a Chinese lab's NeurIPS Spotlight runs entirely on it.
- [MolmoAct2-SO100_101 model card](../sources/molmoact2-so100-101-model-card.md) — the low-cost-arm checkpoint.
- [MolmoAct paper](../sources/molmoact-paper.md) — the v1 primary; ARM three-stage reasoning, Franka-only hardware, the 10,689-trajectory MolmoAct Dataset.
- [ToyBlocks (Ai2 blog)](../sources/ai2-toyblocks-blog.md) — the first FoundationWorld.
- [Molmo 3 (Ai2 blog)](../sources/ai2-molmo3-blog.md), [Molmo3-8B model card](../sources/molmo3-8b-model-card.md), [Molmo3 tech report](../sources/molmo3-tech-report.md) — the 2026-12-03 VLM release.
- [allenai/agentic_robotics](../sources/allenai-agentic-robotics-github.md) — the MCP agent harness and LEAP behind ToyBlocks's frontier-agent studies.
