<!-- https://wiki.seeedstudio.com/robotics/paper_reading_nat_vla/ — text extracted from the <article> element, captured 2026-12-06. Page 'Last updated' 2026-12-01. Equations appear as KaTeX text (MathML + TeX annotation + rendered glyphs, so each is repeated). Images are not captured; their alt text and URLs, and the outbound links, are listed here.
Images:
   :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/huggingface-logo.svg
  NAT action encoding, four-stage quantization, and decoding, alongside the causal encoder and decoder stacks :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/nat-vla/fig-01-nat-architecture.png
  A 17-dimensional action splits into three groups of up to seven dimensions, with zero padding in the last group :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/nat-vla/fig-02-action-dimensions.png
  Gray marks steps already executed, magenta marks the frozen token prefix, and teal marks tokens generated from the new observation :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/nat-vla/fig-03-token-prefix-rtc.png
  Start and goal views for towel folding, turning on a scale, placing a marker in a bin, and placing grapes on a plate :: https://files.seeedstudio.com/wiki/robotics/projects/rebot_arm/paper_reading/nat-vla/fig-06-real-robot-tasks.png
Links:
  https://arxiv.org/html/2611.28873v1
  https://huggingface.co/docs/lerobot/main/en/nat_vla
  https://github.com/Seeed-Studio/wiki-documents/blob/docusaurus-version/sites/en/docs/Robotics/Robot_Kits/reBot_Arm/Courses/Paper_Reading/Paper_Reading_NAT_VLA.md
-->
-
- Paper Deep-Dives
- Part 2 · Lightweight VLA Models & Efficient Deployment
- NAT VLA — Streaming Action Tokens

SEEED STUDIO · PAPER DEEP-DIVE

# NAT VLA: Moving Before the Full Action Chunk Is Ready
NAT: Scaling Causal Neural Action Tokenizers Across Embodiments

- Causal tokenization
- Streaming decoding
- Real-time chunkingarXivRead the paper↗ Hugging Face · LeRobot NAT VLA docs ↗
Key LeRobot settings

- --policy.type=nat_vla initializes from ahad-j/nat-vla-450m by default.

- --policy.setup and --policy.control_mode describe the robot setup and the control convention in the data.

- The default tokenizer has chunk_size=32. Set n_action_steps to the number of steps to consume per prediction.

- Token-prefix RTC with the default tokenizer supports up to 7 action dimensions and prefix lengths of 8, 16, or 24 steps. See the integration section for the synchronous configuration rules.

A robot arm needs to put a marker in a bin. Its plan spans 32 steps. The first few bring the gripper to the marker, and the later steps close the gripper and lift it. If the model already has enough information to approach the marker, can the arm start moving while the rest of the plan is still being generated?
This article follows arXiv v1 by Ahad Jawaid, Alexander Swerdlow, and Yu Xiang. The experiments follow the paper's protocols, and the integration settings follow LeRobot main.

## Prerequisites: Action Steps and Action Tokens​
One control update is one action step. It can contain several values, such as six joint targets and one gripper target. A sequence of HHH steps forms an H×DH\times DH×D action chunk, where DDD is the action width. At 30 Hz, 32 steps cover about 1.07 seconds.
An action tokenizer compresses that numerical trajectory into discrete tokens. A vision-language-action model (VLA) predicts the tokens from images, an instruction, and robot state. A decoder recovers the numerical commands. One token can contribute to several steps, and one step can depend on several tokens.
In the FAST / π0-FAST deep dive, FAST compresses the trajectory in the frequency domain and ordinarily waits for the full token sequence before decoding. NAT orders tokens by when their actions can be decoded, so the policy can hand off part of the chunk early.

## Abstract and Reading Guide​
Abstract in brief. The authors study a shared action representation across robots using roughly 49,000 hours of motion data from several sources. Their neural action tokenizer (NAT) can recover early actions from a token prefix. They evaluate transfer to held-out embodiments, task success of a VLA trained with NAT, and the latency of producing its first executable actions.
Reading note. Track which component is trained in each experiment. The tokenizer learns to represent numerical trajectories. A VLA learns which trajectory to produce given an observation and a task. In the held-out embodiment comparison, the tokenizer has not seen the evaluation robots, while the downstream policies still train on demonstrations from the target benchmarks.

## Core Method: A Causal Action Tokenizer​
NAT builds on the Neural Action Codec (NAC). An encoder compresses action chunks into continuous latents. Multi-scale finite scalar quantization (MS-FSQ) turns those latents into discrete codes. The decoder reconstructs the trajectory from the quantized latents with a linear output layer.NAT architecture and token order. Cropped from Figure 1 on page 3 of the NAT paper (arXiv:2611.28873v1). The inset numbers tokens in emission order. The stacks on the right show the causal encoder and decoder.
FSQ bounds each projected channel and rounds it to a fixed set of levels. For example, channels with three and four levels have 12 joint codes. The multi-scale quantizer starts with a coarser time window and broadcasts its quantized contribution to the corresponding positions. Finer stages encode what remains, recovering more local detail.
The paper uses left-padded convolutions and a forward LSTM in the encoder. Decoder convolutions, attention, and normalization are limited in time, so the output for latent ttt depends only on the quantized latents through ttt. A coarse code can be shared by two neighboring latents. The first actions become available once all stages needed by the first latent have arrived. See Figure 1 in Section IV.

