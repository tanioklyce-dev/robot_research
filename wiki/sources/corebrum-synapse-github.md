---
title: "Corebrum Synapse GitHub README (formerly AgenticROS)"
type: source
url: https://github.com/Corebrum/corebrum-synapse
site_url: https://agenticros.com/
fetch_url: https://raw.githubusercontent.com/Corebrum/corebrum-synapse/HEAD/README.md
local_path: raw/2026-12-06-corebrum-synapse-readme.md
sha256: bb4bc570d0c6fb2b3c9ad460625f666d019c4cd1e99dff36009482ff26f01cda
author: Corebrum (GitHub organisation; individual maintainers not listed)
published: 2026-12-06 (README at commit c35a1c9; repository created 2026-03-01)
ingested: 2026-12-06
license: Apache-2.0
format: "GitHub README, unmodified below a provenance header; plus what agenticros.com served the same day"
tags: [corebrum-synapse, agenticros, corebrum, ros2, mcp, openclaw, nemoclaw, codex, hermes-agent, antigravity, gemini, ollama, local-vlm, missions, fleet, skills-marketplace, rename]
---

## Summary

**[AgenticROS](../entities/agenticros.md) has been renamed Corebrum Synapse.** The repository `agenticros/agenticros` now redirects to `Corebrum/corebrum-synapse`, whose README opens: *"This project was previously known as AgenticROS."* The domain `agenticros.com` serves a single-page app titled **"Corebrum Marketplace"**, for *"robotics apps for Corebrum OS and skills for Corebrum Synapse."* The project is now one product of an organisation whose GitHub tagline is *"The Operating System for Physical AI"*, with 23 public repositories and a separate `corebrum-os`.

The software is the same design as at the [July ingest](agenticros-github.md): one ROS 2 tool surface behind many agent front ends. What has changed is the list of front ends, a local-model path, and the packaging.

## Key claims

### The rename
- Repository: `Corebrum/corebrum-synapse`, **182 stars, 28 forks**, Apache-2.0, last push 2026-12-06. It was 112 stars and 14 forks in July.
- npm scope is now `@corebrum/*` (`npx @corebrum/synapse init`), the CLI is `synapse`, and packages are `packages/synapse-openclaw` and `packages/synapse-claude-code`. The heartbeat topic is `<ns>/synapse/robot_info`.
- The README gives no reason for the rename and does not mention RealSense, which NVIDIA's [Isaac ROS 5.0 announcement](nvidia-isaac-ros-5-0-blog.md) named as the project's sponsor.
- The marketplace, formerly at skills.agenticros.com, is now presented as skills.corebrum.com and has two shelves: **apps** that run standalone on Corebrum OS (*"depth viewers, measurement tools, and CUDA demos"*) and **skills** an agent can call.

### Agent front ends (seven listed)
- OpenClaw (native plugin, *"the flagship integration"*), NVIDIA NemoClaw (the plugin runs inside the OpenShell sandbox while ROS 2, RealSense and rosbridge stay on the host), Anthropic Claude (Code, Desktop, Dispatch), OpenAI Codex CLI, Hermes Agent, **Google Antigravity CLI** (new since July), and Google Gemini by function calling.
- **One MCP server serves Claude, Codex, Hermes and Antigravity.** Each has a one-line registration command (`synapse codex setup`, `synapse hermes setup`, `synapse agy setup`).

### Local models (new)
- *"Control your robot with a local vision-language model instead of OpenAI or other cloud APIs."* Recommended: `qwen3-vl:8b-instruct` through Ollama, or `qwen3-vl:2b` on smaller hardware, driven from OpenClaw or Hermes.
- NemoClaw plus Ollama is the stated path for a sandboxed Jetson.

### Unchanged core
- **Capability manifests:** robots advertise typed verbs (`drive_base`, `take_snapshot`, `measure_depth`, `find_object`, `follow_person`); the manifest is *"shaped to double as an ACP / A2A agent card."*
- **`run_mission`:** a declarative step graph with `{{stepId.outputs.field}}` templating, or a plain-English `goal` compiled by a **rule-based, deterministic planner** with no LLM. It emits only capabilities present in the registry.
- **Fleets:** `ros2_find_robots_for({capability, kind?, online?})`, a 1 Hz heartbeat per robot, and one mission routed across robots.
- **Cancel and shared transcripts:** a cancellation token checked at step boundaries; steps written to shared memory so another agent can reconstruct a mission.
- Transports: Zenoh, rosbridge, local DDS, WebRTC.

### Hardware guidance (new)
- A getting-started guide for building a robot from parts: Jetson Orin or Thor, Raspberry Pi, RADXA, LattePanda or x86 plus Arduino; an L298N motor driver on GPIO for `/cmd_vel`.
- On Jetson, **an IMU RealSense (D455/D456) with Isaac visual-inertial odometry** (`synapse start vio`, cuVSLAM) replaces dead-reckoned wheel odometry for mapping.

## Cross-check against the July source

- Design and tool names match [the earlier README](agenticros-github.md) apart from the renamed prefix.
- **The README does not mention safety.** The July ingest recorded a `before_tool_call` validator (velocity limits, workspace bounds) and an out-of-band `/estop`. Neither term appears in the current README. They may still exist in `docs/`; this capture cannot say.
- Still no manipulation, arm control, LeRobot integration or learned-policy dispatch in the README. The listed verbs are all base motion and camera.
- Still no formal releases mentioned.

## Entities mentioned

[AgenticROS / Corebrum Synapse](../entities/agenticros.md) · [OpenClaw](../entities/openclaw.md) · [NemoClaw](../entities/nemoclaw.md) · [ROS 2](../entities/ros2.md) · [Isaac ROS](../entities/isaac-ros.md) (cuVSLAM for odometry) · [Qwen](../entities/qwen.md)

## Concepts touched

[Agent skills](../concepts/agents/agent-skills.md)

## Open questions

- Who is Corebrum, and what happened to the RealSense sponsorship NVIDIA described in September? The README names neither people nor backers.
- What is Corebrum OS? It has its own repository and the marketplace sells apps for it. Not read.
- Does the safety validator survive the rename? Read `docs/` before relying on it.
- Links elsewhere in the wiki to `agenticros/agenticros` still resolve through GitHub's redirect, which lasts only until someone reuses the old name.
