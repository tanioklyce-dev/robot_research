---
title: "FEAST: A Flexible Mealtime-Assistance System Towards In-the-Wild Personalization"
type: source
url: https://arxiv.org/abs/2506.14968
local_path: raw/FEAST_MealtimeAssistance_2506.14968v2.pdf
sha256: b42ce3d086d431b3b8a825bd372c657ffcd227efb1b199c52ddfc452e9cc0c70
project_page: https://emprise.cs.cornell.edu/feast
author: "Rajat Kumar Jenamani, Tom Silver, Ben Dodson, Shiqin Tong, Anthony Song, Yuting Yang, Ziang Liu, Benjamin Howe, Aimee Whitneck, Tapomayukh Bhattacharjee (Cornell University; University of Michigan; independent researchers)"
published: 2025-06-17
ingested: 2026-12-25
venue: "Robotics: Science and Systems (RSS) 2025, Best Paper Award; arXiv 2506.14968 (v2, 2025-06-27)"
license: CC BY-NC-SA 4.0
format: pdf
tags: [assistive-robotics, feeding, in-home, personalization, behavior-trees, llm, pddl, kinova-gen3, community-based-participatory-research, iso-13482, transparency, human-robot-interaction, cornell]
---

# FEAST: A Flexible Mealtime-Assistance System

## Summary

FEAST is a wheelchair- or stand-mounted arm that **feeds, gives drinks and wipes the user's mouth**, and that users can adjust by asking in plain language. A language model does not control the arm. It edits the settings of **behavior trees**, and each edit is checked against fixed limits before it takes effect. The system was developed with two care recipients who are co-authors, informed by a study of 21 care recipients (including those two). In five days at the two co-authors' homes it served six meals, with 18 interventions by the researchers.

## Key claims

- **What people asked for.** The 21 care recipients raised **46 types** of request. By the authors' count FEAST covers 36, [Nanavati et al. 2025](nanavati2025-feeding-out-of-lab.md) 17, and FLAIR (the food-pickup system FEAST builds on) 15.
- **How a request becomes a change:**
  1. GPT-4o turns the request into a structured edit. Malformed edits are sent back, up to three times.
  2. A separate check allows only values inside preset ranges, and only three kinds of added step: pause, wait for gesture, retract.
  3. The model summarizes the result for the user.
- **Planning above the skills is classical.** Each skill is a PDDL operator, and the Fast Downward planner orders them (put down the fork, pick up the mug, offer a drink).
- **Users can add gestures.** From a few examples the model writes a detector program. On eight gesture types it scored F1 0.90 against 0.63 without personalized parameters, tested by **three people without mobility limitations**.
- **In-home results** (six meals, two users; one meal was only a shake):

| Measure | Result |
|---|---|
| Bite pickup | 89.3% averaged over meals (106 of 122 attempts, 86.9%) |
| Bite transfer to the mouth | 93.1% averaged over meals (70 of 76, 92.1%) |
| Researcher interventions | 18, or 3 per meal: 8 web interface, 7 hardware, 2 skill, 1 personalization |
| Questions put to researchers | 20 |
| Workload (NASA-TLX, 0–100, lower is better) | 22.2 and 7.4 for the two users |

- **Both users reported more control and independence** than with their human caregiver.
- **An occupational therapist new to the system** preferred the personalized version in all 10 scenarios they devised, with 2 interventions.
- **Language-model errors happened in use.** Asked to use a button after sips, the system applied it to every tool. The user found this by asking the system about its settings, and corrected it over several tries.

## Hardware and safety

- [Kinova](../entities/kinova.md) Gen3 7-DoF arm, Robotiq 2F-85 gripper, wrist RGB-D camera, and a motorized fork with a force/torque sensor. An Intel NUC runs control at about 1 kHz; a laptop with an RTX 4090 runs the rest.
- Compliant control for transfers inside the mouth, a fork holder that **breaks away** under excess force, a silicone fork by default, limits on where a face or plate may be detected, a watchdog, and emergency stops for both user and researcher.
- The authors map the design to ISO 13482, the personal-care robot standard (printed as "13842" in places). This is **self-reported, not a certification**.

## Limits

- **Two users, both co-authors.** They knew the system, which the authors note may lower the workload scores.
- Researchers set up each scene, including table height and head-position limits, and held an emergency stop. This is supervised use, not independent use.
- Food detection mislabels mixed plates and needed hand-worded hints. Pickup runs open loop, so slipped food is missed.
- The transparency answers come from the same kind of model that makes the errors.
- No system cost is given.

## Compared with Nanavati et al. 2025

| | [Nanavati et al.](nanavati2025-feeding-out-of-lab.md) | FEAST |
|---|---|---|
| Arm | Kinova JACO, 6 DoF | Kinova Gen3, 7 DoF |
| Tasks | Feeding | Feeding, drinking, mouth wiping |
| Adjustment | Settings menu | Open-ended language, within checked limits |
| In-home test | 1 user, 5 days, 10 meals | 2 users, 5 days, 6 meals |

Both use behavior trees, a web app and co-design with community researchers, and both conclude that users recover from failures when they can take over.

## Entities mentioned

- [Kinova](../entities/kinova.md) — arm maker. [Amal Nanavati](../entities/amal-nanavati.md) — thanked for help with recruitment; author of the comparison system. [OpenAI](../entities/openai.md) — GPT-4o.
- Cornell's EmPRISE Lab, Tapomayukh Bhattacharjee, Rajat Kumar Jenamani, Tom Silver — no entity pages.

## Concepts touched

- [Assistive robotics](../concepts/robotics/assistive-robotics.md) — in-home feeding.
- [Behavior trees](../concepts/robotics/behavior-trees.md) — the structure a language model may edit.
- [Symbolic task planning](../concepts/agents/symbolic-task-planning.md) — PDDL sequencing of skills.
- [End-user robot programming](../concepts/robotics/end-user-robot-programming.md) — users reshape behavior by asking.
- [Guardrails for robot agents](../syntheses/agents/guardrails-for-robot-agents.md) — checks between a language model and a robot.
- [Robot safety standards](../concepts/robotics/robot-safety-standards.md) — a self-assessment against ISO 13482.

## Open questions

- How does it do with users who did not help build it, and without a researcher present?
- Do preset ranges stay safe when several edits combine? The paper describes checks on each change.
