---
title: Jetson Orin Nano
type: entity
created: 2026-05-16
updated: 2026-12-22
sources: 47
tags: [jetson, nvidia, edge-ai, hardware, robotics-compute]
---

# Jetson Orin Nano

NVIDIA's entry-tier edge-AI compute module in the **Jetson Orin** family — Ampere-architecture GPU + ARM Cortex CPU on a small board, designed for robotics, generative AI inference, and embedded vision. The reference platform for the **Jetson Orin Nano Developer Kit** and the underlying compute on multiple wiki-tracked robots (Hiwonder [ROSOrin Pro](rosorin-pro.md), [ROSOrin](rosorin.md), and others).

## Variants

- **Module**: bare SoM (system-on-module) that slots into custom carrier boards. Two production memory tiers: 4 GB (P3767-0004) and 8 GB (P3767-0003). The Developer Kit module with onboard SD card is P3767-0005 ([R36.5 release notes](../sources/nvidia-jetson-linux-r36-5-release-notes.md) §1.1).
- **Developer Kit**: NVIDIA's reference carrier board (**P3768-0000**) for the 8 GB module, with M.2 Key-M NVMe slot, microSD slot, USB-C, USB-A, Gigabit Ethernet, MIPI CSI camera connectors, 12-pin button header (includes FC REC + GND for force-recovery mode), DC barrel jack ([NVIDIA Software Setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)).
- **Sibling on the same carrier**: the P3768-0000 carrier also accepts **Jetson Orin NX** modules (8 GB P3767-0001 / 16 GB P3767-0000) — same flash config (`jetson-orin-nano-devkit.conf`) handles all five SKUs.
- **Custom carrier integrations**: Hiwonder [ROSOrin Pro](rosorin-pro.md) and [ROSOrin](rosorin.md) both ship Orin Nano as one of the compute options ([Hiwonder ROSOrin Pro user manual](../sources/hiwonder-rosorin-pro-user-manual.md)).

## Power modes

R36.5 ships three flash-time power-mode profiles ([R36.5 release notes](../sources/nvidia-jetson-linux-r36-5-release-notes.md) §1.1, [Platform Power and Performance — Orin series](../sources/nvidia-jetson-platform-power-performance-orin.md)):

- **Standard** (`jetson-orin-nano-devkit.conf`): factory-default envelopes (4GB → 10W default; 8GB → 15W default). Cannot enter the 25W or MAXN_SUPER profiles.
- **Super Mode** (`jetson-orin-nano-devkit-super.conf`): unlocks **25 W** and **MAXN_SUPER** (peak 1728 MHz CPU / 1020 MHz GPU / 3199 MHz memory). NVIDIA's performance unlock for Orin Nano.
- **Super + maxn-thermal** (`jetson-orin-nano-devkit-super-maxn.conf`): Super profiles with more conservative thermal settings for sustained MAXN_SUPER workloads — the recommended choice if the application will sit at peak performance for prolonged periods.

> [!warning]
> Super Mode is hardware-locked at **flash time**. A module flashed with the standard config physically cannot reach the 25W or MAXN_SUPER profiles — reflashing with the `-super` variant is the only path to unlock them ([Platform Power and Performance — Orin series](../sources/nvidia-jetson-platform-power-performance-orin.md)).

### 8GB module (P3767-0003) — headline figures

| Mode | Power | CPU max | GPU max | Memory max |
|---|---|---|---|---|
| Standard 15W (default) | 15 W | 1510 MHz / 6 cores | 625 MHz | 2133 MHz |
| Standard 7W | 7 W | 960 MHz / 4 cores | 408 MHz | 2133 MHz |
| Super 15W | 15 W | 1498 MHz / 6 cores | 612 MHz | 2133 MHz |
| Super 25W | 25 W | 1344 MHz / 6 cores | 918 MHz | 3199 MHz |
| **Super MAXN_SUPER** | n/a | **1728 MHz / 6 cores** | **1020 MHz** | **3199 MHz** |

