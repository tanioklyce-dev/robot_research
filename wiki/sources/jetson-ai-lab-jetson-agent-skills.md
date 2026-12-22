---
title: "NVIDIA Jetson Agent Skills (Jetson AI Lab tutorial)"
type: source
url: https://www.jetson-ai-lab.com/tutorials/jetson-agent-skills/
fetch_url: https://www.jetson-ai-lab.com/tutorials/jetson-agent-skills/
local_path: raw/2026-12-22-jetson-ai-lab-jetson-agent-skills.md
sha256: d169a3c76740b26a4864387df83e284af4311578589439d60ee31dd775624162
author: NVIDIA (Jetson AI Lab)
published: "Unknown (undated page; HTTP Last-Modified 2026-12-22, a site build time; retrieved 2026-12-22)"
ingested: 2026-12-22
format: "vendor tutorial page: text extracted from <main>, all 27 catalog cards captured"
tags: [nvidia, jetson, agent-skills, jetson-device-skills, jetson-bsp-skills, coding-agents, claude-code, cursor, codex, openclaw, nemoclaw, video-codec-sdk, bsp, vendor-source]
---

# NVIDIA Jetson Agent Skills (Jetson AI Lab tutorial)

## Summary

NVIDIA's Jetson AI Lab landing page for its two **[agent-skill](../concepts/agents/agent-skills.md)** catalogs for Jetson, headlined *"Give your coding agent Jetson instincts."* It splits them by where they run:
- **[Jetson Device Skills](../entities/jetson-device-skills.md)** run on a **booted Jetson** for application work. The page recommends them *"for most developers."*
- **Jetson BSP Skills** run on a **host workstation against a `Linux_for_Tegra` tree** for board-support-package customization, flashing and validation. It calls them *"for custom hardware and production bring-up."*

The page lists **27 skills: 14 device skills and 13 BSP skills**. The [GitHub source page](jetson-device-skills-github.md) ingested on 2026-07-16 had eight device skills. The additions are `jetson-print-device-info` and a group of five **video** skills (Video Codec SDK / PyNvVideoCodec). The page also adds a second install route, the **NVIDIA Agent Skills catalog** (`github.com/nvidia/skills`, installed with `npx skills@latest`), and an **OpenClaw** install target that goes through a **NemoClaw sandbox**. It is the companion to the [AI-assisted development tutorial](jetson-ai-lab-ai-assisted-development.md), and each page links to the other.

The page names **no JetPack, L4T or board version and no memory requirement**. It shows no date.

## Key claims

**Positioning**
- *"More than a decade of Jetson engineering knowledge now helps coding agents support development on Jetson. Agent Skills organize that foundation into reusable workflows and combine it with live context such as JetPack, memory, power mode, and the selected BSP target."*
- The loop is **Inspect → Decide → Execute → Verify**. Verify means *"Measure the result instead of assuming that a change worked."*
- *"Skills do not replace the agent or NVIDIA documentation. They connect reasoning to verified Jetson procedures and live measurements."* The workflow has four parts. The user describes the outcome, *"set[s] boundaries and approve[s] material changes"*. The agent (*"Cursor, Codex, or Claude"*) selects skills. The skill *"gather[s] live facts and execute[s] bounded workflows"*. The result is evidence from the target hardware, reviewed before the next step.

**Which catalog for which job**
| | Device Skills | BSP Skills |
|---|---|---|
| Runs on | *"Your Jetson"* (booted) | *"Host workstation"*, against a `Linux_for_Tegra` tree |
| Best for | Application development | Platform customization |
| Agents listed | Cursor · Codex · Claude · OpenClaw | Cursor · Codex · Claude |
| Repository | `NVIDIA-AI-IOT/jetson-device-skills` | `NVIDIA-AI-IOT/jetson-bsp-skills` |

**Device skills (14), as the page describes them**
- *System:* `jetson-diagnostic`, a *"read-only health snapshot"* covering identity, memory, GPU, thermals, power, storage and services. `jetson-print-device-info` reports the module model, L4T, kernel, OS and current power mode.
- *Memory:* `jetson-memory-audit` measures DRAM and NvMap use, then *"verif[ies] whether a change reclaimed memory"*. `jetson-headless-mode` *"plan[s] and appl[ies] bounded headless changes that recover GUI and daemon memory."*
- *LLM / inference:*
  - `jetson-inference-mem-tune` selects a serving stack and tunes memory flags.
  - `jetson-llm-serve` launches **vLLM or SGLang** *"with compatible images and device-aware settings"*.
  - `jetson-llm-benchmark` produces *"repeatable metrics and structured JSON output"*.
  - `jetson-speculative-decoding` adds **EAGLE-3** or a draft model *"when output-token latency is the bottleneck"*.
  - `jetson-package` picks Jetson-compatible containers, runtime images and Python package sources.
