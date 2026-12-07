---
title: JetPack SDK
type: entity
created: 2026-05-16
updated: 2026-12-06
sources: 22
tags: [nvidia, jetson, jetpack, sdk, cuda, tensorrt, jetpack-7, jetson-thor, mig, sbsa]
---

# JetPack SDK

NVIDIA's **bundled software stack** for Jetson products — operating system image, AI/CV libraries, code samples, and developer tools shipped together as a versioned release. The supported way to put a working software environment on a [Jetson Orin Nano](jetson-orin-nano.md), AGX Orin, or Orin NX.

## What it bundles

A JetPack release is fundamentally three layers stacked together ([JetPack docs index](../sources/nvidia-jetpack-docs-index.md)):

1. **[Jetson Linux](jetson-linux.md) (L4T)** — the OS image: Ubuntu rootfs + Linux kernel + UEFI bootloader + OP-TEE + NVIDIA drivers.
2. **CUDA stack** — CUDA toolkit, cuDNN, TensorRT.
3. **Application-layer libraries** — VPI (vision), DeepStream (video analytics), DLA, multimedia.

Plus code samples, the `nvidia-jetpack` debian metapackage, and documentation.

## Current production release — JetPack 6.2.2

As of mid-2025, **JetPack 6.2.2** is the latest production release of the JetPack 6 line ([JetPack 6.2.2 release page](../sources/nvidia-jetpack-6-2-2-release.md)):

| Component | Version |
|---|---|
| Jetson Linux | 36.5 (kernel 5.15, Ubuntu 22.04 rootfs) |
| CUDA | 12.6.10 |
| cuDNN | 9.3.0 |
| TensorRT | 10.3.0 |
| DeepStream | 7.1 |
| VPI | 3.2 |
| DLA | 3.14 |

> [!note]
> The [JetPack docs index](../sources/nvidia-jetpack-docs-index.md) still references **6.2.1** (last updated 2025-06-26). The developer-site release page lists **6.2.2** as current. Docs lag the dev site.

### Notable new features in 6.2.2 vs prior 6.x

- **AprilTag Detector and Pose Estimator** in VPI — NVIDIA's first-party, GPU/PVA-accelerated [AprilTags](../concepts/robotics/apriltags.md) pipeline.
- Dynamic Remap; Recursive Gaussian Filter.
- PVA backend speedups (claimed up to 5×).
- Hardware Security Module (HSM) support for boot-image signing.

## Install paths

- **SD card image** (Orin Nano): NVIDIA publishes a JetPack 6.2.1 / Jetson Linux 36.4.4 SD image; users apt-upgrade to 6.2.2 after first boot.
- **NVIDIA SDK Manager** on a Linux x86_64 host — flashes OS + installs SDK components over USB-C with the target in force-recovery mode. Host OS officially **Ubuntu 20.04** for the Orin Nano workflow ([NVIDIA Software Setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)).
- **Debian package**: on a running Jetson, `sudo apt install nvidia-jetpack` pulls the SDK on top of an existing Jetson Linux install.

## Update mechanism

Within a JetPack 6.x line, updates flow through apt against NVIDIA's L4T Debian repo. Point releases use `apt upgrade`; minor releases require editing `/etc/apt/sources.list.d/nvidia-l4t-apt-source.list` then `apt dist-upgrade`. **Crossing major versions (5 → 6) is not supported via apt — full reflash required** ([R36.5 update mechanism](../sources/nvidia-jetson-linux-r36-5-update-mechanism.md)).

## Supported hardware

- Jetson AGX Orin (modules + Developer Kit).
- Jetson Orin NX (modules).
- [Jetson Orin Nano](jetson-orin-nano.md) (modules + Developer Kit).

Jetson Xavier-class hardware is on the older JetPack 5.x / L4T 35.x track and not supported by JetPack 6.

## JetPack 7 — Thor track

The Blackwell-generation [Jetson Thor](jetson-thor.md) (T5000, T4000) is on a **separate JetPack 7.0 line**, not JetPack 6. Orin-class modules remain on the JetPack 6.x track for compatibility — JetPack 6 and JetPack 7 are parallel, not sequential.

## JetPack 7.2 — the Orin merge (primary source ingested)

**[JetPack 7.2 with Jetson Linux 39.2](../sources/nvidia-jetpack-7-2-release.md), 2026-06-02**: *"Adds support for the Jetson Orin product family within JetPack 7 releases."* The 6/7 split ends here — AGX Orin, Orin NX and Orin Nano join Thor on **Ubuntu 24.04 / kernel 6.8 / CUDA 13.2.1 / TensorRT 10.16.2**, with a **unified ISO installer** for both Orin and Thor developer kits. **7.2.1** followed 2026-08-12 (live-web).

| | JetPack 6.2.2 | **JetPack 7.2** |
|---|---|---|
| Jetson Linux | 36.5 | **39.2** |
| Ubuntu / kernel | 22.04 / 5.15 | **24.04 / 6.8** |
| CUDA | 12.6 | **13.2.1** |
| TensorRT | 10.3 | **10.16.2** |
| VPI | 3.2 | **4.1.3** |
| DeepStream | 7.1 | **9.1** |
| **Isaac ROS** | supported | **"Coming soon"** |

