---
title: Microduck
type: entity
subtype: robot
created: 2026-08-27
updated: 2026-11-29
sources: 16
tags: [microduck, isaac-lab, newton, microduck-arena, pollen-robotics, hugging-face, biped, reinforcement-learning, sim-to-real, mjlab, dynamixel, rk3566, consumer-robotics, education]
---

**Vendor page:** [pollen-robotics.com/microduck](https://pollen-robotics.com/microduck/) · **Code:** [`pollen-robotics/microduck`](https://github.com/pollen-robotics/microduck) (runtime, Rust) · [`pollen-robotics/microduck_rl`](https://github.com/pollen-robotics/microduck_rl) (training, Python)

**Microduck** — a 25 cm, sub-800 g bipedal robot from [Pollen Robotics](pollen-robotics.md) ([Hugging Face](hugging-face.md)'s robotics team), announced **2026-08-27** at an introductory **$399**, with first deliveries targeted before Christmas 2026. **As of 2026-11-29 the store says current pre-orders ship after April 2027**, first ordered first shipped ([store snapshot](../sources/pollen-store-microduck-shipping-2026-11.md)); no delivery is confirmed in any ingested source. Pollen's second consumer robot after [Reachy Mini](reachy-mini.md), and the first robot in this wiki whose **complete RL training recipe ships with the product** ([launch bundle](../sources/pollen-robotics-microduck.md)).

Positioning, per the launch post: *"Reachy Mini is a platform for AI that **interacts**, while Microduck is a platform for AI that **acts**."*

## Specs ([press kit](../sources/pollen-robotics-microduck.md))

| | |
|---|---|
| Height / width | 25 cm / 14 cm |
| Weight | under 800 g |
| Actuation | 15 motors (14 servos + beak); [Dynamixel](dynamixel.md) **XL330** class |
| Compute | **[Rockchip](rockchip.md) RK3566** with AI accelerator; **1 GB RAM / 32 GB storage** |
| Control | **50 Hz** onboard policy loop, ONNX |
| Vision | front camera + camera-use indicator LED |
| Depth | **8×8 time-of-flight matrix** (marketed as "LiDAR" — see below) |
| IMUs | 2 — body and head |
| Manipulation | articulated grasping beak |
| Audio | mic + speaker; per-robot generated voice, fixed for the robot's life |
| NFC | 2 antennas (head, beak) |
| Radio | Wi-Fi + Bluetooth |
| Power | removable **NP-F550** camera battery, 2600 mAh, ~1 h |

Four colourways (Cream, Graphite, Lavender, Sky). Add-on packs: charger $39, dev $119, accessory $39.

> [!warning] "LiDAR" is an 8×8 ToF matrix
> The landing page says LiDAR; the press-kit spec table says *"compact LiDAR, an 8×8 time-of-flight matrix"*; the launch blog says *"a small depth sensor."* Budget against **64 depth zones**, not a scanning point cloud. Details in the [source page](../sources/pollen-robotics-microduck.md).

> [!warning] Not open-source *hardware*
> The press kit explicitly asks press not to call it open-source hardware — only the software stack is. The `microduck_rl` README separately states design files are **CC BY-SA-NC** (non-commercial, hence not OSHWA-open). Both are Pollen primaries; see the [source page](../sources/pollen-robotics-microduck.md) for the unresolved framing.

## Shipped behaviours

Seven policies in the box: **walk** (velocity tracking), **sit & stand**, **kick**, **grab** (beak to the floor, scoop, stand), **roller skating** (with skates), **get back up**, and a forward **roulade**. All are published and retrainable.

Falling is handled by a **second, separate detector** that the policies never see. The published fall verdict (projected gravity, debounced 0.2 s) is too late to soften a landing, so `limp_fall` predicts from the *rate* — `ġ = −ω × g` straight off the gyro, extrapolated ~0.3 s — fires at ≈26° of tilt while still tipping, goes limp, waits for the gyro to quieten, then ramps to the standing pose and hands back to the policy. What it buys is not the landing but the stand-up: the standing policy *"gets a still robot in a known posture up cleanly and a thrashing one up only after several attempts at walking gain against the floor"* ([runtime repo](../sources/microduck-runtime-repo.md)).

The RL repo registers **13 task families**, most with Flat/Rough terrain variants and all with a `-Backlash` twin: `Velocity`, `VelStand` (walk + fall-recovery in one policy), `StandUp`, `SitStand`, `GroundPick`, `BallKick` (70 mm / 15 g ball; *the actor is ball-blind*), `Roulade`, and six roller variants including `RollerSlope` and `Spin`.

## Expressive motions and a dance (unmerged, 2026-10)

Two unmerged branches of `microduck_rl` teach the duck body language: six hand-written moods (Sassy, Proud, Shy, Excited, Giggle, Hmph), then an 18.25 s dance called "Tremendous" ([branches](../sources/microduck-rl-expressive-motions.md)):
- **The human motion is reduced to eight channels.** These are trunk roll, pitch, yaw and height, plus four head and neck joints. The dance is a 50 Hz table re-solved with the feet planted: centre of mass at least 11 mm inside the soles, every joint at least 0.07 rad from its stops. A dance-steps variant adds four real steps via whole-body IK.
- **One policy per motion.** Each is trained with PPO in mjlab. The actor sees only the standard 61 observations with a phase clock in the command slots; the reference goes to the critic only. So a dance is a drop-in `61 → 14` skill that `robotd` drives like the ground pick.
- **Hardware**: a commit message reports that the 70%-scaled dance ran on a real duck, "transfer is good, the choreography is too timid." It is one sentence, with no video or numbers. It is still the only report of human-style motion on Microduck hardware; [NVIDIA's MicroDuck retargeting](../sources/nvidia-soma-retargeter-blog.md) was simulation only.
- **Body limits it found**: the standing pose leaves about +3 mm of height upward and −15 mm downward; with no ankle roll the soles sit a fixed ~84 mm apart; flat-footed sideways roll stops at ~15–17°, where the shin meets the battery.
- **Not the shipped emotions.** The runtime's 13 shipped emotions are keyframe files fed into the *walker's* command slots (head, body pitch, height, beak). The expressive policies add trunk roll and yaw and timed oscillation, which the walker's commands cannot express.

An earlier stack (February 2026) rewarded matching gaits from Open Duck's Placo-based reference generator. It was dropped after "OMG no imitation works very well," and every shipped skill trains without a reference motion.

## Software architecture

Two repos, both Apache-2.0: [`microduck`](https://github.com/pollen-robotics/microduck) (the onboard runtime, Rust) and [`microduck_rl`](https://github.com/pollen-robotics/microduck_rl) (training, Python). The runtime's design docs are covered in depth on their own [source page](../sources/microduck-runtime-repo.md).

- **Training** — [mjlab](mjlab.md) (MuJoCo Warp + `rsl_rl`) with **PPO**; ~1–2 h at 4096 parallel envs for a usable gait on a CUDA GPU, or `--hf-jobs` to run it on **Hugging Face Jobs** with no local GPU. Export to **ONNX**.
- **Runtime** — **seven daemons** on the RK3566 talking **JSON-RPC 2.0 over unix sockets**: `robotd` (the only thing that touches a motor), `configd`, `updaterd`, `btd`, `padd`, `mediad`, `tofd`. `configd`/`updaterd`/`btd` are the recovery path and carry no dependency on `robotd`. CLI is `robotctl`; `duckctl` drives the robot from a laptop over Bluetooth with no network.
- **The tick** — 50 Hz, one `sync_read` (IMU + 15 servos, registers 124–136) → observation → policy → clamp → one `sync_write`; voltage and temperature once a second. `MissedTickBehavior::Skip`, not `Burst` or `Delay`.
- **Policy hot-swapping** — every policy is `obs[1,61] → actions[1,14]`, validated at **load** rather than discovered mid-stride; unused command slots are zero-padded. Nine ONNX files ship in-repo, ~794 KB each.
- **Safety** — `safety` owns the only motor-bus write handle, so the boundary is enforced by the borrow checker. It refuses non-finite targets, clamps to actuator range, and deadmans the command. It deliberately **does not** gate on the fall verdict.
- **Updates** — releases are whole directories swapped by symlink, signature-verified, **health-gated with automatic rollback**, backstopped by a boot counter.

> [!note] 15 servos, 14 of them policy-driven
> The marketing/RL discrepancy noted at launch is resolved by the runtime docs: *"joints exclude the mouth throughout; actions map back into **15 motor slots with index 9 left at zero**."* Dynamixel IDs `20–24 / 30–34 / 10–14`. The beak is a real servo, commanded outside the policy.

## Onboard perception

The camera and depth path exists and is measured, though nothing autonomous consumes it yet ([runtime repo](../sources/microduck-runtime-repo.md)):

- **NPU**: the RK3566's is **0.8 TOPS INT8, one core**. A `yolo11n` duck detector at 320×320 — one class, 150 training frames, mAP50 0.976, **3.9 MB** after INT8 quantisation — runs at **p50 25.7 ms / p95 58.4 ms**, 63 °C SoC. Cross-checked 2026-09-13 against Rockchip's [model zoo](../sources/rknn-model-zoo-github.md): yolo11n at 640² on the RK3566 is 20.6 fps execution-only (~48.5 ms), so a quarter of the pixels plus pre/post landing at 25.7 ms is consistent. So room-scale single-class vision at 15–30 Hz is comfortably within budget; a [VLA](../concepts/learning/vla-models.md) remains impossible. Nor is there an LLM path: the RK3566 is **not in [RKLLM](rknn-llm.md)'s platform list** (RK3588 / 3576 / 3562 / RV1126B only), so Rockchip's SDK offers no on-device language model for this board ([rknn-llm](../sources/rknn-llm-github.md)).
- **Depth** is its own daemon (`tofd`) publishing the 8×8 matrix on its own socket, split out because bringing up a VL53L5/8CX *"uploads ~90 KB of firmware over I²C taking seconds"* on a bus shared with the audio codec — *"a retry loop for that does not belong in the process that owns the motors."*
- **Not yet wired**: no IPC exposes a camera frame, so capturing a dataset requires stopping `mediad` to take the camera. The 16-state autonomous brain from the prototype is unported and has no design doc — the roadmap's largest open item.
- **Multi-robot substrate exists**: ducks discover each other by **stable BLE id** (surviving address rotation), share a beat to **±20 ms with no clock sync**, and get RSSI as coarse distance plus ~245 spare advertising bytes. Planned sensor fusion: *"camera = direction, ToF = distance, BLE beacon = identity + presence."*

## Second training stack: Isaac Lab + Newton (2026-10)

Since **2026-10-15**, Isaac Lab ships a Microduck task family upstream (`isaaclab_tasks/contrib/microduck`, flat and rough variants). It came with a **native port of BAM** (`BamActuatorCfg`, which requires Newton's **MJWarp** solver) and a `backlash_joint_template` that reproduces Pollen's servo-plus-passive-hinge construction. All of it arrived in one PR by NVIDIA's Antoine Richard ([NVIDIA blog, verified against the repo](../sources/nvidia-microduck-ai-agents-sim-blog.md)). So Microduck can now be trained either on Pollen's own [mjlab](mjlab.md) recipe or on [Isaac Lab](nvidia-isaac-lab.md). Both run on MuJoCo Warp physics.

NVIDIA's tutorial (2026-10-23) uses it as a showcase:
- LLM agents ([Hermes](hermes-agent.md) + [Nemotron](nemotron.md) for planning; "Astra" for FreeCAD/Blender/USD assets) build an obstacle course.
- A pretrained walker is then fine-tuned for ramps using **head-camera depth + proprioception**, at 4,096 envs on one RTX PRO 6000.
- A plain Isaac-Lab-trained walking policy is shown on a physical Microduck. The depth-conditioned course policy is not.

The **hands-on companion** ([NVIDIA × Pollen on HF, 2026-10-21](../sources/hf-nvidia-microduck-isaac-lab-sim-to-real.md)) gives the commands and settles the interface:
- Tasks are `IsaacContrib-Velocity-{Flat,Rough}-MicroDuck` with `presets=backlash`, and **the deployed walker was trained on rough terrain**.
- Domain randomization covers mass/CoM, ground friction, joint inertia, **encoder offsets**, battery voltage/sag, command latency, terrain, pushes, and **per-joint backlash *"to represent uneven wear"***.
- The policy is **61 obs → 14 joint positions**, the same contract `robotd` enforces. An Isaac Lab export therefore hot-loads into the `walk` slot with `sudo robotctl policy load walk <file>.onnx`.
- The tutorial's `git clone --branch develop` **fails**: there is no such branch. Clone `main`.

> [!note] Which "depth"? Rendered camera, not ToF.
> The companion's perception figure shows **RGB, depth and segmentation from a simulated head camera**. The sim policy's depth is a rendered image, not an emulation of the real 8×8 ToF. With no camera-frame IPC on the robot yet, the perception extension is sim-only on current hardware. **Since 2026-11-24** a separate task does emulate the ToF; see the next section.

## ToF obstacle avoidance on a frozen walker (2026-11)

NVIDIA's second tutorial adds obstacle avoidance without touching the walker ([NVIDIA on HF, 2026-11-24](../sources/hf-nvidia-microduck-obstacle-avoidance.md)):
- **Two policies, stacked.** A navigation policy reads the 8×8 ToF and adjusts the operator's forward, lateral and yaw command at 50 Hz. The frozen backlash walker turns that command into joint targets. Balance is never retrained.
- **The ToF is finally simulated.** A Newton raycast camera models the **VL53L5CX**: 8×8 at 15 Hz, 45° field of view, 0.12–4 m. Placement and floor readings were fitted from real recordings; training adds noise, delay, dropouts, and mount pitch (±10°) and height (±2 cm) randomization.
- **Training.** PPO with an asymmetric critic; 16,384 envs × 1,500 iterations, or about 6 h on a [DGX Spark](dgx-spark.md) at 4,096 envs × 3,000 updates.
- **On hardware, off-board.** The navigation policy runs **on a laptop** over SSH and takes over the gamepad path; only the walker runs on the RK3566. Forward speed is capped at 0.15 m/s (0.2 m/s maximum), with a hand-written brake for central ToF returns inside 0.20 m. Driving backwards bypasses avoidance.
- **Evidence.** One clip of a real duck passing three cones, with operator interventions marked. No collision or goal-reach rate is reported, in simulation or on the robot.
- **Where the code is.** On Isaac Lab's `exp/microduck` branch only; it is not on `main` (checked 2026-11-29).

> [!note] Not Pollen's walker
> The stack is trained against the Isaac Lab backlash walker and must be deployed with that same walker. [Microduck Arena](microduck-arena.md) reports that Pollen's mjlab reference walker does not walk below about 0.2 m/s commanded, which is this stack's top speed. Using it with the shipped walker would likely need retraining.

## Microduck Arena

[Microduck Arena](microduck-arena.md) is Pollen's **server-side leaderboard** on a Hugging Face Space ([repo](../sources/microduck-arena-github.md)):
- **How it works:** policies (61→14 ONNX, ≤64 MiB) race fixed courses: a 2 m sprint, a roller sprint, and a 1.5 m hill climb at 8°. A policy is scored as the mean over five perturbed starts, with falls counted at the time limit.
- **Reproducibility:** Pollen says the servo model is *chaotic* enough that runs diverge across CPU architectures within seconds. So only the Space's x86_64 times count, and the build fails if a golden run doesn't reproduce.
- **Reference policy:** the shipped reference walker tracks about **44% of commanded velocity** and does not walk below about 0.2 m/s commanded, both measured.
- **Training stacks:** the Arena's native training path is [mjlab](mjlab.md) (`Mjlab-Sprint2m-MicroDuck`), but any stack's export qualifies.

## Why the sim-to-real work is the interesting part

Microduck's engineering thesis is that at 800 g and hobby-servo scale, **the reality gap lives in the actuator**, not in the renderer:

> "At this scale — tiny servos driving a ~800 g biped — actuator fidelity is most of the sim2real gap, which is why the actuator is modeled down to its voltage control law instead of an ideal PD."

That drives a **BAM M6** model of the XL330 (voltage control law, back-EMF, Coulomb/Stribeck/load-dependent friction), domain randomization over **battery voltage, voltage sag under load, command delay and friction magnitude**, and **backlash simulated as an unactuated hinge in series with each servo** — read *through* by the observations, because the real encoder sits on the output side of the play. See [Actuator fidelity in sim-to-real](../concepts/learning/actuator-fidelity-sim2real.md).

## Position in the robot landscape

- **Lineage.** Microduck descends from **[Open Duck Mini](open-duck-mini.md)**, **Antoine Pirrone**'s ~35 cm 3D-printable BDX-droid miniature. Now established from primaries rather than press: Pirrone is a credited Microduck author and a Pollen R&D engineer, and **Pollen's own `policies/README.md` states the shipped ONNX files were *"copied from `apirrone/microduck_runtime`"*** ([runtime repo](../sources/microduck-runtime-repo.md)). No Pollen *marketing* material names Open Duck Mini.
- **Price tier.** $399 sits below the [SO-ARM101](so-arm101.md) leader-follower pair and far below any legged research platform. It is the cheapest legged RL platform in this wiki by a wide margin.
- **Compute tier.** The RK3566 / 1 GB RAM budget is *below* every controller in the wiki's [edge-compute](jetson-thor.md) coverage. Microduck cannot host a [VLA](../concepts/learning/vla-models.md); it is structurally a small-MLP proprioceptive-policy machine.
- **The runtime is the other half of the product.** Seven Rust daemons, health-gated atomic release swaps with automatic rollback, and a safety boundary enforced by the type system — with ~10,700 lines of design docs published alongside. Nothing else in this wiki's consumer-robot coverage exposes this layer at all; see [Onboard robot service architecture](../concepts/robotics/onboard-robot-service-architecture.md).
- **Reset automation as a feature.** The get-back-up policy makes unattended iteration possible on a desk — the standing blocker in [real-world robot RL](../concepts/learning/real-world-robot-rl.md).
- **Multi-robot at hobby cost.** Four units for $1,596 makes [multi-agent RL](../concepts/learning/multi-agent-rl.md) experiments plausible outside a lab.

## Related

- [Pollen Robotics](pollen-robotics.md) — maker
- [Reachy Mini](reachy-mini.md) — sibling: interaction rather than action
- [Reachy 2](reachy.md) — the flagship manipulator
- [mjlab](mjlab.md) — Pollen's training framework
- [Isaac Lab](nvidia-isaac-lab.md) — second training stack, with native BAM since 2026-10-15
- [Microduck Arena](microduck-arena.md) — Pollen's server-side policy leaderboard
- [Dynamixel](dynamixel.md) — the servo lineage modeled by BAM
- [Rhoban](rhoban.md) — LaBRI/Bordeaux lab behind BAM and `onshape-to-robot`
- [MuJoCo Warp](mujoco-warp.md) — the GPU physics under [mjlab](mjlab.md)
- [Onboard robot service architecture](../concepts/robotics/onboard-robot-service-architecture.md) — the patterns its runtime demonstrates

## Mentioned in
- [Pollen store: product page and shipping policy (2026-11-29)](../sources/pollen-store-microduck-shipping-2026-11.md) — current pre-orders ship after April 2027; the policy page still lists first deliveries before Christmas 2026.
- [Microduck Obstacle Avoidance (NVIDIA on HF, 2026-11-24)](../sources/hf-nvidia-microduck-obstacle-avoidance.md) — a ToF-reading navigation policy rewrites gamepad commands for a frozen walker; first ToF emulation in sim, first ToF-conditioned policy on a real duck. Runs on a laptop; no success rates.
- [SOMA Retargeter post](../sources/nvidia-soma-retargeter-blog.md) — an experiment adapting Bones human motion to MicroDuck and training one tracking controller per clip in Isaac Lab and Newton (simulation only).
- [microduck_rl expressive-motions and dance-steps branches](../sources/microduck-rl-expressive-motions.md) — Pollen's own expressive motions and dance: eight-channel references, one phase-driven policy per motion, one reported hardware test.
- [Microduck — Pollen Robotics launch](../sources/pollen-robotics-microduck.md)
- [`pollen-robotics/microduck` — the onboard runtime](../sources/microduck-runtime-repo.md) — the seven-daemon architecture, the 50 Hz tick, the safety boundary, predictive fall mitigation, and the measured NPU.
- [Gemma 4 Powers Open Duck Mini (explainx.ai)](../sources/explainx-gemma-4-open-duck-mini.md) — Secondary coverage of the [Open Duck Mini](open-duck-mini.md) ancestor; propagates the "LiDAR" marketing term this page corrects to an 8×8 ToF matrix.
- [KickPi RK3566 Microduck case study](../sources/kickpi-rk3566-microduck-case-study.md) — ODM secondary written from the public docs; names the IMU as an **LSM6DSV16X on the Dynamixel bus** (unverified here) and misdescribes the runtime with a separate "servo daemon"
- [airockchip/rknn_model_zoo](../sources/rknn-model-zoo-github.md) — the RK3566 column that corroborates the onboard yolo11n measurement
- [NVIDIA advances Isaac platform (GTC Berlin, 2026-10-21)](../sources/nvidia-isaac-platform-gtc-berlin-2026.md) — Microduck named in NVIDIA's partner roll-call (Isaac Lab, Isaac Sim, Newton).
- [Using AI agents to teach Microduck to walk in simulation (NVIDIA)](../sources/nvidia-microduck-ai-agents-sim-blog.md) — Isaac Lab Microduck tasks + native BAM (upstream 2026-10-15); agent-built obstacle course; depth+proprio ramp fine-tune at 4,096 envs. Only a plain walking policy is shown on hardware.
- [Train in Simulation, Deploy on a Real Robot: Microduck with Isaac Lab 3.0](../sources/hf-nvidia-microduck-isaac-lab-sim-to-real.md) — the hands-on Isaac Lab recipe, co-written with Pollen: task IDs, DR list, 61→14 contract, `robotctl policy load walk`. Calls Microduck "open-source" against Pollen's own press-kit request.
- [pollen-robotics/microduck-arena](../sources/microduck-arena-github.md) — the leaderboard; chaotic-servo reproducibility; reference walker at 44% velocity tracking.
