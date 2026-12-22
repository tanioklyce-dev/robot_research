---
title: NVIDIA Cosmos
type: entity
subtype: product
created: 2026-05-06
updated: 2026-12-22
sources: 68
tags: [cosmos, world-model, omnimodal, mixture-of-transformers, world-action-model, video-generation, nvidia, foundation-model, edge]
---

NVIDIA's world foundation model and simulation platform for modeling physical environments at scale. Underpins downstream world-model simulators including [Genie Envisioner](genie-envisioner.md) (AGIBOT) and [DreamDojo](../sources/dreamdojo-paper.md) (NVIDIA GEAR). As of **Cosmos 3 (June 2026)** the platform consolidated from a set of separate models into a single **omnimodal world model** (a [world-action model](../concepts/world-models/world-action-model.md)).

## Cosmos 3 (June 2026) — the omni-model

The major release that subsumes the earlier separate Cosmos-Predict / Cosmos-Reason / Cosmos-Transfer / Cosmos-Policy models into **one** [Mixture-of-Transformers](../sources/cosmos-3-technical-report.md) network jointly modeling **language, image, video, audio, and action** for both understanding and generation ([Cosmos 3 technical report](../sources/cosmos-3-technical-report.md), led by [Ming-Yu Liu](ming-yu-liu.md)).

