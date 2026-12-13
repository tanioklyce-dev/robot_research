---
source_url: https://far.amazon/blog/far-1-navigation/
collected: 2026-12-13
published: 2026-12-11
author: "FAR Technical Staff (Amazon FAR, Frontier AI & Robotics)"
title: "FAR-1 Navigation: an open-world generalist navigator"
capture: bundle
format: "Visible text of the blog post (title block and <main> element; navigation, scripts, video and interactive widgets dropped), followed by the chart data the page loads from four of its data files (artifacts/nav-sota/data.js, artifacts/nav-sota/stages.js, artifacts/nav-sft-comparison/data.js, artifacts/nav-training-scale/data.js, artifacts/nav-cost/data.js under the post URL), transcribed to plain tables. Images (including their alt text) and videos not captured; button labels such as "Play" kept as served. Publication time from the page metadata: article:published_time 2026-12-11T19:00:00Z."
---

# Document 1. Blog post text

FAR-1 Navigation: an open-world generalist navigator
FAR Technical Staff
December 11, 2026

## Open-world and generalist navigation#

In our last blog post, we introduced FAR-1 as a strong base omni model to build robot policies on top of. Today, we unveil FAR-1 Navigation: a state-of-the-art (SoTA) open-world and generalist navigation model based on FAR-1.

At Amazon FAR (Frontier AI & Robotics), our mission is to build general-purpose robots that can be safe and useful everywhere in the world, including in environments that were not mapped beforehand. There are many deployed robots that navigate successfully in their environments already: mobile robots in Amazon's fulfillment network that transport containers and packages, growing fleets of self-driving cars, hotel robots, etc. However, these navigation systems oftentimes 1/ require pre-mapping of the operating environment, and 2/ generally only perform one specific type of navigation that's carefully specified. We argue that in order to have general-purpose robots everywhere, we need to go beyond these two types of limitations:

- we need open-world navigation: a robot needs to be able to navigate safely in any new environment by exploring and integrating information on the fly;

- we also need generalist navigation: instead of rigidly following a command to go to a 2D coordinate assuming perfect localization, a general-purpose robot should understand more diverse kinds of navigation commands: looking for a destination using a language description, following a person, searching for an object that's specified by a similar image, adjusting its behavior in response to a language prompt, and so on.

## FAR-1 Navigation is a new SoTA navigation model#

FAR-1 Navigation is a step towards realizing open-world and generalist navigation that will enable robots to navigate to any goal, in any environment and with any embodiment.

To test our model's generalist capability to operate in an open-world manner, we have curated 10 navigation benchmarks that are commonly used to test the ability to navigate in unseen environments. Importantly, these benchmarks span five navigation task categories (point goal, image goal, object goal, human tracking, and language instruction following). This suite forms a broad test for our model's generalist navigation capability. There are strong generalist navigation models like ABot-N0, ABot-N1, Qwen RobotNav, LightNav-0.5, and Alpamayo 2 Edge that can perform a subset of these tasks and have achieved strong performance.

Compared with the prior SoTA navigation models (either generalists or specialists), FAR-1 Navigation can perform more tasks and deliver stronger performance on all 10 benchmarks. Additionally, FAR-1 Navigation uses a simple standard pinhole camera with a 90° horizontal field of view across all tasks.

Rescale

Tap a model to compare it with FAR-1 Navigation.

Show the numbers

Navigation success rates across 10 benchmarks. The colored number on each spoke marks the best reported success rate. Point at a benchmark on the chart to see its task; click to keep it open.Tap a benchmark on the chart, or a card, to see its task. † Reproduced numbers with the official “non-sliding” benchmarking protocol from RxR and OVON. * Uses multi-view or panoramic RGB on at least one benchmark.

### Maximizing intelligence with minimum effort

As general-purpose frontier vision-language models (VLMs) become stronger in robotics capabilities, we also evaluate the latest GPT and Claude models on the same navigation benchmarks.

Our observations:

- The most surprising finding is that frontier VLMs are already strong navigators. In fact, they achieve stronger performance than previous SoTA navigation models given sufficient reasoning effort.

- FAR-1 Navigation and frontier VLMs like Astra both approach the performance ceiling on most benchmarks.

- FAR-1 Navigation is able to achieve that performance with a much lower inference budget suitable for real-world deployments.

Estimated inference cost (USD per decision, log scale)

Navigation performance versus estimated inference cost per decision. See our technical report for cost computation details.

## Can you beat FAR-1 Navigation?#

We have created an interactive game below by sampling from the benchmarks above. In this game, you can compare your open-world generalist navigation skills with two of the strongest models we evaluated: FAR-1 Navigation and GPT-6.2 Astra (max).

