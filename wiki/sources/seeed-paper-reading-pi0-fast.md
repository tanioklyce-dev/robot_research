---
title: "FAST and π0-FAST: How Efficient Action Tokenization Accelerates Robot Learning (Seeed paper deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_pi0_fast/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_pi0_fast/
local_path: raw/2026-12-06-seeed-paper-reading-pi0-fast.md
sha256: 3c2796a9c54ac913aed3d0970e6566afef67e68468d976843b1bb5a1771c8e64
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-11-04
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, fast, pi0-fast, action-tokenization, dct, bpe, autoregressive, physical-intelligence, droid, inference-latency, lerobot]
---

## Summary

A teaching walkthrough of the [FAST paper](fast-paper.md) ("FAST: Efficient Action Tokenization for Vision-Language-Action Models", arXiv 2501.09747v1, 19 pages), from Part 3 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. It separates three things that are often merged: **FAST** is the tokenization method, **FAST+** is the pre-trained universal tokenizer, and **π0-FAST** is the autoregressive policy trained with it. It works a full numerical example through DCT, quantization, flattening and BPE, and it is careful about what the paper's claims do and do not cover. The most useful point for deployment: "five times faster" is about **training** GPU hours, and π0-FAST **inference is slower** than π0.

> [!note] Secondary source; the primary is already in the wiki
> The [FAST paper page](fast-paper.md) is the authority and the PDF is in `raw/`. The compression table and pipeline match. Seeed adds the policy configuration, the optimiser settings, the DROID training recipe, the latency comparison, and several places where the paper is internally inconsistent. Items marked "checked" below were confirmed against the PDF text.

## Key claims