- **Dual-tower MoT**: an autoregressive **reasoner** tower (next-token prediction, initialized from Qwen3-VL) + a diffusion **generator** tower (flow-matching), sharing joint attention. The same model operates as a VLM, T2I/T2V/I2V generator, audio-visual generator, forward-/inverse-dynamics model, or video-action **policy** — no architectural changes between modes.
- **Variants**: **Cosmos3-Edge (4B)**, **Cosmos3-Nano (16B)**, **Cosmos3-Super (64B)** — Nano/Super released under **OpenMDW-1.1** with code, checkpoints, SDG datasets, and the Cosmos-HUE benchmark. Cosmos3-Edge, previously deferred, was **delivered 2026-07-20** ([HF blog](../sources/nvidia-cosmos3-edge-hf-blog.md)) to the [Jetson Thor](jetson-thor.md) lineup as an on-robot embodied foundation model that "can post-train for a specific embodiment in ~a day" ([Thor T3000/T2000 blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md), 2026-07-15).
- **Cosmos 3 Edge, as shipped** ([HF blog](../sources/nvidia-cosmos3-edge-hf-blog.md), 2026-07-20): 4B; **15 Hz real-time control on [Jetson Thor](jetson-thor.md), 32 actions/inference @ 640×360** — the wiki's first 2026-class *edge* rate for a model of this kind (see the [control-rate ladder](../syntheses/platforms/control-rate-ladder.md)). Ships with **Cosmos3-Edge-Policy-DROID** (4B, [DROID](droid.md)-finetuned) plus two **step-distilled 64B Super** models (**50→4 denoising steps, ~25× faster**): I2V **#1 on Artificial Analysis** (2026-07-23), T2I **#2 among open-weight**. Architecture confirmed as **dual-tower** (autoregressive understanding + diffusion generation, shared multimodal attention) with a **unified action representation** across vehicle ego-pose / camera motion / end-effector pose / gripper state, and **bidirectional action flow** (predict effects of actions, or infer actions from visual change). Also **#1 among 4B models on VANTAGE-Bench**. Distillation *recipes* released, not just distilled weights. **Edge license unstated** in the blog (Nano/Super are OpenMDW-1.1).
- **Cosmos 3 Edge, post-trained and scored** ([post-training tutorial](../sources/nvidia-cosmos3-edge-post-training-blog.md), 2026-08-19): **Cosmos3-Edge-Policy-DROID reaches 22.9% on [RoboLab](nvidia-robolab.md)-120** (Nano 36.8%) — the first published Edge policy number. The post also **corrects the rate**: Thor T5000 generates one **32-action chunk in ~1.53 s** (2.13 s of motion at 15 Hz playback), i.e. the model replans at **~0.65 Hz**, and the launch's "15 Hz" is the action playback rate, not inference. Post-training is *"not a single-GPU fine-tune"*: **64 × 4 GB200 for ~68 h (~17.4K GB200-hours)** on Cosmos3-DROID (76k trajectories, ~350 h). Edge's reasoner is stated as **2B [Nemotron](nemotron.md)-based** (the report says Qwen3-VL-initialised for the family — unresolved). Supported embodiments named: dual-arm Franka, UR, WidowX 250, **LeRobot [SO101](so-arm101.md)**.
- **Cosmos 3 Edge on the SO-101, the first independent score** ([community repo](../sources/so101-cosmos-edge-thor-hil.md), 2026-09): a single developer ran a LoRA fine-tune (rank 64, 128 simulated episodes, about $28 of [Brev](nvidia-brev.md) time plus about 32 h on one RTX PRO 6000). The best checkpoint reaches **5/98 (5.1%) in simulation on its own training distribution**. A Cosmos3-Nano SO-101 policy by the same author scores 3.1%. Served on Thor, it runs at **~1.5 s per chunk**, matching NVIDIA's figure but only after tuning. This is a small recipe, not a ceiling. It is still the only SO-101 number for a model whose card lists the SO-101 as supported.
- **Headline results**: **#1 open-weight Text-to-Image and Image-to-Video** (Artificial Analysis, 2026-05-28); **#1 policy model on [RoboArena](roboarena.md)** real-world leaderboard (2026-05-30) — the *pairwise-preference* leaderboard, so this is an **ordering** claim, not a success rate; how many comparisons back it is unpublished; Cosmos3-Nano-Policy-DROID beats π0.5 on [RoboLab-120](nvidia-robolab.md) (39.7% vs 28.1% under specific instructions) — **rollouts-per-task unpublished; at one rollout per task the 11.6 pp gap would not be statistically separable (p=0.058)**, see the [success-rate audit](../syntheses/platforms/vla-success-rate-audit.md). SOTA reasoning in robotics/smart-infra/driving among open + most closed baselines (trails Gemini 3.1 Pro on general + robotics).
- **Central method claim**: **unified action mid-training** across camera / autonomous-vehicle / robot / egocentric embodiments yields a reusable action prior that accelerates adaptation (LIBERO-10 new-embodiment: 24.6% vs 0.0% at 500 post-train iters for mid- vs pre-trained init).
- **Coming to [LeRobot](lerobot.md) "soon"** ([NVIDIA + HF partnership blog, 2026-07-06](../sources/nvidia-hf-lerobot-open-robotics-blog.md)) — pitched for data generation/augmentation, scenario simulation, and policy development "when real-world data is limited or too expensive"; no date, variant, or integration surface announced.

## Cosmos 3 Transfer in practice — the first hands-on recipe

The [Cosmos 3 technical report](../sources/cosmos-3-technical-report.md) says Cosmos 3 *subsumes* the old separate Cosmos-Transfer model. The [Seeed × NVIDIA DLI course](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) shows what that looks like at the command line, and it is the wiki's first source with concrete operating parameters:

- **Transfer is a mode, not a model**: `"model_mode": "video2video"` in the inference spec, taking a source video + control signals + a structured JSON prompt.
- **Control signals**: **Edge** (Canny, auto-computable), **Segmentation** (requires SAM2), **Blur** (auto-computable), **Depth** (requires DepthAnything). Working recipe for robot footage: **edge 0.9 / seg 0.1**, `guidance 3.0`, `control_guidance 1.5`. Only the *ratio* of control weights matters; they should sum to ~1.0. High edge weight is what keeps the robot's geometry from warping — and therefore what makes the original action labels still valid for the restyled video (see [generative data augmentation](../concepts/learning/generative-data-augmentation.md)).
- **VRAM footprint, first published per-variant figures**: **Cosmos3-Nano ≈ 24 GB** (single RTX 4090 / A5000 / **[Jetson AGX Thor](jetson-thor.md)**); **Cosmos3-Super ≈ 80 GB × 4** (4× A100/H100). Nano being single-4090-runnable is the number that decides whether a small lab can use this at all.
- **Recommended frame range is [24, 200]**; longer clips fall back to **chunked autoregressive generation** (`num_video_frames_per_chunk` 57, or 33 under memory pressure, 1 conditional overlap frame), with degraded inter-chunk consistency.
- **Running Nano on Jetson requires a patch.** On L4T R39 + CUDA 13.2 + PyTorch 2.10, `torch.addmm` raises `CUBLAS_STATUS_NOT_INITIALIZED` from `cublasLtMatmulAlgoGetHeuristic`; the workaround monkey-patches `F.linear`/`nn.Linear.forward` into separate `matmul + add`. `--no-use-torch-compile` and `--no-use-cuda-graphs` are **required**, not optional, on ARM.

> [!note] The recipe is documented; the benefit is not
> That course's own augmented output is self-assessed as *"not the best"* (480p, prompt-quality issues), and it never runs the policy-transfer test that would show whether the augmentation improves real success rate. Treat these parameters as a starting point, not a validated configuration.

## On the Jetson AI Lab catalogue (vendor, snapshot 2026-12-22)

NVIDIA's [models catalogue](../sources/jetson-ai-lab-models-catalogue.md) lists five Cosmos models. Their family table gives memory as follows:

| Model | Parameters (page) | Memory stated | Weights / engine | Boards ticked |
|---|---|---|---|---|
| Cosmos3 Edge | 4B (2.4B reasoner + generator) | 32 GB | BF16; vLLM (text) on Thor and AGX Orin; vLLM-Omni (`vllm/vllm-omni:cosmos3`) on Thor for video and action | T5000, T4000, AGX Orin 64 |
| Cosmos3 Nano | 16B | 16 GB | NVFP4 from NGC; vLLM, Thor only | T5000, T4000 |
| Cosmos Reason 2 2B | 2B | 8 GB | FP8 from NGC (vLLM); Q8_0 GGUF (llama.cpp, recommended for Orin Nano) | all five |
| Cosmos Reason 2 8B | 8B | 18 GB | FP8 from NGC (vLLM); Q4_K_M GGUF (llama.cpp, "recommended for Orin Nano") | all five |
| Cosmos Reason 1 7B | 7B | 16 GB | FP16; vLLM | all five |

- Vendor output tok/s (vLLM, 2K in / 128 out, one request): **Cosmos3 Edge 57.6 on AGX Thor and 38.9 on AGX Orin; Cosmos3 Nano 15.1 and 9.6.** These measure the text reasoner, not action chunks.
- The Edge page licenses it **OpenMDW 1.1**, which settles the "Edge license unstated" note above, on the vendor's word. It also says Edge is *"validated down to the 8GB Orin Nano with Hugging Face Transformers (BF16)"*, although the catalogue does not tick the Orin Nano for it.

> [!warning] Memory figures disagree
> The DLI course above gives **Cosmos3-Nano ≈ 24 GB**. The catalogue gives **16 GB**, for the NVFP4 checkpoint on Thor. Neither states precision against context or mode, so these may be different configurations rather than an error. The catalogue's **4B** for Edge also differs from the **4.6B** in the LeRobot v0.7.0 release.

## Capabilities (pre-Cosmos-3 line)
- Generates physically-plausible video rollouts of dynamic scenes.
- Variants released as "Cosmos-Predict" series — e.g. Cosmos-Predict2-2B-Video2World powers [GE-Sim2](genie-envisioner.md); **Cosmos-Predict2.5** is the backbone of [DreamDojo](dreamdojo.md) ([paper](../sources/dreamdojo-paper.md); NVIDIA GEAR, ICML 2026 Spotlight) — a latent video diffusion model with DiT blocks + WAN2.2 tokenizer + flow-matching training, the architectural substrate for generative-video world models.
- Used for autonomous-driving simulation, robot training, games, and metaverse applications requiring high-throughput simulation.

