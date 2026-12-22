---
title: Jetson Thor
type: entity
subtype: product
created: 2026-05-16
updated: 2026-12-22
sources: 68
tags: [jetson, thor, nvidia, blackwell, edge-ai, robotics-compute, physical-ai, jetpack-7, nvfp4, mig, t3000, t2000, igx]
---

# Jetson Thor

NVIDIA's **Blackwell-generation flagship edge-AI module** for on-robot compute — the successor to AGX Orin / Orin NX / [Jetson Orin Nano](jetson-orin-nano.md) in the Jetson product line. Positioned as "the brain for general robotics": designed for on-board VLA inference, multi-policy generative-AI execution, and sensor-side perception. **Launched 2025-08-25** ([NVIDIA Newsroom](../sources/nvidia-jetson-thor-launch-newsroom.md)).

## One-line definition
On-robot Blackwell SoC + 128 GB unified memory for running large VLAs at the edge — not a workstation, not a substitute for [DGX Spark](dgx-spark.md).

## Variants

Two production module SKUs plus an AGX-style Developer Kit ([Jetson Thor product page](../sources/nvidia-jetson-thor-product-page.md)):

### Jetson T5000 (flagship)
| Spec | Value |
|---|---|
| GPU | 2560-core Blackwell with 5th-gen Tensor Cores |
| CPU | 14-core ARM Neoverse-V3AE 64-bit |
| Memory | 128 GB, 256-bit LPDDR5X |
| Memory bandwidth | 273 GB/s |
| AI performance | 2070 TFLOPS (FP4 sparse), 1035 TOPS (FP8) |
| Power | 40 W – 130 W |

### Jetson T4000
| Spec | Value |
|---|---|
| GPU | 1536-core Blackwell |
| CPU | 12-core ARM Neoverse-V3AE 64-bit |
| Memory | 64 GB, 256-bit LPDDR5X |
| Memory bandwidth | 273 GB/s |
| AI performance | 1200 TFLOPS (FP4 sparse) |
| Power | 40 W – 70 W |

### Lower tiers — T3000 / T2000 / IGX T3000 (announced 2026-07-15)

NVIDIA extended the family *downward* with three smaller-memory, lower-power SKUs ([T3000/T2000 blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md)), so the Jetson line now advertises **"70 TOPS to 2,000 teraflops"** end to end. **Emulation** later July 2026 (JetPack 7.2.1); **GA Q1 2027**; pricing undisclosed.

| SKU | AI compute | Memory | CPU | Notes |
|---|---|---|---|---|
| **Jetson T3000** | 865 TFLOPS (FP4) | **32 GB** LPDDR5X, 273 GB/s | 8-core Neoverse Arm | 25 GbE; **~50% smaller / lower power than T5000**; "inference comparable to T5000 for multimodal workloads" |
| **IGX T3000** | = T3000 | 32 GB | — | **Integrated functional safety** (a Thor-SoC SoM with a **Functional Safety Island**); runs **[NVIDIA Halos](nvidia-halos.md)** full-stack safety system ([Halos for Robotics](../sources/nvidia-halos-robotics.md)) |
| **Jetson T2000** | 400 TFLOPS (FP4) | **16 GB** | — | Entry-level Thor architecture |

> [!warning] The "Thor = 128 GB" assumption only holds for T5000
> The wiki's [train-on-Spark / deploy-on-Thor](../syntheses/platforms/jetson-thor-vs-dgx-spark.md) framing rests on Thor and [DGX Spark](dgx-spark.md) sharing **128 GB**. That is true **only of the T5000/T4000** (128/64 GB). **T3000 = 32 GB, T2000 = 16 GB** — the smaller tiers are *not* memory-matched to Spark, and 16 GB is the floor the wiki already flags for 3B-VLA deployment (cf. Orin NX 16 GB). Match the tier to the model: T5000 for concurrent multi-VLA, T2000/T3000 for a single quantized policy.

> [!note] Lower-power tiers vs. the mobile-robot power budget
> T3000 ("~50% lower power than T5000") and the entry T2000 are exactly what the [XLeRobot + Thor power budget](../syntheses/projects/xlerobot-thor-power-budget.md) problem needed — [Cutting the Cord](../sources/cutting-the-cord-untethered-xlerobot.md) judged the T5000's **40–130 W** to *exceed* a 288 Wh mobile-robot budget. Actual T2000/T3000 wattage isn't quantified in the announcement yet, so this is promise, not a validated fit.

