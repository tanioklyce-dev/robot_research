---
title: Carbonhand
type: entity
subtype: product
created: 2026-12-10
updated: 2026-12-10
sources: 1
tags: [carbonhand, bioservo, grip-assist-gloves, soft-robotics, tendon-drive, wearable, assistive-device, hand-function]
---

**Carbonhand** — a powered soft glove from the Swedish company Bioservo that adds grip force to the wearer's own grasp. It is a commercial example of a powered grip-assist glove, a wearable relative of the hand orthoses under [assistive robotics](../concepts/robotics/assistive-robotics.md). Everything here comes from one trial paper ([Kottink et al. 2024](../sources/kottink-carbonhand-home-use-therapy-effect.md)); no Bioservo specification sheet has been ingested.

## How it works

- **Actuation.** Three motors in a body-worn control unit pull artificial tendons sewn along the fingers. The glove assists finger flexion only; opening the hand is the wearer's own work.
- **Fingers.** Thumb, middle and ring finger are driven, for a power grasp. The index and little finger are left uncovered so the wearer keeps touch sensation.
- **Force.** Up to 20 N per finger.
- **Control.** Pressure sensors at the three driven fingertips. Assistance is proportional to the wearer's own fingertip force: the wearer must start the grip, and relaxing lets the force decline gradually. Forces are recalculated every 5 ms.
- **Weight and layout.** About 700 g for the whole system. Battery, motors and microcontroller sit in a unit at the waist, hip or back, with a cable strapped along the arm.
- **Tuning.** A clinician sets sensitivity, force and sensor-to-finger mapping for each finger in a phone app. Three profiles can be stored on the control unit's buttons.

All from [Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md), Methods.

## Limits in use

- **Minimum hand function.** Trial entry required at least 10° of active wrist and finger extension, 10° of active finger flexion, a pinch between the thumb and the middle or ring finger, and the ability to put the glove on.
- **Kitchen restrictions.** No water unless a rubber household glove is worn over it; no hot objects unless an oven glove is worn over it.
- **Who dropped out.** 8 of 63 trial participants, 5 because the glove did not match their needs or abilities and 2 for increased pain.

Source: [Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md).

## Evidence

The iHand trial gave 63 adults with weak grip from mixed causes (trauma 27, neurological 13, neuromuscular 11, arthritis 9, other 3) a Carbonhand for six weeks at home, with no control group. Mean use was 47 minutes a day with a very wide spread. Grip strength **measured without the glove** rose from 13.7 kg by 1.9 kg after six weeks and stayed 1.7 kg up four weeks later, which the authors say is below a clinically meaningful change on average. A timed hand-function test improved by 7.7 s. Pinch strength did not change significantly. There were no serious adverse events; 32 device-related events were recorded in 22 participants, mostly pain or muscle ache ([Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md)).

> [!note] What the trial does not show
> It measured a training effect on the bare hand. It reports **no grip strength or task performance while wearing the glove**, no usability results and no battery life. Bioservo sponsored the study and supplied the gloves.

## Related

- [RELab tenoexo](../sources/relab-ethz-tenoexo.md), a research hand orthosis with remote actuation and a comparable division between hand module and body-worn unit
- [Assistive robotics](../concepts/robotics/assistive-robotics.md)

## Mentioned in

- [Kottink et al. 2024, iHand trial](../sources/kottink-carbonhand-home-use-therapy-effect.md)
