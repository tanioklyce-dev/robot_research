---
title: Assistive Robotics
type: concept
created: 2026-05-09
updated: 2026-12-25
sources: 86
tags: [assistive-robotics, disability, rehabilitation, exoskeleton, social-robot, accessibility]
---

**Assistive robotics** — the design and deployment of robot systems to help people with disabilities, older adults, or rehabilitation patients regain or extend physical and social capabilities. Distinct from industrial/research robotics in that the primary performance metric is *quality of life and autonomy* for a human user, not task throughput.

## Key categories (from wiki sources)

### Mobile manipulation for daily tasks
- [Stretch](../../entities/stretch.md) ([Hello Robot](../../entities/hello-robot.md)) — the most documented example in this wiki. $20k; single-arm mobile manipulator; used by Henry Evans (quadriplegic) for scratching, meal assistance, laundry, social play ([IEEE Spectrum, 2023](../../sources/ieee-spectrum-stretch-assistive.md)).
- [Kinova Jaco](../../entities/kinova-jaco.md) ([Kinova](../../entities/kinova.md)) — the **commercial** wheelchair-mounted arm (launched 2010, ~$35k): marketed as a medical device, Cartesian control through the wheelchair's own drive controls, insurance-reimbursed in Germany/Netherlands. The field's longest-standing shipped manipulation product; research editions carry the academic feeding work ([Kinova Jaco product page + user guide](../../sources/kinova-jaco-assistive-arm.md)).
- The concept of **"assistive autonomy"** — user directs the robot via a GUI + camera view, rather than full autonomy — is the practical operating model for current-generation assistive manipulation.

