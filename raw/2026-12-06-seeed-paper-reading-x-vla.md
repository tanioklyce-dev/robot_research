<!-- https://wiki.seeedstudio.com/robotics/paper_reading_x_vla/ — text extracted from the <article> element, captured 2026-12-06. Page 'Last updated' 2026-11-20. Equations appear as KaTeX text (MathML + TeX annotation + rendered glyphs, so each is repeated). Images are not captured; their alt text and URLs, and the outbound links, are listed here.
Images:
   :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/huggingface-logo.svg
  Validation errors for heterogeneity-handling methods :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/x_vla/heterogeneity-comparison.png
  Domain-specific prompts and shared multimodal computation :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/x_vla/xvla-architecture2.png
Links:
  https://arxiv.org/html/2510.10274v1
  https://huggingface.co/docs/lerobot/v0.7.0/en/xvla
  https://github.com/Seeed-Studio/wiki-documents/blob/docusaurus-version/sites/en/docs/Robotics/Robot_Kits/reBot_Arm/Courses/Paper_Reading/Paper_Reading_X_VLA.md
-->
-
- Paper Deep-Dives
- Part 4 · Generalist VLA & Cross-Embodiment Adaptation
- X-VLA — Soft Prompts for Cross-Embodiment Learning

SEEED STUDIO · PAPER DEEP-DIVE

# X-VLA: Absorbing Embodiment Differences with Learnable Soft Prompts
X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model

- Embodiment soft prompts
- Action representation
- Adaptation and experimentsarXivRead the paper↗ Hugging Face · LeRobot X-VLA Documentation ↗
LeRobot parameters

- --policy.path=lerobot/xvla-base starts from the cross-embodiment base.

- --policy.action_mode=auto selects action processing; it cannot repair physical units or coordinate conventions automatically.

- --policy.domain_id selects the domain prompts and must match the data/control configuration.

- The documented full fine-tune trains more than prompts; it is distinct from the paper's parameter-efficient experiment.

“Put the cup into the bowl” can require different joints, camera interpretations, and units on a Franka, a bimanual robot, and a low-cost arm. Equal tensor width does not align these relationships. Can a small learned condition tell a shared policy which body and data distribution it is using?

## Prerequisites: A Soft Prompt Is Not a Robot Description​
Soft prompts are continuous trainable vectors selected by a domain identifier. A domain can encode a camera, controller, and dataset configuration, not merely a robot model. Assigning a new identifier alone does not supply a trained controller.

## Abstract and Reading Guide​
Abstract in brief. X-VLA injects domain-specific soft prompts early in action generation. Main-view visual-language features, auxiliary images, robot state, and flow-based action generation share a Transformer framework. Experiments study scale, target-domain adaptation, and low-parameter updates.
Reading note. Full adaptation and the roughly 1% trainable-parameter experiment have different budgets and scores.

## Why Output Heads Alone Are Insufficient​
A domain-specific output projection handles dimensions but does not inform earlier visual interpretation. Domain-specific input projections can disturb pretrained representations, while hand-written robot descriptions require manual design. Soft prompts provide learned conditions during multimodal fusion. The paper compares heterogeneity-handling approaches under aligned training recipes.Validation errors for heterogeneity-handling methods. Source: the X-VLA paper. Under aligned training recipes, soft prompts reach lower held-out action error late in training, supporting domain conditioning during fusion. The vertical axis measures offline prediction error, not closed-loop task success.

## Architecture: Combining Three Information Streams​
Florence-Large processes the main view and instruction. A shared vision backbone encodes auxiliary views. Robot state, noisy actions, and time embeddings are projected and fused with domain prompts and visual-language features through standard Transformer layers.

 | Information | Role in cup placement
 | Main view and language | Identify the requested cup and bowl
 | Auxiliary views | Resolve local grasp/contact geometry
 | State and noisy actions | Ground the body and trajectory
 | Domain prompts | Condition shared computation on the setup
A teaching notation for the interface isA^=Flow⁡θ(ϵ∣E(I,L),q,pd).\hat A=\operatorname{Flow}_{\theta}(\epsilon\mid E(I,L),q,p_d).A^=Flowθ​(ϵ∣E(I,L),q,pd​).
Here pdp_dpd​ selects the learned domain condition, qqq is state, and ϵ\epsilonϵ is action noise. Physical conventions remain the responsibility of data preparation and processors.Domain-specific prompts and shared multimodal computation. Source: the official LeRobot documentation. A domain ID selects prompts and action projections before shared Transformer computation. The diagram’s 0.04% is the architectural share of domain-specific modules, distinct from the roughly 1% trainable-parameter adaptation experiment.

## Action Representation: Shape Does Not Guarantee Meaning​
The paper standardizes end-effector position, 6D rotation, and gripper state. A 6D rotation encoding does not imply six rotational degrees of freedom. It also uses 30 trajectory anchors over four seconds during pretraining to abstract away overly fine movement; this is not a universal deployment control rate.
For example, meter and millimeter coordinates remain 1,000 times apart after padding to equal width. Prompts cannot replace unit conversion, rotation conventions, arm ordering, or gripper-direction alignment.

## Training and Adaptation​
Pretraining jointly optimizes shared parameters and domain prompts. The main adaptation procedure first warms up new prompts with pretrained weights frozen, then unfreezes for joint specialization. A separate parameter-efficient study updates approximately 9M parameters, or 1% of the model.
At execution, processors select the domain and organize observations; flow matching generates actions, and postprocessing restores the robot interface. Prompts are learned parameters rather than an accumulating online task memory.

## Experiments: Capability and Adaptation Cost​
The full-adaptation X-VLA-0.9B reports LIBERO scores of 98.2%, 98.6%, 97.8%, and 97.6%, averaging approximately 98.1%. The approximately 9M-update experiment reports roughly 93% on LIBERO and 54% on Simpler-WidowX. These measure different tradeoffs.
Scale studies vary model capacity, data diversity, and volume, measuring held-out action error and downstream behavior. Lower offline error can correlate with better adaptation, but does not equal closed-loop success: a small grasp error can still miss a cup.
Real-robot demonstrations include precise cloth manipulation after adaptation. They do not establish that prompts alone solve arbitrary unseen-body or contact problems.

## LeRobot Integration and Result Boundaries​
Version 0.7.0 includes action modes, processors, domain identifiers, and prompt-training options. Training fragments include:

--policy.path=lerobot/xvla-base
--policy.action_mode=auto
--policy.dtype=bfloat16
--policy.train_soft_prompts=true
--policy.train_policy_transformer=true

Specify the actual data, domain, cameras, output location, and vision/language freezing policy. Reproducing the small-parameter experiment requires explicitly restricting trainable modules.
The documented lerobot/xvla-libero checkpoint is described at approximately 93%, separate from the paper's full-adaptation 98.1%. Dedicated LIBERO processors also handle wrist-camera rotation and state/action conventions; a bare network call bypasses them.

## Conclusion​
X-VLA introduces learned domain conditions early enough to influence action formation. Soft prompts provide an adaptation interface, while physical representations and processors maintain control consistency. Full and parameter-efficient adaptation require separate interpretation.

Edit this page
Last updated on Nov 20, 2026 by liujunjie