## How FAR-1 Navigation is built#

FAR-1 Navigation is built through three primary stages:

- During the pre-training (PT) phase, there are two sources of scalable supervision: a/ Nav PT mixture: a large number of navigation videos are mixed in to build a broad understanding of the world and a general navigation action prior; b/ the other VLM PT mixture also contributes strongly to navigation capabilities. It's worth noting that the FAR-1 base model that we released last week already included both sources of data, and in the ablation below we show both are useful;

- Imitation learning via supervised fine-tuning (SFT) on curated expert demonstrations teaches goal-directed, efficient, and steerable behavior, linking an understanding of the goal to approaching it and knowing when to stop;

- Reinforcement learning then improves these behaviors through on-policy interaction, using a simple reward formulation shared across navigation tasks.

Every stage of training contributes. Under the same SFT recipe, mean success across 10 benchmarks improves with both pre-training sources, which indicates that both sources contribute complementary navigation skills. Reinforcement learning further improves performance on top of supervised learning.

## Scaling navigation pre-training#

Existing generalist navigation models like ABot-N0, ABot-N1, Qwen RobotNav and LightNav-0 typically post-train VLM base models that were already pre-trained. FAR-1 Navigation takes a different approach and bakes navigation capabilities into the pre-training of the FAR-1 base model. We have taken this path based on two beliefs: 1/ training on a large amount of diverse data is critical for generalization in open-world environments; 2/ pre-training on navigation data together with other data allows different capabilities to integrate better.

FAR-1 Navigation learns from a large-scale collection of real-world navigation footage spanning diverse indoor and outdoor settings.

Learning navigation from more than 100,000 hours of navigation video. Diverse video collections expose the FAR-1 base model to how people move through different places in everyday situations. These clips illustrate the breadth of experience such training can provide.

We have observed consistent gains as we scale up the amount of navigation pre-training compute. Across the checkpoints with pre-training, mean success across 10 navigation benchmarks after fine-tuning rose from 71.2% at 0.05 trillion tokens to 76.0% at 4.5 trillion tokens. We plan to continue scaling up.

Total pre-training tokens (log scale)

Mean success rate across 10 benchmarks after fine-tuning (SFT). Scaling the same pre-training mix from 0.05T to 4.50T tokens lifts navigation success from 71.2% to 76.0%.

## Imitation learning goes a long way with the right attention to detail#

At FAR, we have a bias towards simpler methods. In building FAR-1 Navigation, we have found that imitation learning with SFT alone can go a long way without any complex methodology innovations. In fact, even if we remove the RL stage, FAR-1 Navigation can achieve competitive navigation performance.

FAR-1 Navigation (after SFT)FAR-1 Navigation (after RL)Prior SoTA navigation model

FAR-1 Navigation (after SFT)
FAR-1 Navigation (after RL)
Prior SoTA navigation model

ABot-N indoorPointNav

100500
95.8%99.2%95.4%

ABot-N1

ABot-N outdoorPointNav

100500
77.8%93.3%92.9%

ABot-N1

GibsonImageNav

100500
97.0%96.7%93.1%

AnyImageNav

HM3DInstanceImageNav

100500
87.7%92.5%82.6%

AnyImageNav

OVON seenObjectNav

100500
61.0%71.7%64.8%

Alpamayo 2 Edge

OVON unseenObjectNav

100500
58.2%65.8%63.3%

Alpamayo 2 Edge

STTEVT

100500
91.7%97.9%92.1%

CoMaTrack

DTEVT

100500
79.0%90.0%82.8%

LightNav-0.5

R2R-CEVLN

100500
71.8%82.1%79.5%

LightNav-0.5

RxR-CE (English)VLN

100500
67.4%82.6%80.8%

LightNav-0.5†

FAR-1 Navigation already achieves competitive success rates compared to prior SoTA after SFT. After RL, FAR-1 Navigation outperforms prior SoTA across all 10 benchmarks. † Reproduced numbers with the official “non-sliding” benchmarking protocol from RxR and OVON.

What we have found to be critical is to carefully go through our training data and make sure all the details are examined thoroughly. We will share several example details that made a difference below.

High-quality supervision: clearance-aware path generation.

The shortest collision-free route can come close to colliding with the environment. A student policy that imitates such a shortest-path expert would often make a small mistake on its own rollouts and cause a collision to happen. Higher-quality supervision takes into account such imitation learning gaps: we generate expert paths with a clearance cost to teach the policy to leave room to maneuver, and hence navigate more safely.

Shortest pathClearance-aware

— clearance— clearance

Play