> [!note] Resolved 2026-09-27 — Isaac ROS shipped on JetPack 7.2, for Orin too
> **Isaac ROS 4.6.0 (2026-08-18) added JetPack 7.2 and re-added Jetson Orin**; **5.0.0 (2026-09-21)** is on 7.2 with ROS 2 Lyrical ([release notes](../sources/isaac-ros-release-notes-and-platforms.md)). "Coming soon" was a schedule note after all. The callout below is kept as written; its "generational break" reading was wrong.

> [!warning] *(Superseded)* The robotics catch: Isaac ROS is not on JetPack 7.2 — and for Orin it is worse than "yet"
> NVIDIA's own SDK table lists **Isaac ROS as "Coming soon"** and **Jetson Platform Services as N/A**. For a ROS robot that makes JetPack 6 / L4T 36.x the branch you stay on, regardless of the toolchain unification.
>
> **Sharpened 2026-08-17 against the Isaac ROS primary.** "Coming soon" reads as a schedule; the [Isaac ROS supported-platform table](../sources/isaac-ros-release-notes-and-platforms.md) shows a generational break. Isaac ROS **4.x** (current **4.5.0**, 2026-07-06) officially supports only **Jetson Thor T5000/T4000 on JetPack 7.1**, x86_64 on Ubuntu 24.04, and DGX Spark — **no Orin on any JetPack**. The last Orin-supporting line is **3.2** (JetPack 6.1/6.2, Ubuntu 22.04, CUDA 12.6, ROS 2 Humble), frozen since early 2025. So staying on JetPack 6 does not keep an Orin current; it keeps it on a line NVIDIA stopped developing. See [Isaac ROS](isaac-ros.md).

Other 7.2 items worth knowing: **AGX Orin 32 GB Super Mode (MAXN_SUPER) rises 200 → 241 TOPS**; **MIG on Thor T5000** as technology preview; **no SD-card image** for the Orin Nano dev kit; native single-command **[NemoClaw](nemoclaw.md)** install; SIPL API v2.0.0 unifying GMSL and CoE camera paths; and an **`overlay_pcie.tbz2`** fix for *"an intermittent boot issue… on some Jetson Orin Nano and Orin NX modules during power cycles or reboots."*

The BSP under 7.2 is **[Jetson Linux 39.2.0](../sources/nvidia-jetson-linux-r39-2-release-notes.md)** (kernel 6.8, Ubuntu 24.04 rootfs, GCC 13.2, tag `jetson_39.2_GA`), whose release notes add three operational facts the 7.2 landing page does not carry:

- **The ISO install preserves the existing power profile — it does not switch a unit to Super Mode** (issue 6279443). Super requires a host flash or SDK Manager. *(This corrects the "ISO defaults to Super Mode" claim recorded here on 2026-08-16 from secondary coverage.)*
- **The QSPI capsule-update prompt during ISO install must be accepted** (`y`), or the install fails on ISO/QSPI incompatibility (issue 6266271).
- **Low-wattage `nvpmodel` profiles can crash on reboot** — Orin NX @ 10 W, Orin Nano @ 7 W, AGX Orin @ 15 W (issue 6236259).

**JetPack 7.2.1** is now named by an NVIDIA primary. The [Holoscan SDK 5.0 install page](../sources/holoscan-sdk-5-0-release-notes.md) lists it as the tested release for AGX Thor, AGX Orin and Orin Nano. Its **release date (2026-08-12) is still secondary-only**, and whether it fixes issue 6236259 (the low-power-mode reboot crash) is unverified. Holoscan SDK 5.0 requires JetPack 7 and does **not** support JetPack 6.

**SIPL v2.0.0 is an ABI break**: JetPack 7.1 UDDF camera drivers must be rebuilt against 7.2 headers. **MIG is Thor T5000 only** — explicitly unsupported on Orin and on Thor T4000.

