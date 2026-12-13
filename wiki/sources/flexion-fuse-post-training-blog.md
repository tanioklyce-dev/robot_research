---
title: "FUSE: A New Post-Training Paradigm for Robot Learning (Flexion, Dec 2026)"
type: source
url: https://flexion.ai/news/fuse-a-new-post-training-paradigm-for-robot-learning
fetch_url: https://flexion.ai/news/fuse-a-new-post-training-paradigm-for-robot-learning
local_path: raw/2026-12-13-flexion-fuse-post-training.md
sha256: 2fcacbca0f242d4a9288c47fe74359f36a9fc77242c8cc56417408a1da0e98b5
author: "the Flexion team (Flexion Robotics AG); no individual names"
published: 2026-12-03
ingested: 2026-12-13
venue: "Flexion news page (flexion.ai/news), category 'Research'; launches Reflect v1.5"
format: "news post (Framer site; visible text extracted from HTML). Figures 1-8 are images: captions captured, data points not. Videos not captured"
license: "not stated"
tags: [flexion, fuse, reflect, reflect-v1-5, sim-to-real, real-to-sim-to-real, reinforcement-learning, post-training, newton, isaac-lab, skill-factory, cross-embodiment, unitree-g1, unitree-h2, manipulation, company-reported]
---

# FUSE: A New Post-Training Paradigm for Robot Learning (Flexion)

## Summary

[Flexion](../entities/flexion.md) describes **FUSE, the Flexion Unified Skill Engine**, its pipeline for producing robot skills by reinforcement learning in simulation, and launches **Reflect v1.5**, "the first release of our intelligence model powered by FUSE." The argument borrows from language models: pre-training gives breadth, post-training with RL gives reliability, and for a robot post-training means practice, which only scales in simulation. FUSE turns each step around that practice into one pipeline: real-to-sim capture from a single human recording, variation generation, task definition, massively parallel RL training, sim-to-real transfer and evaluation, with real-world failures fed back into simulation. **Every number in the post is reported by the company about its own system**: 91 skills in 2026 (44 involving manipulation), about 300 simulated robot-years of practice per day, 98% success over 800 real-robot trials on eight skills it selected, a measured sim-versus-real gap on tube insertion that one loop of the pipeline cut from 12 to 5 percentage points, and skill ports to new robots taking a median under 10% of the original time, including a Unitree H2 walking 5 h 54 min after unboxing. No method details, code, model or third-party evaluation are given.

## Dates

The post header shows **3 December 2026**, and the page's CMS date field is 2026-12-03. The page head also carries an HTML comment "Published Dec 8, 2026, 11:00 PM UTC" (with a Framer page-optimization timestamp of the same moment and a server-render release time of 2026-12-04). The 8 December time looks like the last build of the site rather than the post date; this page uses 3 December.

## Key claims

**Headline results** (opening section)
- "At the start of this year, it took us a couple of months to teach a robot a new skill. Today it takes days."
- **Scale**: "300 robot-years of practice a day have produced 91 skills so far in 2026: 69 of them since July, and 30 in the last 30 days." A robot-year is "one simulated robot practicing for one year."
- **Diversity**: skills from walking over rough terrain to opening doors and sub-millimeter insertion, "across more than fifteen platforms: humanoids, mobile manipulators, and fixed arms."
- **Speed**: "38% of the skills initiated in Q4 hit their training target within three engineering interventions, up from 6% in Q1."
- **Transferability**: "Every port so far has been faster than the original build, and the median port took less than 10% of the original time."

**Why simulation** (§ Robots need practice)
- Box-picking combinatorics: ten values each of weight, size, friction, position and approach angle give 100,000 combinations; one minute of teleoperation each would take "about 1,700 hours … nearly a year of full-time work". In simulation "it is a single training batch."
- Lineage claim: Reflect's skills build "on foundations that Flexion's founders helped create: NVIDIA Isaac Gym and Isaac Lab … as well as the widely used open-source frameworks legged_gym and rsl_rl." (The post does not name the founders.)
- RL in robotics "has traditionally been a craft"; FUSE aims to make it a production process.

**The pipeline** (§ The Unified Skill Engine)
- Steps: real-to-sim capture, variation generation, task definition, training at scale, sim-to-real transfer, evaluation, rebuilt "so that they run as one unified system, with as little human involvement as possible."
- Example: from "a single recording of a person opening" a door, the scene is replicated in simulation and the layout, door weight, hinge stiffness, handle and approach angle are varied; "hundreds of thousands of virtual robots then practice on those variations in parallel" until the skill deploys on the real robot zero-shot. Video captions show human hand recordings transferred to robot hands, grasps generated for different hands, and one door-opening recording retargeted to different robots.

**Throughput** (§ Practice in, skills out)
- About 300 robot-years of experience per day (Figure 1, monthly average).
- "A new learning algorithm that updates policies about twice as fast" (Figure 2 compares policy-update speed against rsl_rl for three policy types). Not described further.
- "We fully adopted [Newton](../entities/newton-physics-engine.md), the open-source GPU physics engine", customized "down to the kernel level". "Training now runs **1.7 to 4.8 times faster than on Isaac Lab with PhysX**, depending on the skill" (Figure 2 also shows Isaac Lab with its Newton backend; those values are in the image only).
- Compute versus success, averaged over "representative skills": about **26% after one GPU hour, 72% after ten, above 95% after fifty** (Figure 3). The post cites OmniReset and AlphaNIST as independent evidence that large-scale RL in simulation turns compute into coverage.

