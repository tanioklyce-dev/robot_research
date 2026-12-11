---
title: "Assisting hand function after spinal cord injury with a fabric-based soft robotic glove (Cappello et al.)"
type: source
url: https://doi.org/10.1186/s12984-018-0391-x
local_path: raw/2026-12-10-cappello-fabric-soft-robotic-glove-sci.md
sha256: 29644159da04815aa86022e516834a01be10e3c89e6ca9b14095a230409fa6ad
author: "Leonardo Cappello, Jan T. Meyer, Kevin C. Galloway, Jeffrey D. Peisner, Rachael Granberry, Diana A. Wagner, Sven Engelhardt, Sabrina Paganoni, Conor J. Walsh"
published: 2018-06-28
ingested: 2026-12-10
venue: Journal of NeuroEngineering and Rehabilitation
license: CC BY 4.0
tags: [grip-assist-gloves, soft-robotics, pneumatic-actuation, harvard-soft-robotic-glove, spinal-cord-injury, hand-function, assistive-robotics, wearable, with-device-performance]
---

# Assisting hand function after spinal cord injury with a fabric-based soft robotic glove

Read from the full text (PubMed Central capture; figures, references and the supplementary file not captured).

## Summary

A pilot study from the Harvard Biodesign Lab and Wyss Institute of the second-generation Harvard soft robotic glove: a 77 g textile glove whose fingers are opened and closed by inflatable fabric actuators, fed by air from a separate 5 kg control box. Nine people with cervical spinal cord injury did a standard hand function test once with the bare hand and then once **with the glove powered**. With the glove they scored 87% of the maximum against 54% without, and mean lift force rose from 1.76 N to 2.76 N. This is one of the few sources in the wiki that measures task performance and force with a powered glove on, which the [Carbonhand home trial](kottink-carbonhand-home-use-therapy-effect.md) did not. The important caveats: a researcher, not the wearer, pressed the buttons; the bare-hand test always came first; the wearer could not put the glove on alone; and the "portable" box sat on a table.

## Key claims

**The glove (Methods: "Fabric-based soft robotic glove")**
- Each finger actuator is three fabric layers with two airtight bladders. Inflating one bladder flexes the finger, the other extends it. The glove therefore assists **both closing and opening**.
- **Glove mass 77 g**, against 285 g for the group's earlier elastomer glove ([Polygerinos et al.](polygerinos-soft-robotic-glove-assistance-rehab.md)).
- Modular sizing: four base gloves, three actuator sizes, two finger-pocket widths. Silicone ripples on the palm for grip.
- **Grasp force 15 N**, measured earlier on a healthy user with relaxed muscles, glove pressurised to 172 kPa (25 psi), as the integral of contact pressure around a 76 mm cylinder. The authors put this at about 30% of a healthy adult's maximum pinch force.
- **Control box: 25 × 25 × 20 cm, 5 kg**, holding electronics, battery pack, electric air pump and seven solenoid valves for seven pneumatic channels. Meant to sit on a wheelchair or table. Battery capacity and runtime are not given.
- Two grasps: a three-point pinch (thumb, index, middle) and a palmar grasp (all fingers), chosen with a rotary switch. Buttons trigger closing, opening and venting.
- **In this study the box was operated by a researcher** after confirming each intended movement aloud with the participant.

**Participants (Methods: "Participants"; Table 1)**
- 9 people, 8 men and 1 woman, aged 20 to 68, injury level C4 to C7, 5 months to 50 years since injury. All used wheelchairs.

**Protocol (Methods: "Experimental conditions")**
- Toronto Rehabilitation Institute Hand Function Test (TRI-HFT): 19 objects scored 0 to 7 (maximum 133), then lift-force measurements with a dynamometer.
- Baseline (bare hand, no splints or gloves) always first, then the same test with the glove powered. No time limits. Participants could use the other hand to place objects.
- Scored from video by two raters.

**Results with and without the glove (Results; Fig. 3 and Fig. 4 captions)**