> [!warning] Correction 2026-08-16 — JetPack 6 and 7 are no longer parallel tracks
> **JetPack 7.2 (Jetson Linux r39.2), released 2026-06-02, brought the whole Orin family onto JetPack 7** — AGX Orin, Orin NX and Orin Nano — on Ubuntu 24.04 / kernel 6.8 / **CUDA 13.2.1**, unifying the toolchain with Thor. The "parallel, not sequential" framing below was accurate when written (2026-05-17) and describes the JetPack 7.0/7.1 period only. **Primary source now ingested** — see the section above. *(This callout originally recorded CUDA 13.0, taken from NVIDIA's landing page; the primary source shows **13.2.1**, with 13.0 referring to Thor's unified Arm-target CUDA install. The headline above was corrected to 13.2.1, and the date from 06-01 to the primary's 06-02, on 2026-11-16.)*


JetPack 7.0 launched alongside Thor on **2025-08-25** ([JetPack 7.0 for Jetson Thor software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md)) with the following bundle:

| Component | Version |
|---|---|
| [Jetson Linux (L4T)](jetson-linux.md) | **38.2** (kernel **6.8**, Ubuntu **24.04 LTS** rootfs) |
| CUDA | **13** |
| cuDNN | **9.12** |
| TensorRT | **10.13** |

Architectural commitments distinguishing JetPack 7 from JetPack 6:

- **SBSA (Server Base System Architecture) alignment** — Thor is positioned as a server-class ARM platform.
- **NVIDIA optimized preemptible real-time kernel** — ships in the release.
- **Multi-Instance GPU (MIG)** — Thor's Blackwell GPU can be partitioned (new on Jetson).
- **CSI-over-Ethernet (CoE)** via Holoscan Sensor Bridge.

Supported AI serving frameworks shipped or documented: **vLLM**, **SGLang**, **MLC**, **llama.cpp**, **Ollama**, **Hugging Face Transformers**. JetPack 7 also enables Thor's NVFP4 (Blackwell 4-bit float) quantization, which underpins the **7× post-launch generative-AI throughput improvement** documented in the [JetPack 7 software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md). Isaac ROS on Thor is on a separate, Thor-compatible release track (specific version not enumerated in the JetPack 7 primary sources).

See [Jetson Thor](jetson-thor.md) for module-side software details.

## Known issue: USB networking on L4T R39.2.1 (2026-08)

The Jetson Linux build in the JetPack 7.2.x line ships `nvidia-l4t-usb-service` **39.2.1-20260806224157**. Its setup script names the USB network interface `usb0` in both the RNDIS and NCM branches. NCM actually comes up under another name and is left out of the `l4tbr0` bridge, so **macOS hosts get no USB IPv4 address** ([jetson-usb-network-recovery](../sources/jetson-usb-network-recovery-github.md)). NVIDIA's response is a Mac-side workaround tool, not a release-note entry the wiki has seen. The tool switches itself off once a package update changes the script. The package's build stamp (2026-08-06) is consistent with the secondary-reported 2026-08-12 date for JetPack 7.2.1, but doesn't confirm it.

## TensorRT 11 arrives outside JetPack (2026-11)

Torch-TensorRT 2.15 needs **TensorRT 11.4**, and JetPack 7.2 ships TensorRT 10. The [ExecuTorch](executorch.md)-TensorRT wheels therefore require JetPack 7.2 or newer for CUDA 13.2 but download their own TensorRT, about 2.6 GB on Arm64, rather than using the bundled one ([PyTorch blog](../sources/pytorch-executorch-tensorrt-robot-policies.md)). The published benchmarks ran on JetPack 7.2.1 ([benchmark README](../sources/lerobot-compiled-policies-jetson-benchmark.md)). So for this route the JetPack version fixes CUDA, not TensorRT.

## Mentioned in
- [Isaac ROS release notes](../sources/isaac-ros-release-notes-and-platforms.md) — Isaac ROS 5.1.0 (2026-11-16) "added support for JetPack 7.2.1", while its supported-platforms table still lists 7.2.

- [jetson-usb-network-recovery (GitHub)](../sources/jetson-usb-network-recovery-github.md) — R39.2.1 USB-service defect and NVIDIA's guarded workaround.
- [AI-assisted development on Jetson (Jetson AI Lab)](../sources/jetson-ai-lab-ai-assisted-development.md) — the setup walkthrough that ran into the R39.2.1 defect.
- [ExecuTorch-TensorRT (PyTorch blog, 2026-11-24)](../sources/pytorch-executorch-tensorrt-robot-policies.md) — JetPack 7.2 is the floor for the ExecuTorch-TensorRT wheels (CUDA 13.2); its bundled TensorRT 10 is bypassed for a pip-installed 11.4.
- [Compiled LeRobot policies on an NVIDIA Jetson](../sources/lerobot-compiled-policies-jetson-benchmark.md) — measured on JetPack 7.2.1 on both an Orin Nano Super and an AGX Thor.
- [Holoscan SDK 5.0 release notes and platform requirements](../sources/holoscan-sdk-5-0-release-notes.md) — first NVIDIA primary to name JetPack 7.2.1 (as Holoscan's tested Jetson release).
- [Jetson Orin Nano flash howto](../syntheses/projects/jetson-orin-nano-flash-howto.md)
- [Jetson Orin Nano](jetson-orin-nano.md)
- [Jetson Linux](jetson-linux.md)
- [NVIDIA](nvidia.md)
- [JetPack 6.2.2 release](../sources/nvidia-jetpack-6-2-2-release.md)
- [JetPack docs index](../sources/nvidia-jetpack-docs-index.md)
- [Jetson Linux R36.5 release](../sources/nvidia-jetson-linux-r36-5-release.md)
- [Jetson Linux R36.5 update mechanism](../sources/nvidia-jetson-linux-r36-5-update-mechanism.md)
- [NVIDIA Jetson Orin Nano Dev Kit software setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)
- [JetPack 7.0 for Jetson Thor software-stack reference](../sources/nvidia-jetpack-7-thor-whitepaper.md) — primary source for JetPack 7 / Jetson Linux 38.2 contents.
- [JetPack 7.2 with Jetson Linux 39.2](../sources/nvidia-jetpack-7-2-release.md) — primary source for the Orin merge, component versions, and the Isaac ROS gap.