### Power modes (`nvpmodel`)
Thor's power is a **software-selectable budget**, not a fixed draw ([Thor Platform Power & Performance, R38.4](../sources/nvidia-jetson-thor-platform-power-performance.md)). **T5000**: Mode 0 **MAXN** (uncapped, throttles at the 130 W TDP), Mode 1 **120 W** (default), Mode 2 **90 W**, Mode 3 **70 W**. **T4000**: Mode 0 MAXN, Mode 1 **70 W** (default); module TDP 90 W. The main trade-off is GPU — sub-120 W modes drop the GPU from **10 → 6 TPC (~−40 % throughput)** while barely touching the CPU. Set with `sudo nvpmodel -m <id>` (persists across reboot/SC7). Decisive for battery robots — see [XLeRobot + Thor power budget](../syntheses/projects/xlerobot-thor-power-budget.md). For a small mobile manipulator, even the 70 W floor is high: [Cutting the Cord (2026)](../sources/cutting-the-cord-untethered-xlerobot.md) judges Thor's **40–130 W to "exceed the power budget"** of a 288 Wh XLeRobot, where a 7–25 W [Orin Nano](jetson-orin-nano.md) is the validated fit — see [Jetson onboard compute for XLeRobot](../syntheses/platforms/jetson-onboard-compute-xlerobot.md).

### Jetson AGX Thor Developer Kit
NVIDIA reference carrier + T5000 module. **$5,499** ([NVIDIA FAQ](../sources/nvidia-jetson-faq-pricing.md), since ~2026-07-21); launched at **$3,499** ([NVIDIA Newsroom](../sources/nvidia-jetson-thor-launch-newsroom.md)). T5000 module $4,999 / T4000 $2,999 at 1KU (were $3,499 / $2,499). Styled like an RTX Founders Edition; AGX-class connectivity.

