---
title: "Soft robotic glove for combined assistance and at-home rehabilitation (Polygerinos et al.)"
type: source
url: https://doi.org/10.1016/j.robot.2014.08.014
fetch_url: https://biodesign.seas.harvard.edu/sites/g/files/omnuum11441/files/biodesignlab/files/2015_-_polygerinos_-_soft_robotic_glove_for_combined_assistance_and_at-home_rehabilitation.pdf
local_path: raw/2026-12-10-polygerinos-soft-robotic-glove-assistance-rehab.md
sha256: 88f74e1c4e5d58221484fc2de21404ecda4cf1f4a1be31651915ddabcba1b218
author: "Panagiotis Polygerinos, Zheng Wang, Kevin C. Galloway, Robert J. Wood, Conor J. Walsh"
published: 2014-09-08
ingested: 2026-12-10
venue: "Robotics and Autonomous Systems 73 (2015) 135-143"
license: "Publisher copyright (Elsevier); read from the authors' accepted manuscript hosted by the Harvard Biodesign Lab"
tags: [grip-assist-gloves, soft-robotics, hydraulic-actuation, harvard-soft-robotic-glove, hand-function, assistive-robotics, wearable, engineering-design]
---

# Soft robotic glove for combined assistance and at-home rehabilitation

Read from the full text of the **authors' accepted manuscript** (text capture of the lab-hosted PDF), not the publisher's typeset version. The manuscript's own notice says changes from editing may not be reflected. Figures and Table 1 (design requirements) are not legible in the capture.

## Summary

The engineering paper for the first Harvard soft robotic glove. Moulded silicone actuators with fibre reinforcement lie along the back of each finger and curl when filled with pressurised water; a pump, reservoir, valves and battery ride in a waist belt pack. The paper sets design targets, characterises the actuators on the bench, and reports the system's mass and battery runtime. **It contains no patient testing**: the glove was shown on healthy subjects by demonstration only. Its value for the wiki is as the measured baseline for the first generation, 285 g on the hand, 3.3 kg at the waist, about 8 N at each fingertip and about 3.8 hours per charge, which the later fabric glove ([Cappello et al.](cappello-fabric-soft-robotic-glove-sci.md)) is compared against.

## Key claims

**Design targets (Section 2)**
- Mass on the hand should not exceed 0.5 kg, citing earlier work (Section 2.1).
- Everyday objects weigh no more than 1.5 kg, citing a published benchmark. To hold that in a palmar grasp with a friction coefficient of 0.255, each of four finger actuators needs about **7.3 N** at its tip (Section 2.2).
- Healthy maximum grip is cited as up to 300 N for women and 450 N for men; the glove is not meant to reach that (Section 2.2).
- Speed: up to 30 open-close cycles a minute, about 0.5 Hz (Section 2.2).
- Runtime target: two hours of continuous or six hours of intermittent operation (Section 2.3).

**Actuators (Sections 3.1 and 3.2)**
- Silicone (Elastosil M4601) half-round tubes, 20 mm wide, wrapped with fibre so that different segments bend, extend or twist to follow the finger joints. The thumb actuator includes a twisting segment for opposition.
- Full finger flexion at 345 kPa (50 psi); thumb at 275 kPa (40 psi). On the hand they could be run up to 400 kPa (about 60 psi) comfortably.
- **Measured tip force: approximately 8 N** for both the index and thumb actuators at 345 kPa, held in a constrained fixture, mean of three trials (Section 3.2; Fig. 8).

**The portable system (Section 4)**
- Open-palm glove; actuators on the back of the hand.
- **Glove assembly with pressurised fluid: 285 g.**
- **Waist belt pack: approximately 3.3 kg**, holding a 5 Ah, 14.8 V lithium polymer battery, a 9.6 W hydraulic pump, a 250 ml water reservoir, solenoid valves, a microcontroller and pressure sensors.
- **Battery: continuous glove operation for approximately 3.8 hours.**
- Working fluid is water (hydraulic), not air.

**Control (Sections 5 and 6)**
- A switching (sliding-mode) controller regulates pressure in each actuator from in-line pressure sensors.
- Step response: 65% within 0.2 s and steady state (95%) after 2.2 s at a 20 Hz controller rate (Section 6.2).
- Grasp patterns such as tripod pinch and full fist are selected with **mechanical switches on the belt pack** (Section 6). There is no detection of the wearer's intent.

**Evaluation (Sections 6 and 7)**
- Range of motion was compared with one healthy participant's finger trajectories.
- Grasping was "qualitatively evaluated on healthy subjects through demonstrations". No force, time or task score with the glove on is reported.

## Limitations

- No participants with impaired hands, and no quantitative task results even for healthy wearers.
- Only pressurised finger flexion is described; no powered opening is described. The group's later paper calls these actuators "unidirectional" ([Cappello et al.](cappello-fabric-soft-robotic-glove-sci.md), Methods).
- The 8 N tip force was measured on the bench with the actuator constrained, not on a hand, and only for index and thumb.
- The mass target is met on the hand (285 g against a 0.5 kg limit) by moving 3.3 kg to the waist.
- The Conclusions say the pack "offers several hours of operation"; the measured figure in Section 4 is about 3.8 hours continuous.
- The capture is the accepted manuscript. Numbers should match the published article but were not checked against it.

## Funding and conflicts

US National Science Foundation (grant 1317744), the Wyss Institute for Biologically Inspired Engineering, and the Harvard School of Engineering and Applied Sciences (Acknowledgments). The manuscript version contains no conflict-of-interest statement.

## What it does not show

- Whether the glove helps anyone with a weak hand. That first appears in the group's later studies ([Cappello et al.](cappello-fabric-soft-robotic-glove-sci.md)).
- Price. "Low component cost" is listed as a general advantage of soft actuators (Introduction) with no figure.
- Durability, leakage, donning and doffing, or home use.

## Entities

- Harvard soft robotic glove (Harvard Biodesign Lab, Wyss Institute; Conor J. Walsh). No entity page.
- The reference list includes the Bioservo "soft extra muscle" system, the technology behind [Carbonhand](../entities/carbonhand.md), as prior work.

## Concepts

- Grip-assist gloves (no concept page): fluid-driven elastomer actuators with a waist-worn power pack.
- [Assistive robotics](../concepts/robotics/assistive-robotics.md)
