---
title: Skild AI
type: entity
subtype: company
created: 2026-08-29
updated: 2026-12-22
sources: 11
tags: [skild-ai, s1, robot-foundation-model, in-context-learning, cmu, pittsburgh, physical-ai, omni-bodied, vendor-source]
---

**Skild AI** — Pittsburgh robot-foundation-model company, founded **2023** by Carnegie Mellon roboticists **[Deepak Pathak](deepak-pathak.md)** (CEO) and **[Abhinav Gupta](abhinav-gupta.md)** (president) — **both of whom retain their CMU appointments**. Builds the **Skild Brain**, positioned as *"a unified, omni-bodied brain to control any robot for any task."* Its flagship model is **[S1](../sources/skild-s1-blog.md)** (August 2026), an **in-context learner** for manipulation: shown one demonstration video at inference, it executes the task with no fine-tuning and no weight update.

Skild is one of the four or five companies making the **model-layer bet** described in [the industry map](../syntheses/society/robot-ai-industry-map.md) — sell the policy, let others build the bodies — alongside [Physical Intelligence](physical-intelligence.md), [NVIDIA GR00T](nvidia-groot.md), [Gemini Robotics](gemini-robotics.md), and [TRI](tri.md)/[Walden](walden-robotics.md).

> [!warning] Everything below the founding facts is vendor-stated or trade press
> This page has **two ingested sources**, of very different grade: the [S1 blog post](../sources/skild-s1-blog.md), a vendor announcement with no third-party evaluation, and [LocoFormer](../sources/locoformer-paper.md), a peer-reviewed CoRL 2025 paper with baselines and stated limitations. **Weight the two accordingly** — the locomotion claims are evidenced, the manipulation claims are not. Funding and valuation figures are marked `[live-web]` and are **not ingested** — see the epistemic note in [the industry map](../syntheses/society/robot-ai-industry-map.md). No Skild model has been independently evaluated in any source this wiki holds, and no weights are released.

## The thesis: in-context learning instead of language prompting

Skild's technical position is a specific disagreement with the mainstream [VLA](../concepts/learning/vla-models.md) line. Where a VLA takes a **language instruction** and needs post-training to reach a new task, S1 takes a **demonstration video** and adapts inside the forward pass:

> *"Pre-training is the outer loop that teaches the policy how to learn from context; at inference time, the demonstration drives the inner loop without changing any weights."*

The evidence offered is a **scaling crossover** rather than a single benchmark — and it cuts against Skild at small scale, which is the detail worth carrying:

| Pre-training data | Setting | In-context learning | Language-conditioned |
|---|---|---|---|
| 1,000 h | seen | **43%** | **53%** |
| 100,000 h | **unseen** | **66%** | **9%** |

Skild's own claim is that *"a single demonstration in context is worth roughly 380 post-training examples"* ([S1](../sources/skild-s1-blog.md)). If that holds under independent evaluation it is a significant result about the [data bottleneck](../concepts/learning/crowdsourced-robot-training-data.md) — it converts a 50–100-hour teleoperation campaign into an 11-minute demonstration. It has not been independently evaluated.

> [!note] Measured with human intervention (re-read 2026-09-12)
> The table's numbers are **average cumulative per-step success with a human recovering from failures** so later steps can be graded — *"mainly"* for the baseline, which otherwise completes no long unseen task. The 380 is an interpolated crossing on the same metric. Read the gap as real in shape and unknown in autonomous magnitude. Detail on the [source page](../sources/skild-s1-blog.md#evaluation-methodology-recovered-on-re-read-2026-09-12).

**The prompts are egocentric human videos** — the plant-potting timeline records *"one egocentric human video demonstration recorded"* six minutes before the robot executed — so human-to-robot transfer is S1's ordinary operating mode rather than a demonstrated extra. The post's own timeline: **September 2025** [LocoFormer](../sources/locoformer-paper.md) → **February 2026** first in-domain ICL results → **May 2026** first out-of-distribution result (*"S1 flips first pancake"*) → **August 2026** release, with S1 *"already at work with our commercial partners"* and a series of posts on training promised.

