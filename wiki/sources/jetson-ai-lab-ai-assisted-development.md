---
title: "AI-assisted development on NVIDIA Jetson (Jetson AI Lab tutorial)"
type: source
url: https://www.jetson-ai-lab.com/tutorials/ai-assisted-development-on-jetson/
fetch_url: https://www.jetson-ai-lab.com/tutorials/ai-assisted-development-on-jetson/
local_path: raw/2026-12-01-jetson-ai-lab-ai-assisted-development.md
sha256: 8f7a1b0b7bb818ad475eee51193daf134b67b45787c76031174b84db215cf031
author: NVIDIA (Jetson AI Lab)
published: "Unknown (undated page; references an L4T package built 2026-08-06; retrieved 2026-12-01)"
ingested: 2026-12-01
format: "vendor tutorial page: text extracted from <main>; three linked YouTube walkthroughs not transcribed"
tags: [nvidia, jetson, jetson-orin-nano, coding-agents, codex, agent-skills, jetson-device-skills, gemma4, live-vlm-webui, kiosk, jetpack-7-2, l4t-r39-2-1, usb-networking, vendor-source]
---

# AI-assisted development on NVIDIA Jetson

## Summary

NVIDIA's Jetson AI Lab page for using a **coding agent on the device itself**. The agent gets controlled access to a Jetson so it can *"inspect the real system, carry out approved experiments, and help you interpret the results."* Most of the page is a workflow pitch. The concrete part is a recorded **Codex** walkthrough on a Jetson Orin Nano Developer Kit from a Mac:
- seven setup prompts covering SSH, Wi-Fi, the Codex CLI, a read-only baseline, [Jetson Device Skills](../entities/jetson-device-skills.md) and GPU Docker;
- three more that deploy Live VLM WebUI with a local [Gemma 4](../entities/gemma4.md) E2B model and turn the board into a **standalone boot-to-demo kiosk**.

Two things matter more than the walkthrough:
- **A known USB-networking defect in L4T R39.2.1**, the [JetPack](../entities/jetpack.md) 7.2 line, which the recorded setup ran into. The page sends readers to a recovery tool, whose own repository is ingested as the primary: [jetson-usb-network-recovery](jetson-usb-network-recovery-github.md).
- **The safety posture is stated in the vendor's own words:** *"Prompt wording is not a security boundary. Configure the agent's actual permissions and verify what it changed."*

> [!note] The productivity claims are illustrative, not measured
> The "development impact" section compares conventional and AI-assisted development cycles on a chart labelled *"Illustrative development time."* Its reading list (Google Cloud MLOps, Bain 2025, DORA 2025) is captioned *"not measurements of this Jetson workflow."* The page makes no quantitative claim about this workflow, and none should be quoted from it.

## Key claims

**The workflow**
- **The agent runs on the Jetson; the model can be local or in the cloud.** *"Agent tools run on Jetson. AI models can run locally or in the cloud."* The three-step loop is inspect the real device, run approved experiments through device tools, and build on measured results.
- **It is agent-agnostic in principle, but only Codex is walked through.** Claude Code, Cursor, Devin and local coding LLMs each say *"Companion walkthrough planned"* and *"A step-by-step Jetson example is not yet available here."*
- **There are two ways to connect.** One runs the Codex CLI directly on the Jetson over a local terminal or SSH. The other uses the ChatGPT desktop app's *Settings > Connections* to register the Jetson as an SSH remote project. Setup starts in a host-side task, and the application task runs in the remote project.
- **Persistence is the user's job:** *"an open SSH session alone is not a persistence guarantee."* Unattended workloads need explicitly configured and tested services.

**The seven setup prompts (recorded on macOS over USB)**
1. Key-based SSH with a per-device alias (`jon-xxxx`, from the last four hex digits of the Ethernet MAC) and a dedicated key.
2. Give the Jetson its own Wi-Fi. Credentials are typed locally, *"not in this chat."*
3. Install and sign in to the Codex CLI on the Jetson.
4. Register the remote project in the desktop app.
5. **A read-only baseline.** *"Missing host AI libraries are not necessarily blockers when the application uses containers."* The prompt says *"Focus on actual deployment blockers."*
6. Install Jetson Device Skills **on the Jetson, not the Mac**.
7. Finish GPU Docker setup: *"No full JetPack SDK; swap only if needed. Use a small compatible container to test GPU access."*

