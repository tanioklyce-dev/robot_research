---
title: Molmo 3 (Molmo3)
type: entity
subtype: vlm
created: 2026-12-07
updated: 2026-12-07
sources: 3
tags: [molmo3, molmo, vlm, ai2, open-weights, open-data, pointing, segmentation, depth, surface-normals, 3d-detection, multi-view, affordance, dopoints, spatial-reasoning, embodied-reasoning, vla-backbone]
---

# Molmo 3 (Molmo3)

**Molmo 3** is [Ai2](ai2.md)'s third-generation [Molmo](molmo.md) vision-language family, released 2026-12-03 in **4B** and **8B** sizes, "with open weights, data, and code." It adds geometric perception (camera FoV, depth, surface normals, multi-view correspondence), 2D and 3D grounding, and spatial and embodied reasoning to Molmo 2's image, video and multi-image abilities ([Ai2 blog](../sources/ai2-molmo3-blog.md); [model card](../sources/molmo3-8b-model-card.md)). Ai2 writes "Molmo 3" in prose and "Molmo3" in model IDs and the report title.

> [!warning] Not an action model
> The model card's out-of-scope section says Molmo 3 *"does not support predicting robotic actions directly"* ([model card](../sources/molmo3-8b-model-card.md)). The robot-manipulation numbers Ai2 reports (LIBERO, LIBERO-Plus, RoboTwin 2.0 Hard, RoboSPA-Spatial) come from using Molmo3-4B **as the backbone of a vision-language-action policy** with an OFT or π0-style action head trained on top ([tech report](../sources/molmo3-tech-report.md), §5 and App. D.12). Those action heads and policies are **not part of the release**: the Hugging Face models for Molmo3 are `allenai/Molmo3-4B` and `allenai/Molmo3-8B` (hub search, 2026-12-07), and none of the three sources says a policy is released.

## Release facts

| | |
|---|---|
| Released | 2026-12-03 (blog); HF repo for 8B created 2026-12-02 ([model card](../sources/molmo3-8b-model-card.md)) |
| Sizes | Molmo3-4B, Molmo3-8B |
| LLM | Qwen3-4B-Instruct-2507 (4B); Qwen3-8B (8B) — see [Qwen](qwen.md) |
| Vision encoder | [SigLIP 2](siglip-2.md) so400m (patch14-384), both sizes |
| Licence | Weights Apache 2.0, research and educational use under Ai2's Responsible Use Guidelines; trained partly on third-party data "subject to academic and non-commercial research use only" ([model card](../sources/molmo3-8b-model-card.md)) |
| Inputs | text, images, multi-image sets, video, points, optional depth map. Not interleaved image/text, not joint video + image |
| Training | two stages (images; then images, multi-image, video); 22.32M unique examples in stage 2 ([blog](../sources/ai2-molmo3-blog.md)) |
| Part of | Ai2's *Beyond the Model* week, "the last of four releases" ([blog](../sources/ai2-molmo3-blog.md)) |

## Grounding outputs

Molmo 3 does not write coordinates as text. It points with an **attention-based pointing head** inherited from MolmoPoint (patch → subpatch → 4×4 location cell), and segments with a **native segmentation head** that reuses the pointing keys via a special mask token, followed by a lightweight learned refinement ([model card](../sources/molmo3-8b-model-card.md); [blog](../sources/ai2-molmo3-blog.md)). Ai2 reports that replacing the pointing head with text coordinates "reduced performance" ([blog](../sources/ai2-molmo3-blog.md)).

Each grounding result carries a **presence confidence** between 0 and 1; users can set the threshold at which the model returns a result or says nothing matched ([blog](../sources/ai2-molmo3-blog.md); [model card](../sources/molmo3-8b-model-card.md)).

Output types listed in the card: points; points with metric depth; points with a surface normal; video points and tracks; segmentation masks (COCO RLE); 3D bounding boxes (center, depth, size, 6D rotation); camera intrinsics as horizontal and vertical FoV. Also, as text or points: multi-view correspondence (or "hidden"), affordance points, **DoPoints** (instruction steps each grounded as a point plus a motion: hold, move in a direction, press in, pull out), and trajectories ([model card](../sources/molmo3-8b-model-card.md)). A known camera can be given as FoV in the prompt or as an intrinsics matrix at decode time.

## Datasets and benchmarks introduced

