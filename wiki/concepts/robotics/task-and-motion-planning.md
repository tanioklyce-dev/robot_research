---
title: Task and motion planning (TAMP)
type: concept
created: 2026-07-04
updated: 2026-12-25
sources: 14
tags: [tamp, task-planning, long-horizon, plan-skeletons, explicit-model, hybrid-planning]
---

**Task and motion planning (TAMP)** — solving long-horizon, multi-step robot tasks by combining high-level symbolic task planning (which subtasks, in what order) with low-level motion planning (how each subtask is physically executed). The classical answer to the long-horizon problem that both RL and behavior cloning still struggle with.

## Structure ([Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) §2.2)

- Low-level **operators with motion constraints** + high-level **logical relationships**, **lifted variables**, and **plan skeletons**.
- Methods categorized by how they order sequencing vs satisfying: **sequencing-first**, **satisfying-first**, **interleaved**.
- Critical weaknesses: relies on human engineering of preconditions/effects; expensive combinatorial reasoning; struggles under partial observability; cannot anticipate unprogrammed changes (§4).

## The learned-stack echo

The TAMP decomposition keeps re-emerging inside learned systems:

- **LLM-as-task-planner** — SayCan / SayPlan-style stacks (and the wiki's own [Stretch AI LLM agent](../../sources/stretch-ai-llm-agent-docs.md), [Spot + Gemini Robotics](../../sources/bostondynamics-spot-gemini-robotics.md)) put an LLM in the symbolic-planner slot and skills/policies in the operator slot — TAMP with learned components. [Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) cite SayPlan (LLM plans verified by a model with classical pose-level planning) and ReKep (VLM-generated 3D keypoint constraints guiding motion planning) as the existing hybrid successes.
- **Hierarchical world-model planning** — [HWM](../../entities/hwm.md)'s two-temporal-scale latent MPC (macro-actions → subgoals → primitive actions) is the TAMP shape rebuilt inside a learned latent space.
- **System 2 / System 1 VLAs** — [GR00T N1](../../sources/groot-n1-paper.md)-style dual systems put deliberative reasoning above a fast motor policy; the layering (deliberate → execute) is TAMP's, though without symbolic guarantees.

## Current state

Classical TAMP is mature but engineering-heavy and brittle under partial observability ([Bekris et al. 2024](../../sources/state-of-robot-motion-generation-2024.md) §4). The live research direction is hybridization: dynamically defined pre/postconditions, skill discovery, failure explanation, and LLM/VLM front-ends over classical motion-level guarantees. No pure-TAMP source is in the wiki yet; this page exists because the pattern keeps recurring in the learned stack.

## Key references

- [The State of Robot Motion Generation (Bekris et al. 2024)](../../sources/state-of-robot-motion-generation-2024.md) — §2.2 + §4.
- Garrett et al., "Integrated Task and Motion Planning" (Annual Review of Control 2021) — the standard dedicated survey; not in `raw/`.

## Related concepts

- [Motion planning](motion-planning.md) — the layer below.
- [LLM-agent architecture](../agents/llm-agent-architecture.md) — LLM-planner stacks as neo-TAMP.
- [Optimal control](optimal-control.md) — the control-theoretic substrate of the motion layer.

## TAMP inside a graph of convex sets

[GCS](graphs-of-convex-sets.md) is normally filed as a motion planner, but its combinatorial half is a task-planning surface. [Tedrake's 2024 seminar](../../sources/tedrake-gcs-foundation-models-talk.md) reports a box-shuffling instance where the right combinatorial object was **not a shortest path but a walk on the permutohedron** — because the order the boxes move in does not matter, so the network-flow problem underneath is a different one.

The generalizable move, stated twice in that talk: **shrink your sets to points and ask which classical network-flow problem you are left with.** If that flow has a strong convex formulation, its GCS extension — same combinatorics, now with continuous variables in each vertex — is likely to inherit the tightness. If it is NP-hard with only approximations (TSP), GCS will not rescue it.

That is a different integration story than the classical TAMP stack's: instead of a symbolic layer *calling* a motion planner, the discrete and continuous problems are **one optimization**, and the plan skeleton falls out of the same relaxation that produces the trajectory. It also inherits GCS's per-query optimality certificate, which is a rare thing for a task planner to be able to report.

## TAMP as a demonstration generator (2026-11-07)

[ToyBlocks](../../entities/toyblocks.md) uses TAMP not to control the deployed robot but to **manufacture training data**. A planner sequences RL-trained and motion-planned skills, using privileged simulator state, and each executed plan becomes a labelled long-horizon demonstration. Hundreds of plans run in parallel on one GPU at up to 24× real time, and 85,336 demonstrations were released. The planner's task specifications double as the **progress metric** at evaluation time ([ToyBlocks (Ai2 blog)](../../sources/ai2-toyblocks-blog.md)). This is the learned-stack echo above turned around: classical TAMP is the teacher, and a VLA or VLM-plus-policy hierarchy is the student.

### The repo, and TAMP as the DAgger expert

The released engine ([allenai/ToyBlocks](../../sources/allenai-toyblocks-github.md)) makes the mechanism concrete. A *vendored* FF planner plans each of ~256 environments per GPU from its own symbolic state, in milliseconds on the CPU. Skills execute batched on a cuRobo v2 solver pool, and after every skill its PDDL effect is **checked against the live simulation**: on failure the environment restores a snapshot and retries, then re-plans. **TAMPER** (*"TAMP Expert Relabeling"*) closes the loop as DAgger with a TAMP expert. The states where a learned policy failed are captured just before auto-reset, FF and cuRobo replan from the scene read off each state toward the episode's goal, and the new demonstrations feed retraining. That is the classic weakness of planner-generated imitation data (the student never sees its own mistakes) handled with the same planner.

## NVIDIA's perception-guided and GPU variants (2026-11-10)

An [R²D² digest](../../sources/nvidia-r2d2-perception-guided-tamp-blog.md) collects five projects. OWL-TAMP and VLM-TAMP let a VLM propose constraints or plans that simulation and motion planning check. VLM-TAMP handles kitchen tasks of 30–50 actions. NOD-TAMP swaps explicit object models for learned descriptors. cuTAMP optimises thousands of candidate solutions in parallel on the GPU, solving packing and stacking in seconds. Fail2Progress generates data resembling observed failures to retrain skills.

## Mentioned in

- [Kingston, Moll & Kavraki 2018](../../sources/kingston-2018-constrained-motion-planning.md) — changing constraints mid-task framed as a discrete choice above geometric planning; no general solution in 2018.
- [Science Robotics Viewpoint (Duong & Kavraki 2026)](../../sources/kinodynamic-planning-viewpoint-science-robotics.md) — argues that millisecond planning with dynamics could give the task level quick feasibility checks, and let deadlines and multi-robot timing be enforced in the motion plan. A proposal, not a result.
- [The State of Robot Motion Generation (Bekris et al. 2024)](../../sources/state-of-robot-motion-generation-2024.md)
- [Planning with Graphs of Convex Sets (in the age of foundation models)](../../sources/tedrake-gcs-foundation-models-talk.md) — the permutohedron instance and the network-flow heuristic.
- [Think Fast and Far — ROP-RAS3](../../sources/think-fast-and-far-rop-ras3-paper.md) — Shelf-Move (7-DoF arm, four movable obstacles, 35-D, 1,500-step horizon): TAMP under partial observability with no symbolic layer, 70% vs 10% for the best baseline.
- [ToyBlocks (Ai2 blog)](../../sources/ai2-toyblocks-blog.md) — TAMP over RL and motion-planned skills as a parallel demonstration generator and progress metric.
- [allenai/ToyBlocks](../../sources/allenai-toyblocks-github.md) — vendored FF + cuRobo v2 with verify/retry/replan as a data engine; TAMPER relabels policy failures with the TAMP expert.
- [R²D²: perception-guided TAMP](../../sources/nvidia-r2d2-perception-guided-tamp-blog.md) — OWL-, VLM- and NOD-TAMP, cuTAMP, Fail2Progress.
