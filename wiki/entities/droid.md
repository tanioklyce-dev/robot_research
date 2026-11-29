---
title: DROID
type: entity
subtype: dataset
created: 2026-05-07
updated: 2026-11-29
sources: 45
tags: [droid, dataset, teleoperation, franka, robot-data, stanford, berkeley, oxe, molmoact2]
---

**DROID — Distributed Robot Interaction Dataset.** Large-scale **real-robot teleoperation dataset** of Franka Panda manipulation collected across diverse real-world environments. Designed as a step beyond [RUM](robot-utility-models.md)-class single-platform corpora and the **[Open X-Embodiment (OXE)](open-x-embodiment.md)** aggregated multi-platform corpus, by emphasizing **scene diversity** rather than embodiment diversity. (DROID is **also a constituent of OXE** — DROID = the Franka-Panda-only subset; OXE = the 22-embodiment umbrella.) Released April 2024 by a 13-institution consortium led by Alexander Khazatsky and Karl Pertsch, with Chelsea Finn and Sergey Levine senior. Project page: https://droid-dataset.github.io/. Primary paper: arxiv 2403.12945.

## Composition (latest figures)
- **76,000 demonstration trajectories**
- **350 hours of interaction data**
- **564 distinct scenes** across **86 distinct tasks**
- **50 human data collectors**
- **12-month collection period**, with updates released December 2024 and April 2025.
- Long-tail task distribution over a wide range of everyday manipulation objects.

## Hardware
- **Robot**: Franka Panda 7-DOF arm — single embodiment across the entire dataset.
- **Cameras**: two adjustable **ZED 2** stereo cameras (third-person) + one wrist-mounted **ZED Mini** stereo. All views recorded as stereo video.
- **Teleop interface**: **Oculus Quest 2** headset + controllers.

The choice of stereo cameras throughout (rather than mono RGB) makes DROID unusual — it preserves depth information that downstream world models or vision-language-action policies can exploit.

## Comparison to other datasets
The DROID team explicitly compares against:

- **Open-X Embodiment (OXE)** — DROID-trained policies outperform OXE-trained policies by **+22% absolute success rate in-distribution** and **+17% out-of-distribution**. The pitch: scene diversity at fixed embodiment beats embodiment diversity at limited scenes.
- **Bridge V2, RH20T, RT-1** — DROID has "an order of magnitude more scenes" with greater skill diversity than these.

> [!note] The OXE comparison is the load-bearing claim
> The "+22% / +17%" numbers come from the DROID team's own evaluation. Independent reproduction would strengthen the case; the wiki has not ingested an external benchmarking source.

## Why it matters in this wiki
DROID is the **dominant real-robot dataset cited across the JEPA-for-robotics literature**:

- **[V-JEPA 2](v-jepa-2.md)** ([paper](../sources/v-jepa-2-paper.md)) — V-JEPA 2-AC post-trained on **62 hr of unlabeled DROID robot videos** (a subset of the full 350 hr); zero-shot Franka manipulation in two new labs followed.
- **[JEPA-WMs](jepa-wms.md)** ([paper](../sources/jepa-wms-paper.md)) — uses the **raw DROID dataset in stereo HD (8.7 TB)** or **non-stereo HD-only video (5.6 TB)** as one of the training/eval data sources alongside RoboCasa, Metaworld, and a real Franka.

- **[X-VLA](x-vla.md)** ([paper](../sources/xvla-paper.md)) — **31.6% of X-VLA's 290 K-episode pretraining mixture**, entered *twice* as two separate data sources (15.8% each) that differ only in which of DROID's cameras is designated the main view: `Droid-Left` (left + wrist, 15 Hz) and `Droid-Right` (right + wrist, 15 Hz). This turns out to be the paper's cleanest interpretability result — the two learned [soft prompts](../concepts/learning/soft-prompt-cross-embodiment.md) **intermingle rather than separate** in t-SNE, because the underlying hardware is identical and only the viewpoint convention differs. DROID's multi-camera rig accidentally supplies a controlled experiment on what embodiment conditioning actually encodes.

This makes DROID the single most reused real-robot dataset in the JEPA literature ingested here. It also features in the [sim-heavy vs real-data paths synthesis](../syntheses/simulators/sim-heavy-vs-real-data-paths.md) as the substrate for the "observation-pretraining + small real teleop" path to generalist policies — without DROID, V-JEPA 2's "62 hr → zero-shot Franka" existence proof would not exist.

