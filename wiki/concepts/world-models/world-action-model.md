---
title: World-action model (WAM)
type: concept
created: 2026-06-02
updated: 2026-12-06
sources: 56
tags: [world-action-model, wam, flux-3, video-action-model, frozen-backbone, world-model, vla, forward-dynamics, inverse-dynamics, policy, cosmos, dreamzero]
---

**World-action model (WAM)** — a model that jointly couples a **world model** (it predicts how observations evolve) with an **action model** (it predicts or consumes actions), so that the *same* network can do forward dynamics, inverse dynamics, **and** act as a policy. The distinguishing move versus a plain [VLA](../learning/vla-models.md) is that a WAM explicitly models the **visual consequence** of an action, not just the action itself.

> [!note] The same three modes, stated by a vendor as the shape of a robotics foundation model
> Asked whether [World Labs](../../entities/world-labs.md) will build a foundation model for robotics, [Fei-Fei Li](../../entities/fei-fei-li.md) answers with omni-models — *"it's very likely going to involve the output of actions **in addition to the state of the world**, and we're definitely not ruling this out"* — and [Yunzhu Li](../../entities/yunzhu-li.md) gives the FD/policy split verbatim: *"if you think about **actions as inputs**, that is essentially a **forward simulator**… when the **action is output**, this is essentially a **policy**"*, with the omni-model serving as "a backbone for you to fine-tune into specific robotic applications" ([a16z conversation](../../sources/a16z-worldlabs-scenix-conversation.md)). The taxonomy below was crystallized in research papers; this is the same decomposition arriving as a commercial roadmap.

## Definition

The vocabulary crystallized in 2026 around three conditional modes over a video–action token stream (each action `aₜ` is the transition `vₜ₋₁ → vₜ`):

| Mode | Given (clean) | Predicted (denoised) | Equivalent to |
|---|---|---|---|
| **Forward dynamics (FD)** | actions + context frames | future frames | action-conditioned [world model](world-model.md) / simulator |
| **Inverse dynamics (ID)** | observed frames | the actions that explain them | action recognition / labeling |
| **Policy** | goal/instruction + current frame | actions **and** their expected future frames | a [VLA](../learning/vla-models.md) that also imagines the outcome |

A WAM is therefore a superset of both the "video generator as simulator" ([world-model simulators](world-model-simulators.md)) and the "VLA emits actions" framings — it is one model that can be queried in any of the three directions.

