---
title: Robot safety standards (ISO 13482 and the machinery-safety framework)
type: concept
created: 2026-07-08
updated: 2026-12-25
sources: 36
tags: [iso-13482, iso-10218, ts-15066, iso-iec-tr-5469, iso-iec-ts-22440, iso-pas-8800, iec-62998, safety-standards, certification, ce-marking, service-robots, personal-care-robots, assistive, regulation, functional-safety, nvidia-halos]
---

# Robot safety standards (ISO 13482 and the machinery-safety framework)

The international machinery-safety framework for robots that operate **near untrained people** — centered on **ISO 13482**, the first safety standard (2014) for robots in close contact with the general public. Everything earlier (the ISO 10218 industrial family) assumed a fenced robot or a trained operator. This page is web-researched (2026-07-08, sparked by the [awesome-physical-ai gap analysis](../../sources/awesome-physical-ai-github.md)); no primary standard document has been ingested — ISO standards are paywalled, so claims rest on ISO's public abstracts/news, secondary sources, and the ingested [Fosch-Villaronga et al. critique](../../sources/fosch-villaronga-iso13482-exoskeletons.md) (which quotes the standard's clauses directly).

## ISO 13482 in brief

- **ISO 13482:2014 — "Safety requirements for personal care robots"** ([ISO catalog](https://www.iso.org/standard/53820.html)). A machinery-safety *type-C* standard: conformity = an **ISO 12100-style risk assessment** against its hazard catalog (motion/collision, energy storage & charging, shape/edges, stability, localization errors, hazards from *autonomous decisions*, and — unusually — **psychological harm**), plus safety-related control functions (protective/emergency stops, speed/force limits, stability monitoring) at appropriate functional-safety integrity levels.
- **Three robot categories (2014)**: **mobile servant robot** (mobile manipulators in human environments — where a [Stretch](../../entities/stretch.md) or [XLeRobot](../../entities/xlerobot.md) would fall), **physical assistant robot** (worn/coupled — exoskeletons), **person carrier robot**. Out of scope: >20 km/h, toys, flying/waterborne, industrial (→ ISO 10218), **medical devices** (a therapeutic exoskeleton is regulated as a medical device instead), military.
- **2025 revision — retitled "Safety requirements for *service robots*"** ([ISO/FDIS 13482](https://www.iso.org/standard/83498.html); DIS voted 2024-11, FDIS registered 2025-06, approval slated 2025-07; final publication unconfirmed as of 2026-07-08). Expands from "personal care" to service robots in personal *and* professional/commercial use, restructures requirements **by robot type**, drops the person-carrier clauses. The retitle tracks where the market actually went: delivery/commercial service, not care.

## The surrounding framework

| Standard | Domain | Status |
|---|---|---|
| ISO 13482 | Personal-care → **service robots** | 2014; revision at FDIS (2025) |
| ISO 10218-1/-2 | Industrial robots / integration | **:2025 editions published**; ISO/TS 15066 (collaborative robots) folded into 10218-2:2025 |
| EU Machinery Regulation 2023/1230 | CE-marking legal basis (replaces Machinery Directive) | Fully applies **2027-01**; adds AI-relevant requirements |
| ISO 13482-adjacent (not researched) | UL 4600 (autonomous products), ISO 26262 (automotive), ISO 3691-4 (AGVs/AMRs) | see [awesome-physical-ai](../../sources/awesome-physical-ai-github.md) governance section |

CE marking is the commercial lever: **EN ISO 13482 is harmonized** under the EU machinery framework, so certification is the practical gateway to the EU market.

## Certification track record (thin but real)

- **CYBERDYNE HAL exoskeleton** (Tsukuba, JP) — **first ever**, certified by JQA against the *draft* standard, 2013-02 ([ISO news](https://www.iso.org/news/2014/09/Ref1882.html)).
- **Panasonic Resyone** (bed↔wheelchair) — first against the published 2014 standard; **Panasonic HOSPI** (hospital delivery) followed ([Panasonic newsroom](https://news.panasonic.com/global/topics/5001)).
- **Yujin GoCart** — Korea's first, 2021.
- A decade in: **dozens of certified robots, not thousands**.
- **Compute platforms, not robots (2026-12).** NVIDIA says its IGX Thor system-on-a-chip "has been certified for IEC 61508 conformity by TÜV Rheinland," with no SIL level or scope stated ([NVIDIA blog](../../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md)). A certified safety-capable SoC is a component a robot maker can build a certified safety function on; it does not certify any robot that uses it.

## The documented gaps (Fosch-Villaronga et al., 2023)

The [primary academic critique](../../sources/fosch-villaronga-iso13482-exoskeletons.md) (Leiden eLaw, *Technology in Society* 2023; systematic review of 71 works, exoskeleton-focused) classifies the 2014 standard's deficiencies into **six areas** — missing hazards (cognitive/psychological, overtrust, third parties, travel instability), insufficient requirements, **scarce V&V methods** (no test measures or usable HRI models — no defined way to *demonstrate* conformity), incomplete information-for-use, missing normative references, and confusing language — plus structural problems: "personal care" never defined, the **medical-device boundary** unclear, function-based categories too heterogeneous (they argue for per-category standards), and a **narrow physical-safety focus** that drops privacy, cognitive accessibility, and gender considerations that materially affect safety. The 2025 revision's restructuring-by-robot-type responds directly to the per-category argument; how much else it closes is an open question on the [source page](../../sources/fosch-villaronga-iso13482-exoskeletons.md).

## The AI functional-safety line — the standards written *for* this problem

The framework above governs machines. A second, much newer line governs **AI inside a safety function**, and it is the direct answer to the collision documented below. Sourced from [its convenor](../../entities/riccardo-mariani.md) on the [Industrial AI Podcast](../../sources/industrial-ai-podcast-nvidia-safety-strategy.md); **no standard document here has been ingested.**

| Standard | What it does | Status |
|---|---|---|
| **ISO/IEC TR 5469** | *"the first report created internationally about AI functional safety"* — enumerates the challenges of putting AI in a safety function and the candidate ways to overcome them. A **technical report**: it describes, it does not require. | **Published** (2024) |
| **ISO/IEC TS 22440** | the follow-on, and the one that matters: **requirements**, i.e. the certifiable framework built on TR 5469. Carries an **annex on AI tools** — including simulation tooling — specifying the development process and the accuracy you must demonstrate for them. | in progress; *"will be published next year"* (~2027) per its convenor |
| **ISO/PAS 8800** | the automotive-domain equivalent — *"gives the certifier that possibility"* for road vehicles | published |
| **IEC 62998** | safety-related sensors; cited for the **failure rates** that make pure real-world validation impractical to demonstrate | published |
| **IEC 61508** · **ISO 13849** | the classical bases the AI-adjacent runtime monitors are still designed against | published |

**Certifier outlines alongside the standards (2026-12).** [UL Solutions](../../entities/ul-solutions.md)' **UL 3115**, an *Outline of Investigation* for the safety of AI-based products (October 2025), evaluates the AI and the process around it (reliability, risk management, human oversight, transparency, lifecycle management). Its first robot certificate went to [LG](../../entities/lg-cloid.md)'s VLA for manufacturing robots (built on GR00T 1.7); UL states it "covers its AI-related functions, not the robot's mechanical or electrical systems, which require separate safety evaluations", naming **UL 1740** for those ([UL](../../sources/ul-solutions-ul-3115-lg-robot-ai.md), [LG](../../sources/lg-ul-3115-certification-vla.md)). **UL 3300** covers consumer-facing robots as products (secondary only: [Humanoids Daily](../../sources/humanoids-daily-lg-ul-3115.md)). UL 3115 is a horizontal AI-process evaluation, not a functional-safety standard for AI in a safety function like TS 22440, and it certifies no machine.

Owned by **ISO/IEC JTC 1/SC 42/JWG 4**, a joint AI/functional-safety working group launched by IEC and ISO; the industry has been at it *"about four years."*

> [!note] Why this changes the shape of the page's central question
> This page has held open the question of how a stochastic learned policy demonstrates conformity, and answered it provisionally with *"a certified classical safety layer wrapping an uncertified learned policy."* That answer is right about the architecture and **incomplete about the process**, because a standard is being written whose whole subject is the wrapping.
>
> What the wiki can say now: **the certification story for AI in safety functions is a real standards programme with a published TR, a requirements TS due around 2027, and a named owner** — not a vacuum. What it still cannot say is **what TS 22440 will actually require of a learned policy**, because it is unpublished and nobody here has read TR 5469 either. That is now the single most consequential unread document in this thread.
>
> Note also who is writing it. The convenor of JWG 4 and project leader of both documents is **NVIDIA's head of industry safety**, who also runs [Halos](../../entities/nvidia-halos.md) — the commercial product that implements the architecture. Normal for functional safety, where standards have always been written by the people who ship the systems, and worth recording anyway.

**Two mechanisms from the same source that a conformity argument would rest on.** A **runtime supervisor** that checks a perception pipeline's I/O and **evaluates the model's reported uncertainty** before releasing an action — which quietly makes uncertainty estimation a certified-path dependency, against the [contact-rich survey](../../sources/safe-learning-contact-rich-survey.md)'s finding that foundation models estimate it poorly. And a prediction that notified bodies will need a **digital assessment lab** (synthetic data, simulation, scenario augmentation) alongside their physical ones, because IEC 62998-class failure rates cannot be demonstrated from real data in reasonable time — coupled with an explicit refusal to let simulation replace real testing: *"can we get rid of tests in the real world — I would say no."*

## The looming collision with learned policies

> [!note] Open frontier
> The standard's machinery assumes **deterministic, verifiable safety functions**; everything this wiki tracks ([VLAs](../learning/vla-models.md), [LBMs](../learning/large-behavior-models.md), learned locomotion) is a stochastic learned policy. How a [GR00T](../../entities/nvidia-groot.md)-driven mobile servant robot demonstrates ISO 13482 conformity is essentially unresolved — the practical pattern is likely a certified classical **safety layer** (protective stops, speed/force limiting, geofencing) wrapping an uncertified learned policy. Connects directly to [Tedrake](../../entities/russ-tedrake.md)'s "deployment is the milestone the field has to *earn*" thesis and the EU Machinery Regulation's incoming AI requirements.

A concrete instance of that predicted pattern arrived 2026-07-15: **[NVIDIA Halos](../../entities/nvidia-halos.md)** ([Halos for Robotics](../../sources/nvidia-halos-robotics.md)) — a **full-stack functional-safety system** (silicon → OS → middleware → apps) running on the **IGX [Thor](../../entities/jetson-thor.md)** SoM with a hardware **Functional Safety Island**, i.e. a deterministic safety layer *underneath* the learned VLA the same module runs. It splits safety into **Inside-Out** (onboard sensors, immediate envelope — [Agility Digit](../../entities/digit.md) is the flagship) and **Outside-In** (external cameras / virtual zones). Crucially it brings a **certification pathway**: the *"first ANAB-accredited inspection program for AI functional safety in physical AI,"* the Halos AI Systems Inspection Lab, and third-party notified bodies (TÜV Rheinland) — porting **autonomous-vehicle-grade** safety heritage. Two caveats remain: (1) Halos certifies the **deterministic envelope**, not obviously the stochastic policy itself, so ISO 13482 / EU-MR conformity *of the learned policy* is still unresolved; (2) Halos is **physical** safety only — it is disjoint from the *semantic*-harm layer below.

**And the un-certified version of that pattern is already standard practice in research labs — it just isn't called safety.** In the MIT/TRI manipulation stack the learned policy emits end-effector poses into a **constrained-QP mid-level controller** at ~1 kHz whose hard constraints are arm–arm collision, the table, an end-effector keep-out region, and joint limits; its authors describe it as *"particularly valuable for safeguarding the learned policy during hardware deployment"* ([Diffusion Policy](../../sources/diffusion-policy-paper.md) App. D.1). That is the "certified classical safety layer wrapping an uncertified learned policy" prediction above, minus the certification — model-based and geometric, with **no perception-driven avoidance and no formal guarantee**. See [operational space control](operational-space-control.md). The gap between that and what [Halos](../../entities/nvidia-halos.md) offers is exactly the gap between *engineering practice* and *conformity evidence*.

**The research answer to the missing guarantee arrived in 2025, from Stanford**: [OSCBF](../../sources/oscbf-paper.md) ([Morton & Pavone](../../entities/marco-pavone.md), IROS 2025) replaces the hand-written inequalities with **control barrier functions**, which make the safe set *forward-invariant* — a property about all future states, not just this tick — and does it at **~3 kHz with 168 concurrent constraints** on the same class of arm. That is the first artifact in this wiki that a physical-safety conformity argument could plausibly be built on. Two things keep it short of one: the authors concede that with many constraints and input limits the QP can go infeasible and the relaxed version *"enforces (but does not guarantee) safety in most cases"*, and **obstacles are supplied, not perceived** — the same blocker as the deployed envelope.

**And in 2026 the standard's own modes finally appear, with numbers, underneath a learned policy.** [PACS](../../sources/pacs-paper.md) (ICRA 2026) deploys a diffusion policy and a [SmolVLA](../../entities/smolvla.md) on a Franka FR3 under **ISO/TS 15066's two collaborative modes**: **SSM** for the coexistence task (no contact permitted; the robot must be at a complete stop if a collision is reachable) and **PFL** for the two collaboration tasks, with formally identified energy thresholds — **0.014 J** hand/constrained, **0.265 J** hand/unconstrained, and **0.001 J** for a fork approaching a **head/eye**. Safety is verified by set-based reachability at 1 kHz, and the unsafeguarded policies violate their constraints in **56% of all timesteps** with a **0% safe-success rate**.

That is the wiki's **first ingested instance of a learned policy held to a machinery-safety standard's actual numbers** — and the gap to conformity is now narrower and more legible: the mechanism exists, the thresholds are sourced from surrogate-injury data, and what is missing is the process (risk assessment over specified behaviors, an accredited body, and a perception system the constraint geometry can trust). See [safety filters for learned policies](safety-filters.md).

**Where the research literature puts the standards.** The [contact-rich safe-learning survey](../../sources/safe-learning-contact-rich-survey.md) treats standards as one of **six axes** along which safety gets defined — physical interaction (force envelopes, energy, passivity), stability and invariance, constraint satisfaction and reachability, risk/data-driven bounds, **human-centered and standard-driven** (ISO 10218, ISO/TS 15066, contact pressure, speed-and-separation, ergonomics, *and perceived safety*), and semantic. That framing is worth keeping: **the standards are the only one of the six that is exogenous** — the other five are choices a designer makes, and ISO/TS 15066 is a number somebody else set. It is also the only axis that includes **perceived** safety, which the survey reports being measured in the wild (a dressing-assistance study scores it on a 7-point Likert scale) and which no filter, certificate, or benchmark in this wiki touches.

## Related concepts

- [Safety filters for learned policies](safety-filters.md) — the runtime mechanisms that would have to underpin any conformity argument for a learned policy.
- [Contact-rich manipulation](contact-rich-manipulation.md) — the task class where these limits bind hardest, and where physical-HRI standards apply directly.
- [Operational space control](operational-space-control.md) — the constraint envelope actually deployed under learned policies today; the uncertified floor beneath everything on this page.
- [Assistive robotics](assistive-robotics.md) — the deployment domain where this standard bites first (in-home robots near vulnerable users).
- [Levels of autonomy in assistive robotics](../../syntheses/assistive/levels-of-autonomy-in-assistive-robotics.md) — autonomy level determines which safety functions must be machine-side.
- [VLA models](../learning/vla-models.md) / [Large behavior models](../learning/large-behavior-models.md) — the learned-policy side of the collision above.
- [AI guardrails](../safety/ai-guardrails.md) — **the other safety layer, and a disjoint one.** ISO 13482 governs *physical* harm via deterministic safety functions; LLM guardrails govern *semantic* harm via learned text classifiers. Neither knows the other exists. A robot that satisfies ISO 13482 will not crush you; nothing in the standard stops an [LLM planner](../agents/llm-agent-architecture.md) from deciding to throw away your medication. No ingested source bridges the two.

## Current state

ISO 13482 remains the only game in town for non-industrial robot safety certification, but uptake is a trickle and the 2025 service-robot reframe is its bid for relevance in the delivery/commercial wave. No ingested source yet documents a learned-policy robot achieving certification. Watch items: final publication of the revision; EU Machinery Regulation application (2027-01); any VLA-era certification precedent.

## Mentioned in
- [FEAST (Jenamani et al. 2025)](../../sources/feast-mealtime-assistance-paper.md) — a research feeding robot self-assessed against ISO 13482; not a certification.
- [UL Solutions: first AI safety certification for robot software](../../sources/ul-solutions-ul-3115-lg-robot-ai.md) — UL 3115 applied to robot AI software; machine safety (UL 1740) evaluated separately.
- [LG UL 3115 certification](../../sources/lg-ul-3115-certification-vla.md) — what LG says was certified and what was not.
- [Humanoids Daily on LG's UL 3115 certificate](../../sources/humanoids-daily-lg-ul-3115.md) — UL 3115 as an outline; UL 3300 (secondary).
- [Robots take on the heavy lifting (NVIDIA blog, GTC D.C. 2026)](../../sources/nvidia-blog-robots-heavy-lifting-gtc-dc-2026.md) — IGX Thor SoC IEC 61508 conformity certificate (TÜV Rheinland), as NVIDIA states it.

- [Fosch-Villaronga et al. — ISO 13482 and robotic exoskeletons](../../sources/fosch-villaronga-iso13482-exoskeletons.md) — **primary source for the documented-gaps section**.
- [NVIDIA Halos for Robotics](../../sources/nvidia-halos-robotics.md) — the productized functional-safety layer ([NVIDIA Halos](../../entities/nvidia-halos.md)) + ANAB/TÜV certification pathway.
- [awesome-physical-ai (GitHub list)](../../sources/awesome-physical-ai-github.md) — the governance/standards gap that prompted this page.
- [ASIMOV Benchmark paper](../../sources/asimov-benchmark-paper.md) — argues robotics safety was "predominantly about collision avoidance and hazard reduction," and that VLM-driven robots need a **[semantic safety](../safety/semantic-safety.md)** layer the standards tradition does not cover.
- [Responsibly advancing AI and robotics](../../sources/deepmind-gemini-robotics-safety-page.md) — places the standards tradition as the *physical* layer of three.
- [Industrial AI Podcast #352 — NVIDIA's safety strategy](../../sources/industrial-ai-podcast-nvidia-safety-strategy.md) — **the source of the AI functional-safety line above**, from the convenor of ISO/IEC JTC 1/SC 42/JWG 4; also the inspection-lab mechanics and the limits of simulation as conformity evidence.
- [Safe Learning for Contact-Rich Robot Tasks (survey)](../../sources/safe-learning-contact-rich-survey.md) — standards as one of six safety-definition axes; the only exogenous one, and the only one that includes perceived safety.
- [Gemini Robotics 2: Safety Evaluations](../../sources/gemini-robotics-2-safety-report.md) — the wiki's best single map of the applicable standards: **ISO 10218:2025** (absorbing ISO/TS 15066's SRMS / hand-guiding / SSM / PFL modes), **ISO 13482** plus the **forthcoming ISO 25785-1** for humanoid and dynamically stable robots, **ISO 13855** (separation distance), **ISO 13849-1** (stop-function integrity), **IEC 60204-1** (stop categories; Category 2 retains power to hold pose).
