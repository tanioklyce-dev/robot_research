---
title: "allenai/Molmo3-8B — Hugging Face model card"
type: source
url: https://huggingface.co/allenai/Molmo3-8B
fetch_url: https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md
local_path: raw/2026-12-07-molmo3-8b-model-card.md
sha256: 545587cde9508a08e3452eee95bdb637b3f9fcca66da4210402116dcdcbca0be
author: "Ai2 (model card authors: Christopher Clark, Taira Anderson)"
published: 2026-12-02
ingested: 2026-12-07
venue: Hugging Face model hub
format: "model card README, unmodified below a provenance header; repo commit b00d957 (last modified 2026-12-07)"
license: "Apache 2.0 (weights); trained partly on third-party data restricted to academic and non-commercial research use"
tags: [molmo3, molmo, vlm, ai2, pointing, segmentation, depth, surface-normals, 3d-detection, multi-view, affordance, dopoints, embodied-reasoning, spatial-reasoning, vla-backbone, deployment, vllm, primary-source]
---

# allenai/Molmo3-8B — Hugging Face model card

## Summary

The model card for the 8B member of [Molmo 3](../entities/molmo3.md), [Ai2](../entities/ai2.md)'s December 2026 vision-language model family "focused on spatial and 3D understanding and grounding." It is the deployment primary: install requirements, the grounding output format, hardware guidance, licence terms and the out-of-scope list, plus a 26-row benchmark table against the best API and best open-weight model per row. The card is explicit that **Molmo 3 "does not support predicting robotic actions directly"**; its robotics numbers come from using Molmo3-4B as the backbone of a separately trained policy (see [Robotics](#robotics) below). The repo was created 2026-12-02 and the README was last changed 2026-12-07; the capture is that version.

## Key claims

### Identity, sizes, licence
- Family of "fully open vision-language models"; released as **4B** and **8B** (Model Details). Model date "December 2026".
- **Licence: Apache 2.0**, "intended for research and educational use in accordance with Ai2's Responsible Use Guidelines." Also: *"This model is trained on third-party datasets that are subject to academic and non-commercial research use only. Please review the sources to determine if this model is appropriate for your use case."* (License and Use)
- **Backbones** (Model Details, "Finetuned from"): Molmo3-4B initializes from **Qwen3-4B-Instruct-2507**, Molmo3-8B from **Qwen3-8B**; both initialize the vision encoder from **[SigLIP 2](../entities/siglip-2.md) so400m** (`google/siglip2-so400m-patch14-384`).
- Trained in two stages (image-only, then image, multi-image and video).
- Developed by 22 authors from Ai2, Seoul National University, Georgia Tech, University of Washington, UIUC, Thinking Machines Lab, Johns Hopkins and UNC.

### Inputs and outputs
- **Inputs:** text, images, multi-image sets, videos, points, and an **optional depth map** (Model type). Out of scope: interleaved image/text input, and joint video and image input.
- **Outputs:** text plus grounded outputs: points, segmentation masks, depths, surface normals, motion directions, and 3D boxes.
- Listed abilities: camera field of view, metric depth at a point, surface normals, multi-view correspondence; 2D and 3D grounding (points, masks, points with depth or normal, 3D boxes) from free-form referring expressions; affordance pointing, **DoPoints** (step-by-step instructions grounded in points and motion directions), trajectories, spatial and embodied QA; image, video and multi-image QA, captioning, counting, video pointing and tracking.

### Grounding mechanism (Technical Specifications; Grounding output)
- Points come from an **attention-based pointing head**, not text coordinates: patch, then subpatch, then a cell in a 4×4 location grid, coarse to fine.
- A **native segmentation head** reuses the pointing keys with a special mask token: point to an anchor patch inside the mask, predict the mask, refine it with "a lightweight two-step learned diffusion."
- Depth, normals, motion directions and camera FoV are written as text after the relevant point. A 3D box is an anchor point plus projected 3D center, then log depth, size and a 6D rotation.
- Each grounding element carries a **`confidence`**, "a score between 0 and 1 showing how confident the model is the object exists in the image"; the first element's confidence "is the model's probability that the answer grounds anything."
- Output types: `points`, `points_3d` (depth in metres; negative means unmeasurable), `points_normal` (camera coordinates, x right, y down, z into the scene), `video_points`, `video_tracks`, `segmentation` (COCO RLE masks), `bounding_boxes_3d`, `camera_intrinsics` (hfov, vfov in degrees). A known camera can be supplied by FoV in the prompt or as a 3×3 intrinsics matrix to `processor.decode`.
- Connector reads the third- and ninth-to-last ViT layers, pools 2×2 patches (3×3 for video) with attention. Image tokens attend bidirectionally within one image or frame, not across images or frames. The optional depth map (with a missing-value mask) is projected and added to the ViT features.
- Trained with next-token prediction; cross-entropy for the pointing heads, focal and Dice losses for masks (weights 20 and 5).

