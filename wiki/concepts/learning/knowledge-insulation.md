---
title: Knowledge Insulation (KI)
type: concept
created: 2026-07-17
updated: 2026-12-06
sources: 15
tags: [knowledge-insulation, vla, flow-matching, fast-tokens, stop-gradient, co-training, physical-intelligence, molmoact2, allen-institute, training-recipe]
---

# Knowledge Insulation (KI)

**Knowledge Insulation (KI)** is a [VLA](vla-models.md) training recipe from [Physical Intelligence](../../entities/physical-intelligence.md) ([Driess et al., 2025](../../sources/knowledge-insulation-paper.md), arXiv 2505.23705) that lets you attach a continuous [flow-matching](flow-matching.md) action expert to a pretrained VLM **without the action expert corrupting the VLM's pretrained knowledge** — while still training the whole system in a single stage.

## Definition

The problem KI solves ([KI paper](../../sources/knowledge-insulation-paper.md) §4): when you graft a **randomly-initialized** flow-matching (or diffusion) action expert onto a pretrained VLM and train end-to-end (the [π0](../../entities/pi-zero.md) recipe), the expert's gradients flow back into the backbone and **degrade its language/vision grounding** and **slow training** — the same downside the [VLA-0 paper](../../sources/vla-0-paper.md) cites for generative-action-head VLAs. Naïve fixes fail: **freezing** the backbone gives ~0% performance (VLMs aren't pretrained on robotics data, so frozen features are insufficient).

KI's fix is **three coupled measures**:

1. **Joint discrete + continuous action training.** Train the VLM backbone with an autoregressive next-token loss on **[FAST](../../entities/fast-action-tokenization.md)-tokenized discrete actions** *as a representation-learning objective*, while a smaller action expert simultaneously learns continuous actions via flow matching. **Discrete tokens are a training-time-only learning signal**; at inference you use the fast continuous expert. Having *both* action representations at training time is the crucial ingredient.
2. **VLM-data co-training.** Co-train on general vision-language data (VQA, captioning, bounding-box prediction, robot planning) so the model retains web-scale knowledge — most important for out-of-distribution semantic generalization.
3. **Stop-gradient.** Block gradients from the action expert into the backbone (via a modified attention where the expert attends to *stop-gradiented* backbone keys/values). This is only safe *because* measure 1 already trains the backbone on actions — so insulating it costs nothing, and the flow-matching loss weight can be set to `α = 1`.

A further detail: the attention mask keeps **discrete FAST action tokens and continuous action tokens from attending to each other**, so the two representations coexist without interference. KI is a **single-stage** recipe that formalizes and extends [π0.5](../../entities/pi-zero-6.md)'s earlier two-stage (FAST-first, then add expert) procedure.

## Why it works (results)

- **Train fast:** converges as fast as π0-FAST; plain π0 needs **~7.5× more training steps** for comparable performance.
- **Run fast:** inference uses the small continuous action expert (π0-class ~10 Hz), not slow autoregressive token decoding (~1.3 Hz).
- **Generalize better:** best language-following and OOD object generalization among the paper's baselines; SOTA on **LIBERO-90 (96.0)** and **LIBERO-Spatial (98.0)**; DROID 0.55 vs π0 0.49.
- **Cost:** ~20% more compute per step, offset by faster convergence.

> [!note] Replicated, uncredited, at Unitree (2026-09)
> [UnifoLM-WLA-1.0](../../entities/unifolm.md)'s diagram is the three measures above with different tokens: residual-VQ action tokens (per body-part group) train the Qwen3-VL backbone, an MMDiT flow-matching expert acts on the backbone's hidden states, a **stop-gradient** sits between them, and general VLM data is co-trained ([project page](../../sources/unifolm-wla-1-project-page.md)). The addition is a second discrete auxiliary — future optical-flow mask tokens — in the same stream. The page cites no prior work; the recipe is now the default shape of a 2026 humanoid VLA.

## Key references

