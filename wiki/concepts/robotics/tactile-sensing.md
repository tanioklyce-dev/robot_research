---
title: Tactile sensing
type: concept
created: 2026-09-07
updated: 2026-12-13
sources: 12
tags: [tactile-sensing, gelsight, vision-based-tactile, slip-detection, force-torque, visuo-tactile, contact-rich, multimodal-fusion]
---

# Tactile sensing

## Definition

**Tactile sensing** measures contact directly at the interface — location, normal and shear force distribution, and incipient slip — as opposed to inferring it from a single wrench at the wrist or from vision that is occluded exactly when contact happens.

The distinction that matters is **distribution versus resultant**. A wrist-mounted force/torque sensor reports one six-component wrench: the *sum* of everything happening at the fingertips. A tactile array reports *where* on the surface the load is, which is the difference between "3 N of normal force" and "3 N concentrated on one corner of a glass panel." ([Zhang et al.](../../sources/safe-learning-contact-rich-survey.md), §3.3.5)

## Sensor families

- **Vision-based tactile** — a camera behind a deformable gel membrane, reading contact geometry from the gel's deformation. The **GelSight** family dominates robot learning use. High spatial resolution; bulky; a full image pipeline per fingertip. Task-adapted geometries (hemispherical, finger-shaped) extend it beyond the original flat pad.
- **Tactile arrays / skins** — flexible, low-cost, arrayable taxel grids. Lower resolution, far easier to distribute over a hand or a link.
- **Soft strain sensors** — stretchable tracks whose resistance changes as the surface bends or folds. They report shape first and touch only indirectly. See [below](#soft-strain-skins-shape-and-touch-in-one-signal).
- **Proprioceptive contact estimation** — not a sensor: an observer that estimates contact state from joint torques and motion. The fallback when no tactile hardware exists.

## What touch buys that a wrist sensor cannot

The safety argument is that **unsafe contact patterns are visible before they become unsafe forces**:

> Tactile skins and fingertip arrays reveal pressure distributions, shear and incipient slip at the exact points of interaction, making it possible to detect unsafe contact patterns — such as concentrated loads on corners or sliding on fragile surfaces — **before they escalate into damage or failure**.

Four uses the survey documents:

1. **Encoding what a safe contact configuration looks like.** In furniture assembly, tactile ensembles across fingers characterize how surfaces, edges and fasteners behave during *successful* insertion; the policy is trained to reproduce those signatures and avoid the ones associated with **jamming or over-tightening**.
2. **Gentle manipulation as an emergent property.** Policies rewarded for acquiring task-relevant information while keeping **per-taxel pressures and impact magnitudes low** steer themselves toward soft sliding contacts rather than hard impacts. Safety here is not an external constraint — it is a consequence of how touch is encoded in the observation and reward.
3. **Driving variable impedance online.** Where no base F/T sensing exists — aerial and lightweight manipulators sliding along uneven terrain — tactile plus proprioception is the whole signal: **stiffen when contact is well supported, soften or back off when the taxels report high local pressure or impending slip.** Contact-loss recovery and passivity-aware safety on unknown 3D curved surfaces work the same way. See [impedance control](impedance-control.md).
4. **Confirming what vision planned.** In hierarchical visuo-tactile controllers, vision anticipates geometric constraints and decides *where and when* contact should occur; **tactile confirms whether the contact is distributed and stable the way the planner expected**; proprioception enforces kinodynamic limits. The stated payoff is that tying safety decisions to tactile patterns rather than coarse force thresholds gives more nuanced protection for delicate objects and human collaborators.

## Scale

Tactile is where the newest work is and the thinnest data is. The largest dataset the survey names is **"Touch in the Wild"** (Zhu, Huang & Li, 2025) — a portable visuo-tactile gripper yielding **over 2.6 million vision–touch pairs across 43 manipulation tasks**, used to pretrain a visuo-tactile encoder.

For calibration: that is roughly the scale of a *single* mid-sized vision dataset, for a modality with no web-scrapable equivalent whatsoever. It is the concrete instance of the [contact-data argument](contact-rich-manipulation.md#the-data-problem-which-is-structural) — force and touch have to be collected, one contact at a time, on hardware.

> [!note] Five papers
> In the survey's modality table, **tactile appears in five reviewed works**, against ~60 for force/torque and ~30 for vision. Every claim on this page rests on a small literature. The direction is clearly up — portable collection rigs, pretrained visuo-tactile encoders, multi-DoF grippers enabling cable disentangling and thin-card flipping — but the wiki should treat "tactile sensing improves safety" as a well-motivated hypothesis with a handful of demonstrations, not an established result.

## The strongest measured case for touch in this wiki

[τ](../../sources/tau-touch-augmented-vla-paper.md) (Cheng et al., 2026) bolts vision-based tactile onto a pretrained **[π0.5](../../entities/pi-zero-5.md)** and runs the controlled version of the experiment this page has been missing. Same backbone, same data, tactile added:

| | Plug insert | USB insert | Stamp press | Whiteboard erase | Avg |
|---|---|---|---|---|---|
| **π0.5** (vision only) | 20% | 20% | 35% | 40% | **28.75%** |
| **τ** (+ tactile) | **60%** | **40%** | **90%** | **95%** | **71.25%** |

And the ablation closes it: **removing the tactile module returns the system to 28.75%** — exactly the vision-only score.

> [!note] The stage breakdown is the part worth carrying
> **Every model in their table reaches 100% on grasping.** The spread is entirely at completion — ForceVLA aligns the plug **85%** of the time and inserts it **0%**; ForceFlow makes whiteboard contact **95%** of the time and finishes the wipe **50%**.
>
> The authors' conclusion: *"coarse object interaction can still be achieved without touch, whereas **precise contact reasoning and execution cannot**."* Touch is not needed to reach, grasp, or even make contact. It is needed for what happens *inside* the contact — which is [where vision is most occluded](contact-rich-manipulation.md).
>
> If that 100%-grasp / low-completion signature is general, **stage-wise reporting is a cheap detector for "this policy lacks contact sensing,"** and almost no VLA benchmark reports stages.

**And a training trick worth stealing.** τ's tactile encoder is trained by an auxiliary JEPA-style branch that predicts **future visual feature *changes*** from the action-conditioned tactile representation, weighted by the magnitude of tactile variation. It is **training-only** — no deployment cost — and needs no tactile labels. The framing is not *vision replaces touch* but ***future vision teaches touch***, and the same trick should work for a wrist wrench, which is far cheaper than a GelSight-class sensor.

Caveats: **20 trials per cell**, one robot, one sensor model, 100 demos per task, rigid objects only, and baselines adapted by the authors.

## Simulated touch, and what it adds after fine-tuning (2026-11-10)

NVIDIA's TacSL simulates visuotactile images and force fields on the GPU, reportedly over 200× faster than earlier methods ([assembly digest](../../sources/nvidia-r2d2-robotic-assembly-blog.md)). VT-Refine builds on it: a bimanual policy pretrained on about 30 real demonstrations is fine-tuned with RL in simulation. Real success rises about 20% with vision alone and about 40% with vision plus touch ([digest](../../sources/nvidia-r2d2-neural-robot-learning-blog.md)). Both figures come from vendor summaries of the papers.

## Soft strain skins: shape and touch in one signal

Two EPFL papers use the same kind of sensor, a gallium film about 1.5 μm thick in a silicone sheet. The trace is winding because the material's gauge factor is only about 1.

- **On a person.** Sensors about 100 μm thick over the finger joints tracked one volunteer's hand. Readings repeated to within 2 to 7° across a session but were up to 11° off camera motion capture ([Dejace et al. 2019](../../sources/dejace-gallium-thin-film-motion-sensors.md)). They measure bending, not force.
- **On a robot.** Bonded to a vacuum-driven foam actuator, the sensor gave the bend angle for closed-loop control and also noticed a person's touch, which steered the arm ([Robertson et al. 2019](../../sources/robertson-bimodal-vspa-liquid-metal-skin.md)). No tracking error or touch-detection rate is given.

> [!note] One signal, two causes
> A strain skin cannot by itself say whether it bent because the robot moved or because someone pushed. Robertson et al. show each use separately, not both at once. This is the wiki's observation.

## Related concepts

- [Contact-rich manipulation](contact-rich-manipulation.md) — the task class, and why vision degrades exactly at contact.
- [Impedance and admittance control](impedance-control.md) — what tactile feedback is usually wired into.
- [Dexterous tool manipulation](dexterous-tool-manipulation.md) — the in-hand regime where touch is least substitutable.
- [Six-DOF grasp generation](six-dof-grasp-generation.md) — the open-loop counterpart: predict a grasp from geometry, without ever feeling it.
- [Safe reinforcement learning](../learning/safe-reinforcement-learning.md) — tactile as an observation and a reward channel.
- [VLA models](../learning/vla-models.md) — generalist policies, which almost universally lack a touch input.

## Current state

Vision-based tactile is the research default and GelSight the reference design; low-cost arrays are the deployment-plausible option. The pattern the literature is converging on is **not** tactile-only control but **fusion** — vision for where and when, tactile for whether the contact is what was expected, proprioception for limits. The gap is data: one 2.6M-pair dataset is the largest thing anyone can point to, no web source exists, and no benchmark scores tactile-conditioned safety.

## Mentioned in

- [Gallium thin-film motion sensors (Dejace et al.)](../../sources/dejace-gallium-thin-film-motion-sensors.md) — thin strain sensors for finger joints.
- [Vacuum-powered soft actuators with a liquid metal skin (Robertson et al.)](../../sources/robertson-bimodal-vspa-liquid-metal-skin.md) — one sensor for shape feedback and user touch.
- [Sensor glove for grasp intention (Hennig et al.)](../../sources/hennig-sensor-glove-grasp-intention.md) — contact sensing on the wearer as a command; abstract only.
- [Safe Learning for Contact-Rich Robot Tasks (survey)](../../sources/safe-learning-contact-rich-survey.md) — §3.3.5, the source for this page.
- [τ: Touch-Augmented VLA](../../sources/tau-touch-augmented-vla-paper.md) — the measured ablation: 28.75% → 71.25% on contact-rich tasks from adding tactile to the same backbone.
- [Robot Research Direction (first-party notes)](../../sources/robot-research-direction-notes.md) — τ's 20%→60% and 28.75%→71.25% as open question #6 (the sensing mixture); the cheap wrist-F/T substitute remains the filed experiment.
- [FACTR 2](../../sources/factr-2-paper.md) — the cheap end of the *wrist/joint-side* alternative: a learned free-space model turns motor current into external joint torque on a $2,500 arm, no sensor. It gives a joint-space wrench, not a contact map — the survey's four tactile uses above are not covered — but it prices the baseline force channel at ten minutes of setup.
- [FACTR](../../sources/factr-paper.md) — joint-torque force used for teleop feedback and policy input; the authors name torque-sensor noise as the limit for fine tasks and tactile as the fix.
- [R²D²: robotic assembly](../../sources/nvidia-r2d2-robotic-assembly-blog.md) — TacSL, GPU tactile simulation.
- [R²D²: three neural methods (CoRL 2025)](../../sources/nvidia-r2d2-neural-robot-learning-blog.md) — VT-Refine: touch doubles the gain from simulated RL fine-tuning.
- [NSF HAND Engineering Research Center (site)](../../sources/hand-erc-site.md) — a ten-year center betting on tactile hands and a skill library
- [HAND ERC project list and project pages](../../sources/hand-erc-projects.md) — tactile underlayer, textile sensing glove and durable skin projects
