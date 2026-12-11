---
title: "Myomo MyoPro product pages (what it is, 2x daily wear, FDA listing, candidacy, FAQ)"
type: source
url: https://myomo.com/what-is-a-myopro-orthosis/
local_path: raw/2026-12-10-myomo-myopro-product-pages.md
sha256: 524275daacc9d21ebe7863763bbfb366a8f4855638e329b0a30a9422010d9910
author: "Myomo, Inc."
published: undated (pages refer to "coverage in 2026"; captured 2026-12-10)
ingested: 2026-12-10
venue: myomo.com (manufacturer website)
tags: [myopro, myomo, powered-orthosis, exoskeleton, emg, wearable, assistive-robotics, hand-function, medical-device]
---

# Myomo MyoPro product pages

## Summary

Five pages from the maker's website, captured on 2026-12-10, describing the [MyoPro](../entities/myopro.md): a custom-made powered brace for a weak or partly paralysed arm. Skin-surface sensors read the wearer's own muscle signals and motors at the elbow and hand move the limb in proportion. These pages are **marketing and regulatory text from the manufacturer**. They are the only source in the wiki for the device's torque figures, contraindications and model line, and they name no study on the main page. Independent and maker-funded trial evidence is on separate pages ([Chang et al.](chang-myopro-3-month-home-use.md), [Androwis et al.](androwis-myopro-sci-pilot-rct.md)).

Pages captured (each is a section of the raw file):

1. `what-is-a-myopro-orthosis/` (the page this ingest started from)
2. `users-and-caregivers/myopro-2x-daily-wear/`
3. `payer-resource-center/fda-registration-listing-ifu/`
4. `users-and-caregivers/myopro-bpi-sci-candidacy/`
5. `faqs/` (patient and clinician FAQ)

## Key claims

**How it works (page 1, "How does the MyoPro work?")**
- Reads myoelectric signals at the skin surface, with no implants, and drives small motors to move the limb as the user intends. The page states there is **no electrical stimulation**; the device only senses.
- The user's own muscle signal starts and controls every movement. The page's comparison is power steering for the arm.
- Origin: developed at MIT with Harvard Medical School; commercialised in 2006 as an elbow-wrist-hand orthosis (page 1, "History of Myoelectric Devices").
- The page claims it is the only wearable myoelectric device on the market for people who still have their arm and hand but cannot use them. No source is given for the claim.

**Hardware (page 5 FAQ; page 2)**
- **Models.** Motion W: powered elbow, passive positionable wrist. Motion G: powered elbow, passive positionable wrist, powered grasp. The FAQ calls both "legacy models" and names the MyoPro 2x as the newest.
- **Grasp.** A three-jaw-chuck pattern (thumb against index and middle finger). Only the first and second fingers are linked to the hand motor.
- **Elbow torque.** About 7 N·m.
- **Grasp torque.** About 1.1 N·m. The FAQ's worked example gives about **11 N (2.5 lb) of pinch force** at the fingertip for a 10 cm finger, and says the figure must be worked out per user.
- **Wrist and shoulder.** The wrist is not powered. Page 2 states the device "does not help at the shoulder."
- **Weight.** The 2x "typically weighs between 3 and 4 pounds" (1.4 to 1.8 kg), carried on the arm, with an optional shoulder harness (page 2).
- **Battery.** "Designed to last a full day of typical functional use"; overnight charging. No hours or capacity are given (page 2).
- **Build.** Custom fabricated for each user; the 2x has a carbon-fibre frame (pages 2 and 5). Sensors are dry, with no gel or adhesive (page 5).
- **Use limits.** Not to be submerged or worn in the shower; not recommended for driving; not typically worn under clothing; break-in sessions start at 30 to 45 minutes (page 2).
- **Warranty.** Hardware and electronics 3 years, battery 1 year, pads and straps 6 months (page 5).

**Regulatory (page 3)**
- Myomo describes the 2x as an FDA-listed **Class 2, 510(k)-exempt** device. The FDA database entry was not checked.
- Intended use: a compensatory device to increase the ability to do functional tasks with the affected limb.
- Indications: adolescents and adults with long-term muscle weakness or partial paralysis who meet size limits and show capacity to use it. The FAQ gives the adolescent threshold as age 12.

**Contraindications (page 3, repeated on page 5)**
- No usable muscle signal from at least one muscle group needed for the powered joint.
- Severe shoulder subluxation.
- Excessive pain in shoulder, arm or hand during assisted movement.
- Recovery from acute injury, infection or skin condition.
- Contractures that prevent functional movement.
- Rigid spasticity in the affected muscles.
- Arm size outside the build range.
- Cognitive or behavioural impairment that would prevent safe use.
- Any other medical issue that interferes with safe use.
- Page 2 adds unmanaged swelling that changes from day to day.

**Who it is aimed at (pages 1, 4, 5)**
- Named diagnoses: stroke, brachial plexus injury, traumatic brain injury, spinal cord injury, and "certain neuromuscular and nerve conditions."
- No page names muscular dystrophy or any progressive muscle disease, as a candidate or as an exclusion.
- A clinical evaluation decides whether there is enough muscle signal. No numeric threshold is published.

**Implanted cardiac devices (page 4 FAQ)**
- One FAQ answer says the device can be used with a pacemaker "in most cases" because it senses and does not send electricity into the body. This is an FAQ line, not part of the listed indications or contraindications. Nothing is said about the motors' magnetic fields or about implanted monitors.

**Cost and coverage (pages 4 and 5)**
- No price appears on any captured page. Page 4 says the device is eligible for coverage under Medicare Part B.
- Outside these pages, a Myomo press release of 2024-03-01 reported Medicare fee schedule amounts of **$33,480.90** (code L8701, Motion W) and **$65,871.74** (code L8702, Motion G), effective 2024-04-01, paid as a lump sum under the brace benefit ([press release](https://www.businesswire.com/news/home/20240301527787/en)). That release is not captured in `raw/` and the figures have not been checked against the CMS document or for later changes.

## What the pages do not give

- Grasp force, torque or battery figures for the 2x specifically. The torque figures come from FAQ answers that do not name a model.
- Any study by name on the main page. The evidence statement there is general.
- Noise level, charging time, sensor specification, or any control detail beyond "proportional to muscle signal."

## Inconsistencies

- Page 1 says the user controls "hand, wrist, elbow and arm"; the FAQ and page 2 make clear that only the elbow and the grasp are powered.
- The FAQ calls Motion W and Motion G legacy models, while the cost page (read but not captured) still describes coverage in terms of those two models.

## Entities

- [MyoPro](../entities/myopro.md)

## Concepts

- [Assistive robotics](../concepts/robotics/assistive-robotics.md)
