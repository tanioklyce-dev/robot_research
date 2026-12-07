---
title: "LeRobot docs (main): Praxis-1"
type: source
url: https://huggingface.co/docs/lerobot/main/en/praxis
fetch_url: https://raw.githubusercontent.com/huggingface/lerobot/main/docs/source/praxis.mdx
local_path: raw/2026-12-06-lerobot-main-praxis-docs.md
sha256: 64be7242c26629d7d47d8fa4d6db02d3cf0385031d5242c7df2bf104613d94ff
author: Hugging Face LeRobot team
published: 2026-11-16 (last commit to the file, 7910c20)
ingested: 2026-12-06
venue: "LeRobot documentation, `main` branch (not version-pinned; expect drift)"
format: "MDX source of the docs page, unmodified below a provenance header"
tags: [lerobot, praxis-1, runway, world-action-model, droid, yam, lora, fine-tuning, blackwell, rtx-pro-6000, jetson-thor, flash-attention, remote-inference, reproducibility, vendor-source]
---

## Summary

**The primary for [Praxis-1](../entities/praxis-1.md) inside [LeRobot](../entities/lerobot.md).** The `praxis` policy is Runway's model code vendored in-tree (from `praxis-1-oss` at commit 8dad1a4), with converted DROID, YAM and base checkpoints on the Hub. The page is mostly a reproducibility record: the port is **bitwise equal** to Runway's pipeline on identical inputs across H100, B200, GB300 and RTX PRO 6000 Blackwell, and matches it closed-loop at 54/56 on the `droid_guard` simulation suite. Around that it documents what the adapter costs and cannot do: an 80 GB GPU for inference, at least 4 × 80 GB for a full fine-tune, no remote serving, no LeRobot robot class that can execute its commands, and nothing for SO-101.

## Key claims

### What ships
- Model: a 27B-parameter MoE video backbone (27.2B in the memory arithmetic), about 3B active per token, plus the action expert; frozen Wan2.2 VAE and Qwen3.5-2B text encoder pulled from their own Hub repositories.
- **Checkpoints:** `runwayml/praxis-1-droid-lerobot` (single-arm Franka, 54 GB), `runwayml/praxis-1-yam-lerobot` (bimanual), `runwayml/praxis-1-base-lerobot` (no rig heads; does not load as a policy until `init_heads.py` runs).
- Install: `pip install -e ".[praxis,dataset]"`. Runs on the LeRobot 0.7 stack (0.7.1: torch 2.15.0 with CUDA 13.2, transformers 5.22.2) and on LeRobot 0.6's.
- The MuJoCo rig is the separate `praxis-sim` PyPI package. **LeRobot has no environment for it.**

### Hardware
- **Inference needs one GPU with 80 GB.** Weights are 54 GB in bfloat16.
- **RTX PRO 6000 Blackwell (96 GB) works**: inference with the DROID settings peaks at about **62 GB**, on the `triton` attention backend only. FlashAttention-4 has no block-sparse forward on RTX Blackwell, so `flash` cannot run there.
- Datacenter Blackwell: B300/GB300 need a torch build for CUDA 12.9 or later (torch 2.11+cu128 fails with `cutlass cannot run, error 7`). The `flash` backend needs 256-token mask blocks there instead of the checkpoint's 128.
- **Jetson Thor is mentioned once**, as SM110 with *"the same FlashAttention-4 forward"* as datacenter Blackwell. No run, memory figure or latency is given for it.
- No latency figure appears anywhere on the page.

### Interface
- Inputs: an exterior and a wrist camera (any size; the processor makes 224 × 416 tiles), a 7-value state `[x, y, z, roll, pitch, yaw, gripper]` (Franka flange pose, DROID convention), and the instruction. Output: the same seven values as an **absolute Cartesian target for the next 15 Hz tick**.
- Internally the state becomes a quaternion pose8, and the model's command is a wire pose with a 3 × 3 rotation. Action normalization (q99) and the relative-action decode stay inside the session, anchored to the pose at the start of each executed chunk.
- **History.** A ring buffer of the last 25 observations per environment. `n_obs_steps` stays 1, and **`select_action` must be called at every 15 Hz tick with that tick's observation.** The first call of a context window returns 21 commands and later calls 24.
- `n_action_steps` below 24 makes every call a cold start without context. `drop_queued_actions` (a new instruction mid-rollout) also restarts the context.
- `predict_action_chunk` callers must hand back the frames executed since the previous call as a stack.
- Recommended sampler for the DROID checkpoint: 2 Euler steps, flow shift 12.5, text guidance 4.0 on video and none on actions, 1 context chunk. YAM: 2 steps, shift 1.0, no guidance.
- YAM: three views (top and two wrists), 14-value state and action, 20 internal action values (`[xyz, rot6d, gripper]` per arm). Prompts were trained without a closing period.

### Results: `droid_guard` (7 tasks × 8 scenes, 56 episodes, one H100)
| Checkpoint | Runway runner, Runway env | `lerobot-eval`, torch 2.11 | Runway runner, torch 2.15 | `lerobot-eval`, torch 2.15 |
|---|---|---|---|---|
| `praxis-1-droid` (released) | 54/56 | 54/56 | 54/56 | 54/56 |
| Earlier unreleased DROID checkpoint | 45/56 | 45/56 | 46/56 | 46/56 |