## Position against RoboMIND

[RoboMIND](robomind.md)'s comparison table (Dec 2024) places DROID at **76k trajectories, 86 skills, single-arm, human teleoperation** — and uses it as the reference point for what RoboMIND adds: **dexterous-hand data, 5k annotated failure trajectories, and an [Isaac Sim](nvidia-isaac-sim.md) digital twin**, none of which DROID has. DROID's advantage remains scene and operator diversity across 13 institutions; RoboMIND's is protocol uniformity plus those three components.

Both end up inside [X-VLA](x-vla.md)'s pretraining mixture — DROID at 31.6%, RoboMIND at 19.9% — where the *heterogeneity* DROID was praised for becomes the thing [soft prompts](../concepts/learning/soft-prompt-cross-embodiment.md) exist to absorb.

## Distribution
- **TensorFlow Datasets**: `gs://gresearch/robotics`.
- **Hardware code (data-collection rig)**: https://github.com/droid-dataset/droid
- **Policy-learning baselines**: https://github.com/droid-dataset/droid_policy_learning
- **Updated annotations on HuggingFace**: https://huggingface.co/KarlP/droid

## Authors and institutions
13 institutions; lead authors **Alexander Khazatsky** and **Karl Pertsch**. Senior authors **Chelsea Finn** and **Sergey Levine**. Stanford and Berkeley lead, with collaborators across North America, Asia, and Europe.

## Open questions / TBD
- DROID **paper itself** ([DROID Paper](../sources/droid-paper.md), arxiv 2403.12945) now filed (2026-05-16). License confirmed **CC BY 4.0**.
- The Dec 2024 + Apr 2025 update deltas are not documented here; if the dataset has materially grown or changed task mix, this entity should reflect that.
- The "+22% / +17%" OXE-vs-DROID claim is from the project page; not yet cross-verified against the paper body's numerical tables.

## Derived / filtered subsets
- **MolmoAct2-DROID Dataset** ([MolmoAct2 paper](../sources/molmoact2-paper.md), §3.3) — [Ai2](ai2.md)'s **quality-filtered** subset for [MolmoAct2](molmoact2.md): **74,604 episodes, 17.76M frames**. Uses the HuggingFace supplementary annotations (`KarlP/droid`) — extended language instructions (3 per episode for 95% of the 75k successful episodes) + the idle-frame filter (keeps only ≥1s contiguous non-idle segments) — then **re-annotates language** with an open VLM. Motivation: raw DROID contains idle segments, failed attempts, and repetitive instructions. MolmoAct2-DROID is fine-tuned into a checkpoint that deploys **zero-shot on Franka**, beating π0.5-DROID (real-world 87.1% vs runner-up 48.4%).

## Gotchas and a lighter copy (2026-10-13)
- **Frame-rate tag**: DROID is recorded at **15 Hz**, but its video containers are **tagged 60 fps**. A loader that derives stride from the tag samples at a quarter of the intended rate. Per the [H-JEPA paper](../sources/h-jepa-hierarchical-world-models-paper.md), the public JEPA-WMs and V-JEPA 2-AC checkpoints are "configured at 4 fps" with such a loader, which is **1 frame per second of real time**.
- **Re-encoded corpus released** with that paper: **127.6 GB for 74,530 episodes** (three views at 256², libx264 CRF 18, flat `.npz` trajectories, stereo dropped). That is ~45× smaller than raw (~5.5 TB) and decodes 17.9× faster, with trajectories bitwise identical. A flat model trained on it matches raw within noise. CC-BY 4.0 permits the redistribution.
- **Scene diversity is the hard part for JEPAs**: 75% of a LeWM encoder's latent variance is *between* episodes, which drives [slow-feature collapse](../concepts/world-models/slow-feature-collapse.md) unless an inverse-dynamics loss is added.

