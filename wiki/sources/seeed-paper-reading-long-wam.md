---
title: "Long-WAM: Making Visual History Useful for Prediction and Control (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_long_wam/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_long_wam/
local_path: raw/2026-12-06-seeed-paper-reading-long-wam.md
sha256: 284ca015dce6bfe36bdedc02f839539e90db8f1d015edef689a0265a4a8557b8
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-20
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, long-wam, world-action-model, long-context, autoregressive-video, inverse-dynamics, kv-cache, asynchronous-inference, libero, robotwin, robocasa, lerobot]
---

## Summary

A short teaching walkthrough of **Long-WAM** ("Long-WAM: Scaling the Context of World-Action Models", arXiv 2610.10528v1), from Part 5 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. The paper's claim, as relayed, is that a longer observation window helps a world-action model only if the video backbone was pretrained **autoregressively**, so that it already learned to predict the future from the past. A bidirectional video initialisation does not gain the same benefit from added history. Long-WAM's main variant predicts partly denoised future video latents and then infers actions from history plus those latents. The page names no authors or lab and is thin on numbers.

> [!note] Secondary source; no primary in the wiki
> The Long-WAM paper is not ingested. The only prior mention is one line in the [LeRobot v0.7.0 release notes](lerobot-v0-7-0-release.md) ("Long-WAM (about 99%)"), which this page's reproduction figure matches.

## Key claims

- **Video pretraining.** "LongLive2.0-Robot" continues from an autoregressive LongLive-2.0 checkpoint on robot and egocentric video, with no common action space required. Attention is block-causal. Teacher forcing supervises several chunks in parallel, and buffered-error perturbations teach recovery from errors in the history.
- **Attention rules.** Video queries read their own and earlier visual blocks and never read actions. Action queries read history, the partly denoised future latents, and the whole action chunk.
- **IDM variant (predict, then act).** Predict future latents, prefill a layer-wise visual key/value cache from observed and predicted latents, then denoise the action chunk against that cache. No RGB is decoded. The paper's "V4" setting stops video denoising at noise level σ = 0.9.
- **Training against deployment.** Action training is conditioned on forward-noised **ground-truth** future latents. Deployment substitutes predicted ones. The action pass detaches the visual cache, so the action loss updates only the action expert and proprioceptive adapter.
- **Contrast with [Fast-WAM](../entities/fast-wam.md):** Long-WAM keeps predicted future conditions at inference.
- **Runtime.** A streaming VAE encodes new observations incrementally. Asynchronous execution prepares the next chunk during the current one, and a handoff is on time when the chunk is ready within the overlap (ready time ≤ overlap ticks × tick duration). The paper reports **107.4 ms on an RTX 5090** including future-latent prediction, under its optimised configuration.

### Paper results (as relayed by Seeed)

| Paper configuration | LIBERO mean | LIBERO-Long | RoboTwin mean |
|---|---|---|---|
| Without future prediction | 97.3% | 94.5% | 92.0% |
| Joint co-denoising (CoD) | 97.8% | 95.8% | 93.6% |
| IDM | 99.5% | 99.5% | 94.4% |

- **Context scaling.** Robot-domain autoregressive initialisation peaks at **2.4 s** of history on LIBERO-Long and **19.2 s** on RoboCasa. Longer windows do not keep improving. Long-context RoboCasa GR-1 performance reaches **78.7%**. Seeed gives no per-setting table; the result is a figure.
- **Dynamic tasks.** DOMINO success after dynamic-data fine-tuning is **34.9%**.
- **Real robots** (Unitree G1 and YAM): dynamic cup stacking succeeds in **19 of 20** trials, against 0 for π0.5 and Fast-WAM in that setup. The composite-task experiments add a separate high-level planner, so those results belong to the combined system.

### LeRobot integration (v0.7.0)
- `--policy.path=Efficient-Large-Model/Long-WAM-LIBERO-IDM-LeRobot` loads the IDM weights. Native IDM and CoD checkpoints, fine-tuning and **synchronous** inference are supported. The original `model.pt` bundles are not LeRobot checkpoint directories.
- LIBERO release: two 224 × 224 cameras, 7D actions, 8D state, `past_obs_steps=48` (2.4 s at 20 Hz), `inference_action_horizon=80`, `n_action_steps=10` (0.5 s).
- `select_action` must be called every control tick, including while queued actions are being consumed, so the history stays current. `reset()` clears history and queue.
- **LeRobot reproduction, IDM checkpoint:** 99.4% / 99.8% / 97.8% / 99.0% per suite (the page does not label which suite is which), 500 episodes per suite, **99.00% overall**, against the paper's 99.5%. The **CoD checkpoint averages 98.45%**, against the paper's 97.8%.
- Generic async/RTC is not validated in the adapter. The paper's streaming and asynchronous execution, and therefore its 107.4 ms figure, are not what the adapter runs.
- Changing `past_obs_steps` at inference is not context-scaling training.

## Cross-check against the wiki

- The [LeRobot v0.7.0 release notes](lerobot-v0-7-0-release.md) say "Long-WAM (about 99%)". Seeed's 99.00% for the IDM adapter agrees.
- Fast-WAM's own LIBERO mean is 97.6% ([Fast-WAM paper](fast-wam-paper.md)), close to Long-WAM's 97.3% no-future-prediction row. The two are separate models on separate runs, and Seeed does not make this comparison.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [LeRobot](../entities/lerobot.md) · [Fast-WAM](../entities/fast-wam.md) · [π0.5](../entities/pi-zero-5.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [RoboCasa](../entities/robocasa.md) · [Unitree G1](../entities/unitree-g1.md) · [YAM](../entities/yam.md) · Long-WAM, LongLive-2.0 and DOMINO have no entity pages.

## Concepts touched

[World-action model](../concepts/world-models/world-action-model.md) · [Per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md) · [Flow matching](../concepts/learning/flow-matching.md)

## Open questions

- Who wrote it? The checkpoint sits under the `Efficient-Large-Model` Hugging Face organisation, and Seeed names no authors.
- The IDM row is 2.2 points above the no-future row on LIBERO mean and 5.0 on LIBERO-Long. The [Fast-WAM paper](fast-wam-paper.md) found that generating the future at test time barely changes its mean score. The paper is needed to see whether the two results are measured under comparable conditions.
- How large is the gap between autoregressive and bidirectional initialisation at each context length? Seeed describes the figure but gives one number.
- 34.9% on DOMINO and 19/20 on dynamic cup stacking are both called dynamic-task results. What separates them?
- What does the synchronous LeRobot adapter cost per chunk?
