Source: https://flexion.ai/news/fuse-a-new-post-training-paradigm-for-robot-learning
Captured: 2026-12-13. Published: 2026-12-03 (post header "3 December 2026"; CMS date field 2026-12-03T00:00:00.000Z). Author: the Flexion team (Flexion Robotics AG). Title: "FUSE: A New Post-Training Paradigm for Robot Learning".
Captured format: visible text of the page HTML with scripts, styles and site navigation dropped; the "Other updates" list, footer and contact-form labels are kept because the page serves them with the post. The Framer page repeats some text for responsive layouts (the title four times, video captions three times, the "Other updates" list and footer four times); repeats kept as served. Figures 1-8 are images: captions only, no data points. Videos, including an embedded YouTube video, not captured.
Captured dates note: an HTML comment in the page head reads "Published Dec 8, 2026, 11:00 PM UTC" (data-framer-page-optimized-at 2026-12-08T23:00:57Z; data-framer-ssr-released-at 2026-12-04T11:29:32Z), which appears to be the site build time rather than the post date.

Research

3 December 2026

FUSE: A New Post-Training Paradigm for Robot Learning

FUSE: A New Post-Training Paradigm for Robot Learning

FUSE: A New Post-Training Paradigm for Robot Learning

FUSE: A New Post-Training Paradigm for Robot Learning

Written by

the Flexion team

At the start of this year, it took us a couple of months to teach a robot a new skill. Today it takes days. We stopped hand-crafting skills one at a time and built a factory to produce them.

We call it FUSE, the Flexion Unified Skill Engine. It produces skills through reinforcement learning (RL) in simulation. Today we are launching Reflect v1.5, the first release of our intelligence model powered by FUSE.

Four results describe what the factory does:

-
Scale. 300 robot-years of practice a day have produced 91 skills so far in 2026: 69 of them since July, and 30 in the last 30 days.

-
Diversity. Those skills range from walking over rough terrain to opening doors and sub-millimeter insertion, across more than fifteen platforms: humanoids, mobile manipulators, and fixed arms.

-
Speed. 38% of the skills initiated in Q4 hit their training target within three engineering interventions, up from 6% in Q1. New skills require increasingly less human involvement.

-
Transferability. Once a skill is unlocked, it can be deployed across any robot. Every port so far has been faster than the original build, and the median port took less than 10% of the original time.

FUSE. Robots become reliable through practice, and practice only scales in simulation. We built a system that turns that practice into real-world skills in days, and carries each skill from one robot to the next.

## Robots need practice, and practice needs simulation

The defining breakthrough in language models did not come from pre-training alone. Pre-training gave models breadth. Post-training with reinforcement learning made them reliable.

Robotics is reaching the same conclusion. A demonstration records one way a task can go. A reliable robot has to cope with every variation: the heavier tool, the stiffer hinge, the slipping grasp. Robots need post-training too, and for a robot, post-training means practice.

The question is where that practice happens. Physical robots are limited by hardware, servicing, and the hours in a day, while physics simulation scales with compute.

Reflect's skills are learned in physics simulation, building on foundations that Flexion's founders helped create: NVIDIA Isaac Gym and Isaac Lab, an open, modular framework for robot learning, as well as the widely used open-source frameworks legged_gym and rsl_rl. Our stack today is the next step in that line of work.

Simulation matters because tasks in the real world are combinatorial. How to best pick up a box depends on its weight, size, friction, position, and approach angle. Take ten values for each, and you get 100,000 combinations. Demonstrating every one, at a minute apiece, would take about 1,700 hours of teleoperation, nearly a year of full-time work. In simulation, it is a single training batch.

So the recipe is clear: practice, in simulation, at scale. What has held progress back so far is everything around the practice. Reinforcement learning has traditionally been a craft, in which an engineer designs the task, tunes the simulation, trains, studies the failures, and repeats. Language-model labs turned post-training into an industrial process, while in robotics each skill is still being built by hand.

## The Unified Skill Engine

FUSE is our answer. It turns the craft into a production line, encompassing everything it takes to bring a new skill to a robot faster than ever before: real-to-sim capture, variation generation, task definition, training at scale, sim-to-real transfer, and evaluation. We rebuilt each step so that they run as one unified system, with as little human involvement as possible.