Step from default 15W to Super 25W: **+47% GPU clock, +50% memory clock** (CPU clock drops slightly). Full peak only at MAXN_SUPER.

### Runtime switching

```bash
sudo /usr/sbin/nvpmodel -m <mode-id>   # set
sudo /usr/sbin/nvpmodel -q             # query
```

Mode persists across reboots and SC7. **Mode IDs are not portable across module variants** — always cross-reference per module.

## Measured performance & robotics deployment

- **Module figures (Super):** **67 INT8 TOPS, 102 GB/s memory bandwidth, 7–25 W** ([Cutting the Cord](../sources/cutting-the-cord-untethered-xlerobot.md)) — the first ingested source to pin these numbers.
- **On-edge policy latency** (Orin Nano, MAXN SUPER, FP16, end-to-end camera→action; [same source](../sources/cutting-the-cord-untethered-xlerobot.md)): **ACT 36 ms → 27.8 Hz** (reactive control ✅); **Diffusion Policy 540 ms → 1.8 Hz**; **SmolVLA-450M 714 ms → 1.4 Hz** (diffusion/flow-matching action heads are the bottleneck, *not* the VLM). No thermal throttling after 30 min continuous SmolVLA (max 54.6 °C).
- **First measured onboard-XLeRobot build:** Correll lab's untethered [XLeRobot](xlerobot.md) embeds the Orin Nano Super ($249 at the time; **$399** since NVIDIA's [2026-07 increase](../sources/nvidia-jetson-faq-pricing.md)) with ~60 W of power headroom on a 288 Wh pack — the **validated default** in the [Jetson onboard-compute comparison](../syntheses/platforms/jetson-onboard-compute-xlerobot.md).
- **Containerized LeRobot path:** NVIDIA's archived [Jetson AI Lab LeRobot tutorial](../sources/nvidia-jetson-ai-lab-lerobot.md) lists Orin Nano **8 GB** as a supported (but caveated) target for running the full LeRobot teleop→train→eval loop via the `dustynv/lerobot` [jetson-containers](jetson-containers.md) image — the 8 GB tier is the tight one for onboard ACT training.
- **Compiled policies (2026-11):** with [ExecuTorch](executorch.md)-TensorRT on JetPack 7.2.1, the policy call takes **ACT 26 ms, SmolVLA 120 ms, GR00T 1.7 215 ms, π0.5 467 ms** per action chunk, in 0.4 / 1.1 / 5.3 / 5.5 GB. Eager PyTorch takes 48 ms and 765 ms for the first two and runs out of memory on the last two ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md); method in the [benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)). So SmolVLA's ~1.4 Hz above is an eager-mode figure, not a limit of the board: compiled, the same model returns a 50-action chunk about 8 times a second. These are policy-call times, not the camera-to-action times of Cutting the Cord, and no task-success rate accompanies them.
- **GPU partitioning:** the Orin Nano has **8 streaming multiprocessors**, so CUDA green contexts can split it only a few ways ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)).
- **NVIDIA's model catalogue (vendor, 2026-12-22):** the [Jetson AI Lab catalogue](../sources/jetson-ai-lab-models-catalogue.md) ticks Orin Nano 8GB for **25 of 58 models**. Twelve of those ticks come from one-shot `ollama run` commands that are the same for every board, including Llama 3.1 70B and Gemma 3 27B, so a tick is not a fit claim. The vendor's Orin Nano speeds are **llama.cpp only**, in output tok/s at 2K in / 128 out with one request: **Gemma 4 E2B 21.3**, Nemotron3 Nano 4B 12.7, Qwen3 4B 12.4, Qwen3.5 4B 10.2, Gemma 4 E4B 9.5, Qwen3 8B 7.3, Nemotron Nano 9B v2 3.7 and Qwen3.5 9B 3.5. With MTP speculative decoding on SPEED-Bench, E2B reaches 43.4, E4B 25.7 and Qwen3.5 4B 21.6. No power mode is given. Stated memory for small models is 4–8 GB (for example Gemma 4 E2B "8GB RAM" and Nemotron 3.5 Bolt E4B ~4 GB), without context length. Cosmos Reason 2 pages call llama.cpp *"Recommended for Orin Nano"*.