### The tokenizer
- Pipeline: per-dimension normalisation (1st and 99th percentiles mapped to −1 and 1) → DCT along time, independently per action dimension → scale by `γ` and round → flatten frequency-first (all dimensions at the lowest frequency, then the next) → BPE.
- **Only quantization is lossy.** DCT is invertible and BPE is lossless on the integer sequence. BPE is the only learned component and trains in minutes.
- Dataset-specific experiments use `γ = 10` and vocabulary 1024.
- Frequency-first ordering gives more stable rollouts than dimension-first, because the global low-frequency shape is predicted first.
- Chunks are one second long, so the horizon follows the control rate: 15 steps at 15 Hz, 20 at 20 Hz, 50 at 50 Hz. A FAST token does not correspond to a timestep, a joint or a whole action. Decoding still returns the full `H × D` array.
- Compression (the paper's Table I):

| Dataset / task | Dim | Rate, steps | Pointwise tokens | Mean FAST tokens | Compression |
|---|---|---|---|---|---|
| BridgeV2 | 7 | 5 Hz, 5 | 35 | 20 | 1.75× |
| DROID | 7 | 15 Hz, 15 | 105 | 29 | 3.6× |
| Table bussing | 7 | 20 Hz, 20 | 140 | 28 | 5.0× |
| T-shirt folding | 14 | 50 Hz, 50 | 700 | 53 | 13.2× |

- **FAST+** is trained on about one million **one-second chunks**, not one million episodes, with actions padded to **32 dimensions** (checked). That padding differs from π0's 18-dimension interface and is not a hard limit: the offline compression table includes 40D humanoid data.
- FAST+ compression tests on other embodiments are offline. They are not policy results on humanoids or dexterous hands.

### The π0-FAST policy
- Backbone [PaliGemma](../entities/paligemma.md)-3B. Two or three 224×224 images, each encoded separately. Proprioceptive state is binned into 256 levels and tokenized as integer text. Action tokens overwrite rarely used slots in the VLM vocabulary. There is no flow-matching expert. All weights are fine-tuned.
- Training (as relayed by Seeed): 1,000 linear warm-up steps, learning rate 5×10⁻⁵, AdamW with β₁ = 0.9 and β₂ = 0.95, no weight decay, gradient clipping at 1, EMA 0.999.
- Decoding is greedy for most tasks. Bimanual shirt folding, toast removal and laundry use **temperature 0.7** (checked), which the authors found helps the policy leave near-stationary initial poses.
- **[DROID](../entities/droid.md) policy:** 75k successful episodes, about 21M samples, batch 256 for 240k iterations, about three epochs (checked). Seeed adds about four days on eight H100s. One external and one wrist image, with the external camera and the language annotation chosen at random in training. Actions are joint velocities plus absolute gripper position. It predicts 15 steps and executes 8 or 15 open loop.
- [LIBERO](../entities/libero.md): four suites trained jointly on about 270k samples for 40k iterations.

### Results (paper)
- Pointwise binning makes little progress on 20 Hz table bussing and 50 Hz shirt folding. FAST and FAST+ learn both. A learned FSQ tokenizer trails FAST on these tasks. FAST+ is close to dataset-specific FAST.
- Against π0 on single datasets: comparable on LIBERO and shirt folding; on table bussing π0 needs about three times as many steps to approach π0-FAST; on DROID π0-FAST follows language more reliably and π0 often ignores it. The paper does not establish why.
- At scale, π0-FAST matches π0 overall with about **one-fifth of the GPU hours**. π0-FAST still trails on toast removal.
- **Inference latency, RTX 4090, one-second chunk: π0 under 100 ms, π0-FAST about 750 ms** (checked against the PDF, §VI-E). π0-FAST decodes 30 to 60 tokens through the full backbone, while π0 repeats only its 300M expert for ten steps.
- Replacing binning with FAST+ in [OpenVLA](../entities/openvla.md) (after adding multi-image input and one-second chunks) substantially improves shirt folding.

### Inconsistencies in the paper that Seeed records
- Appendix E says the DROID evaluation has **16 tasks** while Table II lists **17 names**. Trials sum to 44 either way. The "16 tasks and 44 trials" wording is checked in the PDF.
- Table I lists DROID and table bussing as 7D. Appendix Table III uses 8D versions of some of the same datasets.
- §VI-F describes the large-scale comparison as zero-shot, but Appendix E specifies task fine-tuning for laundry folding. Bagging and toast use the pre-trained model directly.
- §VI-C calls the FAST+ test data unseen, but Table III includes platforms and tasks also named in tokenizer training. FAST+ training also includes data from the real evaluation tasks.
- Algorithm 1 starts at the DCT and omits normalisation, which the prose specifies.

### LeRobot integration
- `--policy.type=pi0_fast --policy.pretrained_path=lerobot/pi0fast-base`. Tokenizer training is a separate workflow.
- `--policy.max_action_tokens=256` caps FAST tokens per chunk. It is not the number of action steps.
- `--policy.gradient_checkpointing=true --policy.dtype=bfloat16` for memory.
- Seeed gives no reproduction score for π0-FAST.

## Cross-check against the primary

- **Agree:** the pipeline, `γ = 10` and vocabulary 1024, the Table I compression figures, about 30 tokens per arm per second, PaliGemma-3B and Prismatic-7B backbones, and the up-to-5× training-time claim.
- **Unit to keep straight.** The [primary page](fast-paper.md)'s summary says FAST+ was "trained on 1M robot trajectories" and its key claims say "~1M 1-second action chunks". The second wording is the precise one. Seeed states it directly: *"Its million training samples are mainly one-second chunks, not a million complete task episodes."*
- **"Fully analytical + invertible"** on the primary page is true of DCT and BPE but not of the whole pipeline. Rounding is lossy, as that page's own open question says.
- **Attribution of the 750 ms figure.** The [FAST entity page](../entities/fast-action-tokenization.md) cites the 750 ms decode time to the Knowledge Insulation paper. The FAST paper reports it itself in §VI-E, alongside π0's sub-100 ms figure. The primary page omits it.
- **Scope of "zero-shot".** The primary page's "first zero-shot DROID evaluation in a completely unseen environment" is, per Seeed, the authors' own assessment at publication. The multi-university deployments are qualitative, with no reported success rates.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [FAST / π0-FAST](../entities/fast-action-tokenization.md) · [π0](../entities/pi-zero.md) · [Physical Intelligence](../entities/physical-intelligence.md) · [PaliGemma](../entities/paligemma.md) · [OpenVLA](../entities/openvla.md) · [RT-2](../entities/rt-2.md) · [DROID](../entities/droid.md) · [LIBERO](../entities/libero.md) · [LeRobot](../entities/lerobot.md)

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Flow matching](../concepts/learning/flow-matching.md) (the π0 comparison) · [Knowledge insulation](../concepts/learning/knowledge-insulation.md) (later use of FAST tokens as a training signal) · [Cross-embodiment](../concepts/learning/cross-embodiment.md)

## Open questions

- A 750 ms chunk at 15 to 50 Hz control means the robot runs open loop for most of a second. Seeed notes static tasks tolerate this and dynamic ones were left to future work.
- The paper's v1 does not specify how invalid token sequences (wrong decoded length) are repaired. Seeed warns against presenting padding or truncation as the paper's method. What does the LeRobot implementation do?
- π0-FAST following language better than π0 on DROID has no established cause in the paper.