### How 32 Steps Become 14 Tokens​
Universal NAT, the tokenizer used by the paper's VLA, represents 32 steps per group with four latents of eight steps each. The coarsest stage uses one token for every two latents. Each of the other three stages uses one token per latent. The second and fourth latents can therefore reuse a coarse token that has already arrived.

 | Newly generated tokens | Additional steps available | Tokens so far
 | 1–4 | Steps 1–8 | 4
 | 5–7 | Steps 9–16 | 7
 | 8–11 | Steps 17–24 | 11
 | 12–14 | Steps 25–32 | 14Teaching timeline based on Section IV-B and Appendix B of the paper. The counts apply to one action group of up to seven dimensions.
Once four tokens are available, the decoder can return steps 1–8. Adding later tokens exposes additional steps and leaves those first eight unchanged. After the first token arrives, the decoder is still waiting for the other stages that make up the first latent.
Across embodiments, action dimensions are split into groups of up to seven. The paper can group by arm when a dataset defines arms, and masks zero-padded dimensions out of the reconstruction loss. For a 14-dimensional bimanual robot, each group produces 14 tokens, and the two decoded groups are combined into 32 bimanual steps. With LeRobot's default tokenizer, multi-group actions arrive as a full chunk. Streaming is available for a single group. Joint order, units, and control mode still need to be consistent.Using one tokenizer for different action widths. Cropped from Figure 2 on page 4 of the NAT paper. The 17 channels split into groups of seven, seven, and three. Padding fills the last group to seven.

## What the Tokenizer and the VLA Learn​

 | Stage | Training signal | What it learns
 | NAT tokenizer training | Mean squared reconstruction error on normalized action chunks | Recover numerical trajectories from discrete codes
 | NAT VLA robot pretraining | Predict action tokens on top of LFM2-VL-450M with NAT frozen | Generate action representations from images, language, and robot state
 | Target fine-tuning | Continue VLA training with target-robot and task demonstrations | Adapt generation to the target control interface
The tokenizer corpus spans 156 datasets from physical robots, simulation, handheld grippers, and human hands. Universal NAT is trained on roughly 49,000 hours of that motion data. The VLA uses a separate seven-robot pretraining mixture of about 1,843 hours, including SO-100/101, bimanual YAM, and DROID. See Appendices A, B, and F.
In LeRobot, the processor turns camera images, the task, the named robot setup, binned state, and the control mode into model input. During inference, the VLA generates action tokens one at a time, the frozen NAT decoder recovers normalized actions, and the postprocessor restores the control units. During training, tokenized demonstration actions provide the target sequence.

## Real-Time Chunking: Connecting Consecutive Chunks​
Streaming reduces the wait for the first actions within a chunk. Real-time chunking (RTC) also helps at a chunk boundary. Suppose the current plan executes 16 steps. Just before step 9, inference can start from a fresh camera observation while steps 9–16 of the old chunk are about to execute.

- Place those eight actions at the beginning of the new chunk, pad the rest by repeating the last action, and encode its first four tokens.

- Hold those tokens fixed and generate the remaining tokens from the new observation. The old chunk is still responsible for executing those eight actions.

- Switch to the actions after the prefix. The prefix acts as a condition for generation because the robot has already executed those steps. In LeRobot's synchronous mode this prediction covers 24 steps, including eight overlapping steps and 16 new steps.
Connecting two chunks with a fixed prefix. Cropped from Figure 3 on page 4 of the NAT paper. Magenta marks actions still to execute from the old chunk. Teal marks the continuation generated from the new observation.
The prefix approximately reconstructs the overlapping actions because quantization is lossy. The paper measures continuity using the average absolute change in normalized actions. In Appendix Table XVII, RTC lowers the fine-tuned policy's cross-chunk change from 0.126 to 0.065, with 0.031 between adjacent steps within the same chunk. Success still has to be measured on the task. See Figure 3 and Appendix F.

## Experiments: Success, Latency, and Chunk Transitions​

### Transfer to held-out embodiments​
Table I holds the evaluation robots out of tokenizer training and trains the downstream policy on the benchmark demonstrations. Across four benchmarks, NAT averages 47.0% and FAST 43.4%. NAT leads on LIBERO-Long and RoboCasa, while FAST leads on Meta-World and OAT on RoboMimic. This comparison uses standard NAT at 28 tokens per group. The VLA experiments use Universal NAT at 14.
In Table II, using only human hand motion to train the NAT tokenizer changes LIBERO-Long success from 77.9% to 74.4%. The downstream policy still trains on LIBERO demonstrations in both cases. This measures how much transferable action structure the tokenizer can learn from hand motion alone.

