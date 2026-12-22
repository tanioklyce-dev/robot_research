---
title: Jetson Device Skills
type: entity
subtype: software
created: 2026-07-16
updated: 2026-12-22
sources: 5
tags: [nvidia, jetson, agent-skills, claude-code, edge-ai, jetpack, tooling, cursor, codex, openclaw, jetson-bsp-skills, video-codec-sdk]
---

# Jetson Device Skills

**Jetson Device Skills** (`NVIDIA-AI-IOT/jetson-device-skills`) — NVIDIA's catalog of **[Agent Skills](../concepts/agents/agent-skills.md)** that teach an AI coding agent (Claude Code / Cursor / Codex) how to inspect and operate a **live [Jetson](jetson-thor.md) device** after boot. Introduced with **[JetPack](jetpack.md) 7.2**; the productized form of the "Jetson Agent Skills" feature ([Thor T3000/T2000 blog](../sources/nvidia-jetson-thor-t3000-t2000-blog.md)).

## What it is

Portable `SKILL.md` files (frontmatter for agent discovery) + helper scripts the agent runs to fetch real device data, then reasons over. Without them, agents give **generic Linux / discrete-GPU advice that doesn't apply to Jetson**. Installed via `./install.sh` into `~/.claude/skills`, `~/.cursor/skills`, `~/.codex/skills`, `~/.agents/skills`.

## The eight skills

| Skill | Purpose |
|---|---|
| `jetson-diagnostic` | Device health snapshot (memory / GPU / thermal / power / storage) |
| `jetson-memory-audit` | DRAM/NvMap usage + reclamation verification |
| `jetson-headless-mode` | Disable desktop/services for edge nodes |
| `jetson-inference-mem-tune` | Runtime tuning for vLLM / SGLang / llama.cpp / TensorRT |
| `jetson-llm-serve` | Serving recipes (vLLM, SGLang) |
| `jetson-llm-benchmark` | Structured cross-framework metrics |
| `jetson-package` | Jetson-specific packaging guidance |
| `jetson-speculative-decoding` | EAGLE-3 / draft-model guidance for vLLM |

Sibling repo **`jetson-bsp-skills`** covers board-support-package customization *before* flashing.

## The catalog as of December 2026: 14 device skills, plus 13 BSP skills

NVIDIA's [Jetson Agent Skills tutorial](../sources/jetson-ai-lab-jetson-agent-skills.md) (read 2026-12-22) lists **14 device skills**. The eight in the table above are all still there. The six additions are:
- `jetson-print-device-info`: module model, L4T, kernel, OS and power mode.
- Five **video** skills built on the **Video Codec SDK / PyNvVideoCodec**: `jetson-video-setup`, `-capability`, `-recipe`, `-benchmark` and `-pipeline` (encode, decode, transcode, segmentation, AV1).

The same page presents **Jetson BSP Skills** as the second catalog, with 13 skills. They run on a **host workstation against a `Linux_for_Tegra` tree** ([Jetson Linux](jetson-linux.md)) and cover target profiles, BSP download, carrier derivation, pinmux, USB, PCIe, UPHY, cameras, nvpmodel, source builds, **flashing** and post-flash validation. They list Cursor, Codex and Claude as agents, but not OpenClaw.

**New install routes on that page:**
- The **NVIDIA Agent Skills catalog** (`github.com/nvidia/skills`), through `npx skills@latest add nvidia/skills`, which can also install a single skill for a single agent.
- An `install.sh` target for **[OpenClaw](openclaw.md)**, `--targets nemoclaw --nemoclaw-sandbox jetson-skills`, which goes through a [NemoClaw](nemoclaw.md) sandbox.
- A per-project Cursor target, `--targets cursor-project --project <path>`.

The page names no JetPack, L4T or board requirement for any skill.

## License

Dual **CC-BY-4.0** (docs) + **Apache-2.0** (code).

## Why it matters in this wiki

The wiki's first concrete instance of **on-device [agent skills](../concepts/agents/agent-skills.md) for robotics hardware** — the same portable-`SKILL.md` pattern that [NVIDIA Halos](nvidia-halos.md) ships for deployment (`warehouse-deploy` / `halos-deploy`) and that FRC teams ([HighTide](team-4414-hightide.md)) ship for their codebases. It closes the loop between the wiki's Claude-Code-agentic thread and its Jetson-onboard-compute thread: the box you deploy a [LeRobot](lerobot.md)/[VLA](../concepts/learning/vla-models.md) policy onto is now agent-manageable.

## Where NVIDIA places it in the workflow (2026)

In NVIDIA's [AI-assisted development tutorial](../sources/jetson-ai-lab-ai-assisted-development.md), installing the skills is **step 6 of 7**. It comes after a read-only device baseline and before GPU Docker setup, and the skills are installed **on the Jetson for the agent running there, not on the host**. Only the Codex walkthrough exists so far. Claude Code, Cursor, Devin and local-LLM walkthroughs are "planned."

## Mentioned in

- [NVIDIA Jetson Agent Skills (Jetson AI Lab)](../sources/jetson-ai-lab-jetson-agent-skills.md): the December 2026 catalog of 14 device skills and 13 BSP skills, the `nvidia/skills` install route and the OpenClaw/NemoClaw target.
- [AI-assisted development on Jetson (Jetson AI Lab)](../sources/jetson-ai-lab-ai-assisted-development.md) — the skills as step 6 of a Codex-on-device setup.
- [Jetson Device Skills GitHub](../sources/jetson-device-skills-github.md) — the repo + Jetson AI Lab tutorial
- [AI Coding on Jetson with Claude Code (JetsonHacks)](../sources/jetsonhacks-ai-coding-jetson-claude-code.md) — practitioner demo

## Related

- [Agent skills (portable SKILL.md)](../concepts/agents/agent-skills.md), [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md)
- [Jetson Thor](jetson-thor.md), [Jetson Orin Nano](jetson-orin-nano.md), [JetPack](jetpack.md), [jetson-containers](jetson-containers.md)
