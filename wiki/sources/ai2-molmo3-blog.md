---
title: "Molmo 3: Bringing 3D understanding and grounding to an open vision-language model (Ai2 blog)"
type: source
url: https://allenai.org/blog/molmo3
local_path: raw/2026-12-03-ai2-molmo3-blog.txt
sha256: 53580c2d88756bcae6121580899137ea9c49951550a99605c65fb6eec490c321
author: "Ai2 (no individual byline)"
published: 2026-12-03
ingested: 2026-12-07
venue: "Ai2 blog; links the tech report, models and data, code, demo and an interactive explainer"
format: "blog post (HTML → text from the <article> element; share links, sign-up form and footer stripped); charts not captured as data"
license: "not stated in the post"
tags: [molmo3, molmo, vlm, ai2, pointing, segmentation, depth, surface-normals, multi-view, 3d-detection, dopoints, spatial-reasoning, embodied-reasoning, vla-backbone, libero, robotwin, open-data, beyond-the-model]
---

# Molmo 3: Bringing 3D understanding and grounding to an open vision-language model (Ai2)

## Summary

[Ai2](../entities/ai2.md)'s launch post for **[Molmo 3](../entities/molmo3.md)**, a 4B and 8B vision-language family "with open weights, data, and code" that adds scene-geometry understanding, 3D grounding, and spatial and embodied reasoning to [Molmo](../entities/molmo.md) 2's image and video abilities. It is "the last of four releases" in Ai2's *Beyond the Model* week. The post covers the pointing and segmentation architecture (built on MolmoPoint), the presence-confidence threshold, the two-stage training on 22.32 million unique examples, the 11 new datasets and 11 new benchmarks, and headline results against Gemini 4 Argon, GPT-6 Astra, Qwen and specialist models. It closes with robotics: Molmo 3 4B used **as the backbone of a vision-language-action policy**, compared with similarly sized Qwen backbones by changing only the backbone. The post does not describe the policy's action head or say it is released; the [model card](molmo3-8b-model-card.md) says Molmo 3 "does not support predicting robotic actions directly."

## Key claims

### Release
- Dated **December 3, 2026**. Releasing **Molmo 3 4B and 8B**, "the data used to train them, and the training code," including "a vLLM implementation that supports Molmo 3's pointing and segmentation heads."
- "The 11 new datasets and 11 evaluation benchmarks provide additional resources for studying spatial understanding."

### Architecture
- Builds on "the attention-based pointing architecture introduced in MolmoPoint, which uses special tokens to identify locations in an image rather than generating coordinates as text." "In our experiments, replacing the pointing head with text-generated coordinates reduced performance."
- **Native segmentation** "without relying on a separate segmentation model": a special mask token shares components with the pointing head; "a lightweight refinement step improves the accuracy of mask boundaries." Mask-decoder caption: queries "scored against image features at several scales"; refinement "uses weights predicted from image features."
- Can **accept depth maps as input**.
- **Presence confidence:** "Molmo 3 also estimates the likelihood that an object or location described in a query is present. Users can adjust the confidence threshold that determines whether the model returns a grounding result or indicates that no match was found."

### Training and data
- Two stages: images first, then video and multi-image. Stage 2 combines Molmo 2's SFT data, stage-1 examples, and new grounding, geometry and embodied data, "drawing on 22.32 million unique training examples."
- **11 new datasets** from human annotation, synthetic generation and curation. Named in the post:
  - **DepthPoints, NormPoints, MultiViewPoints**: examples proposed and verified per point from imperfect 3D sources using local depth, calibrated multi-view observations and agreement between independent estimators, across "more than 30 source datasets spanning RGB-D, LiDAR, SLAM, stereo video, robotics, and simulation." Accepted surface normals have "a median angular error of just 0.79° relative to laser scans."
  - **DoPoints**: step-by-step instructions where each part gets a point and a motion (hold, move in a direction, press inward, pull outward). A VLM proposes steps, humans annotate points and motions, a model reviews, a person resolves unclear cases. "24,000 object renders with 75,000 annotated points from 552 annotators, along with 23,000 task frames containing another 66,000 points." Human points and motions beat VLM-generated ones, "particularly when predicting directions of movement."
  - **Molmo3-SR**: spatial QA generated from parsed 3D scenes, with facts computed from geometry and phrased by a language model.
