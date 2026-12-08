---
title: Embodied-reasoning VLMs (ER backbones)
type: concept
created: 2026-09-11
updated: 2026-12-07
sources: 17
tags: [embodied-reasoning, vlm-backbone, spatial-reasoning, pointing, benchmarks, vla, molmo2-er, gemini-robotics-er, cosmos-reason, unifolm]
---

# Embodied-reasoning VLMs (ER backbones)

An **embodied-reasoning VLM** is a vision-language model post-trained on spatial, metric and interaction-grounded tasks — pointing, referring expressions, relative depth, free-space and affordance questions, trajectory prediction, multi-view correspondence — so that it can serve either as the **backbone of a [VLA](vla-models.md)** or as a **planner that emits tool calls** over a lower-level policy. The suffix "-ER" has become the convention: Gemini Robotics-ER, Molmo2-ER, UnifoLM-ER, Cosmos-Reason, RoboBrain, Embodied-R1.

The class exists because of one observation, made independently by every group in it: general VLMs are trained on semantic image understanding and are poor at the *metric* and *temporal* skills a robot needs. [Molmo2-ER](../../entities/molmo2-er.md)'s ablation is the cleanest evidence that fixing this transfers into control — swapping Molmo2 for Molmo2-ER with no other change lifts LIBERO-Long discrete-action accuracy **+6.0 points** ([MolmoAct2 paper](../../sources/molmoact2-paper.md)).

## Two roles, one model class

| Role | Example | The ER model's output |
|---|---|---|
| **Backbone** for a VLA | [Molmo2-ER](../../entities/molmo2-er.md) → [MolmoAct2](../../entities/molmoact2.md); Cosmos-Reason2 → [GR00T N1.7](../../entities/nvidia-groot.md); UnifoLM-ER-Flow → [UnifoLM-WLA-1.0](../../entities/unifolm.md) | hidden states consumed by an action expert |
| **Orchestrator** over a policy | [Gemini Robotics-ER](../../entities/gemini-robotics.md) 1.5 / 2 | tool calls, subgoals, points, plans — an [LLM-agent architecture](../agents/llm-agent-architecture.md) |

The same model can do both; the distinction is where the action comes from.

## The benchmark suite

The field has converged on a shared basket, and [UnifoLM](../../sources/unifolm-wla-1-project-page.md)'s launch table — 23 models × 16 benchmarks — is the widest single view of it in this wiki:

- **Pointing / referring:** RefSpatial-Bench, Where2Place, Pixmo-Point, RoboSpatial.
- **Spatial relations and depth:** BLINK (depth + spatial subtasks), CV-Bench, EmbSpatial, VSR, SAT.
- **Video / temporal spatial:** VSI-Bench.
- **Planning / robot QA:** RoboVQA, Ego-Plan2, ERQA.
- **General VLM (regression check):** RealWorldQA, MME, MMMU.

## Current state (2026-09)

- **The 4B class is where the open action is.** Molmo2-ER-4B (Ai2), UnifoLM-ER-1-4B (Unitree), Thinker-4B and Qwen3-VL-4B itself all sit in the same weight class, and the table shows them trading columns: UnifoLM leads on pointing and static spatial relations (Where2Place 82.0, EmbSpatial 88.9, Pixmo-Point 73.8), Molmo2-ER on video spatial reasoning (VSI-Bench 74.5 vs 54.2), Thinker on planning (Ego-Plan2 63.7).
- **Proprietary frontier models still own the hard reasoning columns.** In Unitree's own API tests, the models it lists as GPT-6-Astra and Gemini 3.1 Pro lead ERQA by 15–27 points and RefSpatial by 8–18 over the best open 4B model — while losing on pointing benchmarks to the specialized open models.
- **A general frontier model claims the top of ERQA (2026-10).** [Gemini 4 Argon](../../entities/gemini-4-argon.md) reports **87% on ERQA "using pure reasoning"** and says it beats every other frontier model ([Argon blog](../../sources/gemini-4-argon-robotics-blog.md)). It publishes no competitor table. The best ERQA rows in Unitree's table were 77.7 and 65.2. If the claim holds on a common harness, the "proprietary frontier owns the hard reasoning columns" point above sharpens: **the frontier owner is now a general model, not an "-ER" specialization.** That would put pressure on the orchestrator role in the table above, though not on the backbone role, since Argon is not a VLA backbone.
- **Two recipes for the same regression problem.** Specializing a VLM on embodied data costs general capability. Ai2's answer is *specialize-then-rehearse* (a second stage interleaving the original multimodal mix, p=0.5). Unitree's is single-stage *co-training* with general image–text data — and its own table shows the base Qwen3-VL-4B still ahead on MME (−102), MMMU (−3.1), RealWorldQA (−1.2) and VSI-Bench (−5.1). The rehearse stage appears to be worth its cost; nobody has run the two recipes on one base to check.
- **Video is the under-served axis.** VSI-Bench is the column where image-only training mixes (UnifoLM) fall furthest, and it is the one closest to what manipulation-over-time needs. The [spatial intelligence](../world-models/spatial-intelligence.md) page's "leave and return" probe is a temporal one.
- **A general open VLM covers the ER basket (2026-12).** [Molmo 3](../../entities/molmo3.md) (Ai2, 4B and 8B) is not branded "-ER" but reports the embodied basket (Point-Bench, RefSpatial-Bench, RoboSpatial-Home, Where2Place, ERQA, EmbSpatial, SAT, BLINK depth and others) alongside new 3D benchmarks. In Ai2's table Molmo3-8B leads the open-weight models on the 12-benchmark embodied average (75.8 vs 73.9 for Qwen3.8-27B) but trails Gemini 4 Argon (88.9); the large leads are on metric 3D tasks such as Depth-Eval (83.0 vs 62.0) ([model card](../../sources/molmo3-8b-model-card.md)). Ai2 also tests Molmo3-4B in the backbone role with a fixed action head: the gap over Qwen backbones is near zero on LIBERO and largest on RoboTwin 2.0 Hard, 28.7% vs 16.3% ([tech report](../../sources/molmo3-tech-report.md)). The model itself does not output actions.
- **The reasoning lead becomes an action lead (2026-09).** On RoboDojo, GPT-6 Astra used as a zero-shot policy wins exactly the semantic columns: Open 31% and Generalization 30.5%, against ≤ 2% and ~17% for the best fine-tuned policies. It loses on precision and contact. This is ER-style competence turned directly into actions, without a VLA ([GPT-6 Astra on RoboDojo](../../sources/gpt-6-astra-robodojo-paper.md)).

