---
title: "Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model (Kim, Lee, Clark et al. 2026, tech report)"
type: source
url: https://allenai.org/papers/molmo3
fetch_url: https://allenai.org/papers/molmo3
local_path: raw/molmo3-tech-report-2026-12.pdf
sha256: 6c88a0d7350a24ca966eb04a7e58c001a479e271c1be06ea3f3faac293c63db4
author: "Chris Dongjoo Kim, Sangho Lee, Christopher Clark (equal contribution), et al.; Ai2, Seoul National University, Georgia Tech, University of Washington, UIUC, Thinking Machines Lab, Johns Hopkins, UNC"
published: 2026-12-03
ingested: 2026-12-07
venue: "Technical report, Allen Institute for AI"
format: "pdf, 94 pp; read in part (see the note below)"
license: "not stated in the PDF"
tags: [molmo3, molmo, vlm, ai2, tech-report, pointing, segmentation, multi-view, depth, vla-backbone, libero, libero-plus, robotwin, robospa, droid, molmospaces, oft, flow-matching, primary-source]
---

# Molmo3 technical report (Ai2, 2026)

> [!note] Partial read
> This page covers only what was read at ingest: the abstract and introduction, Table 1 (stage-2 mixture), Table 2 (new benchmarks), the main results tables 3, 4, 6 and 7–9 with their surrounding text, Table 36 (multi-view pointing), and Appendix D.12 (robotic manipulation). The other appendices (dataset construction, ablations beyond Table 10, safety) were not read. It was ingested mainly to pin down the robotics setup and to check the numbers on which the [blog](ai2-molmo3-blog.md) and [model card](molmo3-8b-model-card.md) disagree.

## Summary

The technical report behind [Molmo 3](../entities/molmo3.md). It frames the problem as VLMs being "unreliable at recovering 3D geometry, establishing correspondences across viewpoints, and precisely grounding spatial queries," and answers with 11 new datasets, a text-coordinate-free pointing head extended to native segmentation, and a 2D-to-3D data augmentation. "To promote open research, we release our training data, model weights, and training code." The robotics sections show how the blog's VLA numbers were produced: Molmo3-4B, Qwen3-VL-4B-Instruct and Qwen3.5-4B are each used as the backbone of a policy with the **same OFT action head and recipe**, and separately with a **π0-style flow-matching action expert**; a real-world policy, **Molmo3Bot-Img**, is trained from Molmo3-4B on DROID-platform data. None of the parts read says these policies or action heads are released.

## Key claims

### Data (Table 1)
- Stage 2 mixture: 22.32M unique examples over 40.49M draws. Groups include Molmo2 SFT data (34.9% of draws, 7.89M examples), image pointing (PixMo-Points-V2, PixMo-Count-V2, MolmoPoint data, LVIS), and new datasets named **Molmo3-synOCR, Molmo3-DepthPoints, Molmo3-NormPoints, Molmo3-CamIntr, Molmo3-ER, Molmo3-MultiViewPoints, Molmo3-SR, Molmo3-ObjectAffordance, Molmo3-DoPoints**, plus academic 3D-box data with the 2D-to-3D augmentation.
- "Molmo3-ER" here is a training-data group (embodied data, 3.90M examples), not the [Molmo2-ER](../entities/molmo2-er.md) model.

### New benchmarks (Table 2)
- Normal-Eval (1.5k), MVP-Eval (5.2k), RefMVP-Eval (1.1k), Depth-Eval (4.8k), RefDepth-Eval (14.4k), RefNormal-Eval (1.3k), Distance-Eval (1.4k), RefDet3D-Eval (1.4k, on WildDet3D-Bench), PixMoPoints2 (1.2k), Aff-Eval (721), DoPoints-Eval (3.4k).
- Localized J "adapts Youden's J": accuracy on visible views plus abstention rate on hidden ones, minus 1; "the main results average it per source."

### Depth, normals and direction encoding
- Generated as a point, then a validity flag (0 or 1, e.g. sky has no valid depth), then metric depth, a unit normal, or a unit 3D motion vector in camera coordinates.
- Input depth is quantized into 255 log-spaced bins between 0.1 m and 250 m (one 8-bit code per pixel).

### Robotics: backbone comparison (Section 5, Table 7; Appendix D.12)
- Same action head and training recipe for every backbone, "so only the backbone changes." Two heads: **OFT** (regresses action chunks in parallel) and a **π0-style action expert**, "a flow-matching transformer whose layer i attends to the keys and values of LLM layer i."
- Protocol: 40k steps, batch 128, **one seed**; 500 episodes per LIBERO suite, one per LIBERO-Plus variant (10,030 perturbations), 100 per task or variant on RoboTwin 2.0 (50 bimanual tasks, Easy and Hard) and RoboSPA-Spatial (24 pick tasks, five difficulty levels). Same seeds across backbones.
- **Table 7 (OFT head), success %:**

