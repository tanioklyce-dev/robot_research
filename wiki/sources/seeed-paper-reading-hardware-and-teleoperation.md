---
title: "How to Set Up reBot Arm Hardware and Teleoperation (Seeed hands-on deployment, step 1)"
type: source
url: https://wiki.seeedstudio.com/robotics/paper_reading_hardware_and_teleoperation/
fetch_url: https://wiki.seeedstudio.com/robotics/paper_reading_hardware_and_teleoperation/
local_path: raw/2026-12-06-seeed-paper-reading-hardware-and-teleoperation.md
sha256: 676f5f3ca64ea6600dcb7e80c1c1bb84b05f4a15a541e83906b6868e1ccaeb71
author: "Seeed Studio (page last edited by LiuJunJie)"
published: 2026-10-22
ingested: 2026-12-06
format: "vendor tutorial page: text extracted from <article>; figures not captured (listed in the raw header)"
tags: [seeed-studio, paper-deep-dive, secondary-source, rebot-arm, star-arm-102, teleoperation, leader-follower, control-frequency, can-bus, lerobot, jetson-thor, hardware-setup]
---

## Summary

Step 1 of the Hands-on Deployment track in [Seeed Studio](../entities/seeed-studio.md)'s [Paper Deep-Dives course](seeed-paper-reading-getting-started.md). It is a setup checklist, not a paper reading. It names the reference rig for the whole series (a [reBot Arm B601](../entities/rebot-arm-b601.md) follower, a [Star Arm 102](../entities/star-arm-102.md) leader, two identical USB cameras, and either a GPU PC or a [Jetson AGX Thor](../entities/jetson-thor.md)), points to the per-arm [LeRobot](../entities/lerobot.md) install guides, and gives one piece of engineering guidance: the 60 Hz teleoperation loop and why raising it does not help.

> [!note] Vendor setup page
> Hardware requirements here are Seeed's recommendations for its own course. Prices are not on this page. The arm's specifications are on the [reBot Arm B601](../entities/rebot-arm-b601.md) entity page, from the product page and the DLI course.

## Key claims

### Compute: one of two
| Option | Requirement as stated |
|---|---|
| Desktop or laptop | Native Ubuntu 22.04. RTX 4080 or better, at least 12 GB VRAM. At least 16 GB system memory. |
| NVIDIA Jetson AGX Thor 128G | Listed as an alternative to the PC, via Seeed's developer kit bundle. |

- **"Use native Ubuntu 22.04, rather than a virtual machine or WSL."**

### Arm and camera hardware
| Item | Quantity | Note |
|---|---|---|
| reBot Arm B601, DM or RS | 1 | The follower. Power adapter and table clamps are bundle options. |
| reBot Arm 102 leader (sold as Star Arm 102) | 1 | For leader-follower teleoperation. The 12 V / 2 A adapter is a separate listing. |
| RGB USB camera, 100° field of view, 720p | 2 | One on the wrist, one fixed external view. Same model for both. The product link names the module OV9732, 1 MP. |
| Wrist camera mount | 1 | Print it yourself, from the `reBot-DevArm` repository. |
| Third-person camera mount | 1 | A Seeed part sold for both the SO-101 and the B601. |

- Buying a kit and assembling it is the stated way to reduce cost.
- Seeed says its power supplies use flame-retardant materials, which raises their cost, and that a genuine Mean Well supply configured for the chosen arm is an acceptable substitute.
- A "Seeed experiment sandbox" (a fixed tabletop scene) is optional. Seeed notes the course can also be followed with shared datasets and models trained by other users.

### Software
- LeRobot install guides are separate for **SO-ARM 101**, **reBot Arm DM** and **reBot Arm RS**. The series therefore covers the [SO-ARM101](../entities/so-arm101.md) as well as the reBot arms.
- The SO-ARM 101 uses a serial connection. The reBot DM and RS use **CAN**.

### Leader-follower teleoperation
- The leader is moved by hand and its joint positions are the input. The follower receives mapped commands. Both arms are calibrated first, checking joint directions, ranges and gripper travel.
- **Control frequency.** The reBot guide's configuration is **60 Hz**: 60 cycles per second of read leader, map, send CAN, read back, with a budget of about **16.7 ms** per cycle. It is set by the `fps` parameter of the teleoperate configuration.
- **The hardware loop sets the ceiling.** As relayed by Seeed, one cycle on this hardware "already takes more than ten milliseconds" and the practical limit is "roughly 60–100 Hz". A higher setting may not raise the real rate and can cause cycle-overrun warnings. Seeed tells the reader to measure on their own rig.
- Seeed's position: 60 Hz is enough for these exercises, and "consistent sampling and execution matter more than simply increasing the rate".
- Latency sources named: reading the leader, mapping, sending CAN commands, follower execution, and state read-back. No per-stage figures are given in the text (they are in an uncaptured figure).

### Operator practice before recording
- Exercise 1: move above a light block, lower, close, lift. Target: 10 consecutive attempts with no collision or drop.
- Exercise 2: grasp, transport, place in a container. Target: 10 consecutive attempts with consistent start and end poses.
- Stated reason: "The quality of later demonstrations depends on your operating skill."

## Entities mentioned

[Seeed Studio](../entities/seeed-studio.md) · [reBot Arm B601](../entities/rebot-arm-b601.md) · [Star Arm 102](../entities/star-arm-102.md) · [SO-ARM101](../entities/so-arm101.md) · [Jetson Thor](../entities/jetson-thor.md) · [LeRobot](../entities/lerobot.md) · [Damiao](../entities/damiao.md) and [Robstride](../entities/robstride.md) (the DM and RS motor variants)

## Concepts touched

[Imitation learning](../concepts/learning/imitation-learning.md) (demonstration collection by teleoperation)

## Open questions

- The "more than ten milliseconds" per cycle is not broken down in the text. Which stage dominates (CAN round trip over seven motors, USB-UART read of the leader, or Python overhead) would decide whether the 60 to 100 Hz ceiling is a hardware limit or a software one.
- The [Holoscan 5 tutorial](nvidia-holoscan-5-rebot-gravity-compensation.md) runs the B601-DM's motor loop at 400 Hz through `motorbridge`. That is a different software path from LeRobot teleoperation, and this page does not say how the two relate.
- The Thor option is listed for the whole pipeline, including training. The page gives no training-time figure on Thor.
- The page rules out virtual machines and WSL without giving a reason.