### Wearable assistive devices
- **RELab tenoexo** (ETH Zurich) — robotic hand orthosis; <150g hand module; 5N per finger; motors drive both closing and opening. The project page claims an "immediate functional benefit" in adults with spinal cord injury and in children; the adult study behind it scored five people, and the mean gain was not significant ([RELab tenoexo](../../sources/relab-ethz-tenoexo.md); [Dittli et al. 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10693050)). Parallel to soft robotics / exoskeleton work at Virginia Tech ([Assistive Robotics Lab](../../sources/virginia-tech-assistive-robotics-lab.md)).
- **[Carbonhand](../../entities/carbonhand.md)** (Bioservo) — a commercial tendon-driven soft glove, up to 20 N per finger on three fingers, about 700 g with a waist-worn unit. Like the tenoexo it keeps motors off the hand; unlike the tenoexo, which also drives the fingers open, it assists closing only. A six-week home trial in 63 people found a 1.9 kg gain in bare-hand grip and reported nothing measured with the glove on ([Kottink et al.](../../sources/kottink-carbonhand-home-use-therapy-effect.md)).
- **[MyoPro](../../entities/myopro.md)** (Myomo) — a commercial rigid arm brace driven by the wearer's own muscle signals: powered elbow (about 7 N·m) and a three-finger grasp (about 11 N pinch), 1.4 to 1.8 kg on the arm, around $33k to $66k under Medicare's 2024 fee schedule. Where Carbonhand strengthens a grip the wearer can form, MyoPro moves an arm that barely moves. A maker-funded home study in 18 stroke survivors found tasks were completed far more often with it on ([Chang et al.](../../sources/chang-myopro-3-month-home-use.md)); a ten-person randomised pilot in spinal cord injury did not separate it from conventional therapy on the trained arm ([Androwis et al.](../../sources/androwis-myopro-sci-pilot-rct.md)). Specifications are from the [maker's pages](../../sources/myomo-myopro-product-pages.md). An earlier elbow-only brace added nothing to task practice in a 31-person stroke trial ([Page et al.](../../sources/page-myoelectric-bracing-stroke-rct.md)).
- **With-device evidence for powered gloves is thin and mixed.** The Harvard fabric glove raised a hand-function score from 54% to 87% in nine people with spinal cord injury, with a 5 kg control box and a researcher pressing the buttons ([Cappello et al.](../../sources/cappello-fabric-soft-robotic-glove-sci.md)). An earlier glove built on Bioservo's technology made every daily task slower in 28 older adults ([Radder et al.](../../sources/radder-ironhand-feasibility-assistive-function.md)). Carbonhand's own manual gives about 8 hours of battery and warns that one carrying strap contains magnets ([Bioservo](../../sources/bioservo-carbonhand-manual-and-product-page.md)).
- **[Third Thumb](../../entities/third-thumb.md)** (Dani Clode Design) — an extra robotic thumb, not a glove: it adds a digit to a healthy hand and does not strengthen a weak one. 99.3% of 596 members of the public could wear and operate it at first try ([Clode et al. 2024](../../sources/clode-third-thumb-initial-usability.md)), but after five days of training users still did worse on most tasks than people using their own five fingers ([Kieliba et al. 2021](../../sources/kieliba-third-thumb-neural-body-representation.md)). Neither study reports results for people with a hand impairment.

#### How a worn hand robot knows what its wearer wants

A powered glove or brace needs a command at the moment of grasp. The wiki's sources show five ways:

| Signal | Example | Needs from the wearer |
|---|---|---|
| Buttons or a control box | NeoMano's remote ([reseller listing](../../sources/neomano-reseller-listing-and-neofect-blog.md)); the Harvard fabric glove, its control box operated by a researcher ([Cappello et al.](../../sources/cappello-fabric-soft-robotic-glove-sci.md)) | a free hand or a helper |
| Muscle signals | [MyoPro](../../entities/myopro.md) | a usable signal in the weak arm |
| Fingertip force | [Carbonhand](../../entities/carbonhand.md) | a grip already started |
| Contact with the object | sensor glove for the tenoexo ([Hennig et al. 2020](../../sources/hennig-sensor-glove-grasp-intention.md)) | reaching and touching the object |
| Toe pressure | [Third Thumb](../../entities/third-thumb.md), proportional ([Kieliba et al. 2021](../../sources/kieliba-third-thumb-neural-body-representation.md)) | controlled pressure from both big toes; not walking |

The contact glove detected grasps with a 93.1% true positive and 97.6% true negative rate in **three able-bodied people**. One person with spinal cord injury tried it, and the abstract gives no figures for them. Only the abstract was read. Thin strain sensors on the finger joints are another possible input, shown so far only for hand tracking in one volunteer ([Dejace et al. 2019](../../sources/dejace-gallium-thin-film-motion-sensors.md)). The "needs" column is the wiki's reading.

### Social and educational assistive robots
- **Furhat**, **Social Robot Haru**, **QT Robot**, **Buddy** — robots supporting older adults' social connection, children's educational tasks, and emotional wellbeing ([ITU AI for Good, 2023](../../sources/itu-aiforgood-assistive-robots.md)).
- **[Zeroth M1](../../entities/zeroth-m1.md)** (2026, **$2,499**) — a consumer entrant advertising "gentle fall detection," safety checks, child learning and pet monitoring in a 494 mm, 2.8 kg biped/wheeled body ([product page](../../sources/zeroth-m1-product-page.md)). It belongs in **this** category rather than the mobile-manipulation one above: no payload, reach or manipulation capability is published, and its advertised value is sensing, conversation and alerting. Notable mainly for **testing a price floor an order of magnitude below [Stretch](../../entities/stretch.md)** — with correspondingly little evidence: no compute spec, no privacy statement, no accuracy figure for the safety features, and no independent review.

## The demand-side: aging in place

The human need this field serves is captured by **[aging in place](aging-in-place.md)** — most older adults want to stay in their own homes and turn to caregivers only when needed ([NIA](../../sources/nia-aging-in-place.md)). The NIA's taxonomy of "help you can receive at home" (personal care / chores / meals / money management / health care / transportation / safety) is effectively the target list for physically-assistive robots. Two things stand out: (1) mainstream 2023 elder-care guidance names **no assistive robots** at all — only wearable emergency alert systems — showing how far the research frontier sits from deployed practice; and (2) the intimate **ADLs** NIA lists (bathing, dressing, toileting) are precisely the [underserved PAR domains](../../syntheses/assistive/underserved-par-domains.md), while robotics attention concentrates on the IADLs (fetch, tidy, pick-and-place).

## Why this matters for the broader wiki

Assistive robotics is the **end-use case that motivates most mobile-manipulation research** in this wiki — [Robot Utility Models](../../entities/robot-utility-models.md), [OK-Robot](../../entities/ok-robot.md), and [HomeRobot / OVMM](../../sources/ovmm-homerobot.md) are all motivated by the same underlying goal: a robot that can help a person in their home without per-environment training.

The gap between the research benchmark (58.5% success on pick-and-drop, OK-Robot) and clinical deployment readiness remains large. Assistive deployments require reliability far exceeding current zero-shot benchmarks.

## Literature landscape (systematic review)

The [Nanavati, Ranganeni & Cakmak 2024](../../sources/nanavati2024-physically-assistive-robots-review.md) systematic review (*Annual Review of Control, Robotics, and Autonomous Systems*) is the canonical literature map for this field. From 1,981 screened papers, 87 met inclusion criteria (PAR + user study + mobile/manipulator robot for PwD):

- **Scale of need**: 1.3 billion people globally experience significant disability (WHO).
- **Domains most studied**: Navigation, eating/feeding, and pick-and-place/housework dominate. Three spikes against an otherwise thin distribution.
- **Underserved domains**: Dressing, bathing/grooming, and managing medications have high user need relative to the proportion of PAR papers addressing them — the clearest research gaps.
- **Participant inclusion**: ~half of PAR papers involve no participants with the target disability. All formative studies involved PwD; most summative evaluations did not.
- **Three research themes**: (1) Interaction interfaces; (2) Levels of autonomy; (3) Adaptation.

## What "safe near a person" costs, numerically

The wiki's assistive coverage argues about autonomy levels and interfaces; [PACS](../../sources/pacs-paper.md) supplies the physical-safety number underneath all of it. Its **FEEDING** task — put a fork of food into a person's mouth — is run under **ISO/TS 15066 power-and-force limiting** with a formally identified impact-energy threshold for the **head/eye** of **0.001 J**, against **0.014 J** for a constrained hand contact and **0.265 J** unconstrained. Two orders of magnitude between "bumping a hand" and "a fork near an eye," and the feeding case is the tightest constraint in the paper.

The result that matters for this page: an unsafeguarded diffusion policy performing that task **violated its safety constraint in 85% of timesteps** while succeeding 63% of the time. With a path-consistent safety filter, success was unchanged (0.63) and violations went to zero. Assistive manipulation near the face is exactly the regime where **task success and safety are separate measurements** — see [safety filters for learned policies](safety-filters.md). (Caveat: the quantitative feeding runs use a printed face with a cut-out mouth; the real human appears only in qualitative tests.)

Compare [Nanavati et al. 2025](../../sources/nanavati2025-feeding-out-of-lab.md), an out-of-lab feeding study that reaches the same domain from the user-study side.

[FEAST](../../sources/feast-mealtime-assistance-paper.md) (Cornell, RSS 2025 Best Paper) adds drinking and mouth wiping, and lets users change the robot by asking. A language model may only edit settings within preset limits. Two users, both co-authors, ate six meals at home with 18 researcher interventions. Its mechanical answer to the force problem is a fork holder that breaks away under excess load.

## Real-world household task performance (2025 data)

The [Stanford HAI AI Index 2026](../../sources/stanford-hai-ai-index-2026.md) provides the best independent data point on where robots actually stand on household tasks:

- **RLBench** (controlled simulation, short-horizon tasks): EquAct achieves **89.4% success** — a controlled benchmark that has progressed from ~48% in 2022. This is the "lab ceiling."
- **BEHAVIOR-1K** (realistic household environments, human-centered tasks from surveys): 2025 Challenge top team full task success rate: **12.4%**. Q-score (partial credit): ~26%. The report's verdict: "Reliably executing household tasks in realistic environments is still beyond current capabilities."

The 89.4% vs. 12.4% gap is the canonical quantification of the sim-to-real gap for household tasks as of 2025. See also [Sim-to-real transfer](../learning/sim-to-real-transfer.md).

## SDG alignment ([ITU AI for Good](../../sources/itu-aiforgood-assistive-robots.md))
- SDG 3 (Health): recovery acceleration, healthcare burden reduction
- SDG 4 (Education): interactive learning support
- SDG 10 (Reduced Inequalities): inclusive participation

## Autonomy and agency

A key finding from the [HCR Lab](../../entities/hcrlab.md) ([Maya Cakmak](../../entities/maya-cakmak.md), UW) challenges the assumption that more autonomy is always better: **people with severe motor impairments do NOT always prefer more autonomous robots** (HRI 2020). Autonomy preference is context- and person-specific. This motivates:

- **"Assistive autonomy"** as a practical model — user stays in the loop via GUI/camera; the robot executes sub-tasks but the user retains control.
- **[End-user robot programming (EUP)](end-user-robot-programming.md)** — tools that let users without programming skills customize robot behavior for their individual needs. HCR Lab's EUP tools have been transferred to the commercial Hello Robot Stretch SE2. A prototype tool was built specifically for Henry Evans in summer 2022.

The 2025 RO-MAN paper "Preserving Sense of Agency: User Preferences for Robot Autonomy and User Control across Household Tasks" ([HCR Lab publications](../../sources/hcrlab-publications.md)) is the most recent work in this line.

**The vendor says it too.** Hello Robot ships Stretch *"from the factory with limited autonomy"* on purpose — *"Being in control is a feature — it's desired to be embodied in the robot"* — and its board-member user Keith Platt describes the working pattern as autonomous navigation plus teleoperated manipulation, with a self-serve task falling from ~2 hours to minutes as *he* learned it ([TechCrunch, 2026](../../sources/techcrunch-hello-robot-homes-2026.md)). The design pattern the review recommends is the one the only in-home vendor actually ships.

## Communication and the output-interface gap

The [PAR review](../../sources/nanavati2024-physically-assistive-robots-review.md) §6.1.3 flags **output interfaces** — how the robot communicates state and intent back to the user — as comparatively under-researched. [Huh et al. 2026](../../sources/huh2026-accessible-robot-comm.md) is the direct response for blind users: it shows that blind users systematically overestimate their situational awareness during silent autonomous execution (avg 7.5 inaccuracies per task) and overwhelmingly prefer **mixed-initiative narration** (proactive + question answering) over reactive answer-only modes. The full body of findings is summarized in the [Accessible robot communication](accessible-robot-communication.md) concept page.

The navigation-domain counterpart is [DRAGON (Liu et al. 2024)](../../sources/dragon-assistive-nav-2024.md), which pairs verbal output (CLIP-grounded scene description + VQA + dialogue) with kinesthetic guidance via a T-shaped handle for persons with visual impairments.

## Domestic-robot precursors

**Institutional precursor:** the [CMU/Pitt Quality of Life Technology Center](../../entities/cmu-qolt-center.md) (NSF ERC, 2006 – mid-2010s) ran the first large-scale systems-level program in this space — PerMMA (two-armed robotic wheelchair with user/remote-assistant blended control) and HERB — and its clinician-partnered, user-in-the-loop methodology prefigures current PAR practice.

[Schneiders et al. 2021](../../sources/schneiders2021-domestic-robots-automation.md) — the only ingested study of the *consumer-deployed* domestic-robot category (vacuum, lawnmower, hybrid). Identifies **task fragmentation** (one-task-becomes-many-sub-tasks) and **under-trust → co-located monitoring** patterns that recur in PAR deployments and accessible-communication research.

## Security of body-worn devices

A [security study](../../sources/cai-hacking-consumer-robots-paper.md) of the consumer Hypershell X exoskeleton reported Bluetooth motor commands with no authentication, and the vendor declined to engage. No injury scenario was demonstrated. For devices worn or relied on by disabled or older users, this is a gap the assistive literature in this wiki rarely addresses.

## Forecast

Dated, scoreable predictions through 2030 (homes with an assistive mobile manipulator, certification, insurance coverage, and which tasks arrive when) are in the [assistive robot forecast](../../syntheses/assistive/assistive-robot-forecast-2026-2030.md).

## Related concepts
- [Aging in place](aging-in-place.md) — the demand-side / human-needs context that motivates in-home assistive robotics
- [Accessible robot communication](accessible-robot-communication.md) — output-interface side of HRI for non-visual users
- [LLM-agent architecture](../agents/llm-agent-architecture.md) — the control pattern most current assistive robots use (user → LLM → robot actions)
- [End-user robot programming](end-user-robot-programming.md) — enabling non-expert users to customize robot behavior; directly addresses the per-user personalization gap
- [Imitation learning](../learning/imitation-learning.md) — policy training approach for manipulation tasks
- [World model](../world-models/world-model.md) — longer-term: world models could enable robots to plan assistive actions without per-task teleoperation
- [Robot safety standards](robot-safety-standards.md) — ISO 13482 is the certification pathway for in-home/assistive deployment ("mobile servant robot" category); the [Fosch-Villaronga critique](../../sources/fosch-villaronga-iso13482-exoskeletons.md) documents its gaps (incl. cognitive accessibility as a safety issue)

## Key references
- [Kinova Jaco product page + user guide](../../sources/kinova-jaco-assistive-arm.md) (2021)
- [IEEE Spectrum — Stretch assistive robot](../../sources/ieee-spectrum-stretch-assistive.md) (2023)
- [ITU AI for Good — assistive robots](../../sources/itu-aiforgood-assistive-robots.md) (2023)
- [RELab tenoexo](../../sources/relab-ethz-tenoexo.md) (ETH Zurich)
- [Virginia Tech Assistive Robotics Lab](../../sources/virginia-tech-assistive-robotics-lab.md)

## Mentioned in

> [!note] Curated list — **86** source pages link here; the ones below are those that shaped this page.

- [FEAST (Jenamani et al. 2025)](../../sources/feast-mealtime-assistance-paper.md) — feeding, drinking and mouth wiping in two homes, adjusted by plain-language requests.
- [Hello Robot NIA Phase IIB grant](../../sources/hello-robot-nia-phase-iib-grant.md) — a federally funded three-year study of a mobile manipulator for cognitive, not mobility, impairment.
- [IEEE Spectrum — Stretch assistive robot](../../sources/ieee-spectrum-stretch-assistive.md)
- [ITU AI for Good — assistive robots](../../sources/itu-aiforgood-assistive-robots.md)
- [RELab tenoexo](../../sources/relab-ethz-tenoexo.md)
- [Sensor glove for grasp intention (Hennig et al. 2020)](../../sources/hennig-sensor-glove-grasp-intention.md) — contact with the object as the command for the tenoexo; abstract only
- [Third Thumb first-use study (Clode et al. 2024)](../../sources/clode-third-thumb-initial-usability.md) and [training study (Kieliba et al. 2021)](../../sources/kieliba-third-thumb-neural-body-representation.md) — toe pressure as a command; an added digit instead of an assisted one
- [Virginia Tech Assistive Robotics Lab](../../sources/virginia-tech-assistive-robotics-lab.md)
- [Stanford HAI — AI Index Report 2026](../../sources/stanford-hai-ai-index-2026.md)
- [HCR Lab Publications](../../sources/hcrlab-publications.md)
- [Maya Cakmak — Research Overview](../../sources/maya-cakmak-research.md)
- [Physically Assistive Robots — Systematic Review](../../sources/nanavati2024-physically-assistive-robots-review.md)
- [Kinova Jaco product page + user guide](../../sources/kinova-jaco-assistive-arm.md)
- [Sense of Agency — Yang et al. 2025](../../sources/yang2025-sense-of-agency.md)
- [Feeding System Out-of-lab — Nanavati et al. 2025](../../sources/nanavati2025-feeding-out-of-lab.md)
- [Explicit-Input Teleoperation — Walker et al. 2024](../../sources/walker2024-explicit-input-teleoperation.md)
- [Grasping in Clutter IVFP — Murray et al. 2024](../../sources/murray2024-grasping-clutter-ivfp.md)
- [Multiple Ways of Working with Users — Nanavati et al. 2024](../../sources/nanavati2024-multiple-ways-par.md)
- [DRAGON Paper (Liu et al. 2024)](../../sources/dragon-assistive-nav-2024.md)
- [Designing Accessible Robot Communication for Blind People (Huh et al. 2026)](../../sources/huh2026-accessible-robot-comm.md)
- [Domestic Robots and the Dream of Automation (Schneiders et al. 2021)](../../sources/schneiders2021-domestic-robots-automation.md)
- [Aging in Place: Growing Older at Home (NIA)](../../sources/nia-aging-in-place.md)
- [Zeroth M1 — product page](../../sources/zeroth-m1-product-page.md)
- [TechCrunch — Hello Robot in homes](../../sources/techcrunch-hello-robot-homes-2026.md) — autonomy-as-feature stated by the vendor; the Platt deployment.
- [Shirley Ryan AbilityLab research labs and the argallab](../../sources/shirley-ryan-abilitylab-research-labs.md) — autonomy added to prescribed devices (wheelchairs, wheelchair-mounted arms); shared control and interface awareness, tested with users inside a rehabilitation hospital
- [REACT shared control for powered wheelchairs (RSS 2026)](../../sources/react-shared-control-wheelchair-paper.md) — minimal redirect-only assistance on a commercial safety system; effects differ by user, interface and task; one user rated it best and wanted it least
- [Interface-aware arm teleoperation (IJRR 2025)](../../sources/interface-aware-arm-teleoperation-sci-paper.md) — models the noisy channel between a person and the robot before inferring intent
- [Open-source bionic leg (Azocar et al. 2020)](../../sources/open-source-bionic-leg-paper.md) — shared research hardware for powered prostheses
- [Shirley Ryan AbilityLab project pages](../../sources/shirley-ryan-abilitylab-project-pages.md) — a hospital's own account of the limits of robot-guided therapy
- [NSF HAND Engineering Research Center (site)](../../sources/hand-erc-site.md) — assistance and caregiving is one of five testbeds
- [Northwestern robotics topic pages](../../sources/northwestern-robotics-assistive-topic-pages.md) — autonomy that hands control back as the person learns
