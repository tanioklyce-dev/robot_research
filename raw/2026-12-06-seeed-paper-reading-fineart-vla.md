<!-- https://wiki.seeedstudio.com/robotics/paper_reading_fineart_vla/ — text extracted from the <article> element, captured 2026-12-06. Page 'Last updated' 2026-11-20. Equations appear as KaTeX text (MathML + TeX annotation + rendered glyphs, so each is repeated). Images are not captured; their alt text and URLs, and the outbound links, are listed here.
Images:
   :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/huggingface-logo.svg
  Temporal alignment of task and subtasks :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/fineart_vla/subtask-annotations.png
  Three timescales: high-level goal, subtask, and continuous actions :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/teaching/fineart-three-timescales-en-v2.png
  Subtask training and knowledge-insulation ablation :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/fineart_vla/subtask-insulation-ablation.png
Links:
  https://arxiv.org/html/2609.36416v3
  https://huggingface.co/docs/lerobot/v0.7.0/en/fineart_vla
  https://github.com/Seeed-Studio/wiki-documents/blob/docusaurus-version/sites/en/docs/Robotics/Robot_Kits/reBot_Arm/Courses/Paper_Reading/Paper_Reading_FINEART_VLA.md
-->
-
- Paper Deep-Dives
- Part 4 · Generalist VLA & Cross-Embodiment Adaptation
- FineART-VLA — Subtask-Guided Bimanual Actions

SEEED STUDIO · PAPER DEEP-DIVE

# FineART-VLA: Connecting Long-Horizon Goals to Bimanual Actions Through Subtasks
FineART: Fine-Grained Annotated Robotic Trajectory Dataset and Vision-Language-Action Model for Bimanual Manipulation

- Subtask prediction
- Knowledge insulation
- ExperimentsarXivRead the paper↗ Hugging Face · LeRobot FineART-VLA Documentation ↗
LeRobot parameters

- --policy.path=lerobot/fineart_vla_base starts adaptation from the FineART mid-trained checkpoint.

- --policy.type=fineart_vla --policy.pretrained_path=lerobot/pi05_base starts a different training route from π0.5 weights.

- Language planning needs temporally aligned subtask annotations. An episode-level task string alone does not supply that supervision.

- lerobot-rollout manages interactive execution; --autosteer_interval_s=3 sets the planning-query interval. See the versioned guide for the complete hardware configuration.

A robot preparing breakfast must place a cup, arrange utensils, and move food. The overall instruction remains the same for minutes, while the required movement changes after each completed stage. If every frame carries only the overall goal, where does the policy learn which step it should perform now?

## Prerequisites: Three Timescales of Control​
A goal specifies the final result, a subtask specifies the current operation, and an action chunk specifies numerical commands over several control ticks. FineART aligns subtask instructions with the demonstration timeline.

 | Breakfast example | Meaning | Learning role
 | Prepare breakfast | Overall goal | Conditions subtask prediction
 | Put the cup on the shelf | Current operation | Language target and action condition
 | Joint and gripper targets | Physical movement | Continuous and discrete action supervision
A subtask still contains multiple movements. Placing a cup includes reaching, grasping, carrying, and releasing. The annotation narrows the control problem without describing every motor tick in words.

## Abstract and Reading Guide​
Abstract in brief. FineART contains 40,543 episodes, 1,718 hours, 151 tasks, and 533,913 subtasks. FineART-VLA extends π0.5 with next-subtask prediction and subtask-conditioned continuous control. Its experiments separately investigate annotation granularity, subtask training, knowledge insulation, and adaptation to a different embodiment.
Reading note. More demonstrations, phase labels, and gradient routing serve different purposes. A controlled comparison must hold the other factors fixed before attributing an improvement to one of them.

## Why Long Demonstrations Need Phase Labels​
Similar images can belong to different task phases, and the same movement can serve different goals. Episode-only instructions leave those differences implicit. Temporally aligned subtasks provide direct supervision for the current operation.
Compared with the direct action interface of π0.5, FineART-VLA adds a language-generation path. Compared with a separate planner and controller, it trains language and action within one policy and also accepts human-specified subtasks. A longer caption for the entire video cannot replace labels aligned with individual operations.

## Data: Covering Reusable Skills and Contact-Rich Tasks​
FineART combines repeated pick-and-place and semantic organization with a long tail of cloth manipulation, tool assembly, cable routing, and precise insertion. These tasks expose the policy to different contact and precision requirements.
For towel folding, labels must follow the actual sequence of grasping, moving, and placing. Incorrect boundaries pair one instruction with another operation's actions, directly weakening the controller's training condition.
Mid-training samples a task with weight proportional to ni0.5n_i^{0.5}ni0.5​, where nin_ini​ is its frame count. In a teaching example, tasks with 100 and 400 frames receive weights 10 and 20: a 1:2 sampling ratio rather than the raw 1:4 ratio.Temporal alignment of task and subtasks. Source: the FineART paper. One packing task is segmented into phases of unequal duration, illustrating why subtask labels need temporal boundaries. The displayed names are illustrative categories, not verbatim dataset annotations.

