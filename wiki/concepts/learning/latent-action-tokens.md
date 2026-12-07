---
title: Latent action tokens
type: concept
created: 2026-08-04
updated: 2026-12-06
sources: 13
tags: [latent-action-tokens, cross-embodiment, rq-vae, codebook, unit, univla, visual-anchoring, action-representation, humanoid]
---

# Latent action tokens

**Latent action tokens** are discrete codes from a learned codebook that stand in for actions, shared across embodiments. A policy predicts *tokens* rather than joint values; a per-embodiment decoder turns tokens into that robot's controls. The codebook is the interface — and it is **unreadable by construction**.

This is the field's dominant 2026 answer to cross-embodiment transfer, and the direct competitor to a human-readable action vocabulary. See [action representation languages](../../syntheses/agents/action-representation-languages.md).

## Why the field went here

Human video is abundant; humanoid data is scarce. But kinematics don't match — different DoF counts, control modes, action parameterizations. Two older answers both break down:

- **Motion retargeting** (IK solvers mapping human motion onto a specific robot) is *"labor-intensive, unscalable, and often physically inconsistent,"* and case-by-case per morphology.
- **Naive co-training on mixed embodiments** *"forces the model to fit fundamentally different action distributions simultaneously, often leading to embodiment-specific shortcuts rather than shared representations"* ([UniT](../../sources/unit-paper.md)).

The wiki's earliest datapoint on the naive approach is [RT-1](../../sources/rt-1-paper.md), which simply mixed Kuka IIWA bin-picking data into Everyday Robots data and gained **22% → 39%** on new bin-picking tasks. That worked at 2022 scale and two similar arms; UniT's argument is that it stops working at humanoid scale.

## The design space

[UniT](../../sources/unit-paper.md)'s taxonomy of latent-action architectures, which is the clearest available:

| Design | Failure mode |
|---|---|
| **Action-only** — reconstruct proprioception | severe human/robot distribution shift; no external grounding |
| **Vision-only** — infer intent from pixels ([UniVLA](../../entities/univla.md)) | entangles appearance confounders (texture, lighting); misses fine physical detail |
| **Decoupled vision + action** — independent tokenizers | **disjoint vocabularies**; no representational unification |
| **Cross-reconstruction** ([UniT](../../entities/unit.md)) | — |

**Visual anchoring** is UniT's mechanism and its thesis: *"while human and humanoid kinematics differ in structural DoFs, the physical outcomes of their intents share a consistent visual representation."* Three branches (visual, action, fusion) are quantized by a **shared RQ-VAE codebook**, and every token must decode **both** the visual transition and the action chunk. Forcing actions to predict vision anchors kinematics to consequences; forcing vision to predict actions strips appearance confounders. What survives is the intersection — embodiment-agnostic physical intent.

## What the tokens buy

From [UniT](../../sources/unit-paper.md), the wiki's only primary source here:

- **A measurable objective effect** — VLA-UniT 66.7% vs an architecturally identical GR00T baseline at 47.8% on RoboCasa GR1 (n=1,200). **+18.9 pp from the prediction target alone.**
- **~10× data efficiency** — 45.5% on 10% of the data, matching the baseline's full-data 47.8%.
- **Zero-shot task transfer from human video** — an unseen stacking task: baseline **0%**, VLA-UniT with human co-training **60%**, with emergent waist rotation and head turning mirroring the human demonstrations.
- **Denoising.** At σ=0.2 injected noise, [FAST](../../entities/fast-action-tokenization.md) degrades **10.7×**, an action-only RQ-VAE **2.7×**, UniT **1.7×**. Visual grounding discards kinematic variation with no visual correspondence — useful for messy human motion capture.
- **Representation alignment that propagates** — t-SNE shows human/humanoid clusters separate under raw-action conditioning and **overlapping** under UniT, not just at the token layer but inside the downstream VLA and world model.

And a clarifying negative: as a world-model conditioning interface, UniT ≈ raw actions on **single-embodiment** DROID (PSNR 21.32 vs 21.02), and only pulls away under **human-humanoid co-training** (EgoDex 28.06 vs 24.84). **The unified interface pays only when embodiments are actually mixed.**

## The cost

A codebook index is not inspectable, not loggable in human terms, and **not correctable by a human operator mid-episode** — the three things [RT-H](../../entities/rt-h.md)'s language motions buy, where a typed phrase took a policy from 40% to 63%.

> [!warning] The comparison nobody has run
> No work in this wiki evaluates a **readable** and a **latent** action interface on the same robot and the same tasks. UniT doesn't cite RT-H; RT-H's own proposal to bridge [OXE](../../entities/open-x-embodiment.md) embodiments *with language motions* was never executed. The two traditions are answering the same question and not talking to each other — the single clearest open question on the [action representation languages](../../syntheses/agents/action-representation-languages.md) page.
>
> A [behavior tree](../robotics/behavior-trees.md) is the obvious way to have both — latent tokens at the leaves, readable structure above — and nobody has built it either.

