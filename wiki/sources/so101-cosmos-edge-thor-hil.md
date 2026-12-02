---
title: "Cosmos3-Edge SO-101 on a Jetson Thor — hardware-in-the-loop with Isaac Lab (kabilankb/so101-cosmos-nano-policy, cosmos-edge branch)"
type: source
url: https://github.com/kabilankb/so101-cosmos-nano-policy/tree/cosmos-edge/edge/thor-hil
fetch_url: https://raw.githubusercontent.com/kabilankb/so101-cosmos-nano-policy/cosmos-edge/edge/thor-hil/README.md
capture: bundle
local_path: raw/2026-12-01-so101-cosmos-edge-thor-hil-readme.md
sha256: 38f1b713d829dcd53d49e1a1f66d8160f169df41877c05196a2cdd6531db504e
author: "kabilankb (independent developer; single author)"
published: 2026-09-19
ingested: 2026-12-01
venue: "GitHub repository, `cosmos-edge` branch @ 104affa; companion Hugging Face model kabilanKB/cosmos_edge_policy_so101"
license: "repository: none declared; model weights: OpenMDW 1.1 (inherited from the NVIDIA base)"
format: "bundle of three documents: edge/thor-hil/README.md, edge/README.md, the Hugging Face model card"
tags: [cosmos3-edge, nvidia-cosmos, so-101, jetson-thor, hardware-in-the-loop, isaac-lab, isaac-sim, world-action-model, lora, post-training, openpi, torch-compile, cudnn, sm-110, latency, power, community-benchmark, nvidia-brev]
---

# Cosmos3-Edge SO-101 on a Jetson Thor — hardware-in-the-loop

## Summary

One developer post-trained NVIDIA's 4B [Cosmos 3 Edge](../entities/nvidia-cosmos.md) policy for the [SO-101](../entities/so-arm101.md) arm and served it natively on a [Jetson AGX Thor](../entities/jetson-thor.md). The Thor drives an [Isaac Lab](../entities/nvidia-isaac-lab.md) digital twin running on a laptop. The repository includes the setup scripts, a web UI that launches the server over SSH, a port of the `so101_bench` benchmark to Isaac Lab 3.0, and the published checkpoints.

It is the wiki's **first independent measurement of a Cosmos 3 Edge policy on Thor**, its **first SO-101 result for any Cosmos 3 policy**, and its **first measured power draw for a world-action model on Thor**.

What it shows:
- **Latency matches NVIDIA's figure, but only after tuning.** With a newer cuDNN and a patched `torch.compile`, a 32-step chunk takes **~1.5 s on real frames**, about what NVIDIA's [tutorial](nvidia-cosmos3-edge-post-training-blog.md) reports (1.53 s). Following NVIDIA's documented eager setup, the same model takes **4.3 s**.
- **The policy barely works.** Even in simulation, on its own training distribution, the best checkpoint succeeds **5 out of 98 times (5.1%)**. The Thor runs reproduce that level: 2 of 12 on layouts chosen because they had succeeded before, and 1 of 10 on random layouts.
- **Training cost a hobbyist budget.** It used LoRA on one to two RTX PRO 6000 GPUs, and the last 1,500 iterations cost **≈ $27.70** on [Brev](../entities/nvidia-brev.md). NVIDIA's validated recipe used 64 nodes of 4 GB200s each for about 68 hours. The 5% result is what the small-budget path produces here, though the comparison isn't controlled (see the warning below).

> [!warning] What the 5% does and doesn't show
> The training and test data both come from the same simulator benchmark (`so101_bench_sim_6` → `So101Bench-Bin-v0`): 128 training episodes over five objects. A 5% success rate is therefore **in-distribution simulation performance**, and no physical SO-101 has run it (README, Limitations). It is one developer's recipe: LoRA rank 64 for 4 epochs, starting from the DROID action-head row. Treat it as evidence about this recipe, not an upper bound for Cosmos 3 Edge on the SO-101. Still, it is the only SO-101 number published, and NVIDIA's own model card lists the SO-101 as a supported embodiment without giving any score.

## Key claims

**Architecture as served (thor-hil README, *The model on the Thor*)**
- Cosmos3-Edge-Policy is described as *"a joint video + action generator"*. It has a ~2B Nemotron vision-language backbone and a diffusion generation expert that shares attention with it (a mixture of transformers). The expert denoises **future video latents** (Wan2.2 VAE) **together with** the action tokens.
- Sampling is rectified flow with UniPC: **4 steps, classifier-free guidance 3.0**.
- Each embodiment gets its own weight row in the action heads. The SO-101 is **row 22, initialized from DROID's row 8** with a `transplant_domain.py` tool. Starting the row from random weights is the alternative it avoids.
- Each control cycle sends one **640×960 frame** (wrist camera stacked above the overhead camera, ~1.8 MB per request) plus 5 arm joints and the gripper. It returns **32 absolute joint targets × 6**, which is 1.07 s of motion at 30 Hz. The simulator waits for each chunk, so *"server speed changes wall time, not behaviour."*

