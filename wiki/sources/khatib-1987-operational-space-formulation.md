---
title: "A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation (Khatib, 1987)"
type: source
url: https://ieeexplore.ieee.org/document/1087068
doi: 10.1109/JRA.1987.1087068
fetch_url: https://khatib.stanford.edu/publications/pdfs/Khatib_1987_RA.pdf
local_path: raw/Khatib_1987_RA.pdf
sha256: 65d6640de72f2e177c1fd780b3aa81fa142be867304adc74bfdd4cf3535a8547
author: Oussama Khatib
affiliation: Artificial Intelligence Laboratory, Computer Science Department, Stanford University
published: 1987-02 (manuscript received 1985-08-06, revised 1986-05-29)
ingested: 2026-12-22
venue: "IEEE Journal of Robotics and Automation, vol. RA-3, no. 1, February 1987, pp. 43–53"
format: pdf (scanned page images, no text layer)
tags: [operational-space-control, osc, khatib, force-control, hybrid-position-force, redundancy, null-space, dynamically-consistent-inverse, kinematic-singularities, task-space-dynamics, puma-560, stanford, foundational, historical, classical-robotics]
---

# A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation

> [!note] Ingest depth
> Read in full, all 11 pages (journal pp. 43–53), as page images: the file is a scan with no text layer, so `pdftotext` returns nothing. Equations below were transcribed by eye and are numbered as in the paper. The local file is byte-identical to the copy served from the author's Stanford publications page on 2026-12-22 (`fetch_url`).

## Summary

The origin paper for [operational space control](../concepts/robotics/operational-space-control.md), cited by name on several pages of this wiki before it was read. It is a **dynamics** paper before it is a control paper. Its first move is to write the equations of motion of the *end-effector* itself, in the coordinates the task is specified in, so that the end-effector has its own inertia matrix, its own Coriolis and centrifugal forces and its own gravity term. Control then consists of choosing a force on that object, and joint torques follow from `Γ = Jᵀ(q) F`.

On that base the paper builds four things: (1) a **motion controller** that decouples the end-effector into a unit mass; (2) a **unified motion and force controller**, using generalized task specification matrices to choose which directions are position-controlled and which are force-controlled; (3) the extension to **redundant manipulators**, including the generalized inverse of the Jacobian that is consistent with the dynamics, and the null-space decomposition of joint torques; (4) a treatment of **kinematic singularities** as local redundancy.

It reports an implementation on a PUMA 560 at a **200 Hz** servo rate with dynamics updated at **100 Hz**.