- **11 new training datasets.** Named in the blog: DepthPoints, NormPoints, MultiViewPoints (point-level labels verified from noisy 3D sources across 30+ source datasets; accepted normals have a median 0.79° error against laser scans), DoPoints (75,000 points from 552 annotators on 24,000 object renders, plus 66,000 points on 23,000 task frames), and Molmo3-SR (spatial QA from parsed 3D scenes) ([blog](../sources/ai2-molmo3-blog.md)). The report's stage-2 table also lists Molmo3-synOCR, Molmo3-CamIntr, Molmo3-ER (an embodied-data group, not the [Molmo2-ER](molmo2-er.md) model) and Molmo3-ObjectAffordance ([tech report](../sources/molmo3-tech-report.md)).
- **11 new benchmarks:** Normal-Eval, MVP-Eval (2D and 3D), RefMVP-Eval, Depth-Eval, RefDepth-Eval, RefNormal-Eval, Distance-Eval, RefDet3D-Eval, PixMoPoints-Eval2, Aff-Eval, DoPoints-Eval ([tech report](../sources/molmo3-tech-report.md), Table 2).
- **2D-to-3D augmentation**: 2D grounding examples get placeholder 3D values excluded from the loss; removing it dropped referring-expression 3D detection from 67.7 to 48.0 F1 in a single-task fine-tune ([blog](../sources/ai2-molmo3-blog.md)).

## Reported numbers (Ai2's own)

All comparisons below are Ai2's, with prompts and thinking settings tuned for each competitor ([blog](../sources/ai2-molmo3-blog.md)). Most new benchmarks are Ai2's own.

- **Where Molmo 3 leads every compared VLM, API models included:** camera FoV (MegaDepth error 2.3 vs 3.6 for Claude Fable 5.2), Depth-Eval (83.0 vs 62.0 for [Gemini 4 Argon](gemini-4-argon.md)), NYUv2 normals (67.8 vs 55.9), Normal-Eval (74.7 vs 56.7 for [GPT-6 Astra](gpt-6-astra.md)), 3D MVP-Eval (66.6 vs 12.3), RefDepth-Eval, Distance-Eval (76.0 vs 58.3), Omni3D AP3D (32.1 vs 13.4), RefDet3D-Eval (61.7 vs 21.3), affordance average (87.3 vs 82.4), DoPoints SUS (39.8 vs 36.3), SPAR-Bench (79.3 vs 69.8) — 8B figures from the [model card](../sources/molmo3-8b-model-card.md).
- **Where an API model is ahead:** CrossPoint, PixMo-Points2 pointing (86.8 vs 89.0 for Gemini 4 Argon), SA-Co/Gold, embodied general average (75.8 vs 88.9), planning average (61.2 vs 71.0), trajectory RMSE (124.1 vs 120.8 for Gemini 3.8 Flash), 3DSRBench (69.1 vs 85.8), spatial average (64.9 vs 70.6) ([model card](../sources/molmo3-8b-model-card.md)). Against open-weight models it leads every row in the card's table.
- **Specialists:** ahead of Metric3D v2 on Normal-Eval (74.7 vs 72.4); behind SAM 3 on SACo/Gold segmentation (84.0 vs 92.2 mIoU), "partly because it's better at determining when not to return a mask" ([blog](../sources/ai2-molmo3-blog.md)).
- **General abilities** roughly match Molmo2-8B; long-video QA drops (62.5 vs 64.1) because the long-context stage was skipped ([model card](../sources/molmo3-8b-model-card.md)).
- **As a VLA backbone** (Molmo3-4B, OFT head, one seed, only the backbone changed): LIBERO 98.2%, LIBERO-Plus 86.2%, [RoboTwin 2.0](robotwin.md) Hard 28.7% vs 16.3% for Qwen3.5-4B, RoboSPA-Spatial 62.8% vs 58.0% ([blog](../sources/ai2-molmo3-blog.md); [tech report](../sources/molmo3-tech-report.md), Table 7). With a π0-style head the RoboTwin Hard lead is smaller (25.0% vs 21.8%). On [LIBERO](libero.md) all three backbones are within 0.4 points. A real-world policy built on Molmo3-4B, Molmo3Bot-Img, beats MolmoBot-Img on MolmoSpaces-Bench and on four [DROID](droid.md)-platform tasks ([tech report](../sources/molmo3-tech-report.md)).

## Where the sources disagree

