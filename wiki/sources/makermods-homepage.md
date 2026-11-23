---
title: "MakerMods — Physical AI hardware (homepage)"
type: source
url: https://www.makermods.ai/
fetch_url: https://www.makermods.ai/
local_path: raw/2026-11-22-makermods-homepage.md
sha256: 5148548e7c7707a801d8243c70120017b5cb1fc35bc3d927d310390ac99aebab
author: MakerMods
published: 2026-11-22
ingested: 2026-11-22
venue: makermods.ai
format: "vendor storefront homepage. Text captured via curl (the page is server-rendered; menus, FAQ and footer included). Demo videos not viewed."
tags: [makermods, maker-arm, metal-arm, robot-arm, robstride, damiao, quasi-direct-drive, so-arm101, elrobot, lerobot, dream-1, dream-labs, world-action-model, dagger, gravity-compensation, founders-inc, home-robot, buying-decision, vendor-source]
---

# MakerMods homepage (captured 2026-11-22)

> [!note] Provenance
> A storefront, captured on 2026-11-22; `published` records the capture date because the page carries none. Prices and lead times are as shown that day. This page is the **menu, not the spec sheet**: it gives payload and repeatability for the arms and nothing on reach, mass, motor models, gear ratios, voltage or control rate. The linked docs (`docs.makermods.ai`) and GitHub organisation (`makermods-robotics`) are **not ingested**, and none of the demo videos was viewed.

## Summary

[MakerMods](../entities/makermods.md) sells four tiers of desktop robot arm, from a **$299 [SO-101](../entities/so-arm101.md) leader-follower kit** to a **$4,999 bimanual station**, and pairs its two own-design arms with a hosted language-to-action model, **Dream-1 by Dream Labs**, which the page labels a "World Action Model." The pitch is consumer-facing ("robot arms for your home that you can text, talk to, or teach by hand"), but the hardware sits squarely in the torque-controllable hobby and research tier this wiki tracks: the **Maker Arm** uses [RobStride](../entities/robstride.md) actuators in a 3D-printed frame from **$999**, and the **Metal Arm** uses [Damiao](../entities/damiao.md) actuators in machined aluminium at **$2,499**. The company is backed by Founders, Inc.

## Product ladder (prices in USD, captured 2026-11-22)

| Product | Price | What the page states | Shipping / lead time |
|---|---|---|---|
| **SO-101** | **$299** leader + follower; bimanual kit **$599** | 5+1 axes; off-the-shelf servos; published build files; "calibrate, record, train and evaluate in MakerMods Lab" | not stated |
| **ElRobot** | **$399** | **7+1 DoF** leader + follower pair | not stated |
| **Maker Arm** | **$999** DIY kit; **$1,199** assembled, wired and bench-tested | Six arm joints plus gripper; **1.5 kg payload**; "QDD actuators" ([RobStride](../entities/robstride.md)) in a **3D-printed frame**; "made to be modified" | +$129; "ships November" |
| **Maker Arm Station** | **$2,796** | Two arms, two leaders, three cameras | not stated |
| **Metal Arm** | **$2,499** per arm | 6-axis; all aluminium, CNC-machined, anodised; **3 kg payload**; **±0.1 mm repeatability**; [Damiao](../entities/damiao.md) actuators; ships ~95% assembled and factory-calibrated; mounts with four M5 screws | +$199; "ships in 4 weeks" |
| **Metal Arm Station** | **$4,999** | Two Metal Arms on one base | +$299, or $349 expedited (3–5 business days after dispatch) |
| **DAgger Kit** | **$598** ($698 expedited) | Named only in the shipping FAQ; contents not described | — |

Duties and import taxes are the buyer's.

## Key claims

**Hardware**
- **Metal Arm**: "Research grade. Damiao actuators with ±0.1 mm repeatability." No test condition, load or standard is given for the repeatability figure.
- **Maker Arm**: "QDD actuators + 3D-printed frame. Industrial performance at an affordable price."
- **DAgger mode** (Metal Arm): "Guide one Metal Arm by hand with **gravity compensation**. A second Metal Arm follows." That is a leader-follower pair made of two identical torque-controlled arms, which is what makes on-robot corrections for [DAgger](../concepts/learning/dagger.md) practical.
- The Maker Arm Station uses separate **leader arms** for bimanual teleoperation.

**Openness** (FAQ, "Is it open source?")
- Metal Arm: **SDK and firmware MIT-licensed**, with ROS drivers and URDF on GitHub. Mechanical CAD is not mentioned.
- Maker Arm: SDK public now; "parts list and CAD files come first, with printable parts to follow." Files "are published in stages."

