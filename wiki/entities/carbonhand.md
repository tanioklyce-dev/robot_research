---
title: Carbonhand
type: entity
subtype: product
created: 2026-12-10
updated: 2026-12-10
sources: 3
tags: [carbonhand, bioservo, grip-assist-gloves, soft-robotics, tendon-drive, wearable, assistive-device, hand-function]
---

**Carbonhand** — a powered soft glove from the Swedish company Bioservo that adds grip force to the wearer's own grasp. It is a commercial example of a powered grip-assist glove, a wearable relative of the hand orthoses under [assistive robotics](../concepts/robotics/assistive-robotics.md). The description below comes from one trial paper ([Kottink et al. 2024](../sources/kottink-carbonhand-home-use-therapy-effect.md)); the maker's manuals and product page ([Bioservo](../sources/bioservo-carbonhand-manual-and-product-page.md)) add specifications and differ from the paper in several places, listed under "Maker's documents".

## How it works

- **Actuation.** Three motors in a body-worn control unit pull artificial tendons sewn along the fingers. The glove assists finger flexion only; opening the hand is the wearer's own work.
- **Fingers.** Thumb, middle and ring finger are driven, for a power grasp. The index and little finger are left uncovered so the wearer keeps touch sensation.
- **Force.** Up to 20 N per finger.
- **Control.** Pressure sensors at the three driven fingertips. Assistance is proportional to the wearer's own fingertip force: the wearer must start the grip, and relaxing lets the force decline gradually. Forces are recalculated every 5 ms.
- **Weight and layout.** About 700 g for the whole system. Battery, motors and microcontroller sit in a unit at the waist, hip or back, with a cable strapped along the arm.
- **Tuning.** A clinician sets sensitivity, force and sensor-to-finger mapping for each finger in a phone app. Three profiles can be stored on the control unit's buttons.

All from [Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md), Methods.

## Maker's documents

From the user manuals and product page ([Bioservo](../sources/bioservo-carbonhand-manual-and-product-page.md)):

- **Battery.** 8.2 V, 3.35 Ah, 24 Wh; "approx. 8 hours" of operation. Charge time is about 2 hours in the 2024 manual and about 3 hours in the 2026 one.
- **Weight.** 1,060 g for power pack, glove and carry case (2024 manual).
- **Force.** 20 N per finger maximum added force (2024 manual).
- **Protection.** IP22, which is not splash-proof. Glove life up to 2 years.
- **Lock assist.** A mode that holds the grip at maximum force for up to 30 minutes without the wearer squeezing.
- **Magnets.** The straps of the back-carry option contain magnets, and the manual says not to use that option with a pacemaker. The charger connector and a belt buckle are also magnetic.
- **Price.** Not given in any maker document read.

> [!warning] Contradiction
> The trial paper and the maker's documents disagree on four points. Weight: about 700 g (Kottink) against 1,060 g with carry case (manual). Fingers: thumb, middle and ring only (Kottink) against an alternative option of thumb, index and middle (manual). Sensors: three fingertips (Kottink) against "on each finger and in the palm" (brochure). Control: the wearer must start and maintain the grip (Kottink) against lock assist, which holds without squeezing (manual). Product revisions between the trial (2019 to 2022) and the manuals (2024, 2026) may explain some of this.

## Limits in use

- **Minimum hand function.** Trial entry required at least 10° of active wrist and finger extension, 10° of active finger flexion, a pinch between the thumb and the middle or ring finger, and the ability to put the glove on.
- **Kitchen restrictions.** No water unless a rubber household glove is worn over it; no hot objects unless an oven glove is worn over it.
- **Who dropped out.** 8 of 63 trial participants, 5 because the glove did not match their needs or abilities and 2 for increased pain.

Source: [Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md).

## Evidence

The iHand trial gave 63 adults with weak grip from mixed causes (trauma 27, neurological 13, neuromuscular 11, arthritis 9, other 3) a Carbonhand for six weeks at home, with no control group. Mean use was 47 minutes a day with a very wide spread. Grip strength **measured without the glove** rose from 13.7 kg by 1.9 kg after six weeks and stayed 1.7 kg up four weeks later, which the authors say is below a clinically meaningful change on average. A timed hand-function test improved by 7.7 s. Pinch strength did not change significantly. There were no serious adverse events; 32 device-related events were recorded in 22 participants, mostly pain or muscle ache ([Kottink et al.](../sources/kottink-carbonhand-home-use-therapy-effect.md)).

> [!note] What the trial does not show
> It measured a training effect on the bare hand. It reports **no grip strength or task performance while wearing the glove**, no usability results and no battery life. Bioservo sponsored the study and supplied the gloves.

**With the glove on.** The only with-and-without comparison found is for ironHand, an earlier research glove using Bioservo's technology; no source read states how ironHand relates to the Carbonhand product. In 28 older adults doing six daily tasks, **every task was slower with the glove than without** in both sessions, and the usability score fell from 70.1 to 63.4 ([Radder et al.](../sources/radder-ironhand-feasibility-assistive-function.md)). The maker's brochure claims improved grip strength "using Carbonhand"; nothing ingested measures grip with the glove worn.

## Other powered gloves

| | Carbonhand | Harvard soft robotic glove | NeoMano |
|---|---|---|---|
| Actuation | motors and tendons | pressurised fabric or elastomer actuators | motor and wires |
| On the hand | glove and cable | 77 g (fabric version) or 285 g (elastomer version) | glove; 65 g power unit on the arm |
| Carried elsewhere | about 1 kg at the waist or back | 5 kg control box (fabric version) or 3.3 kg belt pack (elastomer version) | 39 g remote |
| Force | 20 N per finger | 15 N grasp on a passive healthy hand; about 8 N at an actuator tip | "holding power up to 2 kg" (reseller) |
| Opens the hand | no | yes | no |
| Trigger | fingertip pressure | buttons, pressed by a researcher in the trial | button |
| Status | on sale | research | reported discontinued by a reseller |

Sources: [Cappello et al.](../sources/cappello-fabric-soft-robotic-glove-sci.md), [Polygerinos et al.](../sources/polygerinos-soft-robotic-glove-assistance-rehab.md), [NeoMano listing](../sources/neomano-reseller-listing-and-neofect-blog.md). In nine people with cervical spinal cord injury the Harvard fabric glove raised a hand-function score from 53.9% to 87.3% and mean lift force from 1.76 N to 2.76 N, though force fell in two people, the bare-hand test always came first, and participants could not put the glove on alone ([Cappello et al.](../sources/cappello-fabric-soft-robotic-glove-sci.md)). The NeoMano figures come from a reseller, not the maker.

## Related

- [RELab tenoexo](../sources/relab-ethz-tenoexo.md), a research hand orthosis with remote actuation and a comparable division between hand module and body-worn unit
- [Assistive robotics](../concepts/robotics/assistive-robotics.md)

## Mentioned in

- [Kottink et al. 2024, iHand trial](../sources/kottink-carbonhand-home-use-therapy-effect.md)
- [Bioservo manuals and product page](../sources/bioservo-carbonhand-manual-and-product-page.md)
- [Radder et al. 2016, ironHand feasibility](../sources/radder-ironhand-feasibility-assistive-function.md)