**The USB-networking defect (pre-step)**
- With **L4T R39.2.1** and **`nvidia-l4t-usb-service` 39.2.1-20260806224157**, a Mac may detect "Linux for Tegra" but receive no USB IPv4 address.
- The fix is to run `jetson-usb-network-recovery --diagnose` from the Mac first. It works over the USB serial console, so it doesn't need SSH. Repair only if the diagnosis confirms the defect. Ethernet avoids the problem entirely.
- *"Seeing the L4T-README drive does not establish SSH connectivity."*
- Mechanism and validation are on the [primary page](jetson-usb-network-recovery-github.md).

**The kiosk example (three prompts)**
- Plan a live VLM demo that uses an existing app and prebuilt containers, with inference on the Jetson and localhost access only. Pick the model from the Jetson AI Lab's Gemma 4 E2B page, *"a lightweight, vision-capable setup that fits alongside the desktop."*
- Deploy Live VLM WebUI with a USB webcam and check GPU acceleration, latency and memory stability for five minutes. The page adds: *"Five minutes is a smoke test, not proof of production reliability."*
- Boot straight into the fullscreen demo with no host and no internet, reusing upstream kiosk support. Ask before enabling auto-login or rebooting, test a power cycle, and leave rollback instructions.
- The page closes with *"A working demo still needs product-specific validation before deployment."* It publishes no latency or memory figures.
- **A second, separate example is video only.** It shows Codex helping build a **"YOLO + Gemma4 demo on Jetson Orin Nano using existing models and tools"** (youtube.com/watch?v=uXZI3Y2ASVg). The page gives no prompts for it and says it *"uses a different application"* from the kiosk; it is *"not a required next step."* The video was not transcribed.

**Re-checked 2026-12-22.** The live page was compared with the 2026-12-01 capture by `check_source_drift.py`: **unchanged by content**. Only the order of the navigation text differed. It is still undated; the HTTP Last-Modified header read 2026-12-22, which is a site build time. The companion page that steps 6 and the "Explore Jetson Agent Skills" links point to is now ingested as [NVIDIA Jetson Agent Skills](jetson-ai-lab-jetson-agent-skills.md). It lists 14 device skills, not the 8 in the 2026-07 repository capture, and adds an OpenClaw install target.

**Guardrails stated on the page**
- Use a least-privilege account. Verify host identity and investigate changed-key warnings.
- Type passwords and sign-in codes locally, and never commit them.
- Review downloads, service changes and reboots before approving them.
- Prompt wording is not a security boundary.

## Entities mentioned
- [Jetson Orin Nano](../entities/jetson-orin-nano.md) — the recorded device.
- [Jetson Device Skills](../entities/jetson-device-skills.md) — step 6. The full catalog is on the companion [Jetson Agent Skills tutorial](jetson-ai-lab-jetson-agent-skills.md).
- [JetPack](../entities/jetpack.md) — the L4T R39.2.1 defect.
- [Gemma 4](../entities/gemma4.md) — E2B as the on-device VLM for the kiosk.
- Codex / ChatGPT desktop app (OpenAI) — the walked-through agent. No wiki page.

## Concepts touched
- [Agent skills](../concepts/agents/agent-skills.md) — skills installed on the target device, not on the host.
- [Robot security](../concepts/robotics/robot-security.md) — an agent with sudo on a networked edge device, and the vendor's statement that prompts don't bound it.

## Open questions
- **Is the R39.2.1 defect fixed in a later Jetson Linux release?** The page and the tool both treat it as current. The tool skips its workaround *"if an update changes the version or fixes the script,"* which implies a fix is expected but not yet shipped.
- **Does it affect Orin NX and AGX Orin?** The recorded and validated device is an Orin Nano dev kit only. The flaw is in a script shared across the L4T USB service, so it plausibly affects other boards, but that isn't shown.
- **What are the kiosk's actual numbers?** The page publishes no caption latency or memory figures for Gemma 4 E2B beside the desktop on an 8 GB Orin Nano. The wiki's [Orin Nano model-stack page](../syntheses/projects/xlerobot-orin-nano-model-stack.md) found E2B tight beside navigation.
