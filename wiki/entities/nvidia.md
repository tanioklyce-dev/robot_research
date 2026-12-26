---
title: NVIDIA
type: entity
subtype: company
created: 2026-05-06
updated: 2026-12-25
sources: 109
tags: [nvidia, gpu, simulation, physical-ai]
---

> [!note] Acquiring Hugging Face — and with it, the last layer of the stack
> Definitive agreement **2026-09-02**, **$12.93 B**, close expected **H1 2027** pending regulatory approval ([source](../sources/nvidia-hugging-face-acquisition.md)).
>
> Read against this wiki's own entity pages, NVIDIA now holds a position at **every layer** of the robot-AI stack: silicon ([Jetson Thor / IGX](jetson-thor.md)) → certified safety ([Halos](nvidia-halos.md) + an ANAB-accredited inspection lab) → simulation ([Isaac Sim](nvidia-isaac-sim.md)/[Lab](nvidia-isaac-lab.md), Omniverse, Newton) → world models ([Cosmos](nvidia-cosmos.md), whose Predict2 is [mimic-video](../sources/mimic-video-paper.md)'s backbone) → robot foundation models ([GR00T](nvidia-groot.md)) → AV reasoning models ([Alpamayo](alpamayo.md)) → **and now model distribution** ([Hugging Face](hugging-face.md), [LeRobot](lerobot.md), [SmolVLA](smolvla.md)).
>
> Distribution was the one layer it did not hold. NVIDIA commits publicly and in the 8-K that the platform stays open, **"NVIDIA compute will not be required,"** and multi-accelerator support continues — under Item 8.01, a voluntary disclosure rather than a public contractual term. Specific, and not demonstrably binding.


GPU vendor and the dominant force in the agentic-robotics simulation stack as of 2026. Owns or co-owns most of the major substrate components: simulator ([NVIDIA Isaac Sim](nvidia-isaac-sim.md)), learning framework ([NVIDIA Isaac Lab](nvidia-isaac-lab.md)), physics engine ([Newton physics engine](newton-physics-engine.md), co-developed), world model ([NVIDIA Cosmos](nvidia-cosmos.md)), and a flagship open VLA ([NVIDIA GR00T](nvidia-groot.md)).

