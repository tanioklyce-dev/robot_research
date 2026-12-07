---
title: LeRobot
type: entity
subtype: software-framework
created: 2026-05-10
updated: 2026-12-06
sources: 96
tags: [lerobot, imitation-learning, hugging-face, framework, open-source, act, mobile-manipulator, smolvla, pi0, tutorial, iclr-2026, xvla, sourccey, plugin-system]
---

> [!warning] Its maintainer is being acquired by NVIDIA
> [Hugging Face](hugging-face.md) — LeRobot's maintainer — signed a definitive agreement to be acquired by **NVIDIA for $12.93 B** on 2026-09-02, expected to close **H1 2027** pending regulatory approval ([source](../sources/nvidia-hugging-face-acquisition.md)).
>
> NVIDIA commits publicly and in its 8-K that the platform stays open, that **"NVIDIA compute will not be required,"** and that **multi-cloud and multi-accelerator** support continues. **The announcement does not mention LeRobot, or robotics, at all.**
>
> Two things to watch rather than assume. **Governance**: LeRobot is an open project with an outside contributor community, now heading inside a hardware vendor that ships a competing robot foundation model ([GR00T](nvidia-groot.md)). **Neutrality**: the checkable version of the multi-accelerator promise, for this wiki, is [Hailo NPU vs Jetson on XLeRobot](../syntheses/platforms/hailo-npu-vs-jetson-xlerobot.md) — re-run it after close.


**LeRobot** — open-source **end-to-end robot learning library** maintained by [Hugging Face](hugging-face.md). Provides a vertically-integrated stack: unified Python middleware for low-level motor control, the `LeRobotDataset` format for multimodal high-frame-rate data, an optimized async inference stack (physical + logical decoupling), and reference PyTorch implementations of SOTA robot-learning algorithms across RL (HIL-SERL, TD-MPC), single-task BC (ACT, Diffusion Policy, VQ-BET), and multi-task VLAs (π0, SmolVLA). De-facto OSS stack for the affordable mobile-manipulator class (SO-ARM100/101, LeKiwi, XLeRobot, Koch v1.1) bringing "buy → assemble → teleop → train → deploy" within reach of sub-$1k hobbyist hardware.