- **2D-to-3D augmentation**: placeholder 3D values on 2D grounding examples, excluded from the loss. Removing it in a single-task fine-tune dropped referring-expression 3D detection "from 67.7 to 48.0 F1."

### Results (as the post states them)
- "We tuned prompts and thinking settings for the competing models in our comparisons."
- **Depth-Eval** (17 datasets): Molmo 3 8B **83.0** vs 62.0 for Gemini 4 Argon.
- **NYUv2 normals**: 67.8% within 11.25° vs 55.9% for Gemini 4 Argon.
- **Normal-Eval** (answerable points): 74.7% vs Metric3D v2 72.4%, GPT-6 Astra 56.7%, Gemini 4 Argon 56.6%, Qwen3.8-27B 23.4%. On the full benchmark including points with no surface: 75.4% vs 70.6% for Metric3D v2, "because it refuses 88.2% of unanswerable points."
- **Distance-Eval**: 76.0% (8B), 77.3% (4B) vs 58.3% Gemini 4 Argon and 55.2% GPT-6 Astra.
- **2D MVP-Eval**: Molmo 3 8B **83.0** "on 2D MVP-Eval's measure of point location and visibility, averaged across data sources," vs GPT-6 Astra **68.2** and Gemini 4 Argon **63.7**.
- **3D MVP-Eval**: 66.6 vs 12.3 for GPT-6 Astra, "the best of the closed models."
- **CrossPoint**: "Molmo 3 8B scores **90.1%** on the correspondence-pointing subtask versus Gemini 4 Argon's **92.2%**."
- **RefDepth-Eval**: Molmo 3 4B 79.9 F1 vs 64.1 for Gemini 4 Argon.
- **PixMoPoints-Eval2** pointing: 86.8 F1 vs GPT-6 Astra 83.4 and Gemini 4 Argon 89.0. Segmentation on the same benchmark: 68.7 mIoU vs Gemini 4 Argon 69.5 and SAM 3 53.5.
- **SACo/Gold** (segmentation, mIoU): Molmo 3 8B **84.0**, leading other open-weight VLMs; **SAM 3 92.2**, "partly because it's better at determining when not to return a mask."
- **gRefCOCO**: fine-tuned Molmo 3 4B 75.2 gIoU vs 71.9 for SegCompass.
- **Spatial reasoning** (seven benchmarks): Molmo 3 4B averages 64.5 vs 55.1 for Qwen3.8-27B.
- General abilities: "nearly the same average performance as Molmo 2," with a small drop on long video, "likely due to omitting long-context fine-tuning and removing bi-directional attention between frames to reduce training compute."

### Robotics (backbone study)
- "We also evaluated Molmo 3 4B as the backbone of a vision-language-action policy, changing only the backbone when comparing it with similarly sized Qwen models."
- **LIBERO 98.2%** and **LIBERO-Plus 86.2%**, "comparably to Qwen."
- **RoboTwin 2.0 Hard 28.7%** vs 16.3% for Qwen3.5-4B. **RoboSPA-Spatial 62.8%** vs 58.0%.
- The post gives no action-head details and does not list a policy among the released artifacts.

### Looking ahead
- Ai2 is "interested in further improving Molmo 3's pointing and segmentation architecture and exploring post-training to better integrate Molmo 3's 3D and grounding abilities with reasoning." Nothing about a follow-on action model is said.

## Entities mentioned
- [Molmo 3](../entities/molmo3.md), [Molmo](../entities/molmo.md), [Ai2](../entities/ai2.md)
- [Gemini 4 Argon](../entities/gemini-4-argon.md), [GPT-6 Astra](../entities/gpt-6-astra.md), [Qwen](../entities/qwen.md)
- [LIBERO](../entities/libero.md), [RoboTwin](../entities/robotwin.md)

## Concepts touched
- [Embodied-reasoning VLMs](../concepts/learning/embodied-reasoning-vlms.md)
- [VLA models](../concepts/learning/vla-models.md)
- [Spatial intelligence](../concepts/world-models/spatial-intelligence.md)

## Open questions
- The blog's CrossPoint and 2D MVP-Eval figures differ from the model card's; see [Molmo 3](../entities/molmo3.md#where-the-sources-disagree).
- The post says the training data is released; which of the 11 datasets are public at ingest was not checked.
