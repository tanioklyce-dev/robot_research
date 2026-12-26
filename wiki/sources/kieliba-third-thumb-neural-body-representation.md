---
title: "Robotic hand augmentation drives changes in neural body representation (Kieliba et al. 2021)"
type: source
url: https://doi.org/10.1126/scirobotics.abd7935
drift_check: "journal article with a DOI; capture is text extracted from the PMC manuscript XML (PMC7612043)"
local_path: raw/2026-12-25-kieliba-third-thumb-neural-body-representation.md
sha256: 2459863880edf9425fd59d6a8a32bcc6828ce4eeceb8418491e0ac4109bb6a07
author: "Paulina Kieliba, Danielle Clode, Roni O. Maimon-Mor, Tamar R. Makin"
published: 2021-05-19
ingested: 2026-12-25
venue: "Science Robotics 6(54), eabd7935"
license: "Author manuscript, available for text mining; not openly licensed"
tags: [third-thumb, supernumerary-robotic-finger, motor-augmentation, wearable, toe-control, neuroplasticity, embodiment, fmri, user-study]
---

# Robotic hand augmentation drives changes in neural body representation

> [!note] Local-only file
> The author manuscript is not openly licensed, so the text capture is not committed to this repository. On a clone, `check_source_drift.py` reports its `local_path` as unresolved, which is expected.

Read in full from the author manuscript on PubMed Central. Figures, films and supplementary materials were not viewed.

## Summary

Healthy young adults trained with the [Third Thumb](../entities/third-thumb.md) for five days, in the lab and in daily life, against a control group wearing a thumb that did not move. Users learned to coordinate it with their hand, even blindfolded or while doing arithmetic. Brain scans taken **without the device on** then showed the fingers of that hand represented less distinctly than before. The authors could not say whether that change is helpful, harmful or neither.

## Key claims

**Device (Results, "The Third Thumb")**
- 3D-printed; two motors on a wrist strap drive flexion/extension and adduction/abduction. Battery pack on the upper arm, more batteries at each ankle, pressure sensors under both big toes, wireless link.
- Movement is proportional to toe pressure. It works sitting or standing, "**but not while walking**".

**Study**
- 36 right-handed people aged 18 to 35 with no known motor disorder; 20 users and 11 controls remained after dropouts and one exclusion.
- Logged use averaged 2.95 hours a day, of which 1.37 hours was active movement.

**Learning**
- All training tasks improved, as did touching the Third Thumb to each fingertip, with vision and blindfolded. A simultaneous arithmetic task did not measurably reduce performance.
- **On most training tasks the users did worse than controls using only their own five fingers.** The exception was "shared supervision", where the extra thumb holds something so the fingers are free. The authors conclude that "extensive, long-term practice is needed in order to functionally benefit".
- Users reported a stronger sense of controlling the device than controls did (p = 0.009). The difference in feeling that it belonged to them was not significant (p = 0.057).

**The natural hand**
- Fingers moved less as a unit in users than in controls while the device was in use.
- After training, the brain activity patterns for the fingers of the augmented hand were closer together (p = 0.03), and not for the other hand. The direct comparison between users and controls was **not significant** (p = 0.16), which the authors attribute to low statistical power.
- In 12 users scanned again 7 to 10 days later the change appeared at least partly reversed, though the follow-up did not differ significantly from the post-training scan either.

## Limits

- Young, healthy, right-handed participants; none with a hand impairment.
- Five days of use. No grip force, payload or weight is given.
- The device's designer is an author. The authors declare no competing interests.

## Entities mentioned

- [Third Thumb](../entities/third-thumb.md)

## Concepts touched

- [Assistive robotics](../concepts/robotics/assistive-robotics.md)

## Open questions

- Does months of use produce lasting change in how the natural hand is controlled?
- Would the "shared supervision" advantage carry over to someone who cannot hold and manipulate at once?