| Backbone | LIBERO | LIBERO-Plus | RoboTwin 2.0 Easy | RoboTwin 2.0 Hard | RoboSPA-Spatial |
|---|---|---|---|---|---|
| Qwen3-VL-4B-Instruct | 97.9 | 82.2 | 74.7 | 9.3 | 56.2 |
| Qwen3.5-4B | 98.3 | 85.1 | 78.2 | 16.3 | 58.0 |
| Molmo3-4B | 98.2 | 86.2 | 78.9 | 28.7 | 62.8 |

- With the π0-style head (Table 50, not read in full; numbers from the D.12 text): Molmo3-4B leads RoboTwin 2.0 Hard 25.0% vs 21.8% (Qwen3-VL), leads LIBERO-Plus by 0.2, is on par on RoboSPA-Spatial (63.6% vs 63.3%), and trails Qwen3.5 by 0.3 on LIBERO and 1.3 on RoboTwin 2.0 Easy.
- "On LIBERO all three backbones are within 0.4 points of each other, near saturation."

### Robotics: real-world policy (Tables 8–9; D.12)
- **Molmo3Bot-Img**: Molmo3-4B with "a joint attention-based flow-matching action expert ... following Knowledge Insulation," trained on the same amount of DROID-platform data and the same hyperparameters as MolmoBot-Img (200k steps, global batch 1024), absolute joint positions, a modified FAST tokenizer.
- MolmoSpaces-Bench (oracle success over 1,000 episodes, Franka setup): Molmo3Bot-Img above MolmoBot-Img on every column shown, e.g. Next-To 51.2 vs 21.0.
- Real DROID, one zero-shot initial scene, 10 trials per task: 10/10 vs 9/10, 7/10 vs 5/10, 7/10 vs 4/10, 6/10 vs 3/10 (Molmo3Bot-Img vs MolmoBot-Img).

### Multi-view numbers (Tables 3 and 36)
- **Table 3** (main low-level table) has a CrossPoint column labelled CPt: Molmo3-8B **87.9**, Molmo3-4B 89.4, Gemini 4 Argon **92.0**, GPT-6 Astra 87.9. Its 2D MVP-Eval column: Molmo3-8B **83.4**, GPT-6 Astra **68.8**, Gemini 4 Argon 64.8. These match the model card.
- **Table 36** (appendix, full CrossPoint breakdown) gives Molmo3-8B All 87.9, **CPt 90.1**; Gemini 4 Argon All 92.4, **CPt 92.2**; GPT-6 Astra All 87.9, CPt 88.3. Its CPt figures match the blog. Its 2D MVP-Eval LJ_src (83.4 / 68.8 / 64.8) matches Table 3; pooled LJ is 79.3 for Molmo3-8B.
- So the report contains both CrossPoint figures, under the same "CPt" label. Table 3's 87.9 for Molmo3-8B equals Table 36's "All" value. The blog's 2D MVP-Eval figures (83.0, 68.2, 63.7) were not found in either table.
- **SACo/Gold** appears twice: as pointing F1 in Table 4 (Molmo3-8B 87.0, Gemini 4 Argon 94.7, best specialist SAM 3 92.9) and as segmentation in Table 6 (Molmo3-8B 84.0 mIoU, Gemini 4 Argon 90.6, SAM 3 92.2).

## Entities mentioned
- [Molmo 3](../entities/molmo3.md), [Molmo](../entities/molmo.md), [Ai2](../entities/ai2.md), [Molmo2-ER](../entities/molmo2-er.md)
- [MolmoAct2](../entities/molmoact2.md) (cited in related work as attaching a flow-matching action module)
- [LIBERO](../entities/libero.md), [RoboTwin](../entities/robotwin.md), [DROID](../entities/droid.md), [Qwen](../entities/qwen.md)

## Concepts touched
- [VLA models](../concepts/learning/vla-models.md) (backbone comparison with a fixed action head)
- [Knowledge insulation](../concepts/learning/knowledge-insulation.md) (Molmo3Bot-Img's recipe)
- [Embodied-reasoning VLMs](../concepts/learning/embodied-reasoning-vlms.md)

## Open questions
- The backbone study is one seed per backbone. Several gaps (LIBERO within 0.4 points, π0-head RoboSPA 63.6 vs 63.3) are inside run-to-run noise for those episode counts; the RoboTwin 2.0 Hard gap with the OFT head (12.4 points over 50 tasks × 100 episodes) is the large one.
- Which CrossPoint "CPt" figure is right for Molmo3-8B (87.9 in Table 3, 90.1 in Table 36)?
- Whether Molmo3Bot-Img or the backbone-study policies will be released is not stated in the parts read.
