---
title: "Rice research on ultrafast kinodynamic planning unfolds exciting opportunities for robotics"
type: source
url: https://news.rice.edu/news/2026/rice-research-ultrafast-kinodynamic-planning-unfolds-exciting-opportunities-robotics
drift_check: "not re-checkable by script; news.rice.edu answers its request headers with HTTP 406 (plain curl with an HTML Accept header works)"
local_path: raw/2026-12-25-rice-news-ultrafast-kinodynamic-planning.md
sha256: f55cb9e6dc4859677008a018140ed057c7e387cac9f19b9fdcd619be928dbe2e
author: Rice News (Rice University)
published: 2026-12-21
ingested: 2026-12-25
venue: university press release
format: html
tags: [motion-planning, kinodynamic-planning, differential-flatness, press-release, science-robotics, viewpoint, rice, kavraki-lab]
---

# Rice research on ultrafast kinodynamic planning unfolds exciting opportunities for robotics

## Summary

A Rice University press release about a **Viewpoint** (a perspective article, not a results paper) in *Science Robotics*' 10th anniversary special issue: Thai Duong and [Lydia Kavraki](../entities/lydia-kavraki.md), "Efficient sampling-based kinodynamic planning: Emerging opportunities for robotics". It argues that differential flatness plus CPU parallelism removes the long-standing slowness of planning under dynamics, and says the article outlines **seven research frontiers**. The method and measurements are in the group's earlier paper, [FLASK](flask-kinodynamic-planning-paper.md); cite that for any number.

> [!note] The Viewpoint itself was not read
> The publisher's page refused the fetch (HTTP 403). Crossref gives vol. 11, issue 121, article eael2794, published 2026-12-09, DOI 10.1126/scirobotics.ael2794. Its abstract says the authors "argue that recent advances in the field warrant a revisit of kinodynamic planning techniques and their theoretical guarantees". Everything below is the press release's account.

## Key claims (Rice's)

- **Why it matters:** geometric planners ignore dynamics. That can work at low speed; at higher speeds the controller struggles to follow the path, risking collisions or motors pushed past their maximum speeds.
- **Why it was slow:** many planners sample controls and simulate forward, giving winding trajectories and planning times that "typically run to several seconds".
- **What changed:** for differentially flat systems, a feasible polynomial between two points is computed directly and checked "in the nanosecond range"; whole plans take milliseconds on "cheap and widely available computers with CPUs only".
- **Scope:** robot arms, ground robots, quadrotors, mobile and aerial manipulators, and soft robot arms.

## Directions named

The release says seven but does not number them. Those it describes:

- Turning existing geometric planners into kinodynamic versions, including on edge devices with limited compute.
- Building roadmaps of feasible motions in advance and reusing them across tasks.
- Multi-robot coordination: trajectories already carry timing, so two arms lifting one object can stay in sync without separate scheduling software.
- Tasks with stringent constraints, such as carrying an open cup of water without spilling.
- More robots: self-balancing two-wheeled robots, and robots with learned neural-network dynamics.

These are **proposals, not results**. In the [FLASK paper](flask-kinodynamic-planning-paper.md) the hardware evidence is one UR5 arm; the rest is simulation of a unicycle, quadrotors and a Franka arm.

## Entities mentioned

- [Lydia Kavraki](../entities/lydia-kavraki.md) — University Professor; director of Rice's Ken Kennedy Institute.
- Thai Duong — postdoctoral researcher, Rice Computer Science; first author of both papers. No entity page.

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md)

## Open questions

- What are the seven frontiers in the authors' own list?
- Edge devices are named as an opportunity. Is there any measurement on one?