**The model layer**
- Both own-design arms "connect to **Dream-1 by Dream Labs**, which turns a plain sentence into a task." Text and voice prompting are shown as available; clips are captioned "zero-shot" and "1× autonomous" (others 2×).
- **Teach** (one demonstration with leader arms) is "Single-demonstration learning with **FaaS** [Fine-tuning as a Service] by Dream Labs. **Coming soon.**"
- **MakerMods Playground** (`playground.makermods.ai`): run Dream-1 "directly from your browser" on virtual arms in a simulator, or on your own Metal Arm, Maker Arm or SO-101.
- Example prompts shown: bread into a pizza box, close a drawer, plushies into a tray, kiwi from bowl to pan, empty a basket, unscrew a jar lid with both hands.

**Company**
- "Backed by Founders, Inc." A Founders, Inc. YouTube video is embedded ("The only robot arm you should actually buy").
- Four user testimonials, one of them from Dream Labs staff.

## How it sits against arms already in the wiki

| Arm | Price | Actuators | Payload | Repeatability |
|---|---|---|---|---|
| **Maker Arm** (kit) | **$999** | RobStride, printed frame | 1.5 kg | not stated |
| [reBot B601-DM](../entities/rebot-arm-b601.md) | $1,499 | Damiao J4340P ×3 + J4310 ×4 | 1.5 kg (qualified) | 0.2 mm |
| [reBot B601-RS](../entities/rebot-arm-b601.md) | not captured | RobStride 06 ×3 + 00 ×4 | 2.5 kg | < 0.1 mm |
| **Metal Arm** | **$2,499** | Damiao, aluminium frame | 3 kg | ±0.1 mm |
| [YAM](../entities/yam.md) | $2,999–$4,999 | Damiao DM4340 ×3 + DM4310 ×3 | see page | see page |

Two things stand out. The **Maker Arm is the cheapest CAN-actuator arm the wiki has recorded**, $500 under the reBot B601-DM, and it gets there with a printed structure. And the **actuator-to-performance pairing is inverted relative to Seeed's**: at Seeed the RobStride build is the stiffer, more precise arm and the Damiao build the lighter one; here the Damiao arm is the 3 kg / ±0.1 mm one and the RobStride arm the 1.5 kg one. The likeliest reading is that the frame, not the motor brand, sets these numbers (machined aluminium against printed plastic), but without motor models that is an inference. See [Torque-controllable arms](../syntheses/platforms/torque-controllable-arms.md).

> [!note] "QDD" is unverified, again
> The wiki's [Damiao datasheets](damiao-dm-j4340p-2ec-datasheet.md) showed that arms sold as quasi-direct-drive can carry **40:1** gearboxes on the proximal joints. This page names neither the RobStride nor the Damiao part numbers, so the "QDD" label on the Maker Arm and the gravity-compensation quality of the Metal Arm cannot be assessed from it.

> [!note] Dream-1 runs somewhere, and the page does not say where
> "Connect to Dream-1" and "run Dream-1 directly from your browser" suggest hosted inference: camera frames from a home leave the home. No latency, control rate, success rate, trial count, model size, training data or privacy statement is given. "World Action Model" is the vendor's label; nothing on the page shows whether Dream-1 predicts future observations, which is what the [term](../concepts/world-models/world-action-model.md) means in this wiki. Compare [home robot privacy and security](../syntheses/platforms/home-robot-privacy-and-security.md).

## Entities mentioned

- [MakerMods](../entities/makermods.md) — vendor; the Maker Arm and Metal Arm are described on that page
- [SO-ARM101](../entities/so-arm101.md), [LeRobot](../entities/lerobot.md)
- [RobStride](../entities/robstride.md), [Damiao](../entities/damiao.md)
- Dream Labs / Dream-1, ElRobot, Founders, Inc. — no entity pages yet

## Concepts touched

- [DAgger](../concepts/learning/dagger.md)
- [Gravity compensation](../concepts/robotics/gravity-compensation.md)
- [World-action model](../concepts/world-models/world-action-model.md) (vendor label, unverified)
- [Imitation learning](../concepts/learning/imitation-learning.md)

## Open questions

- **Which motors, at what ratios?** The docs or the GitHub URDF and BOM would answer this and settle the QDD question.
- **Reach, mass, voltage and control rate** for both arms.
- **What is Dream-1?** Architecture, where it runs, what it was trained on, and any success rate with a denominator. Is Dream Labs independent of MakerMods?
- **What does "zero-shot" cover?** New objects, new scenes, or new embodiments. An SO-101 is listed as supported in the Playground.
- **What is ElRobot?** A 7+1-DoF leader-follower pair at $399 would be the cheapest redundant arm in the wiki; the page gives nothing else.
- **Is the Maker Arm's 1.5 kg payload at full reach?** The reBot's identical figure turned out to be qualified.
- **How does this relate to the earlier XLeRobot build?** The [XLeRobot docs](xlerobot-docs.md) list "Makermods" as a community implementation.