**Power input** (primary source: [Carrier Board Spec SP-12533-001 v1.2](../sources/nvidia-jetson-thor-carrier-board-spec.md)): main input **`VCC_SRC` = 9–28 V**, max **5 A over USB-C, 15 A over Micro-Fit 3.0** (Table 6-2), with a **~168 W enforced cap** ([Jetson Linux dev guide](https://docs.nvidia.com/jetson/archives/r38.2/DeveloperGuide/SD/PlatformPowerAndPerformance/JetsonThor.html)). The **bundled power adapter is USB-C** (28 V / 5 A = 140 W); the **Micro-Fit 3.0 (J83, 3.0 mm-pitch 2×2 header**, board part `2147561041` per a [forum thread](https://forums.developer.nvidia.com/t/what-is-the-correct-male-microfit-connector-for-the-jetson-agx-thor-developer-kit/347250)) is the **alternative** input — its advantage is **higher current (15 A vs 5 A) and a latching connector**, so it can carry the full 168 W where USB-C's 140 W falls ~28 W short. A **CYPD8225 PD controller arbitrates first-come-first-serve** — if both inputs are connected only the first is used; **they don't sum.** **For battery operation NVIDIA officially says to use the bundled PSU only** — off-label otherwise. The input is a *different rail* than the 12 V used by most low-cost arm/base platforms — see the [XLeRobot + Thor power budget](../syntheses/projects/xlerobot-thor-power-budget.md) for battery chemistry, the 28 V ceiling trap, and wiring.

**IO / board layout** (primary source: [AGX Thor Dev Kit — Hardware Layout](../sources/nvidia-jetson-agx-thor-devkit-hardware-layout.md)):
- **Power**: Micro-Fit **9–28 V DC, up to 8 A** (confirmed from official docs). The **two USB-C ports are PD Sink 140 W** — i.e. USB-C input is hard-capped **28 W below the 168 W power ceiling**, so full-load operation needs the 28 V brick / Micro-Fit, not USB-C.
- **USB**: 2× USB-A **USB 3.2 Gen 2 (10 Gbps)**; 2× USB-C (USB 3.2 Gen 1, 5 Gbps; port *5a* also does Force-Recovery); debug USB-C behind the lid.
- **Networking**: **5 GbE (RJ45)** + a **QSFP28 cage, 4× 25 Gbps** (100 Gb-class) — unusually high bandwidth for an edge module; relevant to CSI-over-Ethernet / distributed compute.
- **Display**: DisplayPort + HDMI.
- **Storage / wireless**: **M.2 Key M (J103)** PCIe ×4 + I2C, NVMe SSD preinstalled (1 TB); **M.2 Key E (J505)** PCIe ×1 + USB 2.0 + I2S + UART, **Wi-Fi/BT module preinstalled**.
- **Robotics IO**: **CAN header (J47)** — 2× CAN (26-pin, 1.27 mm); **Automation Header (J42)** — Power/Reset/Force-Recovery/Sleep/Overcurrent-Throttle/Auto-Power-ON (12-pin 2×6; tie pin 5↔6 for boot-on-power); fan header (12 V/1.5 A); audio panel header (J511); RTC backup-battery connector (J13).
- **Module connector**: 699-pin (11×65) board-to-board. Operating temp 0–35 °C.
- **Buttons**: Power, Force Recovery, Reset, white status LED. Recovery = hold Force-Recovery, tap Reset, release.

> [!note] No 40-pin GPIO header, no MIPI-CSI camera connectors
> Unlike the Orin generation, the AGX Thor Dev Kit carrier board has **neither a 40-pin expansion header nor onboard CSI camera connectors** ([Carrier Board Spec](../sources/nvidia-jetson-thor-carrier-board-spec.md)). Sensors/peripherals move to **Ethernet (5 GbE / QSFP28 4×25 Gbps, i.e. CSI-over-Ethernet via Holoscan Sensor Bridge), USB, and CAN.** A real porting constraint for Orin-era robot wiring harnesses.

## Versus AGX Orin (headline)
**7.5× more AI compute, 3.5× better energy efficiency** ([Jetson Thor product page](../sources/nvidia-jetson-thor-product-page.md)).

## Software stack

- **OS / BSP**: **[Jetson Linux 38.2](jetson-linux.md)** — Linux kernel **6.8**, **Ubuntu 24.04 LTS** rootfs, SBSA-aligned ([JetPack 7 software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md)).
- **SDK**: **[JetPack 7.0](jetpack.md)** — Thor's launch SDK. **CUDA 13 / cuDNN 9.12 / TensorRT 10.13**, with **MIG**, an **NVIDIA-optimized preemptible real-time kernel**, and **CSI-over-Ethernet (CoE)** via Holoscan Sensor Bridge.
- **Quantization formats**: **NVFP4** (Blackwell 4-bit float), **FP8**, **W4A16**.
- **Robotics stack**: NVIDIA Isaac platform — **[Isaac ROS](isaac-ros.md) 4.x**, [Isaac GR00T](nvidia-groot.md) deploy target, NVIDIA Holoscan, NVIDIA Metropolis. *Updated 2026-09-27:* Isaac ROS **5.0.0** (2026-09-21) is current, on **JetPack 7.2 (r39.2)** and **ROS 2 Lyrical**, and Thor now **shares the supported-platform table with Jetson Orin** (re-added in 4.6.0, 2026-08-18) ([release notes and platforms](../sources/isaac-ros-release-notes-and-platforms.md)). *Previously:* Thor was the only Jetson on the 4.0–4.5 list, tested on **JetPack 7.1 (Jetson Linux R38.4)** with **ROS 2 Jazzy**. Isaac ROS 4.0 added Thor + JetPack 7.0 on 2025-10-24; **4.2** (2026-02-19) added JetPack 7.1 and the **T4000 SKU**.
- **Containers**: NIM microservices for VLM / VLA / perception models packaged for the JetPack 7 runtime.
- **AI-serving frameworks** documented in the JetPack 7 release: **vLLM**, **SGLang**, **MLC**, **llama.cpp**, **Ollama**, **Hugging Face Transformers**.
- **Edge foundation models / agents** ([T3000/T2000 blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md), 2026-07): **[Cosmos 3](nvidia-cosmos.md) Edge** (4B embodied FM, "post-train for a specific embodiment in ~a day") delivered to the Thor lineup; **Nemotron** open models; **NemoClaw** agentic-orchestration blueprints; and **Jetson Agent Skills** — on-device agents that automate memory optimization / config / deployment (case studies report **up to 15 GB** memory reduction). Now shipping as the open **[Jetson Device Skills](jetson-device-skills.md)** catalog (JetPack 7.2; [agent-skill](../concepts/agents/agent-skills.md) `SKILL.md` bundles for Claude Code / Cursor / Codex).

### Post-launch generative-AI throughput (single-Thor, Sept 2025)

Numbers from the [JetPack 7 software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md) — a **7×** improvement over Thor's August launch on the same silicon, driven by NVFP4 + speculative decoding:

| Model | Sept 2025 tok/s | + EAGLE-3 speculative decoding |
|---|---|---|
| Llama 3.3 70B | 41.5 | **88.62** |
| DeepSeek R1 70B | 40.29 | — |
| Llama 3.3 W4A16 | — | **16.19** (2.5× uplift) |

**27B agent model (Sept 2026):** [Qwen](qwen.md)3.6-27B runs at **52.33 tokens/s**, with a 247 ms median time to first token, on MLPerf v6.1 Edge Agentic. That is [TensorRT Edge-LLM](tensorrt-edge-llm.md) at MAXN with NVFP4, speculative decoding and about 96% prompt-cache hits ([NVIDIA blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md)). Tool-calling text is predictable, so expect less on free-form output.

**Decision model (Oct 2026):** [d1-3B](liquid-d1.md) answers a yes/no text question in **16 ms** and reads a 384 px image in **35 ms** ([open d1](../sources/liquid-ai-open-d1-models.md)).

## What Thor can and cannot do

> [!warning] No RT cores
> Thor's Blackwell GPU **does not include dedicated ray-tracing cores**. This is the same architectural choice as every prior Jetson — RT cores are reserved for workstation / data-centre Blackwell parts ([Isaac Sim and Isaac Lab on Thor](../sources/rs-designspark-isaac-sim-on-thor.md)).

| Workload | On Thor? | Notes |
|---|---|---|
| VLA / VLM **inference** (GR00T N1.5/N1.6/N1.7, π0, OpenVLA-class) | ✅ Yes | The headline use case. 128 GB + 2,070 FP4 TFLOPS lets multiple models run concurrently. Measured: GR00T N1.6 **10.9 Hz** official TensorRT, **22–24 Hz** community-optimized; N1.7 **25.1 Hz** with mixed NVFP4 — see below. |
| ROS 2 perception, sensor fusion, control loops | ✅ Yes | Isaac ROS 5.0 (Lyrical) on **JetPack 7.2**; 4.6 (Jazzy) also on 7.2. *(The earlier "pin JetPack 7.1" advice applied to 4.0–4.5.)* Known 5.0 Thor issue: H.264 encoder segfault at shutdown with VPI 4.1.4. |
| **On-device fine-tuning** of small / quantized VLAs | ✅ Possible | 128 GB memory enables it; not the primary design target. |
| **Isaac Sim** (full or headless) | ❌ No | RT cores required even headless. Train on [DGX Spark](dgx-spark.md) or RTX workstation, deploy here. |
| **[Cosmos3-Nano](nvidia-cosmos.md) video-to-video generation** | ⚠️ With a patch | ~24 GB VRAM fits comfortably in 128 GB, but PyTorch 2.10 on L4T R39 / CUDA 13.2 hits a **cuBLASLt bug** — `torch.addmm` raises `CUBLAS_STATUS_NOT_INITIALIZED`. Workaround: patch `F.linear`/`nn.Linear.forward` to `matmul + add`; `--no-use-torch-compile` and `--no-use-cuda-graphs` are **required** ([Seeed DLI course](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md)). |

### Two practical gotchas from a real robot build

Both from the [Seeed DLI course](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md), and both the kind of thing no spec sheet tells you:

- **The AGX Thor Developer Kit has only two USB Type-A ports.** A two-camera VLA rig plus a USB-CAN adapter is three devices. Budget a **powered USB 3.0 hub** into any Thor-based robot build.
- **JetPack 7.2 ships no working USB-CAN kernel modules.** `gs_usb.ko` and `peak_usb.ko` must be sourced out-of-tree (Seeed distributes prebuilt ones), `modinfo`-checked against `uname -r`, and installed to `/lib/modules/$(uname -r)/extra/` before any CAN-bus robot arm will enumerate. If your robot talks CAN — and quasi-direct-drive actuators generally do — **Thor does not work out of the box.**
| **Isaac Lab** RL training | ❌ No | Inherits Isaac Sim's RT-core dependency. |
| Omniverse RTX viewports / NuRec | ❌ No | RT-core gated. |
| LLM **pretraining** of large models | ❌ No | Not the form factor or thermal envelope. |
| Multi-box **clustered** training | ❌ No | Thor lacks DGX Spark's ConnectX-7 pairing. |

### Measured VLA inference (GR00T / π0.5)

First real numbers (previously an open question on this page). End-to-end, batch 1:

| Model | Path | Latency | Rate | Source |
|---|---|---|---|---|
| GR00T N1.6-3B | PyTorch eager | 117 ms | 8.6 Hz | [Isaac GR00T TensorRT docs](../sources/isaac-gr00t-tensorrt-deployment-docs.md) |
| GR00T N1.6-3B | Official TensorRT (DiT head only, BF16) | 92 ms | **10.9 Hz** | [Isaac GR00T TensorRT docs](../sources/isaac-gr00t-tensorrt-deployment-docs.md) |
| GR00T N1.6 | Community hand-written CUDA kernels | 41–45 ms | **22–24 Hz** | [NVIDIA forums (May 2026)](../sources/nvidia-forum-thor-realtime-vla-inference.md) |
| **GR00T N1.7** | NVIDIA recipe: full TensorRT pipeline, mixed NVFP4/FP8, MAXN, 1 camera, LIBERO checkpoint | **39.9 ms** (eager ~126 ms) | **25.1 Hz** | [Jetson AI Lab tutorial](../sources/jetson-ai-lab-groot-n17-on-thor.md) |
| π0.5 | Community hand-written CUDA kernels | 44 ms | 23 Hz | [NVIDIA forums (May 2026)](../sources/nvidia-forum-thor-realtime-vla-inference.md) |
| **Cosmos 3 Edge (4B) policy** | NVIDIA-reported, AGX Thor T5000, 640×540, **32-action chunk** | **~1.53 s / chunk** | **~0.65 Hz** replanning; 15 Hz is the *playback* rate of the chunk | [Post-training tutorial](../sources/nvidia-cosmos3-edge-post-training-blog.md) (2026-08-19), correcting the reading of the [HF launch blog](../sources/nvidia-cosmos3-edge-hf-blog.md) |
| Cosmos 3 Edge, SO-101 fine-tune | Independent measurement. AGX Thor at MAXN, 640×960. Eager with stock cuDNN 9.15 → `torch.compile` with cuDNN 9.26 | **4.3 s → ~1.5 s / chunk** (2.1 s synthetic) | ~0.65 Hz replanning after tuning | [so101 Thor HIL repo](../sources/so101-cosmos-edge-thor-hil.md) (2026-09-19) |

**Cosmos 3 Edge does not land above GR00T on this board — corrected 2026-09-12.** The launch blog's "15 Hz" was read here as an inference rate; NVIDIA's own [post-training tutorial](../sources/nvidia-cosmos3-edge-post-training-blog.md) gives **~1.53 s per 32-action chunk**, with 15 Hz being the rate at which the chunk's actions play out (~2.13 s of motion). On the inference axis the Edge policy replans at **~0.65 Hz** — an open-loop-chunk policy like π0's 50-step chunks, not a reactive one. The trade NVIDIA states is explicit: a 4B *world* model fully on-robot (~9 GB BF16) at 22.9% on RoboLab, versus Nano's 36.8% off-robot. Deployment note from the same post: **`TORCHDYNAMO_DISABLE=1` is required on Thor** because stock Triton wheels lack sm_110a kernels — a second Thor software-maturity workaround beside the cuBLASLt patch above. See the [control-rate ladder](../syntheses/platforms/control-rate-ladder.md).

Thor's official TensorRT speedup (1.27×) is the weakest in NVIDIA's own table (desktop GPUs get 1.73–2.14×) and that path compiles only the action head, which probably explains part of it. *Updated 2026-12-16:* NVIDIA's [N1.7 tutorial](../sources/jetson-ai-lab-groot-n17-on-thor.md) compiles the whole policy in mixed NVFP4/FP8 and reaches **25.1 Hz**, matching the community kernels. It is a downloadable patch to a pinned commit, and it claims unchanged task success without giving rates. Cross-platform comparison: [GR00T inference on Jetson](../syntheses/platforms/gr00t-inference-on-jetson.md) (AGX Orin 64 GB manages 5.8 Hz TensorRT; Orin NX 16 GB unbenchmarked and below the 16 GB+ memory floor).

## Named adopters

From the [NVIDIA Newsroom launch release](../sources/nvidia-jetson-thor-launch-newsroom.md): **Agility Robotics, Amazon Robotics, [Boston Dynamics](boston-dynamics.md), Caterpillar, Figure, Hexagon, Medtronic, Meta, 1X, John Deere, OpenAI, Physical Intelligence**. The [T3000/T2000 expansion blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md) adds **FANUC, Hitachi, Techman Robot, UBTech, Agile Robots, GROOVE X (LOVOT), SandStar, NoTraffic** plus the carrier/edge ecosystem (ADLINK, Advantech, AAEON, Aetina, Auvidea, AVerMedia, [Seeed Studio](seeed-studio.md), Antmicro, RidgeRun).

In the wiki's own observed deployments, the U.S.-side **SIGRobotics-UIUC matcha-bot** at the October 2025 Seeed × NVIDIA × HF hackathon ran [GR00T N1.5](nvidia-groot.md) on Jetson Thor (fine-tuned upstream via [NVIDIA Brev](nvidia-brev.md)) ([Seeed Embodied AI Hackathon 2025 Recap](../sources/seeed-embodied-ai-hackathon-2025-recap.md)) — the earliest hackathon-scale Thor deployment the wiki tracks.

As of the July 2026 NVIDIA↔HF partnership, Thor is also the announced VLA-deployment brain for **[Reachy 2](reachy.md)**, LeRobot's open-source humanoid ([NVIDIA + HF partnership blog](../sources/nvidia-hf-lerobot-open-robotics-blog.md)) — detail TBD.

As of GTC Berlin (2026-10-21), Thor is the onboard compute of NVIDIA's reference humanoid, **[Agile ONE SN](agile-one-sn.md)**, paired with an Intel i3 N305 base module. Humanoid (UK) pairs Thor with Holoscan Sensor Bridge, Halos and the new Isaac OS. NVIDIA's release quotes *"2,070 FP4 teraflops"* **without the "sparse" qualifier** ([release](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)).

At GTC Washington, D.C. (2026-12-01) NVIDIA said the **IGX Thor SoC "has been certified for IEC 61508 conformity by TÜV Rheinland"** (no SIL level or scope given), that **Caterpillar "is adopting" Jetson Thor** for operator assistance and construction-equipment autonomy, and that XRlabs uses IGX Thor with Holoscan in surgical equipment ([NVIDIA blog](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). All three are NVIDIA's claims; no partner document is ingested.

**GR00T 2 Turbo on the G1 (2026-11-09).** A 124 ms prediction on the robot's Thor, planning 1.6 s of whole-body tokens about once a second, with SONIC on an Orin NX at 50 Hz. Vendor-reported ([whitepaper](../sources/gr00t-2-whitepaper.md)). No weights were public at ingest.

What the 124 ms includes (App. I.1, Tab. 27): Thor in its **120 W** mode, TensorRT with CUDA graphs, **FP8** on selected layers, and **fewer denoising steps** (1 video + 2 action, down from 2 + 4). VAE image encoding is included. The unoptimized BF16 baseline on the same Thor was **720 ms**. The 5.8× speedup therefore partly comes from changing the model's sampling, and only the authors' task tests show that output quality held.

## Position in the NVIDIA AI hardware lineup

- **Thor** — on-robot brain (deploy + inference; sensor-side).
- **[DGX Spark](dgx-spark.md)** — developer-desk personal supercomputer (train, simulate, fine-tune up to 70B; inference up to 200B on one box, 405B paired).
- **RTX workstation (4090 / 5090 / 6000 Ada)** — the consumer-priced training-and-simulation path; gives you the RT cores Thor lacks.
- **DGX-class data centre (H100, B100, B200)** — pretraining and large-scale fine-tuning.

See [Jetson Thor vs DGX Spark](../syntheses/platforms/jetson-thor-vs-dgx-spark.md) for the train-vs-deploy decision tree.

## A 27B WAM targeted at Thor (2026-11)

[Praxis-1](praxis-1.md)'s inference code has a **dedicated SM110 (Thor) NVFP4 backend** and several Thor-only kernel options. The launch post says it *"runs out of the box"* on Thor ([launch](../sources/runway-praxis-1-launch.md)). The README gives latency for H100 only (about 0.5 s per 1.6 s chunk). The NVFP4 build needs about 23.5 GB for weights, so memory is not the constraint on a 128 GB module. **Whether Thor can keep up with real time is not stated**. For scale, the 4B dense [Cosmos 3 Edge](nvidia-cosmos.md) policy takes about 1.53 s per 32-action chunk on a T5000 ([Edge post-training blog](../sources/nvidia-cosmos3-edge-post-training-blog.md)). Praxis-1 has fewer active parameters per token (about 2.8B) but holds 27B of routed weights ([README](../sources/praxis-1-oss-github.md)).

## Cosmos 3 Edge measured independently (2026-09)

A community SO-101 deployment ([repo](../sources/so101-cosmos-edge-thor-hil.md)) reproduces NVIDIA's ~1.5 s per chunk. Following NVIDIA's documented setup, it measured **4.3 s**. Two fixes bring it down to ~1.5 s:
- **cuDNN ≥ 9.22.** torch 2.10 ships 9.15, so attention falls back to a path about 5× slower. flash-attn has no aarch64 build, and NATTEN's fused kernels don't target **sm_110**. A later `uv sync` silently reverts the upgrade.
- **Pointing Triton at JetPack's CUDA 13 `ptxas`.** The bundled one rejects `sm_110a`. This replaces the `TORCHDYNAMO_DISABLE=1` workaround and makes `torch.compile` usable on Thor.

**First measured power for a world-action model on this board:** while computing a chunk, the board draws **100–139 W at input (VIN)** and **50–68 W on the GPU rail**, with the GPU 97–98% busy. Idle draw is about 30 W. The server uses about 24 GB of unified memory.

## Compiled LeRobot policies on Thor (2026-11)

With [ExecuTorch](executorch.md)-TensorRT, the policy call per action chunk on an AGX Thor dev kit is **ACT 3.9 ms, SmolVLA 29.6 ms, GR00T 1.7 59.7 ms, π0.5 80.5 ms**; eager PyTorch takes 9.9, 165.1, 94.3 and 218.9 ms ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md); method in the [benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)). Compiled memory is 0.4–5.6 GB against 1.8–7.4 GB eager.

This is the first GR00T **1.7** latency on Thor in the wiki. It is not comparable one-to-one with the N1.6 docs figure above (92 ms with only the action head compiled): the model version, the checkpoint (fine-tuned on SO-101, 16-action chunks) and the measurement boundary all differ. Thor has **20 streaming multiprocessors**, which bounds how many policies can get a dedicated share of the GPU.

## The Jetson AI Lab model catalogue on Thor (2026-12-22)

NVIDIA's [models catalogue](../sources/jetson-ai-lab-models-catalogue.md) ticks the **T5000 for 55 of its 58 models** and the **T4000 (64 GB) for 50**. Its serve recipes are written for the AGX Thor (T5000) only. On Thor, vLLM runs from the upstream `vllm/vllm-openai` image, and llama.cpp from `ghcr.io/nvidia-ai-iot/llama_cpp:latest-jetson-thor`. Models offered on the **T5000 only**: Nemotron 3 Super 120B-A12B (NVFP4 *"~60 GB of weights plus KV cache require the 128 GB SKU"*), MiniMax M2.7 (229B / 10B active, GGUF), Qwen3.8 Flash Next (125B MoE), and **Praxis-1**. Praxis-1 is *"about 1.4 s per call"* (about 900 ms at video guidance 1.0) with JetPack 7.2.1. FLUX 3 Action also has a Thor guide through LeRobot, with no latency. Vendor output tok/s on AGX Thor (vLLM, 2K in / 128 out, one request) range from 8.1 (Qwen3.5 27B) to 110 (Qwen3.5 0.8B). No power mode or JetPack version is given for them.

## Related
- [JetPack SDK](jetpack.md), [Jetson Linux](jetson-linux.md) — software stack.
- [Jetson Orin Nano](jetson-orin-nano.md) — the wiki's prior-generation Jetson reference.
- [NVIDIA Isaac Sim](nvidia-isaac-sim.md), [NVIDIA Isaac Lab](nvidia-isaac-lab.md) — workstation-side counterparts.
- [NVIDIA GR00T](nvidia-groot.md) — primary VLA family deployed on Thor.
- [NVIDIA Brev](nvidia-brev.md) — common cloud step for fine-tuning before deploying to Thor.
- [NVIDIA DGX Spark](dgx-spark.md) — paired training-side hardware.

## Open questions
- T5000 / T4000 module pricing through distribution.
- ~~Real measured throughput for GR00T on Thor (latency)~~ — answered 2026-07-08 (N1.6: 10.9 Hz official TRT / 22–24 Hz community; see above). **N1.7** on Thor: 59.7 ms per chunk compiled end to end ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md), 2026-11-24), or 39.9 ms with mixed NVFP4 ([Jetson AI Lab](../sources/jetson-ai-lab-groot-n17-on-thor.md)). Still open: concurrent-model count. Power draw during inference was measured for Cosmos 3 Edge in 2026-09: 100–139 W board input while computing ([repo](../sources/so101-cosmos-edge-thor-hil.md)). There is still no GR00T power figure.
- JetPack 7.1 timeline (referenced in NVIDIA developer forums; not yet released).
- Per-MIG-instance performance envelope — JetPack 7 primary sources publish single-Thor numbers only.
- Whether subsequent Jetson generations will add RT cores or whether NVIDIA's strategy is permanent: simulate-off-Jetson, deploy-on-Jetson.