Repository: [github.com/huggingface/lerobot](https://github.com/huggingface/lerobot). **Canonical academic reference:** [LeRobot ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md) (Cadene, Aliberts, Capuano, …, Wolf — 17 HF authors).

## Why it matters in this wiki

LeRobot is the **dominant open-source IL framework for the affordable mobile-manipulator class** — directly relevant to the wiki's assistive-robotics, accessible-robotics, and household-manipulation themes. It complements the wiki's existing IL coverage:

- **[Diffusion Policy](diffusion-policy.md)** — research code, often run on Franka/UR5e platforms costing $20k+.
- **[Stretch AI](stretch-ai.md)** — Hello Robot's stack targeted at the $20k Stretch platform.
- **LeRobot** — broader and lower-cost; supports SO-ARM101, LeKiwi, and downstream compositions like XLeRobot at ~$600–$1,000.

LeRobot also distributes **two reference VLA checkpoints** directly:

- **[`lerobot/pi0_base`](pi-zero.md)** — Physical Intelligence's [π0](pi-zero.md) (3.3 B params; PaliGemma + flow-matching action expert).
- **[`lerobot/smolvla_base`](smolvla.md)** — Hugging Face LeRobot team's [SmolVLA](smolvla.md) (450 M params; SmolVLM-2 + flow-matching action expert with interleaved CA + causal SA + async-inference stack). **SmolVLA beats π0-3.5 B by +16.6 pts on real-world SO-100 multi-task** despite ~7× fewer params.

The canonical 7-step LeRobot workflow (install → motor config → calibration → teleop → data collection → train → evaluate) is repeated across nearly every LeRobot-compatible hardware tutorial. **ACT (Action Chunking with Transformers)** is the default reference policy class, though Diffusion Policy and others are supported.

> [!note] The policy zoo has grown well past the two distributed checkpoints
> As of 2026-08-13 `src/lerobot/policies/` ships **`act`, `diffusion`, `eo1`, `evo1`, `fastwam`, `gaussian_actor`, `groot`, `lingbot_va`, `molmoact2`, `multi_task_dit`, `pi0`, `pi05`, `pi0_fast`, `pi_gemma`, `rtc`, `smolvla`, `tdmpc`, `vla_jepa`, `vqbet`, `wall_x`, `xvla`** (verified against `huggingface/lerobot` `main`). Notably **[X-VLA](x-vla.md) is upstream** — `modeling_xvla.py`, `soft_transformer.py`, `processor_xvla.py`, and a vendored `modeling_florence2.py` — which is how a 0.9 B cross-embodiment SOTA model reaches consumer hardware like [Sourccey](sourccey.md) without any vendor porting work. LeRobot is now the distribution channel for research VLAs, not just the training harness.

## Composition stack examples in this wiki

| Platform | Base | Arm | Cost | Source |
|---|---|---|---|---|
| [LeKiwi](lekiwi.md) | LeKiwi 3-wheel Kiwi-drive | SO-ARM101 (optional) | sub-$1k | [LeKiwi GitHub](../sources/lekiwi-github.md), [Seeed tutorial](../sources/seeed-lekiwi-wiki.md) |
| [XLeRobot](xlerobot.md) | LeKiwi-class wheeled base | 2× SO-ARM101 | ~$660 | [XLeRobot docs](../sources/xlerobot-docs.md) |
| [Sourccey](sourccey.md) | 4× mecanum, custom | 2× custom 5-DOF (FeeTech STS3215/3250) | undisclosed | [Vulcan site](../sources/vulcan-robotics-sourccey-site.md), [hardware repo](../sources/sourccey-hardware-repo.md) |

## Key facts

- Maintained by [Hugging Face](hugging-face.md); robotics lead [Remi Cadene](remi-cadene.md).
- Apache 2.0.
- Active development; framework moves quickly enough that distributor tutorials (e.g., [Seeed Studio LeKiwi wiki](../sources/seeed-lekiwi-wiki.md)) carry "consult upstream for latest features" caveats.
- Compatible hardware ecosystem: SO-ARM100/101 (The Robot Studio, [FeeTech](feetech.md)), Koch v1.1 ([Dynamixel](dynamixel.md)), LeKiwi (SIGRobotics-UIUC), XLeRobot (Vector Wang), Bambot, others.
- Native motor SDK support: **[FeeTech](feetech.md) + [Dynamixel](dynamixel.md) only** ([ICLR 2026 paper §3.1](../sources/lerobot-iclr-2026-paper.md)). Other motor lineages (e.g. Hiwonder HX-12H on [ROSOrin Pro](rosorin-pro.md)) require a bridge layer like [Rosetta](rosetta.md).

### Officially-supported real-world platforms (ICLR 2026 paper, Table 1a)

| Robot | Type | Cost (single / bimanual) |
|---|---|---|
| [SO-100/101](so-arm101.md) | Manipulator | ~€225 / €550 |
| [Koch-v1.1](koch-v1-1.md) | Manipulator | ~€670 / €1346 |
| [ALOHA-2](aloha.md) | Bimanual manipulator | ~€21k |
| [HopeJR-Arm](hope-jr-arm.md) | Humanoid arm + hand | ~€500 |
| [LeKiwi](lekiwi.md) | Mobile manipulator | ~€230 |
| [Stretch-3](stretch.md) | Mobile manipulator | (Hello Robot) |
| [Reachy-2](reachy.md) | Humanoid | (Pollen Robotics) |

Went from **3 manipulation setups (Koch-v1.1, SO-100, ALOHA) at start of 2025 → 8 platforms (regular, humanoid, mobile)** by paper submission (Feb 2026). Middleware integrates directly with FeeTech and Dynamixel low-level SDKs.

### Supported algorithms (ICLR 2026 paper, §3.3)

| Paradigm | Implementations |
|---|---|
| RL | [HIL-SERL](hcrlab.md), [TD-MPC](td-mpc.md) |
| Single-task BC | [ACT](act.md), [Diffusion Policy](diffusion-policy.md), [VQ-BET](vq-bet.md) |
| Multi-task VLA | [π0](pi-zero.md), [SmolVLA](smolvla.md) |

ACT dominates uploads + downloads — paper attributes this to small size + usability with as few as **50 real-world trajectories**.

### `LeRobotDataset` format

`.parquet` tabular records + `.mp4` compressed videos + lightweight metadata. **Streaming variant `StreamingLeRobotDataset`** uses `IterableDataset` + `torchcodec` for on-the-fly video decode — bounded memory regardless of dataset size, comparable timing to pre-loaded in the steady-state. **16K+ openly-shared datasets from 2.2K+ contributors as of Sep 2025** ([ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md)).

### Optimized inference stack

Decouples **action prediction** from **action execution** at two levels:

- **Physical decoupling** — inference on remote machine over network; control loop runs onboard.
- **Logical decoupling** — async producer-consumer; predict next action chunk while current chunk is executing. Overlapping chunks merged via user-defined aggregation `f`.

Benchmark on **SmolVLA + SO-100** across 3 real-world tasks (Table 5, 60s episodes): async preserves comparable success (78.3% → 73.3%, drop only on sorting) while **doubling throughput** in fixed time (1.8 → 3.8 cubes). See [LeRobot ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md) Appendix E.

### Native simulation integration

- **[LIBERO](libero.md)** — 4 task suites (SPATIAL, OBJECT, GOAL, LONG/90); the de-facto VLA-eval bench.
- **[Metaworld](metaworld.md)** — 50 manipulation tasks; MT10/MT50 for multi-task, ML1/ML10/ML45 for meta-learning.

Simulation is used **for evaluation, not training** — the library philosophy is to train on real-world data ([ICLR 2026 paper, §4](../sources/lerobot-iclr-2026-paper.md)).

### Compute footprint (ICLR 2026 paper, Tables 2 + 3, fp32)

| Model | # Params | Peak mem (A100) | Avg latency RTX 4090 | A100 |
|---|---|---|---|---|
| ACT | 52 M | 211 MB | **5.0 ms** | 13.8 ms |
| Diffusion Policy | 263 M | 1.12 GB | 69.8 ms | 613.9 ms |
| π0 | 3.5 B | 13.32 GB | 209.4 ms | 569.0 ms |
| SmolVLA | 450 M | 1.75 GB | 99.2 ms | 278.8 ms |

ACT runs **~100–200 Hz** on high-end GPUs. **π0 fails to complete inference within 5 s on CPU and MPS** — confirms frontier VLAs need a GPU; SmolVLA runs even on CPU.

## Ecosystem scale (June 2025 snapshot)

The [LeRobot Worldwide Hackathon 2025](lerobot-worldwide-hackathon-2025.md) (June 14–15, 2025) is the clearest community-scale signal for the framework: **916 registered team members, ~400 submissions, 30 ranked winners, 189 hackathon datasets, 12 hackathon models** ([all-winners HF Space](../sources/lerobot-worldwide-hackathon-2025-winners.md)). The `submissions` dataset alone has 11.3k downloads.

## NVIDIA partnership (July 2026)

The [NVIDIA corporate blog (2026-07-06)](../sources/nvidia-hf-lerobot-open-robotics-blog.md) frames a five-part NVIDIA↔HF integration ("3M robotics developers × 16M AI builders"): (1) **[GR00T](nvidia-groot.md) 1.7 as a native policy** (detailed in the [HF blog](../sources/nvidia-isaac-teleop-gr00t17-lerobot-blog.md)); (2) **[Isaac Teleop](nvidia-isaac-teleop.md)** for demonstration collection; (3) **[Cosmos 3](nvidia-cosmos.md) coming "soon"** for data generation/augmentation; (4) **Isaac Lab-Arena environments registrable in the LeRobot Environment Hub (EnvHub)** to train/evaluate GR00T, π, and [SmolVLA](smolvla.md) — first named sighting of EnvHub as a LeRobot component; (5) **[Jetson Thor](jetson-thor.md) + [Reachy 2](reachy.md)** for VLA deployment on open-source humanoids. NVIDIA also claims the "largest open source physical AI dataset" (15M+ downloads, 350k+ trajectories, 57M grasps — unnamed in the post).

## MHS support (announced August 2026)

[Hugging Face](hugging-face.md) is listed as an early adopter adding **[Model Hardware Standard](model-hardware-standard.md)** support **in LeRobot**, in [Anthropic](anthropic.md)'s MHS research-preview announcement ([source](../sources/anthropic-model-hardware-standard-preview.md)). No timeline, API or branch is named.

The preview also contains the first sighting in this wiki of a LeRobot arm **inside a scientific workcell**: at the UW Baker/Pinglay labs, an open-source LeRobot-based arm instrumented with MHS performed plate handoffs with a commercial liquid handler, with Claude Code sequencing both so they never collided (arm triggered ~10 s after the dispense-complete signal). If MHS support lands, it makes LeRobot hardware addressable by any MHS agent alongside Tecan and Universal Robots equipment — a second interoperability surface next to the `LeRobotDataset` format argument noted above, this one about *control* rather than *data*. See [agent–hardware abstraction](../concepts/agents/agent-hardware-abstraction.md).

## Official pedagogical reference

**["Robot Learning: A Tutorial"](../sources/lerobot-robot-learning-tutorial.md)** (Capuano, Pascal, Zouitine, Wolf, Aractingi — Oct 14, 2025; arXiv 2510.12403 + HF Space at https://huggingface.co/spaces/lerobot/robot-learning-tutorial) is the **team-authored canonical tutorial** for the framework — a chapter arc from Classical Robotics through RL and IL to Generalist (VLA) policies, with runnable `lerobot` code examples (ACT, Diffusion Policy, async inference, [π₀](physical-intelligence.md), SmolVLA). 410 likes on the Space at ingest time. This is the recommended single-source onboarding for the framework, complementary to the wiki's own [bottom-up curriculum](../syntheses/curriculum/robot-learning-curriculum.md).

> [!note] `LeRobotDataset` is becoming the interchange format, independent of middleware
> Two unrelated projects now export *into* it from outside the LeRobot ecosystem. **[Rosetta](rosetta.md)** maps ROS 2 topics to `observation.*` / `action` through a declarative YAML contract. **[DimOS](dimos.md)** records Quest-teleop episodes to a session DB and converts them with `dimos dataprep` to **LeRobot v3.0** (`data/episodes` parquet + task-indexed `tasks.parquet`) or HDF5 ([repo](../sources/dimos-github.md)). Neither depends on LeRobot for control — both chose it as the destination for demonstration data. That is a stronger signal of format adoption than the checkpoint downloads: **the training framework won the data-format argument even where it lost the middleware argument.**

## Third-party robot plugins (the `lerobot_robot_*` convention)

LeRobot supports out-of-tree hardware without forking: it **scans installed top-level packages prefixed `lerobot_robot_`** and imports them, letting the package's `__init__.py` register its own robot and teleoperator configs into the CLI. [Vulcan Robotics](vulcan-robotics.md)'s `lerobot-robot-sourccey` is the wiki's first documented example — it registers robots `sourccey` / `sourccey_client` / `sourccey_follower` and teleoperators `sourccey_leader` / `bi_sourccey_leader` / `sourccey_teleoperator` against LeRobot 0.6.x, with a Linux-only `hardware` extra for GPIO and an optional `record` extra so arm-only installs need not carry the dataset stack ([sourccey-hardware repo page](../sources/sourccey-hardware-repo.md)).

This is a meaningfully better integration path than the fork-and-patch pattern most community hardware uses, and worth knowing about for anyone adding a platform.

**And here is the counter-example.** [Seeed](seeed-studio.md)'s [reBot Arm B601](rebot-arm-b601.md) integration does *not* use it: the [DLI course](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) installs **three Seeed forks side by side** — `Seeed-Projects/lerobot` (a fork of LeRobot itself), `lerobot-teleoperator-rebot-arm-102`, and `lerobot-robot-seeed-b601` — all editable, plus `motorbridge`. The two plugin packages follow the naming spirit of the convention but sit on top of a **forked core**, so a reBot user is not running upstream LeRobot. For a vendor pitching "truly open-source" this is the weaker of the two available paths, and it is a maintenance liability for anyone building on it: upstream fixes do not arrive automatically.

> [!warning] LeRobot Dataset v3 and GR00T disagree
> The reBot pipeline records **LeRobotDataset v3**, then immediately runs `convert_v3_to_v2.py` because the [Isaac-GR00T](nvidia-groot.md) repo path consumes **v2.1**. Meanwhile NVIDIA's LeRobot-native GR00T 1.7 path *requires* v3.0. Two official GR00T entry points, two dataset versions, one conversion script between them — worth knowing before scripting a pipeline around either.

## Downstream / hardware-ecosystem projects

- **[Sourccey](sourccey.md)** ([Vulcan Robotics](vulcan-robotics.md), Aug 2026) — commercial open-hardware household manipulator built on a LeRobot fork (`lerobot-vulcan`) plus the plugin above; **ships with [X-VLA](x-vla.md) laundry-folding policies preinstalled**, the first product in this wiki to arrive with a working policy rather than a link to one.
- **[Grievous](grievous.md)** ([source](../sources/grievous-github.md)) — Alex Koven's in-progress "cheap, human-like, fully-autonomous testbed" registered as `lerobot.robots.grievous.grievous_host`. Design ancestors: [Mobile ALOHA](aloha.md) + [XLeRobot](xlerobot.md).

### Running LeRobot on Jetson (containerized)

NVIDIA's **[Jetson AI Lab LeRobot tutorial](../sources/nvidia-jetson-ai-lab-lerobot.md)** (now archived) packages LeRobot as the **`dustynv/lerobot`** Docker image, deployed via the **[jetson-containers](jetson-containers.md)** framework + `autotag`, to run the full teleop → record → train ([ACT](act.md)) → eval loop **onboard a Jetson** (AGX Orin / Orin NX 16 GB / [Orin Nano 8 GB](jetson-orin-nano.md)). Bundles JupyterLab + Rerun.io + PulseAudio-TTS; uses **Koch v1.1** as the reference robot. It is NVIDIA's containerized "get LeRobot running on edge silicon" recipe — distinct from the ROS 2 bridges below (which adapt LeRobot to ROS 2 robots) and from [Cutting the Cord](../sources/cutting-the-cord-untethered-xlerobot.md) (which measures policy latency on a self-built onboard stack). **Caveat:** the tutorial is deprecated and pins the pre-refactor LeRobot CLI (`control_robot.py` / Hydra `train.py`) + JetPack 6 GA/6.1, not the current `lerobot-record`/`lerobot-train` entry points.

### LeRobot ↔ [ROS 2](ros2.md) bridges (3 independent projects)

| Project | Approach | Hardware | ROS 2 distro | Stars (May 2026) | License |
|---|---|---|---|---|---|
| **[Rosetta](rosetta.md)** ([source](../sources/rosetta-github.md)) | YAML contract | any ROS 2 robot | distro-agnostic | 76 | Apache-2.0 |
| **[lerobot-ros](lerobot-ros.md)** ([source](../sources/lerobot-ros-github.md)) | Python sub-class | any ros2_control / MoveIt arm | **Jazzy only** | **194** | not specified |
| **[so101-ros2](so101-ros2.md)** ([source](../sources/so101-ros2-readthedocs.md)) | SO-101 workspace | **SO-101 only** | **Humble only** | 50 | MIT |

Choice depends on (1) robot type — mobile bases need Rosetta; (2) ROS 2 distribution — Humble vs Jazzy is operationally load-bearing. All three address LeRobot's [ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md) Limitation #2 (algorithm coverage non-exhaustive) by adding integrations the upstream lacks.

## Related

- [reBot Arm B601](rebot-arm-b601.md) / [Star Arm 102](star-arm-102.md) — Seeed hardware integrated via forks (see above).

- [Hugging Face](hugging-face.md) — maintainer
- [SO-ARM101](so-arm101.md) — arm platform
- [LeKiwi](lekiwi.md) — mobile base
- [XLeRobot](xlerobot.md) — dual-arm composition
- [Imitation learning](../concepts/learning/imitation-learning.md)
- [Diffusion Policy](diffusion-policy.md) — alternative IL approach
- [Stretch AI](stretch-ai.md) — counterpart IL/agent stack on Stretch

## Read directly by stable-worldmodel (2026-09)

[stable-worldmodel](stable-worldmodel.md) ships a read-only **`lerobot://<repo_id>` dataset adapter** ([repo snapshot](../sources/stable-worldmodel-github.md)), so a JEPA world model can train and be evaluated with MPC **directly on LeRobot Hub datasets** with no conversion step. Requires Python 3.12+ and is a separate install extra. This is the first connection in the wiki between the [LeWM](leworldmodel.md) line and the hardware stack the rest of these pages actually use.

## Community SO-101 data as a training corpus (2026-11)

Runway fine-tuned [Praxis-1](praxis-1.md) on **3,956 public SO-100/SO-101 LeRobot datasets from 1,783 contributors, about 1,260 hours**. One data-hygiene result is worth knowing for anyone pooling Hub data: **camera names are unreliable** (*"a camera called 'phone' or 'top' is often mounted on the wrist"*). Runway labelled each camera from its pixels and required both a motion check and a CLIP check to agree ([Praxis-1 report §8.2](../sources/runway-praxis-1-technical-report.md)). The released `praxis-1-so101` checkpoint follows LeRobot 0.7 `SOFollower` conventions and is served from a GPU to an on-robot client ([README](../sources/praxis-1-oss-github.md)). No SO-101 success rates are published.

## Real-time chunking: guided and trained modes (checked 2026-11-14)

`lerobot.policies.rtc` has two modes. `mode="guided"`, the default, is PI's inference-time RTC with Jacobian guidance. `mode="trained"` was added in PR #4056 on 2026-08-21 and is currently π0.5-only. It hard-inpaints the previous chunk's actions into the prefix, and needs a checkpoint trained with `policy.rtc_training_max_delay > 0`. In trained mode, the shared `euler_integrate` re-clamps the prefix **after every update including the last**. That means it does **not** have the final-step prefix drift found in PI's Kinetix reference code ([Editing π0.5's weights](../sources/robotics-weight-editing-pi05.md)). It also refuses delays beyond the checkpoint's trained maximum, and raises when inference repeatedly outruns the conditioned overlap. For XLeRobot-style async inference over Wi-Fi, trained mode's hard failure on long delays is the behaviour to plan around. Guided mode degrades instead of failing.

