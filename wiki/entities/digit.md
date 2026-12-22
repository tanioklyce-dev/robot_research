---
title: Digit
type: entity
subtype: robot
created: 2026-05-08
updated: 2026-12-22
sources: 10
tags: [digit, agility-robotics, humanoid, bipedal, logistics, gxo, amazon, functional-safety, nvidia-halos]
---

**Digit** — bipedal humanoid from [Agility Robotics](agility-robotics.md) (Oregon State spinout). First commercial humanoid in **fully-active commercial deployment** at scale: **GXO Logistics** (2024), **Amazon** warehouse trials (2024). Targets warehouse package handling specifically, not general-purpose tasks.

## Specs (Digit V4, 2024)
- ~1.75 m tall, ~65 kg.
- Bipedal with backward-bending knees (ostrich-like leg geometry — distinct from anthropomorphic humanoids).
- 16 DOF; two-arm + grasping.
- Battery + autonomous charging; designed for 24/7 warehouse operation.

## Digit 5 (2026)

Unveiled 2026-09-15. Figures are Agility's, from its [S-1/A](../sources/agility-robotics-s-1a-2026-11-16.md) and [listing release](../sources/agility-nasdaq-aglt-listing-press-release.md); none is independently measured.

| | Digit 5 | Digit v4 |
|---|---|---|
| Height / mass | 1.81 m / **129 kg** | ~1.75 m / ~65 kg (unsourced, above) |
| Lift | **50 lb** (22.7 kg) | 35 lb |
| Runtime / charge | **90 min / 9 min** (10:1) | **4 h** runtime, 2:1 run-to-charge |
| Build cost | ~$150,000 at launch (target $75,000 at 1,000 a year) | ~$125,000 |
| Actuators | proprietary cycloidal | — |
| Compute and safety | NVIDIA IGX Thor + [Halos](nvidia-halos.md) Core | — |

- **Twice the mass of v4**, if the older v4 figure is right. That is the cost of the payload and the battery, and it raises the stakes of working beside people.
- **Interchangeable end effectors**, to cover more than tote handling.
- **"Cooperatively safe"** is a design goal with a "purpose-built cooperative safety architecture." No certification is claimed; v4 has passed NRTL field evaluations. FORT Robotics is a partner under a non-binding MOU.
- **Policy stack:** in-house; learning from demonstration (teleoperation, motion capture, simulation) plus reinforcement learning. Teleoperation is available "when required"; no autonomy share is published.
- **Availability:** early access **H1 2027**, general availability targeted for **end of 2027**.
- **Price:** **$8,500 a month** rented, or about $200,000 to buy plus $36,000 a year ([proxy](../sources/agility-churchill-xi-proxy-prospectus-424b3.md)). The "$150,000" in press coverage is the build cost.
- **Endurance fell.** v4 ran four hours; Digit 5 runs 90 minutes and recharges in nine. The design traded runtime for payload and turnaround.
- **Orders:** 1,000 robots on a three-year RaaS contract worth about $300M at list price, conditional on milestones, from one related-party customer.
- DoF and hand design are not in the text read.

## Deployment record (to 2026-11)

"Nearly three years" in the field, **65,000+ operating hours**, **100,000+ totes** moved at GXO's Georgia site; operating at GXO, Schaeffler and Toyota Motor Manufacturing Canada ([listing release](../sources/agility-nasdaq-aglt-listing-press-release.md)). The [S-1/A](../sources/agility-robotics-s-1a-2026-11-16.md) adds Mercado Libre and says v4 is "deployed or committed for deployment across nine customer facilities"; it gives no robot count. The cumulative hours are equivalent to about 2.5 robots running continuously for three years, and the tote count to roughly 100–150 a day at one site. This is a real deployment record and a small one.

NVIDIA's GTC D.C. post names the Georgia site as **GXO's SPANX facility**, repeats "more than 100,000 totes moved" as GXO's report, and says Agility trains and validates Digit behaviours in Isaac Lab and Isaac Sim ([NVIDIA blog, GTC D.C. 2026](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). The tote figure is the same origin as the listing release, not a second one.