## Architecture: Predict a Subtask, Then Generate Its Actions​
The paper's ALOHA configuration uses the overhead and two wrist views, a 14-dimensional joint/gripper state, and 50-step chunks of 14-dimensional actions. Its vision-language backbone combines SigLIP and Gemma with a separate Gemma-style action expert.

 | Path | Input | Computation | Output
 | Subtask planning | Observation and overall goal | Autoregressive language generation | Low-level instruction
 | Discrete action learning | Observation and subtask | FAST-token prediction | Action supervision for the backbone
 | Continuous control | Observation, state, subtask, and noisy actions | Flow-matching action expert | Executable action chunk
The planner may generate “put the cup on the shelf,” while several action calls follow that instruction. Periodic planning queries use fresh observations and the original high-level goal to infer the active subtask. The runtime does not detect subtask completion; the query interval is configurable. Planning and action generation can run at different rates.Three timescales: high-level goal, subtask, and continuous actions. AI-generated teaching illustration. A single policy supports autonomous subtask inference (System 2) and continuous-action execution (System 1). The runtime queries subtasks periodically from the high-level goal and current observations; it does not detect subtask completion. One subtask can guide multiple action chunks. Observations also include robot state, omitted here for clarity. Named motion phases illustrate a trajectory; executable outputs are continuous values.

### Three Objectives and Knowledge Insulation​
The training objective isL=10Lflow+LFAST+λtextLtext.\mathcal L=10\mathcal L_{\mathrm{flow}}+\mathcal L_{\mathrm{FAST}}+\lambda_{\mathrm{text}}\mathcal L_{\mathrm{text}}.L=10Lflow​+LFAST​+λtext​Ltext​.
With subtask training enabled, 30% of samples train goal-to-subtask prediction and 70% train subtask-conditioned actions. These are sampling proportions, not execution-time allocations.
Knowledge insulation detaches the backbone keys and values read by the action expert. The expert still uses visual-language context, but continuous action loss does not update the backbone through that path. Text and discrete action losses continue to train it; the backbone is not permanently frozen.

## Training and Execution: Aligning Two Learned Decisions​
Demonstrations provide the correct subtask during training, whereas deployment normally uses a generated one. The controller must follow subtasks, and the planner must recognize the current phase. Learning only one of those capabilities leaves the other problem unresolved.
A control cycle reads images and state, queries or retains a subtask, predicts actions, executes part of the plan, and observes again. Human subtask input helps distinguish planning failures from movement failures. The 50-step prediction horizon and the runtime planning interval are separate settings.

## Experiments: What Improves and Under Which Conditions​

### Matched Initial Conditions​
ALOHA evaluations use 25 rollouts per task with prescribed initial arrangements. Success rate counts full completions; progress rate measures completed stages. For a four-stage cup-placement example, reaching, grasping, and carrying without successful placement can score 75% progress and zero success.
A 2×2 ablation varies subtask training and knowledge insulation independently. Their combination supports the strongest out-of-distribution generalization, but individual tasks behave differently. On simple shelf placement, insulation without subtask training outperforms enabling both; more ambiguous tasks can benefit from phase supervision.Subtask training and knowledge-insulation ablation. Source: the FineART paper. Solid bars show success and pale bars show progress. Combining both mechanisms helps most in the out-of-distribution group. There are 25 trials per task, 50 per regime, and 150 overall; regime averages do not describe every task.

### Spatial Words and Long-Horizon Guidance​
On placing a donut in the left, middle, or right bin, with insulation disabled in both conditions, subtask training raises success from 32% to 100%, over 25 trials each. All 17 failures without subtask training select the wrong bin. This specifically tests whether spatial language changes target selection.
The breakfast task recombines familiar subtasks into an unseen full sequence. Step-by-step human guidance raises success from 16% to 76%. That result includes human guidance and does not measure fully autonomous planning.

### Long-Tail Data and Embodiment Transfer​
Removing the contact-rich tail while keeping training steps fixed lowers overall success from 24.7% to 14.0% in that ablation's configuration. Those numbers belong to that controlled comparison, not the best configuration from another experiment.
The ALOHA-to-YAM study measures data efficiency and task composition after adapting to YAM. Cross-embodiment transfer still requires a compatible target control interface and adaptation data.

## LeRobot Integration: Preserving the Language Planner​
Version 0.7.0 supports FineART-VLA training, text queries, and action execution. Alongside images, state, actions, and tasks, the selected recipe needs its targets in language_persistent and language_events. The default recipe uses a continuous subtask timeline; memory and VQA require their own annotations and runtime support.
Preserve the checkpoint's recipe, action tokenizer, and processors, then align camera names, action statistics, and state dimensions with the target robot. Changing only a π0.5 policy name does not reproduce the paper's planner.
The following are training parameter fragments; provide the actual dataset and output configuration separately:

--policy.path=lerobot/fineart_vla_base
--policy.dtype=bfloat16
--policy.gradient_checkpointing=true
--policy.tokenizer_max_length=256

These integration settings do not by themselves reproduce the paper's evaluation protocol.

## Conclusion​
FineART-VLA connects overall goals, phase language, and continuous actions in one learning pipeline. Dense labels explain what each action segment accomplishes, generated subtasks provide an intervention point, and knowledge insulation helps preserve backbone capability. Its strongest evidence comes from matched ablations; autonomous behavior still depends on phase recognition, precise execution, and target-embodiment data.

Edit this page
Last updated on Nov 20, 2026 by liujunjie
