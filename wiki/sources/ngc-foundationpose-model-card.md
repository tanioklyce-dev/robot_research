---
title: "FoundationPose model card (NVIDIA NGC catalog)"
type: source
url: https://catalog.ngc.nvidia.com/orgs/nvidia/isaac/models/foundationpose
api_url: https://api.ngc.nvidia.com/v2/models/nvidia/isaac/foundationpose
local_path: raw/2026-12-06-ngc-foundationpose-model-card.md
sha256: 2ec16dab1c8dd4bc168f8a23ee4d7d9eade1a3abd2e64f014312acdbd03bdb32
drift_check: "the catalog page is a JavaScript app and the card text comes from a JSON API, so there is no page the text comparison can fetch; re-pull the api_url by hand"
author: NVIDIA
published: 2024-05-28 (card created; last updated 2025-10-13)
ingested: 2026-12-06
license: "NVIDIA Model EULA (TAO Toolkit models EULA); not open source"
format: "model card text from the NGC catalog API, unmodified below a provenance header"
tags: [foundationpose, nvidia, isaac-ros, pose-estimation, 6d-pose, object-tracking, tensorrt, jetson-agx-orin, synthetic-data, isaac-sim, objaverse, bop, model-card, vendor-source]
---

## Summary

NVIDIA's model card for **[FoundationPose](../entities/foundationpose.md)**, the 6D object pose estimator and tracker behind `isaac_ros_foundationpose`. Given an RGB image, a depth map and a 3D model of one specific object, it returns that object's pose, and then tracks it. With no 3D model it can work from a few reference images with depth. The card says it needs no further training for new objects. It is the deployment primary: what the weights are, how to turn them into TensorRT engines, what they were trained on, and how fast they run on a Jetson.

**The number that matters for a robot: 4.6 pose estimates per second on a Jetson AGX Orin, against 746 per second once tracking.** Finding an object is slow; following it is cheap.

## Key claims

- **Architecture:** three modules. A pose **refinement** network, a pose **selection** (scoring) network, and an optional **neural object field** (a signed-distance MLP, from BundleSDF) that renders objects for which no CAD model exists. Coarse global poses are sampled, rendered, refined against crops of the camera image, and the scorer picks one.
- **Inputs:** image, depth map, and the object's 3D model (or a few RGB-D reference images). The card describes one object per query, *"a specific object passed into the network."*
- **Weights:** two networks, `refine_model` and `score_model`. Version `1.0.0` is encrypted ETLT (key `foundationpose`, converted with `tao-converter`); `1.0.0_onnx` is the same weights as plain ONNX. The catalog's latest version is `1.0.1_onnx`, 132 MB, FP16.
- **TensorRT only.** *"This model can only be used with TensorRT."* Engine shapes are 160 × 160 × 6 inputs with a batch from 1 to **252**, which is the number of pose hypotheses scored at once.
- **Platform text is dated:** *"Ubuntu 22.04 with CUDA 11.6 or Jetpack 6.0 DP and later."*
- **Training data:** entirely synthetic, from Isaac Sim. **678,000 images**, each with several object poses, augmented eightfold to 5.4 million; 41K object models from Objaverse and 1K from Google Scanned Objects, with photographic textures. No real images.
- **Training:** the object field, refiner and scorer are pretrained separately; then the field is frozen and the others fine-tuned with a contrastive loss and a cross-entropy loss.
- **Accuracy (BOP unseen-object 6D localisation, average recall, RGB-D, no fine-tuning on the target sets):**

| Core | LM-O | T-LESS | TUD-L | IC-BIN | ITODD | HB | YCB-V |
|---|---|---|---|---|---|---|---|
| 0.726 | 0.733 | 0.617 | 0.906 | 0.528 | 0.609 | 0.809 | 0.882 |

  The card says it was ranked first for unseen objects in March 2024.
- **Speed (FP16, `trtexec`):**

| Platform | Pose estimation | Pose tracking |
|---|---|---|
| Jetson Orin | 4.6 per second | 746.0 per second |
| RTX 4060 Ti | 8.7 per second | 1,599.4 per second |
| RTX 4090 | not given | not given |

  The table's caption says Jetson **AGX** Orin. The RTX 4090 row is empty.
- **Stated limitations:** poor depth on *"highly reflective or transparent objects"* gives wrong poses; acute motion blur degrades pose and tracking.
- **Paper:** Wen, Yang, Kautz and Birchfield, "FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects" (arXiv 2312.08344). Not in this wiki.
- **Licence:** the model EULA, with guest download allowed. The card's ethics section rests on the training set being synthetic and containing no people.

## Cross-check against other sources

- The [Isaac ROS 5.0 announcement](nvidia-isaac-ros-5-0-blog.md) links to this card and says FoundationPose is now an agent-ready inference library *"up to 5.5x faster."* **This card was last updated 2025-10-13, eleven months before that claim, and its speed table predates it.** The 4.6 per second figure is therefore not the 5.0 library's.
- The [R²D² perception post](nvidia-r2d2-3d-perception-mapping-blog.md) describes the same model. The [GB300 case study](nvidia-r2d2-gb300-tester-tray-assembly-blog.md) found it unreliable on small, textureless connectors and replaced it with a per-part model. The card's limitations list reflective and transparent objects but not small or textureless ones.
- The card's "pose tracking" rate is a network throughput from `trtexec`, not an end-to-end ROS node rate with rendering and pre-processing.

## Entities mentioned

[FoundationPose](../entities/foundationpose.md) · [Isaac ROS](../entities/isaac-ros.md) · [NVIDIA](../entities/nvidia.md) · [Isaac Sim](../entities/nvidia-isaac-sim.md) · [Jetson AGX Orin](../entities/jetson-agx-orin.md)

## Concepts touched

None with a page of its own. 6D object pose estimation has no concept page.

## Open questions

- What does the 5.0 inference library measure on an Orin NX or Orin Nano? The card covers AGX Orin only, on an older stack.
- How does it need the object's 3D model supplied in practice, and how good must the mesh be? The card says only that one is an input.
- The paper is not ingested.