> [!warning] Cross-paper tables are not experiments
> Most rows in every ER comparison are copied from other papers' reports; harnesses, prompts and benchmark versions differ, and no one reports intervals. The [success-rate audit](../../syntheses/platforms/vla-success-rate-audit.md) discipline applies: gaps under ~3 points are ties.

## Key references

- [MolmoAct2 paper](../../sources/molmoact2-paper.md) — the backbone-swap ablation; the Molmo2-ER corpus and recipe.
- [UnifoLM-WLA-1.0 project page](../../sources/unifolm-wla-1-project-page.md) — the 23×16 table; single-stage co-training and its regression.
- [Gemini Robotics report (2025)](../../sources/gemini-robotics-report-2025.md) — the origin: Gemini Robotics-ER and [ERQA](../../entities/erqa.md), with the first evidence that embodied-reasoning scores track control success.
- [Gemini Robotics 1.5 report](../../sources/gemini-robotics-1-5-report.md) — ER as orchestrator; ERQA.
- [Isaac-GR00T GitHub](../../sources/isaac-gr00t-github.md) — Cosmos-Reason2-2B as the N1.7 backbone.

## Related concepts

- [VLA models](vla-models.md) — the VLM-backbone taxonomy this page specializes.
- [Knowledge Insulation](knowledge-insulation.md) — how the backbone is protected once an action expert is attached.
- [Spatial intelligence](../world-models/spatial-intelligence.md) — the capability the benchmarks approximate.
- [Chain-of-thought](chain-of-thought.md) — pointing / spatial CoT as the bridge from language to action.
- [Physical reasoning benchmarks](../world-models/physical-reasoning-benchmarks.md) — the adjacent, physics-focused basket.

## Mentioned in
- [WALL-OSS (Seeed deep-dive)](../../sources/seeed-paper-reading-wall-oss.md) — WALL-OSS: VQA grounding 46.1 → 91.6% after embodied training.
- [embodiedreasoning/ERQA (GitHub)](../../sources/erqa-github.md) — ERQA's released harness is exact-match on a single letter; the reasoning-mode protocol behind headline scores is unpublished, and a constant guess scores 30.8%.
- [Gemini Robotics: Bringing AI into the Physical World](../../sources/gemini-robotics-report-2025.md) — where the "-ER" name and [ERQA](../../entities/erqa.md) come from; ER nearly doubles zero-shot control success over its base model (27% → 53%).

- [UnifoLM-WLA-1.0 project page](../../sources/unifolm-wla-1-project-page.md)
- [MolmoAct2 paper](../../sources/molmoact2-paper.md)
- [Gemini Robotics 1.5 report](../../sources/gemini-robotics-1-5-report.md)
- [Isaac-GR00T GitHub](../../sources/isaac-gr00t-github.md)
- [Gemini 4 Argon for Robotics](../../sources/gemini-4-argon-robotics-blog.md) — ERQA 87% from a general model.
- [GPT-6 Astra on RoboDojo](../../sources/gpt-6-astra-robodojo-paper.md) — frontier-model embodied reasoning expressed as zero-shot bimanual control.
- [Molmo3-8B model card](../../sources/molmo3-8b-model-card.md), [Molmo 3 blog](../../sources/ai2-molmo3-blog.md), [Molmo3 tech report](../../sources/molmo3-tech-report.md) — an open general VLM reporting on the ER basket, plus a fixed-head backbone comparison.