## Software stack

- **OS / BSP**: [Jetson Linux](jetson-linux.md) — currently the R36.5 line (Ubuntu 22.04 + kernel 5.15 + UEFI + OP-TEE) for Orin-class modules ([Jetson Linux R36.5](../sources/nvidia-jetson-linux-r36-5-release.md)).
- **SDK**: [JetPack](jetpack.md) — bundles Jetson Linux + CUDA + cuDNN + TensorRT + DeepStream + VPI on top. Current production release **JetPack 6.2.2** as of mid-2025 ([JetPack 6.2.2 release page](../sources/nvidia-jetpack-6-2-2-release.md)).
  - **Corrected 2026-08-16**: superseded. **[JetPack 7.2](../sources/nvidia-jetpack-7-2-release.md)** (Jetson Linux r39.2, **2026-06-02**) brought the Orin family onto JetPack 7 — Ubuntu 24.04 / kernel 6.8 / **CUDA 13.2.1** / TensorRT 10.16.2 — with **7.2.1** on 2026-08-12. **Caveats**: Isaac ROS was listed *"Coming soon"* on 7.2 — **it shipped: 4.6.0 (2026-08-18) added JetPack 7.2 and Jetson Orin; 5.0.0 (2026-09-21) moved to ROS 2 Lyrical, and NVIDIA's 5.0 announcement names Orin Nano as the entry point** ([release notes](../sources/isaac-ros-release-notes-and-platforms.md), [5.0 blog](../sources/nvidia-isaac-ros-5-0-blog.md)) — and NVIDIA ships an **`overlay_pcie.tbz2`** fix for *"an intermittent boot issue… on some Jetson Orin Nano and Orin NX modules during power cycles or reboots"* — worth applying on any robot that power-cycles.
- **TensorRT 11 is not in JetPack.** Torch-TensorRT 2.15 needs TensorRT 11.4 and JetPack 7.2 ships TensorRT 10, so the [ExecuTorch](executorch.md)-TensorRT install downloads its own copy, about 2.6 GB ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)).
- **No eMMC**: the Orin Nano module has no onboard mass storage. Booting requires microSD or NVMe; on the Dev Kit the M.2 slot is the recommended path. NVMe boot requires a sufficiently new QSPI bootloader — pre-mid-2023 Dev Kits need a bootloader update before NVMe is bootable ([Jetson Orin Nano flash howto](../syntheses/projects/jetson-orin-nano-flash-howto.md)).

## Setup paths

- **microSD image**: NVIDIA published an SD card image on the JetPack 6 line (6.2.1 / Jetson Linux 36.4.4 base, apt-upgradable to 6.2.2) — flash with Etcher or `dd`, insert, boot. **From JetPack 7.2 this no longer exists**: a unified **ISO written to a USB stick** installs Jetson Linux onto microSD or NVMe, and NVIDIA explicitly warns not to write the ISO to a microSD card. See [flash howto](../syntheses/projects/jetson-orin-nano-flash-howto.md).
- **SDK Manager** flashing from a Linux x86_64 host with the kit in force-recovery mode (short FC REC + GND on the 12-pin header, plug in DC power, connect USB-C) — NVIDIA's official host OS is **Ubuntu 20.04** for this workflow ([NVIDIA Software Setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)).
- **Command-line flash** with `l4t_initrd_flash.sh` from the BSP — supports NVMe target directly. See [Jetson Orin Nano flash howto](../syntheses/projects/jetson-orin-nano-flash-howto.md) for the full command.