**Sim-versus-real gap, measured** (Figure 4)
- Tube insertion on a fixed arm, same start poses in simulation and on the robot. A naive simulator (no system identification, weak sensor-noise model) **predicted 98% success; the policy trained in it failed every real trial**.
- Flexion's simulation "started out 12 percentage points (pp) off per pose, on average. One turn of the loop brought that down to 5, close to the precision of the measurement itself, and lifted real-robot success from **85% to 96%**." On a pose outside the training distribution, the gap closed "from 73 pp to 4."
- The number of trials behind these rates is not given.

**Real-robot reliability** (Figure 5)
- "We selected eight distinct skills … from walking over rough terrain to opening doors and contact-rich insertion … Across 100 trials each, every skill succeeded at least 96 times, and across all 800 trials the robots succeeded **98%** of the time." The skills were chosen by Flexion; the post does not say how.

**Skill count and manipulation** (Figure 6 and after)
- Unlocked ("reliable enough") skills: 22 from January to June, 69 more from July to mid-November, about 30 in the last 30 days; **91 in total, 51 new skills and 40 ports**.
- "Our RL research sparked the current humanoid wave by solving the fundamental challenge of bipedal locomotion" (company claim). **44 of the 91 skills involve manipulation.** Manipulation skills reach "success rates on the robot far beyond 90%" with recovery and retry built in. Video examples: screw picking and sorting, ring-on-peg assembly, medical tube insertion, towel folding, continuous box transport, unloading a washing machine (no rates per example).

**Engineering effort** (Figure 7)
- One intervention = an engineer changing the task, the simulation or the training setup. Q1 skills: 6% unlocked within three interventions; Q4: 38%. "No skill started after Q1 has needed more than 100." Engineer-days per skill follow a fitted power law (figure only).

**Porting across robots** (Figure 8 and § Unlock a skill once)
- Each unlocked skill leaves its training environment, objective and evaluation for reuse; "a new robot brings only its own body". Teleoperated demonstrations, by contrast, are tied to the body they were recorded on.
- Ports are ordered by how long the skill first took on a [Unitree G1](../entities/unitree-g1.md); range 6 hours to 6 months; median port under 10% of the original time; skills that took months "can now be ported to a new robot in days."
- **[Unitree H2](../entities/unitree-h2.md)**: unboxed in September with nothing prepared, "walking 5 hours and 54 minutes later, fully trained with FUSE, with only 2.7% new code"; walking on rough terrain after two more days.
- Reflect "now runs on more than fifteen platforms."

**What comes next**
- A factory where "a task description goes in and a deployable skill comes out"; real-world failures already flow back into simulation as new variations.
- Next target: "whole-body fine-grained manipulation", with "the next generation of dexterous hands with joint-level torque sensing."
- The ~300 robot-years a day is also pre-training data for a "next-generation intelligence model" meant for long-horizon tasks and generalization beyond the trained skills.

## Entities mentioned

- [Flexion Robotics](../entities/flexion.md) — author.
- [Newton physics engine](../entities/newton-physics-engine.md) — Flexion's simulator now.
- [NVIDIA Isaac Lab](../entities/nvidia-isaac-lab.md), [Isaac Gym](../entities/isaac-gym.md), [legged_gym](../entities/legged-gym.md) — the lineage Flexion claims; Isaac Lab with PhysX is the speed baseline.
- [Unitree G1](../entities/unitree-g1.md) — reference robot for port times.
- [Unitree H2](../entities/unitree-h2.md) — the cold-start port.
- Named without wiki pages: rsl_rl (as a project), OmniReset, AlphaNIST.

## Concepts touched

- [Real-to-sim-to-real](../concepts/robotics/real-to-sim-to-real.md) — the loop, with a measured per-pose sim-versus-real gap.
- [Sim-to-real transfer](../concepts/learning/sim-to-real-transfer.md) — system identification and sensor-noise modelling as the difference between 0% and 85-96% real success.
- [Cross-embodiment transfer](../concepts/learning/cross-embodiment.md) — retraining per body from a shared environment, objective and evaluation, rather than one policy across bodies.
- [Motion retargeting](../concepts/robotics/motion-retargeting.md) — one human recording retargeted to several robots.
- [Robot policy evaluation](../concepts/robotics/robot-policy-evaluation.md) — 100 trials per skill on selected skills.

## Open questions

- **Selection.** How were the eight skills in the 800-trial figure chosen out of 91, and what are the rates for the rest?
- **Trial counts** behind the tube-insertion rates (85% → 96%; gap 12 → 5 pp; 73 → 4 pp out of distribution) are not given, so the claim that 5 pp is "close to the precision of the measurement" cannot be checked.
- **The learning algorithm** that "updates policies about twice as fast" is not described.
- **What Reflect v1.5 is**, beyond being "powered by FUSE": how it relates to the [Reflect v1.0](flexion-reflect-v1.md) architecture (VLM mission control, VLA plus RL skills, Reflex controller), and whether the teleoperation-trained VLA in v1.0 has been replaced by RL skills as v1.0 said was planned.
- **Which robots** besides G1 and H2 make up the "more than fifteen platforms".
- **Figure data** (Figures 1-8) are images only; per-skill rates, the Isaac Lab-on-Newton speed comparison and the per-quarter intervention shares are not captured as numbers.
- **Dates**: 3 December (post) versus 8 December (site build comment); see above.