> [!note] The model-based alternative to inverse-dynamics labeling (added 2026-09-11)
> Every scheme on this page labels video by predicting actions from frame pairs. [MBRA](../../sources/mbra-paper.md) argues that under heavy label noise this is the wrong objective and offers the one ablation that compares the two: an inverse-dynamics (VPT) relabeler and a multi-step goal-conditioned one both *degrade* as more noisy crowdsourced data is added, while a relabeler trained to reach a distant state through a **differentiable forward model** improves monotonically to 1.000. The catch is stated by the authors: it needs a robot model and a collision proxy, which navigation has (unicycle + monocular depth) and manipulation mostly does not — so the latent-action route remains the manipulation default by necessity, not by evidence.

## Continuous against discrete, on in-the-wild video (2026-10-25)

[Garrido et al. (FAIR, 2026)](../../sources/latent-action-world-models-in-the-wild-paper.md) train latent-action world models on YouTube-scale natural video over a frozen V-JEPA 2 encoder. They compare **sparse**, **noisy (VAE-style)** and **vector-quantized** latent actions:
- **VQ cannot scale its capacity.** It stays near the no-action baseline and renders a person entering a room as *"a blob"*. Continuous constrained latents capture it.
- **On DROID reaching, through a small action→latent controller, discrete is competitive:** Δxyz 0.14–0.18 m, against 0.10 for the best continuous setting and 0.15 for action-labelled V-JEPA 2-AC.
- **So discrete codebooks may be adequate for robot action spaces and a bottleneck only for open-world video.** The paper's DROID numbers are offline, open-loop and picked after seeing the test score.
- **Without a shared embodiment, the learned actions are camera-relative and spatially localised.** The controller needs the current frame, not just the action, to map into them.

## Limits

- **Visual anchoring assumes visible consequences.** Force-dominant, occluded, or in-hand manipulation has intent a shared visual decoder cannot see.
- **The evidence is pick-and-place-shaped** — EgoDex `basic_pick_place` and `pour` carry the transfer results.
- **One primary source for the codebook design space** (UniT). The continuous-vs-discrete comparison above is a second, FAIR one. UniVLA and universal-action-tokenization work are known here only secondhand.

## Related

- [cross-embodiment transfer](cross-embodiment.md) — the umbrella page; codebooks are one of nineteen mechanisms, and pay only when embodiments are actually mixed.
- [UniT](../../entities/unit.md) · [UniVLA](../../entities/univla.md) — the instances
- [Action representation languages](../../syntheses/agents/action-representation-languages.md) — the readable/latent tradeoff in full
- [VLA models](vla-models.md) — where the tokens are predicted
- [FAST](../../entities/fast-action-tokenization.md) — an action tokenizer that is *not* cross-embodiment, and degrades 10.7× under noise
- [World-action model](../world-models/world-action-model.md) — WM-UniT conditions video generation on these tokens

## Mentioned in
- [LaWAM paper](../../sources/lawam-paper.md) — reuses the latent action model's *decoder* as the world model; argues a latent action is most useful after it is expanded into a scene-grounded subgoal; latent actions fail under dominant camera motion.
- [LaWAM (Seeed paper deep-dive)](../../sources/seeed-paper-reading-lawam.md) — continuous, KL-regularised latent actions from frame pairs, distilled into a VLM and decoded to a DINOv3 subgoal.
- [VLA-JEPA (Seeed paper deep-dive)](../../sources/seeed-paper-reading-vla-jepa.md) — latent actions as VLM query tokens that never see the future frame, trained through a world-model loss.- [UniT paper](../../sources/unit-paper.md)
- [Bengio et al. 2003 — A Neural Probabilistic Language Model](../../sources/bengio2003-neural-probabilistic-language-model.md) — the ancestor: a learned lookup table over a discrete alphabet, trained jointly with the task. The readability complaint here is a restatement of its central property — the geometry is learned, so nobody specified what the axes mean. See [distributed representations](distributed-representations.md).
- [Introducing Index (Figure AI)](../../sources/figure-index-announcement.md) — Named as one of the published approaches to the human→robot action-label gap that [Figure's Index](../../entities/figure-index.md) leaves entirely unaddressed while claiming *"the world's largest robot training dataset."*
- [MBRA paper](../../sources/mbra-paper.md) — forward-model relabeling vs inverse-dynamics labeling under heavy noise.
- [Learning Latent Action World Models In The Wild](../../sources/latent-action-world-models-in-the-wild-paper.md) — continuous vs VQ latent actions on in-the-wild video; VQ under-capacity for open-world actions, competitive on DROID reaching.