**2025 efficiency notes** ([R²D² Cosmos digest](../sources/nvidia-r2d2-cosmos-wfm-workflows-blog.md)). Neighborhood Attention made Cosmos-Predict2 video inference 2–2.5× faster on H100 and B200. A distilled edge-conditioned Cosmos Transfer generates in one step where the original took 70, at close to the same quality by NVIDIA's account. Cosmos Reason was used as a critic to filter generated data.

## Cosmos as the GR00T VLM backbone
The [GR00T](nvidia-groot.md) VLA line migrated onto Cosmos across two releases — a concrete instance of the Cosmos *reasoning* tower feeding the GR00T *policy* line:
- **[GR00T N1.6](../sources/groot-n1_6.md)** (Dec 2025) — internal **Cosmos-2B VLM variant** trained on general VL + embodied-reasoning (next-action prediction); replaced the Eagle backbone used through N1.5.
- **[GR00T N1.7 EA](../sources/isaac-gr00t-github.md)** — **Cosmos-Reason2-2B (Qwen3-VL architecture)**, confirmed via the Isaac-GR00T repo. Note Cosmos 3's reasoner tower is itself initialized from Qwen3-VL — the two lines share architectural ancestry.

**GR00T 2 (2026-11-09) uses Cosmos differently.** It starts from the Cosmos-Predict2.5-2B video model as the whole policy backbone, with Cosmos-Reason1 only as the text encoder ([whitepaper](../sources/gr00t-2-whitepaper.md)).

## GTC Berlin additions (2026-10-21)
An open DGX Station reference workflow to *"post-train NVIDIA Cosmos world models for synthetic data generation using ChatGPT Astra"*. The release never defines "ChatGPT Astra", and a web search found no other reference. There is also the **Human 1M Dataset** (human activity, synchronised three-view video, 3D hand tracking), whose **full version is restricted to Cosmos Coalition partners**. Sereact uses Cosmos Transfer with GR00T for its Cortex platform ([release](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)).

## Why it matters
Cosmos is the underlying generative video model that's enabling the rise of [World-model simulators](../concepts/world-models/world-model-simulators.md) in agentic robotics — where the simulator is a learned model rather than a physics engine. Sits in **paradigmatic contrast** to the [JEPA](../concepts/world-models/jepa.md) / latent-prediction world-model line ([V-JEPA 2](v-jepa-2.md), [LeWorldModel](leworldmodel.md)) — Cosmos generates pixels; JEPA predicts representations. Cosmos 3 sharpens this: it is the strongest **generative-video-side** demonstration that one pixel-predicting model can also be a competitive real-robot **policy** (see [generative-video vs JEPA](../syntheses/world-models/generative-video-vs-jepa-world-models.md)), without crossing over to latent-space planning.

## Related
- [Cosmos 3 project page](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) — the Cosmos Lab landing page (reviewed 2026-07-16, **re-reviewed 2026-07-21**; content already captured by the ingested [technical report](../sources/cosmos-3-technical-report.md) — no separate source page, to avoid duplication). Canonical citation is **arXiv:2606.02800**; **v4 (2026-06-24) was diffed against the ingested 2026-06-01 lab PDF on 2026-07-21 — no substantive change**, see the version-check callout on the source page. Frames Cosmos 3 as connecting "understanding, generation, simulation, and action through a shared omnimodal world model"; #1 open model on Physical-AI reasoning + generation.
- [RoboLab](nvidia-robolab.md) — the NVIDIA SRL sim benchmark Cosmos 3 policies are scored on (RoboLab-120).
- [Genie Envisioner](genie-envisioner.md) — built on Cosmos-Predict2.
- [NVIDIA](nvidia.md) — vendor.
- [NVIDIA Isaac Sim](nvidia-isaac-sim.md) / [NVIDIA Isaac Lab](nvidia-isaac-lab.md) — adjacent stack components for synthetic data.