- *Video (new since the 2026-07 capture):*
  - `jetson-video-setup` installs, repairs, probes and verifies the **Video Codec SDK or PyNvVideoCodec**.
  - `jetson-video-capability` resolves codec, profile, chroma, bit depth, dimensions and engine support.
  - `jetson-video-recipe` turns an encoder use case into *"one validated configuration and command"*.
  - `jetson-video-benchmark` measures encode/decode throughput.
  - `jetson-video-pipeline` runs encode, decode, transcode, segmentation and **AV1** workflows.

**BSP skills (13)**
- `jetson-quick-start` collects target inputs and dispatches the setup workflow.
- `jetson-init-target` creates a target-platform profile.
- `jetson-download-bsp` fetches the *"release-matched BSP, rootfs, sources, toolchain, and guides."*
- `jetson-derive-carrier` forks reference carrier files and scaffolds a custom carrier overlay.
- The customization skills are `jetson-customize-pinmux` (per-pin SFIO, direction, initial state), `-usb` (USB2/USB3 ports through a device-tree overlay), `-pcie` (controllers, lanes, link speed), `-uphy` (lane allocation across PCIe, USB3 and MGBE), `-camera` (MIPI or GMSL sensors *"from in-tree sensor definitions"*) and `-nvpmodel` (boot-default power mode).
- `jetson-build-source` rebuilds the device tree, modules, kernel or the full workspace.
- `jetson-flash-image` flashes *"a promoted BSP image with the appropriate NVIDIA workflow."*
- `jetson-validate-image` runs static checks and on-target validation after flashing.

**Install routes**
- **The NVIDIA Agent Skills catalog** (`github.com/nvidia/skills`): `npx skills@latest add nvidia/skills`, with `--list` to browse without installing. One skill for one agent: `npx skills@latest add nvidia/skills --skill jetson-diagnostic --agent cursor --yes`. *"The source repositories remain available when you want the complete collection."*
- **From the repository, run on the Jetson:** `git clone https://github.com/NVIDIA-AI-IOT/jetson-device-skills.git`, then `./install.sh --targets <t>`. The installer *"links the complete Device Skills catalog into the location your selected coding agent reads."* The targets are:
  - `cursor`
  - `codex`
  - `claude` (Claude Code)
  - `cursor-project --project /path/to/project`
  - for OpenClaw, `nemoclaw --nemoclaw-sandbox jetson-skills`
- *"Restart the agent after installation."*
- The OpenClaw install goes through a [NemoClaw](../entities/nemoclaw.md) sandbox target, not a plain skills directory. The page does not say what that sandbox restricts.

**Security-relevant practice, as the page states it**
- The device skills are installed on the Jetson for an agent running there. Several of them change the system: `jetson-headless-mode` applies changes to services, and `jetson-video-setup` installs and repairs SDKs. The BSP skills build and **flash images**. The page's stated control is that the user *"set[s] boundaries and approve[s] material changes."* It does not say how a skill limits what it does. *"Bounded"* is the page's own word.
- The quick install uses `npx skills@latest` with `--yes`. That fetches the latest installer package from npm at run time and skips its confirmation prompt. The page does not pin a version.

## Entities mentioned
- [Jetson Device Skills](../entities/jetson-device-skills.md): the 14 device skills and the installer.
- **Jetson BSP Skills** (`NVIDIA-AI-IOT/jetson-bsp-skills`): no wiki page. It is noted on the Device Skills page.
- [Jetson Linux (L4T)](../entities/jetson-linux.md): the `Linux_for_Tegra` tree the BSP skills work against.
- [OpenClaw](../entities/openclaw.md) and [NemoClaw](../entities/nemoclaw.md): the fifth install target.
- Cursor, Codex and Claude Code are the coding agents named. The wiki has no entity pages for these tools ([Anthropic](../entities/anthropic.md) is the maker of Claude Code).
- [Reachy Mini](../entities/reachy-mini.md): the "next steps" link points to a Jetson AI Lab story on a Reachy Mini assistant. That tutorial was not read.

## Concepts touched
- [Agent skills](../concepts/agents/agent-skills.md): a vendor catalog now split by **where the skill runs** (live device vs host-side BSP tree), plus a cross-vendor catalog and an npm installer.
- [Robot security](../concepts/robotics/robot-security.md): coding agents applying system changes and flashing images on embedded targets.

## Open questions
- **What do the video skills support on each module?** The page lists capabilities but no supported boards, codecs or JetPack releases. Thor and Orin differ in video engines, and the page says nothing on that.
- **Are the BSP skills tied to one Jetson Linux release?** `jetson-download-bsp` says *"release-matched"* without naming a release.
- **How does the NemoClaw sandbox target work?** What does `--nemoclaw-sandbox jetson-skills` grant the skills' helper scripts on the device?
- **What does the `nvidia/skills` catalog contain for Jetson?** The page says *"selected Jetson skills."* The [Isaac ROS 5.0 release](nvidia-isaac-ros-5-0-blog.md) also points to it ("Physical AI").
