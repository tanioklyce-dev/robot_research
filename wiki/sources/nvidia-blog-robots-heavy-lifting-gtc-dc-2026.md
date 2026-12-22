---
title: "From Factory Floors to Farm Fields, Robots Take On the Heavy Lifting With NVIDIA Technologies (NVIDIA blog, GTC Washington D.C. 2026)"
type: source
url: https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/
fetch_url: https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/
local_path: raw/2026-12-22-nvidia-blog-robots-heavy-lifting-gtc-dc.md
sha256: a0f3f0b970a49388c303c982e8580d8315be2855cd1f8183fa1ef8b522009262
author: Deepu Talla (NVIDIA)
published: 2026-12-01
ingested: 2026-12-22
venue: NVIDIA Blog (GTC Washington, D.C. 2026 news)
format: "vendor partner round-up post, GTC Washington D.C. 2026. Text captured via curl with article extraction; images not captured (credit lines kept)."
tags: [nvidia, gtc-dc-2026, nvidia-halos, igx-thor, iec-61508, tuv-rheinland, functional-safety, jetson-thor, alpamayo, isaac-lab, isaac-sim, newton, cosmos, groot, openshell, holoscan, agility-robotics, digit, boston-dynamics, figure, lg-cloid, skild-ai, agriculture, construction, healthcare, partner-roundup, vendor-source]
---

# From Factory Floors to Farm Fields, Robots Take On the Heavy Lifting With NVIDIA Technologies

> [!note] Vendor source
> A partner round-up written by NVIDIA's robotics lead for its GTC Washington, D.C. event. Every customer outcome below is NVIDIA's account of what a partner does or "reports"; none is backed by a figure, paper or partner document in the post. The only new claim about NVIDIA's own product is the IGX Thor certification, and it should be checked against a TÜV Rheinland certificate before anything relies on it.

## Summary

The post presents NVIDIA's "open robotics platform" (Isaac Lab, Isaac Sim, Newton, Cosmos, GR00T, Jetson, Omniverse, Holoscan, Alpamayo 2 Edge) through some twenty partner uses in manufacturing and logistics, agriculture, construction and healthcare, framed around American workers and safety. It opens with [NVIDIA Halos](../entities/nvidia-halos.md), which it calls "the only full-stack safety platform for physical AI", and with one new product claim: the **IGX Thor system-on-a-chip "has been certified for IEC 61508 conformity by TÜV Rheinland."** Most partner items are one-sentence descriptions of which NVIDIA component a company uses. A few carry a number or a deployment claim: GXO's 100,000+ totes moved with [Digit](../entities/digit.md), Carbon Robotics' 10,000 weeds a minute and "up to 80%" cost reduction, Burro's 800+ robots in 17 countries, Bedrock Robotics' autonomous excavators on live jobsites, LG's [CLOiD](../entities/lg-cloid.md) in a factory, and XRlabs' first-in-human neurosurgery use.

## Key claims

All claims below are NVIDIA's, made in this post; "reports" marks where the post attributes a figure to the partner.

### Safety platform
- Halos is "the only full-stack safety platform for physical AI", combining IGX Thor "with safety software and system inspection for third-party certification."
- "The NVIDIA IGX Thor system-on-a-chip has been certified for IEC 61508 conformity by TÜV Rheinland." The post gives **no SIL level, certificate number, scope or date** for this.

