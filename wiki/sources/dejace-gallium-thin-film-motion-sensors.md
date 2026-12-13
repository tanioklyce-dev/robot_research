---
title: "Gallium-based thin films for wearable human motion sensors (Dejace et al.)"
type: source
url: https://doi.org/10.1002/aisy.201900079
fetch_url: https://infoscience.epfl.ch/record/270392/files/Dejace_et_al-2019-Advanced_Intelligent_Systems.pdf
local_path: raw/2026-12-13-dejace-gallium-thin-films-human-motion-sensors.pdf
sha256: aa52b69819687959cfc6f447bc616c7be8980999a6e489cb5d4fdf443a02be9f
author: "Laurent Dejace, Nathan Laubeuf, Ivan Furfaro, Stéphanie P. Lacour"
published: 2019-09-10
ingested: 2026-12-13
venue: "Advanced Intelligent Systems 1(5), 1900079 (2019)"
license: "CC BY 4.0"
tags: [soft-sensors, strain-sensor, liquid-metal, gallium, hand-tracking, wearable, stretchable-electronics, epfl]
---

# Gallium-based thin films for wearable human motion sensors

Read from the **full text** of the published article (8 pages, open access, EPFL repository copy). The Supporting Information and videos were not read.

## Summary

A way to make stretchable wiring and strain sensors from gallium, a liquid metal, with consistent properties across a whole wafer. Gallium normally beads up on silicone. The authors mould microscopic pillars into the silicone and coat them with gold, so evaporated gallium fills the gaps as a smooth film about 1.5 μm thick. The film is cut into long winding tracks whose resistance rises as they stretch. Stuck over finger joints and read by a wireless wristband, the sensors tracked one person's hand closely enough to drive a virtual hand. The contribution is the manufacturing process; the hand tracking is a demonstration.

## Key claims

**The film (pp. 1-3)**
- Silicone (PDMS) with a hexagonal grid of 1.5 μm pillars, 40 nm of sputtered gold, then evaporated gallium. Smooth filling occurs when tan θ < h/L (contact angle θ = 23°, pillar height h, channel width L; Eq. 1). Channel width 2 μm was chosen.
- Smallest feature 10 μm; area limited by the 10 cm wafer. Surface roughness 16.9 nm RMS.
- **Repeatability:** 188.8 ± 18.3 Ω across 41 patterns on one wafer, yield 97.5% (one defect; Fig. 1d).

**Electrical behaviour under stretch (pp. 3-5; Fig. 3)**
- Works reversibly to 50% strain. Conducts up to **170% strain**, where the silicone itself tears.
- **Gauge factor 0.87** for 100 μm tracks, which is low, so a long meander is needed for a usable signal.
- **100,000 cycles to 50% strain** survived, after an initial fall in resistance.
- Properties stable over 14 days of storage.

**The finger sensor (pp. 4-6; Fig. 4)**
- Twenty parallel tracks, each 100 μm wide and 15 mm long; the whole sensor is about 100 μm thick. Placed over knuckle (MCP) and middle (PIP) joints with medical tape.
- Sensitivity 7 Ω per degree on a 1,250 Ω baseline; linear (R² > 0.99); delay under 20 ms; temperature sensitivity 1.34 Ω/°C.
- **Against camera motion capture: deviations of 2°, 10°, 11° and 11°** at calibration angles of 60°, 75°, 90° and 105°.
- **Repeatability between calibrations before and after a session: 2.4°, 2.6°, 6.6°, 2.3° and 5.1°** at 0°, 60°, 75°, 90° and 105°, averaged over joints. Baseline drift under 2%.
- Calibration bends each joint on blocks of known angle; the block angle itself differed from a goniometer by 10%.
- Read at 44 Hz over Bluetooth Low Energy from a wristband. The sensors are still wired to it.

## Limitations

- **One volunteer** (Experimental Section). No impaired hands, no long wear, no sweat or washing test.
- Repeatability is better than accuracy. The 2 to 7° figures compare the sensor with itself; against cameras the error reached 11°.
- The paper is inconsistent on sensor count: the text says **five** sensors on the hand, while Fig. 4f and 4g report **nine** finger joints.
- Bending only. Spreading the fingers is left to future work, as is removing the wires (p. 6).
- By the wiki's arithmetic, 1.34 Ω/°C against 7 Ω per degree of bend means a 5 °C skin temperature change reads as about 1° of bending.
- It senses joint angle, not contact or grip force.

## Entities mentioned

- Laboratory for Soft Bioelectronic Interfaces, EPFL (Lacour). No entity page. The same lab co-authored the [tenoexo sensor glove](hennig-sensor-glove-grasp-intention.md) and the [sensorised soft actuator](robertson-bimodal-vspa-liquid-metal-skin.md).

## Concepts touched

- [Tactile sensing](../concepts/robotics/tactile-sensing.md): a neighbouring family, soft strain sensors.
- [Assistive robotics](../concepts/robotics/assistive-robotics.md): thin hand sensing for worn devices. The paper names rehabilitation, health monitoring, gaming, human-machine interfaces and soft robotics as uses; it tests only virtual-reality hand tracking.

## Open questions

- How does accuracy hold over hours of wear, and after taking the sensors off and on?
- Can calibration be skipped or shortened for someone who cannot bend fingers onto the blocks?
- What does a sensor cost, given a cleanroom process and gold?
