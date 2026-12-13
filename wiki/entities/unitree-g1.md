---
title: Unitree G1
type: entity
subtype: robot
created: 2026-05-08
updated: 2026-12-13
sources: 34
tags: [unitree-g1, humanoid, bipedal, china, affordable, accessible, groot, whole-body-control]
---

**Unitree G1** — smaller, cheaper bipedal humanoid from Unitree Robotics. Released May 2024. **From $13,500 without SDK access; the research-capable EDU is by quote** — the cheapest credible serious humanoid platform. Targeted at developers and researchers.

## Configurations — EDU vs EDU Plus

The G1 is sold in tiers, and **the headline price applies only to the lowest one.** [Unitree's own table](../sources/unitree-g1-product-page.md) lists the **G1 at $13.5K with no secondary development**, and the **G1 EDU as "Contact sales"** with secondary development, optional force-controlled hands and 23–43 joints. The store also lists a **G1 Pro at $21,500**, without saying what it adds. Reseller guides quote EDU from about $43,900, which is dealer data. Get a quote. EDU Plus is the configuration research papers generally mean, and the one listed in the [overview's platform table](../overview.md).

> [!note] Contradiction resolved (2026-11-08) — the G1's entry price
> The wiki carried both **$13,500** ([AI Index 2026](../sources/stanford-hai-ai-index-2026.md)) and an uncited **~$16,000** "EDU base." [Unitree's listing](../sources/unitree-g1-product-page.md) confirms $13,500 for the base G1 and shows EDU has no published price, so the ~$16k figure is dropped.

> [!warning] Match capability before comparing cost
> The apparent price advantage over a research mobile manipulator largely disappears once you spec a G1 up to comparable manipulation capability. Do not quote the entry price for a robot you intend to do manipulation research with.

## Specs
- ~1.32 m tall, ~35 kg (G1 EDU base configuration).
- 23 DOF (some configurations, including EDU+); SONIC targets a 29-joint config.
- Walking + simple manipulation demos at launch; capability evolving rapidly.

## Why it matters
- **Low entry price for a humanoid.** $13.5K is in the range of a research-grade tabletop arm, though research use requires the quote-only EDU.
- **Educational + research bridge.** Cheap enough for individual researcher / small lab budgets; capable enough for real research papers.
- **Rapid iteration.** Unitree updates G1 firmware + capabilities frequently; the platform changes faster than typical research robots.

## As a GR00T embodiment
The G1 is the GR00T line's main **cross-embodiment / whole-body** target beyond [Fourier GR-1](fourier-gr-1.md):
- **[GR00T N1.5](../sources/groot-n1_5.md)** post-training (1K demos): seen objects 44.0% → **98.8%**, novel objects **84.2%** — the first strong non-GR-1 humanoid result in the GR00T line.
- **[GR00T N1.6](../sources/groot-n1_6.md)** adds G1 **whole-body loco-manipulation** teleop data to pretraining.
- **[GR00T N1.7 EA](../sources/isaac-gr00t-github.md)** ships `UNITREE_G1` and `UNITREE_G1_SONIC` embodiment tags — the latter for end-to-end language-conditioned manipulation + locomotion via the **[GEAR-SONIC](gear-sonic.md)** controller ([paper](../sources/sonic-paper.md)). SONIC is a **G1-only** whole-body controller (29 joints): a motion-tracking RL policy scaled to 611 h / 100M+ frames of mocap, with direct sim-to-real (99.2%) and a universal-token interface a GR00T N1.5 VLA drives for loco-manipulation. G1 is the sole robot SONIC targets — the strongest signal it's becoming GR00T's de-facto humanoid.

**GR00T 2 Turbo (2026-11-09).** Runs onboard at 124 ms on Thor and steers [SONIC](gear-sonic.md). Popcorn 48/48, table clean-up 93.3%, ground pick-up 83.3%, spill clean-up 46.7% ([whitepaper](../sources/gr00t-2-whitepaper.md)). Teleoperation data for the G1 is only 275 h of the 23.5k h total.

## As the target of Unitree's own foundation model (UnifoLM-WLA-1.0)

The G1 is the only robot shown on [Unitree](unitree.md)'s [UnifoLM-WLA-1.0 page](../sources/unifolm-wla-1-project-page.md): one 6B policy driving **10 whole-body and 54 tabletop tasks** with two-finger grippers and several five-finger hands, via a lower-body action-token stream alongside end-effector and hand streams. At launch (2026-09-11) only the two 4.4B embodied-reasoning backbones and a 32-task `G1_Dex1_*` dataset were out. **The policy itself shipped on 2026-09-28** as `UnifoLM-WLA-1.0-Base` (Apache-2.0), with fine-tuning code and a server that sends base-velocity/height commands plus leg and waist targets to a `unitree_rl_wbc` RL whole-body controller. Still no success rates or control rates are given, so it cannot yet be placed against the [SONIC](gear-sonic.md) / GR00T numbers above. See [UnifoLM](unifolm.md).

## As a data platform: HIW-500 and the Unitree sets

The G1 with Dex1-1 grippers is the robot behind **[HIW-500](hiw-500.md)** — 500+ h / 23,743 episodes of whole-body teleop in 12 real homes, CC BY 4.0 ([page](../sources/bitrobot-hiw-500-dataset-page.md)). Its LeRobot release exposes the G1's **29-DoF joint state** and a **23-D whole-body-controller command** action (base velocity/pose/height + both EE poses + grippers), which is the most concrete public record of how a G1 is teleoperated for manipulation. Unitree's own five Z1/G1 datasets were the training data for [UnifoLM-WMA-0](../sources/unifolm-wma-0-project-page.md), whose G1 demo ("pack camera") ran at 15 Hz on a gripper G1.

## Position vs other humanoids
- **Smaller than [H1](unitree-h1.md)** — G1 is ~1.3 m vs H1 ~1.8 m. Reduced reach, payload, walking speed.
- **Cheaper than every other humanoid in this wiki by far.** [TurtleBot](turtlebot.md) still cheaper but isn't a humanoid; among humanoids, G1 is the floor.
- **Limited dexterous manipulation** — basic grippers; not the multi-finger hands of [Atlas](atlas.md) or [Figure](figure.md).

The G1 is fast becoming the **de-facto benchmark platform for learned [whole-body control](../concepts/robotics/whole-body-control.md)** — it is the common target across [SONIC](../sources/sonic-paper.md) (NVIDIA GEAR), [MotionBricks](../sources/motionbricks-paper.md) (NVIDIA, SIGGRAPH 2026), and [BumbleBee](../sources/bumblebee-experts-to-generalist-wbc.md) ([BeingBeyond](beingbeyond.md)), which all evaluate WBC methods on it. (Note DoF varies by config — SONIC uses the 29-joint G1; BumbleBee a 23-joint config.)

## In DimOS

🟨 **beta** in [DimOS](dimos.md)'s hardware matrix ([repo](../sources/dimos-github.md)) — supported for both real hardware (`dimos run unitree-g1-agentic --robot-ip ...`) and **[MuJoCo](mujoco.md) simulation with the full agent stack** (`dimos --simulation run unitree-g1-agentic-sim`, described as "full agentic sim, no real robot needed"). The sim-with-agent path is the notable part: it lets the LLM-agent layer be developed against a G1 without owning one, which no other stack in the wiki's [agentic-robotics comparison](../syntheses/agents/llm-agent-architecture-across-stacks.md) offers.

## As a grasping embodiment in GraspGen-X

The G1's **3-finger 7-DOF hand** is one of the two "high-DOF 3-finger" gripper archetypes in [GraspGen-X](../sources/graspgenx-paper.md) — the category where cross-embodiment conditioning pays off most (**0.699 mAUC** vs 0.503 for pose retargeting, a ~40% relative gain). On the real robot, using chest stereo and a complete point cloud of a known mesh, it grasped a YCB mustard bottle in random stable poses at **100% over 5 trials**.

The paper is candid about what its representation misses on this hand specifically: a swept-volume cube **cannot express the asymmetric contact pattern** of the G1's single +x thumb against two −x fingers, which the authors expect to matter for small objects. Its 3-finger grasps are also generated by the same antipodal sampler used for 2-finger grippers, giving *"more limited variation than the more general dexterous hand grasping problem."*

## Security

[Alias Robotics](alias-robotics.md) assessed a G1 in September 2025 and found a static configuration-encryption key reused across units, unencrypted DDS on the local network, and telemetry sent to external servers without notice ([paper](../sources/cai-humanoid-robots-attack-vectors-paper.md)). That paper's stronger claim, covert off-site audio and video, was not confirmed by its own capture. The paper also documents a Bluetooth provisioning flaw (UniPwn) giving root to anyone in range. Two further root flaws in G1 EDU firmware through 1.5.2 were disclosed in August 2026, and firmware 1.5.5.0 reportedly blocks them, without independent retest ([record](../sources/unitree-vulnerability-record-2026.md)). Whether the telemetry and shared key persist is unknown. Disable wireless access where possible and keep the robot on an isolated network. See [Home robot privacy and security](../syntheses/platforms/home-robot-privacy-and-security.md).

The same paper gives the assessed unit's compute as an RK3588 with 8 GB RAM, running ROS 2 Foxy.

## Related
- [Unitree](unitree.md) — manufacturer.
- [Unitree H1](unitree-h1.md) — full-size sibling.
- [Unitree Go2](unitree-go2.md) — the quadruped line from the same vendor.
- [Whole-body control](../concepts/robotics/whole-body-control.md) — the concept for which G1 is the shared benchmark robot.
- [Humanoid platforms survey](../syntheses/platforms/humanoid-platforms-survey.md) — landscape; G1 is the educational-research bridge.

## Mentioned in
- [FUSE (Flexion)](../sources/flexion-fuse-post-training-blog.md) — the reference robot for Flexion's skill-port times: skills first built on the G1 (6 hours to 6 months) and ported to other robots at a median under 10% of that time (company-reported).
- [FAR-1 Navigation (Amazon FAR)](../sources/amazon-far-1-navigation-blog.md) — a G1 appears only in an illustrative animation of expert paths; no G1 results.
- [Isaac ROS release notes](../sources/isaac-ros-release-notes-and-platforms.md) — Isaac ROS 5.1.0 restores the GR00T reference architecture for the G1 on ROS 2 Lyrical.
- [LeRobot v0.7.0 release](../sources/lerobot-v0-7-0-release.md) — SONIC decoder on the G1 (64-dimensional motion tokens to 50 Hz joint targets) and a 23-DoF variant.
- [SOMA Retargeter post](../sources/nvidia-soma-retargeter-blog.md) — the default configuration in SOMA Retargeter v0.2, with a bundled reference walk; SONIC's SOMA converter targets G1.
- [Unitree G1 and G1-D pages](../sources/unitree-g1-product-page.md) — the primary for G1, G1 Pro and EDU pricing.
- [AI Index 2026](../sources/stanford-hai-ai-index-2026.md) — G1 "from $13,500."
- [Isaac Lab-Arena GitHub](../sources/isaaclab-arena-github.md) — `g1_wbc_pink` embodiment (whole-body controller + navigation P-controller in Mimic) and the WBC-AGILE end-to-end velocity policy; the `galileo_g1_locomanip_pick_and_place` environment (navigate, squat, pick from shelf, place in bin) is the loco-manipulation workflow; GEAR's *G1 Factory* benchmark announced.
- [How Claude Performs on Robotics Tasks](../sources/anthropic-how-claude-performs-on-robotics-tasks.md) — G1 as the hardest platform; no model stood it from collapse.
- [SONIC Paper](../sources/sonic-paper.md) — SONIC is a G1-only whole-body controller (primary robot)
- [MotionBricks Paper](../sources/motionbricks-paper.md) — NVIDIA real-time motion model deployed on G1 for WBC
- [BumbleBee Paper](../sources/bumblebee-experts-to-generalist-wbc.md) — expert→generalist WBC, SOTA on G1
- [GR00T-WholeBodyControl GitHub](../sources/gr00t-wholebodycontrol-github.md) — primary supported robot for the SONIC/MotionBricks/Decoupled-WBC code
- [WBC-AGILE GitHub](../sources/wbc-agile-github.md) — validated WBC engine on G1 (+ Booster T1)
- [GR00T end-to-end workflow docs](../sources/nvidia-gr00t-e2e-workflow-docs.md) — the G1 is the workflow's robot (pick-and-place, sim + Jetson-Thor real path)
- [GR00T N1.5 research page](../sources/groot-n1_5.md) — cross-embodiment post-training (98.8% seen / 84.2% novel)
- [GR00T N1.6 research page](../sources/groot-n1_6.md) — whole-body loco-manipulation data
- [Isaac-GR00T GitHub](../sources/isaac-gr00t-github.md) — `UNITREE_G1` / `UNITREE_G1_SONIC` embodiment tags
- [UnifoLM-WLA-1.0 project page](../sources/unifolm-wla-1-project-page.md) — Unitree's own 6B policy, 64 tasks on the G1 (videos only; policy weights released 2026-09-28, Apache-2.0, still no success rates).
- [HIW-500 dataset page](../sources/bitrobot-hiw-500-dataset-page.md) — 500+ h of G1 whole-body teleop in real homes.
- [UnifoLM-WMA-0 project page](../sources/unifolm-wma-0-project-page.md) — G1 pack-camera deployment of the 2025 world model.
- [BotBrain GitHub](../sources/botbrain-github.md) — BotBrain supports the G1 (upper-body pose control, FSM transitions) with a dedicated mount.

## As the hardest platform in Anthropic's robotics evaluation

In [How Claude Performs on Robotics Tasks](../sources/anthropic-how-claude-performs-on-robotics-tasks.md) the 29-DoF G1 (simulated) is explicitly *"the hardest platform in our study."* Across eleven frontier models and four [control abstraction levels](../concepts/robotics/control-abstraction-levels.md), **no model stood the robot up from a collapsed pose even once**. There is measurable progress between Claude Opus 4 and 4.7 at *balancing a robot that is already standing*, and programmatic control (writing a controller) substantially beat direct torque control.

This is worth holding next to the [SONIC](gear-sonic.md)/[MotionBricks](../sources/motionbricks-paper.md)/[BumbleBee](../sources/bumblebee-experts-to-generalist-wbc.md) results on the same robot: purpose-trained [whole-body control](../concepts/robotics/whole-body-control.md) policies achieve 99.2% sim-to-real motion tracking on the G1, while general frontier LLMs cannot get it off the floor. Same hardware, opposite ends of the [abstraction ladder](../concepts/robotics/control-abstraction-levels.md).

## Open questions / TBD
- What Unitree's store variant "G1 Pro" adds, which its [product page](../sources/unitree-g1-product-page.md) doesn't explain.
- Whether G1 transitions to be the de-facto "academic humanoid" the way [Stretch](stretch.md) became the de-facto "academic mobile manipulator." The GR00T line adopting it as its whole-body target is a strong signal in that direction.
- [GraspGen-X: Cross-Embodiment 6-DOF Diffusion-based Grasping](../sources/graspgenx-paper.md) — the G1 hand as a high-DOF 3-finger grasping embodiment.