> [!warning] Contradiction — CrossPoint, 2D MVP-Eval, SA-Co/Gold
> - **CrossPoint (correspondence pointing, "CPt"):** the [model card](../sources/molmo3-8b-model-card.md) gives Molmo3-8B **87.9** vs Gemini 4 Argon **92.0**; the [blog](../sources/ai2-molmo3-blog.md) gives **90.1%** vs **92.2%**. The [tech report](../sources/molmo3-tech-report.md) has both: Table 3 matches the card, and appendix Table 36 matches the blog under the same "CPt" label (Table 36's "All" column for Molmo3-8B is 87.9). Both sources agree Gemini 4 Argon is ahead.
> - **2D MVP-Eval:** card **83.4** (Molmo3-8B) vs **68.8** (GPT-6 Astra); blog **83.0** vs **68.2**, with Gemini 4 Argon **63.7**. The report's tables match the card (Gemini 4 Argon 64.8); the blog's figures were not found in the tables read.
> - **SA-Co/Gold:** the card lists it under *Pointing* with F1 **87.0** (Gemini 4 Argon 94.7; best open-weight Gemma 4 26B A4B 84.6). The blog reports it as *segmentation* mIoU **84.0** (SAM 3 92.2) and writes "SACo/Gold." These are different metrics from different report tables (Table 4 and Table 6), not one number reported two ways, but a reader comparing the two pages will see 87.0 and 84.0 for the same benchmark name.

## Deployment

- Transformers with **`trust_remote_code=True`**; `transformers>=5.2`, PyTorch ≥ 2.10; tested with transformers 5.5.3 and PyTorch 2.11. No flash attention (bidirectional image-token attention) ([model card](../sources/molmo3-8b-model-card.md)).
- **vLLM**: `allenai/molmo3-vllm` plugin on vllm-omni, with the pointing and segmentation heads; vllm==0.26.0, vllm-omni==0.26.0, transformers>=5.5.3 ([model card](../sources/molmo3-8b-model-card.md)).
- **Memory**: at least 16 GB GPU for 4B and 24 GB for 8B, more for long video or many images; fp32 checkpoints about 20 GB and 35 GB. No quantized variant is named in the card ([model card](../sources/molmo3-8b-model-card.md)).
- Speed on one H100 under vLLM with 32 concurrent requests: about 1.5 s for a pointing or segmentation answer, about 8 s for a 128-frame video ([model card](../sources/molmo3-8b-model-card.md)).

## Lineage

- **[Molmo](molmo.md)** (2024, PixMo data, text-coordinate pointing) → **Molmo2** (SigLIP 2 encoder; video) → **Molmo 3** (pointing head from MolmoPoint, native segmentation, 3D outputs). Molmo 3 trains on Molmo2's SFT data and on PixMo, MolmoPoint and WildDet3D data ([model card](../sources/molmo3-8b-model-card.md); [tech report](../sources/molmo3-tech-report.md)).
- **[Molmo2-ER](molmo2-er.md)** is the earlier embodied-reasoning fine-tune of Molmo2 and the backbone of **[MolmoAct2](molmoact2.md)** ([MolmoAct2 paper](../sources/molmoact2-paper.md)). Molmo 3 covers a similar embodied-reasoning benchmark basket in a general model; the Molmo 3 sources do not compare against Molmo2-ER.
- **[MolmoAct](molmoact.md)** / [MolmoAct2](molmoact2.md) are Ai2's released action models. As of 2026-12-07 no MolmoAct model built on Molmo 3 has been announced.

## Related

- [Embodied-reasoning VLMs](../concepts/learning/embodied-reasoning-vlms.md) — the model class; Molmo 3 is a general VLM that reports on the same benchmarks.
- [VLA models](../concepts/learning/vla-models.md) — VLM-backbone taxonomy.
- [Spatial intelligence](../concepts/world-models/spatial-intelligence.md).

## Open questions

- Which CrossPoint CPt figure is correct (87.9 or 90.1)? Where do the blog's 2D MVP-Eval figures come from?
- Molmo3-4B scores above Molmo3-8B on several rows (Depth-Eval, CrossPoint, 2D MVP-Eval, RefDet3D-Eval, Distance-Eval, planning). The sources do not discuss why.
- The backbone study is one seed per backbone; only the RoboTwin 2.0 Hard gap with the OFT head is large.
- Which of the 11 datasets are public at ingest was not checked.

## Mentioned in

- [Molmo 3 (Ai2 blog)](../sources/ai2-molmo3-blog.md) — the launch post.
- [allenai/Molmo3-8B model card](../sources/molmo3-8b-model-card.md) — deployment, licence, out-of-scope, benchmark table.
- [Molmo3 tech report](../sources/molmo3-tech-report.md) — read in part: data, benchmarks, robotics setup, multi-view tables.