### Manufacturing, logistics and industrial
- **Agility**: trains and validates [Digit](../entities/digit.md) behaviours in [Isaac Lab](../entities/nvidia-isaac-lab.md) and [Isaac Sim](../entities/nvidia-isaac-sim.md); deployments include material handling at Schaeffler's South Carolina plant and "GXO's SPANX facility in Georgia, where GXO reports more than 100,000 totes moved." Agility "is also integrating Halos and IGX Thor into Digit 5's human-detection safety system."
- **[Boston Dynamics](../entities/boston-dynamics.md)** "has integrated Halos into its robots to support warehouse operations." No robot is named.
- **[Figure](../entities/figure.md)** uses NVIDIA accelerated computing and "has active deployments across enterprise customers in the U.S. and is advancing robotics for the home." No customers or counts.
- **GrayMatter Robotics** has integrated Isaac Sim, Isaac Lab and [Newton](../entities/newton-physics-engine.md) into its "Factory SuperIntelligence" platform: surface finishing at Performance Composites; sandblasting, grinding and coating for HII's High-Yield Production Robotics shipbuilding programme.
- **LG Electronics** "deployed its humanoid CLOiD, built on the NVIDIA Isaac GR00T open model, for handling and assembling parts at its Tennessee washing-machine factory."
- **[Skild AI](../entities/skild-ai.md)** uses Isaac Lab and [Cosmos](../entities/nvidia-cosmos.md) to train "a single robot brain" across arms, quadrupeds and humanoids, and Isaac Lab with Newton for "precision tasks such as GPU rack assembly."
- **Windmill AI** uses "the NVIDIA Alpamayo 2 Edge open model" to help quadrupeds navigate construction sites, data centres and utilities.
- **SafeWorld** uses Isaac Sim and Isaac Lab "to scale robotics testing and public benchmarking," and is "integrating its safety harness with [OpenShell](../entities/nvidia-openshell.md) to evaluate risks in simulation and control AI agents' file and network access."

### Agriculture
- **Carbon Robotics** uses NVIDIA GPUs to "identify and laser-target 10,000 weeds per minute without herbicides, reporting weed-control cost reductions of up to 80%."
- **Aigen** runs its solar-powered Element weeding robots on [Jetson Orin NX](../entities/jetson-orin-nx.md); its "Alchemy" world model combines Aigen's field data with Cosmos to generate training data.
- **Bonsai Robotics** uses Cosmos in "Bonsai World", a simulation application, to prepare autonomous farm equipment for unfamiliar terrain.
- **Burro** uses Isaac Sim with real-world data "from more than 800 autonomous robots deployed across 17 countries."

### Construction
- **Caterpillar** "is adopting NVIDIA [Jetson Thor](../entities/jetson-thor.md) for operator assistance and construction-equipment autonomy" and uses [Alpamayo](../entities/alpamayo.md) 2 Edge to develop autonomous tasks across its fleet; Omniverse libraries for factory layout simulation.
- **Bedrock Robotics** runs ML models on Jetson and "reports industry-first fully autonomous excavator deployments on live commercial jobsites, including in Nevada and Texas" for Sundt Construction and Zachry Construction Corporation.

### Healthcare
- **Rovex** uses [Jetson AGX Orin](../entities/jetson-agx-orin.md) in robots that attach to hospital stretchers, and Isaac Sim for synthetic data and hospital scenario tests.
- **XRlabs** uses [Holoscan](../entities/nvidia-holoscan.md) and IGX Thor to combine scope video, navigation and imaging on existing surgical equipment with hands-free scope control; "its first-in-human use in cranial neurosurgery at Lenox Hill Hospital demonstrated instrument tracking, exoscope movement and patient-anatomy overlays."

## Reading it critically

- **The certification is the one claim worth chasing, and the post under-specifies it.** The wiki's earlier sources call the IGX Thor Functional Safety Island "SIL 3-capable" ([Halos blog](nvidia-halos-robotics-blog.md)). "Certified for IEC 61508 conformity" says a notified body has now assessed the SoC, but not to which SIL, for which part of the chip, or whether it covers the FSI only. A platform certificate is also not a robot certificate: Agility's [S-1/A](agility-robotics-s-1a-2026-11-16.md) still claims no Digit 5 certification.
- **"The only full-stack safety platform"** is a positioning claim with no comparison given.
- **Nearly every number is a partner's own** ("reports"), relayed by a supplier: 100,000+ totes, 10,000 weeds/minute, "up to 80%", 800+ robots in 17 countries. The tote figure matches Agility's own [listing release](agility-nasdaq-aglt-listing-press-release.md), so it is one origin, not two.
- **"Uses" is doing a lot of work.** Most items say only that a component is used, not for what share of the work or with what result.
- **CLOiD changes category here, and LG's own words narrow it.** The wiki knew CLOiD as a wheeled two-arm home robot ([LG press release](lg-cloid-ces-2026.md)); this post calls it a humanoid deployed in a factory. *Resolved 2026-12-22 from LG primaries*: the factory robot is the "wheel-based" CLOiD sent to the Tennessee line "for validation" ([LG Corp., 2026-08-14](lg-nvidia-mou-bipedal-humanoid-groot.md)), and LG calls what happened there an "initial proof of concept" with a VLA built on GR00T 1.7 ([LG, 2026-12-14](lg-ul-3115-certification-vla.md)). NVIDIA's "deployed … for handling and assembling parts" overstates that. See [LG CLOiD](../entities/lg-cloid.md).
- **Alpamayo now spans robots.** The wiki has Alpamayo as an autonomous-vehicle VLA family; here "Alpamayo 2 Edge" is the navigation model for quadrupeds (Windmill AI) and for construction equipment (Caterpillar).

