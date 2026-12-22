---
title: LG CLOiD
type: entity
subtype: robot
created: 2026-11-08
updated: 2026-12-22
sources: 11
tags: [lg, cloid, home-robot, wheeled-humanoid, bipedal, ces-2026, ces-2027, factory, tennessee, groot, groot-n1-7, vla, ul-3115, axium, nvidia, vendor-source]
---

# LG CLOiD

**LG CLOiD** — LG Electronics' robot line. The name now covers **more than one machine**:

1. **The wheeled CLOiD** (CES 2026): a head, a tilting torso with two arms and five-fingered hands, on a wheeled base. Shown as a **home** robot ([CES release](../sources/lg-cloid-ces-2026.md)). The same wheel-based robot is the one LG sent to its **Tennessee washing-machine plant** for a proof of concept in 2026 ([MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md), [UL 3115 release](../sources/lg-ul-3115-certification-vla.md)).
2. **The bipedal CLOiD**: announced, not yet shown. LG says it will reveal "its humanoid robot, LG CLOiD, in a bipedal form for the first time" on 5 January 2027 ([CES 2027 release](../sources/lg-ces-2027-world-premiere.md)).

Every source on this page is a vendor announcement (LG, NVIDIA), a certifier's press release (UL) or press coverage of them. None reports measured performance.

## Which facts belong to which robot

| | Wheeled CLOiD (home, CES 2026) | Wheeled CLOiD (Tennessee proof of concept) | Bipedal CLOiD (CES 2027) |
|---|---|---|---|
| Status | Demonstrated at CES 2026 | "Initial proof of concept" completed by 2026-12 | Announced for 2027-01-05 |
| Locomotion | Wheeled base | "Wheel-based" (LG, Aug.) | Two legs |
| Policy | LG VLM + VLA, "tens of thousands of hours" of household data | VLA "built on NVIDIA Isaac GR00T 1.7" | "Built using" Isaac GR00T (no version) |
| Compute | A chipset in the head (unnamed) | Not stated | NVIDIA Jetson Thor (planned) |
| Safety | Low centre of gravity (design claim) | VLA software certified under UL 3115 | NVIDIA Halos for Robotics (planned) |
| Sources | [CES release](../sources/lg-cloid-ces-2026.md) | [LG](../sources/lg-ul-3115-certification-vla.md), [UL](../sources/ul-solutions-ul-3115-lg-robot-ai.md) | [MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md), [CES 2027](../sources/lg-ces-2027-world-premiere.md) |

## Hardware (wheeled CLOiD, as LG states it)

From the [CES 2026 release](../sources/lg-cloid-ces-2026.md) (US copy in the wiki; the LG Global Newsroom copy, re-read 2026-12-22, says the same):

- **Head**: "a chipset – which functions as LG CLOiD's brain – a display, a speaker, cameras, various sensors and voice-based generative AI." The chipset is not named.
- **Torso**: tilts to adjust height, so it picks up objects "from knee level and above."
- **Arms**: two; "each arm has seven degrees of freedom" (shoulder, elbow, wrist). **Hands**: "five independently actuated fingers" each.
- **Base**: wheeled, with autonomous navigation derived from LG's robot vacuums and the LG Q9 hub; chosen for "stability, safety and cost-effectiveness", with a low centre of gravity against tipping.
- **Home integration**: LG's ThinQ platform and ThinQ ON hub.
- **Actuators**: LG introduced **LG Actuator AXIUM™** alongside CLOiD as "a new brand of robotic actuators". The release does not state that CLOiD's joints use AXIUM.
- **Not stated anywhere read**: height, mass, payload, battery and runtime, sensor list, hand force, speeds.

Bipedal CLOiD: no specifications published. LG's August plan names Jetson Thor compute and "One LG" actuators, sensors and batteries from LG Electronics, LG Innotek and LG Energy Solution ([MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)).

## Software and AI