Band: clearance, the distance to the edge of the navigable area

Two expert routes to the same goal. The illustrative G1 animation follows the recorded paths. We illustrate how the clearance value is computed along the trajectory.

Promptable supervision: explicit behavior conditioning.

The right navigation behavior is highly context dependent. For example, an emergency rescue robot should try to get to its goal destination as quickly as possible without worrying about social etiquette; however, a delivery robot should try to use sidewalks, stay out of planted areas and keep clear of water. We want a strong generalist navigation model to be able to operate in all these different contexts, activated by different prompts.

We have found this kind of explicit behavior conditioning to be important to achieve strong benchmark performance as well, as some benchmarks penalize behavior that violates social etiquette, but others don't.

No compliance

Traffic only

Traffic and gardens

Play

Hide compliance zones
TrafficGardens

Three routing conditions yield different trajectories for the same task. With no condition, the expert cuts across the parking lane; with “avoiding traffic”, it crosses the lawn instead; with “avoiding traffic and gardens”, it keeps to the sidewalk and crosswalk.

Recovery supervision: scripted mistakes and corrections.

An expert that never makes a mistake only visits states along its own path. A student that drifts off that path has never seen how to recover. We widen this state coverage by scripting common mistakes into expert demonstrations, such as taking a wrong turn while following directions, heading for the wrong object when searching for one, or losing sight of the target when tracking a person. We also add per-action noise to emulate real controller errors, and let the expert replan from the robot's actual pose at every frame. During training, we supervise the corrective actions, not the erroneous ones, so the model learns to recover from mistakes without learning to make them.

We find that training on recovery demonstrations leads to more robust recovery behavior at test time. This improves task performance and gives the on-policy training in the next section a more capable starting point.

Instruction following · wrong turn

“Turn sharp right and walk down the hall past the stairs into the kitchen. Turn left past the island, then left again. Stop at the counter corner by the sink.”

Play

Human tracking · losing the target

“Walk after the individual with the brown baseball cap and green footwear.”

Play

Scripted recovery demonstrations. The banners mark different phases: scripted failures, corrections, and continued following; only corrective and later steps are supervised. Left: the instructed route is dashed and the counterfactual path dotted. Right: the purple dot is the person.

## On-policy optimization with RL#

Imitation learning with SFT turns the FAR-1 base model into a strong navigation policy already. But every SFT trajectory, scripted recoveries included, comes from the experts. The policy never sees where its own choices lead: a turn taken a little late that leaves it facing a wall, a STOP issued a meter short, or a search that revisits a room already checked. We have found it important to perform optimization with on-policy trajectories to close this gap.

We use a simple GRPO formulation of reinforcement learning with a unified reward function for all navigation tasks, in order to build a generalist model. Learning depends on having attempts worth comparing. Therefore, we resample tasks whose attempts all succeed or all fail to seek groups with different outcomes. This focuses more rollout effort on decisions the current policy has not yet mastered.

Play

SFTEnters the bedroom.

0

RLEnters the bedroom.

0

Object search for a refrigerator: SFT-only policy and RL'd policy rollouts from the same start. The SFT-only policy passes the goal without stopping and eventually times out. With RL, it backtracks from a dead end and stops near the refrigerator.

## FAR-1 Navigation in action#

### Navigate in everyday environments with diverse embodiments

Explore recorded FAR-1 Navigation trajectories in simulation across 13 different robot embodiments and diverse environments.

Loading recorded rollouts…

Recorded episodes in everyday places. Drag the band or pick a group to turn it.

### Navigate with systematic, semantically driven exploration

FAR-1 Navigation searches room by room, guided by where things usually are.

### Navigate with error recovery

It can get back on track after a distraction or taking a wrong turn.

### Navigate to challenging, long-horizon goals

It can follow many-step and multi-floor instructions, reach goals specified with ambiguous goal images, and follow humans in environments with many distractors.

## What's next#

What we showed about FAR-1 Navigation in this post is just a beginning. Next, we will bring our navigation capabilities to power real robots at scale and make sure the model can generalize under the most demanding open-world scenarios. Ultimately, we believe navigation should be deeply integrated with locomotion and manipulation in a unified policy, unlocking more capable robots that can operate across open-world settings.

If our approach of focusing on scaling and simplicity resonates with you, or if you are interested in deploying these navigation capabilities to power robots in the real world, we are hiring!


# Document 2. Chart data loaded by the page (transcribed from its data files)

## artifacts/nav-sota/data.js (radar chart "Navigation success rates across 10 benchmarks")

Scale: Success rate (%), higher is better.

