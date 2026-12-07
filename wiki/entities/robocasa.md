---
title: RoboCasa
type: entity
subtype: product
created: 2026-05-06
updated: 2026-12-06
sources: 18
tags: [robocasa, household-manipulation, benchmark, ut-austin, nvidia, iclr-2026, mimicgen]
---

Large-scale simulation framework for training and benchmarking generalist robots on everyday household tasks. **Original RoboCasa** (RSS 2024, "Top 10 NVIDIA Research Highlights of 2023") was authored under the [NVIDIA GEAR](nvidia-gear.md) program (Soroush Nasiriany, Abhiram Maddukuri, Lance Zhang, Adeet Parikh, Aaron Lo, Abhishek Joshi, Ajay Mandlekar, [Yuke Zhu](yuke-zhu.md) — see [GEAR Publications](../sources/nvidia-gear-publications.md)). Expanded to **RoboCasa365** (ICLR 2026) by the same group with NVIDIA Research co-authorship via Yuke Zhu's dual UT Austin / NVIDIA appointment.

## Capabilities (RoboCasa365)
- **365 tasks** spanning **60 distinct kitchen activities**: manipulation, semantic reasoning, long-horizon planning, memory-dependent.
- **2,500 unique kitchen scenes** modeled from real US kitchens.
- **3,200+ object library** plus 2,200+ interactive fixtures.
- **2,200+ hours of robot interaction data**: 612 hr human teleop + 1,615 hr synthetic via [MimicGen](mimicgen.md) (~2.6× expansion).
- **500K+ trajectories** in the released dataset.
- Three benchmark suites: multi-task learning, foundation-model training, lifelong learning.

## Use in GR00T N1
[GR00T N1](../sources/groot-n1-paper.md) uses the RoboCasa framework twice: as one of its three simulation evaluation benchmarks (24 kitchen tasks, [Franka Panda](franka-panda.md); GR00T 32.1% vs Diffusion Policy 25.6% at 100 demos) and as the substrate for its GR-1 sim pre-training set (540k DexMimicGen-generated demos with mink whole-body IK).

## Cross-references in JEPA work
- [JEPA-WMs](jepa-wms.md) (Terver et al., FAIR, Dec 2025) trains and evaluates on **RoboCasa kitchen manipulation** alongside Metaworld + DROID + real Franka — making this the first JEPA-for-robotics paper in the wiki to use heavy sim. See [paper](../sources/jepa-wms-paper.md) and [revised synthesis](../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md).

## Related
- [MimicGen](mimicgen.md) — synthetic data generator powering RoboCasa365's demo expansion.
- [NVIDIA GEAR](nvidia-gear.md) — research lab where the RoboCasa line originates.
- [ManiSkill](maniskill.md) — overlapping manipulation benchmark space.
- [AGIBOT Genie Sim 3.0](agibot-genie-sim.md) — newer, larger benchmark with comparable focus.
- [NVIDIA](nvidia.md) — co-authoring institution via Yuke Zhu.
- [JEPA-WMs](jepa-wms.md) — uses RoboCasa as a JEPA-WM evaluation environment.

## Mentioned in
- [Long-WAM (Seeed deep-dive)](../sources/seeed-paper-reading-long-wam.md) — Long-WAM: visual history helps up to 19.2 s on RoboCasa.
- [Isaac Lab-Arena GitHub](../sources/isaaclab-arena-github.md) — **Lightwheel RoboCasa Tasks**: *"138+ open-source tasks, 50 datasets per task, 7+ robots"* re-implemented on Isaac Lab-Arena (`LW-BenchHub`); the Lightwheel RoboCasa kitchens are the backgrounds of Arena's 31-task DROID Kitchen Benchmark; Lightwheel's 40× parallel-vs-sequential figure was measured on 10 RoboCasa tasks.
- [GR00T N1 Paper](../sources/groot-n1-paper.md)
- [RoboCasa365 Paper](../sources/robocasa365-paper.md)
- [JEPA-WMs Paper](../sources/jepa-wms-paper.md)
- [NVIDIA GEAR Lab — Publications](../sources/nvidia-gear-publications.md)
- [RoboJEPA paper (Zholus et al., 2026)](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — RoboCasa365 (32k sim episodes) in training. Custom RoboCasa planning environments (pose reach, holding, obstacle reach, object push) are the downstream ladder where capability thresholds were measured.
