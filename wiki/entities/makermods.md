---
title: MakerMods
type: entity
subtype: company
created: 2026-11-22
updated: 2026-11-22
sources: 2
tags: [makermods, maker-arm, metal-arm, robot-arm, robstride, damiao, so-arm101, elrobot, lerobot, dream-1, dream-labs, dagger, gravity-compensation, founders-inc, home-robot]
---

**MakerMods** — vendor of low-cost desktop robot arms "for your home," backed by Founders, Inc. It resells [LeRobot](lerobot.md)-ecosystem kits ([SO-101](so-arm101.md), ElRobot) and sells two own-design CAN-actuator arms, the **Maker Arm** and the **Metal Arm**, paired with a hosted language-to-action model, **Dream-1 by Dream Labs** ([homepage](../sources/makermods-homepage.md)).

## Products (captured 2026-11-22)

| Product | Price | Summary |
|---|---|---|
| SO-101 kit | $299 (bimanual $599) | Leader + follower, 5+1 axes |
| ElRobot | $399 | 7+1-DoF leader + follower pair |
| **Maker Arm** | $999 kit / $1,199 assembled | 6 joints + gripper, 1.5 kg, [RobStride](robstride.md) actuators, 3D-printed frame |
| Maker Arm Station | $2,796 | Two arms, two leaders, three cameras |
| **Metal Arm** | $2,499 | 6-axis, machined aluminium, 3 kg, ±0.1 mm, [Damiao](damiao.md) actuators |
| Metal Arm Station | $4,999 | Two Metal Arms on one base |

All from the [homepage](../sources/makermods-homepage.md); shipping is extra ($129 Maker Arm, $199 Metal Arm).

## Maker Arm

The entry arm: RobStride actuators the vendor calls QDD, in a printed frame "made to be revised." SDK public; parts list and CAD promised first, printable parts later. At **$999** it is the cheapest CAN-actuator arm in the wiki, $500 below the [reBot B601-DM](rebot-arm-b601.md). Motor models, reach and repeatability are not stated. Shipping "November" 2026.

## Metal Arm

The precision arm: Damiao actuators in CNC aluminium, **3 kg payload and ±0.1 mm repeatability** (no test condition given). SDK and firmware are **MIT-licensed**, with ROS drivers and a URDF on GitHub. Ships about 95% assembled.

Its **DAgger mode** is the interesting part: one Metal Arm is hand-guided under [gravity compensation](../concepts/robotics/gravity-compensation.md) and a second one follows. Using an identical torque-controlled arm as the leader avoids the kinematic mismatch of a small leader arm, and it is the hardware arrangement that makes human corrections during policy rollouts ([DAgger](../concepts/learning/dagger.md)) straightforward. A "DAgger Kit" is priced at $598; its contents are not described.

## Dream-1 and the model layer

Both arms connect to **Dream-1**, described as a "World Action Model" from **Dream Labs**, for text and voice prompting, shown "zero-shot." Single-demonstration teaching ("FaaS", Fine-tuning as a Service) is **coming soon**. A browser **Playground** runs Dream-1 on simulated arms or on a user's own Metal Arm, Maker Arm or SO-101.

> [!note] Unverified
> No architecture, training data, success rate, latency or hosting detail is published on the homepage. The wording implies cloud inference. Whether Dream-1 is a [world-action model](../concepts/world-models/world-action-model.md) in this wiki's sense (jointly predicting future observations and actions) is not shown, and the relationship between Dream Labs and MakerMods is not stated.

## Position

MakerMods packages three things that are usually bought separately: a torque-capable arm, a leader-follower data-collection setup, and a pretrained policy behind a prompt box. On hardware alone it competes with [Seeed's reBot](rebot-arm-b601.md) and [YAM](yam.md); see [Torque-controllable arms](../syntheses/platforms/torque-controllable-arms.md). The consumer framing ("clear my desk, set the table") is ahead of the evidence: the page shows tabletop pick-and-place clips, some at 2× speed, with no success rates.

## Related

- [RobStride](robstride.md), [Damiao](damiao.md) — actuator suppliers
- [SO-ARM101](so-arm101.md), [LeRobot](lerobot.md) — the ecosystem it resells into
- [reBot Arm B601](rebot-arm-b601.md), [YAM](yam.md) — nearest alternatives
- [XLeRobot](xlerobot.md) — MakerMods appears in its docs as a community implementation

## Mentioned in

- [MakerMods homepage](../sources/makermods-homepage.md) — product ladder, prices, Dream-1, licensing
- [XLeRobot docs](../sources/xlerobot-docs.md) — listed in the community demo gallery

## Open questions

- Motor part numbers and gear ratios for both arms (docs and GitHub not ingested).
- What Dream-1 is, where it runs, and how well it works.
- What ElRobot is and who designed it.