## Mentioned in
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — five Cosmos models with memory, weights, boards and vendor tok/s; Edge licensed OpenMDW 1.1.
- [Cosmos3-Edge SO-101 on Thor (HIL repo)](../sources/so101-cosmos-edge-thor-hil.md) — first independent Cosmos 3 Edge fine-tune: 5.1% in simulation on SO-101, ~1.5 s per chunk on Thor after tuning.

- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md) — Cosmos 3 Nano (16.5B) and Edge (4.6B) as LeRobot policies; 97.90% / 97.95% on LIBERO per the blog.
- [Isaac Lab-Arena GitHub](../sources/isaaclab-arena-github.md) — Cosmos policies are a v0.3 Arena integration, with shipped experiment configs pairing π0 and Cosmos on 2/18/20 RoboLab tasks and 2/17 kitchen tasks; the January blog also names Cosmos for future *"world-model-driven neural simulation and scenario generation"* inside Arena.
> [!note] Curated list — **63** source pages link here; the ones below are those that shaped this page.

- [Cosmos 3 (Seeed paper deep-dive)](../sources/seeed-paper-reading-cosmos-3.md) — the RoboLab table by instruction specificity (Nano mid-trained: 20.6 / 36.8 / 39.7% vague / default / specific) and three LeRobot LIBERO figures that must stay separate (four-suite 97.90 / 97.95%, LIBERO-10-only Nano 97.6%, report 97.4%).
- [Cosmos 3 Technical Report](../sources/cosmos-3-technical-report.md)
- [GR00T N1.6 research page](../sources/groot-n1_6.md) — Cosmos-2B VLM backbone
- [Isaac-GR00T GitHub](../sources/isaac-gr00t-github.md) — Cosmos-Reason2-2B (N1.7 backbone)
- [Develop Physical AI with NVIDIA Cosmos 3 (HF blog)](../sources/nvidia-cosmos-3-hf-blog.md)
- [NVIDIA + HF LeRobot partnership blog](../sources/nvidia-hf-lerobot-open-robotics-blog.md) — Cosmos 3 coming to LeRobot "soon" (data gen/augmentation for policy training).
- [Jetson Thor T3000/T2000 blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md) — Cosmos 3 Edge (4B) delivered to the Thor edge lineup.
- [Cosmos 3 Edge (HF blog, 2026-07-20)](../sources/nvidia-cosmos3-edge-hf-blog.md) — the Edge launch: 4B, 15 Hz on Thor, Policy-DROID variant, step-distilled Super models.
- [A Sim-to-Real VLA Pipeline with Seeed reBot Arm and NVIDIA Isaac](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) — Cosmos3-Nano Transfer as a data-augmentation step: control weights, VRAM, chunking, and the Jetson cuBLASLt patch.
- [AGIBOT Genie Envisioner 2.0 Announcement](../sources/agibot-genie-envisioner-2-announcement.md)
- [Top 10 Physical AI Models 2026](../sources/top-10-physical-ai-models-2026.md)
- [Using OpenUSD for Modular and Scalable Robotic Simulation](../sources/nvidia-openusd-for-robotic-simulation.md)
- [NVIDIA Newton Contact-Rich Manipulation Blog](../sources/nvidia-newton-contact-rich-manipulation-blog.md)
- [V-JEPA 2 Paper](../sources/v-jepa-2-paper.md)
- [DreamDojo Paper](../sources/dreamdojo-paper.md)
- [Post-train Cosmos 3 Edge for on-device robot control](../sources/nvidia-cosmos3-edge-post-training-blog.md) — the Edge policy recipe, cost, corrected latency (1.53 s/chunk) and first RoboLab score (22.9%).
- [RoboJEPA paper](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — the Cosmos CV4x8x8 tokenizer as the target space of RoboJEPA's visualisation decoder (V-JEPA 2.1 features → Cosmos tokens).
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)
- [R²D²: Cosmos workflows](../sources/nvidia-r2d2-cosmos-wfm-workflows-blog.md) — Predict, Transfer and Reason in 2025; 70-to-1-step distillation.

