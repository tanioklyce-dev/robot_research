<!-- https://wiki.seeedstudio.com/robotics/paper_reading_cosmos3/ — text extracted from the <article> element, captured 2026-12-06. Page 'Last updated' 2026-11-20. Equations appear as KaTeX text (MathML + TeX annotation + rendered glyphs, so each is repeated). Images are not captured; their alt text and URLs, and the outbound links, are listed here.
Images:
   :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/huggingface-logo.svg
  Three conditional prediction tasks for drawer opening :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/teaching/cosmos-three-conditioning-modes-en-v2.png
  Attention routing between autoregressive understanding and diffusion generation :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/cosmos3/mot-architecture.png
  Shared geometric components across embodiment-specific action vectors :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/cosmos3/action-representation.png
Links:
  https://arxiv.org/html/2606.02800v4
  https://huggingface.co/docs/lerobot/v0.7.0/en/cosmos3
  https://github.com/Seeed-Studio/wiki-documents/blob/docusaurus-version/sites/en/docs/Robotics/Robot_Kits/reBot_Arm/Courses/Paper_Reading/Paper_Reading_COSMOS3.md
-->
-
- Paper Deep-Dives
- Part 5 · World Models & Video-Action Learning
- Cosmos 3 — Omnimodal World-Action Policies

SEEED STUDIO · PAPER DEEP-DIVE

# Cosmos 3: From Omnimodal World Modeling to Joint Video-Action Policies
Cosmos 3: Omnimodal World Models for Physical AI

- Multimodal architecture
- Actions and training
- ExperimentsarXivRead the paper↗ Hugging Face · LeRobot Cosmos 3 Documentation ↗
LeRobot parameters

- --policy.type=cosmos3_nano and --policy.type=cosmos3_edge select supported sizes.

- --policy.path=lerobot/Cosmos3-Nano-Policy-LIBERO loads a policy trained on all four LIBERO suites.

- --policy.save_predicted_video=true additionally decodes/saves predictions, adding visualization cost.

- Domain, camera canvas, real frame rate, and action representation are all model conditions.

A robot puts a black bowl into a drawer and closes it. We can ask what a given action will do, which action explains a visual transition, or what action should achieve a goal. Can one model learn all three by changing which parts of a trajectory are known?

## Prerequisites: Three Action Modes​

 | Mode | Known | Predicted | Drawer example
 | Forward dynamics | Current view and actions | Future views | Where pulling moves the drawer
 | Inverse dynamics | Visual transition | Actions | How to turn closed into open
 | Policy | Current observation and goal | Actions and future views | Motion and expected outcome together
A video of an opening drawer is not an executable robot command. Policy learning needs action supervision and a body-specific interface, with predictions corrected by real feedback.Three conditional prediction tasks for drawer opening. AI-generated teaching illustration. The columns show forward dynamics, inverse dynamics, and joint video-action prediction (policy), with different known inputs and prediction targets. They are alternative generation modes, not sequential execution stages. Visual scenes stand for video sequences; language and special-token conditioning are simplified.

## Abstract and Reading Guide​
Abstract in brief. Cosmos 3 unifies language, image, video, audio, and action in an MoT architecture combining autoregressive understanding with continuous generation. Clean/noisy token choices implement forward dynamics, inverse dynamics, and policy learning. Action mid-training supplies cross-domain priors before target post-training.
Reading note. This article focuses on robot-relevant mechanisms. Image/video quality rankings do not measure control success, and LeRobot's Nano/Edge adapter does not expose the entire omnimodal platform.

## Architecture: Understanding and Generation Paths​
The causal understanding path processes text and optional ViT vision tokens. The generation path denoises continuous video, audio, and action tokens. Each layer has separate normalization, projections, and feed-forward parameters, with shared attention connecting context.
ViT features support understanding, while a frozen video VAE provides generative latents. This pathway-based MoT differs from sparse MoE routing that selects several feed-forward experts per token.
In policy mode, the current image is clean and future video/actions are noised and restored jointly. Prompts additionally describe frame rate, resolution, view layout, and idle frames to align visual and action time.Attention routing between autoregressive understanding and diffusion generation. Source: the official LeRobot documentation. Understanding uses causal self-attention; generation uses full attention and reads understanding context. The mask blocks understanding queries from generated tokens. Shared attention connects the computations without making their decoding rules identical.