See [in-context robot learning](../concepts/learning/in-context-robot-learning.md) for the concept and where else it appears.

## What is not claimed, despite the positioning

> [!warning] "Omni-bodied" is demonstrated for locomotion, not for manipulation
> The company's site says *"An AI that truly understands the physical world should not be limited by robot or task type."* The [S1 announcement](../sources/skild-s1-blog.md) **names no robot platform anywhere** (it is at least **bimanual** — the L5 perturbation moves half the actions to *"the opposite arm"*), and makes **no robot-to-robot cross-embodiment claim for manipulation**. The one embodiment gap it does cross is human-to-robot, via the video prompt.
>
> The claim is substantiated — but by the *locomotion* model. **[LocoFormer](../sources/locoformer-paper.md)** (CoRL 2025, ingested 2026-08-29) trains only on procedurally generated robots and transfers zero-shot to ten commercial platforms at **0.96** against **0.99** for per-robot experts. That is a real, peer-reviewed omni-bodied result. It says nothing about manipulation, which is the harder half and the one S1 addresses.
>
> This matters because omni-bodiedness is exactly the property that would make the model layer capture value from hardware. It is the company's central strategic claim and its flagship model's announcement does not contain it.

## Products (company-stated)

Three application areas on the company site, none with published performance:

1. **Security / inspection** — navigating "unstructured, dangerous environments."
2. **Mobile manipulation.**
3. **Autonomous packing.**

Low-level skills — grasping, handover, navigation — are *"abstracted away using an API call, allowing users to build applications without worrying about details of the unstructured, messy real world."* The API framing is notable: it positions Skild as **infrastructure sold to integrators**, not as a robot vendor.