## Cosmos-Predict 2.5 measured — and the text-vs-action natural experiment

[WorldArena](worldarena.md) evaluates Cosmos-Predict 2.5 in **both** a text-conditioned and an action-conditioned variant, which makes it the wiki's cleanest evidence that action conditioning is load-bearing rather than cosmetic:

| | Text-conditioned | Action-conditioned |
|---|---:|---:|
| EWMScore | 50.81 (13th of 14) | **55.90** (6th) |
| Trajectory accuracy | 0.0816 | **0.2945** |
| Instruction following | 0.2664 | **0.5840** |

As a **policy evaluator** it correlates only **r = 0.483** with the RoboTwin simulator's policy ranking, against [Ctrl-World](ctrl-world.md)'s 0.986 — so it is not usable as an evaluation harness. As an **RL environment** it does better, at 67.38 / 63.48 ([WorldArena 2.0](../sources/worldarena-2-paper.md)). ([WorldArena paper](../sources/worldarena-paper.md))

## Mentioned in (additional)

- [WorldArena paper](../sources/worldarena-paper.md) · [WorldArena 2.0 paper](../sources/worldarena-2-paper.md)
- [AW-0 paper](../sources/agentic-world-action-models-aw0-paper.md) — Cosmos-Predict2.5-2B as the video-expert init (VAE swapped for Wan2.2); Cosmos-Reason1 text embeddings.

## The Cosmos-1 tokenizer as a control representation: lowest measured

Separate from Cosmos-Predict's showing in [WorldArena](worldarena.md), the **Cosmos-1 image tokenizer** was probed as a frozen representation for action recovery and lands near the bottom of eight encoder families: **−0.36 frozen, −0.29 after inverse-dynamics tuning**, and it becomes *more* negative as visual perturbation strengthens — "still prioritizing appearance even after action supervision." It attains among the highest pixel-reconstruction PSNR in the study while posting among the lowest action R² ([action-relevant latents](../sources/action-relevant-latents-paper.md)).

That pairing — top of the pixel-fidelity axis, bottom of the action axis — is the cleanest single illustration in the wiki that **reconstruction quality and control utility are orthogonal**.

## Mentioned in (additional)

- [What Makes Video World Model Latents Action-Relevant](../sources/action-relevant-latents-paper.md)

## Cosmos as a latent space (not a world model)

A third measurement of the Cosmos encoder, this time as the latent space of someone else's diffusion world model on Bridge V2. It behaves like the other reconstruction-aligned encoders: **strong pixel-level scores, weak everything else** — 0.244 consensus VLA success (vs V-JEPA 2.1's 0.362), the **worst CEM action-recovery error in the study at k=4 (0.661)**, and IDM Pearson r of 0.626/0.673 against V-JEPA's 0.829/0.865 ([Reconstruction or Semantics?](../sources/latent-space-robotic-world-models-paper.md)).

At larger DiT scale, Cosmos closes much of the *policy-success* gap — better rendering helps a pixel-consuming VLA — but still lags on CEM error, IDM r, and classifier accuracy. The consistent story across three independent studies: **the Cosmos encoder reconstructs well and does not organize its latent space around what actions control.**

## Mentioned in (additional)

- [Reconstruction or Semantics?](../sources/latent-space-robotic-world-models-paper.md)
- [PAN technical report](../sources/pan-world-model-paper.md) — Cosmos 1 and Cosmos 2 (14 B) are baselines; PAN reports beating them on its own action-fidelity and long-horizon metrics (numbers only in a figure).
- [Praxis-1 technical report](../sources/runway-praxis-1-technical-report.md) — Cosmos 3 Nano at 36.8% on RoboLab-120, third among WAMs behind Praxis-1 (46.2%) and FLUX 3 Action; Praxis-1 tested and rejected the MoT layout Cosmos 3 uses.
- [Praxis-1 launch](../sources/runway-praxis-1-launch.md) — Runway names itself a founding member of the Cosmos Coalition.
