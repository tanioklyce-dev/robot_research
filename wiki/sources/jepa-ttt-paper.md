---
title: "JEPA-TTT: Persistent Test-Time Training of Latent World Models for Planning under Dynamics Shifts (Zhang, Ye et al., 2026)"
type: source
url: https://arxiv.org/abs/2610.00722
local_path: raw/2610.00722v1.pdf
sha256: fb3f211c969252f951a77bca8bb15c9311eff7d404adb5da1471ce5b5642e890
author: Zheyuan Zhang, Suyu Ye, Nakul Agarwal, Hossein Nourkhiz Mahjoub, Ehsan Moradi Pari, Daniel Khashabi, Tianmin Shu, Vaishnav Tadiparthi
published: 2026-09-30
ingested: 2026-12-05
venue: "arXiv (cs.LG), v1. Accepted to the World Models in Physical AI Workshop @ NeurIPS 2026."
format: "paper, 32 pp (8 main + appendices). Affiliations: Honda Research Institute USA; Johns Hopkins University (first two authors were HRI interns). Project page: jepa-ttt.github.io."
tags: [jepa, world-model, test-time-training, test-time-adaptation, dynamics-shift, replay, persistence, leworldmodel, reward-head, cem, mpc, pusht, two-room, reacher, ogbench-cube, honda, jhu]
---

# JEPA-TTT (Zhang, Ye et al., 2026)

## Summary

Adapts only the **latent dynamics predictor** of a pretrained action-conditioned JEPA world model ([LeWorldModel](../entities/leworldmodel.md)) during deployment, under a *single, fixed* dynamics shift. The visual encoder and an offline-trained **reward head** stay frozen. The defining choice is **persistence**: predictor weights, optimizer state and replay buffer all carry across episode boundaries, so adaptation accumulates over 500 test episodes rather than resetting per task as [AdaJEPA](../entities/adajepa.md) does. Updates use **dense replay**: a prediction window starts at every environment step (every frameskip offset), windows go into a growing buffer, and minibatches are sampled uniformly. Planning needs **no goal image and no online reward**: CEM ranks candidates with the frozen reward head over predicted latents.

## Key claims

- **Improves planning on all 8 shifts** in 4 environments (PushT action rotation / contact rotation; Two-Room spatial wave / grid rotation fields; Reacher joint-phase / harmonic fields; OGB-Cube quadratic crosstalk / delayed cyclic actuation). Shifts change dynamics only: observation map, score, action space and horizon are unchanged.
- **Mean best held-out score 0.267 → 0.678** (+153%); **mean normalised AUC 0.267 → 0.571** (+113%). It beats PPO-TTT (oracle environment reward over the same 500 episodes) and AdaJEPA on every shift and both metrics (Table A2).
- **Autoregressive five-block latent MSE drops by 83% on average** after 500 episodes. Prediction and planning improve together (Fig. 7).
- On 6 of 8 shifts, the best score after 500 online episodes is close to, or slightly above, an **offline reference trained on 3,000 episodes from the shifted environment** for 20 epochs.
- **Persistence is the main lever.** In a matched control with episode-local windows and the same number of updates, retaining predictor and optimizer state lifts best score **0.289 → 0.729** and AUC 0.273 → 0.637 (Table A5).
- **Dense windows matter more than replay.** Compute-matched sparse > sparse (more optimisation); dense stream > compute-matched sparse (temporal coverage); dense replay ≈ dense stream on best score (0.678 vs 0.671) with a small AUC gain (0.571 vs 0.548).
- Fig. 3 gives a qualitative mechanism: under shift, the frozen model **ranks the worse of two plans higher**, and adaptation restores the ordering. With the reward head fixed, any change in plan ranking can only come from the dynamics.

> [!warning] The AdaJEPA baseline is a re-implementation in a different setting
> AdaJEPA conditions planning on a goal image and resets each episode. Here it is run **without a goal image**, with JEPA-TTT's reward head and CEM, from the same LeWM checkpoint, and reloaded before every episode. Its near-zero gains (mean 0.267 → 0.297; *below* frozen on Two-Room grid rotation, 0.203 vs 0.211) therefore measure *episode-local adaptation in this protocol*, not AdaJEPA as published. The comparison does isolate persistence well, and that is the paper's actual claim.

## Stated limitations

- One fixed shift. **No sequence of shifts, no return to training dynamics**, so retention, forward/backward transfer and **catastrophic forgetting are not measured**. Frozen encoder and reward head mean visual or reward shifts are out of scope.

## Entities mentioned

- [LeWorldModel](../entities/leworldmodel.md) (the pretrained base, "i.e., LeWorldModel"); [AdaJEPA](../entities/adajepa.md) (concurrent; baseline); Honda Research Institute USA; Johns Hopkins (Khashabi, Shu).

## Concepts touched

- [Test-time adaptation](../concepts/learning/test-time-adaptation.md): episodic vs persistent adaptation.
- [Continual learning](../concepts/learning/continual-learning.md): persistent adaptation without a forgetting measurement.
- [JEPA](../concepts/world-models/jepa.md), [world-model simulators](../concepts/world-models/world-model-simulators.md).

## Open questions

- **Three deployment runs per shift**, with one pretrained model per task.
- A reward head trained on score labels is a stronger assumption than AdaJEPA's goal image for a real robot: someone must label task progress offline.
- The **persistence result and the forgetting risk are the same property.** The paper's limitations admit it, but no experiment measures both. For a household robot whose dynamics change and then change back (a loaded gripper, then an empty one), this is the deciding question.
