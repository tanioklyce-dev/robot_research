---
title: MyoPro
type: entity
subtype: product
created: 2026-12-10
updated: 2026-12-10
sources: 3
tags: [myopro, myomo, powered-orthosis, exoskeleton, emg, wearable, assistive-device, hand-function, medical-device]
---

**MyoPro** — a powered arm brace from Myomo, Inc. (Boston) for people whose arm is weak or partly paralysed but still produces some muscle signal. It is the main commercial example of a rigid, EMG-controlled arm orthosis under [assistive robotics](../concepts/robotics/assistive-robotics.md), and a useful contrast to the soft [Carbonhand](carbonhand.md) glove.

## How it works

- **Sensing.** Dry electrodes on the skin over the biceps and triceps (for the elbow) and the forearm flexors and extensors (for the hand). The device only reads; it does not stimulate ([product pages](../sources/myomo-myopro-product-pages.md)).
- **Control.** Motor torque is proportional to the wearer's own muscle signal, so the wearer must start every movement ([Androwis et al.](../sources/androwis-myopro-sci-pilot-rct.md)). Users usually begin with one muscle per joint and later learn modes that use the opposing muscle ([Chang et al.](../sources/chang-myopro-3-month-home-use.md), Discussion).
- **Powered joints.** Elbow flexion and extension, and a grasp. The wrist is passive and set by hand. Nothing is powered at the shoulder ([product pages](../sources/myomo-myopro-product-pages.md)).
- **Grasp.** Three-jaw chuck: thumb against the index and middle fingers. The other two fingers are not driven ([product pages](../sources/myomo-myopro-product-pages.md)).
- **Structure.** A rigid, custom-made frame on the upper arm and forearm, carbon fibre on the current model. The frame itself steadies the arm, which the home study counts as part of the benefit ([Chang et al.](../sources/chang-myopro-3-month-home-use.md)).

## Figures

| | Value | Source |
|---|---|---|
| Elbow torque | about 7 N·m | [product pages](../sources/myomo-myopro-product-pages.md), [Androwis et al.](../sources/androwis-myopro-sci-pilot-rct.md) |
| Grasp torque | about 1.1 N·m (maker FAQ); 1 to 2.7 N·m (trial paper) | same |
| Pinch force | about 11 N for a 10 cm finger, by the maker's worked example | [product pages](../sources/myomo-myopro-product-pages.md) |
| Elbow range | 0° to 130° | [Androwis et al.](../sources/androwis-myopro-sci-pilot-rct.md) |
| Lift in elbow flexion | up to 8 lb (3.6 kg), cited from an earlier paper | [Androwis et al.](../sources/androwis-myopro-sci-pilot-rct.md) |
| Weight | 3 to 4 lb (1.4 to 1.8 kg), all on the arm | [product pages](../sources/myomo-myopro-product-pages.md) |
| Battery | "a full day of typical use"; no hours given | [product pages](../sources/myomo-myopro-product-pages.md) |
| Medicare fee (2024) | $33,481 without powered grasp, $65,872 with | Myomo press release, not captured; see [product pages](../sources/myomo-myopro-product-pages.md) |

> [!warning] Contradiction
> The maker's FAQ gives the grasp motor about 1.1 N·m. The Androwis trial paper gives 1 to 2.7 N·m for the fingers. They may describe different models; neither source says which.

**Models.** Motion W (powered elbow only) and Motion G (elbow plus grasp) are described by the maker as legacy; the current model is the MyoPro 2x ([product pages](../sources/myomo-myopro-product-pages.md)).

## Who can use it

- **Needs:** a detectable muscle signal in at least one muscle for each powered joint, enough passive range of motion, an arm within the size range, and the ability to learn the control.
- **Listed contraindications:** severe shoulder subluxation, pain on assisted movement, contractures, rigid spasticity, acute injury or skin problems, and cognitive limits on safe use.
- **Named diagnoses:** stroke, brachial plexus injury, brain injury, spinal cord injury, and unspecified neuromuscular or nerve conditions. No progressive muscle disease is named, and no study of one has been found.
- **Regulatory status:** described by the maker as an FDA-listed Class 2, 510(k)-exempt device for adolescents and adults.
- **Practical limits:** no water, no driving, worn over rather than under clothing, fitted by an orthotist.

All from the [product pages](../sources/myomo-myopro-product-pages.md).

## Evidence

- **With the device on.** In 18 chronic stroke survivors followed for three months at home, task steps were far more likely to be completed with the device than without, and faster. The study was funded and partly staffed by the maker, had no control group, and used tasks picked to suit the device ([Chang et al.](../sources/chang-myopro-3-month-home-use.md)).
- **As training.** In a ten-person randomised pilot in spinal cord injury, bare-hand grip force rose about 28% from baseline after six weeks of device-based therapy, but the difference from conventional therapy was not significant on the trained arm ([Androwis et al.](../sources/androwis-myopro-sci-pilot-rct.md)).
- **Not yet ingested.** A 34-person randomised trial in stroke (Page et al. 2020) found the device, therapy alone, and both combined gave the same gain of about 2 points on the Fugl-Meyer scale. A 2025 systematic review of ten studies (Richards et al.) concluded the device works as a compensatory tool after stroke and that results for restoring function are mixed. Both are known here only from their PubMed abstracts.

## Compared with Carbonhand

| | MyoPro | [Carbonhand](carbonhand.md) |
|---|---|---|
| Structure | rigid custom frame, elbow to fingers | soft glove with a waist unit |
| Trigger | muscle signal at the skin | fingertip pressure |
| Joints helped | elbow, three-finger grasp | finger closing on three fingers |
| Hand opening | powered | left to the wearer |
| Mass on the arm | 1.4 to 1.8 kg | glove and cable only; 700 g system total |
| Aimed at | an arm that barely moves | a hand that moves but grips weakly |
| Grip force | about 11 N pinch | up to 20 N per finger |

The two solve different problems. MyoPro moves a limb that cannot move itself and is weak as a gripper. Carbonhand adds force to a grip the wearer can already form.

## Open questions

- No independent bench measurement of grasp force or battery life.
- No study in any progressive muscle disease.
- The magnetic field of the motors near an implanted cardiac device is not addressed by the maker beyond one FAQ line about pacemakers.

## Related

- [Carbonhand](carbonhand.md)
- [RELab tenoexo](../sources/relab-ethz-tenoexo.md)
- [Assistive robotics](../concepts/robotics/assistive-robotics.md)

## Mentioned in

- [Myomo MyoPro product pages](../sources/myomo-myopro-product-pages.md)
- [Chang et al. 2023, 3-month home use](../sources/chang-myopro-3-month-home-use.md)
- [Androwis et al. 2025, spinal cord injury pilot](../sources/androwis-myopro-sci-pilot-rct.md)
