---
title: NVIDIA GR00T
type: entity
subtype: product
created: 2026-05-06
updated: 2026-12-22
sources: 75
tags: [groot, vla, nvidia, foundation-model, humanoid]
---

NVIDIA's open, commercially-licensed [VLA](../concepts/learning/vla-models.md) foundation model line for humanoid robots. The flagship policy that ships with NVIDIA's Physical AI stack ([NVIDIA Isaac Lab](nvidia-isaac-lab.md), [NVIDIA Isaac Sim](nvidia-isaac-sim.md)). **Both site champions of the [October 2025 Seeed × NVIDIA × HF Embodied AI Hackathon](../sources/seeed-embodied-ai-hackathon-2025-recap.md) ran GR00T N1.5** (fine-tuned via NVIDIA Brev) on non-humanoid dual-arm platforms (XLeRobot, SO-ARM101) — the strongest external signal yet that GR00T fine-tunes work at weekend-hackathon data scales (150–300 episodes) outside the humanoid form factor it was designed for.

## Version history

A clear ~quarterly cadence, with a **backbone progression Eagle → Cosmos-2B → Cosmos-Reason2-2B** and a steady move toward reasoning-integrated, cross-embodiment, whole-body control. All N1.x releases keep the **3B / dual-system (VLM + flow-matching DiT)** shape. GR00T 2 does not.

| Version | Date | VLM backbone | Key change | Checkpoint |
|---|---|---|---|---|
| **N1** | 2025-03 | [Eagle](eagle-vlm.md)-2 (SmolLM2 + SigLIP-2) | dual-system VLA + data pyramid; VLM **unfrozen** | `nvidia/GR00T-N1-2B` |
| **N1.5** | 2025-06-11 | [Eagle](eagle-vlm.md) 2.5 | VLM **frozen** + [FLARE](../concepts/world-models/flare.md) loss; huge language-following gains | `nvidia/GR00T-N1.5-3B` |
| **N1.6** | 2025-12-15 | Cosmos-2B variant | reasoning-integrated backbone; DiT 16→32 layers; state-relative actions | `nvidia/GR00T-N1.6-3B` |
| **N1.7** | **GA 2026-04-18** (repo README); LeRobot 2026-07-07 | Cosmos-Reason2-2B (Qwen3-VL) | 20K-hr EgoScale human video; relative-EEF action space; **state/action dims 29→132, action horizon 16→40**; native [LeRobot](lerobot.md) integration; **N1.5 dropped** | `nvidia/GR00T-N1.7-3B` |
| **2** | **2026-11-09** (code "available in December") | none; Cosmos-Predict2.5-2B video transformer, Cosmos-Reason1 text encoder | **[World-action model](../concepts/world-models/world-action-model.md)**: joint future video and actions in one 2B transformer; 402,730 h of human video | not posted at ingest |

