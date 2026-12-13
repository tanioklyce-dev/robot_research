---
title: "Bi-modal control of vacuum-powered soft actuators with a liquid metal strain-sensitive skin (Robertson et al.)"
type: source
url: https://doi.org/10.1109/ROBOSOFT.2019.8722810
fetch_url: https://infoscience.epfl.ch/bitstreams/5c79b8b6-3803-42cb-97ac-8bdbd1df0cab/download
local_path: null
author: "Matthew A. Robertson, Laurent Dejace, Stéphanie P. Lacour, Jamie Paik"
published: 2019-04
ingested: 2026-12-13
venue: "2nd IEEE International Conference on Soft Robotics (RoboSoft 2019), pp. 217-221"
license: "Publisher copyright (IEEE); read from the authors' manuscript on EPFL Infoscience"
tags: [soft-robotics, soft-actuators, vacuum-actuation, liquid-metal, strain-sensor, proprioception, physical-hri, epfl]
---

# Bi-modal control of vacuum-powered soft actuators with a liquid metal strain-sensitive skin

Read from the **full text** of the authors' manuscript (5 pages, dated 17 February 2019) in the EPFL repository, not the typeset IEEE version. The PDF is not stored here because it is IEEE copyright with no reuse licence found; [read it at EPFL Infoscience](https://infoscience.epfl.ch/bitstreams/5c79b8b6-3803-42cb-97ac-8bdbd1df0cab/download). The copy read on 2026-12-13 had SHA-256 `5aa55f1322d0852497fac7e3700b477bda09b83b90d84661cd3f08931c033366`. Figures 3 to 5 were viewed.

## Summary

Foam actuators that fold when air is sucked out are given a thin gallium strain-sensing skin. The same sensor does two jobs, which is the "bi-modal" of the title: it measures how far the actuator has bent, for closed-loop control, and it notices a person pushing on the robot, which becomes a command. The authors call it the first integration of such a sensor with vacuum-powered soft actuators. It is a short feasibility paper: one characterised module, one tracking plot and one hands-on demonstration, with no error statistics.

## Key claims

**Hardware (Section II)**
- Each module has three vacuum-powered soft pneumatic actuators (V-SPAs) between acrylic plates and tilts in three degrees of freedom. The actuators are open-cell polyurethane foam sealed with silicone, with a stiff paper divider that sets where they fold.
- The sensor is a **150 μm** silicone membrane holding a **1.5 μm** gallium film, made by the pillar-and-gold method also used in [Dejace et al.](dejace-gallium-thin-film-motion-sensors.md). Gauge factor is roughly 1, so the trace meanders. It is plasma-bonded to the actuator.
- Here the sensor works in **compression**: traces sit inside the fold and resistance falls as the actuator bends. Most such sensors are used in stretch.
- Vacuum actuators store no elastic energy while active and their force is capped by atmospheric pressure, which the authors present as safety advantages (Section I).

**Sensing the robot's own shape (Section III)**
- Compared with an inertial sensor over ten steps at 85.1% vacuum, output was mostly linear, about **-90° per volt** (Fig. 3).
- Nonlinear at both ends: the sensor saturates below about 5° and the actuator stretches near its limit of about 23° (Fig. 3, read from the plot).
- A proportional controller followed steps of **10°, 15° and 20°**, with ripple from valves pulsed at 30 Hz. A flow restrictor partly damped it (Fig. 4).

**Sensing the person (Section IV)**
- Two modules stacked into a soft arm. Touching the sensor on one side switched on the other two actuators (Fig. 5). No joystick or button was needed.

## Limitations

- **No tracking error is reported.** The text says the angle "followed the set points closely". Fig. 4 plots the *mapped sensor output*, the same signal the controller uses, so it is not an independent check. The plotted signal sits slightly above each set point.
- One module characterised. No repeat-unit, fatigue, drift or load data.
- The user-input result is a demonstration: no detection rate, threshold or false-trigger count, and no user study.
- One sensor carries both signals. The paper **does not show how the robot tells its own bending from a person's push** when both happen together. That matters for any worn robot copying the idea (the wiki's observation).

## Entities mentioned

- Reconfigurable Robotics Laboratory (Paik) and Laboratory for Soft Bioelectronic Interfaces (Lacour), both EPFL. No entity pages.

## Concepts touched

- [Tactile sensing](../concepts/robotics/tactile-sensing.md): a soft skin that reports both shape and touch.

## Open questions

- Can the two signals be separated with a model of the expected bend, or does it take a second sensor?
- How large is the true angle error against an external reference in closed loop?