Take opening a door. From a single recording of a person opening one, the factory replicates the scene in simulation and varies the layout, the door's weight, its hinge stiffness, its handle, and the angle of approach. Hundreds of thousands of virtual robots then practice on those variations in parallel, until the skill is reliable enough to be deployed on the real robot, zero-shot.

Recordings of human hands handling objects are transferred to robot hands in simulation.

Grasps being generated for different robot hands.

Single recording of a person opening a door retargeted to different robots.

The recording of the person opening the door is replicated in simulation and heavily augmented.

Recordings of human hands handling objects are transferred to robot hands in simulation.

Grasps being generated for different robot hands.

Single recording of a person opening a door retargeted to different robots.

The recording of the person opening the door is replicated in simulation and heavily augmented.

Recordings of human hands handling objects are transferred to robot hands in simulation.

Grasps being generated for different robot hands.

Single recording of a person opening a door retargeted to different robots.

The recording of the person opening the door is replicated in simulation and heavily augmented.

### Practice in, skills out

FUSE turns compute into practice. Flexion now generates about 300 robot-years of experience every day, where a robot-year is one simulated robot practicing for one year.

Figure 1 · Simulated robot experience generated per day at Flexion, monthly average.

Getting there took more than adding GPUs. Training at this scale pushed the tools we started with to their limits, including our own. We developed a new learning algorithm that updates policies about twice as fast. For simulation, we fully adopted Newton, the open-source GPU physics engine. Its open, modular design lets us customize it down to the kernel level, and we have extended its internals, co-designing the environment physics with the model and the compute. Every part is tuned for throughput without giving up the accuracy that real-world transfer depends on. Training now runs 1.7 to 4.8 times faster than on Isaac Lab with PhysX, depending on the skill.

Figure 2 · A faster training stack. Top: policy update speed relative to rsl_rl for three policy types. Bottom: training speed for three skills on Isaac Lab with its PhysX and Newton backends, and on Flexion's stack, relative to PhysX. Longer bars are better in both.

The volume of data matters because practice drives reliability. Averaged over representative skills at Flexion, success climbs steadily with compute, from about 26% after one GPU hour to 72% after ten, and above 95% after fifty. Independent research points the same way: OmniReset and AlphaNIST showed that large-scale RL in simulation turns extra compute into broader coverage and continued gains.

Figure 3 · More practice, more reliability. Mean success across representative skills against GPU hours of training.

Yet, success in simulation only counts if it predicts success on the robot, so we measure that directly. For tube insertion, a contact-rich task on a fixed arm, we ran the same start poses in simulation and on the robot. A naive simulator, with no system identification and a weak sensor-noise model, predicted 98% success, and the policy trained in it failed every trial on the robot. Our simulation started out 12 percentage points (pp) off per pose, on average. One turn of the loop brought that down to 5, close to the precision of the measurement itself, and lifted real-robot success from 85% to 96%. The same holds outside the training distribution: on a pose the policy never trained on, the gap closed from 73 pp to 4.

Figure 4 · Simulation predicts reality. Tube insertion: the gap between the success rate predicted in simulation and the rate measured on the robot, and the robot's success rate, for a naive simulator and for Flexion before and after one real-to-sim-to-real loop. Gaps are in percentage points.

Tube insertion is not an isolated case. We selected eight distinct skills trained with FUSE, from walking over rough terrain to opening doors and contact-rich insertion, and measured their performance on real robots. Across 100 trials each, every skill succeeded at least 96 times, and across all 800 trials the robots succeeded 98% of the time. Every one of these skills was learned in simulation.

Figure 5 · Trained in simulation, measured on the robot. Real-world success rate for each of eight skills trained with FUSE, over 100 trials each.

Once a skill is reliable enough, we call it “unlocked”. As daily practice grew throughout the year, so did the number of skills unlocked: 22 between January and June, then 69 more between July and mid-November, and around 30 in the last 30 days.

Figure 6 · Skills unlocked in 2026, cumulative. New skills in blue, ports to a new robot stacked in orange. 91 in total: 51 new skills and 40 ports.

Our RL research sparked the current humanoid wave by solving the fundamental challenge of bipedal locomotion. We are now showing that it can do the same for reliable manipulation. To date, among the 91 skills we have trained, 44 of them involve manipulation.

