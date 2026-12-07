---
title: FoundationPose
type: entity
subtype: model
created: 2026-12-06
updated: 2026-12-06
sources: 4
tags: [foundationpose, nvidia, isaac-ros, pose-estimation, 6d-pose, object-tracking, tensorrt, synthetic-data]
---

**FoundationPose** — NVIDIA's model for **6D pose estimation and tracking of objects it was not trained on** (Wen, Yang, Kautz, Birchfield; arXiv 2312.08344, not ingested). Given an RGB-D view and either a 3D model of the object or a few reference images, it returns the object's position and orientation and then tracks it. It ships in [Isaac ROS](isaac-ros.md) as `isaac_ros_foundationpose`.

## How it works

Three modules: a pose refinement network, a pose scoring network, and an optional neural object field for objects with no CAD model. Up to 252 pose hypotheses are rendered, refined against the camera crop and scored ([NGC model card](../sources/ngc-foundationpose-model-card.md)).

## What it costs to run

| Platform | First pose | Tracking |
|---|---|---|
| Jetson AGX Orin | 4.6 per second | 746 per second |
| RTX 4060 Ti | 8.7 per second | 1,599 per second |

FP16 TensorRT, network throughput only ([NGC model card](../sources/ngc-foundationpose-model-card.md)). The model runs only under TensorRT. The card dates from before Isaac ROS 5.0, which repackaged FoundationPose as an inference library NVIDIA calls *"up to 5.5x faster"* ([5.0 announcement](../sources/nvidia-isaac-ros-5-0-blog.md)); no figures for that version are in the wiki.

## Training

Synthetic only: 678,000 Isaac Sim images over about 42,000 object models from Objaverse and Google Scanned Objects ([NGC model card](../sources/ngc-foundationpose-model-card.md)).

## Where it falls short

- Reflective and transparent objects, through bad depth; heavy motion blur ([NGC model card](../sources/ngc-foundationpose-model-card.md)).
- **Small, textureless parts.** NVIDIA's own GB300 assembly team found it unreliable on connectors and replaced it with a per-part model ([GB300 case study](../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md)).
- It needs a model or reference views of each object, and the card describes one object per query.

## Licence

NVIDIA's model EULA, not an open-source licence. Weights download without an account.

## Related

- [Isaac ROS](isaac-ros.md) — the ROS 2 packaging.
- [GraspGen](graspgen.md) — grasp generation, the step after pose in a pick pipeline.
- [nvblox](nvblox.md) — the mapping component of the same perception stack.

## Mentioned in

- [FoundationPose model card (NGC)](../sources/ngc-foundationpose-model-card.md) — weights, TensorRT conversion, training data, speed.
- [Isaac ROS 5.0 announcement](../sources/nvidia-isaac-ros-5-0-blog.md) — the agent-ready inference library.
- [R²D² 3D perception post](../sources/nvidia-r2d2-3d-perception-mapping-blog.md) — FoundationPose in NVIDIA's five-part perception stack.
- [GB300 tester-tray assembly case study](../sources/nvidia-r2d2-gb300-tester-tray-assembly-blog.md) — where it was replaced.