## Entities mentioned
- [NVIDIA](../entities/nvidia.md) · [NVIDIA Halos](../entities/nvidia-halos.md) · [Jetson Thor](../entities/jetson-thor.md) (IGX Thor) · [Jetson Orin NX](../entities/jetson-orin-nx.md) · [Jetson AGX Orin](../entities/jetson-agx-orin.md) · [NVIDIA Holoscan](../entities/nvidia-holoscan.md) · [NVIDIA OpenShell](../entities/nvidia-openshell.md) · [NVIDIA Alpamayo](../entities/alpamayo.md) · [NVIDIA Cosmos](../entities/nvidia-cosmos.md) · [NVIDIA GR00T](../entities/nvidia-groot.md) · [NVIDIA Isaac Lab](../entities/nvidia-isaac-lab.md) · [NVIDIA Isaac Sim](../entities/nvidia-isaac-sim.md) · [Newton](../entities/newton-physics-engine.md)
- Robots and companies with pages: [Agility Robotics](../entities/agility-robotics.md) / [Digit](../entities/digit.md) · [Boston Dynamics](../entities/boston-dynamics.md) · [Figure](../entities/figure.md) · [LG CLOiD](../entities/lg-cloid.md) · [Skild AI](../entities/skild-ai.md)
- No entity pages: GrayMatter Robotics, Windmill AI, SafeWorld, Carbon Robotics, Aigen, Bonsai Robotics, Burro, Caterpillar, Bedrock Robotics, Rovex, XRlabs, TÜV Rheinland, GXO, Schaeffler, HII

## Concepts touched
- [Robot safety standards](../concepts/robotics/robot-safety-standards.md) — a platform-level IEC 61508 conformity certificate, as distinct from a certified robot.
- [NVIDIA's two safety stacks](../syntheses/agents/nvidia-two-safety-stacks-halos-vs-agent-safety.md) — Halos and OpenShell appear in the same post, but on different partners, still unconnected.

## Leads to primaries (not ingested)
- TÜV Rheinland's certificate or announcement for the IGX Thor SoC (SIL level and scope).
- NVIDIA newsroom release linked from the post: "NVIDIA and partners expand US manufacturing, create jobs and invest in American workers" (nvidianews.nvidia.com), and the GTC Washington, D.C. 2026 news index.
- Partner announcements: Agility on Digit 5's human-detection system with Halos; LG on the CLOiD factory deployment (*done 2026-12-22*: [MOU](lg-nvidia-mou-bipedal-humanoid-groot.md), [UL 3115](lg-ul-3115-certification-vla.md)); Bedrock Robotics on the excavator deployments; XRlabs / Lenox Hill on the first-in-human use; Carbon Robotics on the 80% figure; Burro on fleet size.
- The "Alpamayo 2 Edge for Robotics" model card (already in the [backlog](../backlog.md) from the FAR-1 ingest).

## Open questions
- What exactly did TÜV Rheinland certify: which SIL, the whole SoC or the Functional Safety Island, and on what date?
- ~~Is the factory CLOiD the CES home robot?~~ Yes, the wheel-based robot, per LG (see [LG CLOiD](../entities/lg-cloid.md)). Still open: robot count and results of the Tennessee proof of concept.
- Does Boston Dynamics' Halos integration cover Stretch, Spot, Atlas, or only warehouse products?