| Benchmark | Family | Model | Success (%) | Note |
|---|---|---|---|---|
| ABot-N indoor | PointNav | FAR-1 | 99.2 |  |
| ABot-N outdoor | PointNav | FAR-1 | 93.3 |  |
| Gibson | ImageNav | FAR-1 | 96.7 |  |
| HM3D | InstanceImageNav | FAR-1 | 92.5 |  |
| OVON seen | ObjectNav | FAR-1 | 71.7 |  |
| OVON unseen | ObjectNav | FAR-1 | 65.8 |  |
| STT | EVT | FAR-1 | 97.9 |  |
| DT | EVT | FAR-1 | 90.0 |  |
| R2R-CE | VLN | FAR-1 | 82.1 |  |
| RxR-CE | VLN | FAR-1 | 82.6 |  |
| ABot-N indoor | PointNav | ABot-N0 | 89.6 | three views |
| ABot-N outdoor | PointNav | ABot-N0 | 76.9 | three views |
| OVON seen | ObjectNav | ABot-N0 | 55.3 |  |
| OVON unseen | ObjectNav | ABot-N0 | 54 |  |
| STT | EVT | ABot-N0 | 86.9 |  |
| DT | EVT | ABot-N0 | 66.7 |  |
| R2R-CE | VLN | ABot-N0 | 66.4 | panoramic |
| RxR-CE | VLN | ABot-N0 | 69.3 | panoramic |
| ABot-N indoor | PointNav | ABot-N1 | 95.4 | three views |
| ABot-N outdoor | PointNav | ABot-N1 | 92.9 | three views |
| STT | EVT | ABot-N1 | 90.1 |  |
| DT | EVT | ABot-N1 | 67.4 |  |
| R2R-CE | VLN | ABot-N1 | 70.9 | panoramic |
| RxR-CE | VLN | ABot-N1 | 73.9 | panoramic |
| Gibson | ImageNav | AnyImageNav | 93.1 | RGB-D + pose |
| HM3D | InstanceImageNav | AnyImageNav | 82.6 | RGB-D + pose |
| OVON seen | ObjectNav | Qwen RobotNav | 57.7 | Best reported variant: 4B. |
| OVON unseen | ObjectNav | Qwen RobotNav | 53.1 | Best reported variant: 4B. |
| STT | EVT | Qwen RobotNav | 78.6 | Best reported variant: 8B. |
| R2R-CE | VLN | Qwen RobotNav | 72.1 | Best reported variant: 8B (panoramic). |
| RxR-CE | VLN | Qwen RobotNav | 76.5 | Best reported variant: 8B (panoramic). |
| OVON seen | ObjectNav | LightNav-0.5-Pano | 60.6 | Panoramic RGB |
| OVON unseen | ObjectNav | LightNav-0.5-Pano | 56.4 | Panoramic RGB |
| STT | EVT | LightNav-0.5-Pano | 91.2 | Panoramic RGB |
| STT | EVT | CoMaTrack | 92.1 | Multi-view egocentric RGB, learned navigation policy, published EVT-Bench STT. |
| DT | EVT | CoMaTrack | 74.2 | Multi-view egocentric RGB, learned navigation policy, published EVT-Bench DT. |
| DT | EVT | LightNav-0.5-Pano | 82.8 | Panoramic RGB |
| R2R-CE | VLN | LightNav-0.5-Pano | 79.5 | Panoramic RGB |
| RxR-CE | VLN | LightNav-0.5-Pano | 80.8 | Panoramic RGB · English-only |
| OVON seen | ObjectNav | Alpamayo 2 Edge for Robotics | 64.8 | Monocular RGB |
| OVON unseen | ObjectNav | Alpamayo 2 Edge for Robotics | 63.3 | Monocular RGB |
| R2R-CE | VLN | Alpamayo 2 Edge for Robotics | 73.1 | 120° pinhole |
| RxR-CE | VLN | Alpamayo 2 Edge for Robotics | 76.5 | 120° pinhole · English-only |
| R2R-CE | VLN | Robostral | 77.4 | pathfinder execution; RxR English only |
| RxR-CE | VLN | Robostral | 75.1 | pathfinder execution; RxR English only |

Models flagged multiView (multi-view or panoramic RGB on at least one benchmark): ABot-N0, ABot-N1, Qwen RobotNav, LightNav-0.5-Pano, CoMaTrack

## artifacts/nav-sota/stages.js (bar chart "Average success across 10 navigation benchmarks")

| Stage | Success (%) |
|---|---|
| SFT | 66.7 |
| Nav-only PT + SFT | 72.6 |
| Full PT + SFT | 78.7 |
| Full PT + SFT + RL | 87.6 |