| Claim | Whose | Source |
|---|---|---|
| CLOiD runs an LG VLM and VLA "trained on tens of thousands of hours of household task data" | LG | [CES 2026](../sources/lg-cloid-ces-2026.md) |
| LG is "exploring" Isaac GR00T for home robots and modular platforms; uses Isaac Sim and Isaac Lab | NVIDIA | [NVIDIA blog, 2026-06](../sources/nvidia-lg-group-ai-factory-blog.md) |
| LG "plans to actively use" GR00T while developing its own Robot Foundation Model (RFM) | LG | [MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md) |
| Data factory in Seoul; 100,000 hours of real plus Cosmos-generated data by end-2026 | LG | [LG, 2026-08-18](../sources/lg-nvidia-robotics-collaboration-data-factory.md) |
| Target raised to 500,000 hours; training from worker video, teleoperation, demonstrations and simulation; Isaac Sim replica of the site; Cosmos augmentation | LG speaker, as reported | [Herald Business](../sources/herald-lg-cloid-groot-ai-day-seoul.md) |
| The factory VLA is "built on NVIDIA Isaac GR00T 1.7", works with LG's perception, motion planning and navigation, "helps robots check actions in advance and recover if an attempt fails" | LG | [UL 3115 release](../sources/lg-ul-3115-certification-vla.md) |
| "Its humanoid CLOiD, built on the NVIDIA Isaac GR00T open model" deployed in the Tennessee factory | NVIDIA | [GTC D.C. post](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) |

