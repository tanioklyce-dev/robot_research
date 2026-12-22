<!-- https://www.jetson-ai-lab.com/tutorials/jetson-agent-skills/ — text extracted from the <main> element, captured 2026-12-22. No publication or "last updated" date on the page; HTTP Last-Modified header at capture: Tue, 22 Dec 2026 01:09:16 GMT (a site build time, not a content date). The skill catalog is a filterable card grid; all 27 cards are in the HTML and are captured here. Links on the page: github.com/NVIDIA-AI-IOT/jetson-device-skills, github.com/NVIDIA-AI-IOT/jetson-bsp-skills, github.com/nvidia/skills, /tutorials/ai-assisted-development-on-jetson/, /tutorials/reachy-mini-jetson-assistant/. -->


 ← Jetson AI Lab
NVIDIA Jetson Agent Skills

# Give your coding agent
Jetson instincts.

Build, optimize, and deploy NVIDIA Jetson applications with AI coding agents
            guided by Jetson Device Skills and Jetson BSP Skills.

 Install Device Skills Browse skill capabilities

 GitHub repositories: Jetson Device Skills ↗ Jetson BSP Skills ↗

 Why skills ↓ Choose the Skills ↓ Skill catalog ↓ NVIDIA catalog ↓ How it works ↓ Install ↓

## From general-purpose agent to Jetson collaborator.

Begin with the AI-assisted development overview →

More than a decade of Jetson engineering knowledge now helps coding agents support
          development on Jetson. Agent Skills organize that foundation into reusable workflows
          and combine it with live context such as JetPack, memory, power mode, and the selected BSP target.

  01
### Inspect
Read the actual module, release, memory, thermals, and services.
  02
### Decide
Match runtimes, packages, and settings to the device in front of you.
  03
### Execute
Use repeatable helpers for serving, benchmarking, video, and BSP work.
  04
### Verify
Measure the result instead of assuming that a change worked.

## Choose the Skills You Need

Most developers should start with Jetson Device Skills. Add Jetson BSP Skills only
            if you customize or flash the Board Support Package.

 A / LIVE DEVICE Application workflows

Recommended for most developers

### Jetson Device Skills

Run on a booted Jetson. Diagnose the system, recover memory, select packages,
              serve and benchmark models, and build accelerated video pipelines.

RUNS ONYour Jetson

BEST FORApplication development

AGENTSCursor · Codex · Claude · OpenClaw
  Install Device Skills →
 B / PRE-FLASH Platform workflows

For custom hardware and production bring-up

### Jetson BSP Skills

Run on a host workstation against a Linux_for_Tegra tree. Configure pinmux,
              PCIe, UPHY, cameras, power, memory, builds, flashing, and validation.

RUNS ONHost workstation

BEST FORPlatform customization

AGENTSCursor · Codex · Claude
  Open BSP repository ↗

## See what each skill adds.

  System  Memory  LLM / Inference  VideoSDK  BSP   2 shown

  01

### jetson-diagnostic  DEVICE

Read-only health snapshot for identity, memory, GPU, thermals, power, storage, and services.

 system  02

### jetson-print-device-info  DEVICE

Report module model, L4T, kernel, operating system, and current power mode.

 system  03

### jetson-memory-audit  DEVICE

Measure DRAM and NvMap use, then verify whether a change reclaimed memory.

 memory  04

### jetson-headless-mode  DEVICE

Plan and apply bounded headless changes that recover GUI and daemon memory.

 memory  05

### jetson-inference-mem-tune  DEVICE

Select a serving stack and tune memory flags for the live Jetson configuration.

 inference  06

### jetson-llm-serve  DEVICE

Launch vLLM or SGLang with compatible images and device-aware settings.

 inference  07

### jetson-llm-benchmark  DEVICE

Benchmark LLM serving with repeatable metrics and structured JSON output.

 inference  08

### jetson-speculative-decoding  DEVICE

Add EAGLE-3 or a draft model when output-token latency is the bottleneck.

 inference  09

### jetson-package  DEVICE

Choose Jetson-compatible containers, runtime images, and Python package sources.

 inference  10

### jetson-video-setup  DEVICE

Install, repair, probe, and verify Video Codec SDK or PyNvVideoCodec.

 video  11

### jetson-video-capability  DEVICE

Resolve codec, profile, chroma, bit-depth, dimensions, and engine support.

 video  12