## artifacts/nav-sft-comparison/data.js (after SFT, after RL, prior SoTA)

| Benchmark | Family | After SFT (%) | After RL (%) | Prior SoTA model | Prior SoTA (%) | Prior SoTA conditions | Prior SoTA source |
|---|---|---|---|---|---|---|---|
| ABot-N indoor | PointNav | 95.8 | 99.2 | ABot-N1 | 95.4 | Three RGB views, published ABot-N indoor scoring and aggregate. | https://arxiv.org/html/2607.10383v3#S6.T4 |
| ABot-N outdoor | PointNav | 77.8 | 93.3 | ABot-N1 | 92.9 | Three RGB views, published ABot-N outdoor scoring and aggregate (park3 omitted). | https://arxiv.org/html/2607.10383v3#S6.T3 |
| Gibson | ImageNav | 97.0 | 96.7 | AnyImageNav | 93.1 | RGB-D + pose, published Gibson ImageNav evaluation (4,200 episodes). | https://arxiv.org/html/2604.05351v3#S4.T2.fig1 |
| HM3D | InstanceImageNav | 87.7 | 92.5 | AnyImageNav | 82.6 | RGB-D + pose, published HM3D InstanceImageNav validation (1,000 episodes). | https://arxiv.org/html/2604.05351v3#S4.T2.fig2 |
| OVON seen | ObjectNav | 61.0 | 71.7 | Alpamayo 2 Edge | 64.8 | Monocular RGB, HM3D-OVON val_seen. | https://huggingface.co/nvidia/Alpamayo2-Edge-Robotics/blob/bc7969dd46836cacaa17a5a08c0234fc429513a4/README.md#evaluation-dataset |
| OVON unseen | ObjectNav | 58.2 | 65.8 | Alpamayo 2 Edge | 63.3 | Monocular RGB, HM3D-OVON val_unseen. | https://huggingface.co/nvidia/Alpamayo2-Edge-Robotics/blob/bc7969dd46836cacaa17a5a08c0234fc429513a4/README.md#evaluation-dataset |
| STT | EVT | 91.7 | 97.9 | CoMaTrack | 92.1 | Multi-view egocentric RGB, learned navigation policy, published EVT-Bench STT. | https://arxiv.org/html/2603.22846v1#S5.T1 |
| DT | EVT | 79.0 | 90.0 | LightNav-0.5 | 82.8 | Panoramic RGB, published EVT-Bench 30-shard protocol. | https://github.com/lightorigins/LightNav-0.5/blob/c6657e3f6f47657121ff503f93e841134e793ce5/README.md#embodied-visual-tracking-evt-bench |
| R2R-CE | VLN | 71.8 | 82.1 | LightNav-0.5 | 79.5 | Panoramic RGB, released continuous-control protocol with rebaked navmesh. | https://github.com/lightorigins/LightNav-0.5/blob/c6657e3f6f47657121ff503f93e841134e793ce5/README.md#instruction-following-vln-ce |
| RxR-CE (English) | VLN | 67.4 | 82.6 | LightNav-0.5 | 80.8 | Panoramic RGB, English guide val-unseen (en-IN and en-US, 3,669 episodes), released continuous-control protocol. | https://github.com/lightorigins/LightNav-0.5/blob/c6657e3f6f47657121ff503f93e841134e793ce5/README.md#instruction-following-vln-ce |

## artifacts/nav-training-scale/data.js (pre-training scaling)

| Pre-training tokens (trillion) | Estimated video hours (thousand) | Mean success over 10 benchmarks (%) |
|---|---|---|
| 0.05 | 2.8 | 71.2 |
| 0.134 | 7.4 | 72.1 |
| 0.453 | 25.1 | 73.4 |
| 1.342 | 74.5 | 74.6 |
| 4.496 | 249.4 | 76.0 |

## artifacts/nav-cost/data.js (success versus estimated inference cost per decision, USD)

FAR-1 reference cost per decision: 0.00116 USD. Rows are (model, reasoning effort): success % / USD per decision.

