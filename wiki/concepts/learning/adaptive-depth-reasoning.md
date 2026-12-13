---
title: Adaptive depth reasoning
type: concept
created: 2026-07-25
updated: 2026-12-13
tags: [adaptive-depth-reasoning, embodied-cot, depth-tokens, vq-vae, temporal-redundancy, inference-latency, molmoact2, molmoact-think, chain-of-thought]
sources: 7
---

# Adaptive depth reasoning

> [!note] The variant is also called **MolmoThink**
> The [MolmoAct2 paper](../../sources/molmoact2-paper.md)'s arXiv abstract names it `MolmoThink`; the PDF body (39 mentions) and the Ai2 blog say **MolmoAct2-Think**. See the [source page](../../sources/molmoact2-paper.md) naming table.

**Adaptive depth reasoning** is the latency-saving mechanism behind **MolmoAct2-Think**, the reasoning variant of [MolmoAct2](../../entities/molmoact2.md) ([Fang, Duan et al. 2026](../../sources/molmoact2-paper.md), §5). It is a way to keep a geometrically-grounded intermediate reasoning step (predicting depth before acting) **inside the control loop** without paying its full cost at every timestep.

## Definition

**The problem.** Reasoning-augmented VLAs improve action quality by generating dense intermediate representations — depth maps, goal images, point trajectories, world-model rollouts — before emitting an action. But this reasoning **dominates inference latency**: hundreds of tokens must be produced before a single action, making the very mechanism intended to make policies reliable too slow for closed-loop control. [MolmoAct](../../entities/molmoact.md) added depth-token prediction as a reasoning step but re-predicts every depth code at every step.

**The insight — trajectory-level temporal redundancy.** Across consecutive control steps, most of a scene's depth structure is unchanged; only the region the robot is manipulating moves. So re-computing the entire depth grid each step is wasted work.

**The mechanism.** Each observation's depth map (from **Depth Anything V2**) is quantized by a depth **VQ-VAE** into a **10×10 grid of 100 spatial codes**, each one of **128 learned depth-code values** — ordinary autoregressive tokens compatible with the next-token interface. At inference, MolmoAct2-Think:
1. compares the current image to the cached previous image on the same **10×10 grid of 32×32 RGB patches** by cosine similarity;
2. marks a cell **updated** when similarity **< 0.996**;
3. **re-predicts (argmax-decodes) only the updated cells**, and **replays cached codes** for unchanged cells (consumed as known depth-token inputs);
4. conditions the action expert on the filled depth prefix via [per-layer KV conditioning](per-layer-kv-conditioning.md), then generates the continuous action.

The result: **geometric-reasoning cost scales with the fraction of the scene that changes**, not the full 100-token grid.

**Training regularization** (needed because inference conditions on *predicted*, not oracle, depth): 10% of depth-code input tokens are randomly corrupted during fine-tuning, and a learned **per-layer depth gate** (sigmoid, bias init −4) lets each expert layer decide how strongly to use the depth prefix.

## Key references

- [MolmoAct2 paper (Fang, Duan et al. 2026)](../../sources/molmoact2-paper.md), §5 — the defining source.
- [MolmoAct](../../entities/molmoact.md) (Lee et al. 2025) — the non-adaptive depth-token predecessor.
- Related "embodied CoT" lineage: goal-image prediction (CoT-VLA), point trajectories, world-model rollouts — see [chain-of-thought](chain-of-thought.md).

## The same principle inside a world model (added 2026-10-13)

[DeepJEPA](../../sources/deepjepa-scaling-world-models-from-within-paper.md) applies "spend compute where the scene changes" to an action-conditioned JEPA's *imagined* transitions rather than to a VLA's perception tokens. A learned halting head gives each candidate's rollout step 1–4 recurrent refinements, and the extra updates cluster at **contact onset and sustained contact** (PushT: 1.24% → 9.02% of transitions refined at onset) with no contact supervision. Two results generalise beyond that paper. (1) **Uniformly more depth can hurt**: fixed K = 4 never beat K = 1. (2) **Value of computation is planner-relative**: an update cannot change a CEM decision if its largest cost correction is under half the elite margin. Here MolmoAct2-Think saves latency; DeepJEPA is compute-neutral (K̄ ≈ 1.0–1.26) with success gains inside noise.

## The language-model analogue (added 2026-12-13)
[Coconut](../../sources/coconut-continuous-latent-reasoning-paper.md) makes the same latency trade in pure language reasoning. It replaces decoded reasoning steps with hidden states fed back as input, at 0.09–0.15 s vs 0.26–0.85 s per case for CoT on an A100 (Table 4). Like depth tokens, it needs the explicit form as a training signal first. See [latent reasoning and communication](latent-reasoning-and-communication.md).

## Related concepts

- [Chain-of-thought](chain-of-thought.md) — depth tokens are a **non-textual "embodied CoT"** reasoning step.
- [Per-layer KV conditioning](per-layer-kv-conditioning.md) — how the depth prefix conditions the action expert.
- [Variational autoencoder](variational-autoencoder.md) — the VQ-VAE family the depth quantizer belongs to.
- [World model](../world-models/world-model.md) — the heavyweight alternative (per-step rollouts) adaptive depth is positioned against.

## Current state

Single-source concept as of this ingest. On [LIBERO](../../entities/libero.md), MolmoAct2-Think edges MolmoAct2 (**98.1** vs 97.2 avg), with the largest gain (+2.2) on the hardest suite (Long) — evidence the depth pathway is a real, non-incidental gain rather than saturation noise. The **latency claim is viewpoint-dependent**: the paper notes the biggest savings come in third-person setups where the background is largely static; egocentric/mobile views (where the whole scene moves) offer fewer replayable cells. Even so, MolmoAct2-Think runs at only **12.71 Hz** vs. plain MolmoAct2's **55.79 Hz** — adaptive depth reduces but does not eliminate the reasoning tax, leaving open whether the accuracy/interpretability gain justifies ~4× the latency for a given deployment.

## Mentioned in

- [Coconut (Hao et al.)](../../sources/coconut-continuous-latent-reasoning-paper.md) — the language-only version of the trade.
- [MolmoAct2 paper (Fang, Duan et al. 2026)](../../sources/molmoact2-paper.md) — introduces the mechanism.
- [MolmoAct2](../../entities/molmoact2.md) — the model (MolmoAct2-Think variant).
- [DeepJEPA paper](../../sources/deepjepa-scaling-world-models-from-within-paper.md) — adaptive per-transition depth in a JEPA world model; compute follows contact.