## Mentioned in
- [LG to unveil its next-gen humanoid, built on Isaac GR00T (LG Corp., 2026-08-14)](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md) — Thor as onboard compute of LG's planned bipedal humanoid (bipedal CLOiD).
- [Robots take on the heavy lifting (NVIDIA blog, GTC D.C. 2026)](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) — IGX Thor SoC IEC 61508 conformity certificate (TÜV Rheinland, no SIL stated); Caterpillar adopting Thor.
- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — 55 of 58 catalogue models ticked for T5000; vendor tok/s on AGX Thor; Praxis-1 at ~1.4 s per call.
- [Isaac GR00T 1.7 on Jetson Thor (Jetson AI Lab)](../sources/jetson-ai-lab-groot-n17-on-thor.md) — GR00T N1.7 at 25.1 Hz with mixed NVFP4.
- [TensorRT Edge-LLM MLPerf Edge Agentic blog](../sources/nvidia-tensorrt-edge-llm-mlperf-edge-agentic-blog.md) — Qwen3.6-27B at 52.33 tokens/s.
- [Open d1](../sources/liquid-ai-open-d1-models.md) — d1-3B latency on Thor, AGX Orin and Orin Nano.
- [Cosmos3-Edge SO-101 on Thor (HIL repo)](../sources/so101-cosmos-edge-thor-hil.md) — an independent Cosmos 3 Edge measurement: 4.3 s → ~1.5 s per chunk via cuDNN 9.26 and the JetPack `ptxas` for `torch.compile`; 100–139 W board input under load.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — four compiled LeRobot policies on Thor, including GR00T 1.7 at 59.7 ms per chunk; 20 SMs for green contexts.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — benchmark method; Thor is also the board that trained and exported.
- [A Sim-to-Real VLA Pipeline with Seeed reBot Arm and NVIDIA Isaac](../sources/seeed-nvidia-dli-rebot-sim-to-real-course.md) — Thor + AGX Orin on JetPack 7.2 as GR00T TensorRT targets; USB-port and USB-CAN gotchas; Cosmos3-Nano cuBLASLt patch.

