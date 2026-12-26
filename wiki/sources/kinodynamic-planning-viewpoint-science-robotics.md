---
title: "Efficient sampling-based kinodynamic planning: Emerging opportunities for robotics"
type: source
url: https://www.science.org/doi/10.1126/scirobotics.ael2794
local_path: raw/scirobotics.ael2794.pdf
sha256: 3600a31cc40ddbe8310e6226bccbcc7a0d2d31a0ab38c986379bfeb1b8580cd6
drift_check: "journal article with a DOI; science.org refuses scripted fetches (HTTP 403)"
author: "Thai Duong, Lydia E. Kavraki (Rice University)"
published: 2026-12-09
ingested: 2026-12-25
venue: "Science Robotics 11(121), eael2794 (Viewpoint)"
format: pdf
tags: [motion-planning, kinodynamic-planning, differential-flatness, sampling-based-planning, task-and-motion-planning, viewpoint, science-robotics, rice, kavraki-lab]
---

# Efficient sampling-based kinodynamic planning: Emerging opportunities for robotics

> [!note] Local-only file
> The PDF is a copyrighted journal article and is not committed to this repository. On a clone, `check_source_drift.py` reports its `local_path` as unresolved, which is expected.

## Summary

A six-page **Viewpoint**: an argument and a research agenda, with no new experiments. Planning under dynamics has been slow because joining two states means solving a two-point boundary value problem (BVP), so most planners sample controls and simulate forward instead, wander, and take seconds. The authors argue that their own [FLASK](flask-kinodynamic-planning-paper.md) work largely removes this bottleneck for *differentially flat* robots, and that the field should therefore revisit sampling-based planning with dynamics. They set out seven opportunities, several of which are also plain statements of what FLASK does not yet do.

## The seven opportunities

| # | Opportunity | What is missing today, per the authors |
|---|---|---|
| 1 | Revisit the planners and their guarantees; convert geometric planners into kinodynamic ones, "even on edge devices" | "More effort is needed to rigorously examine and analyze" completeness and asymptotic optimality. Sampling and edge-selection techniques should be redesigned for flat space. |
| 2 | Hardware acceleration, including GPUs | FLASK uses CPU parallelism only. GPU planning is "mostly limited to geometric planning" (citing cuRobo). |
| 3 | Roadmaps built in advance and reused | Most kinodynamic planners are trees. Roadmaps have been limited to simple systems. |
| 4 | Feed [task planning](../concepts/robotics/task-and-motion-planning.md): quick feasibility checks, deadlines and durations, timing between robots | Multi-robot work mostly times a geometric path afterwards or uses a scheduler. |
| 5 | Constrained motion: a cup held upright, two robots carrying one object | Flatness-based planners "currently do not consider any manifold constraints", which "many manipulation tasks" require. |
| 6 | More robots: partially flat systems (cartpole, Segway), learned dynamics that preserve flatness | Extending beyond fully flat systems "remains an open question". |
| 7 | Compare and combine with optimization- and search-based planners | A "comprehensive comparison" and "additional ablation studies are necessary". |

## Key claims

- Differential flatness holds for manipulators, ground robots, quadrotors, slider-pusher systems, mobile and aerial manipulators, gantry systems and soft robot arms; each is cited to prior work.
- Earlier flatness-based planners were limited to low-dimensional systems with simple collision shapes, "without rigorous proofs of completeness and optimality".
- Because the joining paths are polynomials, they add "almost no overhead compared to geometric planning". No measurement is given here.

## Reading it

- **It is the authors assessing their own method.** The speed evidence is FLASK's.
- **It is more cautious on theory than the FLASK abstract.** The paper offers "theoretical guarantees on probabilistic exhaustivity and asymptotic optimality"; the Viewpoint says exhaustivity "has paved the way" and that the completeness and optimality analysis still needs rigorous work.
- **Opportunity 5 is the important gap for household manipulation.** Keeping a cup level, or holding an object with two arms, is not covered by the current method. The coordination benefit in opportunity 4 is about *timing*; the shared-object constraint is still open.
- **Edge devices are a prospect, not a result.** No edge measurement appears here or in the FLASK paper.

## Entities mentioned

- [Lydia Kavraki](../entities/lydia-kavraki.md). Thai Duong has no entity page.

## Concepts touched

- [Motion planning](../concepts/robotics/motion-planning.md)
- [Task and motion planning](../concepts/robotics/task-and-motion-planning.md)

## Related sources

- [FLASK](flask-kinodynamic-planning-paper.md) — the method and all measurements.
- [Rice News](rice-news-kinodynamic-planning-viewpoint.md) — press release about this article.

## Open questions

- Can the closed-form connection survive a manifold constraint, or does projection onto the manifold break it? The [2018 survey](kingston-2018-constrained-motion-planning.md) sets out the options.
- How does flatness-based planning compare with cuRobo and [GCS](../concepts/robotics/graphs-of-convex-sets.md) on shared problems? The authors call for such a study.