## What we know
- **Physical AI stack** announced/expanded at GTC 2026, with Newton 1.0 GA, Isaac Lab 3.0, Isaac Sim 6.0, GR00T N1.6 GA / N1.7 EA, and Omniverse NuRec ([NVIDIA Newton Contact-Rich Manipulation Blog](../sources/nvidia-newton-contact-rich-manipulation-blog.md), [NVIDIA Newton Physics Engine Developer Page](../sources/nvidia-newton-physics-engine-developer-page.md)).
- **Linux Foundation collaboration**: contributed Newton to the Linux Foundation under joint stewardship with [Google DeepMind](google-deepmind.md) and [Disney Research](disney-research.md).
- **Ecosystem partnerships**: powers [AGIBOT Genie Sim 3.0](agibot-genie-sim.md) (built on Isaac Sim) and [GE-Sim2](genie-envisioner.md) (built on Cosmos-Predict2).
- **Research arm**: NVIDIA Research is co-authored on the [RoboCasa365](robocasa.md) paper through Yuke Zhu's dual UT Austin / NVIDIA appointment ([RoboCasa365 Paper](../sources/robocasa365-paper.md)).
- **Developer cloud**: owns [NVIDIA Brev](nvidia-brev.md), a cross-cloud GPU-instance broker for AI/ML dev work (acquired from brev.dev in 2024) ([NVIDIA Brev Docs](../sources/nvidia-brev-docs.md)).
- **Omnimodal world model**: **[Cosmos 3](nvidia-cosmos.md)** (June 2026) unified the Cosmos platform into a single Mixture-of-Transformers model spanning language/image/video/audio/action — #1 open-weight T2I + I2V (Artificial Analysis) and #1 RoboArena policy at launch ([Cosmos 3 technical report](../sources/cosmos-3-technical-report.md), led by [Ming-Yu Liu](ming-yu-liu.md)).
- **In-house research lab**: [NVIDIA GEAR](nvidia-gear.md) (Generalist Embodied Agent Research, founded Feb 2024) is the source of GR00T, the Dream*-world-model line (DreamGen / DreamZero / DreamDojo), the Eureka / DrEureka LLM-as-reward-designer line, the humanoid whole-body cluster (SONIC, HOVER, ASAP, Doorman, VIRAL), and much of the Isaac Lab + RoboCasa + MimicGen substrate ([GEAR Publications](../sources/nvidia-gear-publications.md)).
- **Edge AI compute**: the Jetson product line — [Jetson Orin Nano](jetson-orin-nano.md), Orin NX, AGX Orin, and the new **Blackwell-generation [Jetson Thor](jetson-thor.md)** (T5000 + T4000 modules, AGX Thor Dev Kit, launched 2025-08-25) — paired with [JetPack](jetpack.md) SDK (CUDA + TensorRT + DeepStream + VPI) on [Jetson Linux](jetson-linux.md) BSP. The substrate for most wiki-tracked educational and research robots that aren't running on an x86 workstation.
- **Agentic-AI safety stack**: NVIDIA also owns the *guardrail* layer — [NeMo Guardrails](nemo-guardrails.md) (programmable runtime rails + the NemoGuard content-safety / topic-control / jailbreak-detect NIMs) and [garak](garak.md) (open-source LLM vulnerability scanner), packaged as a build→deploy→run "safety recipe" ([NVIDIA safety recipe](../sources/nvidia-safety-recipe-agentic-ai.md), July 2025; blueprint deprecated 2026-04-22 in favor of NeMo Microservices). The same pattern reappears as NVIDIA OpenShell inside [NemoClaw](../sources/nvidia-nemoclaw-page.md). Notable as the one part of NVIDIA's agentic stack with **no robotics story yet** — every guard model classifies text, not tool calls.
- **Personal AI supercomputer**: [DGX Spark](dgx-spark.md) — desktop-form-factor GB10 Grace Blackwell box with 128 GB unified memory and RT cores; NVIDIA's prescribed workstation for the train-on-Spark, deploy-on-Thor split ([Jetson Thor vs DGX Spark](../syntheses/platforms/jetson-thor-vs-dgx-spark.md)).

## Grasping

- **[GraspGen / GraspGen-X](graspgen.md)** — NVIDIA's 6-DOF grasp-generation line (SE(3) diffusion generator + discriminator). [GraspGen-X](../sources/graspgenx-paper.md) (CVPR 2026, with Princeton) makes it **cross-embodiment across gripper morphology**, trained on 350 M ACRONYM-labelled grasps in [Isaac Sim](nvidia-isaac-sim.md) using **procedurally generated grippers**. Model, code and dataset promised on NVlabs. It is the grasp module of the modular NVIDIA manipulation stack whose other pieces — [cuRobo](curobo.md), nvblox, FoundationStereo, FoundationPose — this wiki already tracks separately.

## Agentic security

- **[OpenShell](nvidia-openshell.md)** — the secure-runtime layer: isolation, identity, policy, credentials, audit, with the harness started *inside* it. The [architecture post](../sources/nvidia-where-security-fits-agent-stack.md) (2026-08-21) is NVIDIA's clearest statement of where agent security belongs, and its criterion — *"a control that the agent can decline to invoke is not an effective security control"* — reclassifies rail-based guardrails, including NVIDIA's own [NeMo Guardrails](nemo-guardrails.md), as non-authoritative. **Three publications on this subject in ~13 months, no GA artifact yet**: the [safety recipe](../sources/nvidia-safety-recipe-agentic-ai.md) was deprecated 2026-04-22 and [NemoClaw](nemoclaw.md) is early preview.