## Compiled export for Jetson (2026-11, not yet upstream)

A fork's `export` branch adds scripts that compile ACT, SmolVLA, π0, π0.5 and GR00T N1.7 to [ExecuTorch](executorch.md)-TensorRT, ONNX-TensorRT or Torch-TensorRT, and `lerobot-rollout` runs the resulting folder like a checkpoint ([benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)). Before the robot moves, the rollout checks the compiled policy against actions PyTorch computed at export time. NVIDIA and Meta say they are working with the LeRobot team to bring ExecuTorch export upstream ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)). As of 2026-11-29 it is a personal fork. The rollout plays a whole chunk and then holds the arm still while the next is computed; [real-time chunking](#real-time-chunking-guided-and-trained-modes-checked-2026-11-14) is not part of it.

## v0.7.0 (2026-11-05): language in the loop, scale, remote inference

The release *"rebuilds installation, training, inference and the hardware layer"* ([release notes and blog](../sources/lerobot-v0-7-0-release.md)).

**What changes for an existing setup:**
- Linux installs pull **CUDA 13 torch** and need NVIDIA driver 580.65+.
- Feetech and Dynamixel move to one rustypot-backed `SerialMotorsBus`; the vendor-SDK helpers are removed, calibration files are kept.
- `lerobot.async_inference` is **removed**. The replacement is `lerobot-policy-server` plus `lerobot-rollout --inference.type=remote`, over Zenoh. It admits only drivers that declare position-hold support (mobile bases do not), and five policies are validated on hardware through it: ACT, SmolVLA, XVLA, EVO1 and LaWAM ([remote inference docs](../sources/lerobot-remote-inference-docs.md)).
- Weights & Biases is replaced by Trackio; FSDP checkpoints from ≤0.6.x cannot be resumed.
- Two silent bugs are fixed: `use_peft=true` used to fully fine-tune, and seven image augmentations did nothing on uint8 frames. Runs trained before this release that relied on either should be read with that in mind.