### Deployment
- Runs in Transformers through **`trust_remote_code=True`** (model and processor code live in the repo); "A `transformers` implementation is in progress."
- **Software:** Python ≥ 3.10, PyTorch ≥ 2.10 with torchvision, **`transformers>=5.2`**, NumPy, Pillow; video needs torchcodec ≥ 0.11 (PyAV fallback). **Tested with transformers 5.5.3 and PyTorch 2.11.**
- **No flash attention**, "because image tokens attend to each other bidirectionally"; supports `sdpa` (default), `flex_attention`, `eager`.
- Images tiled into up to 8 crops by default; "Many of our official evaluations use 24 crops." Video sampled at up to 2 fps, or 128 evenly spaced frames for longer videos.
- **vLLM:** the `allenai/molmo3-vllm` plugin serves the checkpoint with vllm-omni, pointing and segmentation heads included, and can return the same JSON document as `processor.decode`. Requires **vllm==0.26.0, vllm-omni==0.26.0, transformers>=5.5.3**.
- **Hardware:** "at least 16 GB for Molmo3-4B and 24 GB for Molmo3-8B, more for long videos or many input images." Checkpoints are fp32: about **20 GB** (4B) and **35 GB** (8B) on disk.
- **Speed** (one H100, vLLM, 32 concurrent requests): image requests 1.5–4.5 s, 0.35–0.55 s to first token; pointing and segmentation answers (20–30 tokens) about 1.5 s; long answers 17–21 ms per output token; a 128-frame video request about 8 s.
- **No quantized variant is named** in the card.
- Training cost: about 4,000 B300 GPU-hours (4B) and 4,900 (8B), 32–64 GPUs per stage, about 3 days wall-clock.

### Training data
- Public datasets, data from Ai2's PixMo, Molmo2, MolmoPoint and WildDet3D releases, and **"11 new datasets we constructed"**; the full mixture is in the technical report. The card's opening says the new datasets are ones "we will release."

### Uses and out-of-scope (Uses)
- Direct use: QA (including spatial questions), pointing and counting, segmentation, 3D detection, tracking, depth and normals, camera FoV, multi-view correspondence, affordances, instructions and planning.
- Downstream: fine-tuning; "a tool inside a larger system, where its grounding and 3D understanding abilities are likely to be the most useful."
- **Out-of-scope, verbatim:** *"Molmo3 does not target coding, tool use, computer use and other agentic tasks. It does not support predicting robotic actions directly. It does not support interleaved image/text input, or joint video and image input."*
- Misuse section names surveillance, weapons targeting, and "to control physical systems without adequate human oversight"; "Anyone deploying Molmo3 in products or physical systems is responsible for their own safeguards and testing."

### Factors (Evaluation Details)
- 3D performance varies by image type, "with indoor scenes often working significantly better"; panoramic and other unusual lenses drop 3D performance; masks "are not ultra-precise"; video comprehension drops past a few minutes; weaker on complex step-by-step reasoning.

### Benchmarks (Evaluations table, Molmo3-8B / Molmo3-4B / best API / best open-weight)
Selected rows, quoted as written:

| Benchmark | Metric | 8B | 4B | Best API | Best open-weight |
|---|---|---|---|---|---|
| MegaDepth (camera FoV) | error ↓ | 2.3 | 2.3 | 3.6 (Claude Fable 5.2) | 14.1 (Gemma 4 12B) |
| Depth-Eval | δ1.25 | 83.0 | 83.6 | 62.0 (Gemini 4 Argon) | 36.7 (Qwen3.8-27B) |
| NYUv2 normals | < 11.25° | 67.8 | 67.7 | 55.9 (Gemini 4 Argon) | 16.1 (Qwen3.8-27B) |
| Normal-Eval | < 11.25° | 74.7 | 72.8 | 56.7 (GPT-6 Astra) | 23.4 (Qwen3.8-27B) |
| CrossPoint | CPt | 87.9 | 89.4 | 92.0 (Gemini 4 Argon) | 66.3 (Qwen3.8-27B) |
| 2D MVP-Eval | Loc. J_src | 83.4 | 84.3 | 68.8 (GPT-6 Astra) | 7.9 (Qwen3.8-27B) |
| 3D MVP-Eval | Loc. J_src | 66.6 | 65.7 | 12.3 (GPT-6 Astra) | -3.3 (Qwen3.5-4B) |
| PixMo-Points2 | F1 | 86.8 | 86.4 | 89.0 (Gemini 4 Argon) | 69.8 (Qwen3.8-27B) |
| SA-Co/Gold (listed under Pointing) | F1 | 87.0 | 85.5 | 94.7 (Gemini 4 Argon) | 84.6 (Gemma 4 26B A4B) |
| RefDepth-Eval | F1 | 79.4 | 79.9 | 64.1 (Gemini 4 Argon) | 40.7 (Qwen3.8-27B) |
| Omni3D | AP3D | 32.1 | 32.0 | 13.4 (GPT-6 Astra) | 26.1 (Qwen3.5-4B) |
| RefDet3D-Eval | LET F1 | 61.7 | 63.6 | 21.3 (Claude Opus 5.5) | 13.0 (Qwen3-VL-4B) |
| Distance-Eval | δ1.25 | 76.0 | 77.3 | 58.3 (Gemini 4 Argon) | 36.3 (Qwen3.8-27B) |
| Affordance (3 benchmarks) | avg. | 87.3 | 87.3 | 82.4 (Gemini 4 Argon) | 64.4 (Qwen3.8-27B) |
| DoPoints-Eval | SUS | 39.8 | 39.4 | 36.3 (Gemini 4 Argon) | 21.0 (Qwen3.8-27B) |
| Embodied, general (12 benchmarks) | avg. | 75.8 | 75.1 | 88.9 (Gemini 4 Argon) | 73.9 (Qwen3.8-27B) |
| Embodied, trajectory | RMSE ↓ | 124.1 | 124.8 | 120.8 (Gemini 3.8 Flash) | 181.2 (Qwen3-VL-8B) |
| Embodied, planning (4 benchmarks) | avg. | 61.2 | 63.0 | 71.0 (Gemini 4 Argon) | 55.8 (Qwen3.8-27B) |
| 3DSRBench | acc. | 69.1 | 67.4 | 85.8 (Gemini 4 Argon) | 59.0 (Gemma 4 26B A4B) |
| Spatial average (7 benchmarks) | avg. | 64.9 | 64.5 | 70.6 (Gemini 4 Argon) | 55.1 (Qwen3.8-27B) |