**EXAONE** (LG AI Research's language models) appears in the [NVIDIA AI-factory post](../sources/nvidia-lg-group-ai-factory-blog.md) as an LG Group model, not as part of CLOiD. Secondary reports that the bipedal CLOiD uses EXAONE appeared in search results and were **not read**; no LG primary read here says it.

## The Tennessee proof of concept

- **Plan (2026-08-14)**: "within this year, LG will deploy LG CLOiD — a wheel-based robot — to LG Electronics' washing machine manufacturing line in Tennessee for validation in a real-world production environment" ([MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)).
- **Rehearsal**: a simulated manufacturing space in Seoul, "modeled on LG's washing machine plant in Tennessee", where CLOiD units "move, stack and assemble a variety of parts" ([LG, 2026-08-18](../sources/lg-nvidia-robotics-collaboration-data-factory.md)).
- **Site**: LG Electronics' home-appliance factory in Clarksville, Tennessee ([PR Newswire copy](../sources/lg-ul-3115-certification-vla.md)). Per the [Korea Times](../sources/korea-times-lg-tennessee-plant-10-million.md), the plant already runs "more than 300 industrial robots" at a 70% automation rate.
- **Tasks**: LG's releases do not list them. Press reports differ:
  - [Korea Times](../sources/korea-times-lg-tennessee-plant-10-million.md) (2026-11-15): "transporting washing machine top panels and aligning and loading drain pumps."
  - [Herald Business](../sources/herald-lg-cloid-groot-ai-day-seoul.md) (2026-11-10), quoting LG's speaker: "hanging 4-kilogram washing machine top panels on hangers."
- **Status (2026-12-14)**: LG "completed an initial proof of concept involving its AI-powered robot, LG CLOiD™, in real-world production processes"; the VLA "was tested while deployed on the production line" ([LG](../sources/lg-ul-3115-certification-vla.md)).
- **Not disclosed**: number of robots, start and end dates, hours run, success or intervention rates, cycle times, failures. LG's own speaker named consecutive-operation reliability and robustness to layout changes as unsolved ([Herald Business](../sources/herald-lg-cloid-groot-ai-day-seoul.md)).

## UL 3115 certification (December 2026)

- **What was certified**: LG's VLA software, the "AI 'brain'", and the processes LG uses to develop and operate it ([LG](../sources/lg-ul-3115-certification-vla.md)). UL: "AI software developed by LG Electronics for use in industrial robots", evaluated against **UL 3115**, an Outline of Investigation for the safety of AI-based products ([UL](../sources/ul-solutions-ul-3115-lg-robot-ai.md)). Per [Humanoids Daily](../sources/humanoids-daily-lg-ul-3115.md), the certificate in LG's photos names "VLA for Manufacturing Process Specialized Robots" and UL 3115:2026.
- **What was not certified**: "the robot's hardware" (LG); "the robot's mechanical or electrical systems, which require separate safety evaluations" (UL). Not home use: UL and LG both say industrial robots.
- **Areas assessed**: LG lists robustness and reliability, risk management, fairness and bias, privacy, accountability, transparency and explainability. UL lists reliability, risk management, human oversight, transparency and lifecycle AI safety management. The lists overlap but differ.
- **"World's first"**: LG's claim, footnoted to "LG's review of publicly available information and confirmation from UL Solutions", limited to AI software for industrial robots. UL's wording: "the first certification of AI software for robotics under UL 3115." The PR Newswire copy's repeated lead widens it to "robotics and physical AI applications".
- **Evidence**: "much of the evidence" came from the Tennessee proof of concept (LG). UL's release does not mention Tennessee, CLOiD or GR00T.

See [Robot safety standards](../concepts/robotics/robot-safety-standards.md) and [UL Solutions](ul-solutions.md).

## Timeline

| Date | Event | Source |
|---|---|---|
| 2026-01-04 | CLOiD announced as a home robot for CES 2026 (6–9 Jan); AXIUM actuator brand introduced | [LG](../sources/lg-cloid-ces-2026.md) |
| 2026-06-08 | NVIDIA: LG "exploring" GR00T for home robots like CLOiD | [NVIDIA](../sources/nvidia-lg-group-ai-factory-blog.md) |
| 2026-07 | LG Robotics Business Center set up, reporting to the CEO | [LG](../sources/lg-nvidia-robotics-collaboration-data-factory.md) |
| 2026-08-13 | LG Group and NVIDIA sign an MOU in Santa Clara | [LG Corp.](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md) |
| 2026-08-14 | Bipedal humanoid announced for Q1 2027; wheel-based CLOiD to go to the Tennessee line "within this year" | [LG Corp.](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md) |
| 2026-08-18 | Data factory in Seoul; 100,000-hour data target | [LG](../sources/lg-nvidia-robotics-collaboration-data-factory.md) |
| 2026-11-10 (report date) | LG talk at NVIDIA AI Day Seoul: GR00T-based VLA for the panel-hanging task; target raised to 500,000 hours | [Herald Business](../sources/herald-lg-cloid-groot-ai-day-seoul.md) |
| 2026-11-15 (report date) | CLOiD "recently deployed" for proof-of-concept testing at the Tennessee plant | [Korea Times](../sources/korea-times-lg-tennessee-plant-10-million.md) |
| 2026-12-01 | LG: bipedal CLOiD to be revealed 2027-01-05 | [LG](../sources/lg-ces-2027-world-premiere.md) |
| 2026-12-01 | NVIDIA: "its humanoid CLOiD" deployed in the Tennessee factory | [NVIDIA](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) |
| 2026-12-14 | LG: UL 3115 certificate for its VLA; proof of concept completed | [LG](../sources/lg-ul-3115-certification-vla.md) |
| 2026-12-16 | UL Solutions' own announcement | [UL](../sources/ul-solutions-ul-3115-lg-robot-ai.md) |
| 2027-01-05 (announced) | LG World Premiere, Las Vegas: bipedal CLOiD reveal | [LG](../sources/lg-ces-2027-world-premiere.md) |

## Status and availability

- **Price**: not announced for any CLOiD.
- **Date and market**: none announced. LG plans to expand the wheeled robot "to global production facilities, homes, and commercial spaces" based on the validation results ([MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)). Per [Humanoids Daily](../sources/humanoids-daily-lg-ul-3115.md) (not in an LG primary read here), LG expects the home humanoid market around 2030 and will sell to research, public-sector and manufacturing customers first.
- **Bipedal CLOiD**: an announced reveal; as of 2026-12-22 it has not happened.

## Earlier contradiction, now resolved

This page carried a **Contradiction** callout (added earlier on 2026-12-22): the CES release called CLOiD a wheeled home robot; NVIDIA's [GTC D.C. post](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) called it "its humanoid CLOiD" deployed in a factory. **LG's own words resolve it**: the factory robot is the "wheel-based" CLOiD sent to the Tennessee line "for validation" ([MOU release](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)), and what was done there is an "initial proof of concept" ([UL 3115 release](../sources/lg-ul-3115-certification-vla.md)). NVIDIA's "humanoid" fits the wheeled robot's humanoid upper body; its "deployed … for handling and assembling parts" overstates a proof of concept. Still open: robot count, tasks as LG states them, duration and results.

## Reading it critically

- **All vendor sources.** LG, LG Corp. and NVIDIA are partners and NVIDIA supplies the model; UL is the paid certifier. The three press reports relay LG statements.
- **"Deployed" versus "proof of concept".** LG's December wording is "initial proof of concept"; NVIDIA's is "deployed". LG's August "field-proven … at scale" refers to data collection in its own facility, with no number.
- **"World's first"** is scoped by LG's own footnote to UL 3115 certificates for industrial-robot AI software. UL 3115 was published in October 2025, so the category is about a year old.
- **A software certificate is not a certified robot.** UL says the machine needs separate evaluation (UL 1740 type). No CLOiD has a robot-safety certification in any source read; [Humanoids Daily](../sources/humanoids-daily-lg-ul-3115.md) reports a separate Korean pilot certification with KIRIA (secondary only).
- **One name, two machines.** Per Humanoids Daily the UL announcement is illustrated with a bipedal robot, while the certificate concerns manufacturing robots and the Tennessee robot was wheeled. Nothing says the certified VLA runs on the bipedal CLOiD.
- **Household claims stand where CES left them**: a demonstration, no price, no date.

## Related

- [NVIDIA GR00T](nvidia-groot.md) — base model of the factory VLA (1.7, per LG).
- [Jetson Thor](jetson-thor.md) · [NVIDIA Halos](nvidia-halos.md) — planned compute and safety stack of the bipedal robot.
- [UL Solutions](ul-solutions.md) · [Robot safety standards](../concepts/robotics/robot-safety-standards.md)
- [Synthetic data flywheel](../concepts/learning/synthetic-data-flywheel.md) — LG's data factory.
- [Household robot decision](../syntheses/platforms/household-robots-comparison.md)

## Mentioned in

- [LG CLOiD home robot at CES 2026](../sources/lg-cloid-ces-2026.md)
- [NVIDIA and LG Group build an AI factory (NVIDIA blog, 2026-06-08)](../sources/nvidia-lg-group-ai-factory-blog.md)
- [LG to unveil its next-gen humanoid, built on Isaac GR00T (LG Corp., 2026-08-14)](../sources/lg-nvidia-mou-bipedal-humanoid-groot.md)
- [LG accelerates robotics collaboration with NVIDIA (LG, 2026-08-18)](../sources/lg-nvidia-robotics-collaboration-data-factory.md)
- [Herald Business: LG tests CLOiD at a washing-machine factory (2026-11-10)](../sources/herald-lg-cloid-groot-ai-day-seoul.md)
- [Korea Times: LG's Tennessee plant tops 10 million units (2026-11-15)](../sources/korea-times-lg-tennessee-plant-10-million.md)
- [LG CES 2027 World Premiere announcement (2026-12-01)](../sources/lg-ces-2027-world-premiere.md)
- [Robots take on the heavy lifting (NVIDIA blog, GTC D.C. 2026)](../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)
- [LG Earns World's First UL 3115 Certification for Robot AI Software (2026-12-14)](../sources/lg-ul-3115-certification-vla.md)
- [UL Solutions: first AI safety certification for robot software (2026-12-16)](../sources/ul-solutions-ul-3115-lg-robot-ai.md)
- [Humanoids Daily on LG's UL 3115 certificate (2026-12-22)](../sources/humanoids-daily-lg-ul-3115.md)

## Open questions

- Tennessee proof of concept: robot count, dates, tasks in LG's words, success and intervention rates.
- What the bipedal CLOiD is (specs, compute, model, market) after 2027-01-05.
- Does the UL 3115 certificate follow the VLA through retraining, and does it extend beyond manufacturing robots?
- Is AXIUM in CLOiD's joints?