> [!note] A fourth shape: decode actions from a *frozen, general-purpose* generative backbone
> Every WAM above is a model built for robotics. **[FLUX-mimic](../../sources/flux-3-launch.md)** is not: the backbone is [FLUX 3](../../entities/flux-3.md), a commercial **content-creation** model, and actions come from *"a lightweight action decoder on top of intermediate features extracted from the video prediction path."* The three-mode table still applies, but the training story inverts — the world model is trained for video generation and the action capability is **read out** of it.
>
> Two claims from that setup matter here. **Adding actions to the curriculum cost the video model nothing permanent** — human t2v/i2v ratings fell up to 10% and recovered fully after 3,500 steps, which is the cleanest evidence the wiki has that FD and policy *"don't need separate foundations. The same backbone carries both."* And the decoder reportedly beats VLAs **with the backbone completely frozen**, *"a setting where previous VLAs fail to succeed"* — a representation-quality claim, at n = 20 trials.
>
> The class has a name and a paper: **Video-Action Model (VAM)**, from [mimic-video](../../sources/mimic-video-paper.md), which is FLUX-mimic's predecessor and runs on **[Cosmos-Predict2](../../entities/nvidia-cosmos.md)** instead of FLUX 3. Its formulation is two coupled flow-matching models on **independent flow schedules** — a frozen video backbone and a decoder that cross-attends to the backbone's hidden states after layer *k* and functions as an **inverse dynamics model**. The stated division of labour: the backbone absorbs *"the inherent multi-modality of long-horizon planning,"* freeing the decoder for *"the far simpler, unimodal and non-causal problem of inverse dynamics."*
>
> **And a VAM generates no video at inference.** Best autonomous performance comes at **τ_v = 1 — pure noise**, one forward pass, no denoising: *"high-fidelity video reconstruction is not required for performant robot policies."* On ground-truth latents the action-reconstruction optimum sits at τ_v ≈ 0.4 and gets **worse** toward full reconstruction. So the FD mode in the table above is, in this architecture, **never actually run to pixels** — the world model is used as a feature extractor, not as a simulator.
>
> The enabling mechanism is **Self-Flow** ([arXiv 2603.06507](https://arxiv.org/abs/2603.06507)), which puts representation learning inside the generative objective via **heterogeneous per-token noise levels**. Its stated motivation is the standard objection to generative world models — that they learn *"less disentangled representations, which puts a ceiling on their usefulness"* — treated as a fixable property of the loss rather than a reason to abandon the decoder.

> [!note] The sparsest world target yet: predict *where* the scene will change, as tokens
> *(WMA-0 now has its own [source page](../../sources/unifolm-wma-0-project-page.md): a DynamiCrafter video-diffusion backbone with a Diffusion-Policy 1-D UNet head reading its features — 16 frames = 16 actions at 15 Hz — i.e. an early, small VAM that does generate the video in the loop. No numbers were ever published for it.)*
> [Unitree](../../entities/unitree.md)'s [UnifoLM](../../entities/unifolm.md) line ran the FD-mode question in reverse over two generations ([project page](../../sources/unifolm-wla-1-project-page.md)). **WMA-0** (2025-09) was a video-generation world model with a *simulation* mode and a *decision-making* mode — the standard WAM shape above. **WLA-1.0** (2026-09) drops pixel generation entirely: optical flow between consecutive frames is thresholded into a **dynamic-region mask**, a VQ-VAE turns the mask into a fixed-length token string, and the VLM predicts those *future-mask tokens* conditioned on the image plus a task or an action — alongside residual-VQ action tokens, before a flow-matching expert acts. The world model has become a **sparse, discrete auxiliary prediction of the interaction region**, living in the same token stream as the actions.
>
> Read against [mimic-video](../../sources/mimic-video-paper.md)'s finding that a VAM's best policy runs at pure noise — "high-fidelity video reconstruction is not required" — this is the same conclusion arrived at by *choosing the target* rather than by *skipping the decoding*. It also lands on one specific answer to the wiki's [focused research question](../../syntheses/world-models/open-questions-and-research-direction.md) — *what must a robot world model preserve?* — namely **the moving region**, which is close to what an optical-flow-supervised latent would keep and what an appearance-reconstruction latent would bury. Two cautions: no ablation on the page shows the mask objective helps the policy, and the 6B policy itself is unreleased. The discrete cousin of GR00T N1.5's [FLARE](../../sources/groot-n1_5.md) future-latent alignment, and of [π0.7](../../sources/pi07-paper.md)'s subgoal images.

## Key references

- **[Demo-JEPA](../../sources/demo-jepa-paper.md)** (He et al., 2026) — the **policy** row of the table above reached by *planning* rather than by emitting actions: a V-JEPA 2.1 action-conditioned world model, CEM in latent space, and goals supplied by **a different robot's demonstration** via a cross-attention "Dreamer Predictor." Its negative result is the useful part — planning toward the *source's* own future latent fails everywhere, so **a JEPA world model's latent is not embodiment-invariant without an explicit translator**.
- **[mimic-video](../../sources/mimic-video-paper.md)** (mimic robotics / ETH / Berkeley, 2025) — **names the VAM class**; frozen Cosmos-Predict2 + flow-matching IDM decoder via partial denoising. 10× sample efficiency and 2× convergence over an architecturally matched π₀.₅-style VLA, on equivalent data.
- **[FLUX-mimic / FLUX 3](../../sources/flux-3-launch.md)** ([Black Forest Labs](../../entities/black-forest-labs.md) × [mimic robotics](../../entities/mimic-robotics.md), 2026) — the frozen-backbone variant above, and **the only WAM in this wiki running in production**: ECU insertion and seal/cable handling at Audi, 101 ms system reaction time, <80 ms backbone on one RTX 5090.
- **[Cosmos 3](../../sources/cosmos-3-technical-report.md)** (NVIDIA, 2026) — the canonical worked example: a single [MoT](../../sources/cosmos-3-technical-report.md) model does FD / ID / policy across camera, autonomous-vehicle, robot, and egocentric embodiments. Its policy variant (Cosmos3-Nano-Policy-DROID) tops RoboArena, beats π0.5 on RoboLab, and — per the report's **June 2026 revision** — also ranked #1 on **MolmoSpaces** (39.0% oracle success, *All Combined*, 2026-06-20) **submitting the same model and hyperparameters with no benchmark-specific tuning**. Its central empirical claim is that **unified action mid-training** across embodiments and modes produces a *reusable action prior* that accelerates downstream adaptation (LIBERO-10: 24.6% vs 0.0% at 500 iters for mid-trained vs pre-trained init).
- **[DreamZero](../../sources/dreamzero-paper.md)** ([NVIDIA GEAR](../../entities/nvidia-gear.md), Feb 2026). The paper that names the class: *"we use the term World Action Models (WAMs) rather than Video Action Models (VAMs) to reflect that video is just one possible world modeling objective"*. It is a 14B autoregressive Wan2.1 fine-tune with one shared video/action timestep. Real observations replace imagined frames in the KV cache, and it runs at 7 Hz on 2 × GB200. **Learns from diverse, non-repetitive data where VLAs score ~0**: 62.2% vs 27.4% (best pretrained VLA) in unseen environments, and 50% vs 33% for diverse vs repetitive data at equal hours. Its failures are video failures: *"the policy faithfully executes whatever trajectory the video predicts."* DreamZero-Flash (noisy video, clean actions, 1 step) is the training-side counterpart of mimic-video's τ_v = 1 finding.
- **[DreamDojo](../../sources/dreamdojo-paper.md)** ([NVIDIA GEAR](../../entities/nvidia-gear.md)) — the action-conditioned simulator branch of the Dream* line; DreamDojo uses continuous latent actions as a self-supervised proxy.
- **[Genie Envisioner](../../entities/genie-envisioner.md) / GE-Sim2** ([AGIBOT](../../entities/agibot.md)) — introduced a "World Action Model" framework where action is a first-class variable ([announcement](../../sources/agibot-genie-envisioner-2-announcement.md)).

## The compact end of the scale

Every WAM named above is a frontier-scale system — Cosmos 3, the Dream* line, GE-Sim2, and the 5B DriveWAM the AV paper cites as concurrent work. [Sharifullin et al.](../../sources/dit-world-action-model-av-paper.md) occupy the opposite end deliberately: **~5.4M parameters**, a single front camera, 2 Hz, 8-second horizon on [nuScenes](../../entities/nuscenes.md). Their argument for the regime is methodological — *"controlled ablations that isolate individual design factors are tractable at this scale but prohibitively expensive at 5B."*

What that buys, and it is worth having:

- **A necessary-ingredients list for a latent DiT**, arrived at by rejecting hypotheses rather than by ablation sweep: spatial tokens, the *x*₀ objective (ε-prediction *collapses* in compact latents; switching recovers 88.5% of the gap), residual anchoring, and sampling matched to target uncertainty.
- **Controllability measured rather than asserted.** Sweeping steering with fixed noise gives Spearman ρ = **+0.81** for the diffusion model against **−0.18** for a matched regressor, plus a non-circular inverse-control probe. This is the property that separates a *world-action* model from a video model with an action input port, and most WAM papers show it qualitatively at best.
- **A structural diagnosis with a counter-intuitive fix.** Predicting every future token as a residual from the *same* present latent biases the model toward re-rendering the current scene; the model produces texture (0.98× GT) but almost no coherent motion (0.44× GT). Re-parameterizing as a Δt=4 jump with per-step re-anchoring recovers **full motion magnitude (1.02× GT) in a 3× smaller model** — the fix was architectural, not capacity.

> [!note] Read it for the diagnoses, not the artifact
> At FID 162.5 this is nowhere near a usable driving world model, and the provenance is a likely course project. The four ingredients are claimed to transfer upward on the strength of a **2-point, 1-seed** capacity probe. Treat the recipe as a hypothesis about larger systems, not a validated one.

> [!note] Actions may be standing in for the latent variable JEPA never got
> The [original JEPA design](../../sources/dawid-lecun-lvebm-lecture-notes.md) carries a **latent variable `z`** whose job is to represent the residual uncertainty — the many futures compatible with one past — and **no JEPA in this wiki implements it** ([see the JEPA page](jepa.md)). Action conditioning is the obvious candidate for what replaced it: [Balestriero](../../sources/information-bottleneck-ep11-jepa-balestriero.md) puts the two in direct trade — *"if you already have very rich actions, you don't have a lot of uncertainty, then probably you are good enough to not use a latent variable"*, and without them *"you'll just learn to predict the average of all those possible scenarios."*
>
> If that reading is right, it sets the boundary of this architecture rather than praising it: a world-action model is well-posed exactly to the extent that **the action explains the change**. Where actions are coarse, delayed, or partially observed — contact events, other agents, deformable objects — the averaging failure the latent was meant to prevent should return, and there is nothing in the architecture to catch it.

## Code as a fourth stream (added 2026-10-27)

[AW-0](../../entities/aw-0.md) ([paper](../../sources/agentic-world-action-models-aw0-paper.md)) adds a **program** stream to the video+action pair. A three-expert MoT jointly denoises a skill-code slice (masked discrete diffusion), future video (flow matching, Cosmos-Predict2.5 init) and actions, with attention ordered **code → video → action**. By default the code is never executed. It acts as a structured plan that conditions what the model imagines and then does.

What it adds to this page:
- **Semantics is the WAM's weak side, and structure fixes it.** Without code the model scores 32.9 on 8 real tasks. With code read *after* video (V→C→A) it scores less than with code *before* video (C→V→A, 71.1). Letting the plan shape the imagined future is what pays. Code also beats natural-language subgoals on 7/8 tasks.
- **Reconstruction latents are poor planning features, again.** Feeding the code expert Wan2.2 VAE features instead of a ViT costs 15.5 points (55.6 vs 71.1). This is the semantic counterpart of mimic-video's "high-fidelity reconstruction is not required".
- **Pixel foresight is what breaks under visual shift.** On RoboTwin's randomized setting the default AW-0 (20.6%) falls below the VLA π0.5 (27.7%). The hybrid mode, which *executes* the code, recovers to 29.2%, though it was trained on different demos.

The comparison against [DreamZero](../../entities/dreamzero.md) (a pure video+action WAM) is the cleanest in the wiki that isolates *adding a planning stream to a WAM*: 71.1 vs 46.0 real-world rubric, same post-training demos, 3 seeds × 16 rollouts. The pretraining corpora differ, though.

## WAMs on a broad fine-tuning benchmark (2026-11-07)

[RoboDojo](../../entities/robodojo.md) fine-tunes four world-action models, all from **Wan2.2-TI2V-5B**, alongside 26 VLAs on 34 dual-ARX-X5 tasks with 100 demonstrations each:
- **X-WAM:** 3.83% average success, 5th of 30.
- **GigaWorld-Policy:** 3.27%.
- **AHA-WAM:** 2.39%.
- **Fast-WAM:** 2.03%.

The VLA leaders sit at 6.5–8.8%. On Memory, X-WAM has a higher partial-progress score than the explicit-memory EventVLA but a lower success rate. The paper reads this as video prediction encoding *"temporal continuity, object permanence, and task progress"* without *retrieving* sparse evidence once it is out of view ([RoboDojo paper](../../sources/robodojo-paper.md)). It is one data point against the claim that WAMs beat VLAs when data is scarce. DreamZero, the strongest WAM in the wiki, was not tested.

The harness has since grown. [XPolicyLab](../../entities/xpolicylab.md) lists at least ten WAM adapters by name (AHA-WAM, FastWAM, X-WAM, UniWAM, OpenWAM, PatchWAM-Lite, HWM-CogWAM, EWAM, PICA-WAM, PrismWAM) plus a **DreamZero** adapter, all behind the same interface as the VLAs ([XPolicyLab GitHub](../../sources/xpolicylab-github.md)). The WAM-vs-VLA comparison on RoboDojo can now include DreamZero, but as of 2026-11-07 no such result is in the wiki.

## A flagship policy line becomes a WAM (2026-11-09)

[GR00T 2](../../sources/gr00t-2-whitepaper.md) replaces a shipped VLA line with a WAM. It predicts future video and actions in one 2B transformer initialised from Cosmos-Predict2.5-2B.

**Against the [RoboDojo](../../entities/robodojo.md) data point above**, NVIDIA reports GR00T 2 at 35.5% on the three-bank RoboDojo evaluation, against 34.97% for the VLA WALL-OSS-1.0-lite and 29.64% for the WAM Awomo-0.5 (Table 31). A 0.5-point lead is a tie. It does remove RoboDojo as evidence that WAMs must trail VLAs, but its scores are self-reported and the training data is far larger than RoboDojo's 100 demonstrations per task.

**What the report adds for the WAM thesis.**
- Video prediction gives human footage a training target even without robot actions. Real-robot success rises from 18% to 41% with more human video, with robot data fixed.
- With simulated data added, Turbo goes from 6.7% to 63.3% on an out-of-distribution G1 task and GR00T 1.7 reaches 40%, over 30 trials each. The authors call this suggestive (Fisher p ≈ 0.12).
- **Human-only tasks are the cleanest WAM-vs-VLA comparison in the report** (App. B.1.5). Trained on retargeted human demonstrations plus robot play data, GR00T 2 succeeds on 10–65% of trials across four lab tasks (65%, 30%, 10% and 50%). GR00T 1.7, a VLA pretrained on the same data, gets 0% even with 10 robot demonstrations. The proposed mechanism: video prediction learns *what changes in the scene*, which people and robots share, and play data teaches *how this robot causes it*. Conditioned on a robot frame, the model draws robot hands doing tasks only people demonstrated. The backbones also differ, and n = 20 per task.
- **The appearance gap closes but the camera-geometry gap doesn't** (App. E.3). Human arms and a handheld gripper in training don't block transfer to YAM. A wrist camera with the wrong field of view drops long-horizon success to 0%.

**What it leaves open.** The authors say it is *"unclear whether prediction helps mainly as a training signal or also as imagination at inference time."* The higher-compression Turbo loses half its dexterous success (68.6% to 34.3%) but only 6.7 points on grippers, which suggests the visual detail required depends on the body and task. GR00T 2 also exposes a WAM API for agents, a different coupling from [AW-0](../../sources/agentic-world-action-models-aw0-paper.md), which places code inside the WAM.

## An open-weight WAM from a video-generation lab (2026-11-12)

[Praxis-1](../../entities/praxis-1.md) from [Runway](../../entities/runway.md) is the first WAM in this wiki released under **Apache 2.0** with weights, fine-tuning code and an SO-101 checkpoint. It scores **46.2% on RoboLab-120**, the best WAM there, ahead of FLUX 3 Action (42.9%), Cosmos 3 Nano (36.8%) and DreamZero (25.7%). It still sits below two LLM agents and two closed policies ([technical report](../../sources/runway-praxis-1-technical-report.md)).

**What it adds to the thesis on this page.**
- **The separate action expert won on cost.** A 314M expert cross-attends into eight backbone layers while the backbone imagines the next chunk. Putting action tokens inside the backbone, as Cosmos 3's MoT does, made no measurable difference (+0.01 cm) and cost more. This is one data point on the FD/policy coupling question, measured offline only.
- **The imagined future is where the error is.** Given the true future video, action error falls from **5.71 cm to 1.14 cm**. Look-alike-object failures are *"usually already visible in the imagined video"*. This is the clearest direct evidence in the wiki that the video half of a WAM limits the action half, and it matches DreamZero's "failures are video failures".
- **Video loss is kept through every stage**, and about 30% of joint mid-training stays video-only. This is the same choice as GR00T 2, and the opposite of FLUX-mimic's frozen backbone.
- **The predicted future can score itself.** A small head on the frozen model predicts real-robot success at AUROC 0.77 (earlier model). This is a first step toward the self-improvement loop the WAM framing promises.

The WAM-over-FLUX-3-Action margins (3.3 pp sim, 8 pp real) are not statistically separable at the reported sample sizes. The lead over open VLAs (π0.5 28.0%, GR00T N1.6 7.3%) is.

## Training signal or inference-time imagination? (2026-12-06)

GR00T 2's authors left it *"unclear whether prediction helps mainly as a training signal or also as imagination at inference time."* Three models answer by construction. With the full video WAMs they form a ladder of how much future survives to deployment.

| Model | Future target in training | Future at inference | Reported cost per chunk |
|---|---|---|---|
| [VLA-JEPA](../../entities/vla-jepa.md) | frozen V-JEPA 2 features | **none**; encoder and predictor dropped | four Euler steps of the action head |
| [Fast-WAM](../../entities/fast-wam.md) | Wan2.2 video latents | **none**; future tokens deleted | 190 ms (RTX 5090D V2); 486 ms and 23.7 GB (A100) |
| [LaWAM](../../entities/lawam.md) | frozen DINOv3 features | **one subgoal feature map**, one forward pass | 187 ms and 6.0 GB (A100) |
| GR00T 2 / [Praxis-1](../../entities/praxis-1.md) / Cosmos 3 policy | video latents | **full joint denoising** | 153 ms (GR00T 2, RTX 5090); 522 ms (Praxis-1, H100) |

> [!note] Sources
> First written from [Seeed's paper deep-dives](../../entities/seeed-studio.md); checked against the three papers the same day ([Fast-WAM](../../sources/fast-wam-paper.md), [LaWAM](../../sources/lawam-paper.md), [VLA-JEPA](../../sources/vla-jepa-paper.md)). The costs are from different hardware and are comparable only where the GPU matches.

**Evidence that prediction is mainly a training signal.**
- [Fast-WAM](../../sources/fast-wam-paper.md) holds the framework fixed and varies one thing. Removing video *generation* moves LIBERO by −0.4 to −0.9 points and RoboTwin by +0.5 to +1.2. Removing video *training* costs 4.1 and 8.0 points. Its attention mask is the mechanism: actions never read future tokens, so nothing is lost when those tokens go.
- On Fast-WAM's real towel-folding task, dropping video co-training cuts success to 10%, while the three co-trained variants stay close together.
- [VLA-JEPA](../../sources/vla-jepa-paper.md) gains 16.6 points on LIBERO-Plus from human video with no world model running at deployment.
- In [LaWAM](../../sources/lawam-paper.md)'s own ablation, removing the distillation loss (3.0 points) costs more than removing the subgoal input (1.8).
- This extends [mimic-video](../../sources/mimic-video-paper.md)'s finding above that the best policy runs with the video at pure noise.

**Evidence that the future matters at inference.**
- [Praxis-1](../../sources/runway-praxis-1-technical-report.md)'s oracle test: action error falls from 5.71 cm to 1.14 cm given the true future.
- LaWAM's subgoal input is still worth 1.8 points on a benchmark at 96%. And a future-prediction loss whose output is *not* consumed scores **below** having no such loss (94.6 against 95.2 for distillation alone; the VLA-JEPA-style "future prediction only" row is 93.4). In that architecture prediction pays only when it is used.
- Fast-WAM's future-generating variants do win on LIBERO, by under a point.
- **Fast-WAM's tie is a tie of means.** Per task, imagining the future changes RoboTwin success by tens of points in both directions (Open Microwave 62 without, 3 with joint denoising; Place Mouse Pad 83 without, 96 with). Whatever imagination does, it is not nothing.
- **In another lab's hands Fast-WAM is weak on real robots**: 6% on an eight-step table-clearing task against 28% for π0.5 and 42% for LaWAM ([LaWAM paper](../../sources/lawam-paper.md); a competitor's fine-tune, intervals overlap for the top two but not for Fast-WAM).

**A third controlled comparison points the other way (added 2026-12-06, secondary only).** [Long-WAM](../../sources/seeed-paper-reading-long-wam.md) runs the same three-way test inside its own framework, as relayed by Seeed:

| Variant | LIBERO | LIBERO-Long | RoboTwin |
|---|---|---|---|
| No future prediction | 97.3% | 94.5% | 92.0% |
| Joint co-denoising | 97.8% | 95.8% | 93.6% |
| Predict future latents, then act | 99.5% | 99.5% | 94.4% |

Here imagining the future at inference is worth 2.2 points on LIBERO, 5.0 on its long suite and 2.4 on RoboTwin, where Fast-WAM found it worth about zero. Three differences could explain the gap, and the Seeed page cannot separate them: Long-WAM's video backbone is pretrained **autoregressively** and conditions on up to 2.4 s of history; its future latents are only partly denoised; and it is unclear from the secondary whether the "no future prediction" row keeps video co-training, which is the variable Fast-WAM isolated. It also reports 19 of 20 on dynamic cup stacking against 0 for Fast-WAM in its own setup. **So "training signal only" is one framework's result, not a settled property of WAMs.** The Long-WAM paper is not ingested.

[LingBot-VA](../../sources/seeed-paper-reading-lingbot-va.md) adds a constraint from the other side: running imagination asynchronously to hide its latency costs 2.5 points even with re-grounding on fresh observations, and 18.6 without (92.9 → 90.4 → 74.3 on RoboTwin Easy).

> [!note] The wiki's reading: these are answers to different questions
> The oracle test shows a *correct* future is highly informative. It does not show that the model's *own* imagined future adds anything, because that future is computed from the same observation and the same weights as the action. Fast-WAM's result is that, on LIBERO and RoboTwin, this computation can be folded into the shared weights. The two fit together: imagination helps to the extent it is right, and when it is wrong the policy *"faithfully executes whatever trajectory the video predicts"* ([DreamZero](../../sources/dreamzero-paper.md)).
>
> Where the answer could still differ is untested. Both Fast-WAM benchmarks are near ceiling, the paper has no seeds or intervals, and it omits the outer autoregressive loop that DreamZero-style WAMs use. No one has run the deletion on [RoboLab](../../entities/nvidia-robolab.md) or [RoboDojo](../../entities/robodojo.md), on tasks with several valid futures where committing to one may coordinate a long chunk, or on the uses that need the rollout itself: returning the imagined video to an agent, or scoring it to predict success.

**For a small on-robot computer the practical consequence is direct.** If the training-signal reading holds, the video half of a WAM is a training cost, not a deployment cost, and a 2B-class policy with a latent or absent future (LaWAM at 2.3B and 6 GB, VLA-JEPA on a 2B VLM) is the relevant size class. Two cautions. A deleted-future policy built on a video backbone is still large: Fast-WAM runs the 5B video DiT every chunk and peaks at 23.7 GB. And LaWAM's authors say its latent actions break down when camera motion dominates, which *"limits the present formulation for humanoid or mobile robots"*. None of the three papers reports a result with a moving main camera.

## Related concepts

- [World model](world-model.md) — the FD direction is exactly an action-conditioned world model.
- [VLA models](../learning/vla-models.md) — the policy direction; a WAM is a VLA that also models consequences. LeCun's "VLA are doomed (no planning)" critique is partly what a WAM's consequence-modeling answers from inside the generative-video camp.
- [World-model simulators](world-model-simulators.md) — FD-as-simulator.
- [Joint-Embedding Predictive Architecture](jepa.md) — the *latent-prediction* alternative; JEPA + a planner is the JEPA-side analogue of a WAM, but predicts embeddings rather than pixels/actions jointly.

## Current state

As of mid-2026 the strongest published WAMs are generative-video / diffusion models (Cosmos 3, the Dream* line, GE-Sim2) — i.e. they live on the **pixel-prediction** side of the [generative-video vs JEPA](../../syntheses/world-models/generative-video-vs-jepa-world-models.md) split. Cosmos 3 is the first to show a WAM's policy mode reaching SOTA across **three** benchmarks — a sim benchmark (RoboLab), a real-world crowdsourced one (RoboArena), and a controlled-variation generalization suite ([MolmoSpaces](../../sources/cosmos-3-technical-report.md#molmospaces--the-third-benchmark-added-in-the-june-revision), added in the report's June revision) — the last **without benchmark-specific tuning**. That no-retuning detail is the clearest evidence that the FD+ID+policy unification pays off rather than just adding cost, since it is the cross-benchmark transfer the thesis actually predicts. Whether jointly modeling the visual consequence improves *deployment* robustness over a pure action head, at fixed compute, is not yet isolated.

By December 2026 the open question had shifted from *whether* video prediction helps to *when it has to run*: Fast-WAM, VLA-JEPA and LaWAM all get the benefit with no video generated at inference (see the section above). The evidence is from near-ceiling benchmarks and tabletop setups.

By November 2026 the architecture had reached a flagship product line. [GR00T 2](../../sources/gr00t-2-whitepaper.md) reports broad real-robot WAM results on NVIDIA's own evaluation, with code promised for December.

## Mentioned in

> [!note] Curated list — 55 source pages link here; the ones below are those that shaped this page.

- [Long-WAM (Seeed paper deep-dive)](../../sources/seeed-paper-reading-long-wam.md) — the counter-result: predicting future latents before acting is worth 2 to 5 points in its own controlled comparison.
- [LingBot-VA (Seeed paper deep-dive)](../../sources/seeed-paper-reading-lingbot-va.md) — the autoregressive video-then-action baseline everyone times; asynchronous-inference ablation.
- [FLUX 3 Action (Seeed paper deep-dive)](../../sources/seeed-paper-reading-flux-3.md) — reads a BFL report describing joint denoising in a shared trunk, not the frozen-backbone design recorded above for FLUX-mimic.
- [Fast-WAM paper](../../sources/fast-wam-paper.md) — the primary for the controlled test, including the per-task spread behind the tied means.
- [LaWAM paper](../../sources/lawam-paper.md) — the primary: 187 ms and 6 GB, the ablation separating "predict" from "predict and use", and the moving-camera limitation.
- [Fast-WAM (Seeed paper deep-dive)](../../sources/seeed-paper-reading-fast-wam.md) — the controlled test: video co-training matters, test-time video generation barely does.
- [LaWAM (Seeed paper deep-dive)](../../sources/seeed-paper-reading-lawam.md) — a latent subgoal in DINOv3 space instead of video; 98.6% LIBERO at 187 ms.
- [VLA-JEPA (Seeed paper deep-dive)](../../sources/seeed-paper-reading-vla-jepa.md) — the world model as a training-time teacher only.
- Seeed deep-dives on [GR00T 2](../../sources/seeed-paper-reading-gr00t-2.md), [Cosmos 3](../../sources/seeed-paper-reading-cosmos-3.md) and [Praxis-1](../../sources/seeed-paper-reading-praxis-1.md) — secondaries on primaries already here; the GR00T 2 one corrected this page's count of human-only lab tasks.
- [LeRobot v0.7.0 release](../../sources/lerobot-v0-7-0-release.md) — seven world action models now ship in LeRobot, with a training stack rebuilt for 5–20B models.
- [Introducing Embo](../../sources/embo-introducing-embo.md) — a $110M seed for a from-scratch video-and-action model trained by RL in imagination; nothing shown yet.
- [History-Guided Video Diffusion (DFoT)](../../sources/history-guided-video-diffusion-paper.md) — sampling-time score composition (History Guidance) as a control knob for action-conditioned video models; physical-robot IL result (83%) composing memory + reactivity behaviors never co-present in training data.
- [Cosmos 3 Technical Report](../../sources/cosmos-3-technical-report.md)
- [Develop Physical AI with NVIDIA Cosmos 3 (HF blog)](../../sources/nvidia-cosmos-3-hf-blog.md)
- [AGIBOT Genie Envisioner 2.0 Announcement](../../sources/agibot-genie-envisioner-2-announcement.md)
- [Sharifullin, Jiang & Chew 2026 — Diffusion Transformer World-Action Model for AV Scene Prediction](../../sources/dit-world-action-model-av-paper.md) — the compact-scale end; controllability measured (ρ = 0.81 vs −0.18); the shared-anchor motion diagnosis.
- [Robot Research Direction (first-party notes)](../../sources/robot-research-direction-notes.md) — restates this page's *actions are doing `z`'s job* reading as open question #5, and picks it as one of three experimentally reachable directions.
- [UnifoLM-WLA-1.0 project page](../../sources/unifolm-wla-1-project-page.md) — the mask-token world target; WMA-0 → WLA-1.0 as a two-generation retreat from pixel generation.
- [UnifoLM-WMA-0 project page](../../sources/unifolm-wma-0-project-page.md) — a 2025 DynamiCrafter-based VAM with decision-making and simulation modes; the generation Unitree then abandoned.
- [ViNT paper](../../sources/vint-paper.md) / [NoMaD paper](../../sources/nomad-paper.md) — the navigation-scale instance of pixels-vs-actions: a 318M subgoal-image diffusion model replaced by a 19M action-diffusion policy, +21 points on exploration.
- [Post-train Cosmos 3 Edge](../../sources/nvidia-cosmos3-edge-post-training-blog.md) — the WAM property at the API: the on-robot policy server can return the model's **imagined rollout alongside the action chunk**; and the cost of making a 4B WAM into a policy (~17.4K GB200-hours).
- [AW-0 paper](../../sources/agentic-world-action-models-aw0-paper.md) — a code expert inside a WAM; C→V→A joint denoising; 71.1 vs 46.0 (DreamZero) on 8 real tasks; default mode loses to π0.5 under randomization.
- [DreamZero paper](../../sources/dreamzero-paper.md) — names WAMs (vs "VAMs"); 14B AR Wan2.1 fine-tune; diverse-data learning where VLAs score ~0; 7 Hz on 2 × GB200; failures are video failures.
- [RoboDojo paper](../../sources/robodojo-paper.md) — four Wan2.2-based WAMs fine-tuned on a broad bimanual suite, all below the top VLAs (best X-WAM 3.83% vs 8.80%).
- [XPolicyLab GitHub](../../sources/xpolicylab-github.md) — ten-plus WAM adapters and DreamZero behind one harness with the VLAs.
- [Praxis-1 technical report](../../sources/runway-praxis-1-technical-report.md) — open-weight 27B MoE WAM; separate action expert vs MoT measured; oracle-vs-deployment error locates the bottleneck in the imagined video; RoboLab-120 46.2%, best WAM.