> [!note] Curated list — **59** source pages link here; the ones below are those that shaped this page.

- [Jetson Thor vs DGX Spark](../syntheses/platforms/jetson-thor-vs-dgx-spark.md)
- [NVIDIA Jetson Thor product page](../sources/nvidia-jetson-thor-product-page.md)
- [NVIDIA Blackwell-Powered Jetson Thor Now Available — Newsroom](../sources/nvidia-jetson-thor-launch-newsroom.md)
- [Isaac Sim and Isaac Lab on NVIDIA Jetson AGX Thor — RS DesignSpark](../sources/rs-designspark-isaac-sim-on-thor.md)
- [Seeed Embodied AI Hackathon 2025 Recap](../sources/seeed-embodied-ai-hackathon-2025-recap.md) — winning-bot deployment target.
- [JetPack 7.0 for Jetson Thor software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md) — primary source for the JetPack 7 / Jetson Linux 38.2 contents + post-launch 7× generative-AI throughput.
- [AGX Thor Dev Kit — Hardware Layout (User Guide)](../sources/nvidia-jetson-agx-thor-devkit-hardware-layout.md) — primary source for dev-kit IO: Micro-Fit 9–28 V/8 A, USB-C PD Sink 140 W, QSFP28 4×25 Gbps, M.2 Key M 1 TB NVMe, buttons.
- [Jetson Thor Module Carrier Board Spec (SP-12533-001 v1.2)](../sources/nvidia-jetson-thor-carrier-board-spec.md) — authoritative carrier-board spec: USB-C 5 A / Micro-Fit 15 A current split, bundled adapter is USB-C, first-come-first-serve PD, M.2 Key E + CAN + Automation Header + RTC, **no 40-pin / no CSI**.
- [AGX Thor Dev Kit — User Guide (landing/index)](../sources/nvidia-jetson-agx-thor-devkit-user-guide-index.md) — doc-set map: Quick Start, BSP/Docker/CUDA/JetPack SDK setup, Hardware Layout, Supported Hardware, Interim Solutions, Troubleshooting.
- [Jetson Linux Developer Guide — Platform Power and Performance (Jetson Thor, R38.4)](../sources/nvidia-jetson-thor-platform-power-performance.md) — primary source for the T5000/T4000 nvpmodel power modes (70/90/120 W + MAXN), per-mode CPU/GPU caps, and the 168 W system cap vs module TDP distinction.
- [Cutting the Cord (Shaw et al., 2026)](../sources/cutting-the-cord-untethered-xlerobot.md) — frames Thor's 40–130 W as exceeding a low-cost mobile manipulator's power budget (Orin Nano is the fit).
- [Isaac GR00T docs — TensorRT optimization](../sources/isaac-gr00t-tensorrt-deployment-docs.md) — first official GR00T-on-Thor latency (92 ms / 10.9 Hz TensorRT, N1.6).
- [NVIDIA forums — real-time VLA inference on Thor & RTX](../sources/nvidia-forum-thor-realtime-vla-inference.md) — community 22–24 Hz GR00T N1.6 / 23 Hz π0.5 on Thor via custom CUDA kernels.
- [NVIDIA + HF LeRobot partnership blog](../sources/nvidia-hf-lerobot-open-robotics-blog.md) — Thor + Reachy 2 integration for open-humanoid VLA deployment.
- [Post-train Cosmos 3 Edge for on-device robot control](../sources/nvidia-cosmos3-edge-post-training-blog.md) — 1.53 s per 32-action chunk on AGX Thor T5000; ~9 GB BF16 weights; the Triton/sm_110a workaround; the on-Thor policy server.
- [NVIDIA Jetson FAQ pricing](../sources/nvidia-jetson-faq-pricing.md) — the 2026-07 price increase: dev kit $3,499 → $5,499, T5000 $3,499 → $4,999, T4000 $2,499 → $2,999 (1KU).
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md)
- [Agile Robots launches Agile ONE SN (2026-10-21)](../sources/agile-robots-agile-one-sn-launch.md)
- [praxis-1-oss GitHub](../sources/praxis-1-oss-github.md) — SM110 NVFP4 path for a 27B MoE WAM; no Thor latency stated.
- [Praxis-1 launch](../sources/runway-praxis-1-launch.md) — "runs out of the box" on Thor.
