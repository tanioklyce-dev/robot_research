---
title: 1X NEO
type: entity
subtype: robot
created: 2026-05-08
updated: 2026-11-29
sources: 7
tags: [1x-neo, humanoid, bipedal, household, consumer, redwood-ai, norway]
---

**1X NEO** — consumer household humanoid from 1X Technologies (Halodi Robotics, Norway/US). Explicitly designed for home chores and domestic companionship. **NEO Beta** (2024); **NEO Gamma** (2025). **$20,000 or $499 a month, $200 refundable deposit** ([order page](../sources/1x-neo-order-page.md)). No customer delivery could be confirmed as of mid-October 2026; early owners are promised "basic autonomy."

## Specs ([1X NEO product page](../sources/1x-neo-product-page.md))
- Height: 5'6" (~168 cm); Weight: 66 lbs (~30 kg)
- Lift: 154 lbs (~70 kg); Carry: 55 lbs (~25 kg)
- Battery: 842 Wh, 4-hour runtime
- Speed: 1.4 m/s walking; up to 6.2 m/s running
- DOF: **22 hand joints per side**; 7 arm joints per side; spine + neck articulation
- Noise: **22 dB** (quieter than a refrigerator)
- Safety: HIC <250, no pinch points

## Capabilities
- Autonomous household tasks (dishes, laundry, cleaning)
- Voice interaction; mobile app control; VR remote piloting
- Self-charging; Bluetooth speaker
- "Visual and spatial awareness with memory" — personalized interactions

## AI stack
- **Redwood AI** — 1X's proprietary vision-language model
- Built-in LLM
- **Expert Mode**: 1X staff remotely supervise to teach new tasks; autonomy expands over time via updates

## Position vs other humanoids
| Dimension | 1X NEO | Figure / Atlas | Unitree G1 |
|---|---|---|---|
| Target | Consumer household | Industrial/research | Research/academic |
| Noise | 22 dB | Loud | Loud |
| Lift | 154 lbs | Higher | ~35 lbs |
| AI | Proprietary VLM (Redwood) | Helix VLA / unspecified | Unspecified |
| Price signal | $200 deposit | Not public | from $13.5K |

The **tendon-driven / soft-touch / quiet** design philosophy is a deliberate household-safety choice — traded payload and speed headroom for human-safe operation.

## Delivery status (checked 2026-11-29)

No customer delivery is confirmed. The [order page](../sources/1x-neo-order-page.md) still says *"US Deliveries start 2026"*, unchanged from the 2026-11-08 capture. Third-party trackers dated 2026-11-21 and 2026-11-25 found no verified delivery; one outlet reports shipments to early-access homes without naming a customer. With a month of 2026 left, the company's own date is at risk. Tracked as event B1 in the [home robot forecast](../syntheses/society/home-robot-forecast-2026-2028.md).

## Related
- 1X Technologies — manufacturer (Norway / US)
- [Figure](figure.md) / [Atlas](atlas.md) / [Tesla Optimus](tesla-optimus.md) — humanoid competitors
- [Humanoid platforms survey](../syntheses/platforms/humanoid-platforms-survey.md)
- [Flourish 1](flourish-1.md): a $3,555 wheeled counter-design. Its CEO says no remote operator runs it, against NEO's Expert Mode. [CNET](../sources/cnet-flourish-1.md) quotes NEO at **~$20,000 or $499/month**.

## Mentioned in
- [1X NEO order page](../sources/1x-neo-order-page.md) — price, delivery wording, Scheduled Expert Mode, 18 lb arm payload.
- [1X NEO product page](../sources/1x-neo-product-page.md)
- [TechCrunch — Hello Robot in homes](../sources/techcrunch-hello-robot-homes-2026.md) — as of 2026-06-04, 1X *"says that it sold out of the 10,000 Neos it plans to build this year, but as of yet, none have actually been delivered."*
- [CNET — Flourish 1](../sources/cnet-flourish-1.md): NEO priced at ~$20,000 or $499/month, and named with Weave as robots that *"employ teleoperators for tasks their robots can't complete."*
- [RoboJEPA paper](../sources/robojepa-scaling-robotic-latent-world-models-paper.md) — the 1X world-model dataset (23.5k episodes, humanoid) is in RoboJEPA's training mixture.
