---
title: World model
type: concept
created: 2026-05-07
updated: 2026-11-29
sources: 89
tags: [world-model, model-based-rl, planning, prediction, dreamer, jepa, generative-video, omnimodal, world-action-model, history]
---

**World model** — a **learned predictive model of environment dynamics**: given the current state (or observation) and an action, predict the next state (or observation). The umbrella term covers a wide range of approaches that all share this functional definition. Used for **planning**, **policy improvement** (model-based RL), **imagination**, and **representation learning**.

> [!note] Two taxonomies, cutting across each other
> This page sorts world models by **architecture** (what they predict, and how). The [functional taxonomy](world-model-functional-taxonomy.md) — **renderer / simulator / planner** — sorts them by **role**, and is the frame policy discussion has adopted ([HAI brief](../../sources/hai-world-model-spatial-intelligence-brief.md)). The capability they compose into is [spatial intelligence](spatial-intelligence.md); whether any of them is *valid for its intended use* is [world-model evaluation](world-model-evaluation.md).

> [!note] Distinct from [World-model simulators](world-model-simulators.md)
> This page covers the **broad concept** of a learned dynamics model. The companion concept page [world-model-simulators](world-model-simulators.md) is narrower — it specifically addresses world-models-used-as-simulators (i.e. drop-in replacements for traditional rigid-body simulators in agentic-robotics workflows). Many world models in the broader sense (Dreamer-class model-based RL, MuZero) are not "simulators" by that narrower definition.

## Three eras of the term — and why the field cannot agree on a definition

Three days of the [2026 World Modeling Workshop](../../sources/chicago-booth-world-modeling-workshop-2026.md) failed to produce one definition, and [Kawin Ethayarajh](../../entities/kawin-ethayarajh.md)'s [closing remarks](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md) explain why: **the phrase has meant three different things across eighty years, and all three usages are still live.**

| Period | "World model" meant | Representative work |
|---|---|---|
| **1940s–1980s** | A **symbolic description** of the world, typically **specified by hand** | Winograd's SHRDLU (1970); **Cyc** — *"scale ontologies the hard way, one relation at a time"* |
| **1980s–2010s** | A **probabilistic model** of how the world changes | Judea Pearl on probabilistic reasoning; **Sutton's Dyna**; HMM part-of-speech tagging on the language side |
| **2012–** | A **deep network** predicting observations, consequences, and/or affinities between states | everything on the rest of this page |

[LeCun](../../entities/yann-lecun.md) holds a **narrower fourth position**: a neural world model that is also **separate from any actor in that world** — which is why "is a policy with an internal state a world model?" gets different answers from different people in the same room.

**The prehistory reaches further back than the ML literature admits.**

- **Epictetus, c. 125 CE** — *premeditatio malorum*. Anticipate the rowdy bathhouse, imagine yourself experiencing it, and you can *"enjoy bathing unperturbed."* Planning against an internal model of a situation, as a Stoic exercise.
- **Tolman's rats.** Trained to a reward down a fixed path; then placed in a maze where that path is sealed and many alternatives open. **38% — a large plurality — take the most direct route to the reward**, which they have never traversed. They built a **cognitive map**, not a policy. (See [David Klindt](../../entities/david-klindt.md) for the Tolman–Honzik latent-learning argument in its modern JEPA form.)
- **SHRDLU (1970)** — a near-perfect model of a tiny world, manipulable in natural language, including a mechanism for admitting ignorance and being taught (*"a steeple is a pyramid on top of a block"* → *"okay, I get what a steeple is"*). Ethayarajh's verdict is aimed at the present: *"much in the way of LLM psychosis nowadays, people were really amazed by this program"* and concluded scale would finish the job. *"Turns out this was kind of a dead end — but it was still a very important milestone."*

**Post-2012 the field forks**, on a premise he attributes to Sutskever — *make the whole world in distribution*:

- **Scaling language** — humans have a world model, it is crystallized in language, so predict the next token. word2vec → LLMs.
- **Scaling experience** — you must go into the world, or a simulation of it. MuZero, Tesla Autopilot, XLand.

Today's practice occupies all four cells (real/synthetic × language/experience), with **humanoid robots in homes** named as the real-experience collection strategy — *"as slightly terrifying as that might be"* — under Amodei's **"big blob of compute"** framing, in which the provenance of the data is secondary to growing the compute.

> [!warning] One claim from the remarks that this wiki cannot source
> That **DeepMind's bet on scaling experience is part of why Google fell behind on language models.** Stated as fact in a closing summary; plausible and widely repeated, but unsupported by anything here.

**Three questions he leaves open**, which are a fair map of what this wiki's world-model pages actually argue about: (1) **explicit vs implicit** — is a language-learned implicit world model sufficient, and can theory settle it; (2) **latent vs observation space**; (3) **adaptation** — *"as we release more and more AI into the wild, the world is going to adapt in response to the rise of AI."* The third generalizes [Day 2's reflexivity problem](../../sources/chicago-booth-world-modeling-workshop-2026-day2.md) out of finance: every domain acquires the property that made markets hard, so [world models for financial markets](../../syntheses/society/world-models-for-financial-markets.md) reads as an early case study rather than a special case.

## Functional definition
A world model is any function `f` learned from data such that `s_{t+1} = f(s_t, a_t)` — possibly with stochasticity, possibly partial observability, possibly in a latent representation. The state space, action conditioning, and prediction target vary widely:

| Axis | Range |
|---|---|
| **Prediction target** | Pixels (generative video) ↔ latent representation ([JEPA](jepa.md)) ↔ scalar value (Dreamer's `h_t`) |
| **Action conditioning** | None (observation-only video models) ↔ action-as-input (most useful variants) |
| **Stochasticity** | Deterministic ↔ probabilistic ↔ ensemble |
| **Time horizon** | Single-step ↔ multi-step ↔ open-ended rollout |
| **Training signal** | Reward-based (Dreamer) ↔ self-supervised reconstruction ↔ contrastive / latent prediction |
| **Encoder** | Frozen pretrained ([DINOv2](../../entities/dinov2.md) in [DINO-WM](../../entities/dino-wm.md)) ↔ end-to-end ([LeWM](../../entities/leworldmodel.md)) ↔ co-trained with policy |
| **Use** | Planning (MPC, search) ↔ model-based RL training ↔ representation learning |

## Major design points represented in this wiki

- **Generative video world models**: predict pixels. Examples: [NVIDIA Cosmos](../../entities/nvidia-cosmos.md), [Genie Envisioner](../../entities/genie-envisioner.md), the **[Waymo World Model](../../sources/waymo-world-model.md)** (autonomous-driving domain; built on [Genie 3](../../entities/genie-3.md); notably generates **camera + lidar**, not just RGB), and **[DreamDojo](../../sources/dreamdojo-paper.md)** (NVIDIA GEAR, ICML 2026 Spotlight; 14B-param Cosmos-Predict2.5 derivative pretrained on **44,711 hr of egocentric human video** — the largest WM-pretraining corpus to date; Self-Forcing distillation hits 10.81 FPS real-time). Expensive to train and use at planning time, but produce inspectable rollouts. Treated as simulators in the agentic-robotics workflow ([world-model-simulators](world-model-simulators.md) concept).
- **Omnimodal world models / [world-action models](world-action-model.md)**: predict pixels **and** actions in one network. **[Cosmos 3](../../sources/cosmos-3-technical-report.md)** (NVIDIA, June 2026) is the canonical instance — a dual-tower Mixture-of-Transformers (AR reasoner + diffusion generator) jointly modeling language/image/video/audio/action, queryable as a VLM, video generator, forward-dynamics model, inverse-dynamics model, or video-action policy. Still a pixel-predictor (generative-video family), but it folds the world model, the VLM, and the policy into a single model — see the [WAM concept](world-action-model.md).
- **JEPA / latent-prediction**: predict the *representation* of the next state, not pixels. End-to-end examples: [V-JEPA 2](../../entities/v-jepa-2.md), [LeWorldModel](../../entities/leworldmodel.md), [PLDM](../../entities/pldm.md); frozen-feature variants ([DINO-WM](../../entities/dino-wm.md), [JEPA-WMs](../../entities/jepa-wms.md)) are listed below. ~100× cheaper than pixel-prediction; harder to inspect; LeWM reports up to 48× faster planning than foundation-model-based world models.
- **Frozen-foundation-feature world models**: use [DINOv2](../../entities/dinov2.md) (or similar) as a frozen encoder; learn only a predictor on top. Examples: [DINO-WM](../../entities/dino-wm.md), [DINO-world](../../entities/dino-world.md), [JEPA-WMs](../../entities/jepa-wms.md) (likely). Trades off representation quality for training simplicity.
- **Reward-conditioned model-based RL**: predict in a latent space optimized for reward and/or value prediction. Two flavors now filed:
    - **Generative-WM MBRL**: [Dreamer / DreamerV3](../../entities/dreamer.md) ([source](../../sources/dreamer-v3-paper.md)) — pixel/state reconstruction + actor-critic trained "in imagination." Two 2025–26 refinement axes now ingested: **backbone wall-clock** ([S5WM](../../sources/s5wm-paper.md): RSSM→S5, 4× faster, real quadrotors) and **prediction objective** ([EAWM](../../sources/eawm-paper.md): event segmentation instead of raw frames, +10–45%, ICLR 2026 SOTA).
    - **Decoder-free MBRL**: [TD-MPC / TD-MPC2](../../entities/td-mpc.md) ([source](../../sources/td-mpc2-paper.md)) — implicit latent dynamics + local MPC + TD-bootstrapped value. Architecturally adjacent to JEPA.
  Both cited as baselines in [LeWM](../../sources/leworldmodel-paper.md).
- **[Code world models](code-world-model.md)**: the model is a **program** an LLM writes from rules text plus a few trajectories, refined until it reproduces every observed transition, and then searched with MCTS. [Lehrach et al. 2025](../../sources/code-world-models-general-game-playing.md) (DeepMind) learned five perfect-information games exactly in 2–17 LLM calls and extended the approach to hidden information. It is checkable against data in a way no latent model is, but so far it covers only discrete, exactly-ruled worlds.

## Common training challenges
- **Representation collapse** — without anti-collapse mechanisms, encoder + predictor can learn trivial constants. Solutions vary by family: EMA targets (V-JEPA), stop-gradient, frozen encoders (DINO-WM), regularizers (LeWM's SIGReg).
- **Sim-to-real gap** — pixel-level world models trained on sim or video may not transfer to real-world dynamics (in the action-conditioned case). Latent-prediction sidesteps this *if* the encoder is invariant to surface details.
- **Compounding error** — multi-step rollouts in any world model accumulate error. Most robotics-relevant world models use short horizons (5–20 steps in MPC) or recurrent state structure.
- **Action-conditioning data scarcity** — pretraining can be observation-only at internet scale, but action-conditioned post-training requires action-labeled data ([DROID](../../entities/droid.md)'s 350 hr is the standard).

## Why "world model" matters as agentic-robotics terminology
- **Bridges representation learning and planning.** A good world model is *both* a strong representation and a usable planner — you don't have to pick.
- **Decouples policy from environment.** Train a world model once on broad data; plan against it for any task. The promise of zero-shot capability transfers (e.g. [V-JEPA 2](../../entities/v-jepa-2.md)'s zero-shot Franka).
- **Substitutes for simulators in some pipelines.** If the world model is good enough, you don't need a hand-built simulator — see [world-model-simulators concept](world-model-simulators.md) and [the paradigm comparison](../../syntheses/world-models/generative-video-vs-jepa-world-models.md).

## Common confusions
> [!warning] "World model" ≠ "world foundation model"
> Some sources (notably NVIDIA marketing for Cosmos) use "world foundation model" for very-large pretrained generative video models. That's a *type* of world model, not a synonym. This wiki uses "world model" as the umbrella term and qualifies with paradigm names (generative-video, JEPA, frozen-feature, model-based-RL).

> [!warning] "World model" ≠ "world simulator"
> [AGIBOT marketing](../../sources/agibot-genie-envisioner-2-announcement.md) sometimes uses "world simulator" to describe Genie Envisioner 2.0. By this concept page's vocabulary, that's a generative-video world model being used in a simulator role — see [world-model-simulators](world-model-simulators.md).

## Not the same as geometric mapping

A separate tradition builds a model of the environment for a different purpose — see **[visual relocalization and mapping](../robotics/visual-relocalization-and-mapping.md)**. World models answer *"what happens if I act"*; SLAM and relocalization answer *"where am I, and what shape is this place."* Different outputs, different failure modes (compounding prediction error and hallucination vs drift and loop-closure failure), different evaluations. Complementary rather than competing — and **this wiki has essentially no source that uses both together.**

## A fifth position: simulator, generative, stateful — the GLP critique (2026-09-07)

[Critique of World Model](../../sources/critique-of-world-model-paper.md) ([Xing](../../entities/eric-xing.md), Deng & Hou, [MBZUAI](../../entities/mbzuai.md)/CMU) adds a position the table above did not have. Its definition — *"a generative model that simulates the possibilities in diverse scenarios … for purposeful reasoning and acting"* — agrees with the [functional taxonomy](world-model-functional-taxonomy.md) that a WM is a **simulator, not a renderer**, then breaks with the JEPA line on how to build one. It reads [LeCun 2022](../../sources/lecun2022-path-towards-ami.md) as five "common wisdoms" (sensory-first data, continuous states, encoder–encoder, latent loss, MPC) and argues the opposite of each: all modalities with language as the densest; a **stateful**, mixed discrete/continuous state; an encoder–**decoder** bottleneck around a hierarchical LLM-plus-diffusion backbone ([GLP](generative-latent-prediction.md)); a generative loss; and **RL on simulated experience** rather than per-step MPC. The named instantiation is [PAN](../../entities/pan-world-model.md), previewed only.

Two of its arguments the wiki should keep regardless of the architecture verdict: JEPA's recursive latent prediction is **functionally autoregressive and deterministic** (a Dirac-delta transition), so it inherits error accumulation without a decoder's diagnostic; and a **semantic encoder discards what was rare in training**, which is exactly the high-stakes case. Its weakest: Proposition 1 (bare latent loss collapses) attacks a target the [anti-collapse lineage](../../syntheses/world-models/ssl-anti-collapse-lineage.md) settled years ago. The essay has no experiments.

On the other side of the same table, [Group-Structured Latent Space](../../sources/group-structured-latent-space-paper.md) (Delliaux, Vu, François-Lavet, [van der Pol](../../entities/elise-van-der-pol.md), Rachelson) extends the **abstract-MDP** branch (C-SWM, PRAE, DeepMDP): decoder-free, InfoNCE-trained, and with the environment's symmetry built into the **topology** of the latent — a circle for orientation, R² for position — so the transition is an additive group action. See [geometric priors](../learning/geometric-priors-and-equivariance.md).

## Related
- [Belief states and mixed states](belief-states-and-mixed-states.md) — the POMDP belief: the only sense of "the state of a world model" that admits a theorem. Carries [Blackwell's 1957](../../sources/jurgens-crutchfield-hmp-entropy-rate.md) result and [Vafa et al.](../../sources/vafa-world-model-implicit.md)'s Myhill-Nerode coherence metrics, which show near-perfect task performance coexisting with an incoherent world model.
- [World-model simulators](world-model-simulators.md) — narrower companion concept (world-model as drop-in simulator replacement).
- [Joint-Embedding Predictive Architecture](jepa.md) — one design point under this umbrella.
- [World-action model (WAM)](world-action-model.md) — the FD/ID/policy unification (Cosmos 3, Dream*, GE-Sim2).
- [Generative-video vs JEPA world models](../../syntheses/world-models/generative-video-vs-jepa-world-models.md) — synthesis comparing two major design points.
- [Why JEPA research skips the simulator stack](../../syntheses/world-models/why-jepa-research-skips-the-simulator-stack.md) — synthesis on a JEPA-specific question.
- [World-model functional taxonomy](world-model-functional-taxonomy.md) / [spatial intelligence](spatial-intelligence.md) / [world-model evaluation](world-model-evaluation.md) / [world-model governance](../safety/world-model-governance.md) — the role-based, capability, measurement, and policy views of the same object.

## Mentioned in

> [!note] Curated list — **89** source pages link here; the ones below are those that shaped this page.

- [Introducing Embo](../../sources/embo-introducing-embo.md) — a $110M seed on the world-model-first route to general robots, from Dreamer's author.
- [Code World Models for General Game Playing](../../sources/code-world-models-general-game-playing.md): the world model as an executable program, and the strictest accuracy check of any world model in this wiki.
- [HAI Issue Brief — The World Model and Spatial Intelligence Era](../../sources/hai-world-model-spatial-intelligence-brief.md) — the policy-facing definition (action-conditioned prediction; counterfactual reasoning as the central goal) and the renderer/simulator/planner frame
- [Wake-Sleep Paper (Hinton et al., 1995)](../../sources/wake-sleep-paper.md) — the sleep phase trains on model-generated "fantasies" — the 1995 ancestor of learning-in-imagination, complete with its stated failure mode (fantasy distribution ≠ data distribution)
- [A Path Towards Autonomous Machine Intelligence (LeCun, 2022)](../../sources/lecun2022-path-towards-ami.md) — canonical LeCun position paper; argues for configurable world model + hierarchical JEPA as the substrate
- [V-JEPA 2 Paper](../../sources/v-jepa-2-paper.md)
- [LeWorldModel Paper](../../sources/leworldmodel-paper.md)
- [JEPA-WMs Paper](../../sources/jepa-wms-paper.md)
- [DINO-WM Paper](../../sources/dino-wm-paper.md)
- [DINO-world Paper](../../sources/dino-world-paper.md)
- [VLA-JEPA Paper](../../sources/vla-jepa-paper.md)
- [V-JEPA 2.1 Paper](../../sources/v-jepa-2-1-paper.md)
- [Genie Envisioner Paper](../../sources/genie-envisioner-paper.md)
- [AGIBOT Genie Envisioner 2.0 Announcement](../../sources/agibot-genie-envisioner-2-announcement.md)
- [RoboCasa365 Paper](../../sources/robocasa365-paper.md) (training-foundation-model context)
- [Top 10 Physical AI Models 2026](../../sources/top-10-physical-ai-models-2026.md)
- [DreamerV3 Paper](../../sources/dreamer-v3-paper.md)
- [FLARE Paper](../../sources/flare-paper.md) — implicit (non-reconstructive) latent WM applied as a VLA policy co-training loss; see [FLARE concept](flare.md)
- [TD-MPC Paper](../../sources/td-mpc-paper.md) — TOLD; the reward-centric decoder-free corner of the WM design space (2022)
- [TD-MPC2 Paper](../../sources/td-mpc2-paper.md)
- [PLDM Paper](../../sources/pldm-paper.md)
- [DreamDojo Paper](../../sources/dreamdojo-paper.md)
- [Cosmos 3 Technical Report](../../sources/cosmos-3-technical-report.md)
- [The Waymo World Model blog](../../sources/waymo-world-model.md) — generative-video WM for AV simulation; Genie-3-derived; camera+lidar output
- [World Models (Ha & Schmidhuber, 2018)](../../sources/world-models-paper.md) — **the origin source**; V-M-C + learning-in-the-dream
- [PlaNet paper](../../sources/planet-paper.md) — RSSM origin; planning-vs-imagination fork
- [MuZero paper](../../sources/muzero-paper.md) — the value-equivalent (plan-only) corner, now sourced
- [EfficientZero paper](../../sources/efficientzero-paper.md) — Atari-100K sample-efficiency milestone
- [DayDreamer paper](../../sources/daydreamer-paper.md) — imagination-MBRL on 4 real robots, no simulator
- [DIAMOND paper](../../sources/diamond-paper.md) — diffusion world model; CS:GO neural game engine
- [Third World Modeling Workshop — Day 3](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md) — **the three-era periodization and the prehistory above**, from Ethayarajh's closing remarks; also the scaling-language vs scaling-experience fork and the three open questions
- [Critique of World Model](../../sources/critique-of-world-model-paper.md) — the GLP/PAN position: simulator not renderer, stateful mixed state, decoder as diagnostic, RL over MPC.
- [Group-Structured Latent Space](../../sources/group-structured-latent-space-paper.md) — abstract-MDP world model with the symmetry group in the latent topology; InfoNCE, no decoder.
- [PAN technical report](../../sources/pan-world-model-paper.md) — the built GLP instance: frozen VLM latent, video-diffusion decoder, language-caption actions; a generative-video world model with a language-model state.
- [LeCun & Xing debate (2026)](../../sources/lecun-xing-jepa-glp-debate-2026.md) — the definition fight settled live: both say *simulator for planning, not renderer*; the residue is where prediction is checked.
- [Larchenko — LeHome deep dive, Part 1](../../sources/larchenko-lehome-part1-rl-for-vlas.md) — *"a cheap replacement for a world model"*: predict the task's keypoint distances after the action chunk instead of pixels or latents. The sufficient-statistic move, which works because a competition hands you the statistic.
- [Learning to Fold — tech report](../../sources/larchenko-learning-to-fold-tech-report.md) — the keypoint-distance heads are stated to be *"generally only available in simulation, since the targets require privileged data"*; they were stripped for the real robot. The cheap world model is a sim-only instrument.
- [Robot Research Direction (first-party notes)](../../sources/robot-research-direction-notes.md) — ranks the wiki's ten open questions and argues they reduce to one: can the robot build a compact model that keeps the right information, predict its actions' effects, notice error, and update without forgetting. Verified version: [Ten open questions](../../syntheses/world-models/open-questions-and-research-direction.md).
- [Robot Self-Improvement via Human-Video Dynamics Models](../../sources/robot-self-improvement-human-video-dynamics-paper.md) — a compact action-conditioned dynamics model (DINOv3 tokens + 3D point flows) used as a *judge* for candidate actions at 4 Hz, not as a data generator; swapping in a video-generation latent drops success 85.3% → 65.3%.
- [RoboJEPA paper (Zholus et al., 2026)](../../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — world-model-as-planner with one task-agnostic CEM configuration across tasks and sizes; real Franka Grasp 67% at 8B from a goal image.

## Open questions / TBD
- ~~PlaNet / DreamerV1 / V2 / TD-MPC1 — earlier MBRL milestones~~ — PlaNet, [World Models](../../sources/world-models-paper.md), [MuZero](../../sources/muzero-paper.md), [EfficientZero](../../sources/efficientzero-paper.md), [DayDreamer](../../sources/daydreamer-paper.md), [DIAMOND](../../sources/diamond-paper.md) all ingested 2026-07-09; V1/V2 remain covered via the [Dreamer entity](../../entities/dreamer.md) lineage table.