### Average

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| Claude Fable 5.2 | low | 61.5 | 0.106 |
| Claude Fable 5.2 | xhigh | 76.7 | 0.113 |
| Claude Opus 5.5 | medium | 62.1 | 0.0464 |
| Claude Opus 5.5 | high | 65.1 | 0.0464 |
| Claude Fable 5.2 | medium | 63.7 | 0.0975 |
| Claude Fable 5.2 | high | 73.8 | 0.0947 |
| Claude Opus 5.5 | xhigh | 69.9 | 0.0523 |
| Claude Opus 5.5 | low | 56.8 | 0.0438 |
| GPT-6.2 Astra | low | 72.5 | 0.0533 |
| Claude Opus 5 | none | 30.8 | 0.0718 |
| GPT-6 Sol | none | 31.0 | 0.0234 |
| GPT-6.2 Astra | xhigh | 86.1 | 0.062 |
| GPT-6.2 Astra | medium | 79.7 | 0.0537 |
| GPT-6.2 Astra | high | 84.0 | 0.0571 |
| Claude Fable 5.2 | max | 82.9 | 0.247 |
| Claude Opus 5.5 | max | 78.7 | 0.195 |
| GPT-6.2 Astra | max | 89.0 | 0.0825 |
| FAR-1 |  | 87.6 | 0.00116 |

### ABot-N indoor (PointNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 100.0 | 0.00116 |
| Claude Fable 5.2 | low | 79.5 | 0.0722 |
| Claude Fable 5.2 | xhigh | 99.4 | 0.106 |
| Claude Opus 5.5 | medium | 81.3 | 0.00958 |
| Claude Opus 5.5 | high | 85.8 | 0.00992 |
| Claude Fable 5.2 | medium | 89.8 | 0.0249 |
| Claude Fable 5.2 | high | 96.0 | 0.0277 |
| Claude Opus 5.5 | xhigh | 93.8 | 0.0196 |
| Claude Opus 5.5 | low | 80.1 | 0.00885 |
| GPT-6.2 Astra | low | 83.0 | 0.0103 |
| Claude Opus 5 | none | 42.6 | 0.0593 |
| GPT-6 Sol | none | 29.0 | 0.0178 |
| GPT-6.2 Astra | xhigh | 92.0 | 0.0137 |
| GPT-6.2 Astra | medium | 90.9 | 0.00991 |
| GPT-6.2 Astra | high | 87.5 | 0.0124 |
| Claude Fable 5.2 | max | 95.5 | 0.353 |
| Claude Opus 5.5 | max | 93.2 | 0.247 |
| GPT-6.2 Astra | max | 100.0 | 0.039 |

### ABot-N outdoor (PointNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 94.5 | 0.00116 |
| Claude Fable 5.2 | low | 84.2 | 0.0918 |
| Claude Fable 5.2 | xhigh | 86.1 | 0.0982 |
| Claude Opus 5.5 | medium | 81.8 | 0.0457 |
| Claude Opus 5.5 | high | 81.8 | 0.046 |
| Claude Fable 5.2 | medium | 83.6 | 0.0914 |
| Claude Fable 5.2 | high | 84.8 | 0.0899 |
| Claude Opus 5.5 | xhigh | 83.0 | 0.0468 |
| Claude Opus 5.5 | low | 80.6 | 0.0455 |
| GPT-6.2 Astra | low | 84.2 | 0.0668 |
| Claude Opus 5 | none | 50.9 | 0.0667 |
| GPT-6 Sol | none | 57.6 | 0.0192 |
| GPT-6.2 Astra | xhigh | 87.3 | 0.0675 |
| GPT-6.2 Astra | medium | 84.8 | 0.0675 |
| GPT-6.2 Astra | high | 86.1 | 0.0671 |
| Claude Fable 5.2 | max | 86.1 | 0.129 |
| Claude Opus 5.5 | max | 86.1 | 0.0852 |
| GPT-6.2 Astra | max | 87.3 | 0.072 |

### Gibson (ImageNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 98.0 | 0.00116 |
| Claude Fable 5.2 | low | 51.0 | 0.0415 |
| Claude Fable 5.2 | xhigh | 74.5 | 0.0651 |
| Claude Opus 5.5 | medium | 56.5 | 0.0198 |
| Claude Opus 5.5 | high | 62.2 | 0.0199 |
| Claude Fable 5.2 | medium | 51.7 | 0.0357 |
| Claude Fable 5.2 | high | 63.3 | 0.0272 |
| Claude Opus 5.5 | xhigh | 76.9 | 0.0365 |
| Claude Opus 5.5 | low | 44.9 | 0.016 |
| GPT-6.2 Astra | low | 88.4 | 0.0117 |
| Claude Opus 5 | none | 36.4 | 0.044 |
| GPT-6 Sol | none | 24.1 | 0.0183 |
| GPT-6.2 Astra | xhigh | 98.0 | 0.0227 |
| GPT-6.2 Astra | medium | 93.5 | 0.0126 |
| GPT-6.2 Astra | high | 99.3 | 0.0124 |
| Claude Fable 5.2 | max | 94.2 | 0.328 |
| Claude Opus 5.5 | max | 89.5 | 0.255 |
| GPT-6.2 Astra | max | 98.6 | 0.0316 |