Using FUSE, we can unlock new manipulation skills in days, where teleoperation would have taken weeks. The resulting skills reach success rates on the robot far beyond 90%, and come with recovery and retry behavior built in.

Screw picking and sorting.

Ring-on-peg assembly.

Medical tube insertion.

Towel folding.

Continuous box transport.

Unloading the washing machine.

Screw picking and sorting.

Ring-on-peg assembly.

Medical tube insertion.

Towel folding.

Continuous box transport.

Unloading the washing machine.

Screw picking and sorting.

Ring-on-peg assembly.

Medical tube insertion.

Towel folding.

Continuous box transport.

Unloading the washing machine.

### Less engineering in every skill

More compute gives us more skills, but the real test of a factory is how much engineering work each skill still needs. We measure that in interventions: every time an engineer steps in to change the task, the simulation, or the training setup counts as one.

Of the skills started in Q1, 6% unlocked within three interventions. Of those started in Q4, 38% did, and no skill started after Q1 has needed more than 100.

Figure 7 · Less engineering in every skill. Top: share of skills by number of engineering interventions needed to unlock, by the quarter the skill was started. Bottom: engineer-days to unlock each skill, in the order the skills were started, with a power-law fit.

### Unlock a skill once, run it on every robot

One reason fewer interventions are needed is that FUSE reuses its own output. Each unlocked skill leaves behind its training environment, objective, and evaluation, and the next skill starts from that context: a robot that can open a drawer is most of the way to opening a fridge door.

The same reuse mechanism reaches across robots, which is where it matters most. In FUSE, a skill is almost independent of the robot that performs it. Everything that took engineering to get right; the training environment, the objective, and the evaluation, is shared and unified. A new robot brings only its own body, and the factory lets it practice until the skill is its own. The challenging part is unlocking the skill once. After that, bringing it to another body is routine.

A teleoperated demonstration behaves the other way. It is tied to the body it was recorded on, to its joints, its hands, and its cameras, so a new robot usually means collecting again. Hardware will stay diverse because the work itself is diverse. Repeating the work for every new robot is time-consuming and economically prohibitive.

One skill, many bodies. The same skills running on different robots, all trained from the same setup with only the robot swapped.

The numbers confirm this. Our ports unlocked faster than the skill first did on a robot, and the median port took less than 10% of the original time. Even the hardest skills, that originally took us months to deploy, can now be ported to a new robot in days.

Figure 8 · Porting a skill to a new robot. One column per skill, ordered by how long it first took on Unitree’s G1 (ring). Each dot is one port to a new robot. Log scale, from 6 hours to 6 months.

It holds even for a robot we have never seen. In September, we unboxed a Unitree H2 with nothing prepared: we had not opened its model file or started any training. It was walking 5 hours and 54 minutes later, fully trained with FUSE, with only 2.7% new code on top of our existing codebase. After two more days of work, it was walking on rough terrain.

Reflect now runs on more than fifteen platforms, from humanoids to mobile manipulators and fixed arms, and they all draw on one library. Every skill we unlock becomes a capability of the whole fleet, and every robot we add starts with the skills already there. A customer can choose the hardware that fits the job and bring the skills along at a fraction of the original effort.

## What comes next

FUSE already takes most of the engineering out of making a skill. The next step is to scale the loop that connects the factory to the real world.

A factory that runs itself. Each quarter, more skills unlock with only a handful of interventions. We are working toward the point where a task description goes in and a deployable skill comes out, with engineers improving the factory instead of operating it.

A loop that closes in the real world. FUSE does not stop at deployment. What a robot meets on real hardware, and above all where it fails, already flows back into simulation, becomes new variations to practice on, and returns as a better skill.

Harder skills. We will point that loop at the hardest open problem in the field: whole-body fine-grained manipulation, where a robot has to coordinate its whole body and its hands at once, and where human demonstrations are virtually impossible to collect. This, combined with the next generation of dexterous hands with joint-level torque sensing, will enable us to perform manipulation that is unprecedented in both dexterity and robustness.

Beyond Reflect v1.5. FUSE is the engine to generate skills. At about 300 robot-years of simulated practice a day, it also generates the volume of data that large-scale pre-training needs. With this in place, our next-generation intelligence model will be able to perform long-horizon tasks, more complex and diverse than ever before, with generalization beyond the skills provided during training.