**What is new:**
- `--interactive=true` rollouts take `/subtask`, `/vqa` and `/autosteer` from the terminal, with an external VLM planner as an option.
- Disk-less streaming and LanceDB datasets; the blog counts 300 TB of open data in LeRobot format.
- Seven world action models now ship (Cosmos 3, FLUX 3 Action, LaWAM, Long-WAM added), plus G0.5, LingBot-VLA 2.0, DM0.5 and Wall-OSS-0.5.
- YAM and reBot B601 arms; SONIC's decoder on the Unitree G1.
- `lerobot-eval` reports 95% Wilson confidence intervals.

The CUDA 13 move lines up with the [ExecuTorch-TensorRT](executorch.md) wheels (CUDA 13.2), and the unfamiliar policy names in that project's tracking issue are this release's additions.

## World-action models in LeRobot: paper numbers versus shipped checkpoints (2026-12-06)

Seeed's paper deep-dives each end with the LeRobot integration, which gives a side-by-side the release notes do not (all via Seeed, secondary):

| Policy | Where | Paper | LeRobot checkpoint |
|---|---|---|---|
| [Fast-WAM](fast-wam.md) | v0.7.0 | 97.6% LIBERO | **96.4%** over 2,000 episodes ([deep-dive](../sources/seeed-paper-reading-fast-wam.md)) |
| [LaWAM](lawam.md) | v0.7.0 | 98.6% | 98.5% (1,970 / 2,000) ([deep-dive](../sources/seeed-paper-reading-lawam.md)) |
| [Cosmos 3](nvidia-cosmos.md) Nano / Edge | v0.7.0 | 97.4% (LIBERO-10, report) | 97.90% / 97.95% four-suite; 97.6% LIBERO-10-only Nano ([deep-dive](../sources/seeed-paper-reading-cosmos-3.md)) |
| [VLA-JEPA](vla-jepa.md) | `main` | 97.2% | about 96.5% on 400 episodes; the docs table contradicts itself ([docs](../sources/lerobot-main-vla-jepa-docs.md)) |
| [Praxis-1](praxis-1.md) | `main` | n/a | 54/56 on `droid_guard`, equal to Runway's runner ([docs](../sources/lerobot-main-praxis-docs.md)) |

