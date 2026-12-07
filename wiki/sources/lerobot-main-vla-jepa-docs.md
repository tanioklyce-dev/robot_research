---
title: "LeRobot docs (main): VLA-JEPA"
type: source
url: https://huggingface.co/docs/lerobot/main/en/vla_jepa
fetch_url: https://raw.githubusercontent.com/huggingface/lerobot/main/docs/source/vla_jepa.mdx
local_path: raw/2026-12-06-lerobot-main-vla-jepa-docs.md
sha256: fedb944f15663c66e210a258bcd0c971ed4882d09517ac795e201a2de27d764f
author: Hugging Face LeRobot team
published: 2026-10-26 (last commit to the file, 5831498)
ingested: 2026-12-06
venue: "LeRobot documentation, `main` branch (not version-pinned; expect drift)"
license: "Apache 2.0 (weights and integration code)"
format: "MDX source of the docs page, unmodified below a provenance header"
tags: [lerobot, vla-jepa, jepa, v-jepa-2, qwen, flow-matching, libero, cross-embodiment, fine-tuning, gripper, vendor-source]
---

## Summary

**The primary for [VLA-JEPA](../entities/vla-jepa.md) inside [LeRobot](../entities/lerobot.md).** The `vla_jepa` policy is a port of the authors' model with three converted checkpoints. The page states plainly what the [paper](vla-jepa-paper.md) leaves implicit: **at inference only Qwen and the action head run**, and for fine-tuning, turning the world model off *"is sufficient for good action performance."* It also exposes two things the paper does not: a flag that exists because the default world-model context **can leak future frames into the predictor**, and gripper post-processing that silently breaks on any robot that is not LIBERO.

## Key claims

### Components
| Component | Module | Role |
|---|---|---|
| Qwen3-VL backbone (`Qwen/Qwen3-VL-2B-Instruct`) | `Qwen3VLInterface` | images and instruction → context tokens |
| DiT-B action head | `VLAJEPAActionHead` | flow matching over the action chunk |
| V-JEPA 2 world model | `ActionConditionedVideoPredictor` | video-prediction loss, **training only** |

- The DiT-B preset is 12 heads × 64 = a **768-wide** transformer that projects to a 1024-wide output (`action_hidden_size`). The paper's Table 6 lists only "token dimension 1024".
- The predictor's input width is `num_views × 1024`, 2048 for the released checkpoints.

### Checkpoints (converted from `ginwind/VLA-JEPA`)
| Checkpoint | Data | Cameras |
|---|---|---|
| `lerobot/VLA-JEPA-LIBERO` | LIBERO | 2 (agentview, wrist) |
| `lerobot/VLA-JEPA-Pretrain` | DROID 1.0.1 | 2 (exterior left views) |
| `lerobot/VLA-JEPA-SimplerEnv` | OXE Bridge / RT-1 | 1, duplicated |

All have 7-dimensional actions and the world model enabled.

### Defaults that matter
- `chunk_size` 7, `n_action_steps` 7, `num_inference_timesteps` 4, `num_video_frames` 8.
- **`world_model_loss_weight` 0.1.** This is the β the paper does not give.
- **`causal_world_model_context`, default `False`.** Turning it on encodes the world-model context *"causally (one prefix-only V-JEPA2 pass per context position) so bidirectional attention can't leak future frames into the predictor input."* So with the default, the V-JEPA 2 encoder's bidirectional attention lets later frames influence the features of earlier ones that the predictor reads.
- `resize_images_to` defaults to `None`, which keeps native resolution; a 720 × 1280 camera *"can exhaust GPU memory"* because Qwen3-VL's patch count grows with it. The released checkpoints use 224 × 224.
- `clip_normalized_actions` is applied only under min-max normalization.

### The gripper trap
`pre_snap_gripper_action` and `binarize_gripper_action` are ported from the starVLA LIBERO evaluation loop. `pre_snap` writes {0, 1} in normalized space, and `binarize` then compares the **unnormalized physical value** with a threshold of 0.5. *"For a gripper measured in degrees, mm or [0, 100], both values land above the threshold and the commanded gripper becomes a constant."* Both default to `False` for that reason, and the processor factory warns when the dataset statistics cannot work.

### Fine-tuning
- From `lerobot/VLA-JEPA-Pretrain`. `freeze_qwen=true` trains the action head only.
- **New embodiment:** `reinit_modules` lists the prefixes allowed to mismatch (`action_encoder`, `action_decoder`, `state_encoder`); any other shape mismatch raises. Drop `state_encoder` for a robot with no proprioception.
- **Camera count.** The world model is built for two views. One-view data is duplicated. With more than two, all views go to Qwen and only the first two go to the world model.
- **`enable_world_model=False`** skips the JEPA loss and loads only Qwen and the head: *"This is sufficient for good action performance."*

### Reproduction on LIBERO (`lerobot/VLA-JEPA-LIBERO`, 10 episodes per task)
| Suite | Episodes | Successes as printed | Rate as printed |
|---|---|---|---|
| libero_spatial | 100 | 93 | 95.0% |
| libero_object | 100 | 100 | 100.0% |
| libero_goal | 100 | 98 | 98.0% |
| libero_10 | 100 | 96 | 93.0% |
| Overall | 400 | 387 | 96.5% |

> [!warning] The table contradicts itself
> 93 of 100 is printed as 95.0% and 96 of 100 as 93.0%. The printed successes sum to 387, which is 96.75%, not 96.5%. The printed rates average to 96.5% and would need 386 successes. Either the successes or the rates for Spatial and LIBERO-10 are wrong. Read the result as **about 96.5% on 400 episodes**, against the paper's 97.2% on 2,000.

- The checkpoints table calls the LIBERO checkpoint's dataset "LIBERO-10", while the evaluation runs all four suites and the training recipe uses the full `HuggingFaceVLA/libero` dataset.

## Cross-check against other sources

- **Confirms [Seeed's caveat](seeed-paper-reading-vla-jepa.md)** that the predictor's temporal mask *"does not guarantee strict causality of the video encoder's historical features."* The flag is the fix, and it is off by default. The paper's "leakage-free" claim holds for the VLM, which never sees a future frame. It does not hold for the predictor's inputs under the default setting.
- **Confirms β = 0.1**, which Seeed took from the code.
- **Does not confirm** two of Seeed's statements: that `freeze_qwen=true` also disables world-model training, and that the loss is L1 with Beta time sampling. The page is silent on all three.
- Seeed gave no LeRobot reproduction score; this page has one.

## Entities mentioned

[LeRobot](../entities/lerobot.md) · [VLA-JEPA](../entities/vla-jepa.md) · [V-JEPA 2](../entities/v-jepa-2.md) · [Qwen](../entities/qwen.md) · [LIBERO](../entities/libero.md) · [DROID](../entities/droid.md) · [SimplerEnv](../entities/simplerenv.md)

## Concepts touched

[JEPA](../concepts/world-models/jepa.md) · [World-action model](../concepts/world-models/world-action-model.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Cross-embodiment](../concepts/learning/cross-embodiment.md) · [VLA models](../concepts/learning/vla-models.md)

## Open questions

- Does `causal_world_model_context=True` change results? If leaked context made the paper's world-model loss easier, the reported human-video gains were measured with it.
- *"Sufficient for good action performance"* without the world model is a claim with no number attached. It matters, because the paper has no such ablation.
- The page gives no memory or latency figures, and no fine-tuning result on a real robot.
- This is `main`, not a release. The file last changed 2026-10-26.