### HM3D (InstanceImageNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 93.8 | 0.00116 |
| Claude Fable 5.2 | low | 55.6 | 0.147 |
| Claude Fable 5.2 | xhigh | 76.7 | 0.161 |
| Claude Opus 5.5 | medium | 59.4 | 0.0721 |
| Claude Opus 5.5 | high | 62.5 | 0.0712 |
| Claude Fable 5.2 | medium | 56.9 | 0.148 |
| Claude Fable 5.2 | high | 74.0 | 0.149 |
| Claude Opus 5.5 | xhigh | 69.1 | 0.0798 |
| Claude Opus 5.5 | low | 52.1 | 0.0704 |
| GPT-6.2 Astra | low | 57.6 | 0.0768 |
| Claude Opus 5 | none | 20.5 | 0.0993 |
| GPT-6 Sol | none | 28.1 | 0.033 |
| GPT-6.2 Astra | xhigh | 85.4 | 0.0927 |
| GPT-6.2 Astra | medium | 71.5 | 0.0835 |
| GPT-6.2 Astra | high | 80.9 | 0.0858 |
| Claude Fable 5.2 | max | 81.7 | 0.263 |
| Claude Opus 5.5 | max | 76.4 | 0.311 |
| GPT-6.2 Astra | max | 93.1 | 0.145 |

### OVON seen (ObjectNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 74.7 | 0.00116 |
| Claude Fable 5.2 | low | 43.8 | 0.132 |
| Claude Fable 5.2 | xhigh | 54.5 | 0.118 |
| Claude Opus 5.5 | medium | 45.5 | 0.0562 |
| Claude Opus 5.5 | high | 47.9 | 0.057 |
| Claude Fable 5.2 | medium | 43.4 | 0.13 |
| Claude Fable 5.2 | high | 53.5 | 0.117 |
| Claude Opus 5.5 | xhigh | 51.7 | 0.0552 |
| Claude Opus 5.5 | low | 41.3 | 0.0528 |
| GPT-6.2 Astra | low | 40.3 | 0.0617 |
| Claude Opus 5 | none | 19.1 | 0.0988 |
| GPT-6 Sol | none | 29.2 | 0.0294 |
| GPT-6.2 Astra | xhigh | 68.4 | 0.0802 |
| GPT-6.2 Astra | medium | 54.9 | 0.0592 |
| GPT-6.2 Astra | high | 63.5 | 0.0698 |
| Claude Fable 5.2 | max | 63.9 | 0.24 |
| Claude Opus 5.5 | max | 57.6 | 0.18 |
| GPT-6.2 Astra | max | 69.1 | 0.102 |

### OVON unseen (ObjectNav)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 64.9 | 0.00116 |
| Claude Fable 5.2 | low | 37.5 | 0.136 |
| Claude Fable 5.2 | xhigh | 47.2 | 0.104 |
| Claude Opus 5.5 | medium | 38.2 | 0.0467 |
| Claude Opus 5.5 | high | 42.0 | 0.0485 |
| Claude Fable 5.2 | medium | 34.7 | 0.127 |
| Claude Fable 5.2 | high | 44.1 | 0.111 |
| Claude Opus 5.5 | xhigh | 41.3 | 0.0577 |
| Claude Opus 5.5 | low | 30.2 | 0.0454 |
| GPT-6.2 Astra | low | 31.6 | 0.048 |
| Claude Opus 5 | none | 15.3 | 0.0939 |
| GPT-6 Sol | none | 22.2 | 0.0308 |
| GPT-6.2 Astra | xhigh | 62.8 | 0.0729 |
| GPT-6.2 Astra | medium | 48.3 | 0.0446 |
| GPT-6.2 Astra | high | 59.7 | 0.0582 |
| Claude Fable 5.2 | max | 59.0 | 0.165 |
| Claude Opus 5.5 | max | 53.5 | 0.126 |
| GPT-6.2 Astra | max | 66.3 | 0.0935 |

### STT (EVT)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 98.3 | 0.00116 |
| Claude Fable 5.2 | low | 89.0 | 0.12 |
| Claude Fable 5.2 | xhigh | 96.3 | 0.132 |
| Claude Opus 5.5 | medium | 88.0 | 0.0613 |
| Claude Opus 5.5 | high | 91.7 | 0.0618 |
| Claude Fable 5.2 | medium | 90.3 | 0.12 |
| Claude Fable 5.2 | high | 95.3 | 0.124 |
| Claude Opus 5.5 | xhigh | 91.7 | 0.0637 |
| Claude Opus 5.5 | low | 78.0 | 0.0592 |
| GPT-6.2 Astra | low | 97.7 | 0.0911 |
| Claude Opus 5 | none | 39.7 | 0.0673 |
| GPT-6 Sol | none | 29.3 | 0.0185 |
| GPT-6.2 Astra | xhigh | 98.3 | 0.0932 |
| GPT-6.2 Astra | medium | 98.3 | 0.0913 |
| GPT-6.2 Astra | high | 97.7 | 0.0917 |
| Claude Fable 5.2 | max | 98.3 | 0.276 |
| Claude Opus 5.5 | max | 98.3 | 0.167 |
| GPT-6.2 Astra | max | 99.3 | 0.117 |

