---
title: Abbreviations & Glossary
type: reference
created: 2026-05-10
updated: 2026-09-12
tags: [glossary, reference, acronyms, curriculum]
---

# Abbreviations & Glossary

A flat index of acronyms used across this wiki, with one-line definitions and a pointer to the curriculum module where each is introduced. Designed to be linked into from any wiki page on first mention of an acronym.

> Cross-referenced from [Robot-learning curriculum](syntheses/curriculum/robot-learning-curriculum.md). When a curriculum module is written, the relevant glossary entries pick up a link to that module page.

## How to use
- Search this page (`Ctrl-F`) for any acronym you encounter elsewhere in the wiki.
- Each entry: **ACRONYM** — Full Expansion. One-line description. *(Module N — where it lands in the curriculum.)*
- Confidence flags: `(?)` = exact expansion uncertain, see linked source.
- Entries are sorted alphabetically (case-insensitive, ignoring hyphens), regardless of curriculum module.

---

### Ablation
**Ablation (study)** — remove or disable one component of a system, keep everything else fixed, and measure what changes; the difference is the evidence for what that component contributed. The name is surgical. Usually a table: the full method as one row, then the full method minus each piece. It isolates *which* of several simultaneous changes produced a gain and catches dead weight — and it can come back negative, which is still a result ([CaP-X](sources/cap-x-paper.md)'s skill-library ablation: +4 pts, p = 0.13, not established). It cannot say a component would help in a *different* system, and rows that differ by less than the noise prove nothing ([success-rate audit](syntheses/platforms/vla-success-rate-audit.md)). Examples: [GNM](sources/gnm-paper.md)'s action-space rows (normalized waypoints 1.0 vs raw velocities 0.73 vs unnormalized 0.42) show that normalization is what transfers; [LeLaN](sources/lelan-paper.md)'s collision loss helps with obstacles (0.13 → 0.60) and costs without (0.89 → 0.77). "Un-ablated" is a standing criticism in this wiki: a component adopted with no such table — [XSA](sources/xsa-paper.md) in the LeHome winner, GR00T N1.7's 29 → 132 action dims — is a change, not a demonstrated improvement. *(Module 1.)*

### Adam
**Adaptive Moment Estimation** — the de-facto SGD variant in 2026; uses running averages of gradients and squared gradients. *(Module 1.)*

### AE
**Autoencoder** — encoder-decoder pair trained to reconstruct its input. *(Module 5.)*

### AR
**Autoregressive** — predict token *t+1* conditioned on tokens *1..t*. LeWM's predictor is an AR transformer over `(z_t, a_t) → z_{t+1}`. *(Module 3.)*

### Attention
A learned, normalized, differentiable **weighted read over a set of vectors**: score a query against every key, softmax the scores, return the weighted sum of values. Originates in [Bahdanau, Cho & Bengio 2014](sources/bahdanau2014-neural-machine-translation-align-translate.md), which introduced it to escape [seq2seq](sources/sutskever2014-sequence-to-sequence-learning.md)'s fixed-length encoder bottleneck — there with an additive (feedforward) scorer, a decoder state as query, and encoder annotations serving as both keys and values. [Vaswani et al. 2017](sources/attention-is-all-you-need.md) swapped in **scaled dot-product** scoring (a matmul, hence GPU-parallel), separated keys from values, added heads, and applied it to a sequence attending to itself ([SA](#sa)). The deep move is replacing a discrete latent structure needing its own inference algorithm with a soft weighting trained end-to-end. Named by Bengio on a final editing pass; the working name was *RNNsearch*. *(Module 3.)*

### AWR
**Advantage-Weighted Regression** — Peng, Kumar, Zhang & Levine 2019 (un-ingested). Off-policy / offline RL as **weighted behaviour cloning**: the closed-form solution of *maximise expected advantage subject to KL(π‖μ) ≤ ε* is μ reweighted by `exp(A/β)`, so a policy that can only *sample* (a [flow-matching](concepts/learning/flow-matching.md) head) can still be improved. Used with [RECAP](#recap) in [Larchenko's LeHome solution](sources/larchenko-lehome-part1-rl-for-vlas.md), where the weight is applied in the data loader. See [RL for flow-matching VLAs](concepts/learning/rl-for-flow-matching-vlas.md). *(Module 8.)*

### Barlow Twins
SSL whose loss makes the cross-correlation of two augmented-view embeddings the identity (no collapse, no redundancy). *(Module 4.)*

### BC
**Behavior Cloning** — the simplest IL: supervised regression / classification from observation to action. *(Module 6.)*

### Beam search
Decoding heuristic for autoregressive models: keep the `B` highest-log-probability partial sequences at each step, extend each, prune back to `B`, and retire a hypothesis when it emits the terminal token. Approximate — it can miss the true argmax — but simple. [Sutskever et al. 2014](sources/sutskever2014-sequence-to-sequence-learning.md) found **beam 1 (greedy) already gets most of the way** and beam 2 nearly all of it; an ensemble of 5 at beam 2 beat a single model at beam 12 and cost less. *(Module 3.)*

### BEHAVIOR-1K
Stanford household-task benchmark; 12.4% best result (per [AI Index 2026](sources/stanford-hai-ai-index-2026.md)) — the gap that motivates module 13. *(Module 13.)*

### BeT
**Behavior Transformer** — Shafiullah et al., NeurIPS 2022 ([source page](sources/bet-paper.md)); transformer policy that emits actions via k-means discretization + offset regression. *(Module 7.)*

### BN
**Batch Normalization** — normalize activations across the batch to stabilize training. *(Module 1.)*

### BYOL
**Bootstrap Your Own Latent** — Grill et al. 2020; SSL using a target network updated by EMA; predict target features without negatives. Direct ancestor of JEPA. *(Module 4.)*

### CBOW
**Continuous Bag-of-Words** — one of the two [word2vec](#word2vec) architectures ([Mikolov et al. 2013a](sources/mikolov2013-efficient-estimation-word-representations.md)). Averages the embedding vectors of a symmetric context window (4 history + 4 future) and predicts the centre word; log-linear, no hidden layer. "Bag of words" because averaging discards order. Beats [Skip-gram](#skip-gram) on syntactic analogies (64% vs 59%) and loses badly on semantic ones (24% vs 55%). *(Module 3.)*

### CE
**Cross-Entropy** — the standard classification loss; for predicted distribution `p̂` and target `p`, `−Σ p log p̂`. *(Module 1.)*

### CDiT
**Conditional Diffusion Transformer** — a Diffusion-Transformer (DiT)-style block whose conditioning (past frames, actions) enters through adaptive layer-norm scale/shift rather than as tokens. Introduced for denoising in Navigation World Models (Bar et al. 2025); reused as the latent dynamics model in [WorldDP](entities/worlddp.md), where — despite the name — it is trained by plain MSE and never denoises. Check the loss before assuming a "diffusion" world model is stochastic. *(Module 11.)*

### CBF
**Control Barrier Function** — a function `h(z)` whose zero-superlevel set is the safe set; any controller satisfying `ḣ(z,u) ≥ −α(h(z))` renders that set **forward-invariant** (once safe, always safe). Dropped into a QP with a min-norm objective it becomes a **safety filter** wrapping an arbitrary — including learned — nominal controller. Mechanical systems usually give **relative degree 2** constraints under torque control, requiring High-Order CBFs. See [operational space control](concepts/robotics/operational-space-control.md) and the [OSCBF paper](sources/oscbf-paper.md). *(Classical-robotics branch.)*

### Contrastive learning
**Contrastive learning** — self-supervised learning that pulls together representations of matched pairs (two views of the same item) and pushes apart mismatched ones, typically via an [InfoNCE](#infonce) objective over in-batch negatives. [SimCLR](#simclr) is the canonical image instance. Contrast with [JEPA](concepts/world-models/jepa.md), which avoids explicit negative pairs by predicting in latent space and preventing collapse with a regularizer instead. *(Module 4.)*

### CEM
**Cross-Entropy Method** — derivative-free sampling-based optimizer; used inside MPC against learned world models. *(Module 10.)*

### CA
**Cellular Automaton** — a grid of discrete-state cells updated in parallel by a shared local rule; complex global behavior with no central controller. Canonical: [Conway's Game of Life](entities/game-of-life.md) (2D), Wolfram's elementary CAs / Rule 30 (1D). See [cellular automata](concepts/alife/cellular-automata.md). *(ALife branch.)*

### CFG
**Classifier-Free Guidance** — Ho & Salimans 2022; train one conditional + one unconditional model, sample by extrapolating between them; the standard conditioning method for diffusion. *(Module 5.)*

### Computational irreducibility
**Computational irreducibility** ([Wolfram](entities/stephen-wolfram.md)) — for many systems there is no shortcut to the outcome: the only way to know the state after *n* steps is to run the *n* steps. Underlies why simple [CAs](concepts/alife/cellular-automata.md) are inexhaustibly rich; rhymes with compounding rollout error in [world models](concepts/world-models/world-model.md). *(ALife branch.)*

### Conformal prediction
**CP** — a distribution-free framework that turns any score into a calibrated threshold with a finite-sample guarantee: given exchangeable calibration data, a new in-distribution sample's score stays inside the band with probability ≥ 1−α. The calibration layer under both of the wiki's [runtime failure detectors](concepts/robotics/runtime-failure-detection.md) — [Sentinel](sources/sentinel-paper.md)'s constant quantile threshold and [FAIL-Detect](sources/fail-detect-paper.md)'s **time-varying band** — and under predictive red-teaming. Note the direction: it bounds **false alarms**, not misses; bounding misses would require failure data. *(Evaluation branch.)*

### CLIP
**Contrastive Language–Image Pre-training** — OpenAI 2021 ([paper](sources/clip-paper.md), [entity](entities/clip.md)). Image and text encoders trained on **400M internet pairs** to place matching pairs together in a shared embedding space; at inference the text encoder **synthesizes a classifier** from class names, giving zero-shot transfer. 76.2% ImageNet zero-shot, matching ResNet-50 with none of its training data. The vision-language half of every [VLA](concepts/learning/vla-models.md). ⚠️ Near-random on counting and spatial relations; its robustness gain largely vanishes under fine-tuning. *(Modules 2 / 9.)*

### CNN
**Convolutional Neural Network** — NN whose layers slide a small filter across the input (image), exploiting local spatial structure. *(Module 2.)*

### CTDE
**Centralized Training, Decentralized Execution** — MARL paradigm: agents train with global/joint information (e.g. a centralized critic) but act on local observations only. [MADDPG](#maddpg) and Unity's [MA-POCA](#ma-poca) are instances. See [multi-agent RL](concepts/learning/multi-agent-rl.md). *(RL branch.)*

### COCO / ImageNet
Vision benchmark datasets used for pretraining / evaluating CNNs and ViTs. *(Module 2.)*

### DAgger
**Dataset Aggregation** — Ross et al. 2011; iteratively roll out a learned policy, query expert for corrections, retrain — fixes BC's distribution-shift problem. *(Module 6.)* See [DAgger and interactive imitation](concepts/learning/dagger.md) for the four ways this wiki's sources use it.

### DT
**Decision Transformer** — Chen, Lu et al. 2021 ([paper](sources/decision-transformer-paper.md), [entity](entities/decision-transformer.md)). RL as next-token prediction: condition on a **return-to-go** and emit actions autoregressively; `K` timesteps → `3K` tokens `(R̂, s, a)` with a per-*timestep* embedding. No value function, no TD. The source of the interleaved observation-action format most robot policies use. Its own Percentile-BC ablation shows it is largely **conditional imitation**. *(Modules 8 / 9.)*

### DDIM
**Denoising Diffusion Implicit Models** — Song, Meng, Ermon 2020; deterministic non-Markovian sampler that produces samples in far fewer steps. *(Module 5.)*

### DDPM
**Denoising Diffusion Probabilistic Models** — Ho, Jain, Abbeel 2020 ([source page](sources/ddpm-paper.md)); foundational diffusion-model class. Forward process adds Gaussian noise; reverse process learns to denoise. The action-distribution model used by [Diffusion Policy](entities/diffusion-policy.md). *(Module 5.)*

### Differential IK
**Differential inverse kinematics** — solve for joint velocities `v` that realize a desired end-effector spatial velocity, `min ‖J(q)v − V_desired‖²`, instead of solving full IK for a pose. Posed as a **QP** it accepts joint-position, velocity, and acceleration limits and collision-avoidance constraints as linear inequalities — which is what turns it into a safety layer under a learned policy ([operational space control](concepts/robotics/operational-space-control.md)). Preferred over pseudo-inverse-then-clamp: solving inside the feasible set beats trimming an infeasible answer. `DifferentialInverseKinematicsIntegrator` ships in [Drake](entities/drake.md). *(Classical-robotics branch.)*

### DINO
**self-DIstillation with NO labels** — Caron et al. 2021; SSL with EMA teacher + cross-entropy on student predictions; produces strong semantic features. *(Module 2 / 4.)*

### DINOv2
The 2023 successor; the encoder used by [DINO-WM](entities/dino-wm.md), [DINO-world](entities/dino-world.md), and [JEPA-WMs](entities/jepa-wms.md). *(Module 4.)*

### DINO-WM
**DINO World Model** — Zhou et al., NYU + FAIR ([source page](sources/dino-wm-paper.md)); JEPA-adjacent (frozen DINOv2 encoder + learned predictor). *(Module 11.)*

### Distributed representation
An item encoded as a **pattern across many units** rather than one dedicated unit — in practice a learned `|V| × m` lookup table trained jointly with the task that consumes it. Introduced in its modern form by [Bengio et al. 2003](sources/bengio2003-neural-probabilistic-language-model.md) to beat the curse of dimensionality over discrete alphabets: with one-hot codes `cat` and `dog` are as far apart as `cat` and `the`, so nothing transfers between them. See [concept page](concepts/learning/distributed-representations.md). Every token embedding, action codebook and [latent action token](concepts/learning/latent-action-tokens.md) in this wiki is an instance. *(Modules 1 / 3.)*

### DNN
**Deep Neural Network** — an NN with many layers (2010s convention: anything more than ~3 hidden layers). *(Module 1.)*

### DOF
**Degrees of Freedom** — independent joint axes a robot can move. Stretch has 3 + arm DOF; Franka has 7. *(Throughout.)*

### DP
**Diffusion Policy** — Chi et al., RSS 2023 ([source page](sources/diffusion-policy-paper.md)); BC where the action distribution is modeled by a conditional DDPM. *(Module 7.)*

### DQN
**Deep Q-Network** — Mnih et al. 2015; Q-learning with a CNN value network; the original Atari result. *(Module 8.)*

### Dreamer / DreamerV3
Hafner et al. ([source page](sources/dreamer-v3-paper.md), [entity](entities/dreamer.md)); MBRL family that learns a recurrent latent dynamics model and trains an actor-critic in imagination. Baseline in LeWM. *(Module 10.)*

### DROID
**Distributed Robot Interaction Dataset** — Khazatsky et al. 2024 ([entity](entities/droid.md)); 350 hr / 76k trajectories on Franka; the dominant real-robot dataset in JEPA-for-robotics work. *(Modules 11–13.)*

### EBM
**Energy-Based Model** — model that assigns a scalar "energy" to each input and learns to lower energy on data, raise it elsewhere; the substrate of [IBC](entities/ibc.md). *(Module 5 / 7.)*

### EE
**End-Effector** — gripper / hand at the tip of a robot arm. *(Throughout.)*

### ELBO
**Evidence Lower Bound** — variational lower bound on log-likelihood; the underlying objective for VAEs and the diffusion training loss. *(Module 5.)*

### Elo
**Elo rating** — relative-skill score (from chess; Arpad Elo) used as the fitness signal in self-play RL; rises as an agent beats stronger past versions of itself. The [USC table-tennis project](sources/usc-table-tennis-marl.md) tracks self-play by Elo (init 1200 → 2352 for its best SAC agent). *(RL branch.)*

### EMA
**Exponential Moving Average** — running weighted average of past values; used in [V-JEPA](entities/v-jepa-2.md) / BYOL-line as a "target encoder" — a slowly-updating teacher whose outputs serve as prediction targets, preventing collapse. [LeWM](entities/leworldmodel.md)'s contribution is doing without EMA. *(Module 4.)*

### Embedding / Latent
A vector representation of an input; the output of an encoder. The substrate JEPA models predict in. See [latent space](concepts/world-models/latent-space.md) concept page. *(Modules 2–4.)*

### Encoder
NN that maps a raw input (image, video clip, action sequence, etc.) into an embedding / latent vector. Concretely: a [CNN](#cnn) (ResNet for 2D images), a [ViT](#vit) (patches → tokens → transformer), or a 1D-CNN / transformer for sequences. In SSL the encoder is *what you train* — the downstream task uses its frozen output. In a [Joint-Embedding Predictive Architecture (JEPA)](concepts/world-models/jepa.md), one encoder embeds the context `x` and (often the same) encoder embeds the target `y`; the [predictor](#predictor) then operates between those embeddings. Distinguished from a *decoder* (which reverses the mapping to reconstruct pixels) — JEPA / [DINOv2](entities/dinov2.md)-line models deliberately have no decoder. *(Modules 2–4.)*

### Equivariance
`f(g·x) = g·f(x)` — the output transforms *with* the input (contrast **invariance**, `f(g·x) = f(x)`, where it ignores the transformation). A CNN is translation-equivariant by weight sharing. In RL, an equivariant policy maps a rotated observation to the correspondingly rotated action. See [geometric priors](concepts/learning/geometric-priors-and-equivariance.md). *(Module 2.)*

### EUP
**End-User Programming** — letting non-experts customize robot behavior. See [concept page](concepts/robotics/end-user-robot-programming.md). *(Module 13.)*

### FAST
**Frequency-space Action Sequence Tokenization** — Pertsch et al. 2025 ([entity](entities/fast-action-tokenization.md) / [paper](sources/fast-paper.md)); DCT + BPE compression of robot action chunks into discrete tokens, so autoregressive VLAs can learn high-frequency dexterous tasks that naïve per-timestep binning fails on. Powers π0-FAST; reused inside [Knowledge Insulation](concepts/learning/knowledge-insulation.md). *(Module 9.)*

### FCN
**Fully Convolutional Network** — CNN with no fully-connected head, used for dense prediction. *(Module 2.)*

### FD / ID
**Forward Dynamics / Inverse Dynamics** — in world/action modeling: FD predicts future observations given actions (= an action-conditioned [world model](concepts/world-models/world-model.md)); ID infers the actions that explain an observed transition. Two of the three modes of a [world-action model](concepts/world-models/world-action-model.md) (the third is *policy*). Central to [Cosmos 3](sources/cosmos-3-technical-report.md). *(Module 10.)*

### GAN
**Generative Adversarial Network** — generator + discriminator trained adversarially. Largely superseded by diffusion in 2022+. *(Module 5.)*

### Gato
DeepMind 2022 ([paper](sources/gato-paper.md), [entity](entities/gato.md)). A **1.2B** decoder-only transformer over **604 tasks** with one set of weights, tokenizing text, image patches, button presses and **joint torques** into a single stream. Continuous values are **mu-law encoded and binned into 1024 levels** — the ancestor of discrete action tokens ([FAST](entities/fast-action-tokenization.md), [VQ-BeT](entities/vq-bet.md)). Model size was chosen for **real-time robot control**, not capability. *(Module 9.)*

### GCS
**Graphs of Convex Sets** — an optimization framework where each graph vertex carries a convex set and each edge a convex length function; the shortest-path problem over it jointly selects a discrete path *and* continuous values along it. Its MICP formulation relaxes so tightly that one LP/[SOCP](#socp) plus randomized rounding usually recovers the global optimum — with a free per-query optimality certificate. Also the name of the collision-free motion planner built on it ([source page](sources/gcs-motion-planning-paper.md), [concept page](concepts/robotics/graphs-of-convex-sets.md)). *(Classical-robotics branch.)*

### Game of Life
Conway's 1970 2D [cellular automaton](concepts/alife/cellular-automata.md); one neighbor-count rule yields gliders, glider guns, and Turing-completeness. The archetypal Class-4 CA and the subject of [Wolfram's construction-vs-search innovation study](sources/wolfram-2025-game-of-life-engineering.md). See [Game of Life](entities/game-of-life.md). *(ALife branch.)*

### Geometric prior
An [inductive bias](concepts/learning/inductive-bias.md) that encodes a known symmetry of the world into the learner — in the architecture (equivariant nets), the loss, or the **topology of the latent space** (a circle for orientation, per [Group-Structured Latent Space](sources/group-structured-latent-space-paper.md)). Term from geometric deep learning (Bronstein et al. 2021). Concept page: [geometric priors](concepts/learning/geometric-priors-and-equivariance.md). *(Module 10.)*

### GLP
**Generative Latent Prediction** — [Xing, Deng & Hou](sources/critique-of-world-model-paper.md)'s counter-architecture to [JEPA](#jepa): keep next-latent prediction as the reasoning substrate, but close the loop with a **decoder** that reconstructs the next observation, on the argument that a lossy encoder cannot be diagnosed from inside latent space. Named instantiation: [PAN](entities/pan-world-model.md). Concept page: [GLP](concepts/world-models/generative-latent-prediction.md). *(Module 11.)*

### GPU
**Graphics Processing Unit** — parallel compute substrate for NN training. *(Throughout.)*

### GR00T
**Generalist Robot 00 Technology** *(NVIDIA's expansion)* — NVIDIA's open VLA bundled with Isaac Lab. See [entity page](entities/nvidia-groot.md). *(Module 9.)*

### GRU
**Gated Recurrent Unit** — simpler LSTM variant: a **reset gate** `r` (near 0 → ignore the previous state and reset from the current input) and an **update gate** `z` (how much of the previous state carries over), with **no separate memory cell** — two gates against the LSTM's four plus a cell. Introduced by [Cho et al. 2014](sources/cho2014-rnn-encoder-decoder-phrase-representations.md), which does **not** use the name "GRU" (its section is titled *"Hidden Unit that Adaptively Remembers and Forgets"*). Per-unit gates mean each dimension learns its own timescale. ⚠️ The published equation (7) has `z` multiplying the **previous** state; modern implementations including PyTorch use the **opposite polarity** — identical unit, inverted gate. The recurrent cell in both models of [Bahdanau, Cho & Bengio 2014](sources/bahdanau2014-neural-machine-translation-align-translate.md), where "hidden unit" always means this unit. *(Module 3.)*

### HAB
**Home Assistant Benchmark** — long-horizon household manipulation tasks (referenced by [ManiSkill-HAB](sources/maniskill-hab-paper.md)). *(Module 13.)*

### Hierarchical softmax
Replaces a flat softmax over `|V|` outputs with a **binary tree** whose leaves are the vocabulary: the probability of a word is a product of sigmoid decisions along its root-to-leaf path, costing `O(log |V|)` instead of `O(|V|)`. Introduced by Morin & Bengio; tree construction studied by Mnih & Hinton. [word2vec](#word2vec) uses a **Huffman tree**, giving frequent words short codes — expected cost `log₂(unigram-perplexity(|V|))`, roughly 2× better than a balanced tree at `|V|` = 1M. Proposed as future work in [Bengio et al. 2003](sources/bengio2003-neural-probabilistic-language-model.md) §5.2, which estimated the speed-up at `|V|/log|V|`. Largely superseded by [negative sampling](#negative-sampling) for representation learning — though it wins on the phrase task in [Mikolov et al. 2013b](sources/mikolov2013-distributed-representations-words-phrases.md). *(Module 3.)*

### Helix
[Figure](entities/figure.md) AI's VLA ([source page](sources/helix-blog.md)), deployed on Figure 02/03 humanoids. Hierarchical System 1 / System 2 design: 7B VLM @ 7–9 Hz + 80M transformer @ 200 Hz, end-to-end trained. *(Module 9.)*

### ICL
**In-Context Learning** — adapting to a task from examples placed in the model's input at inference time, with no weight update; the term is [GPT-3](sources/gpt-3-few-shot-learners-paper.md)'s, for the inner loop that *"occurs within the forward-pass upon each sequence,"* pre-training being the outer loop. In robotics the same name covers a demonstration in context ([S1](sources/skild-s1-blog.md), [GEN-1.5](sources/generalist-gen-1-5-blog.md)) and the robot's own recent experience in context ([LocoFormer](sources/locoformer-paper.md)), which are different mechanisms — see [in-context robot learning](concepts/learning/in-context-robot-learning.md). Whether the ability is *learned* at inference or *recognized* from training is a question GPT-3 left open and the robot vendors dispute.

### Imagination
**Imagination** — rolling a learned world model forward on *hypothetical* actions to evaluate them before acting, without touching the environment. The mechanism behind model-based planning ([CEM](#cem), [MPC](#mpc)) and behind Dreamer-family training, where the policy is optimized entirely inside model rollouts. Its value is that it supplies **counterfactual** experience — outcomes for actions never executed — which real-world data structurally cannot provide. See [gradient-based planning](concepts/world-models/gradient-based-planning.md), [world model](concepts/world-models/world-model.md). *(Module 10.)*

### IBC
**Implicit Behavior Cloning** — Florence et al., CoRL 2021 ([source page](sources/ibc-paper.md)); BC where the policy is an EBM over actions trained with InfoNCE. Introduced [PushT](entities/pusht.md). *(Module 7.)*

### iDDPM
**improved DDPM** — Nichol & Dhariwal 2021; learned variance + cosine noise schedule. *(Module 5.)*

### IL
**Imitation Learning** — learn a policy from demonstrations. See [imitation learning concept](concepts/learning/imitation-learning.md). *(Module 6.)*

### Inductive bias
The assumptions a learner uses to **generalize beyond its training data** — the things that, combined with the data, determine its predictions on inputs it never saw. Infinitely many functions fit any finite dataset, so a learner with *no* inductive bias cannot generalize, only memorize; the question is never whether but **which and how much**. Lives in the architecture (CNN locality / translation equivariance), the objective, the regularizer, the optimizer, and the data representation — augmentation choices are invariance claims. Bias substitutes for data, so its optimal strength **falls as data grows** ([ViT](sources/vit-paper.md), [TDV](sources/tdv-paper.md)) — which cuts the other way at robot-data scale. See [concept page](concepts/learning/inductive-bias.md). *(Modules 2 / 3.)*

### InfoNCE
**Information Noise-Contrastive Estimation** — the contrastive loss family used by SimCLR, MoCo, and (in policy form) [IBC](entities/ibc.md). *(Module 4 / 7.)*

### IoU
**Intersection over Union** — overlap metric for bounding boxes / masks. *(Module 2.)*

### IRIS
**Iterative Regional Inflation by Semidefinite programming** — algorithm that grows a large collision-free convex polytope around a seed configuration; supplies the safe regions that [GCS](#gcs) planning consumes. `IrisInConfigurationSpace` ships in [Drake](entities/drake.md). *(Classical-robotics branch.)*

### Jacobian
The `m×n` matrix of partial derivatives of a vector function `f: Rⁿ→Rᵐ`, `(∂f/∂x)ᵢⱼ = ∂fᵢ/∂xⱼ`. Vectorized backprop = multiplying Jacobians via the chain rule; SGD then uses the "gradient shape = parameter shape" convention. See [Clark's CS224n gradient notes](sources/clark-computing-nn-gradients.md). *(Module 1.)*

### JEPA
**Joint-Embedding Predictive Architecture** — predict the *embedding* of the next state, not pixels. Yann LeCun's program. See [concept page](concepts/world-models/jepa.md). *(Module 11.)*

### JEPA-WMs
Terver et al., FAIR, Dec 2025 ([source page](sources/jepa-wms-paper.md)); first JEPA-for-robotics paper using [RoboCasa](entities/robocasa.md). *(Module 11.)*

### KI
**Knowledge Insulation** — [Physical Intelligence](entities/physical-intelligence.md) VLA training recipe (Driess et al. 2505.23705): train the VLM backbone on discrete [FAST](entities/fast-action-tokenization.md) action tokens + co-train on VLM data, while a flow-matching action expert learns continuous actions with a **stop-gradient** to the backbone — so the action head can't corrupt pretrained knowledge. Behind [π0.7](entities/pi07.md) / [π*0.6](entities/pistar06.md). See [concept page](concepts/learning/knowledge-insulation.md). *(Module 9.)*

### KL
**Kullback–Leibler divergence** — asymmetric distance between two probability distributions; building block for VAE / diffusion losses. *(Module 5.)*

### LBM
**Large Behavior Model** — TRI's name for its generalist policy effort; analogous to "LLM but for actions." *(Module 7 / 9.)*

### LeWM
**LeWorldModel** — Maes et al., 2026 ([source page](sources/leworldmodel-paper.md)); first stable end-to-end JEPA from raw pixels with two loss terms. The destination of this curriculum. *(Module 12.)*

### LIBERO
**LIfelong learning BEnchmark for RObotic manipulation** — de-facto VLA-eval benchmark. *(Module 9.)*

### LLM
**Large Language Model** — transformer trained on text at scale (GPT, Claude, Llama, Qwen). *(Module 9.)*

### LN
**Layer Normalization** — normalize activations across features per sample; the transformer-default normalizer. *(Module 1.)*

### LSTM
**Long Short-Term Memory** — RNN variant with gating mechanisms that let it learn long-range dependencies; standard pre-2018 sequence model. *(Module 3.)*

### McCormick envelope
The standard convex relaxation of a bilinear term `z = xy` over boxes: four linear inequalities from the products of the variable bounds. Cheap, general, and usually loose — on random [GCS](#gcs) instances the McCormick-based [MICP](#micp) has a **median relaxation gap of 29–34%** and solves 10–13× slower than the perspective formulation ([Marcucci et al. 2021](sources/shortest-paths-in-graphs-of-convex-sets-paper.md) §9). The GCS relaxation *collapses to* the McCormick envelope in the special case of real intervals. *(Classical-robotics branch.)*

### MICP
**Mixed-Integer Convex Program** — an optimization with both continuous and binary variables whose continuous relaxation is convex. Exact solution is branch-and-bound (worst case exponential in the binary count), which is why [GCS](#gcs)'s tight relaxation matters: it lets you skip branch-and-bound entirely. *(Classical-robotics branch.)*

### MADDPG
**Multi-Agent Deep Deterministic Policy Gradient** — Lowe et al. 2017; the canonical [CTDE](#ctde) actor-critic — each agent keeps a critic over the *joint* action to update a decentralized policy. See [multi-agent RL](concepts/learning/multi-agent-rl.md). *(RL branch.)*

### MAE
**Masked Autoencoder** — He et al. 2021; reconstruct image patches with most of the image masked. Predictive (not contrastive) SSL. *(Module 4.)*

### mAP
**mean Average Precision** — the standard object-detection accuracy metric (area under precision–recall, averaged over classes); reported at a single IoU (mAP@0.5) or averaged over IoU 0.5–0.95 (mAP@0.5:0.95). Used throughout [YOLOv11n child detection](sources/ptit-yolov11n-child-detection.md). *(Perception.)*

### MA-POCA
**MultiAgent POsthumous Credit Assignment** — Unity ML-Agents' [CTDE](#ctde) trainer with a shared "coach" critic that tolerates agents joining/leaving mid-episode; self-play-compatible. See [Unity ML-Agents](entities/unity-ml-agents.md) / [multi-agent RL](concepts/learning/multi-agent-rl.md). *(RL branch.)*

### MARL
**Multi-Agent Reinforcement Learning** — RL with several simultaneously-learning agents (cooperative / competitive / mixed), formalized as a [Markov Game](#mg); the central difficulty is non-stationarity. See [concept page](concepts/learning/multi-agent-rl.md). *(RL branch.)*

### MBRL
**Model-Based Reinforcement Learning** — RL with an explicit learned dynamics model (a world model). Dreamer is the canonical MBRL family. *(Modules 8 / 10.)*

### MCP
**Model Context Protocol** — Anthropic-led protocol for connecting LLMs to tools. *(Module 9.)*

### MDP
**Markov Decision Process** — `(S, A, P, R, γ)`: states, actions, transition probabilities, reward function, discount factor. The formalism behind RL. *(Module 8.)*

### MDP homomorphism
Ravindran & Barto — a map from states and actions to abstract states and actions that preserves reward and block-transition probabilities; optimal policies lift through it. A bijective one is a **symmetry** of the MDP. The action map is state-dependent. Basis of *MDP Homomorphic Networks* (van der Pol et al. 2020, un-ingested) and of the latent-transition target `τ(φ(s),a) = φ(s′)` in [Group-Structured Latent Space](sources/group-structured-latent-space-paper.md). See [geometric priors](concepts/learning/geometric-priors-and-equivariance.md). *(Module 10.)*

### MFRL
**Model-Free Reinforcement Learning** — RL without an explicit dynamics model; learn value or policy directly. *(Module 8.)*

### MG
**Markov Game** — a.k.a. stochastic game; the N-agent generalization of an [MDP](#mdp) where transition and reward depend on the *joint* action of all agents. The formalism behind [MARL](#marl). *(RL branch.)*

### MHA
**Multi-Head Attention** — running self-attention with several independent attention heads in parallel. *(Module 3.)*

### MJX
**MuJoCo XLA** — JAX-accelerated MuJoCo; the substrate for [MuJoCo Playground](entities/mujoco-playground.md). *(Module 13.)*

### MLP
**Multi-Layer Perceptron** — the simplest deep NN: stacked fully-connected (`linear`) layers separated by nonlinearities. *(Module 1.)*

### MoCo
**Momentum Contrast** — He et al. 2020; contrastive SSL with a queue of negatives and momentum encoder. *(Module 4.)*

### MoT
**Mixture-of-Transformers** — Liang et al. 2025; a transformer where each layer holds **separate parameter sets per modality/function** (e.g. one tower for autoregressive reasoning, one for diffusion generation) that interact only through shared attention. The backbone of [Cosmos 3](sources/cosmos-3-technical-report.md) (AR reasoner tower + DM generator tower). Distinct from Mixture-of-Experts (token-routed FFNs). *(Module 10.)*

### MPC
**Model Predictive Control** — at each step, plan a short-horizon action sequence using a model, execute the first action, replan. The control method paired with world models in [LeWM](entities/leworldmodel.md), [DINO-WM](entities/dino-wm.md), [V-JEPA 2-AC](entities/v-jepa-2.md). Receding-horizon approximation of the classical [optimal-control](concepts/robotics/optimal-control.md) problem (Bernoulli 1697 → Pontryagin 1956; see [Sussmann & Willems 1997](sources/sussmann-willems-1997-300-years-optimal-control.md) for the lineage). *(Module 10.)*

### MSE
**Mean Squared Error** — `mean((y - ŷ)²)`; the standard regression loss; the loss term in JEPA next-embedding prediction. *(Module 1.)*

### NCE
**Noise-Contrastive Estimation** — Gutmann & Hyvärinen 2010; train by classifying real vs noise. Needs both noise samples *and* their numerical probabilities, and provably approximately maximizes the softmax log-likelihood. [word2vec](#word2vec) drops the probabilities and the guarantee to get [negative sampling](#negative-sampling) ([Mikolov et al. 2013b](sources/mikolov2013-distributed-representations-words-phrases.md)); generalizes to InfoNCE in SSL. *(Modules 3 / 4 / 5.)*

### n-gram
A count-based language model that conditions on the previous `n−1` words only, estimating `P(w_t | w_{t-n+1}^{t-1})` from training-corpus relative frequencies, with **back-off** (Katz 1987) or **interpolation** (Jelinek & Mercer 1980) to shorter contexts for unseen combinations. The state of the art this wiki's language-model lineage starts by beating ([Bengio et al. 2003](sources/bengio2003-neural-probabilistic-language-model.md)). Its two structural limits: parameters exponential in `n`, and no notion of word similarity. *(Module 3.)*

### NMS
**Non-Maximum Suppression** — post-processing that removes overlapping duplicate detections by keeping the highest-confidence box and dropping others above an [IoU](#iou) threshold; the merge step in [SAHI](concepts/robotics/sahi-slicing-inference.md). *(Perception.)*

### Neural geometry
The study of the **shape** of a concept's representation in activation space — as against the assumption that concepts are directions. Established independently by [Engels et al. (MIT, ICLR 2025)](sources/engels2024-not-all-features-one-dimensionally-linear.md), who find **circular** representations of days and months and show that patching only the 2-D circular subspace matches patching the whole layer; extended by [Goodfire](entities/goodfire.md), whose broader claim is that even a scalar concept like position "may live on a curved manifold," with **linear** steering producing teleportation artifacts where manifold-following steering is smooth. **Prevalence is unknown** — nobody can say what fraction of features are non-linear. See [concept page](concepts/safety/neural-geometry.md). *(Safety branch.)*

### Negative sampling
**NEG** — [word2vec](#word2vec)'s replacement for the softmax ([Mikolov et al. 2013b](sources/mikolov2013-distributed-representations-words-phrases.md)): push the observed context word's vector toward the centre word's and `k` randomly drawn words' vectors away, with no normalization over the vocabulary. `k` = 5–20 (small corpora) or 2–5 (large). A deliberate simplification of [NCE](#nce) that **drops NCE's guarantee** of approximately maximizing the softmax log-probability, on the stated grounds that only representation quality matters. Noise distribution is the unigram raised to the **3/4 power** — tuned, unexplained, and one of ML's most-copied magic numbers. The ancestor of InfoNCE. *(Modules 3 / 4.)*

### NN
**Neural Network** — a function built by stacking layers of weighted sums and nonlinearities; trained by gradient descent on a loss. Umbrella term. *(Module 1.)*

### NPLM
**Neural Probabilistic Language Model** — [Bengio et al. 2003](sources/bengio2003-neural-probabilistic-language-model.md); the origin of the learned embedding table. Referred to as "the NNLM" in the [word2vec](#word2vec) papers, which delete its hidden layer. *(Module 3.)*

### NPU
**Neural Processing Unit** — a fixed-function accelerator for NN inference, distinct from a [GPU](#gpu) in that it is built for **low-precision integer** matrix work rather than general parallel compute. Typically integrated into a mobile/embedded SoC, quoted in **TOPS** (tera-operations per second, almost always INT8 — not comparable to a GPU's FP16/FP32 FLOPS), and reached through a **vendor-specific runtime and driver** rather than a portable API. Three consequences that recur across this wiki's edge-deployment coverage: models must be **quantized** to INT8 ahead of time, which is a lossy conversion needing its own validation (a quantized model's confidence scores sit on their own scale — the float model's 0.5 is not its 0.5); the toolchain converts [ONNX](#onnx) to a **proprietary format** offline rather than executing it directly; and the driver is often **out-of-tree**, so mainline kernels have none. [Microduck](entities/microduck.md)'s Rockchip RK3566 carries a **0.8 TOPS single-core INT8** NPU reached via `librknnrt.so` (`rknn-toolkit2` → `.rknn`), which Armbian ships as a **disabled device-tree node** — hardware, kernel and driver all present, and still no NPU until an overlay enables it ([runtime repo](sources/microduck-runtime-repo.md)). Contrast [Jetson](entities/jetson-thor.md), where the accelerator is a CUDA GPU and the portability story is entirely different. *(Module 9 — deployment.)*

### OFT
**Optimized Fine-Tuning** — Kim/Finn/Liang 2025 VLA fine-tuning recipe: parallel decoding + action chunking + continuous L1-regression head (+FiLM). Instantiated as [OpenVLA-OFT](entities/openvla-oft.md); lifts OpenVLA's [LIBERO](entities/libero.md) 76.5→97.1 at 26× throughput. *(Module 9.)*

### OK-Robot
NYU 2024 ([entity](entities/ok-robot.md)); zero-shot pick-and-drop in 10 NYC homes; 58.5% success. *(Module 13.)*

### ONNX
**Open Neural Network Exchange** — an interchange format for trained networks: a serialized **computation graph** (protobuf) over a versioned standard operator set, plus the weight tensors. Decouples training framework from deployment runtime — export from PyTorch/JAX, execute anywhere the opset is implemented, with no framework dependency at inference. Because the graph is statically typed and inspectable, input/output shapes can be validated at **load** rather than discovered mid-run: [Microduck](entities/microduck.md)'s `robotd` refuses any policy that is not `obs[1,61] → actions[1,14]` before it goes live. And because it is a *graph* rather than just weights, preprocessing can be folded in — `microduck_rl` bakes the observation normalizer into the exported graph so training-time and inference-time preprocessing cannot silently drift apart ([runtime repo](sources/microduck-runtime-repo.md)). Inference-only: no optimizer, loss, or training loop. **ONNX Runtime (ORT)** is the usual execution engine, with pluggable execution providers (CPU, CUDA, TensorRT, CoreML, vendor NPUs). Vendor NPU toolchains often convert ONNX ahead of time to their own format instead — Rockchip's `rknn-toolkit2` emits `.rknn` with INT8 quantization. *(Module 9 — deployment.)*

### OpenVLA
Open-weights VLA used as a baseline in many 2024–2026 papers. *(Module 9.)*

### OSC
**Operational Space Control** — [Khatib 1987](sources/khatib-1987-operational-space-formulation.md); control the robot in task space (end-effector pose/force) rather than joint space, mapping the task objective through the Jacobian and inertia to joint torques, with a **null space** left over for secondary objectives on a redundant arm. Modern form: a **QP per control tick** with task objectives as costs and position/velocity/torque limits as hard constraints — 200 Hz in the [Diffusion Policy](sources/diffusion-policy-paper.md) haptic-teleop stack. See [concept page](concepts/robotics/operational-space-control.md). *(Classical-robotics branch.)*

### OVMM
**Open Vocabulary Mobile Manipulation** — HomeRobot benchmark for Stretch. *(Module 13.)*

### Particle filter
Two unrelated senses in this wiki. (1) **Sequential Monte Carlo state estimation** — a weighted sample set over hidden state, propagated through dynamics, reweighted by observation likelihood, resampled; the classical tool for robot localization ([SLAM](#slam)). (2) **In [WorldDP](entities/worlddp.md)**, a planning-time optimizer over latent action sequences: sample around several elite means, roll out through the world model, keep the top-M, iterate. Sense (2) has no weights or likelihood — it is a multi-modal [CEM](#cem) with fixed σ, named for keeping several hypotheses alive where CEM's single Gaussian collapses to one. *(Module 10.)*

### PAN
**Physical, Agentic, Nested** world model — [MBZUAI](entities/mbzuai.md)/CMU's instantiation of [GLP](#glp): tokenizer + embedder encoder, enhanced-LLM + diffusion-predictor backbone with a learned switch, multimodal decoder — as proposed. As built ([report](sources/pan-world-model-paper.md)): frozen Qwen2.5-VL-7B continuous latent + Wan2.1-14B video decoder with Causal Swin-DPM. [Entity](entities/pan-world-model.md). *(Module 11.)*

### PAR
**Physically Assistive Robotics** — robots that physically assist disabled users (feeding, dressing, transfer). See [Nanavati 2024 systematic review](sources/nanavati2024-physically-assistive-robots-review.md). *(Module 13.)*

### Perplexity
The standard language-model metric: the **geometric mean of `1/P̂(w_t | context)`** over a held-out corpus, equivalently `exp` of the average negative log-likelihood. Read it as "how many equally-likely words is the model effectively choosing between at each step" — lower is better. Comparable only across models scored on the same tokenization and the same treatment of sentence boundaries, which is why [Bengio et al. 2003](sources/bengio2003-neural-probabilistic-language-model.md) states its convention explicitly. *(Module 3.)*

### Perspective function / perspective operator
For a closed convex function `f`, its perspective is `f̃(x, λ) := λ·f(x/λ)` for `λ > 0`, extended so that `f̃(0,0) = 0`; for a set, the perspective is the cone over it. Convexity is preserved and conic representations carry over, so a solver that handles `X` handles `X̃`. The workhorse of [GCS](#gcs): multiplying a cost or constraint by a `0/1` flow variable is ill-defined when the cost is `∞` and the flow is `0`, and the perspective **switches the edge cleanly off instead** ([Marcucci et al. 2021](sources/shortest-paths-in-graphs-of-convex-sets-paper.md)). *(Classical-robotics branch.)*

### π0 / π0.6 (pi-zero)
[Physical Intelligence](entities/physical-intelligence.md)'s flagship cross-platform VLA. π0 ([source page](sources/pi-zero-paper.md)) uses a flow-matching action head on a pre-trained VLM backbone. *(Module 9.)*

### PFL
**Power and Force Limiting** — the ISO/TS 15066 collaborative mode that *permits* robot–human contact provided the impact energy stays below pain/injury thresholds. Instantiated numerically in [PACS](sources/pacs-paper.md): **0.014 J** for a constrained hand contact, **0.265 J** unconstrained, **0.001 J** for a fork near a head/eye. Contrast [SSM](#ssm). See [robot safety standards](concepts/robotics/robot-safety-standards.md). *(Classical-robotics branch.)*

### PLDM
**Planning with Latent Dynamics Models** — Sobal et al. ([2025 source page](sources/pldm-paper.md), [entity](entities/pldm.md); 2022 precursor [arxiv 2211.10831](https://arxiv.org/abs/2211.10831) not yet a wiki source page). End-to-end JEPA-style WM trained with VICReg-inspired anti-collapse + inverse-dynamics + similarity loss; ~6 anti-collapse hyperparameters per [LeWM](sources/leworldmodel-paper.md)'s critique. The most-cited "end-to-end JEPA before LeWM" baseline. *(Module 11.)*

### Policy
**Policy** — a function `π(a | o)` (or `π(a | s)`) mapping observation/state to an action (or action distribution). The thing IL and RL train: IL fits π to demonstrations, RL fits π to maximize expected reward. Action heads can be deterministic, Gaussian, categorical, k-means-discretized ([BeT](#bet) / [VQ-BeT](#vq-bet)), or diffusion-based ([Diffusion Policy](sources/diffusion-policy-paper.md)). *(Modules 6 & 8.)*

### PRM
**Probabilistic RoadMap** — Kavraki et al. 1996; the canonical *multi-query* sampling-based planner: sample collision-free configurations offline, connect neighbors into a roadmap graph, then answer queries by graph search. Base version is provably suboptimal (PRM\* is asymptotically optimal); in practice plans are post-processed by short-cutting. The comparison baseline [GCS](#gcs) beats — and, per the GCS authors, generalizes. See [motion planning](concepts/robotics/motion-planning.md). *(Classical-robotics branch.)*

### Predictor
The module in [JEPA](concepts/world-models/jepa.md)-line world models that maps a context embedding `z_t` (often plus an action `a_t`) to a predicted future embedding `ẑ_{t+1}`. Loss is computed in latent space against `z_{t+1} = encoder(x_{t+1})` — *not* against pixels. Typically a small MLP ([DINO-WM](entities/dino-wm.md)) or an [AR](#ar) transformer ([V-JEPA 2-AC](entities/v-jepa-2.md), [LeWM](entities/leworldmodel.md)). The predictor's existence — and the fact that it operates between embeddings rather than over pixels — is what makes "JEPA" predictive (the J for Joint and the P for Predictive). Optionally takes a latent variable `z` to capture irreducible uncertainty about the future ([LeCun 2022, §4.4](sources/lecun2022-path-towards-ami.md)). *(Modules 10–12.)*

### Positional encoding
**Positional encoding** — the signal that tells a [Transformer](#transformer) where each token sits in the sequence, since [self-attention](#sa) is permutation-invariant on its own. [Vaswani et al. 2017](sources/attention-is-all-you-need.md) used fixed sinusoids of varying frequency, added to the input embeddings; learned positional embeddings (as in [ViT](sources/vit-paper.md), over image patches) are the common modern alternative. *(Module 3.)*

### PPO
**Proximal Policy Optimization** — Schulman et al. 2017; the dominant on-policy actor-critic algorithm. *(Module 8.)*

### PWA
**PieceWise-Affine** system — dynamics `s⁺ = A_ν s + B_ν a + c_ν` that switch between a finite set of affine modes according to which convex region `(s,a)` lies in. The standard model for hybrid dynamics: *"almost any dynamical system whose nonlinearity is exclusively due to discrete logics"* can be written this way. Optimal control of PWA systems is the target application of the [GCS](#gcs) framework paper — one graph vertex per (time step, mode), dynamics as edge constraints. *(Classical-robotics branch.)*

### QCQP
**Quadratically Constrained Quadratic Program** — a quadratic objective under quadratic constraints; nonconvex in general. The natural form of quasi-static contact dynamics, where SO(2) rotation constraints and **force × distance** terms are bilinear. Its standard **semidefinite relaxation** turns each contact mode's feasible set into a [spectrahedron](#spectrahedron), which is convex and can therefore be a [GCS](#gcs) vertex — the route by which GCS reaches planning through contact ([Tedrake 2024](sources/tedrake-gcs-foundation-models-talk.md)). *(Classical-robotics branch.)*

### R3M
A pretrained visual encoder for manipulation (Nair et al. 2022); appears as a Diffusion Policy ablation. *(Module 7.)*

### Rule 30
[Wolfram](entities/stephen-wolfram.md)'s 1D elementary [cellular automaton](concepts/alife/cellular-automata.md) that produces apparent randomness from a trivial rule; the canonical example of [computational irreducibility](concepts/alife/cellular-automata.md). *(ALife branch.)*

### ReLU
**Rectified Linear Unit** — the activation function `max(0, x)`; default nonlinearity in deep networks since ~2012. *(Module 1.)*

### ResNet
**Residual Network** — He et al. 2015; CNN with skip connections (`x + F(x)`); enabled training of very deep networks; the BC-line baseline visual encoder. *(Module 2.)*

### RL
**Reinforcement Learning** — learn a policy that maximizes expected reward through environment interaction. Canonical textbook: [Sutton & Barto](sources/sutton-barto-rl-textbook.md). *(Module 8.)*

### RLT
**Reformulation-Linearization Technique** — Sherali & Adams; generate valid inequalities for a nonconvex program by multiplying existing valid inequalities together and linearizing the products. The [GCS](#gcs) MICP is first-level RLT specialized to one bilinear structure, generalized from polytopes to arbitrary closed convex sets and made **set-based** (it needs only a separation oracle, not the defining inequalities). Related hierarchies: Lovász–Schrijver, Lasserre/[SOS](#sos). *(Classical-robotics branch.)*

### Reachability analysis
Computing the set of all states a system can occupy over a time horizon given bounded inputs, disturbances, and measurement error — as opposed to simulating one trajectory. Set-based reachability underpins the **failsafe-trajectory** family of [safety filters](#safety-filter): execute the nominal motion only while a verified stopping motion remains available. Tooling in this wiki's sources: SaRA, CORA (Althoff). *(Classical-robotics branch.)*

### RECAP
**RL with Experience and Corrections via Advantage-conditioned Policies** — [Physical Intelligence](entities/physical-intelligence.md)'s recipe behind [π*0.6](entities/pistar06.md): train one VLA both unconditionally and conditioned on a binary *advantage indicator*, then roll out with the indicator on; equivalent to reweighting the data policy by `P(A > ε)`. Needs no action likelihoods, so it fits flow-matching heads; unlocks [CFG](#cfg) at inference. Independently rebuilt on π0.5 by [Larchenko](sources/larchenko-lehome-part1-rl-for-vlas.md). Limit: no exploration. *(Module 9.)*

### RNN
**Recurrent Neural Network** — sequence model that maintains a hidden state across timesteps; superseded by transformers for most tasks. *(Module 3.)*

### ROS / ROS 2
**Robot Operating System** — middleware for robotics software (publish-subscribe + services). *(Module 13.)*

### RUM
**Robot Utility Models** — Etukuru et al., NYU/Meta 2024 ([entity](entities/robot-utility-models.md)); zero-shot mobile-manipulation BC on [Stretch](entities/stretch.md). *(Module 13.)*

### SA
**Self-Attention** — the operation at the core of the [Transformer](#transformer): every token computes queries, keys and values, attends to all other tokens by scaled dot-product similarity, and aggregates their values. Gives a constant path length between any two positions, which is what replaced recurrence. Run in parallel across heads as [MHA](#mha). Introduced by [Vaswani et al. 2017](sources/attention-is-all-you-need.md); carried unchanged into [ViT](sources/vit-paper.md). *(Module 3.)*

### SAC
**Soft Actor-Critic** — Haarnoja et al. 2018; max-entropy off-policy actor-critic for continuous control. See [SAC](entities/sac.md) / [original paper](sources/sac-paper.md) / [Algorithms and Applications](sources/sac-applications-paper.md) (practical SAC = automatic temperature α); the algorithmic root of the [real-world robotic RL](concepts/learning/real-world-robot-rl.md) lineage. *(Module 8.)*

### SAE
**Sparse Autoencoder** — the workhorse of modern [mechanistic interpretability](concepts/safety/mechanistic-interpretability.md): a separately-trained wider, sparser recoding `z = SAE(activation)` whose individual units often correspond to human-readable concepts. Extraction is validated causally by **steering** — raise or lower a unit and see whether behaviour changes predictably. Introduced at scale by Anthropic (Templeton et al. 2024, un-ingested). ⚠️ Presupposes the **linear representation hypothesis**, which [Engels et al. (ICLR 2025)](sources/engels2024-not-all-features-one-dimensionally-linear.md) show is not universally true — some concepts are irreducibly multi-dimensional, making SAE features a linear approximation to a curved object. Neatly, they use **SAEs themselves** to find the structure SAEs miss, by clustering dictionary elements. See [neural geometry](concepts/safety/neural-geometry.md). *(Safety branch.)*

### SAHI
**Slicing Aided Hyper Inference** — Akyon et al. 2022; inference-time small-object trick — slice the image into overlapping patches, detect per patch, merge via [NMS](#nms). See [concept page](concepts/robotics/sahi-slicing-inference.md). *(Perception.)*

### Safety filter
A runtime mechanism between a policy and the actuators that takes the proposed action and emits the nearest action it can certify safe. Families: optimization-based ([CBF](#cbf), predictive safety filters) versus **reachability-based** (keep a verified failsafe trajectory available); post-hoc versus injected into the denoising process. The axis that predicts whether a filter destroys a learned policy is **path-consistent vs path-deviating**, not guarantee strength — see [safety filters for learned policies](concepts/robotics/safety-filters.md). *(Classical-robotics branch.)*

### SAM2
**Segment Anything Model 2** — Meta's promptable, class-agnostic segmentation model (Aug 2024, Apache-2.0; successor to SAM 2023). Given an image or video plus a point/box/mask prompt, returns pixel masks; v2 adds a streaming memory for **video object tracking** with occlusion handling, which is what makes it practical for labeling robot trajectory datasets. In this wiki it appears as an **offline labeler**: training-time mask targets for [WorldDP](entities/worlddp.md)'s object-centric encoder, and a structural control signal in [generative data augmentation](concepts/learning/generative-data-augmentation.md). It does not know what a cube is; someone has to prompt it. No entity page yet. *(Module 4.)*

### SGD
**Stochastic Gradient Descent** — gradient descent on minibatches; the canonical NN optimizer. *(Module 1.)*

### SOCP
**Second-Order Cone Program** — convex optimization over constraints of the form `‖Ax + b‖₂ ≤ cᵀx + d`. Sits between LP and SDP in expressiveness and cost; efficiently solved by MOSEK/Gurobi. The class [GCS](#gcs) motion planning reduces to — the entire point of choosing Bézier control points over [SOS](#sos) polynomials, which would have forced a mixed-integer *semidefinite* program instead. Exposed through [Drake](entities/drake.md)'s unified mathematical-program interface. *(Classical-robotics branch.)*

### Siamese network
NN architecture with two (or more) weight-tied sub-networks applied to two inputs, with a downstream head over the two embeddings. Introduced by [Bromley, Guyon, LeCun, Säckinger, Shah 1993](sources/bromley1993-siamese-signature-verification.md) for signature verification — two TDNNs + cosine + `±1` targets. Architectural ancestor of [Barlow Twins](sources/barlow-twins-paper.md), [VICReg](sources/vicreg-paper.md), [DINOv2](entities/dinov2.md)/[v3](entities/dinov3.md), and the J/A in [JEPA](concepts/world-models/jepa.md). See [concept page](concepts/world-models/siamese-network.md). *(Module 4.)*

### SIGReg
**Sketched Isotropic Gaussian Regularizer** — introduced by **[LeJEPA](sources/lejepa-paper.md)** (Balestriero & LeCun 2025; cited from [LeWM](entities/leworldmodel.md) as [25]). The single anti-collapse regularizer in LeWM: project latent embeddings onto `M` random unit-norm directions; run the **Epps–Pulley** univariate normality test on each 1-D projection; average the test statistics; backprop the result as a loss term. Justified by the **Cramér–Wold theorem** — matching all 1-D marginals of a `d`-D distribution is equivalent to matching the full joint distribution. Encourages an isotropic Gaussian latent and gives a provable anti-collapse guarantee with a single hyperparameter (`λ`, the SIGReg loss weight; default 0.1) vs. 4–6 for prior end-to-end JEPAs ([PLDM](#pldm)). See the [concept page](concepts/world-models/sigreg.md). *(Module 4 introduction; [Module 12 derivation](syntheses/curriculum/curriculum-12-lewm-deep-dive.md).)*

### SimCLR
**Simple framework for Contrastive Learning of Representations** — Chen et al. 2020; contrastive SSL with augmentation and a projection head. *(Module 4.)*

### SLAM
**Simultaneous Localization And Mapping** — classical robotics technique; out-of-scope for this curriculum but you'll see it. *(Out of scope.)*

### Slot attention
Locatello et al. 2020. A fixed number N of learned "slot" vectors iteratively cross-attend over a set of input features, with attention normalized **across slots per input** so slots compete for features and end up partitioning the input into entities; a [GRU](#gru) updates each slot per iteration. Unsupervised in the original; slot identity is then permutation-ambiguous across frames. [WorldDP](entities/worlddp.md) runs it over frozen [DINOv2](#dinov2) patch features and pins slot identity with [SAM2](#sam2) mask supervision. *(Module 11.)*

### SOS
**Sums Of Squares** — a polynomial is SOS if it can be written as a sum of squared polynomials, which certifies nonnegativity and is checkable by semidefinite programming. The standard tool for verified region-of-attraction and containment proofs in model-based control (LQR-Trees; the SOS-based mixed-integer planners [GCS](#gcs) defines itself against). Exposed as its own solver class in [Drake](entities/drake.md). *(Classical-robotics branch.)*

### Spectrahedron
The feasible set of a **semidefinite program** — the intersection of the cone of positive-semidefinite matrices with an affine subspace. Convex by construction, which is the whole point: relax a nonconvex contact-dynamics [QCQP](#qcqp) into an SDP and its feasible set becomes a legal vertex set for a [graph of convex sets](concepts/robotics/graphs-of-convex-sets.md). One spectrahedron per contact mode ([Tedrake 2024](sources/tedrake-gcs-foundation-models-talk.md)). *(Classical-robotics branch.)*

### Skip-gram
One of the two [word2vec](#word2vec) architectures ([Mikolov et al. 2013a](sources/mikolov2013-efficient-estimation-word-representations.md)). The inverse of [CBOW](#cbow): predict the surrounding words *from* the centre word, sampling `R ∈ [1, C]` words each side so distant words contribute less. Log-linear, no hidden layer. Much stronger on semantic analogies (55% vs CBOW's 24%), slightly weaker on syntactic. Trained with [hierarchical softmax](#hierarchical-softmax) or [negative sampling](#negative-sampling). *(Module 3.)*

### Soft alignment
Alignment represented as a **normalized weight distribution** over source positions rather than a discrete correspondence. Classical SMT treated alignment as a latent variable inferred by EM in a separate stage; [Bahdanau et al. 2014](sources/bahdanau2014-neural-machine-translation-align-translate.md) made it a soft weighting computed inside the network and trained by the same backprop pass. Handles cases hard alignment cannot — choosing `le/la/les/l'` for English `the` requires seeing the *next* word — and needs no `[NULL]` token for length mismatches. *(Module 3.)*

### SSM
**Speed and Separation Monitoring** — the ISO/TS 15066 collaborative mode that permits **no** contact: if a collision becomes reachable, the robot must reach a complete stop. The coexistence counterpart to [PFL](#pfl). *(Classical-robotics branch.)*

### STAC
**Statistical measures of Temporal Action Consistency** — [Sentinel](sources/sentinel-paper.md)'s detector for *erratic* generative-policy failures. Successive action chunks overlap in time, so the policy yields two distributions over the same future timesteps; their statistical distance (MMD, KL) measures how much it just changed its mind. Cumulated over the rollout and thresholded by [conformal prediction](#conformal-prediction). Well-posed under action multimodality, where comparing two *sampled* trajectories is not — but it costs a batch of policy samples per timestep, which [FAIL-Detect](sources/fail-detect-paper.md) measures at **36–44× slower** than a learned score. *(Evaluation branch.)*

### SSL
**Self-Supervised Learning** — train on unlabeled data by inventing a pretext task whose labels can be derived from the input itself. The umbrella for everything in self-supervised pretraining. *(Module 4.)*

### Task consistency
[OSCBF](sources/oscbf-paper.md)'s term for the right objective in a safety filter: rather than minimizing deviation in the **raw control input** (`‖u − u_nom‖²`, the standard [CBF](#cbf) filter), minimize deviation in an **output that reflects the task hierarchy** — operational-space and null-space joint accelerations. Filtering the wrong quantity keeps the robot safe but adds excess motion at the boundary of safety. Generalizes: any minimally-invasive filter must answer *"minimal in what?"*, and the actuator command is rarely the right answer. *(Classical-robotics branch.)*

### TD
**Temporal Difference** — bootstrap-style update using `r + γ V(s') − V(s)`; backbone of value-based RL. *(Module 8.)*

### TD-MPC
**Temporal Difference Model Predictive Control** — Hansen et al. 2022 / 2024 ([TD-MPC2 source page](sources/td-mpc2-paper.md), [entity](entities/td-mpc.md)); model-based control combining a learned latent dynamics model with MPC and TD-bootstrapping. Decoder-free (no pixel reconstruction). Baseline in [LeWM](sources/leworldmodel-paper.md). *(Module 10.)*

### Thompson sampling
Bayesian bandit rule: keep a posterior per arm (e.g. Beta for a binary reward), sample one value from each, play the largest. In this wiki: the **online tuner of inference-time hyperparameters** (execution length, guidance scale, candidate count, noise temperature …) during RL rollout collection in [Larchenko's LeHome solution](sources/larchenko-learning-to-fold-tech-report.md) — a factorised bandit with decaying posteriors, frozen for submission. *(Module 8.)*

### TPU
**Tensor Processing Unit** — Google's NN-specialized accelerator. *(Throughout.)*

### Transformer
NN architecture ([Vaswani et al., *Attention Is All You Need*, NeurIPS 2017](sources/attention-is-all-you-need.md)) built around **self-attention** instead of recurrence. A stack of identical blocks; each block applies multi-head self-attention + an MLP + residual connections + [LN](#ln). Replaced [RNNs](#rnn) / [LSTMs](#lstm) as the dominant sequence model and now spans three major shapes: **encoder-only** (BERT, [DINOv2](entities/dinov2.md), [ViT](#vit) for representation learning), **decoder-only** (GPT-family, [LLMs](#llm), [AR](#ar) world-model [predictors](#predictor) as in [LeWM](entities/leworldmodel.md)), and **encoder-decoder** (the original — translation, [VLA](#vla) action heads). Positional information is injected externally — learned position embeddings, sinusoidal embeddings, or modern variants like axial RoPE (used in [DINOv3](entities/dinov3.md)). *(Module 3.)*

### TRPO
**Trust Region Policy Optimization** — Schulman et al. 2015; PPO's predecessor with a hard trust-region constraint. *(Module 8.)*

### UMI
**Universal Manipulation Interface** — Chi et al., RSS 2024 ([source page](sources/umi-paper.md)); hand-held gripper for collecting in-the-wild demonstrations at high throughput (111 demos/hr). *(Module 7.)*

### URDF / MJCF / USD
Robot description formats — XML-based ([URDF](concepts/world-models/world-model-simulators.md) for ROS, MJCF for [MuJoCo](entities/mujoco.md)) and scene-description ([USD / OpenUSD](entities/openusd.md) for NVIDIA Omniverse). *(Module 13.)*

### VAE
**Variational Autoencoder** — Kingma & Welling 2013 ([source page](sources/vae-paper.md), [concept page](concepts/learning/variational-autoencoder.md)); AE with a probabilistic latent space and KL regularization. *(Module 5.)*

### VICReg
**Variance-Invariance-Covariance Regularization** — Bardes, Ponce, LeCun 2022; non-contrastive SSL that prevents collapse via variance and covariance penalties. Same author family as JEPA / SIGReg. *(Module 4.)*

### Visibility graph
Graph over sampled configurations with an edge between any two connected by a straight collision-free line, **regardless of distance** (unlike a [PRM](#prm)'s k-nearest wiring). A **clique** in it — mutually visible samples — approximately corresponds to a convex region of the underlying space, so an approximate **minimum clique cover** of the visibility graph decides where to place [IRIS](#iris) regions. This is what replaced the hand-placed seeds in the original [GCS](#gcs) planner ([Tedrake 2024](sources/tedrake-gcs-foundation-models-talk.md)). *(Classical-robotics branch.)*

### ViT
**Vision Transformer** — [Dosovitskiy et al. 2020 (*An Image Is Worth 16x16 Words*)](sources/vit-paper.md). An image is split into a grid of non-overlapping patches (typically 14×14 or 16×16 pixels); each patch is flattened + linearly projected into a token; a learnable `[CLS]` token is prepended; positional embeddings are added; the resulting sequence is fed through a standard [transformer](#transformer) encoder. Output: a patch-token sequence plus the `[CLS]` token, which serves as the global image embedding. Sized by depth + width: ViT-S/14, ViT-B/14, ViT-L/14, ViT-g/14 (~1.1B params, [DINOv2](entities/dinov2.md)), ViT-7B/16 ([DINOv3](entities/dinov3.md)). The default visual [encoder](#encoder) in JEPA-line models including [LeWM](entities/leworldmodel.md), [V-JEPA 2](entities/v-jepa-2.md), and every DINO-line world model. *(Module 3.)*

### V-JEPA / V-JEPA 2 / V-JEPA 2-AC / V-JEPA 2.1
**Video JEPA** family from Meta FAIR; "AC" = Action-Conditioned. See [V-JEPA 2 entity](entities/v-jepa-2.md). *(Module 11.)*

### VLA
**Vision-Language-Action** — VLM adapted to emit *actions* rather than text; the dominant 2024–2026 generalist-policy paradigm. See [VLA concept](concepts/learning/vla-models.md). *(Module 9.)*

### VLM
**Vision-Language Model** — multimodal model accepting image + text, emitting text (e.g. GPT-4V, Gemini, Claude with vision). Descends from [CLIP](entities/clip.md)'s demonstration that natural language can supervise vision at scale. *(Module 9.)*

### VQ-BeT
**Vector-Quantized Behavior Transformer** — Lee et al. 2024; replaces BeT's k-means with a learned VQ codebook; top performer in [RUM](entities/robot-utility-models.md) ablations. *(Module 7.)*

### WAM
**World-Action Model** — a model that jointly couples a world model and an action model, so the same network can do forward dynamics, inverse dynamics, **and** act as a policy (predicting actions *and* their visual consequence). Instances: [Cosmos 3](sources/cosmos-3-technical-report.md), DreamZero, GE-Sim2. See [WAM concept](concepts/world-models/world-action-model.md). *(Module 10.)*

### WBC
**Whole-Body Control** — coordinating all of a high-DoF humanoid's joints into stable, dynamically-feasible motion (walk/jump/crouch/loco-manipulate); for learned humanoids, usually posed as RL **motion tracking** of retargeted human mocap. The low-level "System 1" beneath a [VLA](#vla). See [WBC concept](concepts/robotics/whole-body-control.md); instances [SONIC](sources/sonic-paper.md), [MotionBricks](sources/motionbricks-paper.md), [BumbleBee](sources/bumblebee-experts-to-generalist-wbc.md) — all on the [Unitree G1](entities/unitree-g1.md).

### WFM
**World Foundation Model** — NVIDIA marketing term for very-large generative-video world models like [Cosmos](entities/nvidia-cosmos.md). A *type* of WM, not a synonym. *(Module 10.)*

### WM
**World Model** — learned predictive model of environment dynamics: `s_{t+1} = f(s_t, a_t)`. See [concept page](concepts/world-models/world-model.md). *(Module 10.)*

### word2vec
The two [Mikolov et al. 2013](sources/mikolov2013-efficient-estimation-word-representations.md) papers ([and](sources/mikolov2013-distributed-representations-words-phrases.md)) plus the C implementation released with them — [CBOW](#cbow) and [Skip-gram](#skip-gram) trained with [hierarchical softmax](#hierarchical-softmax) or [negative sampling](#negative-sampling). The step where learned embeddings stopped being a byproduct of a language model and became a **downloadable artifact**: pretrained vectors over 100B+ words, 1.4M named entities. Source of the `king − man + woman ≈ queen` analogy result — which is real, and whose nearest-neighbour search **excludes the input words**. *(Module 3.)*

### YOLO
**You Only Look Once** — Redmon et al. 2016; the single-stage real-time object-detector family. The modern lineage (…v8 / v10 / v11 / v26) is maintained as [Ultralytics YOLO](entities/ultralytics-yolo.md); YOLOv11n is the edge-sized variant used in [child detection](sources/ptit-yolov11n-child-detection.md). *(Perception.)*

---

## Mentioned in
- [Robot-learning curriculum](syntheses/curriculum/robot-learning-curriculum.md) — primary consumer.
- [Index](index.md).
- Linked from individual module synthesis pages as they're written.