Because unlocked skills carry across bodies, every improvement reaches every robot we support, which makes Reflect, and the factory behind it, the fastest path from a task description to robots in the field.

Pre-training is giving robots breadth, and that progress will continue. The post-training era is about turning that breadth into work, which takes practice at a scale only a factory can supply, and a factory that keeps improving once its robots are deployed.

The world will have many robots. Flexion is building the intelligence that powers them, and the factory that makes it possible.

Written by

the Flexion team

Share

More News /

## Other updates that might interest you

Show All

#### Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids

Research

20 July 2026

#### Flexion Reflect v1.0 - The Path Towards Long-Horizon Autonomous Humanoid Work

Research

29 June 2026

#### Flexion Reflect v0 - Towards Generalizable Robot Autonomy

Research

20 November 2025

More News /

## Other updates that might interest you

Show All

#### Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids

Research

20 July 2026

#### Flexion Reflect v1.0 - The Path Towards Long-Horizon Autonomous Humanoid Work

Research

29 June 2026

#### Flexion Reflect v0 - Towards Generalizable Robot Autonomy

Research

20 November 2025

More News /

## Other updates that might interest you

Show All

#### Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids

Research

20 July 2026

#### Flexion Reflect v1.0 - The Path Towards Long-Horizon Autonomous Humanoid Work

Research

29 June 2026

#### Flexion Reflect v0 - Towards Generalizable Robot Autonomy

Research

20 November 2025

More News /

## Other updates that might interest you

Show All

#### Niantic Spatial, Flexion, and NVIDIA: Closing the Sim2Real Gap for Humanoids

Research

20 July 2026

#### Flexion Reflect v1.0 - The Path Towards Long-Horizon Autonomous Humanoid Work

Research

29 June 2026

Technology

Technology

About

About

Careers

Careers

News

News

Contact

Contact

## Technology

## About

## Careers

## News

Contact

Contact

Flüelastrasse 30
8047 Zurich, Switzerland

Shape the Future

## Whether you're interested in our product, partnerships, or joining our team, we'd love to hear from you

Get in Touch

Explore

Technology

Technology

About

About

Careers

Careers

News

News

Connect

LinkedIn

LinkedIn

X / Twitter

X / Twitter

Youtube

Youtube

Contact

Reach out

Reach out

Flüelastrasse 30
8047 Zurich, Switzerland

1004 Treat Avenue,
San Francisco, CA, 94110, United States

Privacy Policy

Privacy Policy

Imprint

Imprint

© 2025 Flexion Robotics AG

Shape the Future

## Whether you're interested in our product, partnerships, or joining our team, we'd love to hear from you

Get in Touch

Explore

Technology

Technology

About

About

Careers

Careers

News

News

Connect

LinkedIn

LinkedIn

X / Twitter

X / Twitter

Youtube

Youtube

Contact

Reach out

Reach out

Flüelastrasse 30
8047 Zurich, Switzerland

1004 Treat Avenue,
San Francisco, CA, 94110, United States

Privacy Policy

Privacy Policy

Imprint

Imprint

© 2025 Flexion Robotics AG

Shape the Future

## Whether you're interested in our product, partnerships, or joining our team, we'd love to hear from you

Get in Touch

Explore

Technology

Technology

About

About

Careers

Careers

News

News

Connect

LinkedIn

LinkedIn

X / Twitter

X / Twitter

Youtube

Youtube

Contact

Reach out

Reach out

Flüelastrasse 30
8047 Zurich, Switzerland

1004 Treat Avenue,
San Francisco, CA, 94110, United States

Privacy Policy

Privacy Policy

Imprint

Imprint

© 2025 Flexion Robotics AG

Shape the Future

## Whether you're interested in our product, partnerships, or joining our team, we'd love to hear from you

Get in Touch

Explore

Technology

Technology

About

About

Careers

Careers

News

News

Connect

LinkedIn

LinkedIn

X / Twitter

X / Twitter

Youtube

Youtube

Contact

Reach out

Reach out

Flüelastrasse 30
8047 Zurich, Switzerland

1004 Treat Avenue,
San Francisco, CA, 94110, United States

Privacy Policy

Privacy Policy

Imprint

Imprint

© 2025 Flexion Robotics AG