> [!note] Updated 2026-09-29: the enforcement layer shipped
> On **2026-09-28** NVIDIA launched the **Open Agent Safety Platform** ([newsroom](../sources/nvidia-newsroom-open-agent-safety-platform.md)). It has two parts. **OpenShell 0.1.0** is open source (Apache-2.0, Rust) and *"now broadly available"* ([walkthrough](../sources/nvidia-openshell-runtime-controls-blog.md)), so the "no GA artifact" line above no longer holds. **[Sentry](nvidia-sentry.md)** is an out-of-band watchdog on **[BlueField-4](nvidia-bluefield.md)** DPUs via DOCA, published as a reference design ([Sentry blog](../sources/nvidia-open-agent-safety-platform-sentry-blog.md)). It is optimized for the **Vera** CPU, and the adopter list is 100+ organizations, including [Anthropic](anthropic.md), [Figure](figure.md) and [Skild AI](skild-ai.md). Governance goes through the Linux-Foundation-hosted **Open Secure AI Alliance**. This is the hardware-vendor move this page would predict: agent safety sold as a reason to buy a CPU and a DPU.

**[Model Risk Bench](model-risk-bench.md)** (2026-11-29), with [Microsoft](microsoft.md), is a CC-BY index that maps third-party LLM evaluations to a 5-category, 25-type risk taxonomy for open-weight models in enterprises ([repo](../sources/nvidia-model-risk-bench-github.md)). It has **no physical or embodied harm category**, so NVIDIA's LLM-risk work and its robot-safety work ([Halos](nvidia-halos.md)) remain separate. At ingest, the repository was three days old and its taxonomy and paper had just been deleted.

## Related
- [NVIDIA Isaac Sim](nvidia-isaac-sim.md), [NVIDIA Isaac Lab](nvidia-isaac-lab.md), [Newton physics engine](newton-physics-engine.md), [NVIDIA Cosmos](nvidia-cosmos.md), [NVIDIA Brev](nvidia-brev.md) — products.
- [NVIDIA GEAR](nvidia-gear.md) — in-house research lab (Jim Fan + Yuke Zhu).
- [NeMo Guardrails](nemo-guardrails.md), [garak](garak.md) — the agentic-AI safety layer (runtime rails + red-team scanner).
- [Jetson Orin Nano](jetson-orin-nano.md), [Jetson Thor](jetson-thor.md), [JetPack](jetpack.md), [Jetson Linux](jetson-linux.md) — edge-AI hardware and software stack.
- [DGX Spark](dgx-spark.md) — desktop AI supercomputer; the workstation half of the Thor deploy / Spark train split.
- [AGIBOT](agibot.md) — major downstream user.

## Mentioned in
- [cuRobo technical report (2023)](../sources/curobo-technical-report.md) — the primary report on NVIDIA's GPU motion planner.
- [Model Risk Bench (GitHub)](../sources/nvidia-model-risk-bench-github.md) — joint risk taxonomy and evaluation index with Microsoft; no embodied-harm category.
- [Nemotron 3.5 Super VL launch post](../sources/nvidia-nemotron-3-5-super-vl-blog.md) — the open-weights model line as a platform play: weights, post-training recipes, NIM and Dynamo serving, and a long partner list.

- [NVIDIA to acquire Hugging Face](../sources/nvidia-hugging-face-acquisition.md) — $12.93 B; the terms and the neutrality commitments.

> [!note] Curated list — **109** source pages link here; the ones below are those that shaped this page.