**The serving contract.** *"Every flag fails silently if dropped"*:
- `--arm-joint-dim 5`, because DROID has 7 joints.
- `--no-flip-gripper`.
- `--action-normalization minmax` with the SO-101 stats file. Without it, *"joints are commanded to ~0."*
- `--conditioning-fps 30`.
- A `--view-description` string matching the stacked-camera layout.
- The UI warns when returned actions fall inside [-1, 1], which means the server is missing the de-normalization flags.
- A second silent failure is in the training notes (edge/README): merging LoRA with the Nano run's rank 16/alpha 32 instead of 64/128 *"produces a valid but wrongly scaled model without any error."*

**Thor latency, one 32-step chunk (thor-hil README, *Thor performance*)**

| Configuration | Time per chunk |
|---|---:|
| Eager, stock cuDNN 9.15 (`TORCHDYNAMO_DISABLE=1`, as in NVIDIA's Thor instructions) | 4.3 s |
| Eager + cuDNN 9.26 attention | 3.15 s |
| **`torch.compile` + cuDNN 9.26 (default)** | **2.1 s synthetic, ~1.5 s on real frames** |
| Reference: 1× RTX PRO 6000 workstation | 0.42 s |

- **cuDNN.** cosmos-framework only uses its cuDNN attention backend with **cuDNN ≥ 9.22**, but torch 2.10 ships 9.15. On Thor, the fallback attention is about 5× slower per call: **1.46 ms (cuDNN) vs 7.2 ms (memory-efficient) vs 85 ms (math)**. flash-attn has no aarch64 build, and NATTEN's fused kernels target sm_90/100/103, not Thor's **sm_110**. **A later `uv sync` silently downgrades cuDNN again.**
- **`torch.compile`.** Triton's bundled `ptxas` rejects `sm_110a`, which is why NVIDIA's instructions run eager. JetPack's own CUDA 13.0 `ptxas` accepts it, so `serve_thor.sh` sets `TRITON_PTXAS_PATH=/usr/local/cuda/bin/ptxas`.
- The README attributes a **"~2× faster than the documented setup"** gain to these two changes.

> [!note] Two latency details the repo doesn't explain
> - **The "2× faster" is relative to the author's own run of the documented setup** (4.3 s at 640×960), not to NVIDIA's published 1.53 s at 640×540. The tuned result (~1.5 s) *matches* NVIDIA's number at roughly 1.8× the pixels. It doesn't beat it. The repo doesn't say why its eager baseline is about 2.8× slower than NVIDIA's eager figure. The larger frame and an older cuDNN are plausible reasons, but neither is shown to be the cause.
> - **Real frames (~1.5 s) run faster than synthetic ones (2.1 s)**, and the repo doesn't say why.

**Thor power and utilization during a live run (thor-hil README)**
- While computing a chunk: GPU at **97–98%**, GPU rail (`VDD_GPU`) at **50–68 W**, **board input (VIN) at 100–139 W**, and GPU temperature up to 69 °C. CPU averages about 5% across 14 cores.
- Idle between chunks: VIN about 30 W, GPU rail 7–8 W.
- The server uses about **24 GB** of unified memory (estimated). The ~7.8 GB checkpoints mean the stock disk holds about two.
- With the Isaac Sim window open, a full cycle takes about **6 s**, so **the Thor GPU is busy about a quarter of the time**. The bottleneck in this HIL setup is the simulator.

**Benchmark results (edge/README and thor-hil README).** All runs use `So101Bench-Bin-v0` with a 32-action horizon.

| Checkpoint / setting | Result |
|---|---|
| iter 1500 / 2500 | 0/50, 0/100 |
| **iter 6500, `focus5`, 25 s, Isaac Sim 5.1 workstation** | **5/98 (5.1%)**. Green shoes 1/20, cardboard box 0/20, altoids 1/19, flower pot 2/19, cooking spoon 1/20. Unseen objects: 2/43 (partial run). |
| iter 7000 (final) | 1/100 (1.0%) |
| single-bin continuation, iter 1750 | 3/100 (3.0%), 60 s |
| Cosmos3-Nano SO-101 policy from the same author, for comparison | 17/542 (3.1%) single-object (root README) |
| **Thor HIL, iter 6500, Isaac Sim 6.0, 60 s, `wins` suite** | 2/12, on 12 layouts where some checkpoint had already succeeded |
| Thor HIL, random layouts (seed 1984) | Cooking spoon 1/5; green shoes 0/5 |

- *"Failures are nearly all time-outs with the target never lifted."*
- Success doesn't increase steadily with training. The best result is at 3.76 epochs, and the final checkpoint at 4.04 epochs scores 1%.
- Green shoes are two rigid bodies and the benchmark tracks only the first one, so lifting the other shoe logs as no lift. This is a scoring artefact the author points out.

**Training run (edge/README, model card)**
- Experiment: `action_policy_so101_edge_focus5_multi`, using cosmos-framework `5e67049` plus a 108 KB SO-101 patch.
- Data: 142 episodes, of which 128 train and 14 are held out (55,385 samples). Five single-object instructions plus a multi-object instruction capped at 45 episodes.
- LoRA rank 64 / alpha 128 on `q/k/v/o_proj_moe_gen`, with the action heads fully trained. Learning rate 1e-4, global batch 32, 7,000 iterations (4.04 epochs), final loss about 1.0.
- Iterations 0–5,500 ran on 1× RTX PRO 6000 at about 21 s per iteration, which is about 32 h by this wiki's arithmetic. Iterations 5,500–7,000 ran on 2× RTX PRO 6000 on Brev at 9.48 s per iteration, for about $27.70.

**Porting the benchmark from Isaac Sim 5.1 to 6.0 (thor-hil README)**
- **Isaac Sim 5.1 segfaults on an RTX PRO 5000 Blackwell laptop GPU with driver 595.** It crashes in the RTX renderer even with an empty scene, so the client had to move to Isaac Sim 6.0 / Isaac Lab 3.0.
- **The quaternion convention changed**: Isaac Lab 3.0 uses (x, y, z, w), while 2.3 used (w, x, y, z). The port keeps the benchmark's own math in wxyz and converts only at the Isaac Lab boundary.
- **The renderer change silently shifted the input distribution.** Isaac Sim 6's renderer used only the room scan's near-black dome light, so frames came out about **3× darker** than the training frames. After the fix, the mean pixel difference from Isaac Sim 5.1 is **4.9/255 (overhead) and 3.2/255 (wrist)**, down from 72 and 38.
- Isaac Lab 3 runs headless unless the Kit visualizer is requested with `--viz kit`. Leaving out `--headless` is not enough.
- Physics is *"not guaranteed identical"* across the two simulator versions. The HIL results come from a newer simulator than the training data.

## Entities mentioned
- [NVIDIA Cosmos](../entities/nvidia-cosmos.md) — Cosmos3-Edge-Policy-DROID is the base model; a Cosmos3-Nano SO-101 policy is the comparison.
- [Jetson Thor](../entities/jetson-thor.md) — AGX Thor, JetPack 7 (L4T R38.1), CUDA 13.0, MAXN power mode.
- [SO-ARM101](../entities/so-arm101.md)
- [NVIDIA Isaac Lab](../entities/nvidia-isaac-lab.md), [NVIDIA Isaac Sim](../entities/nvidia-isaac-sim.md) — the 5.1 → 6.0 / 2.3 → 3.0 port.
- [NVIDIA Brev](../entities/nvidia-brev.md) — the last 1,500 training iterations.
- [DROID](../entities/droid.md) — the base model's training data and the source of the action-head row.
- [LeRobot](../entities/lerobot.md) — joint units and the stats-file convention.

## Concepts touched
- [World-action models](../concepts/world-models/world-action-model.md) — the model denoises future video latents alongside actions at inference, and this source gives the cost of doing that on edge hardware.
- [Control-rate ladder](../syntheses/platforms/control-rate-ladder.md) — independent confirmation of the ~0.65 Hz replanning row.
- [Sim-to-real](../concepts/learning/sim-to-real-transfer.md) — a sim-to-sim version of the same problem: a renderer upgrade made frames 3× darker without any error.

## Open questions
- **Is the 5% due to the recipe or the model?** No controlled comparison exists. Nobody has run full fine-tuning, more data, or another policy family (ACT, SmolVLA, π0.5) on the same `so101_bench` split. Without that, this source can't separate "Cosmos 3 Edge is weak on SO-101" from "a 128-episode LoRA run is weak."
- **Why is the author's eager baseline 2.8× slower than NVIDIA's?** Possible causes are the frame size (640×960 vs 640×540), the cuDNN version, or a different Thor SKU or power mode. NVIDIA's tutorial doesn't publish its cuDNN version.
- **How much of each chunk's cost is video generation?** The model denoises future video latents with every action chunk. The source doesn't say whether that can be skipped when only actions are needed.
- **Physical SO-101:** not run yet. The README says only the client would change.
