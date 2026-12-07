<!-- https://wiki.seeedstudio.com/robotics/paper_reading_wall_oss_05/ — text extracted from the <article> element, captured 2026-12-06. Page 'Last updated' 2026-11-20. Equations appear as KaTeX text (MathML + TeX annotation + rendered glyphs, so each is repeated). Images are not captured; their alt text and URLs, and the outbound links, are listed here.
Images:
   :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/huggingface-logo.svg
  Multimodal, discrete-action, and continuous-action co-training :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/wall_oss_05/gradient-bridge.png
  Residual action quantization with visual-alignment objectives :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/wall_oss_05/vision-aligned-rvq.png
  Forward information and backward gradients in block sorting :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/teaching/wall-gradient-bridge-en-v2.png
  Gradient and co-training ablations from scratch :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/wall_oss_05/bridge-ablation.png
Links:
  https://arxiv.org/html/2605.30877v2
  https://huggingface.co/docs/lerobot/v0.7.0/en/wall_oss_05
  https://github.com/Seeed-Studio/wiki-documents/blob/docusaurus-version/sites/en/docs/Robotics/Robot_Kits/reBot_Arm/Courses/Paper_Reading/Paper_Reading_WALL_OSS_05.md
-->
-
- Paper Deep-Dives
- Part 4 · Generalist VLA & Cross-Embodiment Adaptation
- WALL-OSS-0.5 — Gradient-Bridged Action Learning

SEEED STUDIO · PAPER DEEP-DIVE

# WALL-OSS-0.5: Bridging Vision-Language Learning and Continuous Actions
Wall-OSS-0.5 Technical Report

- Gradient bridge
- Action-space supervision
- ExperimentsarXivRead the paper↗ Hugging Face · LeRobot WALL-OSS-0.5 Documentation ↗
LeRobot parameters

- --policy.type=wall_oss_05 selects this release; wall_x targets a different WALL release.

- --policy.path=lerobot/wall-oss-0.5 loads the base for target adaptation.

- The release uses a canonical 26D layout, 32-step chunks, q01/q99 normalization, and ten Euler steps.

- The adapter supports continuous actions and text objectives, but does not expose the complete autoregressive RVQ action path for reproducing joint pretraining.

A robot sorts blocks by color and location. The VLM understands those concepts, yet a new action expert may not use them correctly. Is continuous action supervision alone enough to organize the backbone around control?

## Prerequisites: Routing and Gradients​
Forward routing selects expert parameters and visible tokens. Gradients determine which losses update those parameters. Separate experts do not automatically imply stopped gradients.
Discrete action cross-entropy offers a VLM-native action-learning signal, while continuous flow matching supplies deployment actions. The report studies how these objectives connect understanding to control.

## Abstract and Reading Guide​
Abstract in brief. The approximately 4B model extends Qwen2.5-VL-3B with an action expert, a vision-aligned RVQ tokenizer, and action-space supervision. Multimodal prediction preserves grounding, discrete action prediction shapes the backbone, and flow matching generates executable trajectories.
Reading note. This is a separate 0.5 report, not the older WALL-OSS training recipe. Its main real-robot metric is task progress rather than complete-task success.

## Architecture: Shared Context, Separate Paths​
Vision, language, state, and discrete actions pass through the VL Expert; noisy continuous actions pass through the Action Expert. Shared attention supplies context. Discrete and continuous action targets are mutually invisible, preventing answer leakage.

 | Objective | Training role | Deployment role
 | Multimodal text CE | Preserve grounding and semantic knowledge | Understanding and text generation
 | Action-token CE (RVQ targets) | Make the backbone action-aware | Primarily a training bridge
 | Continuous flow matching | Learn trajectories with gradients into the backbone | Default executable output
For sorting, text supervision teaches color/location concepts, action tokens link them to motion, and the continuous expert learns numerical trajectories. These are not three sequential deployment planners.Multimodal, discrete-action, and continuous-action co-training. Source: the WALL-OSS-0.5 paper. Discrete-action cross-entropy supplies control-related supervision to the vision-language backbone; flow matching trains deployed continuous actions. Joint attention connects the token groups. Routing specialization and gradient connectivity are separate questions.

## RVQ: More Than Trajectory Compression​
Residual vector quantization assigns coarse motion structure to early codebooks and residual corrections to later ones. An observation-conditioned encoder compresses delta actions, and a state-conditioned decoder reconstructs them.
Visual-action alignment, next-frame prediction, and DCT-domain reconstruction additionally encourage semantic, consequence-aware, smooth codes. Continuous deployment can benefit from these discrete training representations even without directly decoding them into controls.Residual action quantization with visual-alignment objectives. Source: the WALL-OSS-0.5 paper. Alongside action reconstruction, visual-action alignment and future-context feature prediction shape semantic codes. The feature predictor on the right does not directly synthesize future camera images.

