---
title: Where the compute lives — agents on the robot vs on a local AI server
type: synthesis
created: 2026-07-04
updated: 2026-12-22
tags: [edge-ai, on-device, on-robot, local-server, agents, jetson, dgx-spark, ollama, hermes, nemoclaw, gemma4, vla, deployment-topology]
---

# Where the compute lives — agents on the robot vs on a local AI server

The wiki's other two agent syntheses answer *which framework* ([OpenClaw vs Hermes as a robot brain](openclaw-vs-hermes-as-robot-brain.md)) and *what shape* ([LLM-agent architecture across stacks](llm-agent-architecture-across-stacks.md)). This one answers a third, orthogonal question: **where does the model inference physically run?** As of 2026 there are three answers, and a capable robot usually uses more than one at once.

## The three tiers

| Tier | Hardware | Runs what | Latency | Privacy | Wiki instances |
|---|---|---|---|---|---|
| **On-robot (edge)** | [Jetson Orin Nano](../../entities/jetson-orin-nano.md) / NX / [Thor](../../entities/jetson-thor.md), onboard | the real-time **policy** (VLA/ACT/DP) + a small LLM/VLM | µs–ms control loop; small-LLM tokens on-board | full (nothing leaves the robot) | [Cutting the Cord](../../sources/cutting-the-cord-untethered-xlerobot.md) (on-edge VLA), [Helix](../../sources/helix-blog.md) (onboard S1/S2), [Taking Flight drone](../../sources/taking-flight-with-dialogue-px4-drone-agent.md) ([Ollama](../../entities/ollama.md) on Orin Nano), [ROSOrin offline curriculum](../../sources/hiwonder-rosorin-docs.md) (Ollama qwen3:1.7b) |
| **Local AI server (LAN)** | [DGX Spark](../../entities/dgx-spark.md) / RTX PRO workstation on the same network | a **big reasoning brain** (30B–120B) serving the robot over an API | network round-trip (ms), no WAN | high (stays on-premises) | [Hermes Agent](../../entities/hermes-agent.md) on DGX Spark (120B-MoE "all day"); [NemoClaw](../../entities/nemoclaw.md) local-Nemotron pitch; SmolVLA's [RobotClient/PolicyServer](../../entities/smolvla.md) async split |
| **Cloud endpoint** | NVIDIA inference endpoints / OpenRouter / vendor APIs | frontier models, or a hosted Nemotron | WAN latency; rate limits | lowest (data leaves premises) | [NemoClaw Hermes quickstart](../../sources/nvidia-nemoclaw-hermes-quickstart.md) default (`nemotron-3-super-120b-a12b` via NVIDIA Endpoints); Hermes' 200+ OpenRouter models |

## The split-brain pattern is the norm, not the exception

No single tier does everything well, so capable systems **split by time-constant**:

- **Fast loop stays on the robot.** A 10–200 Hz visuomotor policy cannot tolerate a network hop. Every on-robot deployment in the wiki keeps the policy local: [Helix](../../sources/helix-blog.md)'s 80M System-1 at 200 Hz runs onboard even when its 7B System-2 also does; [Cutting the Cord](../../sources/cutting-the-cord-untethered-xlerobot.md) measures the *reason it must* — on a [Jetson Orin Nano](../../entities/jetson-orin-nano.md), ACT hits 27.8 Hz, Diffusion Policy 1.8 Hz, SmolVLA 1.4 Hz; anything heavier stalls the loop.
- **Slow reasoning can be offloaded.** Symbolic planning, language understanding, and tool-selection run at human conversational cadence (seconds), which tolerates a LAN round-trip. This is exactly the [System-1 / System-2 split](../../concepts/learning/vla-models.md) ([GR00T](../../entities/nvidia-groot.md), Helix) re-expressed as a *hardware placement* decision: put System-2 on a [DGX Spark](../../entities/dgx-spark.md) if the robot's onboard GPU can't hold it.
- **SmolVLA already ships the mechanism.** Its **RobotClient/PolicyServer** async stack with physical/logical decoupling ([SmolVLA](../../entities/smolvla.md)) is precisely "policy on the robot, inference wherever you point it" — the general form of the tier-1/tier-2 split.

