---
title: Humanoid platforms survey
type: synthesis
created: 2026-05-08
updated: 2026-11-22
tags: [humanoids, hardware, comparison, list, bipedal, education, research, figure-03, manufacturing, wheeled-base, walden-robotics, form-factor, agile-one-sn, reference-humanoid, unitree-h2, unitree-r1, atlas, tesla-optimus]
---

# Humanoid platforms survey

Companion to [Robot platforms — comparison](robot-platforms-comparison.md) focused specifically on **humanoids**. Drives 2026 industry attention disproportionate to academic ingest in this wiki — most humanoid work is closed-development (Tesla, Atlas) or vendor-published (Figure, 1X), so the academic + open-source bias of the rest of the wiki under-represents this category. This page is a **list-with-comparison** to anchor future ingests. Refreshed 2026-11-08.

> [!note] Coverage caveat
> Most entity pages referenced here are stubs filed from general knowledge. Exceptions with primary sources: [Agile ONE](../../entities/agile-one.md) and [EngineAI T800](../../entities/engineai-t800.md) (added 2026-07-16), **[Figure 03](../../entities/figure-03.md)**, which as of 2026-08-28 is backed by six Figure primaries (announcement, product page, battery, Helix 02, production ramp, BMW), and **[Agile ONE SN](../../entities/agile-one-sn.md)** (2026-10-22: Agile's release, Agile's product page and NVIDIA's release, which disagree on weight). [Fauna Sprout](../../entities/fauna-robotics.md) and [Galaxea R1](../../entities/galaxea-r1.md) take their specs from vendor pages. As of 2026-11-08, production [Atlas](../../sources/boston-dynamics-atlas-production-launch.md), [Unitree G1](../../sources/unitree-g1-product-page.md), [H2 and R1](../../sources/unitree-h2-r1-product-pages.md) and [1X NEO](../../sources/1x-neo-order-page.md) are also backed by vendor primaries. [Optimus](../../sources/tesla-q3-2026-optimus-report.md) rests on a secondary quoting Tesla. [Fourier GR-1](../../entities/fourier-gr-1.md), [Tien Kung](../../entities/tien-kung.md) and [Booster T1](../../entities/booster-t1.md) appear here only as **embodiments in papers**, so the wiki has no specs or prices for them. Treat the remaining specs as orientation, not citation. **[Walden](../../entities/walden-robotics.md)** is the opposite case — well-sourced reasoning, *zero* published specifications.

## At a glance

| Robot | Tier | Manufacturer | Height | Price (est.) | AI strategy |
|---|---|---|---|---|---|
| [Atlas](../../entities/atlas.md) (production) | Industrial, committed through 2026 | Boston Dynamics / Hyundai | **1.9 m / 90 kg**, 56 DoF | Unpublished; outside customers early 2027 | Proprietary BD stack; Google DeepMind deployment |
| [Tesla Optimus](../../entities/tesla-optimus.md) | Research (closed) | Tesla | ~1.73 m | No price; **production began at Fremont** (Q3 2026) | Vertically integrated, FSD-derived |
| **[Figure 03](../../entities/figure-03.md)** | Research (closed) → home | Figure AI | **~1.73 m** / 61 kg | Not for sale; 350+ built | **[Helix 02](../../entities/helix.md)** (in-house, 3-tier) |
| [Agile ONE](../../entities/agile-one.md) | Industrial | [Agile Robots](../../entities/agile-robots.md) (Munich) | 1.74 m | Unannounced (integrated-stack) | DeepMind partner; AgileCore |
| **[Agile ONE SN](../../entities/agile-one-sn.md)** | **Research (reference platform)** | [Agile Robots](../../entities/agile-robots.md) (Munich) | **1.40 m / 43 kg**, 71 DoF incl. 2×20-DoF tactile hands | Unannounced; available early 2027 | **NVIDIA GR00T 1.7 preconfigured**, Jetson Thor; NVIDIA's named reference humanoid |
| [Fauna Sprout Creator Edition](../../entities/fauna-robotics.md) | Research / developer | [Fauna Robotics](../../entities/fauna-robotics.md) (NYC) | 1.07 m / 22.7 kg, 29 DoF | "Request Robot"; about $50k by press reports; now an Amazon company | Jetson AGX Orin 64 GB; modular autonomy, whole-body teleop |
| [Fourier GR-1](../../entities/fourier-gr-1.md) | Research (GR00T eval platform) | Fourier Intelligence (Shanghai) | not documented here | not documented here | NVIDIA GEAR's main real-robot platform for [GR00T N1](../../sources/groot-n1-paper.md) and [DreamDojo](../../sources/dreamdojo-paper.md) |
| [Tien Kung](../../entities/tien-kung.md) | Research (dataset embodiment) | X-Humanoid (Beijing Innovation Center of Humanoid Robotics) | not documented here | not documented here | Dual dexterous hands; 15,187 [RoboMIND](../../entities/robomind.md) trajectories |
| [EngineAI T800](../../entities/engineai-t800.md) | Affordable / heavy-duty | [EngineAI](../../entities/engineai.md) (Shenzhen) | 1.73 m | ~PM01 sibling <$15k tier | Open; combat-league testbed |
| [1X NEO](../../entities/1x-neo.md) | Household (closed) | 1X Technologies | ~1.68 m / 30 kg | **$20,000 or $499/mo**; no confirmed delivery as of mid-October | Redwood AI, with scheduled remote experts |
| [Voxel Series-1](../../entities/tuesday-labs.md) | Household (concept prototype) | Tuesday Labs (NYC) | not published | Estimated $20,000; $200 reservation; deliveries expected 2028 or later | Not stated |
| [Apptronik Apollo](../../entities/apptronik-apollo.md) | Research / industrial | Apptronik | ~1.73 m | Industrial pilots | NVIDIA-aligned ([GR00T](../../entities/nvidia-groot.md)) |
| [Digit](../../entities/digit.md) | Industrial (deployed) | [Agility Robotics](../../entities/agility-robotics.md) (Nasdaq: AGLT) | ~1.75 m (v4); 1.81 m (Digit 5) | Digit 5: **$8,500/month** RaaS or ~$200,000 + $36,000/yr ([proxy](../../sources/agility-churchill-xi-proxy-prospectus-424b3.md)) | In-house: demonstration + RL |
| **[Walden](../../entities/walden-robotics.md)** (unnamed) | Industrial (deployed) | Walden Robotics (Cambridge MA) | **wheeled — no legs** | Selling; undisclosed | [LBMs](../../concepts/learning/large-behavior-models.md) + [Diffusion Policy](../../entities/diffusion-policy.md) |
| **[Phantom](../../entities/foundation-robotics.md)** | **Military / industrial** | Foundation Future Industries | 1.8 m / 80 kg / 29 DoF | Claimed production; ~$100k target | Hybrid IL + physics models; RL locomotion (vendor claim, no evaluation) |
| [Unitree H1](../../entities/unitree-h1.md) | Affordable research | Unitree Robotics | ~1.8 m | ~$90k starter | Open SDK, user-supplied AI |
| [Unitree H2](../../entities/unitree-h2.md) | Affordable full-size research | Unitree Robotics | 1.82 m / ~70 kg, 31 DoF | **$29,900** without SDK or hands; EDU by quote | Open SDK on EDU, user-supplied AI |
| [Unitree G1](../../entities/unitree-g1.md) | Affordable research / educational | Unitree Robotics | ~1.32 m | from $13.5K | Open SDK, user-supplied AI |
| [Unitree R1](../../entities/unitree-r1.md) | Low-cost educational / research | Unitree Robotics | 1.23 m / 27–29 kg, 20–26 DoF | **From $4,900**; EDU $10,500 | SDK on EDU only |
| [Booster T1](../../entities/booster-t1.md) | Affordable research | Booster Robotics (China) | not documented here | not documented here | Second validation robot (with G1) in NVIDIA's [WBC-AGILE](../../sources/wbc-agile-github.md) |
| [Galaxea R1 / R1 Pro](../../entities/galaxea-r1.md) | Research (wheeled humanoid) | Galaxea | 0–200 cm working height; 24 DoF; 5 kg payload | Not stated | [GR00T N1.6](../../sources/groot-n1_6.md) data embodiment; [Robostral Navigate](../../sources/robostral-navigate-paper.md) demo platform |
| [Galbot G1](../../entities/galbot.md) | Commercial (wheeled humanoid) | Galbot (China) | 1.73 m max / 92.5 kg, 21 DoF | Not published by vendor | Vendor AstraBrain stack; retail and warehouse deployment claims |
| [Reachy 2](../../entities/reachy.md) | Research (wheeled humanoid) | [Pollen Robotics](../../entities/pollen-robotics.md) (France) | torso on wheels | Higher tier | Open source, ROS 2, embodied-AI development |
| [NAO V6](../../entities/nao.md) | Educational | SoftBank / Aldebaran | ~58 cm | ~$8–15k | Choregraphe + Python/C++ |
| [TonyPi / TonyPi Pro](../../entities/tonypi.md) | Educational (hobby) | Hiwonder | small | $300–700 | Pre-loaded demos |

> [!warning] One row in that table does not belong in it on the same terms
> **[Phantom](../../entities/foundation-robotics.md)** is included because it is a real, actively-marketed humanoid with government contracts — but its published specifications **contradict themselves** (payload stated as both 40 kg and 20 kg on the same page), its actuator technology is described two incompatible ways by its own company, and its most-repeated corporate claim was denied outright by the company named in it. Treat its row as a record of what is *claimed*, not of what is *known*. Details on the [entity page](../../entities/foundation-robotics.md).

## By tier

### Closed-development research humanoids (Atlas, Optimus, Figure 03, 1X)
The **flagship-capability tier** — Atlas (parkour, dexterous manipulation), Tesla Optimus (vertical FSD-derived stack), [Figure 03](../../entities/figure-03.md) ([Helix 02](../../entities/helix.md)), 1X NEO (household, Redwood AI). All four are characterized by:

- **Vendor-only access.** No academic units sold; capability claims are vendor-published.
- **Industrial / commercial pilots first.** BMW (Figure), Mercedes-Benz (Apptronik), Hyundai factory (Atlas), Tesla factory (Optimus). Consumer comes later.
- **AI strategy varies wildly.** Tesla = vertical, Figure = in-house Helix VLA, 1X = in-house Redwood, Apptronik = NVIDIA GR00T partner.

**2026 status.** [Atlas](../../sources/boston-dynamics-atlas-production-launch.md) moved to a production version, with 2026 output committed to Hyundai and Google DeepMind and outside customers planned for early 2027. Tesla says [Optimus production](../../sources/tesla-q3-2026-optimus-report.md) has begun at Fremont, with no rate, count or price. NEO is on [pre-order](../../sources/1x-neo-order-page.md), with no customer delivery confirmed as of mid-October.

**Figure 03 is now the best-documented member of this tier** — not because Figure publishes results (it publishes none) but because it publishes *manufacturing*. See [Figure 03: the one closed humanoid with a paper trail](#figure-03-the-one-closed-humanoid-with-a-paper-trail) below.

### Industrial-deployed humanoids (Digit)
**[Digit](../../entities/digit.md)** is the outlier — Agility Robotics has Digit in **active commercial deployment at GXO Logistics and Amazon trials**, not just pilots. Narrow-task scope (warehouse package handling) is the price for getting to deployment first.

**Update 2026-11-22.** Agility [listed on Nasdaq](../../sources/agility-nasdaq-aglt-listing-press-release.md) on 2026-11-05, which puts numbers on "deployed": 65,000+ fleet hours in nearly three years, 100,000+ totes at the GXO site, and customers GXO, Schaeffler and Toyota Motor Manufacturing Canada (Amazon is not named). **Digit 5** widens the scope beyond totes (50 lb lifts, interchangeable end effectors, "cooperatively safe" operation) with general availability targeted for end of 2027 and more than $300M of conditional orders. Net sales were **$361K in the first nine months of 2026** ([S-1/A](../../sources/agility-robotics-s-1a-2026-11-16.md)). Digit 5 is 1.81 m and 129 kg with a 90-minute runtime. The most-deployed humanoid in this survey is still a pre-revenue business; its progress is tracked in the [industrial humanoid forecast](../society/industrial-humanoid-forecast-2026-2028.md). See [Agility Robotics](../../entities/agility-robotics.md).

### Affordable research humanoids (Unitree H1, H2, G1, R1, Booster T1)
The **price-floor tier**. [H1](../../entities/unitree-h1.md) at ~$90k and [G1](../../entities/unitree-g1.md) from $13.5K were the first humanoids cheap enough for individual research labs to acquire without specialized funding. [H2](../../entities/unitree-h2.md) ($29,900) and [R1](../../entities/unitree-r1.md) (from $4,900) extend the range in both directions. **Across the line, the listed price usually excludes secondary development**, so a lab should budget for the EDU quote ([G1](../../sources/unitree-g1-product-page.md), [H2 and R1](../../sources/unitree-h2-r1-product-pages.md)). Open SDKs, user-supplied AI. Rapid 2024–2026 academic adoption for locomotion / RL papers. [Booster T1](../../entities/booster-t1.md) is the only other robot in the wiki used as a whole-body-control benchmark next to the G1 ([WBC-AGILE](../../sources/wbc-agile-github.md)). Its price and specs are not documented here.

### Research reference and developer humanoids (Agile ONE SN, Fauna Sprout, Fourier GR-1, Tien Kung)

*Added 2026-10-23.*

These robots are sold or used as **platforms for building AI**, not as workers. They split into two groups.

- **Bought as a platform.** [Agile ONE SN](../../entities/agile-one-sn.md) (1.40 m, 43 kg, due early 2027) is the first humanoid that ships with **NVIDIA's [GR00T](../../entities/nvidia-groot.md) 1.7 and GR00T whole-body control as its factory configuration**, on a 128 GB [Jetson Thor](../../entities/jetson-thor.md) with 20-DoF tactile hands ([Agile release](../../sources/agile-robots-agile-one-sn-launch.md), [NVIDIA release](../../sources/nvidia-isaac-platform-gtc-berlin-2026.md)). It is the same size class as the G1, with a much richer hand and compute stack and no published price. [Fauna Sprout Creator Edition](../../entities/fauna-robotics.md) (1.07 m, 22.7 kg, Jetson AGX Orin) is the smaller US-built option, sold on request, at about $50,000 by press reports. Fauna [has joined Amazon](../../sources/fauna-robotics-sprout.md).
- **Known only as paper embodiments.** [Fourier GR-1](../../entities/fourier-gr-1.md) is NVIDIA GEAR's main real-robot humanoid ([GR00T N1](../../sources/groot-n1-paper.md), [DreamDojo](../../sources/dreamdojo-paper.md)). [Tien Kung](../../entities/tien-kung.md) supplies RoboMIND's dexterous-hand split. The wiki has results on both and specs for neither.

> [!note] What "reference humanoid" changes
> Until October 2026, using GR00T on a humanoid meant porting it yourself, usually to a G1. Agile ONE SN is the first vendor offer of **GR00T as the shipped default**. For a lab, that turns the choice of humanoid into a choice of AI stack. That matters less than it sounds until a price and a delivery date exist.

### Wheeled "humanoids" — the counterargument tier (Walden)

*Added 2026-08-28 from [IEEE Spectrum](../../sources/ieee-spectrum-walden-practical-humanoids.md).*

**[Walden Robotics](../../entities/walden-robotics.md)** — the [TRI](../../entities/tri.md) spinout led by **[Russ Tedrake](../../entities/russ-tedrake.md)**, launched July 2026 with $300M at a $1.1B valuation — builds a **humanoid torso with two arms and simple two-finger grippers on a large wheeled base**. It belongs in a humanoid survey precisely because it is the sharpest argument in this wiki that **the legs are the optional part**.

Tedrake's framing, and the reason it carries weight:

> *"It's ironic. **I thought about legs for 20 years; that's the class I teach at MIT.** There are many reasons to build a robot with legs. But the question is, **what's the addressable market? And what percentage of it is covered by a wheeled base?**"*

He taught legged locomotion at MIT, led Team MIT's biped in the DARPA Robotics Challenge, and wrote the canonical course. The argument **costs him something**, which is more than can be said for most form-factor advocacy.

**Three advantages, and the first is not mechanical:**

1. **Inherit the safety case.** *"Factories already have autonomous mobile [wheeled] robots. They already have safety cases built around AMRs. **You can piggyback on that.**"* This is regulatory arbitrage. A statically stable wheeled machine slots into paperwork factories already have; a legged humanoid needs a case nobody has written. That is **years of calendar time** no locomotion research buys.
2. **It cannot fall over.** Static stability bypasses "the safety challenges that are currently keeping legged humanoids physically separated from real humans."
3. **The base is a battery compartment.** Mass low in the base aids stability *and* "solves the problem of running out of power during the middle of the workday" — the constraint that gives [Figure 03](../../entities/figure-03.md) a 5-hour day on 2.3 kWh.

**And simple grippers over five-fingered hands**, on durability rather than capability: *"at the end of the week, the hands take a beating, so we built hands that can take that. **I have not seen a more dexterous hand that could have done the work our hand has done.**"*

> [!note] Figure vs Walden is a natural experiment, running with no readout
> Both are deployed in **automotive plants doing parts handling**. [Figure 03](../../entities/figure-03.md) argues at BMW that its sequencing task is *"structurally infeasible to solve with traditional, fixed automation or six-axis robotic arm"* ([F.03 at BMW](../../sources/figure-03-at-bmw.md)). Walden argues a wheeled base covers the addressable market and is deployed at a Toyota plant. **Neither publishes throughput, cycle time, or success rate**, so nothing adjudicates between them. Treat *"do factory tasks need legs?"* as genuinely open, with a well-argued case on each side and no data on either.
>
> The honest read of Figure's own BMW description: the **cart-pulling** is the one part of that workload that clearly wants a torso and body weight. The precise picking of thin-walled parts does not obviously want legs.

> [!note] Two opposite answers to the same regulatory problem
> [Figure](../../entities/figure.md) went to an OSHA NRTL to **create** a UL 2271 humanoid-battery standard because none existed ([F.03 battery](../../sources/figure-f03-battery.md)). Walden **inherits** the AMR safety case factories already run. Both are coherent strategies. Walden's is faster to deploy; Figure's is a moat if the standard it helped write becomes the standard everyone must meet. See [robot safety standards](../../concepts/robotics/robot-safety-standards.md).

> [!warning] Walden publishes no specifications whatsoever
> No height, weight, payload, reach, DOF, sensors, battery, runtime, compute, price — or even a robot name. Payload appears only as *"chonky design… meets the high-payload requirements."* Robot count and tasks are confidential. This page's table row is mostly blanks for that reason. **The thesis is the best-documented in the tier; the machine is the worst.**

> [!note] Category note — is this a humanoid?
> Under a strict bipedal definition, no. Under the definition the market actually uses — *human-height, two-armed, human-workspace-shaped, sold as general-purpose* — yes, and IEEE Spectrum files it under Humanoid Robots. It sits alongside [Stretch](../../entities/stretch.md) and the wheeled mobile-manipulator lineage in [Robot platforms — comparison](robot-platforms-comparison.md). Keeping it here is deliberate: a humanoid survey that excludes the strongest argument against humanoid legs is not a survey, it is a catalogue.

**The research-tier wheeled humanoids** follow the same design without Walden's industrial pitch. [Galaxea R1](../../entities/galaxea-r1.md) is a full-size dual-arm torso on a three-wheel chassis (24 DoF, up to 550 TOPS onboard) and appears in GR00T N1.6's pretraining mix ([user guide](../../sources/galaxea-r1-user-guide.md)). [Reachy 2](../../entities/reachy.md) is Pollen's open-source equivalent. Both are bought for manipulation research, which is where most of the wiki's evidence is. [Galbot G1](../../entities/galbot.md) is the commercial counterpart, sold into retail and instant-retail warehouses in China, with deployment figures that are [the vendor's own](../../sources/galbot-g1-product-page.md).

**A different route into homes.** [Tau Robotics](../../entities/tau-robotics.md) sells cleaning visits by human-piloted humanoids rather than selling the robot, and [says in its terms](../../sources/tau-robotics-service-site.md) that the robot is not autonomous.

### Educational humanoids (NAO, TonyPi, Pepper, Robotis OP3)
The **pedagogy tier**. [NAO](../../entities/nao.md) is the canonical platform since 2008. [TonyPi](../../entities/tonypi.md) occupies a much-cheaper-still hobbyist / classroom kit niche from [Hiwonder](../../entities/hiwonder.md) (same vendor as [ROSOrin Pro](../../entities/rosorin-pro.md)). Robotis OP3 / DARwIn-MINI (no entity pages here) and Pepper (no entity page) round out the niche.

## Figure 03: the one closed humanoid with a paper trail

*Added 2026-08-28 from six Figure primaries. Full detail: [Figure 03](../../entities/figure-03.md), [Helix](../../entities/helix.md), [BotQ](../../entities/botq.md).*

Figure 03 (announced 2025-10-09) matters to this survey for a reason that has nothing to do with its specs. Every other robot in the closed tier is a **capability** story told through videos. Figure 03 is the first one that is also a **manufacturing** story told through numbers — and manufacturing numbers are the ones that determine whether a humanoid tier exists at all in five years.

### Official specs

Figure publishes exactly six fields, on its [product page](../../sources/figure-03-product-page.md): **5'8" (~173 cm) · 61 kg · 20 kg payload · 5 h runtime · 1.2 m/s · electric.** Plus **2.3 kWh** battery from the [battery post](../../sources/figure-f03-battery.md). That is all. **No DOF. No onboard compute. No price.**

> [!warning] Three widely-circulated Figure 03 numbers have no primary behind them
> **168 cm** (Figure says 5'8" = 172.7 cm; 168 cm was *Figure 02's* number, apparently carried forward by copy-paste), **40 DOF** (absent from every Figure primary), and **4-hour runtime** (both Figure primaries say 5 h). Comparison tables across the web repeat all three. This is exactly the failure mode CLAUDE.md's primary-source rule exists for: a dozen sites agreeing is one source when they are all paraphrasing the same page.

> [!warning] Contradiction resolved — Figure 02's mass
> This wiki carried "~60 kg" for Figure 02. Figure 03 is 61 kg and **9% lighter than Figure 02**, implying Figure 02 was **~67 kg**. Corrected on [Figure](../../entities/figure.md).

### What actually changed from 02 → 03

Not strength, not height, not DOF. **Sensing and cost.**

| | Figure 02 | Figure 03 |
|---|---|---|
| Cameras | head + body RGB | **2× frame rate, ¼ latency, 60% wider FOV**, expanded DoF |
| In-hand sensing | none | **palm camera per hand** + **fingertip tactile at 3 g** |
| Fleet data | — | **10 Gbps mmWave offload** |
| Charging | wired | **2 kW inductive, coils in the feet** |
| Exterior | hard machined parts | **multi-density foam + washable soft textiles** |
| Primary process | **CNC machining** | **die-casting, injection moulding, stamping** |
| Battery | ~2.25 kWh (secondary) | **2.3 kWh**, structural, UN38.3, **−78% cost** |
| Mass | ~67 kg (implied) | **61 kg** |

### The three numbers worth carrying out of this

1. **1 robot per hour.** [BotQ](../../entities/botq.md) went from 1/day to 1/hour in under 120 days — 24× — and has delivered **350+ units** ([production ramp](../../sources/figure-ramping-03-production.md)). Nameplate is 12,000/year (~1.37/hour at 24/7), so Figure is now within its own order of magnitude. **No other humanoid maker in this survey has publicly claimed a comparable rate**, Unitree included.
2. **109,504 lines of C++, replaced.** [Helix 02](../../sources/figure-helix-02.md)'s **System 0** — a 10M-parameter policy at **1 kHz**, trained on 1,000+ h of retargeted human motion across 200k parallel sim environments — displaced Figure's hand-engineered whole-body controller outright. Algorithmically this is the standard motion-tracking recipe this wiki documents in [SONIC](../../sources/sonic-paper.md) and [BumbleBee](../../sources/bumblebee-experts-to-generalist-wbc.md); what is new is that it ships under a production VLA, over OTA, to a 350-unit fleet.
3. **80% first-pass yield.** Volunteered, not extracted. One robot in five fails end-of-line. Alongside burn-in testing and formal recall-campaign processes, this is the most credible signal in the tier that the fleet is real, precisely because it is unflattering.

### Where it sits against the tier

- **vs [1X NEO](../../entities/1x-neo.md)** — the closest competitor by intent. Both are household-aimed, closed-stack, aspirational-consumer. NEO takes pre-orders at ~$20k; Figure 03 is **not for sale at any price** while claiming home tasks "all autonomously" in the present tense on its product page. Neither has published a success rate.
- **vs [Tesla Optimus](../../entities/tesla-optimus.md)** — both vertically integrated; Tesla has the manufacturing pedigree, Figure has published manufacturing *numbers*. Figure's are checkable in kind; Tesla's are not stated.
- **vs [Apptronik Apollo](../../entities/apptronik-apollo.md) / [GR00T](../../entities/nvidia-groot.md)** — the open-ecosystem counterpoint. GR00T publishes benchmarks; Helix publishes videos. If you want a humanoid stack you can *evaluate*, that asymmetry decides it.
- **vs [Unitree G1](../../entities/unitree-g1.md)** — different universe. G1 starts at $13.5K and you can buy one; Figure 03 is a fleet you cannot access. For anyone in this wiki's actual position, G1 is a platform and Figure 03 is a **reference design to read**.

### What Figure 03 is useful *for*, here

Not as a purchase — it isn't one. As the tier's clearest worked example of three things:

- **Model → sensor → process co-design.** Palm cameras and 3 g tactile exist because Helix 02 needed those modalities; Figure says so outright. The die-cast structure exists because BotQ needed to stamp it. Requirements flow **model → hardware → factory**, which is the inverse of how most robotics programmes run.
- **Safety certification being *created*, not cited.** Figure worked with an OSHA NRTL to define a **UL 2271** humanoid-battery standard because none existed ([battery post](../../sources/figure-f03-battery.md)). Whoever gets there first shapes what "safe" means for every humanoid after. Worth watching from an [assistive-robotics](../../concepts/robotics/assistive-robotics.md) standpoint, where in-home certification is the gating problem.
- **A ~460 W whole-robot power budget** (2.3 kWh / 5 h) that must also cover onboard VLA inference — a constraint Figure never addresses and that anyone speccing onboard compute should hold next to the [Jetson module ladder](jetson-module-ladder-power-performance.md).

> [!warning] The asymmetry to keep in mind
> Figure's **hardware and manufacturing** disclosures are specific, unflattering where reality is unflattering, and externally checkable in kind. Its **AI** disclosures — the thing the company is valued at $39B on — contain **no success rate, no baseline, and no benchmark**, across Helix (Feb 2025), Helix 02 (Jan 2026) and [Index](../../entities/figure-index.md) (Aug 2026). Believe the factory; suspend judgement on the brain.

## Strategic patterns visible at this layer

### Three AI-strategy archetypes
1. **Vertical integration** (Tesla Optimus, Figure with Helix). Vendor controls hardware + AI; less dependence on outside infrastructure.
2. **Closed AI on partner hardware** (Boston Dynamics Atlas with proprietary stack, but increasingly NVIDIA-curious). Hardware-first lineage, AI follows.
3. **Open hardware + ecosystem AI** (Unitree H1/G1, Apptronik Apollo). Vendor sells hardware; AI ecosystem is open ([GR00T](../../entities/nvidia-groot.md), academic stacks, in-house dev).

### A fourth axis, visible only since 2026: design-for-manufacture
Added 2026-08-28. The archetypes above sort platforms by *AI strategy*; [Figure 03](../../entities/figure-03.md) makes clear there is an orthogonal axis that sorts them by **whether the robot was designed around a production process at all**. Figure 02 → 03 is an explicit move from CNC machining to die-casting/stamping/injection moulding, and [BotQ](../../entities/botq.md) is the first humanoid facility in this survey to publish yields, cycle time and unit counts. Unitree has volume and price but publishes no process detail; everyone else in the closed tier builds prototypes. **On current public evidence this is the widest moat in the humanoid tier, and it is not an AI moat.**

### A fifth axis: how the safety case gets solved
Added 2026-08-28. Every humanoid aimed at shared human space eventually hits the same wall — **there is no established safety regime for a 60+ kg machine that can fall on someone**. The wiki now has both available answers, taken by serious companies:

- **Inherit one** — [Walden](../../entities/walden-robotics.md) drops the legs, becomes statically stable, and piggybacks on the AMR safety cases factories already run. Fast, and it forecloses stairs.
- **Write one** — [Figure](../../entities/figure.md) worked with an OSHA NRTL to create a UL 2271 humanoid-battery standard because none existed. Slow, and it becomes a moat if it sticks.

Nobody in the affordable or educational tiers is doing either, which is worth noticing: **the safety-case problem is currently being solved only by companies selling into industry**, and it is the same problem that gates in-home deployment. See [robot safety standards](../../concepts/robotics/robot-safety-standards.md) and [assistive robotics](../../concepts/robotics/assistive-robotics.md).

### Geographic clustering
- **US / North America**: Atlas (US, Hyundai-owned), Tesla, Figure, Apptronik, Agility, **Walden (Cambridge MA, Toyota-backed)**, [Fauna](../../entities/fauna-robotics.md) (NYC), 1X (Norway-US dual).
- **China**: Unitree (H1, G1), [AGIBOT](../../entities/agibot.md) (humanoid line not separately filed), [Fourier](../../entities/fourier-gr-1.md) (GR-1, GR-2), LimX (CL-2), [Booster Robotics](../../entities/booster-t1.md) (T1), [EngineAI](../../entities/engineai.md) (T800), X-Humanoid ([Tien Kung](../../entities/tien-kung.md)), [Galaxea](../../entities/galaxea-r1.md) (R1), plus the automaker programmes ([XPENG](../../entities/xpeng-robotics.md) IRON, BYD, Chery; see the [industry map](../society/robot-ai-industry-map.md)) — collectively a **rapidly growing affordable-humanoid cluster**.
- **Europe**: Aldebaran/SoftBank NAO (France), [Pollen Robotics](../../entities/pollen-robotics.md) Reachy 2 (France), PAL Robotics (Spain), Engineered Arts (UK), **[Agile Robots](../../entities/agile-robots.md) (Germany)** — the DLR-spinout [Agile ONE](../../entities/agile-one.md) is the first serious *European industrial* humanoid entrant, betting on integration-into-a-stack rather than a standalone unit. In October 2026 it added a compact research sibling, [Agile ONE SN](../../entities/agile-one-sn.md), as **NVIDIA's reference humanoid**, so one European vendor now backs both the DeepMind and NVIDIA AI stacks ([launch](../../sources/agile-robots-agile-one-sn-launch.md)).
- **Japan**: AIST HRP series, Toyota T-HR3, Kawasaki Kaleido — historically strong but lower visibility in 2024–2026 vs the US-China dynamic.

### Price stratification (2026)
- **Not openly sold**: **Atlas** (committed through 2026, outside customers early 2027), Optimus, **Figure 03** (vendor doesn't sell — Figure has built 350+ and priced none).
- **Selling, price undisclosed**: **Walden** — has customers and a Toyota deployment, publishes no price. **Fauna Sprout** — vendor "Request Robot"; about $50k by press reports.
- **Announced, price undisclosed**: **[Agile ONE SN](../../entities/agile-one-sn.md)** — due early 2027. **Agile ONE** — series production from early 2026, no price.
- **$50k–$100k tier**: H1, Apollo (limited availability).
- **$25k–$50k tier**: H2 ($29,900, without SDK or hands).
- **$13k–$25k tier**: G1 ($13,500; Pro $21,500; EDU by quote), NEO ($20,000).
- **$4k–$11k tier**: R1 ($4,900–$10,500).
- **$8k–$15k tier**: NAO V6.
- **<$1k tier**: TonyPi (educational kit).

> [!note] Adjacent, not humanoid: wheeled "semi-humanoids" (added 2026-10-07)
> Launch press calls [Flourish 1](../../entities/flourish-1.md) ($3,555) a humanoid. It is a wheeled two-arm mobile manipulator, like [NORI A3](../../entities/nori-a3.md) ($1,688) and [Sourccey](../../entities/sourccey.md). They are left out of the tiers above. Counting them would put a **sub-$5k consumer home tier** under the G1, and that tier is getting crowded. [Zeroth M1](../../entities/zeroth-m1.md) ($2,499) is the nearest to a humanoid in it: a 49 cm, 20-DoF companion that can walk, though at 0.05 m/s, so its wheels do the real travelling. It has no published payload and no manipulation claims.

The May version of this page said there was no $25k–$50k tier. **H2 now sits in it**, though the EDU configuration a lab needs is quote-only. The market is still split between expensive enterprise machines and cheap research and educational ones.

> [!note] The internal-only tier is no longer synonymous with "prototype"
> Added 2026-08-28. Figure 03 sits in the unpriced tier while being manufactured at **one unit per hour** with an 80% first-pass yield. Unpriced now means *not yet sold*, not *not yet buildable* — a distinction that did not need making when this section was written.

## Why this is underrepresented in this wiki

The ingested literature skews toward **academic JEPA / VLA / world-model work** that uses tabletop arms (Franka) or wheeled mobile manipulators (Stretch), not humanoids. Humanoid VLAs ([GR00T](../../entities/nvidia-groot.md), Figure Helix) are mentioned but their **hardware-platform deployment papers** are not yet in the wiki. As humanoid VLA papers ingest (likely 2026 H2), this synthesis should grow into individual entity pages becoming substantive rather than stubs.

> [!note] Progress on that, 2026-08-28
> [Figure 03](../../entities/figure-03.md), [Helix](../../entities/helix.md) and [BotQ](../../entities/botq.md) are now substantive pages backed by six primaries — the first closed-tier platform here to stop being a stub. It also sharpens *why* this category resists ingest: there are no papers to ingest. The closed tier communicates through blog posts, and the useful ones turn out to be about **batteries and factories**, not models.

## What's still missing from this wiki

- **NEURA 4NE1** — [vendor page](https://neura-robotics.com/products/4ne1/) offers reservation only (180 cm, 80 kg, 10–20 kg payload). No entity page.
- **GigaAI SeeLight S1, Noetix Bumi, UBTech home humanoids** — reported in press, with no primary ingested. Treat as leads.
- **AGIBOT humanoid hardware** — [company](../../entities/agibot.md) is filed but the specific humanoid platforms (A2, X1, X2) aren't separate entities yet.
- **Specs for the paper-embodiment humanoids.** [Fourier GR-1](../../entities/fourier-gr-1.md), [Booster T1](../../entities/booster-t1.md) and [Tien Kung](../../entities/tien-kung.md) are filed, but only as robots that papers used. None has a vendor source. Fourier GR-2 is unfiled.
- **LimX CL-2 / CL-3** — affordable Chinese humanoids. ([EngineAI](../../entities/engineai.md) + its [T800](../../entities/engineai-t800.md) are now filed; SA01/SE01/PM01-front-flip still unfiled.)
- **Automaker humanoids** — XPENG IRON, BYD Xiao Di, Chery/AiMOGA Mornine. They are named in the [industry map](../society/robot-ai-industry-map.md) but have no entity pages.
- **Agile ONE SN price and weight** — the [weight contradiction](../../entities/agile-one-sn.md) (40 vs 43 kg) is unresolved.
- **PAL Robotics TIAGo / TALOS** — European research-tier.
- **Pepper** — SoftBank social-robot sibling of NAO.
- **Robotis OP3, DARwIn-MINI** — RoboCup-tier educational humanoids.
- **Sanctuary AI Phoenix** — Canadian humanoid with Carbon AI control.
- **Kawasaki Kaleido, Toyota T-HR3, HRP-5P** — Japanese research humanoids.

## Sources used in this synthesis

- Per-platform entity pages: [Walden Robotics](../../entities/walden-robotics.md), [Atlas](../../entities/atlas.md), [Tesla Optimus](../../entities/tesla-optimus.md), [Figure](../../entities/figure.md) / [Figure 03](../../entities/figure-03.md) / [Helix](../../entities/helix.md) / [BotQ](../../entities/botq.md), [1X NEO](../../entities/1x-neo.md), [Apptronik Apollo](../../entities/apptronik-apollo.md), [Digit](../../entities/digit.md), [Unitree H1](../../entities/unitree-h1.md), [Unitree G1](../../entities/unitree-g1.md), [NAO](../../entities/nao.md), [TonyPi](../../entities/tonypi.md), [Booster T1](../../entities/booster-t1.md), [Fourier GR-1](../../entities/fourier-gr-1.md), [Tien Kung](../../entities/tien-kung.md), [Fauna Robotics](../../entities/fauna-robotics.md), [Galaxea R1](../../entities/galaxea-r1.md), [Reachy 2](../../entities/reachy.md), [Zeroth M1](../../entities/zeroth-m1.md).
- **Added 2026-11-08:** [Atlas production launch](../../sources/boston-dynamics-atlas-production-launch.md) · [Tesla Q3 report](../../sources/tesla-q3-2026-optimus-report.md) · [Unitree H2 and R1](../../sources/unitree-h2-r1-product-pages.md) · [Unitree G1 and G1-D](../../sources/unitree-g1-product-page.md) · [1X NEO order page](../../sources/1x-neo-order-page.md).
- **Agile ONE SN (added 2026-10-22):** [Agile Robots launches Agile ONE SN](../../sources/agile-robots-agile-one-sn-launch.md) · [NVIDIA advances Isaac platform (GTC Berlin)](../../sources/nvidia-isaac-platform-gtc-berlin-2026.md).
- Adjacent ingested context: [GR00T](../../entities/nvidia-groot.md) (NVIDIA's VLA targeting humanoids), [AGIBOT](../../entities/agibot.md) (Chinese embodied-AI company with humanoid line), [substrate-convergence synthesis](../simulators/newton-openusd-substrate-convergence.md) (notes on closed industrial stacks).
- **Walden (added 2026-08-28):** [Walden Robotics Partners With Toyota on Practical Humanoids (IEEE Spectrum)](../../sources/ieee-spectrum-walden-practical-humanoids.md) · [Walden Robotics — Launch from Stealth](../../sources/walden-robotics-launch.md).
- **Figure primaries (added 2026-08-28):** [Introducing Figure 03](../../sources/figure-03-announcement.md) · [Figure 03 product page](../../sources/figure-03-product-page.md) · [F.03 Battery Development](../../sources/figure-f03-battery.md) · [Introducing Helix 02](../../sources/figure-helix-02.md) · [Ramping Figure 03 Production](../../sources/figure-ramping-03-production.md) · [F.03 Arrives at BMW](../../sources/figure-03-at-bmw.md).

## Related

- [Robot platforms — comparison](robot-platforms-comparison.md) — companion synthesis covering non-humanoid robots in the wiki.
- [Household robots compared](household-robots-comparison.md) — research and consumer evaluation of home robots, including NEO and G1.
- [index.md](../../index.md) — Robot platforms section.