| Measure | Bare hand | Glove powered | Difference |
|---|---|---|---|
| Mean score per object (0 to 7) | 3.77 (median 4) | 6.11 (median 7) | +2.34 (95% CI 1.67 to 3.01), p < 3e-11 |
| Share of maximum score | 53.88 ± 24.20% | 87.30 ± 11.82% | +33.42 ± 15.43 points |
| Lift force, mean | 1.76 ± 4.32 N (median 0.68 N) | 2.76 ± 5.18 N (median 2.03 N) | +1.00 N, p < 2e-5 |

- Improvement by subtest, as a share of the 7-point maximum: palmar grasp 32.06%, pinch 28.25%, wooden blocks 37.04% (Fig. 3i caption).
- Per person the improvement ranged from 12.38% to 55.13% (Fig. 4b caption). The two with the lowest baselines (injury at C4 to C5) gained over 50%; the two with the best baselines gained least (Discussion).
- **In two participants lift force fell with the glove.** The authors suggest stiff muscles and a strong passive tenodesis grip that the glove worked against (Discussion).
- Pinch was the weak point: the glove did poorly with a bag of golf balls and a pencil, because "a powerful contact between the thumb and index finger is challenging" (Discussion).
- By the authors' estimate from a published object list, the glove lets an average impaired user lift about 59% of everyday objects, 11 percentage points more than without, and would give a user with no hand function about 33% (Discussion).

**User feedback (Discussion; no structured questionnaire)**
- No discomfort reported. All said they would benefit from daily use.
- Most wanted a lighter, smaller box; some found the pump too noisy.
- **Participants could not put the glove on by themselves.**

## Limitations

Stated by the authors (Discussion): voluntary control was deliberately left out; no usability or comfort questionnaire; no long-term or home testing; pinch needs redesign; box size and noise; donning.

Visible but not stressed:
- **Fixed order.** Baseline always preceded the assisted run, so practice on the test counts toward the glove. The authors mention rest breaks for fatigue but not this.
- **Not the wearer's own control.** A researcher timed every open and close. The result is an upper bound on what the hardware can do, not what a user would achieve with a self-operated trigger.
- **Raters could see the glove** on video; no blinding is possible or claimed.
- **"Fully portable" is a stretch.** The text calls the system "fully portable" (Discussion, Conclusions), yet the box weighs 5 kg, stood on a table, and participants asked for something smaller.
- The lift-force gain of 1.00 N is small in absolute terms, the lift-force part of the test is not validated (Methods), and the standard deviations are larger than the means.
- Nine untrained participants, one session each.

Internal inconsistencies:
- Palmar-grasp objects are 1, 3, 5, 7, 9 and pinch objects 2, 4, 6, 8, 10 in the Methods, but 1, 3, 5, 7, 10 and 2, 4, 6, 8, 9 in the Results and figure captions.
- The subgroup comparison is printed as "G1-G2 ... G2-G3 ... G2-G3", the last presumably meant as G1-G3.
- The text says the "difference between the baseline and assisted condition remains constant" across subtests, while the caption gives 32%, 28% and 37%.

## Funding and conflicts

US National Science Foundation (grants 1454472 and 1317744), the Wyss Institute for Biologically Inspired Engineering, and the Harvard John A. Paulson School of Engineering and Applied Sciences. The authors declare no competing interests. No commercial partner is named.

## What it does not show

- Performance when the wearer controls the glove.
- Battery life, price, durability or washing.
- Anything outside spinal cord injury. No participant had a muscle or nerve disease.
- Whether people would use it at home; this is a research prototype, not a product.
- Grip force in the sense of a hand dynamometer. The 15 N figure is a contact-pressure integral on a healthy passive hand, and the with-glove measure in participants is lift force.

## Entities

- Harvard soft robotic glove (Harvard Biodesign Lab, Wyss Institute; Conor J. Walsh). No entity page.
- Compared in the wiki with [Carbonhand](../entities/carbonhand.md) and [MyoPro](../entities/myopro.md).

## Concepts

- Grip-assist gloves (no concept page): pneumatic textile actuation, assisting both opening and closing, off-hand actuation unit.
- [Assistive robotics](../concepts/robotics/assistive-robotics.md)
