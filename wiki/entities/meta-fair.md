---
title: Meta FAIR
type: entity
subtype: company
created: 2026-05-07
updated: 2026-12-13
sources: 28
tags: [meta, fair, lecun, world-model, jepa]
---

Meta's Fundamental AI Research lab ("FAIR at Meta"). Center of gravity for the [JEPA](../concepts/world-models/jepa.md) research line under Yann LeCun. Maintains [V-JEPA 2](v-jepa-2.md) / [V-JEPA 2.1](../sources/v-jepa-2-1-paper.md), [DINO-WM](dino-wm.md) (with NYU), [DINO-world](dino-world.md), and [JEPA-WMs](jepa-wms.md) (Terver et al.). Adjacent to other Meta-affiliated efforts — [Robot Utility Models](robot-utility-models.md) (NYU + Meta authors include Soumith Chintala and Chris Paxton) and the Habitat embodied-AI suite.

## What we know
- **JEPA program**: V-JEPA → [V-JEPA 2](v-jepa-2.md) → V-JEPA 2-AC → [V-JEPA 2.1](../sources/v-jepa-2-1-paper.md) (March 2026, "dense features"). And in parallel, [DINO-WM](dino-wm.md) (Nov 2024, with NYU) → [DINO-world](dino-world.md) (July 2025, video) → [JEPA-WMs](jepa-wms.md) (Dec 2025, robot-specific). Two parallel lines: *encoder-co-trained* (V-JEPA family) and *frozen DINOv2 features* (DINO-WM / DINO-world / JEPA-WMs).
- **Key people**: Yann LeCun (chief AI scientist), Mahmoud Assran, Adrien Bardes, Nicolas Ballas, Michael Rabbat, Franziska Meier (V-JEPA 2 core team). Adrien Bardes is also senior on [JEPA-WMs](../sources/jepa-wms-paper.md). Basile Terver is the bread-crumb across [DINO-world](../sources/dino-world-paper.md) and [JEPA-WMs](../sources/jepa-wms-paper.md). Federico Baldassarre + Piotr Bojanowski + Maximilian Seitzer carry the DINO-world line.
- **Simulator stance — observed pattern, not stated.** Early FAIR JEPA work (V-JEPA 2, June 2025) skipped sim entirely. The Dec 2025 JEPA-WMs paper moved into [RoboCasa](robocasa.md) + Metaworld + DROID + real Franka. V-JEPA 2.1 (March 2026) sustains the no-sim line with internet-video benchmarks + real-robot eval. FAIR is hedging across both. See [the revised synthesis](../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md).
- **Robotics group shut down (per LeCun, January 2026).** In the [MIT Technology Review launch interview for AMI Labs](../sources/mit-tech-review-lecun-ami-labs-interview.md), LeCun says *"the robotics group at FAIR was let go, which I think was a strategic mistake,"* and that FAIR *"was extremely successful in the research part"* while Meta *"was less successful… pushing it into practical technology and products."* **Single-voice claim** — no Meta statement or independent reporting is ingested; date of the shutdown unstated. Worth holding against the JEPA-robotics line above: JEPA-WMs (Dec 2025) and V-JEPA 2.1 (Mar 2026) still carry FAIR affiliations, so whatever was dissolved was not the world-model team.
- **Open source**: facebookresearch/vjepa2, facebookresearch/jepa-wms.
- **Adjacent**: [Robot Utility Models](robot-utility-models.md) (Meta-affiliated co-authors). [Habitat](habitat.md) — embodied-AI sim suite (note: notably absent from FAIR's own JEPA work despite shared institutional context).
- **Cross-vendor robot research**: Meta has separately used Boston Dynamics' [Spot](spot.md) to test AI systems for locating and retrieving previously unseen objects ([referenced](../sources/bostondynamics-spot-gemini-robotics.md)). Indication that Meta uses external commercial robot platforms for embodied-AI research, not just its own (Habitat-Sim, simulated humanoids).

- **Latent reasoning (outside the JEPA line)**: [Coconut](../sources/coconut-continuous-latent-reasoning-paper.md) (Hao et al., Dec 2024; COLM 2025) has an LLM reason by feeding its last hidden state back as input instead of decoding tokens. It is the reference method for [latent reasoning](../concepts/learning/latent-reasoning-and-communication.md).

## Why it matters
With NVIDIA pushing generative video as the world-model paradigm and AGIBOT pushing simulator-native scene generation, **FAIR's bet is latent-prediction JEPA** — predict next-state representation, not pixels. The contrast between paradigms is one of the most consequential open questions in agentic robotics 2026.

## Related
- [AMI Labs](ami-labs.md) — LeCun's post-FAIR company; *"Meta might be our first client."*
- [MIT Technology Review — LeCun launch interview](../sources/mit-tech-review-lecun-ami-labs-interview.md) — source for the robotics-group shutdown claim.
- [V-JEPA 2](v-jepa-2.md) — flagship product.
- [DINO-WM](dino-wm.md) — JEPA-adjacent (FAIR + NYU).
- [DINO-world](dino-world.md) — DINOv2 video world model.
- [JEPA-WMs](jepa-wms.md) — Terver et al. (Dec 2025), the heavy-sim FAIR JEPA paper.
- [Joint-Embedding Predictive Architecture](../concepts/world-models/jepa.md) — research program.
- [Mila](mila.md) — frequent collaborator.
- [Robot Utility Models](robot-utility-models.md) — Meta-affiliated adjacent project.

## Mentioned in
- [Coconut (Hao et al.)](../sources/coconut-continuous-latent-reasoning-paper.md) — FAIR at Meta with UC San Diego; continuous-thought reasoning.
- [Debating Technology — WEF Davos 2025](../sources/wef-davos-2025-debating-technology.md) — LeCun, still at Meta: *"new techniques… which is what we're working on at Meta, but it may take a few years before that pans out"*; plus the content-moderation history (hate-speech auto-takedown 20–25% late 2017 → 96% late 2022) and Meta's open-weights fine-tune-and-red-team practice.
- [A Path Towards Autonomous Machine Intelligence (LeCun, 2022)](../sources/lecun2022-path-towards-ami.md) — the canonical FAIR/NYU position paper that defines the JEPA program.
- [V-JEPA 2 Paper](../sources/v-jepa-2-paper.md)
- [V-JEPA 2.1 Paper](../sources/v-jepa-2-1-paper.md)
- [DINO-WM Paper](../sources/dino-wm-paper.md)
- [DINO-world Paper](../sources/dino-world-paper.md)
- [JEPA-WMs Paper](../sources/jepa-wms-paper.md)
- [DINOv3 Paper](../sources/dinov3-paper.md) — Meta AI Research; SSL foundation model with Gram anchoring; the methodological precursor to whatever future DINO-WM-v3 / DINO-world-v3 papers emerge.
- [Tools for Your To Do List with Spot and Gemini Robotics (Boston Dynamics blog)](../sources/bostondynamics-spot-gemini-robotics.md) — references Meta using Spot for object-retrieval AI testing.
- [Embodied AI — AI House Davos 2026](../sources/ai-house-davos-2026-lecun-embodied-ai.md) — *"Meta also became LLM-pilled… one big reason I left."*
- [RoboJEPA paper (Zholus et al., 2026)](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — FAIR's 8B action-conditioned world model and robot world-model scaling law (Bohg, Ballas, Assran joint last authors); checkpoints released.