> [!warning] L4T R39.2.1: USB networking from a Mac fails (known defect, 2026-08)
> On **L4T R39.2.1** (`nvidia-l4t-usb-service` 39.2.1-20260806224157), the USB device-mode setup script hardcodes `usb0` for both RNDIS and NCM. The NCM interface that macOS uses is left DOWN and outside the `l4tbr0` bridge. **A Mac sees "Linux for Tegra" but gets no IPv4 address, so there's no SSH.** NVIDIA's workaround, [jetson-usb-network-recovery](../sources/jetson-usb-network-recovery-github.md), runs from the Mac over the serial console and can install a self-disabling systemd drop-in. Ethernet or Wi-Fi avoids the problem. Windows (RNDIS) is plausibly unaffected but not tested. The workaround is validated on **one Orin Nano dev kit only**. NVIDIA's own [Codex walkthrough](../sources/jetson-ai-lab-ai-assisted-development.md) hit this defect.

## Updates

In-place updates use apt against NVIDIA's L4T Debian repository: `apt update && apt upgrade` for point releases; edit `/etc/apt/sources.list.d/nvidia-l4t-apt-source.list` then `apt dist-upgrade` for minor releases. The `nvidia-l4t-bootloader` package carries QSPI bootloader payloads. **Crossing major versions (e.g. 35.x → 36.x) is NOT supported via apt — full reflash required** ([R36.5 update mechanism](../sources/nvidia-jetson-linux-r36-5-update-mechanism.md)).

## Robotics use cases in the wiki

- [Hiwonder ROSOrin Pro](rosorin-pro.md) — 6-DOF arm + mobile-base humanoid arm kit; Orin Nano is one of four supported compute options ([Hiwonder ROSOrin Pro user manual](../sources/hiwonder-rosorin-pro-user-manual.md)).
- [Hiwonder ROSOrin](rosorin.md) — base mobile-platform variant with the same compute-option matrix.
- See [Robot platforms comparison](../syntheses/platforms/robot-platforms-comparison.md) and [Humanoid platforms survey](../syntheses/platforms/humanoid-platforms-survey.md) for where Orin Nano sits in the broader compute landscape.
- [XLeRobot on Orin Nano 8 GB — model stack](../syntheses/projects/xlerobot-orin-nano-model-stack.md) — what to run on this board for speech, planning, navigation and manipulation. The measured Gemma-4-E2B (2.7 GB) doesn't fit comfortably beside navigation in 8 GB, so the planner goes to a Spark.

## Open questions

- ~~Exact module-level performance figures (TOPS, GPU clock, memory bandwidth) are not in any currently-ingested source.~~ **Resolved** for the Super tier: **67 INT8 TOPS / 102 GB/s / 7–25 W** ([Cutting the Cord](../sources/cutting-the-cord-untethered-xlerobot.md)). An NVIDIA datasheet ingest would still add per-mode TOPS.
- VPI 3.2 in JetPack 6.2.2 ships a native [AprilTags](../concepts/robotics/apriltags.md) detector/pose-estimator — Orin Nano performance vs CPU `apriltag` library and Coral TPU would be a useful comparison.

## Mentioned in

> [!note] Curated list — **48** source pages link here; the ones below are those that shaped this page.