- **More rows from the rest of Seeed's series** (all secondary; "n/g" = Seeed gives no reproduction score):

| Policy | Paper | LeRobot checkpoint |
|---|---|---|
| Long-WAM (IDM / co-denoising) | 99.5% / 97.8% LIBERO | 99.00% / 98.45% ([deep-dive](../sources/seeed-paper-reading-long-wam.md)) |
| [MolmoAct2](molmoact2.md) | 97.20% | **98.25%**, after 10k further training steps ([deep-dive](../sources/seeed-paper-reading-molmoact2.md)) |
| [X-VLA](x-vla.md) | 98.1% | about 93% ([deep-dive](../sources/seeed-paper-reading-x-vla.md)) |
| DM0.5 | 99.0% | n/g; 98.5% in the v0.7.0 blog ([deep-dive](../sources/seeed-paper-reading-dm0-5.md)) |
| G0.5 | 98.9% | n/g; non-commercial licence ([deep-dive](../sources/seeed-paper-reading-g0-5.md)) |
| LingBot-VA, LingBot-VLA 2.0, FLUX 3 Action, FineART-VLA, EO-1, WALL-OSS, WALL-OSS-0.5, NAT VLA, π0, π0-FAST, π0.5, SmolVLA, ACT | various | n/g |

- **Ports often ship less than the paper.** Per Seeed: the DM0.5 port exposes none of its three headline mechanisms; the MolmoAct2 adapter has no Think mode; WALL-OSS-0.5's RVQ token path is not exposed; the LingBot-VA and Long-WAM adapters are synchronous only, so the papers' latency figures do not apply; NAT's streaming is limited to seven action dimensions. A LeRobot checkpoint name is not evidence that the paper's method is what runs.
- **Praxis-1 and VLA-JEPA are documented on `main`, not in v0.7.0.** Both pages are now ingested as primaries.
- **What a 27B policy looks like in LeRobot** ([Praxis docs](../sources/lerobot-main-praxis-docs.md)): 54 GB sharded safetensors, an 80 GB GPU to run, at least 4 × 80 GB under FSDP to fine-tune in full, LoRA on one 96 GB card. The port is verified bitwise against the vendor's code on four GPU families.
- **Two porting hazards the docs record.** A `transformers` range (5.4.0–5.5.4) silently loads Praxis's Qwen3.5 text encoder with random weights, giving a policy that moves and scores 7/56. And VLA-JEPA's LIBERO gripper binarization turns the gripper command into a constant on robots with other gripper units ([VLA-JEPA docs](../sources/lerobot-main-vla-jepa-docs.md)).
- **LeRobot has no robot class for a Franka**, so Praxis's Cartesian targets cannot be executed on hardware from inside LeRobot.
- **Praxis-1 does not work with the generic [remote policy runner](../sources/lerobot-remote-inference-docs.md)**, which lacks the observation history the policy needs. In-process inference only, on an 80 GB GPU.
- Fast-WAM is the one case where the shipped checkpoint is more than a point below the paper.