## Joint Training: Three Complementary Signals​
Action and multimodal samples are mixed 9:1 withL=Lflow+0.01Lact-CE+0.01Lmm-CE.\mathcal L=\mathcal L_{\mathrm{flow}}+0.01\mathcal L_{\mathrm{act\text{-}CE}}+0.01\mathcal L_{\mathrm{mm\text{-}CE}}.L=Lflow​+0.01Lact-CE​+0.01Lmm-CE​.
Loss coefficients balance numerical scales, not percentages of capability. Unlike stop-gradient insulation, the report retains flow gradients into the VL backbone.
Pretraining spans more than twenty embodiments and over a million trajectories per epoch, alongside multimodal grounding. Goal- and step-level instructions, paraphrases, and state perturbations reduce dependence on a single wording or ideal proprioception.Forward information and backward gradients in block sorting. AI-generated teaching illustration. Solid arrows show forward information and dashed arrows show backpropagation paths. Action-token cross-entropy (CE) autoregressively predicts RVQ tokens and supplies the gradient bridge to the VL Expert; multimodal CE anchors grounding. Flow matching trains continuous actions with action-space supervision, and its gradients also reach the VL Expert through shared attention. Internal attention masks are omitted; deployment defaults to continuous actions.

## Action-Space Supervision​
The path and reconstructed action areAτ=τA+(1−τ)ϵ,A^=Aτ+(1−τ)fθ(Aτ,τ).\begin{aligned}
A^\tau &= \tau A+(1-\tau)\epsilon,\\
\hat A &= A^\tau+(1-\tau)f_\theta(A^\tau,\tau).
\end{aligned}AτA^​=τA+(1−τ)ϵ,=Aτ+(1−τ)fθ​(Aτ,τ).​
The network predicts velocity, but loss compares reconstructed and clean actions. This equals a velocity error weighted by (1−τ)2(1-\tau)^2(1−τ)2. At τ=0.2\tau=0.2τ=0.2 the weight is 0.64; at 0.8 it is 0.04, a factor of 16. This teaching calculation explains the stronger emphasis on high-noise trajectory formation, not a guarantee that any smooth trajectory succeeds.

## The 26D Control Interface​
Each arm contributes 3D relative position, 6D relative rotation, and one gripper channel: 20 dimensions for two arms. Base velocity adds three, lift one, and head actuation two. Rotation encoding width is distinct from physical degrees of freedom.
Deployment denoises continuous actions from observations, state, and language without decoding RVQ actions. The paper's one-second source-dependent horizon and the adapter's 32-step release configuration are separate settings.

## Experiments: Progress, Zero-Shot Behavior, and Adaptation​

### Pretrained Behavior​
The zero-shot suite contains twelve seen and five held-out tasks, scored by a predefined progress rubric over ten trajectories per task. At 400k, seen progress averages 50.0, held-out 53.6, and overall 51.1 out of 100.
Reaching and carrying without a successful final placement can earn partial progress but zero complete-task success. Thus 51.1 progress cannot be called 51.1% success. The seen/held-out groups also have unmatched difficulty.

### Matched Fine-Tuning Data​
Fifteen real tasks use approximately 500 demonstrations each and matched evaluation:

 | Model | Manipulation, 10 | Reasoning, 5 | Overall
 | WALL-OSS-0.5 | 61.1 | 59.3 | 60.5
 | π0.5 | 35.0 | 58.9 | 43.0
 | DreamZero | 33.7 | 32.7 | 33.4
These are progress scores. The overall π0.5 gap is 17.5 points, but the reasoning gap is only 0.4. Object matching and fruit-basket placement still favor π0.5.

### Controlled Ablations​
In the from-scratch ablation on five real tasks, co-training scores 57.00 progress versus 36.68 for flow-plus-multimodal training without action CE, 31.93 for stop-gradient, and 49.58 for a two-stage warm-up that first stops gradients and then switches to co-training. A separate four-task tokenizer study improves continuous-execution progress from 29.3 to 48.1 with RVQ. These subsets must remain separate from the fifteen-task main comparison.Gradient and co-training ablations from scratch. Source: the WALL-OSS-0.5 paper. Average progress across five physical tasks is 36.68 for flow only, 31.93 with stopped gradients, 49.58 for a two-stage warm-up that first stops gradients and then switches to co-training, and 57.00 for full co-training. These are progress scores, not full-task success rates.

## LeRobot Integration and Training Boundaries​
Version 0.7.0 supports continuous control and language generation/training. Narrower state/actions are normalized and padded to 26D; outputs are cropped before unnormalization. Padding does not convert joints into end-effector coordinates.

--policy.path=lerobot/wall-oss-0.5
--policy.device=cuda
--policy.dtype=bfloat16

These are loading fragments for target fine-tuning. Align camera_key_mapping, physical units, and statistics. The complete RVQ autoregressive action-training path is not exposed, so adapter fine-tuning is not reproduction of three-objective pretraining. New robot interfaces still require preparation and adaptation.

## Conclusion​
WALL-OSS-0.5 uses discrete action supervision to shape a control-aware backbone while preserving multimodal knowledge and continuous action gradients. Action-space supervision emphasizes high-noise reconstruction. Task progress, complete success, original pretraining, and adapter functionality must remain distinct.

Edit this page
Last updated on Nov 20, 2026 by liujunjie