### DT (EVT)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 87.7 | 0.00116 |
| Claude Fable 5.2 | low | 52.7 | 0.125 |
| Claude Fable 5.2 | xhigh | 80.7 | 0.145 |
| Claude Opus 5.5 | medium | 58.0 | 0.0656 |
| Claude Opus 5.5 | high | 60.0 | 0.0659 |
| Claude Fable 5.2 | medium | 56.3 | 0.127 |
| Claude Fable 5.2 | high | 81.3 | 0.137 |
| Claude Opus 5.5 | xhigh | 63.3 | 0.0689 |
| Claude Opus 5.5 | low | 49.0 | 0.0624 |
| GPT-6.2 Astra | low | 93.3 | 0.0997 |
| Claude Opus 5 | none | 23.7 | 0.0712 |
| GPT-6 Sol | none | 19.3 | 0.0202 |
| GPT-6.2 Astra | xhigh | 92.7 | 0.102 |
| GPT-6.2 Astra | medium | 94.0 | 0.0999 |
| GPT-6.2 Astra | high | 92.3 | 0.1 |
| Claude Fable 5.2 | max | 87.0 | 0.325 |
| Claude Opus 5.5 | max | 81.0 | 0.192 |
| GPT-6.2 Astra | max | 94.7 | 0.127 |

### R2R-CE (VLN)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 83.0 | 0.00116 |
| Claude Fable 5.2 | low | 62.2 | 0.0713 |
| Claude Fable 5.2 | xhigh | 72.9 | 0.0679 |
| Claude Opus 5.5 | medium | 55.2 | 0.0324 |
| Claude Opus 5.5 | high | 58.7 | 0.0286 |
| Claude Fable 5.2 | medium | 62.5 | 0.0618 |
| Claude Fable 5.2 | high | 70.1 | 0.0658 |
| Claude Opus 5.5 | xhigh | 65.3 | 0.0365 |
| Claude Opus 5.5 | low | 56.9 | 0.0265 |
| GPT-6.2 Astra | low | 73.3 | 0.0198 |
| Claude Opus 5 | none | 37.2 | 0.045 |
| GPT-6 Sol | none | 39.6 | 0.0216 |
| GPT-6.2 Astra | xhigh | 86.8 | 0.022 |
| GPT-6.2 Astra | medium | 78.5 | 0.0179 |
| GPT-6.2 Astra | high | 83.3 | 0.0211 |
| Claude Fable 5.2 | max | 81.6 | 0.174 |
| Claude Opus 5.5 | max | 74.7 | 0.15 |
| GPT-6.2 Astra | max | 89.6 | 0.0317 |

### RxR-CE (VLN)

| Model | Effort | Success (%) | USD per decision |
|---|---|---|---|
| FAR-1 |  | 81.5 | 0.00116 |
| Claude Fable 5.2 | low | 59.4 | 0.119 |
| Claude Fable 5.2 | xhigh | 78.3 | 0.131 |
| Claude Opus 5.5 | medium | 57.6 | 0.0546 |
| Claude Opus 5.5 | high | 58.0 | 0.0548 |
| Claude Fable 5.2 | medium | 67.4 | 0.108 |
| Claude Fable 5.2 | high | 75.4 | 0.099 |
| Claude Opus 5.5 | xhigh | 63.0 | 0.0582 |
| Claude Opus 5.5 | low | 54.7 | 0.0512 |
| GPT-6.2 Astra | low | 75.4 | 0.0475 |
| Claude Opus 5 | none | 23.2 | 0.0724 |
| GPT-6 Sol | none | 31.2 | 0.0248 |
| GPT-6.2 Astra | xhigh | 89.1 | 0.0525 |
| GPT-6.2 Astra | medium | 82.2 | 0.0507 |
| GPT-6.2 Astra | high | 89.5 | 0.0518 |
| Claude Fable 5.2 | max | 81.5 | 0.214 |
| Claude Opus 5.5 | max | 77.2 | 0.232 |
| GPT-6.2 Astra | max | 91.7 | 0.066 |