### jetson-video-recipe  DEVICE

Turn an encoder use case into one validated configuration and command.

 video  13

### jetson-video-benchmark  DEVICE

Measure encode/decode throughput and compare presets or worker capacity.

 video  14

### jetson-video-pipeline  DEVICE

Execute and verify encode, decode, transcode, segmentation, and AV1 workflows.

 video  15

### jetson-quick-start  BSP

Collect core target inputs and dispatch the right BSP setup workflow.

 bsp  16

### jetson-init-target  BSP

Create a target-platform profile and make it the active BSP target.

 bsp  17

### jetson-download-bsp  BSP

Download release-matched BSP, rootfs, sources, toolchain, and guides.

 bsp  18

### jetson-derive-carrier  BSP

Fork reference carrier files and scaffold a custom carrier overlay.

 bsp  19

### jetson-customize-pinmux  BSP

Apply per-pin SFIO, direction, and initial state from pinmux data.

 bsp  20

### jetson-customize-usb  BSP

Enable or disable USB2 and USB3 ports through a device-tree overlay.

 bsp  21

### jetson-customize-pcie  BSP

Configure PCIe controllers, lanes, and link speed for the target.

 bsp  22

### jetson-customize-uphy  BSP

Allocate UPHY lanes across PCIe, USB3, and MGBE.

 bsp  23

### jetson-customize-camera  BSP

Enable MIPI or GMSL camera sensors from in-tree sensor definitions.

 bsp  24

### jetson-customize-nvpmodel  BSP

Add, edit, and select the boot-default nvpmodel power mode.

 bsp  25

### jetson-build-source  BSP

Rebuild device tree, modules, kernel, or the full source workspace.

 bsp  26

### jetson-flash-image  BSP

Flash a promoted BSP image with the appropriate NVIDIA workflow.

 bsp  27

### jetson-validate-image  BSP

Run static BSP checks and on-target validation after flashing.

 bsp

Need the source? Device Skills ↗  ·  BSP Skills ↗

## Install from the NVIDIA Skill Catalog.

Discover and install selected Jetson skills from the official NVIDIA Agent Skills
            catalog. The source repositories remain available when you want the complete collection.

Browse the NVIDIA Skills catalog on GitHub ↗

Open the NVIDIA catalog
 COPY

npx skills@latest add nvidia/skills

Browse without installing
 COPY

npx skills@latest add nvidia/skills --list

Install one skill for Cursor
 COPY

npx skills@latest add nvidia/skills --skill jetson-diagnostic --agent cursor --yes

## Reason broadly. Act with device context.

Skills do not replace the agent or NVIDIA documentation. They connect reasoning
            to verified Jetson procedures and live measurements.

-  01

YOU

### Describe the outcome
Use natural language. Set boundaries and approve material changes.

-  02

CODING AGENT

### Plans and orchestrates
Cursor, Codex, or Claude inspects the project and selects relevant skills.

-  03

JETSON SKILL

### Applies platform procedure
Instructions and helpers gather live facts and execute bounded workflows.

-  04

MEASURED RESULT

### Returns evidence
Review output from the target hardware before deciding what comes next.

## Install once. Use from every project.

Run this on your Jetson. The installer links the complete Device Skills catalog
            into the location your selected coding agent reads.

-  01
 Clone the skills git clone https://github.com/NVIDIA-AI-IOT/jetson-device-skills.git

-  02
 Open the directory cd jetson-device-skills

 03
 Choose a target

  Cursor  Codex  Claude Code  Cursor project  OpenClaw

 RUN ON JETSON · CURSOR COPY ALL STEPS

./install.sh --targets cursor

 RUN ON JETSON · CODEX COPY ALL STEPS

./install.sh --targets codex

 RUN ON JETSON · CLAUDE CODE COPY ALL STEPS

./install.sh --targets claude

 RUN ON JETSON · CURSOR PROJECT COPY ALL STEPS

./install.sh --targets cursor-project --project /path/to/project

 RUN ON JETSON · OPENCLAW COPY ALL STEPS

./install.sh --targets nemoclaw --nemoclaw-sandbox jetson-skills

 Source repository ↗ Restart the agent after installation.

 NEXT STEPS
## Put the skills to work.

  DEVELOPMENT GUIDE Build with AI assistance on Jetson →   PROJECT STORY See how the Reachy Mini assistant was built →

  