- [Cosmos 3 Technical Report](../sources/cosmos-3-technical-report.md)
- [Develop Physical AI with NVIDIA Cosmos 3 (HF blog)](../sources/nvidia-cosmos-3-hf-blog.md)
- [NVIDIA Newton Physics Engine Developer Page](../sources/nvidia-newton-physics-engine-developer-page.md)
- [NVIDIA Newton Contact-Rich Manipulation Blog](../sources/nvidia-newton-contact-rich-manipulation-blog.md)
- [AGIBOT Genie Sim 3.0 Announcement](../sources/agibot-genie-sim-3-announcement.md)
- [Top 10 Physical AI Models 2026](../sources/top-10-physical-ai-models-2026.md)
- [RoboCasa365 Paper](../sources/robocasa365-paper.md)
- [OpenUSD Rigid Body Physics Proposal](../sources/openusd-rigid-body-physics-proposal.md)
- [Using OpenUSD for Modular and Scalable Robotic Simulation](../sources/nvidia-openusd-for-robotic-simulation.md)
- [Building CAD-to-USD Workflows with NVIDIA Omniverse](../sources/nvidia-cad-to-usd-jt-workflows.md)
- [NVIDIA Brev Docs](../sources/nvidia-brev-docs.md)
- [Safeguard Agentic AI Systems with the NVIDIA Safety Recipe](../sources/nvidia-safety-recipe-agentic-ai.md)
- [NVIDIA GEAR Lab — Publications](../sources/nvidia-gear-publications.md)
- [NVIDIA Jetson Orin Nano Dev Kit software setup](../sources/nvidia-jetson-orin-nano-devkit-software-setup.md)
- [JetPack 6.2.2 release](../sources/nvidia-jetpack-6-2-2-release.md)
- [JetPack docs index](../sources/nvidia-jetpack-docs-index.md)
- [Jetson Linux R36.5 release](../sources/nvidia-jetson-linux-r36-5-release.md)
- [Jetson Linux R36.5 update mechanism](../sources/nvidia-jetson-linux-r36-5-update-mechanism.md)
- [HAI Issue Brief — The World Model and Spatial Intelligence Era](../sources/hai-world-model-spatial-intelligence-brief.md) — Omniverse cited as the reference point for *conventional* simulation ("slow, specialist work" per environment) against which learned world models are pitched; NVIDIA also named among the incumbents leading the world-model push, and among HAI's disclosed funders.
- [GraspGen-X: Cross-Embodiment 6-DOF Diffusion-based Grasping](../sources/graspgenx-paper.md)
- [Third World Modeling Workshop — Day 2](../sources/chicago-booth-world-modeling-workshop-2026-day2.md) — [WorldTrace](worldtrace.md), NVIDIA's training-free addressable-memory framework for interactive video world models.
- [Where Security Fits in an AI Agent Stack](../sources/nvidia-where-security-fits-agent-stack.md)
- [OpenAI — Jalapeño's first results](../sources/openai-jalapeno-first-results.md) — **GB200 (1,200 W) and GB300 (1,400 W)** as the comparison systems for OpenAI's 700 W inference chip on InferenceX: reported 1.5–1.9× behind on throughput per kW and 1.7–3.6× on end-to-end latency (vendor numbers, configuration unstated); OpenAI says it will keep deploying NVIDIA accelerators for training and inference.
- [NVIDIA Launches Open Agent Safety Platform (Newsroom)](../sources/nvidia-newsroom-open-agent-safety-platform.md) — OpenShell GA, Sentry, BlueField-4, Vera.
- [Add Runtime Controls to AI Agents with NVIDIA OpenShell](../sources/nvidia-openshell-runtime-controls-blog.md)
- [NVIDIA Open Agent Safety Platform: A Reference for Continuous In-Silicon Agent Monitoring](../sources/nvidia-open-agent-safety-platform-sentry-blog.md)
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md) — Isaac OS, Isaac Lab 3.0 GA, SimReady Central, Human 1M, DGX Station workflows, Agile ONE SN reference humanoid.
- [Using AI agents to teach Microduck to walk in simulation](../sources/nvidia-microduck-ai-agents-sim-blog.md) — agentic prompt-to-policy tutorial; RTX Spark local, RTX PRO 6000 cloud.
- [RTX Spark product page](../sources/nvidia-rtx-spark-product-page.md)