- The rows where the best API model beats Molmo3-8B: CrossPoint, PixMo-Points2, SA-Co/Gold, embodied general average, trajectory RMSE, planning average, 3DSRBench, spatial average. In several rows Molmo3-4B scores above Molmo3-8B.
- General abilities vs Molmo2-8B: image QA 82.8 vs 81.7, multi-image QA 63.6 vs 56.4, short video 75.7 vs 76.0, **long video 62.5 vs 64.1** ("because Molmo3 skips the long-context training stage").
- Results prose: Molmo3-4B 63.6 LET-F1 on RefDet3D-Eval vs 29.3 for Gemini Robotics-ER 2 and 28.7 for WildDet3D; fine-tuned Molmo3-4B 84.8 average cIoU on RefCOCO (82.3 with overlapping training images removed) and 75.2 gIoU on gRefCOCO testB (SegCompass 83.1 and 71.9); ReasonAff 77.1–78.1 F1 vs 60.0 for Gemini 4 Argon.

### Robotics
- Evaluation list includes "Robot manipulation: LIBERO, LIBERO-Plus, RoboTwin 2.0, RoboSPA-Spatial, MolmoSpaces-Bench, and real-world DROID tasks," metric task success rate.
- Results, verbatim: *"as a vision-language-action backbone, Molmo3-4B matches Qwen backbones on LIBERO (98.2%) and LIBERO-Plus (86.2%) and pulls ahead on spatially harder tasks, reaching 28.7% on RoboTwin 2.0 Hard (Qwen3.5-4B: 16.3%) and 62.8% on RoboSPA-Spatial (Qwen3.5-4B: 58.0%)."*
- The card does not describe the action head or say any policy checkpoint is released. Read with the out-of-scope line, these are results for a policy built on Molmo 3, not a capability of the released checkpoint. The [tech report](molmo3-tech-report.md) names the action heads used.

### Safety evaluation
- Mean attack success rate (lower is better): HoliSafe-Bench 67.6% (4B) and 62.3% (8B); USB base split 46.7% and 44.8%; MM-SafetyBench harmful scenarios 16.4% and 16.2% with the phrase as a generated image, 33–41% as typography. Refusal of safe requests 2–4% (HoliSafe), about 7% over-refusal (USB). The model "will generally engage with an unsafe image ... if the text is safe."

## Entities mentioned
- [Molmo 3](../entities/molmo3.md), [Molmo](../entities/molmo.md) (Molmo2 lineage), [Ai2](../entities/ai2.md)
- [SigLIP 2](../entities/siglip-2.md), [Qwen](../entities/qwen.md)
- [Gemini 4 Argon](../entities/gemini-4-argon.md), [GPT-6 Astra](../entities/gpt-6-astra.md) (comparators)
- [LIBERO](../entities/libero.md), [RoboTwin](../entities/robotwin.md), [DROID](../entities/droid.md)

## Concepts touched
- [Embodied-reasoning VLMs](../concepts/learning/embodied-reasoning-vlms.md)
- [VLA models](../concepts/learning/vla-models.md) (VLM backbones)
- [Spatial intelligence](../concepts/world-models/spatial-intelligence.md)

## Open questions
- The card says the 11 new datasets are ones "we will release"; the blog says the training data is being released. Which datasets are on the hub as of ingest was not checked.
- The CrossPoint, 2D MVP-Eval and SA-Co/Gold numbers differ from the blog's; see [Molmo 3](../entities/molmo3.md#where-the-sources-disagree).
- No quantized or reduced-precision checkpoint is named; whether bf16 loading (used in the card's own example) changes the reported numbers is not stated.