- Paired differences are zero with 95% bootstrap intervals of about ±7 to ±14 points. The episodes that flip differ between stacks.
- The earlier checkpoint mostly failed `press_button` (0–3 of 8); the released one solves it (7–8 of 8).
- **A harness effect large enough to matter.** On a B200, `lerobot-eval` scores 51/56 against the Runway runner's 55/56 on torch 2.11 (−7.1 points, interval [−14.3, −1.8], won 0, lost 4). The cause is a **float32 round trip** of pose and command through the DROID 7-value format, moving a pose by about 1e-7, which grows into a different trajectory. Sending Runway's runner through the same conversion reproduces LeRobot's outcome in all 56 episodes.
- The simulator renders with 4× multisampling, so two episodes of the same policy diverge after the first chunk.
- **A silent failure caught.** `transformers` 5.4.0 to 5.5.4 load `Qwen/Qwen3.5-2B` with all 320 language-model tensors missing and randomly initialised. The result is *"a policy that still moves but rarely succeeds (7 of 56)"*. The adapter detects and repairs this.

### Fine-tuning (single-arm only)
- A training window is 93 consecutive frames (chunks of 21, 24, 24, 24). `PraxisPolicy.forward` is bitwise equal to Runway's objective.
- **Full fine-tune:** 218 GB of weights, gradients and optimizer state, so **at least 4 × 80 GB** under FSDP. Recipe: 96 windows per step for 1,200 steps. Measured on 8 × H100: 3.7 s per step, 48.5 GB per rank. One save is 54 GB of model plus about 108 GB of optimizer state.
- **LoRA** (r 16, alpha 32, action-expert projections): 5.5M trainable parameters, a 22 MB adapter. On 4 × H100: 2.3 s per step, 30 GB per rank. **On one RTX PRO 6000: 1.1 s per step, 62 GB.** MoE expert weights take no adapters.
- **Fine-tuning on the Hub copy of DROID makes the policy worse.** `lerobot/droid_1.0.1` stores 180 × 320 video and the checkpoint was trained on 1280 × 720. After 1,000 steps the full fine-tune scores **50/56** and the LoRA adapter **52/56**, against 54/56 for the untouched base.
- About half of DROID episodes have no instruction and are left out.
- **From the base checkpoint:** Runway's own base fine-tune (a day on 8 GPUs) reaches 62.5% on `droid_guard`, against 91% for `praxis-1-droid` trained with about 40 times the windows. *"The base is a tutorial start for a new rig, not a replacement of the released checkpoint."*

### Known limits (stated)
- Two rigs only: single-arm DROID and bimanual YAM. Fine-tuning and simulation are single-arm. No YAM simulation.
- **No real-robot path inside LeRobot.** *"LeRobot's robot classes do not include a Franka, so real-robot use goes through a client that executes Cartesian targets"* on an impedance-controlled arm.
- A batched `select_action` runs its environments sequentially.
- **Remote serving is not supported.** The default chunk runner refuses a policy that conditions on past observations, and the tile step resizes frames so they fail the runner's shape validation.

## Cross-check against other sources

- [Seeed's deep-dive](seeed-paper-reading-praxis-1.md) is confirmed on every integration fact it gave: the three checkpoints, 54 GB and 80 GB, the 25-observation history and per-tick `select_action`, the cold start below 24 action steps, single-arm training only, no remote runner, and 54/56 on `droid_guard`.
- **SO-101 is absent from this page.** Runway's [own repository](praxis-1-oss-github.md) ships an SO-101 checkpoint with a joint-space head; the LeRobot adapter has no equivalent, which matches Seeed.

> [!warning] Contradiction
> This page gives `praxis-1-droid` **54/56 (96%)** on `droid_guard` in four setups, then cites Runway's base-fine-tune comparison as *"62.5% … against **91%** for `praxis-1-droid`"* on the same suite. The 91% is presumably Runway's own number under a different sampler or seed set. The page does not explain the gap.

- Active parameters: "about 3B" here, 2.8B in the [technical report](runway-praxis-1-technical-report.md). Total: 27B / 27.2B here, about 26.9B backbone plus a 314M expert there. Consistent.

## Entities mentioned

[LeRobot](../entities/lerobot.md) · [Praxis-1](../entities/praxis-1.md) · [Runway](../entities/runway.md) · [DROID](../entities/droid.md) · [YAM](../entities/yam.md) · [Qwen](../entities/qwen.md) · [Jetson Thor](../entities/jetson-thor.md) · [Franka](../entities/franka-panda.md)

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Mixture of experts](../concepts/learning/mixture-of-experts.md) · [Flow matching](../concepts/learning/flow-matching.md)

## Open questions

- What does a call cost in seconds on any of these GPUs? The page is silent, and the [README](praxis-1-oss-github.md) has no Thor figure either.
- Does it fit a Jetson Thor at all? 62 GB peak at bfloat16 is under Thor's memory, and Runway ships NVFP4 weights, but nobody has reported a run.
- The float32 round-trip result says closed-loop scores on this simulator are sensitive at the 1e-7 level. How much of any 2-of-56 difference between checkpoints is real?
- This is `main`, not a release. The file last changed 2026-11-16.
