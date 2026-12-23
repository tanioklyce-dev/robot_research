---
title: Oussama Khatib
type: entity
subtype: person
created: 2026-12-22
updated: 2026-12-22
sources: 3
tags: [oussama-khatib, stanford, operational-space-control, artificial-potential-fields, force-control, redundancy, classical-robotics, researcher]
---

**Oussama Khatib** — Stanford roboticist; author of the [operational space formulation](../concepts/robotics/operational-space-control.md) and of the artificial potential field method for collision avoidance.

## Background, as stated in 1987

From the author biography printed with the [1987 paper](../sources/khatib-1987-operational-space-formulation.md):

- Docteur-Ingénieur in Automatique et Système, École Nationale Supérieure de l'Aéronautique et de l'Espace (Toulouse), 1980.
- In robotics since 1976, when he joined the Centre d'Étude et de Recherche de Toulouse, where he *"developed the foundation of the operational space formulation and the artificial potential field concept for robot manipulator control and collision avoidance."*
- At Stanford since 1981; in 1987 a Senior Research Associate at the Artificial Intelligence Laboratory, Computer Science Department.

> [!note] Later career not asserted here
> His positions and work after 1987 are not stated in any ingested source and are left out. What the wiki can say from its own sources is that he is still publishing from Stanford: he is a co-author of the [TidyBot++ paper](../sources/tidybot-plus-plus-paper.md) (2024).

## In this wiki

| Work | Role | What it is |
|---|---|---|
| [A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation](../sources/khatib-1987-operational-space-formulation.md) (IEEE J. Robotics and Automation, 1987) | sole author | End-effector equations of motion in task space; unified motion and force control; the inertia-weighted generalized inverse and null-space torque decomposition for redundant arms; singularities treated as local redundancy. PUMA 560, 200 Hz servo. |
| [TidyBot++](../sources/tidybot-plus-plus-paper.md) (2024) | co-author | Open-source holonomic mobile manipulator. |

Cited, without being an author of the source:

- [OSCBF](../sources/oscbf-paper.md) builds control barrier functions into an operational space controller and cites both the 1987 formulation and the 1986 potential-field work.
- The [Diffusion Policy paper](../sources/diffusion-policy-paper.md) names "Operational Space Control (Khatib 1987)" as the formulation of its haptic-teleoperation torque controller.
- [Arash Ajoudani](arash-ajoudani.md)'s page records him as a co-author of the 2018 human–robot collaboration survey; that survey is not ingested.

## Not ingested

- *Real-time obstacle avoidance for manipulators and mobile robots* (ICRA 1985; IJRR 1986), the artificial potential field paper.
- The 1980 Toulouse thesis (*Commande dynamique dans l'espace opérationnel des robots manipulateurs en présence d'obstacles*), which the 1987 paper cites as the source of most of its derivations.

## Related

- [Operational space control](../concepts/robotics/operational-space-control.md)
- [Whole-body control](../concepts/robotics/whole-body-control.md)
- [Marco Pavone](marco-pavone.md) — senior author of OSCBF, the wiki's most direct descendant of this work.
- [Jeannette Bohg](jeannette-bohg.md) — co-author on TidyBot++.

## Mentioned in

- [Khatib 1987 — the operational space formulation](../sources/khatib-1987-operational-space-formulation.md)
- [TidyBot++ paper](../sources/tidybot-plus-plus-paper.md)
- [OSCBF paper](../sources/oscbf-paper.md)