- [Jetson AI Lab models catalogue (2026-12-22)](../sources/jetson-ai-lab-models-catalogue.md) — 25 models ticked for Orin Nano 8GB, many via identical Ollama snippets; vendor llama.cpp tok/s for eight small models.
- [jetson-usb-network-recovery (GitHub)](../sources/jetson-usb-network-recovery-github.md) — the R39.2.1 USB-networking defect: hardcoded `usb0`, NCM left out of `l4tbr0`; workaround validated on one dev kit.
- [AI-assisted development on Jetson (Jetson AI Lab)](../sources/jetson-ai-lab-ai-assisted-development.md) — NVIDIA's Codex-on-Orin-Nano walkthrough: seven setup prompts and a Gemma 4 E2B boot-to-kiosk VLM demo.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — compiled ACT / SmolVLA / π0.5 / GR00T 1.7 on this board; π0.5 and GR00T fit in 8 GB; needs JetPack 7.2 and a side-installed TensorRT 11.4.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — the method and accuracy table behind those numbers; the out-of-memory cells are from a pre-release run.
- [Cutting the Cord (Shaw et al., 2026)](../sources/cutting-the-cord-untethered-xlerobot.md) — measured onboard-XLeRobot build + 67-TOPS / on-edge-VLA-latency numbers.
- [alfredang/lerobot — ChatGPT LeKiwi](../sources/alfredang-lerobot-lekiwi-chatgpt.md) — an Orin Nano 8 GB mounted onboard a LeKiwi, replacing the RPi; runs LeRobot + ROS 2 SLAM + a GPT-4o loop.
- [NVIDIA Jetson AI Lab — HuggingFace LeRobot (archived)](../sources/nvidia-jetson-ai-lab-lerobot.md) — Orin Nano 8 GB as a containerized LeRobot target.
- [Jetson onboard compute for XLeRobot](../syntheses/platforms/jetson-onboard-compute-xlerobot.md) — Orin Nano vs AGX Orin vs Thor.
- [Jetson Orin Nano flash howto](../syntheses/projects/jetson-orin-nano-flash-howto.md)
- [LeWM on ROSOrin Pro feasibility](../syntheses/projects/lewm-on-rosorin-pro-feasibility.md)
- [Taking Flight with Dialogue (Lim et al. 2025)](../sources/taking-flight-with-dialogue-px4-drone-agent.md) — onboard companion computer for a PX4 drone running local LLM+VLM agents via Ollama.
- [ROSOrin Pro Lego pick-and-place](../syntheses/projects/rosorin-pro-lego-pick-place.md)
- [Robot platforms comparison](../syntheses/platforms/robot-platforms-comparison.md)
- [LLM-agent architecture across stacks](../syntheses/agents/llm-agent-architecture-across-stacks.md)
- [Hiwonder ROSOrin Pro user manual](../sources/hiwonder-rosorin-pro-user-manual.md)
- [Hiwonder ROSOrin docs](../sources/hiwonder-rosorin-docs.md)
- [NVIDIA Jetson Orin Nano Dev Kit software setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)
- [JetPack 6.2.2 release](../sources/nvidia-jetpack-6-2-2-release.md)
- [Jetson Linux R36.5 release](../sources/nvidia-jetson-linux-r36-5-release.md)
- [Jetson Linux R36.5 release notes (PDF)](../sources/nvidia-jetson-linux-r36-5-release-notes.md)
- [Jetson Linux R36.5 update mechanism](../sources/nvidia-jetson-linux-r36-5-update-mechanism.md)
- [Platform Power and Performance — Orin series](../sources/nvidia-jetson-platform-power-performance-orin.md)
- [Gemma 4 E2B model card + LiteRT benchmarks](../sources/gemma-4-e2b-model-card.md) — **First measured LLM throughput for this board in the wiki**: [Gemma 4](gemma4.md) E2B under LiteRT-LM — CPU 109 prefill / **12.2 decode** tok/s, 9.4 s TTFT, 3681 MB; **GPU 1,142 prefill / 24.2 decode**, **0.9 s TTFT**, 2739 MB. The ~10× prefill and ~9× TTFT gap between backends on the same board is the sizing lesson.
- [Gemma 4 Powers Open Duck Mini (explainx.ai)](../sources/explainx-gemma-4-open-duck-mini.md) — One of the two boards in Google's I/O 2026 [Open Duck Mini](open-duck-mini.md) demo, running Gemma 4 E2B on-device alongside a Raspberry Pi 5.
- [RK3588 Architecture Deep Dive (Turing Pi)](../sources/turingpi-rk3588-architecture-deep-dive.md) — the ARM-SBC comparator: an RK3588's **measured ~21.5 GB/s** STREAM against this module's 102 GB/s spec is the clearest bandwidth ratio in the wiki for why LLM decode and policy latency differ by tier; see [heterogeneous edge SoCs](../concepts/robotics/heterogeneous-edge-soc.md)
- [NVIDIA Jetson FAQ pricing](../sources/nvidia-jetson-faq-pricing.md) — 2026-07 price increase: Super dev kit $249 → $399; 8 GB / 4 GB modules $399 / $349 at 1KU.