- [Knowledge Insulation paper (Driess et al. 2025)](../../sources/knowledge-insulation-paper.md) — **primary source**; introduces and ablates the recipe.
- [π0.7 paper](../../sources/pi07-paper.md) / [π*0.6 paper](../../sources/pistar06-paper.md) — the wiki's two strongest π-series VLAs, both trained with KI.
- [MolmoAct2 paper (Fang, Duan et al. 2026)](../../sources/molmoact2-paper.md) — [Ai2](../../entities/ai2.md) explicitly adopts KI (cites Driess et al. 2025) in **post-training**: the flow-matching expert conditions on VLM keys/values that are **detached** before entering the expert, so `L_flow` updates only the expert and its adapters while `L_LM` still trains the VLM. Notably, MolmoAct2 **drops KI during embodiment fine-tuning** — it found no consistent gain from detaching at that stage — a useful data point on where KI does and doesn't help.
- [VLA-0 paper](../../sources/vla-0-paper.md) — reports **π0.5-KI** (π0.5 + KI) as a LIBERO baseline (94.3 avg); its number matches the KI paper's "from generalist" row, confirming the identity.

## Related concepts

- [continual learning](continual-learning.md) — KI as forgetting-avoidance by architecture.
- [FAST (action tokenization)](../../entities/fast-action-tokenization.md) — the discrete-token scheme KI uses to supervise the VLM.
- [Flow matching](flow-matching.md) — the continuous action-expert technique KI insulates the VLM from.
- [Per-layer KV conditioning](per-layer-kv-conditioning.md) — MolmoAct2 applies the KI detach to *this* conditioning path.
- [VLA models](vla-models.md) — KI is a generative-action-head training recipe; [π0.7](../../entities/pi07.md), [π*0.6](../../entities/pistar06.md), and [MolmoAct2](../../entities/molmoact2.md) are its instances.

## A reported counter-result: WALL-OSS-0.5 (2026-12-06, secondary only)

The WALL-OSS-0.5 report, as relayed by [Seeed](../../sources/seeed-paper-reading-wall-oss-05.md), ablates gradient flow from a continuous-action loss into the VLM and finds the reverse of this page's recipe: **full co-training 57.00, a stop-gradient warm-up then co-training 49.58, stop-gradient throughout 31.93** (task-progress score). Its remedy for the interference KI was built to prevent is to co-train discrete action tokens and text alongside the flow loss, so the backbone is shaped by all three.

This is not a clean contradiction. The ablation trains from scratch on five tasks, and the Seeed page does not say whether the stop-gradient variant kept the discrete-token loss that KI relies on to train the backbone. [LaWAM](../../sources/lawam-paper.md) reports the opposite sign for its own use of KI (96.4 with, 94.2 without). The primary is not ingested.

## Mentioned in

- [WALL-OSS-0.5 (Seeed paper deep-dive)](../../sources/seeed-paper-reading-wall-oss-05.md) — stop-gradient scores 31.93 against 57.00 for full gradient flow in that report's ablation.
- [FineART-VLA (Seeed paper deep-dive)](../../sources/seeed-paper-reading-fineart-vla.md) — a π0.5-style recipe with loss `10·L_flow + L_FAST + λ·L_text`.
- [LaWAM paper](../../sources/lawam-paper.md) — the primary; KI as `sg[û_T]` on the subgoal passed to the action expert.
- [LaWAM (Seeed paper deep-dive)](../../sources/seeed-paper-reading-lawam.md) — KI outside the π line: it blocks action-loss gradients from a latent-subgoal branch; removing it costs 2.2 points on LIBERO-10 (96.4 → 94.2%).
- [Knowledge Insulation paper](../../sources/knowledge-insulation-paper.md)
- [π0.7 paper](../../sources/pi07-paper.md)
- [π*0.6 paper](../../sources/pistar06-paper.md)
- [VLA-0 paper](../../sources/vla-0-paper.md)
- [MolmoAct2 paper](../../sources/molmoact2-paper.md) — KI in post-training, dropped in fine-tuning.
- [UnifoLM-WLA-1.0 project page](../../sources/unifolm-wla-1-project-page.md) — the KI shape (discrete tokens + flow expert + stop-gradient + co-training) at Unitree, with RVQ instead of FAST tokens.
