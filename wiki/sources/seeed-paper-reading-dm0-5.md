---
title: "DM0.5: Historical Context and Trajectory Alignment for the Open World (Seeed technical-blog deep-dive)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_dm05/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_dm05/
local_path: raw/2026-12-06-seeed-paper-reading-dm0-5.md
sha256: 1f8981e35b3be7f603d4db27fd03ce5f505b3921ffeec79c554fc799d17dca55
author: "Seeed Studio (page last edited by liujunjie)"
published: 2026-11-10
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, dm0-5, dexmal, vla-models, visual-history, embodied-cot, trajectory-alignment, flow-matching, libero, robotwin, robochallenge, lerobot]
---

## Summary

A teaching walkthrough of **DM0.5** ("An Open-World Foundation Model for General-Purpose Embodied Intelligence") from Dexmal, in Part 4 of [Seeed Studio](../entities/seeed-studio.md)'s "Paper Deep-Dives" series. **The source is Dexmal's technical blog and public code, not a paper**: Seeed labels the page a "technical blog deep-dive" and links no arXiv id. DM0.5 is a **4B VLM with a 680M flow-matching action expert**. It adds three things: compressed **visual history** of up to about 60 s, **11 autoregressive embodied-reasoning tasks** as extra training supervision, and **trajectory alignment**, which matches predicted actions to a denser ground-truth trajectory by dynamic programming so that demonstrator pauses do not misalign the targets. It reports 99.0% on LIBERO and 43.0% full-task success on the real-robot RoboChallenge Table30 v2.

> [!note] Secondary source; no primary in the wiki
> The Dexmal blog (`dexmal.com/blog/dm0.5`) is not ingested, and there is no paper. Figures below are Seeed's reading of that blog and are unchecked. The wiki's other DM0.5 coverage is the [LeRobot v0.7.0 release](lerobot-v0-7-0-release.md) and the [RoboDojo](../entities/robodojo.md) leaderboard. The 4B + 680M split agrees with the release blog, which names the VLM as Gemma3-4B.

## Key claims

### Mechanisms
- **Context Abstraction Layer (history).** Past frames are sampled and each history slot is compressed to a fixed number of visual tokens, processed alongside the current observation. The public implementation uses 2D average pooling on the visual feature grid. The blog reports up to about **60 s** of task history.
- **Embodiment CoT tasks.** **11 autoregressive text tasks** are added to robot-data training, in three groups: task planning, event and environment prediction, and action generation. Seeed states this is a training objective and the model is not required to emit a reasoning trace before acting.
- **Trajectory Alignment Layer.** A fixed-length prediction is matched to anchor points on a denser ground-truth trajectory. Matches must be monotonic in time and are found by dynamic programming. The blog also describes a continuity constraint between anchors but **does not give its formula**. Alignment changes training targets only.
- **Action generation.** Flow matching, **10 internal updates for a 50-step chunk** by default.
- **Data.** Robot manipulation, embodied navigation, egocentric human manipulation, and general image and video data. Cleaning removes anomalous and long idle segments and corrects labels. In base training the VLM uses a lower learning rate than the action expert.

### Results (as relayed by Seeed from the blog)
| Benchmark | DM0.5 | π0.5 (same table) |
|---|---|---|
| LIBERO, mean of four suites | 99.0% | 96.9% |
| RoboTwin 2.0 clean | 93.6% | 82.7% |
| RoboTwin 2.0 randomized | 93.3% | 76.8% |

- **RoboChallenge Table30 v2 (real robots):** one multitask policy per embodiment. **Full-task success 43.0%; overall score 54.42.** These are two metrics.
- **Zero-shot:** DM0.5-Droid vs π0.5-Droid on Franka, and DM0.5 vs DM0 on Dexmal-Mirror. DM0.5 is better in most action and semantic categories. On Franka it ties on "Move" and is worse on "Status" constraints. Seeed gives no numbers; the result is a bar chart.
- **Camera perturbation:** wrist camera fixed, two external cameras varied over nine configurations, 10 trials each, success between 80% and 100%.
- Memory (returning a cup to its original place, following a demonstrated battery-placement rule) and human-perturbation results are demonstrations without quantitative controls.
- **No ablation separates history, reasoning tasks and trajectory alignment.** Seeed says so directly.

### LeRobot integration
- Checkpoints: `lerobot/dm05_base` (fine-tuning start) and `lerobot/dm05_libero`.
- Official LIBERO recipe: `--policy.add_state=false --policy.chunk_size=10 --policy.n_action_steps=10`. Robot state is left out of the prompt.
- **The standard LeRobot integration does not expose OpenDM's separate historical-image input.** Seeed: "The LIBERO options above cannot directly test the model's memory capability."
- **Standard LeRobot fine-tuning uses only the flow-matching loss.** It does not reproduce the blog's reasoning tasks or trajectory-alignment training.
- **Reproduction score:** Seeed gives none. The [LeRobot v0.7.0 release blog](lerobot-v0-7-0-release.md) reports `lerobot/dm05_libero` at **197/200 (98.5%) on a LIBERO reproduction check**, against the blog's 99.0%. Three failures in 200 episodes does not distinguish the two.

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [LeRobot](../entities/lerobot.md) · [π0.5](../entities/pi-zero-5.md) · [LIBERO](../entities/libero.md) · [RoboTwin](../entities/robotwin.md) · [DROID](../entities/droid.md) · [Franka](../entities/franka-panda.md) · [Gemma 3](../entities/gemma3.md) (backbone per the release blog) · [RoboDojo](../entities/robodojo.md) (DM0.5 is the best trained policy on its 2026-09-10 sim board)

No pages: Dexmal, DM0, DM0.5, OpenDM, RoboChallenge Table30, Dexmal-Mirror.

## Concepts touched

[VLA models](../concepts/learning/vla-models.md) · [Chain of thought](../concepts/learning/chain-of-thought.md) · [Flow matching](../concepts/learning/flow-matching.md) · [Imitation learning](../concepts/learning/imitation-learning.md) · [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md)

## Open questions

- Of DM0.5's three additions, the LeRobot port carries none in fine-tuning: no history input, no reasoning tasks, no trajectory alignment. What a user gets from `dm05_base` is the pretrained weights that those methods produced.
- The [RoboDojo paper](robodojo-paper.md) recorded the predecessor DM0 at 0.0% on real robots with erratic motion that needed safety intervention. DM0.5 is later the best trained policy on the RoboDojo simulation board at 19.34%. Whether the erratic-motion problem is fixed on hardware is not addressed here.
- The trajectory-continuity constraint has no published formula, and there is no paper. The method cannot be reimplemented from this page.
- The π0.5 RoboTwin clean baseline here (82.7%) is the same figure the LeRobot release blog quotes beside LingBot-VLA 2.0. Is it one shared upstream measurement?