## Actions: Shared Geometry with Domain-Specific Interfaces​
The report organizes actions around ego motion, effectors, and grasp states. Consecutive poses can defineΔTt=Tt−1−1Tt.\Delta T_t=T_{t-1}^{-1}T_t.ΔTt​=Tt−1−1​Tt​.
Translation and 6D rotation encode motion; grasp channels encode the current manipulation state. Domain-specific projections map each body's vectors into shared hidden dimensions.
Pretraining representations and target control formats can differ. DROID uses eight joint/gripper channels in the adapter recipe; LIBERO uses ten channels with 6D rotation, converted back to the simulator's seven-dimensional actions. Padding cannot substitute for these conversions.Shared geometric components across embodiment-specific action vectors. Source: the Cosmos 3 paper. Position, 6D rotation, and grasp components form vectors of different lengths, connected through domain-specific projections. Six rotation numbers do not imply six rotational degrees of freedom, and shared components do not make commands interchangeable.

## Training: Three Uses of One Trajectory​
For a drawer demonstration, forward dynamics keeps actions clean and predicts video. Inverse dynamics keeps visual transitions clean and predicts actions. Policy mode noises and predicts both.
General understanding/generation training precedes multi-domain action mid-training and target post-training. Action priors support adaptation, while target demonstrations align actual controls and scenes. General video generation alone does not create a deployable policy.

### Closing the Loop​
Views compose into a fixed canvas. Clean current latents condition joint sampling of future video and actions. The robot executes a segment and then observes again. Video decoding is optional for inspection.
If the model imagines the bowl inside the drawer but the gripper drops it, the next call must use the real bowl position. Joint prediction links motion to expected consequences without guaranteeing their physical correctness.

## Experiments: Instruction Specificity and Initialization​

### RoboLab Instructions​
The report evaluates 120 tasks with ten trials each:

 | Model | Vague | Default | Specific
 | Cosmos3-Nano, action-mid-trained initialization | 20.6% | 36.8% | 39.7%
 | Cosmos3-Nano, general-pretrained initialization | 16.7% | 28.1% | 30.2%
 | π0.5 | 15.2% | 28.0% | 28.1%
These are success rates under different instruction conditions. The 36.8% and 39.7% figures are not interchangeable, and vague requests remain substantially harder.

### Adaptation to LIBERO-10​
Fifty trials for each of ten tasks give 500 rollouts per checkpoint:

 | Updates | MT-init | PT-init
 | 500 | 24.6% | 0.0%
 | 1,000 | 91.4% | 73.8%
 | 2,000 | 97.4% | 95.2%
The larger early gap supports faster adaptation from action mid-training. The narrowing gap does not imply that general-pretrained initialization can never learn.

### Physical Preference Ratings​
RoboArena aggregates blinded pairwise comparisons. The report records a leading rating on May 30, 2026. A preference rating is neither a fixed-suite success percentage nor a claim about today's ranking.

## LeRobot Integration: Match Size, Controls, and Recipe​
Version 0.7.0 supports approximately 16.5B Nano and 4.6B Edge implementations, training mainly the generation path and action modules by default. Base, DROID, four-suite LIBERO, and LIBERO-10-only checkpoints serve different purposes.
The documented four-suite Nano/Edge results average 97.90%/97.95%, with 500 episodes per suite. The LIBERO-10-only Nano checkpoint scores 97.6%; the report's MT-init at 2,000 updates scores 97.4%. Different training sets, implementations, and weights must retain separate labels.

--policy.path=lerobot/Cosmos3-Nano-Policy-LIBERO
--policy.dtype=bfloat16
--env.type=libero
--env.task=libero_spatial,libero_object,libero_goal,libero_10
--env.observation_height=256
--env.observation_width=256

These evaluation fragments require the remaining versioned evaluation settings. New datasets need correct frame rates, view descriptions, statistics, and domain identifiers. With state conditioning, state/action channels must have matching widths and semantics. Data/environment processors perform physical conversions.
When adapting a base, load_action_modules=false can initialize target modules; evaluation must load the trained modules. EMA-based recipes require the corresponding EMA checkpoint. These are integration instructions, not evidence of a benchmark run on the current machine.

## Conclusion​
Cosmos 3 learns several conditional relationships between visual change and actions in a unified architecture. Action mid-training supplies reusable adaptation priors. Interpreting the policy requires separating its three modes, body-specific representations, instruction conditions, and post-training protocols.

Edit this page
Last updated on Nov 20, 2026 by liujunjie