## Related
- Franka Panda — single robot platform across the dataset.
- [MolmoAct2](molmoact2.md) — releases MolmoAct2-DROID, a quality-filtered Franka subset; SOTA zero-shot DROID deployment.
- [V-JEPA 2](v-jepa-2.md) — primary JEPA consumer.
- [JEPA-WMs](jepa-wms.md) — secondary JEPA consumer; uses the raw dataset.
- [Robot Utility Models](robot-utility-models.md) — alternative real-robot data philosophy (mobile-manipulation, single embodiment, Stretch).
- [Sim-heavy vs real-data paths synthesis](../syntheses/simulators/sim-heavy-vs-real-data-paths.md) — DROID is the empirical anchor of path C (observation pretraining + small real teleop).
- [Why JEPA research skips the simulator stack](../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md) — DROID's role in JEPA-for-robotics evaluations is part of why JEPA work has been able to skip / fragment sim use.

## Mentioned in

- [RoboTrack blog (Ai2)](../sources/ai2-robotrack-blog.md) — DROID videos, with synchronized ego and exo views, are a source for RoboTrack-Bench.
- [Isaac Lab-Arena GitHub](../sources/isaaclab-arena-github.md) — **DROID is Arena's default evaluation embodiment** (`droid_abs_joint_pos`): all 31 Kitchen Benchmark specs and the RoboLab catalog are DROID tasks, the cuRobo reachability gate and Newton control support were built for it first, and the OpenPI integration targets DROID-trained π0/π0.5.
> [!note] Curated list — **42** source pages link here; the ones below are those that shaped this page.
- [Cosmos 3 Edge (HF blog)](../sources/nvidia-cosmos3-edge-hf-blog.md) — **Cosmos3-Edge-Policy-DROID** (4B), a DROID-finetuned manipulation policy shipped for on-robot deployment.
- [FAST paper](../sources/fast-paper.md) — DROID's higher control frequency is what naïve action binning fails on; **FAST is what first makes efficient VLA training on DROID practical**, and enables the first **zero-shot DROID evaluation** in a completely unseen environment (language-prompted, no fine-tuning).
- [DROID Paper](../sources/droid-paper.md)
- [V-JEPA 2 Paper](../sources/v-jepa-2-paper.md)
- [JEPA-WMs Paper](../sources/jepa-wms-paper.md)
- [MolmoAct2 paper (Fang, Duan et al. 2026)](../sources/molmoact2-paper.md) — the quality-filtered MolmoAct2-DROID subset + zero-shot deployment.
- [MolmoAct2 GitHub repo](../sources/molmoact2-github-repo.md) — MolmoAct2-DROID (Franka) checkpoint; **~88 GB float32**, the largest footprint in the family, 3.4x the YAM config.
- [Introducing Index (Figure AI)](../sources/figure-index-announcement.md) — Scale anchor: DROID's 350 h against [Index](figure-index.md)'s claimed 43,200 h/day ingest — **~12 minutes**. DROID is supervised and released; Index is neither.
- [Post-train Cosmos 3 Edge](../sources/nvidia-cosmos3-edge-post-training-blog.md) — **`nvidia/Cosmos3-DROID`**: DROID repackaged as a success-only split in LeRobotDataset v3.0 at 640×360 — **76k trajectories, ~350 h, 86 tasks, 564 scenes** — and post-trained into the 4B Edge policy with 8-D absolute joint actions, no normalization.
- [H-JEPA paper (Zhang, Terver et al., 2026)](../sources/h-jepa-hierarchical-world-models-paper.md) — 16-clip offline planning benchmark with Fréchet fidelity; 60-fps tag gotcha; released 127.6 GB re-encode.
- [RoboJEPA paper (Zholus et al., 2026)](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — 92k DROID episodes in a 2.87M-episode mixture; the DROID holdout is one of the two scaling-law evaluations; real Franka/DROID-setup deployment (Grasp / Lift / Pick and Place, n=30).
- [Learning Latent Action World Models In The Wild](../sources/latent-action-world-models-in-the-wild-paper.md) — DROID as the planning testbed for a world model trained only on natural video (offline Δxyz over 64 clips); also a pretraining mix (10% DROID: 0.14 → 0.09 m).
- [DreamZero paper](../sources/dreamzero-paper.md) — DROID-only WAM: 49% progress / 22.5% success on 20 unseen-verb tasks vs π0.5-DROID 33% / 7.5%; checkpoint released for PolaRiS/RoboArena.
- [Praxis-1 technical report](../sources/runway-praxis-1-technical-report.md) — fine-tune on ~277 h of *successful* DROID episodes (128 H100s, 50k steps) for the RoboLab-120 46.2% checkpoint.