## Position vs other humanoids
- **Furthest along in commercial deployment.** GXO and Amazon trials are real production environments, not pilots — distinguishes Digit from research-tier or industrial-pilot-only humanoids.
- **Narrow task focus.** Package totes / shelf-stocking / sortation — explicitly *not* general-purpose. Different design philosophy than Atlas / Figure / Optimus, which target generalist behavior.
- **Non-anthropomorphic legs.** Reverse-knee geometry trades human-form-factor compatibility for energetic efficiency in walking — a deliberate engineering choice.

## Functional safety — inaugural NVIDIA Halos partner
Digit is the **inaugural humanoid partner** for **[NVIDIA Halos](nvidia-halos.md)** ([Halos for Robotics](../sources/nvidia-halos-robotics.md)): it ships with **Halos OS** and demonstrates the **Inside-Out** safety mode — onboard **IGX [Thor](jetson-thor.md) + Halos Core** managing the robot's immediate safety envelope. Notable that the wiki's furthest-deployed-at-scale humanoid is also the first to adopt a certified functional-safety stack — consistent with its warehouse-production focus.

As of 2026-12-01 NVIDIA says Agility "is also integrating Halos and IGX Thor into Digit 5's human-detection safety system," and that the IGX Thor SoC is certified for IEC 61508 conformity by TÜV Rheinland, SIL not stated ([NVIDIA blog, GTC D.C. 2026](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). That certifies the platform, not the robot; no Digit 5 certification is claimed anywhere in the wiki's sources.

## Related
- [Agility Robotics](agility-robotics.md) — manufacturer (Salem, Oregon); public since 2026-11-05 (Nasdaq: AGLT).
- [NVIDIA Halos](nvidia-halos.md) — functional-safety stack; Digit is its flagship Inside-Out humanoid.
- [Atlas](atlas.md) / [Figure](figure.md) — generalist-humanoid competitors.
- [Humanoid platforms survey](../syntheses/platforms/humanoid-platforms-survey.md) — landscape; Digit is the "deployed-at-scale" data point.

## Mentioned in
- [Robots take on the heavy lifting (NVIDIA blog, GTC D.C. 2026)](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) — the SPANX site name; Digit 5 human-detection safety on Halos and IGX Thor.
- [GXO and Apptronik letter of intent (2026-11-12)](../sources/gxo-apptronik-loi-1000-apollo.md) — GXO, where Digit operates, will also trial Apollo from 2027.
- [NVIDIA Halos for Robotics](../sources/nvidia-halos-robotics.md) — Digit as inaugural humanoid Halos partner (Inside-Out safety).
- [Agility begins trading on Nasdaq as AGLT](../sources/agility-nasdaq-aglt-listing-press-release.md) — the first Agility primary: Digit 5, the deployment record, the order backlog.
- [Agility / Churchill XI merger proxy](../sources/agility-churchill-xi-proxy-prospectus-424b3.md) — Digit 5 price and build cost, v4 runtime, the five-robot Amazon order.
- [Agility Form S-1/A](../sources/agility-robotics-s-1a-2026-11-16.md) — Digit 5 mass, runtime, policy stack, the order's terms.
- [Motley Fool on Agility's market debut](../sources/motley-fool-agility-aglt-debut.md) — reported unit price and deployment plan (secondary).

## Open questions / TBD
- **One primary ingested (2026-11-22), a press release.** The Digit 5 product page would anchor specs; the V4 specs above are still unsourced.
- ~~Amazon.~~ The proxy sizes the Amazon relationship at **five robots** (a 2024 order for $1,050,000). Amazon is an 8.55% shareholder and is not listed as a current customer. The lead paragraph's "Amazon warehouse trials" should be read at that scale.
- Digit's internal software stack — proprietary; minimal academic literature.
- Whether Digit's narrow-task model holds up vs generalist-humanoid pressure from Figure / Atlas / Optimus.