NVIDIA says Skild uses Isaac Lab and [Cosmos](nvidia-cosmos.md) to train its single "robot brain" and Isaac Lab with [Newton](newton-physics-engine.md) for "precision tasks such as GPU rack assembly" ([NVIDIA blog, GTC D.C. 2026](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). No result is given for the rack task.

## Funding and standing

> [!note] `[live-web]` — none of this is an ingested source
> - **Series C, ~$1.4B at >$14B post-money** (mid-January 2026), led by **SoftBank** `[live-web]` [BusinessWire](https://www.businesswire.com/news/home/20260114335623/en/Skild-AI-Raises-$1.4B-Now-Valued-Over-$14B).
> - Participation reported from **NVIDIA (NVentures), Bezos Expeditions, Samsung, LG, Schneider Electric, Salesforce Ventures** `[live-web]` [36Kr](https://eu.36kr.com/en/p/3660200362402434).
> - Earlier backers listed on the company site: Felicis, General Catalyst, Sequoia, Carnegie Mellon, SoftBank, Menlo, CRV, Lightspeed, Coatue, Amazon, Bezos Expeditions, SV Angel.
> - **>$2B total across three rounds in 18 months**; valuation roughly **tripled from $4.5B in ~7 months** `[live-web]` [BusinessWire](https://www.businesswire.com/news/home/20260114335623/en/Skild-AI-Raises-$1.4B-Now-Valued-Over-$14B).
> - Revenue reported to have gone from zero to **~$30M during 2025** `[live-web]` [36Kr](https://eu.36kr.com/en/p/3660200362402434) — unaudited, and one of the very few revenue figures attached to any company in this wiki.

**The investor list is the most analytically useful fact here.** **Samsung, LG, Schneider Electric and NVIDIA** are industrial strategics, not financial investors — the same pattern [the industry map](../syntheses/society/robot-ai-industry-map.md) identifies at Figure (Brookfield), Apptronik (Mercedes-Benz) and Walden (Toyota): **capital arriving disproportionately from parties who own the deployment environment**. Skild is the model-layer instance of that pattern, and the presence of two Korean electronics conglomerates plus an industrial-automation incumbent suggests the intended buyer is a factory, not a consumer.

## Why it matters in this wiki

- **The clearest published alternative to language-conditioned VLAs.** Most of this wiki's policy coverage — [π-series](physical-intelligence.md), [GR00T](nvidia-groot.md), [Gemini Robotics](gemini-robotics.md), [MolmoAct2](molmoact2.md) — conditions on language. S1 conditions on a demonstration. That is a different answer to the same specification problem, and worth tracking as such.
- **A rare public data-QC ratio.** *"For every dollar we spend on collecting data, we spend three on quality control"* ([S1](../sources/skild-s1-blog.md)) is the kind of operational number almost nobody publishes.
- **A test case for the model-layer bet.** At >$14B, the *manipulation* line — which is what the valuation narrative rests on — has no released weights, no paper, and no third-party evaluation. The *locomotion* line has a solid CoRL paper. Skild is therefore the sharpest instance of the gap this wiki keeps returning to, and also a caution against stating it too flatly: the evidence is real, it is just not for the part being sold.

## Agent security (2026-09)

Named alongside [Figure](figure.md) and Gecko Robotics as *"building with [OpenShell](nvidia-openshell.md)"* in the [NVIDIA Open Agent Safety Platform launch](../sources/nvidia-newsroom-open-agent-safety-platform.md). One sentence, no detail.

## Related

- [Physical Intelligence](physical-intelligence.md) — the closest comparator at the model layer; language-conditioned.
- [UMI](umi.md) — appears in S1's data-source trade-off table.
- [In-context robot learning](../concepts/learning/in-context-robot-learning.md) — the concept.
- [The Robot AI industry](../syntheses/society/robot-ai-industry-map.md) — where Skild sits structurally.

## Mentioned in

- [Robots take on the heavy lifting (NVIDIA blog, GTC D.C. 2026)](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) — training stack (Isaac Lab, Cosmos, Newton) and a GPU-rack-assembly task, per NVIDIA.

- [Introducing S1: In-Context Learning for Robotics](../sources/skild-s1-blog.md) — the flagship manipulation model.
- [LocoFormer: Generalist Locomotion via Long-context Adaptation](../sources/locoformer-paper.md) — CoRL 2025; the company's locomotion line and its strongest published evidence.
- [NVIDIA Launches Open Agent Safety Platform (Newsroom)](../sources/nvidia-newsroom-open-agent-safety-platform.md) — named as an OpenShell robotics adopter.
- [FlowDPG](../sources/flowdpg-paper.md) — CoRL 2026; Skild AI first affiliation, equal advising Shikhar Bahl and Deepak Pathak. Critic-gradient RL on a flow-matching policy; real dual-arm Franka assembly 64% → 92%. A published paper with trial counts and baselines, unlike S1.

## Open questions / TBD

- **Which robots?** No embodiment is named in any Skild material read here. S1 is bimanual; that is all the post gives away.
- ~~**Competitors as Skild describes them.**~~ **Checked 2026-09-12** — [RoboTTT](../sources/robottt-paper.md) ingested. Skild's *"short-horizon or in-distribution"* is accurate for RoboTTT's one-shot result (shortest task, configuration unseen, task post-trained) and silent about its actual headline, context length as a scaling axis. RoboTTT publishes trial counts, baselines and an ablation; S1 publishes none of those.
- ~~LocoFormer uningested~~ — **ingested 2026-08-29** ([LocoFormer](../sources/locoformer-paper.md)). It carries the cross-embodiment evidence, for locomotion. **RMA** (Kumar, Fu, Pathak, Malik 2021), the predecessor LocoFormer argues against, is now the highest-value uningested source in this line.
- ~~Founders have no entity pages~~ — filed 2026-08-29: [Deepak Pathak](deepak-pathak.md), [Abhinav Gupta](abhinav-gupta.md).
- **A misattributed citation.** The S1 post cites [FACTR 2](../sources/factr-2-paper.md) (Pathak is its last author) for the claim that from-scratch policies with dense post-training data match post-trained foundation models; the paper makes no such comparison. Small, but it is the company's own CEO's paper, cited for something it does not say.
- **Is there a paper?** S1 is a blog post. Whether a technical report follows determines whether any of this becomes citable. (2026-12-10: Skild researchers published [FlowDPG](../sources/flowdpg-paper.md) at CoRL 2026, an RL fine-tuning method with trial counts and baselines; it is not a report on S1.)
- **Revenue composition.** ~$30M from what, sold to whom, on what contract terms — unknown.