What the paper does **not** contain is the form in which the wiki mostly meets it: there is no quadratic program and there are no inequality constraints. See [What is not in the paper](#what-is-not-in-the-paper).

## Key claims

### The argument for working in task space (§I)

- Joint-space dynamic models describe the interaction between joint motions. They do not describe *"how motions along different axes are interacting, and how the apparent or equivalent inertia or mass of the end-effector varies with configurations and directions"* (p. 43).
- Force control had *"generally been based on kinematic and static considerations."* In motion the end-effector is subject to inertial, centrifugal and Coriolis forces, and contact force in one direction *"can be strongly affected by the forces of coupling created by the end-effector motion"* in the orthogonal subspace (p. 43).
- Prior force-control methods named: accommodation (Whitney), joint compliance (Paul & Shimano), active stiffness (Salisbury), **impedance control (Hogan 1981)**, hybrid position/force control (Raibert & Craig 1981).

### Task specification (§II)

- Position specification matrix `Σ_f = diag(σ_x, σ_y, σ_z)` with binary entries, in a task frame whose z axis is aligned with the force to be applied; force specification `Σ̄_f = I − Σ_f` (eqs. 1–2). The same for rotations and moments.
- **Generalized task specification matrices** `Ω` and `Ω̄` (eqs. 3–4) rotate those selections back into the base frame `R₀`. Stated motivation: do the selection *"in the same coordinate frame … where the manipulator geometric, kinematic, and dynamic models are formulated,"* which is cheaper in real time (p. 45).
- `Ω` and `Ω̄` may be constant, configuration-varying or time-varying, e.g. keeping a normal force on a nonplanar surface while moving.

### End-effector equations of motion (§III)

- With operational coordinates `x = G(q)` and `δx = J(q) δq`, the kinetic energy is `T = ½ ẋᵀ Λ(x) ẋ` (eq. 10) and the end-effector dynamics are

  `Λ(x) ẍ + μ(x, ẋ) + p(x) = F` (eq. 14)

- Relation to the joint-space model `A(q) q̈ + b(q, q̇) + g(q) = Γ` (eq. 17):
  - `Λ(x) = J⁻ᵀ(q) A(q) J⁻¹(q)` (eq. 18)
  - `μ(x, ẋ) = J⁻ᵀ(q) b(q, q̇) − Λ(q) h(q, q̇)`, with `h = J̇ q̇` (eqs. 21, 24)
  - `p(x) = J⁻ᵀ(q) g(q)` (eq. 25)
- `Γ = Jᵀ(q) F` (eq. 28) is called *"the fundamental relationship between operational and joint forces consistent with the end-effector and manipulator dynamic equations"* and *"the basis for the actual control of manipulators in operational space."*

### Motion control (§IV)

- Nonlinear dynamic decoupling: `F = Λ̂ F*_m + μ̂ + p̂` (eqs. 29–30). With perfect estimates the end-effector *"becomes equivalent to a single unit mass"* in the `m₀`-dimensional task space.
- On the unit mass, a PD law with feedforward: `F*_m = ẍ_d − k_p (x − x_d) − k_v (ẋ − ẋ_d)` (eq. 31).
- For large motions to a goal where no path is required, a velocity-saturated law (eqs. 32–33): `F*_m = −k_v (ẋ − ν ẋ_d)`, `ẋ_d = (k_p / k_v)(x_d − x)`, `ν = min(1, V_max / √(ẋ_dᵀ ẋ_d))`. The end-effector travels in a straight line at `V_max` except while accelerating and decelerating. The paper says this is *"particularly useful when used in conjunction with the gradient of an artificial potential field for collision avoidance."*
- Joint-torque form: `Γ = Jᵀ Λ F*_m + B̃(q)[q̇q̇] + C̃(q)[q̇²] + g(q)` (eq. 41), with the Coriolis and centrifugal terms split into configuration-dependent coefficient matrices and velocity products.
- **Two-level architecture.** Because the coefficients `Λ, B̃, C̃, g` depend only on configuration, they can be recomputed more slowly than the servo: a *"low rate dynamic parameter evaluation level"* and a *"high rate servo control level"* (p. 48).

### Unified motion and force control (§V)

- `F = F_m + F_a + F_ccg` (eq. 45), with `F_m = Λ₀ Ω F*_m`, `F_a = Ω̄ F*_a + Λ₀ Ω̄ F*_s`, `F_ccg = b̃₀ + g` (eq. 46). `F*_s` is velocity damping acting in the force-controlled directions.
- Orientation: the selection matrices are compatible only with instantaneous angular rotations, not with Euler angles, direction cosines or Euler parameters. Hence the **basic Jacobian** `J₀(q)`, defined independently of the orientation representation, with `J = E_{x_r} J₀` (eqs. 42–43).
- **Impact transition control** (eq. 48): during the transition from free motion to contact the force command is pure damping, `F_a = Λ₀ Ω̄ F*_s`, to dissipate impact energy. Duration *"typically on the order of tens of milliseconds."*

### Redundant manipulators (§VI and the first §VII)

- End-effector coordinates no longer form a generalized coordinate system for the whole mechanism, but the end-effector's own equations of motion still exist: `Λ_r(q) ẍ + μ_r + p_r = F` (eq. 50), with

  `Λ_r(q) = [J(q) A⁻¹(q) Jᵀ(q)]⁻¹` (eq. 51)

  called a *pseudo-kinetic energy matrix*.
- `J̄(q) = A⁻¹(q) Jᵀ(q) Λ_r(q)` (eq. 52) is *"a generalized inverse of the Jacobian matrix corresponding to the solution that minimizes the manipulator's instantaneous kinetic energy."*
- **Lemma** (eq. 55): the end-effector is subjected to `F` if and only if

  `Γ = Jᵀ(q) F + [I_n − Jᵀ(q) J̄ᵀ(q)] Γ₀`

  for arbitrary `Γ₀`. Joint forces of the second form *"correspond in fact to a null operational force vector."*
- **Uniqueness** (eqs. 56–57): if a decomposition built on some other generalized inverse `P(q)` leaves the end-effector subjected only to `F` for every `Γ₀`, then `P` is equivalent to `J̄`. The inertia-weighted inverse is the only one for which null-space torques produce no end-effector acceleration.
- **Stability.** Under the task-space law alone the dissipation matrix `D(q) = −k_v Jᵀ Λ_r J` is negative *semi*definite of rank `m` (eqs. 59–61). The task converges while the arm can keep moving in its null space. Fig. 4(a) shows this on a simulated 3-DoF planar arm whose end-effector is already at the goal and whose joints start at 0.5 rad/s.
- **Fix** (eqs. 63–68): joint damping `Γ_s = −k_vq A(q) q̇` projected into the null space, rewritten so that *"the evaluation of the generalized inverse of the Jacobian matrix is avoided."* `D(q)` becomes negative definite and the system asymptotically stable (Fig. 4(b)).
- Full command for a redundant arm with force control: eq. 69.

### Kinematic singularities (the second §VII; the abstract calls it §VIII)

- At a singular configuration the end-effector *"presents infinite inertial mass for displacements or infinite inertia for rotations"* along the singular direction, and stays free in the orthogonal subspace.
- The determinant of the Jacobian factors into terms `s(q)`, each tied to a type of singularity (two links aligned, two joint axes aligned). Neighbourhood: `D_s = {q : |s(q)| ≤ s₀}` (eq. 70).
- **Approach:** inside `D_s`, treat the arm as *redundant* with respect to end-effector motion in the subspace orthogonal to the singular direction, and use joint forces from the associated null space to control motion along the singular direction. The sign of the desired rate of change of `s(q)` chooses which of the two postures the arm leaves the singularity in.
- Demonstrated only in simulation, on a 2-DoF arm (Fig. 5).

### Implementation and results (§IX)

- Implemented in **COSMOS** (*Control in Operational Space of a Manipulator-with-Obstacles System*) on a **PUMA 560** with wrist and finger sensing. Operations performed: contact, slide, insertion, compliance.
- On the **NYMPH** multiprocessor (four National Semiconductor 32016 microprocessors): **low-level servo rate 200 Hz, high-level dynamics rate 100 Hz**.
- Impact transition control eliminated bounces on a highly stiff surface at end-effector normal velocities up to **4.0 in/s**.
- Square-wave force input: rise times **under 0.02 s**, steady force errors **under 12 percent**, *"despite the limitations in controlling the manipulator joint torques."*
- *"Accurate identification of the PUMA 560 dynamic parameters has contributed to a nearly perfect dynamic decoupling of the end-effector."*
- No plots or tables of the hardware results are given in this paper; it refers to the author's ICRA 1986 paper (its ref. [19]) for experimental detail.

## What is not in the paper

> [!note] The QP and the hard constraints are later additions
> The wiki's [operational space control](../concepts/robotics/operational-space-control.md) page is mostly about a constrained quadratic program solved every control tick, with joint limits and collision avoidance as hard constraints. None of that is here. The 1987 controller is a **closed-form** torque law (eqs. 41, 47, 67, 69). The paper's one sentence on limits is: *"Joint constraints, collision avoidance [12], [15], and control of manipulators' postures can be naturally integrated in this framework"* (p. 52), where the cited works are the artificial potential field papers. A potential field is a **force added to the command**, which in the vocabulary of the concept page is a cost, not a constraint.
>
> The paper also does not use the null space for a secondary *task*. Its only use of null-space torque is damping, to stabilize the internal motion, and motion along a singular direction. Posture control is named as something that can be integrated, without a formulation.

Also absent: any stability analysis of the contact case, any treatment of model error beyond the remark that robust and adaptive structures can be placed on the decoupled system, and any hardware result for the redundant or singular cases.

## Reading notes

*Analysis by the wiki, not claims of the paper.*

- **The inertia weighting is the content of the redundancy result.** A plain pseudo-inverse of `J` gives a null-space projector that is kinematically correct and dynamically wrong: torques sent through it accelerate the end-effector. Eq. 57 says there is exactly one weighting that does not, and it is the joint-space inertia `A(q)`. Any implementation that claims a secondary objective *"without disturbing the primary task"* at the torque level is relying on this, whether or not it says so.
- **The semidefinite `D(q)` is a general warning about task-space control of redundant arms.** Damping the task does not damp the robot. Fig. 4(a) is an arm with zero task error swinging its elbow.
- **The control law presumes torque you can command and a model you can trust.** The reported force errors come with a caveat about PUMA joint-torque control, and the "nearly perfect" decoupling is credited to parameter identification. Position-controlled arms cannot run eq. 41; they run the velocity-level relative (differential inverse kinematics), which keeps the Jacobian and drops `Λ`. That is controller 1 of the two described in the [Diffusion Policy](diffusion-policy-paper.md) appendix.
- **The two-level split is an early statement of a rate hierarchy.** Model terms at 100 Hz under a 200 Hz servo, justified by configuration changing more slowly than the mechanism dynamics. The [control-rate ladder](../syntheses/platforms/control-rate-ladder.md) records the same structure in current stacks at about 1 kHz. The Diffusion Policy haptic controller also runs at 200 Hz; that is a coincidence of numbers, not a lineage.
- **Hybrid position/force control is subsumed, not replaced.** `Ω` and `Ω̄` are Raibert & Craig's selection matrices expressed in the base frame, and what the paper adds is the dynamics multiplying them: `Λ₀` appears on the motion directions and on the damping in the force directions.

## Document notes

- Two sections are headed **VII** (*Control of Redundant Manipulators* and *Singular Configurations*); the abstract and §III refer to the latter as Section VIII, and the summary is numbered IX. Eq. 28 is reprinted in §VI under its original number.
- Funding as stated: National Science Foundation and the Systems Development Foundation.
- The PDF is a 2001 re-distillation of a scan (11 PDF pages, the last holding only references and the author's biography).

## Entities mentioned

- [Oussama Khatib](../entities/oussama-khatib.md) — sole author. **New page from this ingest.**
- Without pages: **PUMA 560** (Unimation; the experimental arm), **COSMOS** (the manipulator programming system), **NYMPH** (the Stanford multiprocessor), Neville Hogan (impedance control, ref. [9]), Marc Raibert and John Craig (hybrid position/force control, ref. [28]), Jean-Jacques Slotine (co-author of ref. [32], robust control in operational space).
- Acknowledged: Brian Armstrong, Harlyn Baker, Joel Burdick, Bradley Chen, John Craig, Ron Fearing, Jean Ponce, Shashank Shekhar.

## Concepts touched

- [Operational space control](../concepts/robotics/operational-space-control.md) — this is its primary source.
- [Impedance and admittance control](../concepts/robotics/impedance-control.md) — named among the prior force-control methods; the two share the task-space framing and differ in what is regulated.
- [Whole-body control](../concepts/robotics/whole-body-control.md) — the null-space decomposition of eq. 55 is what task-priority WBC generalizes to many tasks and a floating base.
- [Gravity compensation](../concepts/robotics/gravity-compensation.md) — `g(q)` is added in joint space in every command vector; `p(x) = J⁻ᵀ g(q)` is its task-space image.
- [Contact-rich manipulation](../concepts/robotics/contact-rich-manipulation.md) — contact, slide, insertion and compliance operations; impact transition control.
- [Motion planning](../concepts/robotics/motion-planning.md) — artificial potential fields, cited here as the companion method for collision avoidance.
- [Safety filters for learned policies](../concepts/robotics/safety-filters.md) — built on this formulation, with the constraint machinery added later.

## Open questions

- **Where did the QP enter?** The wiki holds the 1987 closed form and the 2020s constrained QP, and nothing in between. The intermediate literature (task-priority and hierarchical QP control, the whole-body operational space work of the 2000s) is not ingested, so the concept page's "modern implementations pose it as a QP" has no source for *when* or *by whom*.
- **How much of the dynamics do deployed stacks keep?** The differential-IK envelope drops `Λ` entirely; [OSCBF](oscbf-paper.md) keeps full second-order dynamics. Whether the difference is measurable in task success on a Franka-class arm under a 10 Hz learned policy is not answered by any source here.
- **Does the singularity method survive on hardware?** It is shown on a 2-DoF simulation. OSCBF, 38 years later, handles the same problem by staying out of the neighbourhood (a barrier on the manipulability index) and does not attempt to control through it.
- **The artificial potential field paper** (Khatib, *Real-time obstacle avoidance for manipulators and mobile robots*, ICRA 1985 / IJRR 1986) is the companion primary and is not ingested.