### NAT VLA and FAST+ VLA under a shared recipe​
Table V uses LFM2-VL-450M as the common backbone. When executing through action tokens, average success across four simulation benchmarks is 61.4% for NAT and 37.4% for FAST+. Fine-tuning NAT directly from the base VLM gives 54.9%, so robot pretraining adds 6.5 percentage points under this recipe.
On a Trossen AI Solo arm, Table VII compares folding a towel, turning on a scale, putting a marker in a bin, and placing grapes on a plate. Over 10 trials per task, NAT averages 55% and FAST+ 35%. On the grape task, NAT scores 20% and FAST+ 70%. Low offline action error can still leave a consequential offset when the gripper reaches for an object.Trossen AI Solo hardware evaluation. Cropped from Figure 6 on page 6 of the NAT paper. Each pair shows the task's starting scene and the goal state.

### What 19 ms Measures, and What Flow Matching Adds​

 | Inference path from Table VI | First actions available | Full chunk available
 | NAT tokens | 19.0 ms | 39.5 ms
 | FAST+ tokens | 97.5 ms | 97.5 ms
 | Experimental NAT VLA flow-matching expert | 42.0 ms | 42.0 ms
The timings use an RTX 4090, batch size 1, and CUDA Graphs. NAT's first eight steps come from four tokens, and the full chunk uses 14. End-to-end robot response also depends on camera capture, transport, and the control loop.
The experimental flow expert raises NAT VLA's mean to 73.6%, compared with 61.4% for its token route. The two LIBERO confidence intervals overlap, while the gap is larger on other tasks. The flow experiments add mid-training and change the training recipe, so this comparison covers two training and inference routes. LeRobot's released nat_vla policy exposes the token route. See Section V and the LeRobot implementation.

## LeRobot Integration: LIBERO and Robot Setup​
These commands follow LeRobot main. Install the extras in a LeRobot source checkout and use the official LIBERO example to verify data loading, fine-tuning, and evaluation.

pip install -e ".[nat_vla,training,libero]"

lerobot-train \
  --policy.type=nat_vla \
  --policy.setup="single franka robotic arm in libero" \
  --policy.control_mode="delta end-effector pose" \
  --policy.repo_id="${HF_USER}/nat_vla_libero" \
  --policy.push_to_hub=false \
  --dataset.repo_id=lerobot/libero \
  --batch_size=64 \
  --steps=50000 \
  --output_dir=outputs/nat_vla_libero

lerobot-eval \
  --policy.path=outputs/nat_vla_libero/checkpoints/last/pretrained_model \
  --env.type=libero \
  --env.task=libero_spatial

Set HF_USER to your Hub username first. For a 24 GB GPU, the official guide uses --batch_size=16 --accelerator.gradient_accumulation.steps=4 --steps=200000. Accumulating four microbatches keeps the effective batch size at 64. The step count increases because --steps counts microbatches. This example evaluates one suite. The paper's joint experiment uses four distinct benchmarks.

 | Integration point | What to check
 | Normalization | Actions require min and max. State uses q01 and q99 by default. Match the statistics to the dataset and checkpoint.
 | Initialization and loading | --policy.type=nat_vla starts from the base model. --policy.path loads a saved policy and its processors.
 | Robot configuration | Align camera keys, state fields, action order, and units. Set setup and control_mode to describe your data and hardware.
 | Synchronous RTC | With the default tokenizer, n_action_steps=16 and rtc_steps=8 satisfy rtc_steps <= n_action_steps <= chunk_size - rtc_steps. Actions can have at most seven dimensions.
 | Asynchronous or remote RTC | The runtime uses a valid prefix from the remaining actions to cover the inference delay. The execution horizon must accommodate that prefix. See the RTC deployment guide.
Use a checkpoint fine-tuned on the target robot for hardware deployment. The official example uses SO-100. For reBot or SO101, check that camera keys, dataset action semantics, and the driver agree. The base model card lists the LFM Open License v1.0 for the weights. The LeRobot integration uses Apache 2.0.

## Takeaways and Limits​
NAT arranges action tokens so a prefix can be decoded along the time axis. Time to first action measures the benefit of streaming. The size of the jump between chunks measures RTC's effect on continuity. Task success measures whether the policy actually accomplishes the intended behavior.
The default checkpoint represents each group with a fixed horizon and token budget. Streaming and token-prefix RTC depend on how action dimensions are grouped. Fine contact tasks remain sensitive to accuracy and feedback frequency. Evaluate them on the target robot with latency, chunk transitions, and task success reported separately.

Edit this page
Last updated on Dec 1, 2026 by LiuJunJie