## The model-fits-hardware ladder

What you can run on-robot vs on-server is set by memory, and 2026's small-model families are explicitly built for the low rungs:

- **[Gemma 4](../../entities/gemma4.md)** ([edge blog](../../sources/nvidia-gemma-4-edge-blog.md)) is the clearest example: the multimodal **E2B (2.3B effective) / E4B (4.5B effective)** variants target [Jetson Orin Nano](../../entities/jetson-orin-nano.md) *on the robot*, while the **31B** (NVFP4 4-bit) wants a **[DGX Spark](../../entities/dgx-spark.md)** (128 GB unified) as the *local server*. Same family, two tiers.
- **[Hermes Agent](../../entities/hermes-agent.md)** spans the same range from the agent side — 8B–35B via [Ollama](../../entities/ollama.md)/llama.cpp locally, up to a 120B-MoE on a DGX Spark serving as the brain.
> [!note] The rung is the backend, not the board — with numbers
> [Google's own LiteRT benchmarks](../../sources/gemma-4-e2b-model-card.md) for **Gemma 4 E2B** put hard figures on this ladder for the first time in the wiki:
>
> | Device | Backend | Prefill (tok/s) | Decode (tok/s) | TTFT (s) |
> |---|---|---|---|---|
> | Raspberry Pi 5 | CPU | 133 | **7.6** | 7.8 |
> | [Jetson Orin Nano](../../entities/jetson-orin-nano.md) | CPU | 109 | 12.2 | 9.4 |
> | [Jetson Orin Nano](../../entities/jetson-orin-nano.md) | **GPU** | 1,142 | **24.2** | **0.9** |
> | Qualcomm Dragonwing IQ8 | **NPU** | 3,747 | 31.7 | 0.3 |
>
> Two lessons the "targets Orin Nano" framing hides. **The same board spans a 10× range** depending on whether you reach the GPU. And **decode rate, not TTFT, is what a conversational robot lives on** — it is independent of prompt length, so a 45-token spoken answer costs ~6 s on a Pi 5 and under 2 s on an Orin GPU. The [Open Duck Mini](../../entities/open-duck-mini.md) demo at Google I/O 2026 ran one duck on each, and the [secondary coverage](../../sources/explainx-gemma-4-open-duck-mini.md) called both "very snappy."

> [!note] A rung below the Pi 5, and the reason the rungs are where they are
> The [Turing Pi RK3588 deep dive](../../sources/turingpi-rk3588-architecture-deep-dive.md) adds a CPU-only figure for the ARM-SBC tier on a *7B* model: **Qwen2.5-7B-Instruct Q4_K_M at 5.46 tok/s** with four threads pinned to the [RK3588](../../entities/rockchip-rk3588.md)'s A76 cores, **3.85 with all eight** (the slow A55 cluster adds memory traffic to a bandwidth-bound loop), and **2.94 when a memory-bound job runs on the other cluster**. Different model from the table above, so not a row in it — but it is the mechanism behind the table: decode streams the weights through one shared LPDDR path (~21.5 GB/s measured here, versus 102 GB/s on an Orin Nano), and every other engine on the board draws on the same budget. An onboard agent next to a vision pipeline has to be benchmarked *concurrently*. See [heterogeneous edge SoCs](../../concepts/robotics/heterogeneous-edge-soc.md).
>
> **Same-model rung, added 2026-09-13**: Rockchip's [RKLLM benchmark](../../sources/rknn-llm-github.md) runs **Gemma 4 E2B on the RK3588 NPU at 11.1 tok/s** (w8a8; 128-token prompt, so TTFT is not comparable to the table) — between the Pi 5 CPU and the Orin Nano GPU. The VLM cost the table hides: **image encoding is 0.7–3.3 s per frame** on that NPU (SmolVLM-256M 0.84 s, Qwen2.5-VL-3B 2.9 s), so a Rockchip-hosted System-2 VLM is a ~1 Hz device before it says a word.
>
> **Speech on the same NPU** ([model zoo](../../sources/rknn-model-zoo-github.md), one RK3588 core, FP16): Whisper-base at **RTF 0.215**, streaming Zipformer ASR at **0.065**, MMS-TTS at **0.069**, YAMNet at 0.004. The agent's ears and voice fit on the accelerator beside the LLM — sharing its LPDDR, not its cores.

- **Runtimes** are the enabling layer: **[LiteRT](../../entities/litert.md)** / LiteRT-LM for mobile + embedded (the source of every measured figure above), [Ollama](../../entities/ollama.md) / llama.cpp for the edge + workstation, vLLM / NIM for the server, all of which [Gemma 4](../../entities/gemma4.md) and Nemotron support.
- **NVIDIA's own Jetson menu** (added 2026-12-22). The [Jetson AI Lab models catalogue](../../sources/jetson-ai-lab-models-catalogue.md) offers 58 models with copy-paste serve commands. Most run on vLLM (52) and llama.cpp (16); Ollama appears mainly on older entries. Its Orin Nano speeds are llama.cpp only. For Gemma 4 E2B it gives **21.3 output tok/s** (2K in / 128 out), close to the LiteRT GPU decode figure of 24.2 above, though the runtime and workload differ. It also gives 43.4 tok/s with MTP drafting. The catalogue's board ticks are not memory-fit claims, so use its stated memory figures for placing a model on a rung.

## The other two on-device components: memory and decisions (added 2026-10-13)

The ladder above sizes the **generator**. An agent needs two more pieces, and two October launches price them.

- **Memory: a multimodal retriever.** [EmbeddingGemma 2](../../entities/embeddinggemma-2.md) (740M, Apache 2.0) puts video frames, audio and text in one vector space at **~567 MB** quantised, or **~191 MB** text-only. It shares Gemma 4's tokenizer and audio encoder, so it composes with an E2B generator in well under 2 GB ([EmbeddingGemma 2 blog](../../sources/embeddinggemma-2-blog.md)). That is the component behind "when did I last see the keys?", answered from the robot's own history without the cloud. Google gives RAM figures and **no throughput**: an embedder that costs ~1 s per frame (the RK3588 VLM encode rate above) cannot index a 30 fps stream, so keyframe selection becomes part of the design.
- **Decisions: probabilities, not prose.** Much of an agent loop is yes/no and routing: success detection, hazard checks, tool choice, context pruning. A [decision model](../../concepts/agents/decision-models.md) answers these in one forward pass with a probability per answer. [Liquid's d1](../../entities/liquid-d1.md) does it in 200–300 ms at 19–200× below frontier chat cost, near frontier quality on simple decisions ([d1 blog](../../sources/liquid-ai-d1-decision-model-blog.md)). Those are API figures. **Open-weight versions now run on-device**: d1-3B takes 16 ms per text question on an AGX Thor and 50 ms on an Orin Nano ([open d1](../../sources/liquid-ai-open-d1-models.md)). Google's MediaPipe Decision Task API is the on-device counterpart, built on embeddings.

The resulting on-robot agent has a small generator, a shared-encoder retriever and a classifier head, each sized separately. That is a more realistic shape than one VLM doing everything at 7.6 tok/s.

## What a "big brain" on a LAN box costs in time (added 2026-11-17)

The local-server tier above has lacked a number for how long a task takes. NVIDIA's [Nemotron 3.5 Super VL post](../../sources/nvidia-nemotron-3-5-super-vl-blog.md) includes a partner-run chart of open models on a single [DGX Spark](../../entities/dgx-spark.md), plotting an intelligence index against end-to-end agentic task time. Read from the chart: the capable end (Qwen 3.8 Flash Next, Nemotron 3.5 Super VL at 120B) takes about **6 to 12 minutes per task**; 30B-class models (Nemotron 3.5 Lightning, Qwen 3.6 35B) take about **2 to 5 minutes**; Gemma 4 E-class models finish in under a minute at roughly a quarter of the top score.

The index and task set are not defined in the post and the evaluation is by an NVIDIA partner on NVIDIA hardware, so treat the absolute values loosely. The shape is the useful part: on one desktop-class box, the planning tier works on a timescale of minutes, which fits task-level replanning and does not fit anything inside a manipulation episode.

## The harness matters as much as the model

The ladder above is about *fitting* a model. A second finding says fitting it is not enough: on identical hardware and the identical model (Qwen 3.8 27B on a [DGX Spark](../../entities/dgx-spark.md)), three agent harnesses scored **65.1% / 34.6% / 13.9%** on multimodal document tasks, and the worst spent **41× more tokens** than the best ([Perplexity Research](../../sources/perplexity-local-first-agent-research.md)).

The harness was the entire difference. The design moves that produced it — budget context at the *usable* window rather than the advertised one, page capability in as [skills](../../concepts/agents/agent-skills.md), compress the tool surface, keep the **orchestrator deterministic** so the model only proposes, and sandbox fail-closed — are written up as [harness design for capacity-limited models](../../concepts/agents/local-model-harness-design.md).

Two things carry straight over to a robot. The **authority split** is the same one [Microduck's runtime](../../sources/microduck-runtime-repo.md) arrives at independently at 50 Hz over motors: deterministic code holds authority, the model proposes intents. And **escalation can be an architecture rather than a fallback** — [Portable Computer](../../entities/perplexity-portable-computer.md)'s remote advisor *returns text guidance only*, with no access to files or tools, which is exactly the property a cloud model touching a robot would need. Priced on 89 coding tasks: local 59.6% → 73.0% with an advisor at $0.415/rollout, against 82.4% frontier-only at $0.65.

> [!note] Vendor-run, document-domain
> All of it is Perplexity benchmarking its own product on knowledge work. No robot appears. The engineering principles are the transferable part; the win rates are not independent evidence.

## Why a robot wants a local server at all

Cloud endpoints are the easy default ([NemoClaw Hermes quickstart](../../sources/nvidia-nemoclaw-hermes-quickstart.md) ships one), but three forces push reasoning onto a **local** AI server rather than the cloud:

1. **Privacy** — a home robot's camera feed and a factory's floor data shouldn't leave the premises; on-prem inference (NemoClaw's OpenShell-sandboxed Nemotron, Hermes on DGX Spark) keeps it local.
2. **Latency + availability** — a WAN hop plus rate limits is a poor foundation for an always-on household agent; a LAN server is predictable and offline-capable (the explicit design point of the [ROSOrin offline curriculum](../../sources/hiwonder-rosorin-docs.md)).
3. **Cost** — continuous agent loops are token-hungry; amortized local hardware beats per-token API billing for always-on use.

The remaining gap is the same one flagged across the Claw ecosystem: **none of these agent stacks has a native robot integration** — bridging them to a physical robot still means writing an MCP-server-over-ROS-2 that exposes the robot's skills as tools ([OpenClaw vs Hermes](openclaw-vs-hermes-as-robot-brain.md), [Hermes Agent](../../entities/hermes-agent.md#robot-platform-fit)). Once that bridge exists, the tier question — edge vs local-server vs cloud for the *reasoning* half — is a deployment knob, not an architecture rewrite.

## Related
- [Fleet agentic control framework](../projects/fleet-agentic-framework.md) — a concrete build applying these three tiers across a real XLeRobot / LeKiwi / ROSOrin Pro + DGX Spark fleet.
- [OpenClaw vs Hermes as a robot brain](openclaw-vs-hermes-as-robot-brain.md) — *which* agent framework.
- [LLM-agent architecture across stacks](llm-agent-architecture-across-stacks.md) — the *shared shape* (LLM emits tool calls).
- [LLM-agent architecture](../../concepts/agents/llm-agent-architecture.md) — umbrella concept.
- [VLA models](../../concepts/learning/vla-models.md) — the System-1/System-2 split this synthesis re-casts as a placement decision.
- [Jetson onboard-compute comparison](../platforms/jetson-onboard-compute-xlerobot.md) — the edge-tier hardware detail.