## Mentioned in

- [LeRobot v0.7.0 docs: Remote Inference](../sources/lerobot-remote-inference-docs.md) — commands, admitted robots (position-hold required; mobile bases excluded) and policies, Zenoh TLS/ACL setup, W&B to Trackio table.
- [LeRobot v0.7.0 release notes and blog (2026-11-05)](../sources/lerobot-v0-7-0-release.md) — interactive language-steered rollouts, disk-less streaming, FSDP2 training, four more world action models, Zenoh remote inference; a long list of breaking changes.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — NVIDIA and Meta say they are working with the LeRobot team on ExecuTorch export; four LeRobot policies benchmarked on two Jetsons.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — the `export` branch of a personal fork: three export scripts, `lerobot-rollout` on a compiled folder, an export-time accuracy check.
- [Isaac Lab-Arena GitHub](../sources/isaaclab-arena-github.md) — the EnvHub recipe in detail: `lerobot-eval --env.type=isaaclab_arena --env.hub_path=nvidia/isaaclab-arena-envs` with `nvidia/smolvla-arena-gr1-microwave`; documented against Arena release/0.1.1 + Isaac Sim 5.1, with hand-pinned numpy and a reported `packaging` conflict — whether EnvHub tracks Arena v0.3 is unstated.
- [NVIDIA to acquire Hugging Face](../sources/nvidia-hugging-face-acquisition.md) — the maintainer changes hands.

