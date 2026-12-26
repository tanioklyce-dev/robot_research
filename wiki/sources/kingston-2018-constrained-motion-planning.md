---
title: "Sampling-Based Methods for Motion Planning with Constraints"
type: source
url: https://doi.org/10.1146/annurev-control-060117-105226
local_path: raw/Kingston2018_ConstrainedSamplingBasedPlanning_preprint.pdf
sha256: d28ba684880bbd9b6cbdf5db88da3a56cec39044cf85781be8c178876bc7305c
fetch_url: https://www.kavrakilab.org/publications/kingston2018sampling-based-methods-for-motion-planning.pdf
author: "Zachary Kingston, Mark Moll, Lydia E. Kavraki (Rice University)"
published: 2018
ingested: 2026-12-25
venue: "Annual Review of Control, Robotics, and Autonomous Systems 1:159–185 (2018)"
license: "© Annual Reviews, all rights reserved; local copy not redistributed"
format: pdf
tags: [motion-planning, sampling-based-planning, constrained-planning, constraint-manifold, projection, atlas, closed-chain, bimanual-manipulation, task-constraints, survey, robonaut-2, ompl, rice, kavraki-lab]
---

# Sampling-Based Methods for Motion Planning with Constraints

> [!note] Edition read
> The authors' accepted manuscript from the lab's site, not the typeset article. It carries the publisher's copyright line, so the file is kept locally and is not in the repository.

## Summary

A survey of how to plan when the robot must **obey a rule along the whole path**: keep a cup level, turn a valve about its axis, hold one object with two hands. Such a rule confines the robot to a thin surface inside its configuration space. A random sample lands on that surface with probability zero, and a straight line between two valid points leaves it. Every method must therefore supply two things: a way to **sample** on the surface and a way to **move** along it. The survey sorts the methods into five families by complexity and finds no consensus on which suits which problem.

## Key claims

- **The setup.** A constraint function `F(q) = 0` with `k` equations cuts an `n`-joint robot down to a surface of dimension `n − k`. The survey treats geometric constraints only, not velocity or force.

| Family | Idea | Strength | Weakness |
|---|---|---|---|
| Relaxation | Accept small violations, giving the surface some thickness | Any planner works unchanged | Slow, like a narrow passage; the controller must absorb the error |
| Projection | Pull each sample back to the surface iteratively | Easy to implement, widely used, probabilistically complete for RRT-like planners | Solves equations at every step; can miss tightly curved regions |
| Tangent space | Step along the local flat approximation | Good for nearly linear constraints, such as those on the hand | Drifts where curvature is high; fails at singularities |
| Atlas | Keep the flat patches and build a map of the surface | Handles complex, curved surfaces; probabilistically complete | Hard to implement; little gain when only a few equations apply |
| Reparameterization | Find coordinates in which every point is valid | Any planner works in the new space | Precomputation; limited to particular mechanisms |

- **Offline sampling** is a separate option: build a database of valid poses first. It suits constraints that belong to the robot, such as balance, and adapts poorly to change.
- **The planner and the constraint method can be separated.** Hiding the constraint inside the space representation lets almost any sampling-based planner be used. In one closed-chain example, changing the planner was orders of magnitude faster than the usual RRT-Connect.
- **Optimization turns rules into costs.** Penalty methods soften hard constraints, and tuning them gets difficult with many joints, clutter or several constraints.
- **Open in 2018:** relative merits of the families, switching between constraints (grasp, release, step), and the forces that constraints imply.

## Why it matters here

The [Science Robotics Viewpoint](kinodynamic-planning-viewpoint-science-robotics.md) lists constraints like these as something fast planning with dynamics does not yet handle, and [cuRobo](curobo-technical-report.md) reports only a preliminary trial. Many household tasks have them: carrying a drink, opening a drawer, lifting a tray with two arms. This survey is the map of what a fast planner would need to add.

## Entities mentioned

- [Lydia Kavraki](../entities/lydia-kavraki.md) — senior author.
- Zachary Kingston, Mark Moll; NASA's Robonaut 2, the running example — no entity pages.

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md) — planning under task constraints.
- [Task and motion planning](../concepts/robotics/task-and-motion-planning.md) — switching between constraint sets is framed as a discrete choice above geometric planning.

## Open questions

- Which family fits vectorized planners best? Projection iterates a varying number of times per sample, which sits awkwardly with SIMD. This is the wiki's reading; the survey predates the question.
- What has changed since 2018? Later work on constrained planning is not ingested.
