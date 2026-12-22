---
title: "LG Electronics Earns World's First UL 3115 Certification for Robot AI Software (LG USA Newsroom and PR Newswire)"
type: source
url: https://www.lg.com/us/newsroom/corporate/lg-electronics-earns-worlds-first-ul-3115-certification-for-robot-ai-software
local_path: raw/2026-12-22-lg-ul-3115-certification-vla.md
sha256: 1ab12f69eb56be7b4ba235aa08342de3cf64b06ac23e4051062c3df367408e05
capture: bundle
drift_check: "not re-checkable by content: the LG USA page wraps the release in shop navigation, promotions and a rotating related-content list that the capture trims, so every run reports them as inserted text (2026-12-22)"
author: LG Electronics (LG Electronics USA on PR Newswire)
published: 2026-12-14
ingested: 2026-12-22
venue: LG USA Newsroom; PR Newswire
format: "corporate press release in two copies, bundled: the LG USA Newsroom page and the PR Newswire release (https://www.prnewswire.com/news-releases/lg-electronics-earns-worlds-first-ul-3115-certification-for-robot-ai-software-302966220.html). Both dated 2026-12-14 with a Santa Clara dateline. The copies differ; differences listed on this page."
tags: [lg, lg-cloid, ul-3115, ul-solutions, certification, ai-safety, vla, groot, groot-n1-7, tennessee, clarksville, proof-of-concept, vendor-source]
---

# LG Electronics Earns World's First UL 3115 Certification for Robot AI Software (2026-12-14)

## Summary

LG says [UL Solutions](../entities/ul-solutions.md) certified its **vision-language-action (VLA) model** under **UL 3115**, an AI-safety outline UL published in October 2025, and calls it the first UL 3115 certificate for "AI software intended to be used in industrial robots". The VLA is "built on NVIDIA Isaac GR00T 1.7". The evaluation covered the model and the processes around it (data management, training, operations, governance). "Much of the evidence" came from an "initial proof of concept" with [CLOiD](../entities/lg-cloid.md) on the production line of LG's Tennessee factory. "The certification applies to LG's VLA software, not the robot's hardware." UL's own account is on [a separate page](ul-solutions-ul-3115-lg-robot-ai.md).

## Key claims (LG's)

- **What was certified**: LG's VLA software, "an AI 'brain' for robots", and "the processes used to develop and operate the software." Areas: "robustness and reliability, risk management, fairness and bias, privacy, accountability, and transparency and explainability."
- **Not certified**: "the robot's hardware".
- **Model**: built on [Isaac GR00T](../entities/nvidia-groot.md) 1.7. It works "with LG's perception, motion planning and navigation systems" and "helps robots check actions in advance and recover if an attempt fails."
- **Evidence**: the VLA "was tested while deployed on the production line at LG's Tennessee factory"; LG "completed an initial proof of concept involving its AI-powered robot, LG CLOiD™, in real-world production processes." The PR Newswire copy names the site: "LG Electronics' home appliance factory in Clarksville, Tenn."
- **Process**: LG's company-wide Responsible AI framework (risk classification, data governance checks, a pre-release red-team review, post-release issue response); LG Shield for security.
- **"World's first"** is footnoted: "Based on LG's review of publicly available information and confirmation from UL Solutions as of December 2026. The claim applies to UL 3115 certification of AI software used in industrial robots."

## Differences between the two copies

- PR Newswire repeats the lead with broader wording: "the first AI software used in **robotics and physical AI applications** to earn this certification." LG's own page and both footnotes limit it to industrial robots.
- PR Newswire adds the Clarksville location, and a paragraph saying LG became a founding member of the Consumer Technology Association's new Robotics Working Group "formed in advance of CES 2027".
- No Seoul-datelined copy was found; both copies read are datelined Santa Clara, 14 December.

## Reading it critically

- **A software and process certificate, not a certified robot.** LG says so; [UL](ul-solutions-ul-3115-lg-robot-ai.md) says the mechanical and electrical systems "require separate safety evaluations." Nothing here makes CLOiD a certified machine under any robot-safety standard (see [Robot safety standards](../concepts/robotics/robot-safety-standards.md)).
- **"Proof of concept", not deployment.** LG's word is "initial proof of concept". It gives no tasks, robot count, duration, success rate or failure data. The evidence base for the certificate is not published.
- **"First" is narrow by construction**: first UL 3115 certificate for industrial-robot AI software, by LG's own review.
- **UL's list of areas differs from LG's** (UL names human oversight and lifecycle monitoring; LG names fairness, privacy and accountability). Neither publishes the certificate or its validity period.
- The release does not say how certification survives retraining, which is the normal state of a VLA.

## Entities mentioned
- [LG CLOiD](../entities/lg-cloid.md) · [UL Solutions](../entities/ul-solutions.md) · [NVIDIA GR00T](../entities/nvidia-groot.md)

## Concepts touched
- [Robot safety standards](../concepts/robotics/robot-safety-standards.md) — UL 3115 as an AI-software certificate next to machine-safety standards.
- [VLA models](../concepts/learning/vla-models.md)

## Open questions
- Tasks, robot count, duration and results of the Tennessee proof of concept.
- Certificate scope, number and validity; what triggers re-evaluation after a model update.