> [!note] Curated list — **92** source pages link here; the ones below are those that shaped this page.

- [LeRobot docs (main): Praxis-1](../sources/lerobot-main-praxis-docs.md) and [VLA-JEPA](../sources/lerobot-main-vla-jepa-docs.md) — the two policies added after v0.7.0, with parity results, hardware needs and stated limits.
- Seeed paper deep-dives: [VLA-JEPA](../sources/seeed-paper-reading-vla-jepa.md), [LaWAM](../sources/seeed-paper-reading-lawam.md), [Fast-WAM](../sources/seeed-paper-reading-fast-wam.md), [Cosmos 3](../sources/seeed-paper-reading-cosmos-3.md), [Praxis-1](../sources/seeed-paper-reading-praxis-1.md) — LeRobot flags, checkpoints and reproduction scores for five world-model policies.


- [LeRobot ICLR 2026 paper](../sources/lerobot-iclr-2026-paper.md) — **canonical academic reference**; Cadene, Aliberts, Capuano, …, Wolf; 17 HF authors.
- [GR00T N1 Paper](../sources/groot-n1-paper.md) — NVIDIA **extends the `LeRobotDataset` format** (`modality.json`, fine-grained state/action semantics, explicit rotation representations) for GR00T's cross-embodiment training corpus.
- [Isaac-GR00T GitHub](../sources/isaac-gr00t-github.md) — the GR00T codebase consumes "a flavor of the **LeRobot v2** dataset format" + `meta/modality.json`; the concrete fine-tuning data path for all GR00T versions.
- [NVIDIA Isaac Teleop and GR00T 1.7 in LeRobot (HF blog)](../sources/nvidia-isaac-teleop-gr00t17-lerobot-blog.md) — **[GR00T](nvidia-groot.md) 1.7 becomes a native LeRobot policy** (`--policy.type=groot`, identical weights to the open-source path); GR00T post-training requires **LeRobot Dataset v3.0**; surfaces the `lerobot-rollout` CLI with an **RTC (real-time chunking) inference mode**; [Isaac Teleop](nvidia-isaac-teleop.md) plugs XR-headset teleop into the standard record pipeline on [SO-101](so-arm101.md).
- [NVIDIA + HF LeRobot partnership blog](../sources/nvidia-hf-lerobot-open-robotics-blog.md) — the corporate-blog umbrella: EnvHub/Isaac Lab-Arena, Cosmos 3 coming, Thor + Reachy 2, ecosystem stats.
- [NVIDIA Jetson AI Lab — HuggingFace LeRobot (archived)](../sources/nvidia-jetson-ai-lab-lerobot.md) — `dustynv/lerobot` containerized Jetson recipe (Koch v1.1 + ACT).
- [Rosetta GitHub](../sources/rosetta-github.md) — downstream ROS 2 bridge (YAML-contract).
- [lerobot-ros GitHub](../sources/lerobot-ros-github.md) — downstream ROS 2 bridge (Python sub-class, Jazzy).
- [so101_ros2 readthedocs](../sources/so101-ros2-readthedocs.md) — downstream ROS 2 bridge (SO-101-specific, Humble + Isaac Sim).
- [alfredang/lerobot — ChatGPT LeKiwi](../sources/alfredang-lerobot-lekiwi-chatgpt.md) — a community build using LeRobot for motor control alongside ROS 2 SLAM, bridged over an HTTP/ZMQ shim (not native nodes); onboard Jetson Orin Nano; GPT-4o vision brain (no learned policy).
- [SmolVLA Paper](../sources/smolvla-paper.md) — team-authored VLA built on LeRobot framework.
- [π0 Paper](../sources/pi-zero-paper.md) — Physical Intelligence's VLA; distributed via LeRobot.
- [Robot Learning: A Tutorial (LeRobot)](../sources/lerobot-robot-learning-tutorial.md) — official team-authored tutorial.
- [Grievous GitHub](../sources/grievous-github.md) — downstream hardware project built on LeRobot.
- [XLeRobot Documentation](../sources/xlerobot-docs.md)
- [Seeed Studio LeRobot LeKiwi Wiki](../sources/seeed-lekiwi-wiki.md)
- [LeKiwi GitHub](../sources/lekiwi-github.md)
- [LeRobot Worldwide Hackathon 2025 — All Winners](../sources/lerobot-worldwide-hackathon-2025-winners.md)
- [MolmoAct2 GitHub repo](../sources/molmoact2-github-repo.md) — **MolmoAct2 ships as a LeRobot application**: datasets in LeRobot v3.0 format, LeRobot vendored as a git submodule, training through LeRobot workflows. [Ai2](ai2.md)'s fully-open VLA is not a parallel stack — it is this one.
- [Previewing the Model Hardware Standard](../sources/anthropic-model-hardware-standard-preview.md) — HF adding MHS support in LeRobot; a LeRobot arm in a UW lab workcell
- [Larchenko — LeHome deep dive, Part 1](../sources/larchenko-lehome-part1-rl-for-vlas.md) — LeRobot 0.4.2 is the challenge's control and data stack inside Isaac Lab; the winner used the **Hub as an asynchronous RL message bus** (model repo one way, rollout-dataset repo the other) and organiser demonstrations shipped as LeRobot datasets.
- [Learning to Fold — tech report](../sources/larchenko-learning-to-fold-tech-report.md) — **version gotcha**: the SO-101 follower state representation changed between 0.4.x releases (normalised range → degrees); the winner's real data and training ran on the wrong convention until two days before the ICRA final. Check the convention when mixing datasets across LeRobot versions.
- [HIW-500 dataset page](../sources/bitrobot-hiw-500-dataset-page.md) — 500+ h humanoid whole-body teleop shipped in **LeRobot v3.0** (AV1 video, `language_events` subtask stream), alongside raw MCAP; the largest humanoid LeRobotDataset in the wiki.
- [OpenArm documentation](../sources/openarm-docs.md) — OpenArm's native dataset converts to LeRobot v2.1/v3.0 (`openarm-dataset-convert`); the training tutorial is LeRobot 0.6.1 ACT on `enactic/openarm-2-cell-pick_up_cube_mujoco-lerobot`.
- [RoboJEPA paper](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — **21.5k LeRobot SO-101 episodes** (182 video h) in Meta's 8B world-model training mixture; community SO-10x data now feeds a frontier world model as well as VLAs.

- [allenai/ToyBlocks](../sources/allenai-toyblocks-github.md) — vecgen writes LeRobot v3 (`lerobot==0.4.3`) with symbolic state, high/low-level action labels and goal columns per frame.
- [XPolicyLab GitHub](../sources/xpolicylab-github.md) — official LeRobot v2.1 and v3.0 converters for RoboDojo/RoboTwin trajectories: zero-padded `unified_robot` state so one dataset mixes embodiments, black-filled missing cameras, AV1 by default, joint-space bimanual only.
- [Praxis-1 technical report](../sources/runway-praxis-1-technical-report.md) — ~1,260 h of community SO-100/101 LeRobot data pooled; camera-name unreliability.
- [praxis-1-oss GitHub](../sources/praxis-1-oss-github.md) — native LeRobot SO-101 rig support.

## Open questions / TBD

- Stable release cadence — distributor tutorials note framework volatility, but the upstream release history is not yet ingested.
- Performance comparison: ACT (LeRobot default) vs. [Diffusion Policy](diffusion-policy.md) / [VQ-BeT](vq-bet.md) / [BET](bet.md) on the same low-cost hardware. No head-to-head numbers in ingested sources.
- Relationship to [Stretch AI](stretch-ai.md) — both are LLM/IL-adjacent open robot stacks. Any cross-pollination?
- **Quantization / graph compilation roadmap** — ICLR 2026 paper Limitation #3; current numbers leave headroom for π0 onboard deployment.
- **No world-model algorithms supported** ([Dreamer](dreamer.md), [V-JEPA-2](v-jepa-2.md)) — coverage roadmap question or deliberate scope decision?