- **N1** — **GR00T N1: An Open Foundation Model for Generalist Humanoid Robots** ([arXiv 2503.14734](https://arxiv.org/abs/2503.14734)); full paper ingested — see [GR00T N1 Paper](../sources/groot-n1-paper.md). ~50 contributors; research leads [Jim Fan](jim-fan.md) + [Yuke Zhu](yuke-zhu.md).
- **N1.5** ([research page](../sources/groot-n1_5.md)) — **frozen** [Eagle 2.5](eagle-vlm.md) VLM + simplified adapter + **[FLARE](../concepts/world-models/flare.md)** (Future LAtent REpresentation Alignment) loss (coef 0.2) + [DreamGen](dreamgen.md) neural trajectories. **Real GR-1 language-following 46.6% → 93.3%, success 43.3% → 83.0%**; RoboCasa 30-demo 17.4 → 47.5; [Unitree G1](unitree-g1.md) seen-objects 44.0% → **98.8%** (first strong non-GR-1 humanoid result). Won both sites of the October 2025 Seeed × NVIDIA × HF Embodied AI Hackathon (fine-tuned via [NVIDIA Brev](nvidia-brev.md); deployed on [Jetson Thor](jetson-thor.md)).
- **N1.6** ([research page](../sources/groot-n1_6.md)) — **internal Cosmos-2B VLM variant** trained on embodied-reasoning + general VL; DiT doubled to 32 layers; adapter removed, top-4 VLM layers unfrozen; **state-relative action chunks**; adds bimanual YAM / AGIBot Genie1 / Galaxea R1 Pro (BEHAVIOR) / Unitree G1 whole-body loco-manip data. "Outperforms N1.5" (no published numbers). Also the version newly available in [Isaac Lab](nvidia-isaac-lab.md) alongside Newton 1.0 GA at GTC 2026 ([Newton blog](../sources/nvidia-newton-contact-rich-manipulation-blog.md)).

> [!note] The N1.5/N1.6 whole-body controller has a name: **"Decoupled WBC"**. The [GR00T-WholeBodyControl repo](../sources/gr00t-wholebodycontrol-github.md) ships a `decoupled_wbc/` directory described as *"controllers used in GR00T N1.5 and N1.6"* — distinct from the [GEAR-SONIC](gear-sonic.md) controller used with N1.7's `UNITREE_G1_SONIC` tag. No standalone Decoupled-WBC paper is cited.
- **N1.7** (GA per [repo README](../sources/isaac-gr00t-github.md): 2026-04-18) — 3B, **Cosmos-Reason2-2B (Qwen3-VL) backbone, flexible resolution** (confirmed via [Isaac-GR00T repo](../sources/isaac-gr00t-github.md)); **state/action dimensions expanded 29 → 132 and action horizon 16 → 40** (README-only claim, no ablations published); **[EgoScale](../sources/egoscale-paper.md) pretraining on 20,854 h of egocentric human video**; shared relative-EEF action space across robot + human embodiments; whole-body [Unitree G1](unitree-g1.md) via the `UNITREE_G1_SONIC` tag + the **[GEAR-SONIC](gear-sonic.md)** controller ([paper](../sources/sonic-paper.md)) — a GR00T N1.5 VLA predicts SONIC universal-motion tokens for autonomous whole-body loco-manipulation (5-task avg 75%). EgoScale (Zheng et al., NVIDIA GEAR, Feb 2026) publishes the log-linear scaling law `L = 0.024 − 0.003·ln(D)` (R² = 0.9983) — see [Scaling laws — VLAs and human data](../concepts/learning/scaling-laws-vla.md).

> [!note] Version overlap resolved — and EA→GA timeline caveat
> The earlier "N1.6 vs N1.7 EA in parallel" ambiguity was a normal GA-plus-EA pattern: N1.6 (Dec 2025, Cosmos-2B) was the last stable release while N1.7 was in early access. The [repo README (re-ingested 2026-07-07)](../sources/isaac-gr00t-github.md) now dates **N1.7 GA to 2026-04-18** — which predates the wiki's 07-04 ingest that still recorded "EA"; the GA labeling may have been added retroactively (see the contradiction callout on the source page). N1.5/N1.6 remain on release branches; N1.5 is unsupported.

### N1.7 GA in LeRobot (2026-07-07)

The [NVIDIA HF blog](../sources/nvidia-isaac-teleop-gr00t17-lerobot-blog.md) graduates N1.7 to general availability **inside [LeRobot](lerobot.md)** (`--policy.type=groot`, base `nvidia/GR00T-N1.7-3B`), branding it "the latest open, commercially viable VLA foundation model" and stating **N1.5 is no longer supported**. LeRobot and the [Isaac-GR00T](../sources/isaac-gr00t-github.md) open-source path use **identical weights**; post-training requires **LeRobot Dataset v3.0** (a step past the "flavor of LeRobot v2" the repo consumed). **First published N1.7 benchmark numbers** — [LIBERO](libero.md) avg **96.5% vs 87%** for GR00T 1.5 (Spatial 95 vs 82, Object 100 vs 99, Goal 98 vs n/a, Long 93 vs 82; NVIDIA-reported self-comparison), with per-suite fine-tuned checkpoints released (`nvidia/gr00t17-lerobot-libero_*-640`). The reference fine-tune recipe targets the **$100-class [SO-101](so-arm101.md)** (relative actions excluding gripper, chunk 16, bf16, 20k steps, batch 64), with demonstrations collected via the new [Isaac Teleop](nvidia-isaac-teleop.md) framework (leader arm or XR headset) — the first-party version of the GR00T-on-affordable-LeRobot-hardware pattern the [Seeed hackathon champions](../sources/seeed-embodied-ai-hackathon-2025-recap.md) improvised with N1.5.

### GR00T as a shipped factory configuration (2026-10-21)
[Agile ONE SN](agile-one-sn.md) is the first third-party humanoid sold **preconfigured** with GR00T 1.7, GR00T whole-body control and the end-to-end reference workflow ([Agile](../sources/agile-robots-agile-one-sn-launch.md)). NVIDIA also released an open **DGX Station workflow to refine GR00T 1.7 with reinforcement learning** (repo `nvidia-isaac/isaac-rlpt`). Bear Robotics (via **Kino-2**), Sereact and Bellboy are named as post-training or deploying GR00T ([GTC Berlin release](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)).

## GR00T 2 (2026-11-09): from VLA to world-action model

GR00T 2 replaces the VLM-plus-action-head design with a single transformer that denoises future video and actions together ([whitepaper](../sources/gr00t-2-whitepaper.md)). It pretrains on 402,730 h of [Human-1M](human-1m.md) video, 10,184 h of [UMI](umi.md) demonstrations and 23,500 h of teleoperation.

| Result | Number | Condition |
|---|---|---|
| Zero-shot on all 71 Dexter tasks | 49.8%, vs π0.5 26.3% and GR00T 1.7 18.3% | 3 trials per task |
| Dexter-50 zero-shot, 1 demo, 5 demos | 40%, 71%, 95% | **Tasks selected as learnable in 5 demos** |
| YAM long-horizon post-training | 71.7%, baselines at most 12.5% | Up to 20 trials per task |
| Real-world RL on contact-rich tasks | 88–98%, from 40–76% | 50 trials per bar |
| Agentic assembly from cluttered starts | 97–98 of 100 | Fine-tuning, DAgger and an agent with recovery skills |
| Turbo on [Unitree G1](unitree-g1.md) | 80.8% average, 124 ms on [Thor](jetson-thor.md) | 30–48 trials per task |

The architecture, the data and the recipe all changed together, so the report doesn't isolate what the WAM design contributes. Memory is delegated to an agent, because the model sees only 0.8 s of history. Every real-robot result is NVIDIA's own.

**Turbo against the full model (appendices, read 2026-11-13).** The smaller GR00T 2 Turbo leads NVIDIA's blinded zero-shot A/B board on YAM and is statistically tied with GR00T 2. It trails on Dexter zero-shot (36.6% vs 49.8%) and on dexterous post-training (34.3% vs 68.6%). The fast model is the one that fits on the robot, so this trade-off decides deployments. Its latency figures also depend on what is timed: 124 ms on Thor uses fewer denoising steps and FP8, and 720 ms was the unoptimized baseline ([whitepaper](../sources/gr00t-2-whitepaper.md#appendix-detail-ak-read-in-full-2026-11-13)).

**Availability.** NVIDIA calls the model open, and the [project page](https://research.nvidia.com/labs/gear/gr00t-2/) promises code in December. No weights or licence were found on 2026-11-09. For a build decision today, N1.7 is still the shipped model.

## Codebase — [Isaac-GR00T](../sources/isaac-gr00t-github.md)
Apache-2.0 code (weights under NVIDIA Open Model License), ~7.5k★. LeRobot-v2 data format + `modality.json`; **embodiment tags** (`LIBERO_PANDA`, `OXE_DROID_…`, `UNITREE_G1_SONIC`, `NEW_EMBODIMENT`) drive cross-embodiment fine-tuning. Inference 16 GB+ VRAM, fine-tune 40 GB+; runs on [Jetson Thor](jetson-thor.md) / [Orin](jetson-orin-nano.md) / [DGX Spark](dgx-spark.md). PyTorch 2.7 + flash-attn 2.7.4 + `uv`.

### Inference performance (edge)

First measured latency numbers, from the [official TensorRT deployment docs](../sources/isaac-gr00t-tensorrt-deployment-docs.md) (benchmarks **N1.6-3B** — no N1.7 numbers published yet) and a [community forum report](../sources/nvidia-forum-thor-realtime-vla-inference.md): **[Jetson Thor](jetson-thor.md) 92 ms / 10.9 Hz** official TensorRT (22–24 Hz with community hand-written CUDA kernels), **Jetson AGX Orin 173 ms / 5.8 Hz** TensorRT (300 ms eager), RTX 5090 31 ms / 32.1 Hz. The official recipe compiles only the DiT action head (VLM stays PyTorch eager); BF16 recommended. Orin NX 16 GB is unbenchmarked and sits at the 16 GB memory floor — use the ZMQ policy server off-board instead. Full analysis: [GR00T inference on Jetson](../syntheses/platforms/gr00t-inference-on-jetson.md).

**A full-graph TensorRT path exists.** The [Seeed DLI course](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) builds **seven engines** for GR00T 1.7 — `vit`, `llm_bf16`, `vl_self_attention`, `state_encoder`, `action_encoder`, `dit_bf16`, `action_decoder` — at bf16/batch-1 on both AGX Thor and AGX Orin under JetPack 7.2, i.e. the whole model compiled rather than the official recipe's DiT-head-only compile. It uses a **third-party fork pinned to a commit** (`jjjadand/Isaac-GR00T-Orin-JP72` @ `dcf5f6b`), not NVIDIA's repo. **No latency figure is printed in the course text** (benchmark output survives only as screenshots), so this does not yet displace the 10.9 Hz number — but it establishes the path is reproducible, and if it beats DiT-only the [Jetson inference table](../syntheses/platforms/gr00t-inference-on-jetson.md) needs a new row. Engines are strictly target-specific: never copy them between Orin and Thor.

**Backbone flexibility.** N1.7's default VLM is `nvidia/Cosmos-Reason2-2B` (Hub license acceptance required). That same pinned fork validates **`Qwen/Qwen3-VL-2B-Instruct`** as a drop-in via `GR00T_BACKBONE_PATH` — described as *"a validated alternative for this checkpoint and repository revision, not the official GR00T 1.7 default."* Since Cosmos-Reason2-2B is itself Qwen3-VL-derived, this is less a swap than a retreat to the base model.

**Action horizon is a ceiling, not a requirement.** The wiki records N1.7 expanding the action horizon 16 → 40. The reBot embodiment config sets `delta_indices=list(range(0, 16))` — **horizon 16** — and trains fine. It also splits action representations per modality: **`single_arm` RELATIVE** ("delta from current state, better generalization"), **`gripper` ABSOLUTE** ("binary open/close works better absolute"), both `NON_EEF` joint-space. That matches the reference SO-101 recipe's "relative actions excluding gripper," which makes it two independent instances of the same convention rather than a one-off.

## N1 architecture & data (from the primary paper)

- **Dual-system VLA** ([GR00T N1 Paper](../sources/groot-n1-paper.md)): Eagle-2 VLM (SmolLM2 + SigLIP-2; System 2, 10 Hz) + flow-matching Diffusion Transformer (System 1, 120 Hz), trained jointly end-to-end. GR00T-N1-2B = 2.2B params (1.34B VLM); 16-action chunk in 63.9 ms on an L40; K=4 Euler steps at inference; VLM features taken from middle layer 12.
- **Data pyramid**: 8,375.7 h total pretraining corpus — real robot 3,288.8 h + human video 2,517 h + DexMimicGen sim 1,742.6 h + **827 h of video-model-generated "neural trajectories"** (~10× multiplier over the 88 h of in-house GR-1 teleop). ~50k H100 GPU-hours to pretrain.
- **Headline results**: real [Fourier GR-1](fourier-gr-1.md) tabletop 76.8% vs Diffusion Policy 46.4%; 10%-data GR00T within 3.8 points of full-data DP; sim average 45.0% vs DP 33.4% at 100 demos.
- Extends the [LeRobot](lerobot.md) dataset format (`modality.json`, rotation-representation semantics) — the concrete lineage behind GR00T's presence in LeRobot-ecosystem tooling like [Rosetta](rosetta.md).

## GR00T 1.7 compiled for an 8 GB Jetson (2026-11)

[ExecuTorch](executorch.md)-TensorRT runs a fine-tuned GR00T N1.7 (via LeRobot) at **215 ms per 16-action chunk on a Jetson Orin Nano 8 GB**, in 5.3 GB, and **59.7 ms on Thor**; eager PyTorch runs out of memory on the Nano and takes 94.3 ms on Thor ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md); [benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)). The whole policy is compiled, split into chained programs with the denoising step looped four times. NVIDIA's own [TensorRT docs](../sources/isaac-gr00t-tensorrt-deployment-docs.md) compile only the action head, cover N1.6, and do not mention the Orin Nano. The two sets of numbers are not directly comparable, and neither reports task success.

NVIDIA's later [Jetson AI Lab recipe](../sources/jetson-ai-lab-groot-n17-on-thor.md) compiles all of N1.7 with TensorRT in mixed NVFP4/FP8 and reports **39.9 ms (25.1 Hz) on Thor**, from about 126 ms eager, with one camera on a LIBERO checkpoint. It says task success is on par with PyTorch but gives no rates, and the bundled policy server cannot yet serve the compiled engines.

## LG CLOiD: a factory proof of concept on GR00T 1.7 (2026)

NVIDIA wrote that LG "deployed its humanoid CLOiD, built on the NVIDIA Isaac GR00T open model, for handling and assembling parts at its Tennessee washing-machine factory" ([NVIDIA blog](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). LG's own account is narrower: its VLA is "built on NVIDIA Isaac GR00T 1.7", works alongside LG's perception, motion planning and navigation, and was tested in an "initial proof of concept" with the wheel-based CLOiD on the Tennessee line; that VLA software received a UL 3115 AI-safety certificate ([LG](../sources/lg-ul-3115-certification-vla.md), [UL](../sources/ul-solutions-ul-3115-lg-robot-ai.md)). In June NVIDIA had LG only "exploring" GR00T ([NVIDIA](../sources/nvidia-lg-group-ai-factory-blog.md)); LG's bipedal CLOiD, to be shown 2027-01-05, is also "built using" GR00T ([LG Corp.](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)). No task rates, robot count or duration are published. This is the first GR00T-based policy in the wiki with any third-party certificate, and the certificate covers the software and LG's process, not a robot. See [LG CLOiD](lg-cloid.md).

## Related
- [NVIDIA GEAR](nvidia-gear.md) — research lab; co-leads ([Jim Fan](jim-fan.md) + [Yuke Zhu](yuke-zhu.md)) own the GR00T program.
- [Eagle VLM](eagle-vlm.md) — VLM backbone through N1.5 (Eagle-2 → Eagle 2.5).
- [DreamGen](dreamgen.md) — source of the neural-trajectory synthetic data; [FLARE](../concepts/world-models/flare.md) — N1.5's auxiliary loss; [GEAR-SONIC](gear-sonic.md) — the whole-body controller under the `UNITREE_G1_SONIC` tag.
- [NVIDIA Cosmos](nvidia-cosmos.md) — backbone from N1.6 (Cosmos-2B → Cosmos-Reason2-2B).
- [NVIDIA Isaac Lab](nvidia-isaac-lab.md) — bundled training/eval framework.
- [VLA models](../concepts/learning/vla-models.md) — concept page.
- [AGIBOT Genie Sim 3.0](agibot-genie-sim.md) — third-party benchmark that tests GR00T.

## Mentioned in
- [Isaac GR00T 1.7 on Jetson Thor (Jetson AI Lab)](../sources/jetson-ai-lab-groot-n17-on-thor.md) — mixed-NVFP4 TensorRT recipe, 25.1 Hz on Thor.
- [GR00T N1 (Seeed deep-dive)](../sources/seeed-paper-reading-gr00t-n1.md) — N1 walkthrough; its LeRobot commands are for N1.7.

> [!note] Curated list — **69** source pages link here; the ones below are those that shaped this page.

- [GR00T 2 (Seeed paper deep-dive)](../sources/seeed-paper-reading-gr00t-2.md) — a secondary walkthrough. It calls Turbo a *smaller* transformer; the whitepaper says Turbo keeps the 2B transformer and changes the video VAE.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — GR00T 1.7 (3B, fine-tuned) compiled end to end: 215 ms per chunk on an Orin Nano 8 GB, 59.7 ms on Thor.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — GR00T N1.7 through LeRobot: 16-action chunks, four denoising steps, tasks capped at 32 tokens by default.
- [GR00T N1 Paper](../sources/groot-n1-paper.md) — **primary source (N1)**
- [GR00T N1.5 research page](../sources/groot-n1_5.md) — frozen VLM + FLARE
- [GR00T N1.6 research page](../sources/groot-n1_6.md) — Cosmos-2B backbone + state-relative actions
- [GR00T 2 whitepaper](../sources/gr00t-2-whitepaper.md) — **primary source (GR00T 2)**; the move to a world-action model
- [Isaac-GR00T GitHub](../sources/isaac-gr00t-github.md) — the official codebase (N1.7 EA default)
- [A Sim-to-Real VLA Pipeline with Seeed reBot Arm and NVIDIA Isaac](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) — seven-engine full-graph TensorRT on Thor/Orin; Qwen3-VL-2B alternative backbone; a worked `NEW_EMBODIMENT` config
- [NVIDIA Isaac Teleop and GR00T 1.7 in LeRobot (HF blog)](../sources/nvidia-isaac-teleop-gr00t17-lerobot-blog.md) — N1.7 GA in LeRobot; LIBERO numbers; N1.5 deprecation
- [NVIDIA + HF LeRobot partnership blog](../sources/nvidia-hf-lerobot-open-robotics-blog.md) — corporate umbrella; brands 1.7 "the **first** open and commercially viable robot foundation model" (HF blog says "latest")
- [NVIDIA Newton Contact-Rich Manipulation Blog](../sources/nvidia-newton-contact-rich-manipulation-blog.md)
- [Top 10 Physical AI Models 2026](../sources/top-10-physical-ai-models-2026.md)
- [AGIBOT Genie Sim 3.0 Announcement](../sources/agibot-genie-sim-3-announcement.md)
- [Seeed × NVIDIA × HF Embodied AI Hackathon 2025 Recap](../sources/seeed-embodied-ai-hackathon-2025-recap.md)
- [Isaac GR00T docs — TensorRT optimization](../sources/isaac-gr00t-tensorrt-deployment-docs.md) — official edge-inference latency (Thor 10.9 Hz, AGX Orin 5.8 Hz; N1.6)
- [NVIDIA forums — real-time VLA inference on Thor & RTX](../sources/nvidia-forum-thor-realtime-vla-inference.md) — community 22–24 Hz on Thor
- [NVIDIA GEAR Lab — Publications](../sources/nvidia-gear-publications.md)
- [EgoScale Paper](../sources/egoscale-paper.md)
- [DreamDojo Paper](../sources/dreamdojo-paper.md)
- [RoboTTT paper](../sources/robottt-paper.md) — **GR00T N1.7 as the backbone** (Eagle VLM + 16-layer DiT flow-matching head, 538M → 690M with TTT layers); frozen during RoboTTT pretraining, fully tuned in post-training. Also the source for the finding that **naive one-frame history *hurts* N1.7** (39.5% vs 57% without it) via causal confusion.
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)
- [Agile Robots launches Agile ONE SN (2026-10-21)](../sources/agile-robots-agile-one-sn-launch.md)
- [DreamZero paper](../sources/dreamzero-paper.md) — GR00T N1.6 (scratch and pretrained) as the main VLA baseline; size-matched GR00T-style VLAs at 8B/32B score 0% on diverse data.
- [RoboDojo paper](../sources/robodojo-paper.md) — GR00T N1.7 (fine-tuned 100K steps at batch 640) averages **1.31%** in RoboDojo sim (16th of 30) and **1.7%** in the real world.
