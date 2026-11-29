Sources: https://github.com/huggingface/lerobot/releases/tag/v0.7.0 (release notes, via GitHub API, published 2026-11-05T17:13:20Z) and https://huggingface.co/blog/lerobot/lerobot-release-v070 (release blog)
Retrieved: 2026-11-29

===== DOCUMENT 1: GitHub release notes (verbatim markdown) =====

## Release Blog
https://huggingface.co/blog/lerobot/lerobot-release-v070

https://github.com/user-attachments/assets/baafd00b-7f3e-48ee-bafb-619c3a0ecb44

## ⚠️ Breaking changes (v0.6.1 -> v0.7.0)

v0.7.0 rebuilds installation, training, inference and the hardware layer. A few changes need your attention when upgrading:

**Installation**
- On Linux, `torch` and `torchvision` now come from PyPI as CUDA 13 builds (NVIDIA driver 580.65 or newer); the `cu128` index is gone. For older drivers, install torch from a CUDA 12 index first (see the installation guide). macOS needs 14+ (15+ for MPS).
- Pins moved: `transformers` 5.22, `huggingface-hub>=1.31,<3`, `motorbridge` 0.5, `datasets<6`, `Pillow<14`, `torchcodec<0.18`.

**Training**
- Weights & Biases is replaced by Trackio (the `training` extra installs `trackio`): `--wandb.*` is now `--trackio.*`, `entity`/`mode` have no equivalent, remote jobs with tracking need `--trackio.space_id`, and checkpoints are no longer uploaded as artifacts by default.
- FSDP1 is replaced by FSDP2/HSDP (`--parallelism.dp_shard`, `--parallelism.dp_replicate`, `--accelerator.*`); mixed precision is set with `--accelerator.mixed_precision`. FSDP checkpoints saved with lerobot ≤ 0.6.x cannot be resumed (their `model.safetensors` still loads), and Accelerate YAML/env configuration is rejected unless `LEROBOT_ALLOW_ACCELERATE_ENV=1`.
- `--policy.use_peft=true` alone now trains LoRA instead of silently fully fine-tuning.
- Image transforms are batched: `GaussianNoise`, `MotionBlur`, `GaussianPatchBrightness`, `RandomShadow`, `CoarseDropout`, `GammaCorrection` and `PlanckianJitter` were silent no-ops on uint8 frames and now apply. `ImageTransforms` takes tensors only; the per-sample classes are deprecated.

**Inference & rollout**
- `lerobot.async_inference` and `lerobot[async]` are removed: use `lerobot[remote]`, `lerobot-policy-server` and `lerobot-rollout --inference.type=remote`. `lerobot.rollout.inference` moved to `lerobot.inference`.
- `select_action` / `predict_action_chunk` may return a `PolicyOutput` (`{"action", "prediction"}`) instead of a bare tensor; use `policy_output_to_transition` when calling them directly.
- With `--interpolation_multiplier>1`, rollout strategies record one frame per policy action instead of one per tick.

**Simulation & environments**
- `lerobot.envs.<sim>` moved to `lerobot.sim.integrations.<sim>`, env configs are named `*EnvConfig` (`LiberoEnv` -> `LiberoEnvConfig`), and in-process envs return canonical observations (HWC uint8 images, flat float32 state; map camera names with `--rename_map`). `--env.type` is unchanged.
- Removed env fields: Aloha/PushT `observation_height`/`observation_width`, MetaWorld `episode_length`/`multitask_eval`, RoboTwin `obs_type`/`render_mode`. MetaWorld's default task is `metaworld-push-v3`.
- EnvHub `make_env` is called without `cfg` and must return an unwrapped `SyncVectorEnv`/`AsyncVectorEnv` unless `--env.use_native_batch=true`.

**Policies**
- `dtype` is the single precision key of every policy config; `torch_dtype`, `vlm_dtype`, `model_params_fp32` and `model_dtype` are ignored or removed. In Python pass `torch.bfloat16`, not a string.
- MolmoAct2: `enable_lora_vlm`, `enable_lora_action_expert` and `train_action_expert_only` are replaced by `--policy.train_mode_vlm={fft,lora,freeze}`; `action_mode` defaults to `continuous`.
- EO1: `chunk_size` and `n_action_steps` default to 16.
- VLA-JEPA: checkpoints trained before the RoPE fix need `--policy.world_model_rope_legacy=true`; `binarize_gripper_action` and `pre_snap_gripper_action` default to `false`.

**Datasets**
- `--dataset.streaming=true` uses a new disk-less episode-pool reader with `--dataset.streaming_*` options; `Backtrackable` is removed.

**Hardware**
- Feetech and Dynamixel run on one rustypot-backed `SerialMotorsBus` (`lerobot[feetech]`/`[dynamixel]` install `rustypot` instead of the vendor SDKs). `FeetechMotorsBus`/`DynamixelMotorsBus` are deprecated aliases, `OperatingMode`/`TorqueMode` give way to `bus.set_operating_mode("position")`, and the control tables, `encoding_utils` and the SDK-level helpers (`broadcast_ping`, `scan_port`, ...) are removed. Calibration files are unchanged.
- reBot B601: the config is driven by `motor_family` (`dm`, `rs`); `gripper_mit_kp`/`gripper_mit_kd` are removed and per-joint gains take a dict instead of a list.

## What's Changed
* chore(dependencies): Bump lerobot to 0.6.2 by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4313
* add third party hardware section by @NikodemBartnik in https://github.com/huggingface/lerobot/pull/4308
* fix(lekiwi): relative target keyerror by @zuoxingdong in https://github.com/huggingface/lerobot/pull/4281
* feat(data): add recipe-driven language supervision by @pkooij in https://github.com/huggingface/lerobot/pull/4182
* feat(train): parallel training framework — FSDP2, HSDP, gradient accumulation, and DCP checkpoints by @HaomingSong in https://github.com/huggingface/lerobot/pull/4010
* feat(train): split phase timing metrics by @pkooij in https://github.com/huggingface/lerobot/pull/4344
* fix(dataset): use conservative bounds for quantile aggregation instead of incorrect weighted mean by @aHiroakiIshikawa in https://github.com/huggingface/lerobot/pull/3804
* fix(train): repair the two CI failures introduced by #4010 by @HaomingSong in https://github.com/huggingface/lerobot/pull/4347
* feat(train): add opt-in EMA of the policy weights (--ema.enable=true) by @alejodosr in https://github.com/huggingface/lerobot/pull/4323
* test(ema): Rename test that trips TruffleHog's Lob detector by @pkooij in https://github.com/huggingface/lerobot/pull/4371
* fix(tests): port the multi-GPU FSDP test off the superseded accelerate YAML flow by @pkooij in https://github.com/huggingface/lerobot/pull/4370
* docs: add API documentation infrastructure by @pkooij in https://github.com/huggingface/lerobot/pull/4348
* chore: sort imports in vla_jepa tests by @pkooij in https://github.com/huggingface/lerobot/pull/4354
* fix(datasets): resolve only recipe-referenced bindings by @pkooij in https://github.com/huggingface/lerobot/pull/4382
* fix(ci): benchmark jobs skipped for forks by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4411
* fix(rollout): align state order with checkpoint by @pkooij in https://github.com/huggingface/lerobot/pull/4416
* feat(pi05): add optional visual and proprioceptive MEM by @pkooij in https://github.com/huggingface/lerobot/pull/4076
* perf(policies): move image normalization to device in prepare_observation_for_inference by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4433
* fix(legacy depth markers): unifying legacy depth markers across the codebase by @CarolinePascal in https://github.com/huggingface/lerobot/pull/4428
* Warn when freezing VLA-JEPA Qwen conditioning by @WOLIKIMCHENG in https://github.com/huggingface/lerobot/pull/4421
* fix(control): unify control-loop pacing and cadence reporting by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4423
* fix: use <= instead of < for timestamp tolerance comparison in video_utils by @walle250ai in https://github.com/huggingface/lerobot/pull/3423
* fix(vla_jepa): add opt-in causal world-model context to stop future-frame leakage by @ravediamond in https://github.com/huggingface/lerobot/pull/4381
* feat(rollout): interactive sessions — chat-style CLI and programmatic rollout control by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4380
* (add) SONIC decoder by @nepyope in https://github.com/huggingface/lerobot/pull/4090
* feat(policies): vla-jepa refactoring by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4425
* feat(pi05): add optional training-time RTC by @pkooij in https://github.com/huggingface/lerobot/pull/4056
* fix(molmoact2): align continuous training with official recipe by @hq-fang in https://github.com/huggingface/lerobot/pull/4249
* perf(fastwam): add compiled cached action inference by @darthjaja6 in https://github.com/huggingface/lerobot/pull/4491
* fix(rl): guard learner checkpoint saving against non-positive save_freq by @HaomingSong in https://github.com/huggingface/lerobot/pull/4479
* fix(tests): fix peft cli test by @HaomingSong in https://github.com/huggingface/lerobot/pull/4477
* fix(datasets): keep small splits from dropping episodes in split_dataset by @VihaanAgarwal in https://github.com/huggingface/lerobot/pull/4001
* fix(datasets): reject mismatched aggregate roots by @tandede in https://github.com/huggingface/lerobot/pull/4488
* docs: correct calibration guide grammar by @POPOXR in https://github.com/huggingface/lerobot/pull/4508
* feat(datasets): native support for LeRobot datasets stored as LanceDB datasets by @AyushExel in https://github.com/huggingface/lerobot/pull/4363
* chore: update full_tests.yml by @hf-security-analysis[bot] in https://github.com/huggingface/lerobot/pull/4531
* add upper bounds for lancedb dependencies by @AyushExel in https://github.com/huggingface/lerobot/pull/4532
* support non-default backends in foxglove playback by @AyushExel in https://github.com/huggingface/lerobot/pull/4542
* Fix reset config joint positions encoding by @s1lent4gnt in https://github.com/huggingface/lerobot/pull/4545
* add dataset reader registry for storage backends by @AyushExel in https://github.com/huggingface/lerobot/pull/4541
* make eval_split format aware by @AyushExel in https://github.com/huggingface/lerobot/pull/4543
* fix(datasets): answer delta queries through cached single-column views by @Rick0525 in https://github.com/huggingface/lerobot/pull/4314
* fix(kinematics): iterate inverse_kinematics to convergence by @0o8o0-blip in https://github.com/huggingface/lerobot/pull/3613
* feat(rollout): bring your own strategy by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4559
* dataset-via keep --root as a string so object-store URIs are not mangled by @AyushExel in https://github.com/huggingface/lerobot/pull/4566
* docs: move optional encoder comments outside continued commands by @A-lost-unicorn in https://github.com/huggingface/lerobot/pull/4461
* fix(envs): make MetaWorld task descriptions unique by @sawhney17 in https://github.com/huggingface/lerobot/pull/4410
* docs(reachy2): replace unavailable acquisition server workflow by @ethanvillalovoz in https://github.com/huggingface/lerobot/pull/4418
* fix(pi05): match time_mlp modules in default PEFT targets by @jt-z in https://github.com/huggingface/lerobot/pull/4494
* fix(robots): honour the configured sdk_url on EarthRover Mini Plus by @cagataycali in https://github.com/huggingface/lerobot/pull/4515
* fix(stats): skip video download with image stats by @sawhney17 in https://github.com/huggingface/lerobot/pull/4396
* feat(wandb): expose resume and console settings by @kkipngenokoech in https://github.com/huggingface/lerobot/pull/4480
* Make PI0 and PI0.5 text tokenizers configurable by @algattik in https://github.com/huggingface/lerobot/pull/4506
* fix(record): preserve compressed image setting during reset by @timothyanderson096-ocdealcheck in https://github.com/huggingface/lerobot/pull/4527
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4318
* chore: update AI policy by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4590
* chore(ci): refresh claude action to latest model by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4593
* chore(ci): increase max turns claude by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4597
* feat(policies): make the training recipe the language contract by @pkooij in https://github.com/huggingface/lerobot/pull/4183
* docs(docker): add community-maintained Jetson Dockerfile and installation note by @ravediamond in https://github.com/huggingface/lerobot/pull/4599
* feat(eo1): add language runtime and text supervision + base model by @pkooij in https://github.com/huggingface/lerobot/pull/4235
* fix: preserve frame_index through processors by @philippguevorguian in https://github.com/huggingface/lerobot/pull/4585
* fix: flatten grouped action feature names by @philippguevorguian in https://github.com/huggingface/lerobot/pull/4587
* fix: synchronize rollout and policy devices by @philippguevorguian in https://github.com/huggingface/lerobot/pull/4586
* feat(wall-x): add language runtime and text supervision by @pkooij in https://github.com/huggingface/lerobot/pull/4234
* feat(eval): report success counts and 95% Wilson intervals at every aggregation level by @Rahillasne in https://github.com/huggingface/lerobot/pull/4628
* feat(g1): select end effector and camera options through config by @nepyope in https://github.com/huggingface/lerobot/pull/4645
* fix(processors): make relative actions work with a stacked observation state by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4656
* feat(policies): add LaWAM policy by @Nemo-1024 in https://github.com/huggingface/lerobot/pull/3999
* fix(rollout): carry --duration to dataset.episode_time_s for episodic by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4448
* docs: document lancedb dataset backend by @AyushExel in https://github.com/huggingface/lerobot/pull/4567
* LanceDB loader quick wins: fail-closed open, lazy blob handles, row ids resolved once by @AyushExel in https://github.com/huggingface/lerobot/pull/4565
* docs: show default values for rollout display_data and sentry flags by @cetiennec in https://github.com/huggingface/lerobot/pull/4667
* refactor(processors): one path for building processors from a checkpoint by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4701
* feat(train): add support for fp16 mixed precision by @HaomingSong in https://github.com/huggingface/lerobot/pull/4652
* fix(train): only record gpu_mem_gb when the tracker declares it by @HaomingSong in https://github.com/huggingface/lerobot/pull/4714
* feat(rollout): add-relative-action support to the synchronous inference engine by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4057
* perf(pi05): batch cameras and autocast siglip inference by @nepyope in https://github.com/huggingface/lerobot/pull/4426
* perf(unitree_g1): cap ONNX Runtime thread pool for sim by @nepyope in https://github.com/huggingface/lerobot/pull/4264
* fix(rollout): align sync and rtc action/state ordering by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4452
* fix(rtc): chunk-splice jump and mean-action seam by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4454
* feat(calibration): show the homing position as an ASCII diagram by @cetiennec in https://github.com/huggingface/lerobot/pull/4669
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4600
* Scope GITHUB_TOKEN permissions per job by @hf-security-analysis[bot] in https://github.com/huggingface/lerobot/pull/4731
* chore(mypy): cover lerobot_types by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4733
* Pin GitHub Actions to commit SHAs by @hf-security-analysis[bot] in https://github.com/huggingface/lerobot/pull/4732
* chore(mypy): cover datasets by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4734
* chore(mypy): cover utils by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4735
* chore(mypy): cover teleoperators by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4736
* chore(mypy): cover common by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4737
* Add FLUX 3 Action policy by @ASchwad in https://github.com/huggingface/lerobot/pull/4739
* fix(tests): restore TF32 after Flux training tests by @pkooij in https://github.com/huggingface/lerobot/pull/4740
* chore(mypy): cover data_processing by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4752
* chore(mypy): cover jobs by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4753
* chore(mypy): cover robot by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4754
* chore(mypy): cover rollout by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4756
* chore(mypy): cover processor by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4757
* chore(mypy): cover rewards by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4759
* chore(mypy): cover async_inference by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4760
* chore(mypy): cover policies by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4763
* chore(mypy): cover scripts by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4762
* refactor(datasets): use module loggers consistently by @yanghua in https://github.com/huggingface/lerobot/pull/4744
* chore(mypy): one ruleset for the whole codebase and mypy 2.3.1 by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4766
* chore(ci): use 2 instead of 4 gpus for multi-gpu test by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4771
* Feat/rebot b601 motor family by @s1lent4gnt in https://github.com/huggingface/lerobot/pull/4535
* fix(datasets): preserve Lance batch metadata during cache eviction by @yanghua in https://github.com/huggingface/lerobot/pull/4755
* docs: fix RoboCerebra project page and SONIC links by @pratikgx in https://github.com/huggingface/lerobot/pull/4787
* fix(policies): pass renamed dataset features to set_dataset_feature_metadata by @zuoxingdong in https://github.com/huggingface/lerobot/pull/4802
* docs(datasets): introduce the dataset visualizer earlier, with screenshots by @s1lent4gnt in https://github.com/huggingface/lerobot/pull/4793
* docs: align tutorial training dataset with recording by @ethanvillalovoz in https://github.com/huggingface/lerobot/pull/4799
* fix(annotations): store VQA bbox and keypoint coordinates as [0, 1] image fractions by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4819
* refactor(dtype): unify the dtype configuration of policies by @HaomingSong in https://github.com/huggingface/lerobot/pull/4786
* chore(ci): increase timeout and max-turns claude action by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4841
* feat(flow-matching): share sampling primitives across policies (groot, evo1, wall_x) by @nepyope in https://github.com/huggingface/lerobot/pull/4077
* feat(hub): take the model card base_model and license from the Hub parent, and keep it across resumes by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4792
* fix(pi0): cast the timestep embedding to the action dtype by @nepyope in https://github.com/huggingface/lerobot/pull/4078
* feat: add FineART-VLA policy built on pi0.5 by @pkooij in https://github.com/huggingface/lerobot/pull/4184
* feat(policies): add DM05 policy by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4721
* feat(flow-matching): explicit flow convention for the shared Euler solver (groot, evo1, wall_x) by @nepyope in https://github.com/huggingface/lerobot/pull/4075
* feat(flow-matching): share training-input construction across policies by @nepyope in https://github.com/huggingface/lerobot/pull/4631
* feat(datasets): disk-less episode-pool video streaming by @pkooij in https://github.com/huggingface/lerobot/pull/3917
* fix(datasets): pass the training seed to the streaming dataset by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4871
* fix(fastwam): device-agnostic default for Wan VAE and text encoder by @li-lizhe in https://github.com/huggingface/lerobot/pull/4677
* Bump doc-builder workflow pin by @paulinebm in https://github.com/huggingface/lerobot/pull/4854
* perf(datasets): run image transforms on the GPU with image_transforms.backend=gpu by @brysonjones in https://github.com/huggingface/lerobot/pull/4627
* feat(streaming): use --num_workers with streaming datasets, up to 2.5x faster data loading by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4874
* feat(rollout): add remote inference engine by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4836
* Revert "feat(rollout): add remote inference engine" by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4936
* fix(pi05): drop dead state_proj from PEFT default targets by @ravediamond in https://github.com/huggingface/lerobot/pull/4751
* fix(motors): remove trailing space from Feetech Acceleration_Multiplier name by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4926
* perf(datasets): optimize Lance RGB batch decoding by @yanghua in https://github.com/huggingface/lerobot/pull/4804
* fix(motors): keep Feetech half-turn homing offsets representable by @cetiennec in https://github.com/huggingface/lerobot/pull/4940
* chore(dependencies): updating lower bounds on gym-pusht and gym-aloha dependencies by @CarolinePascal in https://github.com/huggingface/lerobot/pull/4950
* fix(hub): mark PEFT policies as adapters of their base model in the model card by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4952
* feat(rollout): add remote inference engine by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4937
* docs(rollout): improve remote inference docs by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4965
* feat(g1): support SONIC remote inference by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4955
* docs: add lerobot_camera_paxini to third-party sensors by @Jingyi-Z in https://github.com/huggingface/lerobot/pull/4606
* refactor(streaming): follow the import conventions in the streaming modules by @pkooij in https://github.com/huggingface/lerobot/pull/4865
* fix(streaming): release HTTP response bodies without waiting for cyclic GC by @pkooij in https://github.com/huggingface/lerobot/pull/4903
* perf(multi_task_dit): compile the vision encoder and DiT, dedup task strings in the processor by @brysonjones in https://github.com/huggingface/lerobot/pull/4621
* feat(rollout): steerable external vlm wiring by @molbap in https://github.com/huggingface/lerobot/pull/4675
* refactor(motors): one rustypot-backed SerialMotorsBus for Feetech and Dynamixel by @nicolas-rabault in https://github.com/huggingface/lerobot/pull/4672
* refactor(motors): share the hand calibration and the motor setup of serial-bus devices by @nicolas-rabault in https://github.com/huggingface/lerobot/pull/4867
* Fix: fix phone teleop enable signal, clarify the controls by @cetiennec in https://github.com/huggingface/lerobot/pull/4730
* fix(unitree-g1): correctly clear the SDK dq field for position commands by @davidwei in https://github.com/huggingface/lerobot/pull/4664
* feat(unitree-g1): add G1-23 embodiment support by @davidwei in https://github.com/huggingface/lerobot/pull/4651
* Unitree G1 hero video update by @NikodemBartnik in https://github.com/huggingface/lerobot/pull/5021
* feat(policies): accept the starting noise in predict_action_chunk by @shoumikhin in https://github.com/huggingface/lerobot/pull/4813
* fix(cameras): add the missing space in the OpenCV open-failure message by @varun-projects in https://github.com/huggingface/lerobot/pull/4910
* fix(cameras): small docstring fix in camera_opencv.py by @gui-miotto in https://github.com/huggingface/lerobot/pull/4901
* docs: add the OpenArm KER leader plugin to the third-party hardware page by @iamlakshya in https://github.com/huggingface/lerobot/pull/4899
* docs: list SO-ARM 102 under full robot kits by @brnikita in https://github.com/huggingface/lerobot/pull/5017
* docs: correct LIBERO-plus task counts and evaluation guidance by @aroraanushri in https://github.com/huggingface/lerobot/pull/4839
* fix(rl): guard learner log_freq against ZeroDivisionError by @ravediamond in https://github.com/huggingface/lerobot/pull/4750
* fix(wall_x): report incompatible checkpoint keys by @Samuel-Hills in https://github.com/huggingface/lerobot/pull/4761
* fix(datasets): reject image writers with no workers by @TinyGeek in https://github.com/huggingface/lerobot/pull/5019
* fix(datasets): warn only when the dataset is newer than the codebase by @horizonbymuneeb in https://github.com/huggingface/lerobot/pull/4852
* docs: link SO-ARM 102 kit details by @brnikita in https://github.com/huggingface/lerobot/pull/5028
* chore: update claude.yml by @hf-security-analysis[bot] in https://github.com/huggingface/lerobot/pull/4598
* fix(tests): restore torch.backends flags after real train() calls by @ravediamond in https://github.com/huggingface/lerobot/pull/4748
* fix(envs): explain that gym_manipulator cannot be built by make_env by @BrutalCaeser in https://github.com/huggingface/lerobot/pull/4997
* fix(scripts): don't crash lerobot-info when a package fails to import by @LinCanNerd in https://github.com/huggingface/lerobot/pull/4935
* feat(dataset-viz): show the language task in the Rerun viewer by @zuoxingdong in https://github.com/huggingface/lerobot/pull/4322
* fix(processor): retain device index across pipeline serialization by @JonnyFaeth in https://github.com/huggingface/lerobot/pull/4856
* fix(utils): retain NumPy Gaussian RNG cache precision by @dipeshbabu in https://github.com/huggingface/lerobot/pull/4706
* fix(datasets): weight sampled image stats by episode length by @AaravMehta-07 in https://github.com/huggingface/lerobot/pull/4949
* fix(datasets): honour quantile_list in get_feature_stats by @MohammadHijjawi97 in https://github.com/huggingface/lerobot/pull/4796
* fix(datasets): report a 29.97 fps stream rate by @SashaMIT in https://github.com/huggingface/lerobot/pull/4810
* fix(utils): preserve Python Gaussian RNG cache in checkpoints by @dipeshbabu in https://github.com/huggingface/lerobot/pull/4705
* fix(utils): restore seeded context RNG state on exceptions by @dipeshbabu in https://github.com/huggingface/lerobot/pull/4707
* Accept local dataset names in recording sanity check by @Hashim1999164 in https://github.com/huggingface/lerobot/pull/4674
* feat(optim): add opt-in fused Adam/AdamW flag by @tc-huang in https://github.com/huggingface/lerobot/pull/5023
* fix(smolvla): normalize uint8 images before resizing by @krmayn in https://github.com/huggingface/lerobot/pull/4292
* docs(robocasa): fix camera rename_map for smolvla_robocasa by @JFan5 in https://github.com/huggingface/lerobot/pull/4860
* feat(docker): add ROCm dockerfile for AMD Instinct GPUs by @Treemann in https://github.com/huggingface/lerobot/pull/4470
* fix(envs): use VLABench instruction as description by @tc-huang in https://github.com/huggingface/lerobot/pull/5022
* fix(configs): backfill pretrained_path in PreTrainedConfig.from_pretrained by @DanMo661 in https://github.com/huggingface/lerobot/pull/4648
* fix(streaming): make the sidecar lock timeout a setting by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4889
* fix(streaming): apply image transforms on the training thread when num_workers=0 by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4891
* fix(streaming): give the trainer's data-parallel rank to the streaming dataset by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4890
* feat(policies): add Wall-OSS-0.5 support by @pkooij in https://github.com/huggingface/lerobot/pull/4200
* fix: stabilize mypy checks and resolve repository type errors by @pkooij in https://github.com/huggingface/lerobot/pull/5045
* fix(wall-oss-05): preserve array typing in state discretization by @pkooij in https://github.com/huggingface/lerobot/pull/5055
* fix(vla_jepa): pair rotary frequencies with adjacent coordinates by @Afloat16 in https://github.com/huggingface/lerobot/pull/4835
* perf(streaming): cut sidecar build memory by 91% by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/4948
* feat(policies): add LingBot-VLA 2.0 by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4897
* feat(fastwam): add Faster-WAM (2.5-5.3x faster policy inference on A100) by @Hadrien-Cornier in https://github.com/huggingface/lerobot/pull/5049
* (docs) improvements and fixes  by @NikodemBartnik in https://github.com/huggingface/lerobot/pull/4812
* fix(peft): make --peft.* and --policy.use_peft one switch, detect adapters from the checkpoint by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4144
* Update the list of third party integrations by @NikodemBartnik in https://github.com/huggingface/lerobot/pull/5104
* fix(datasets): accumulate running stats in float64 to avoid zero/biased std by @CarolinePascal in https://github.com/huggingface/lerobot/pull/5107
* chore(ci): Make CI great again by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5069
* chore(ci): cut Fast Tests time by removing redundant work and redundant cases in the slowest tests by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5070
* chore(ci): run only the CUDA tests on the GPU job and build the large test models on the GPU by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5101
* docs(tests): mention the pytest tier and gpu marks in AGENTS.md by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5122
* fix(wandb): stop uploading training checkpoints as artifacts by default by @CarolinePascal in https://github.com/huggingface/lerobot/pull/5123
* docs(fastwam): use checkpoint with identity visual preprocessing by @C00kieMonsta in https://github.com/huggingface/lerobot/pull/5121
* fix(factory): keep the output features of a checkpoint at evaluation by @HaomingSong in https://github.com/huggingface/lerobot/pull/5077
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4745
* feat(train): support PEFT under sharded training (FSDP2, HSDP) by @HaomingSong in https://github.com/huggingface/lerobot/pull/5086
* fix(ci): pin robomme to the commit before RoboMME-Plus by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5139
* Bump doc-builder to get the docs machine-translated by @mishig25 in https://github.com/huggingface/lerobot/pull/5141
* docs(replay): correct bimanual SO port arguments by @WOLIKIMCHENG in https://github.com/huggingface/lerobot/pull/5135
* docs(eo1): update chunk_size and n_action_steps defaults to 16 by @ZainnQureshii in https://github.com/huggingface/lerobot/pull/5089
* feat(policies): add native Long-WAM training and inference by @Aaronhuang-778 in https://github.com/huggingface/lerobot/pull/5008
* perf(datasets): batch Lance depth video decoding by @yanghua in https://github.com/huggingface/lerobot/pull/4808
* fix(longwam): resize inference frames on their input device by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5144
* feat(policies): return a typed prediction alongside actions and show it in Rerun / Foxglove by @Maximellerbach in https://github.com/huggingface/lerobot/pull/3757
* feat(policies): accept the starting noise in predict_action_chunk for EO-1, EVO-1, WALL-OSS and Wall-OSS-0.5 by @shoumikhin in https://github.com/huggingface/lerobot/pull/4811
* fix(rollout): connect hardware after setup and close resources on failure by @s1lent4gnt in https://github.com/huggingface/lerobot/pull/4866
* refactor(utils): replace wandb with trackio by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/4954
* fix(xvla): compute select_action chunks through predict_action_chunk by @shoumikhin in https://github.com/huggingface/lerobot/pull/4827
* docs: fix dead Isaac Teleop and RealSense links by @sarankumar1325 in https://github.com/huggingface/lerobot/pull/5157
* feat(train): add FSDP2 MixedPrecisionPolicy and sync_each_batch by @HaomingSong in https://github.com/huggingface/lerobot/pull/5095
* perf(datasets): map Lance episode subsets with an O(num_episodes) index by @yanghua in https://github.com/huggingface/lerobot/pull/4974
* perf(groot): keep N1.7 camera frames on device during preprocessing by @Priyakarna13 in https://github.com/huggingface/lerobot/pull/5112
* feat(train): configurable TF32 for training and evaluation by @HaomingSong in https://github.com/huggingface/lerobot/pull/5096
* feat(optim): add the warmup_stable_decay scheduler by @HaomingSong in https://github.com/huggingface/lerobot/pull/5103
* feat(train): add LeRobot native EMA support with pluggable decays and sharded training by @HaomingSong in https://github.com/huggingface/lerobot/pull/5117
* chore(dependencies): allow filelock 4.x, require 4.2.1 or newer by @shoumikhin in https://github.com/huggingface/lerobot/pull/5154
* feat(rollout): log cadence, inference latency and memory periodically by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5156
* chore(dependencies): allow Pillow 13 by @ynaka81 in https://github.com/huggingface/lerobot/pull/5024
* fix(tests): restore proxy state with pytest 9.2 by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5165
* fix(dependencies): bump packaging upper bound for security advisories by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5166
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5167
* Support huggingface_hub 2.x (import httpx from huggingface_hub.utils) by @Wauplin in https://github.com/huggingface/lerobot/pull/5201
* Replace deprecated Hub upload and download APIs by @Wauplin in https://github.com/huggingface/lerobot/pull/5208
* feat(vla_jepa): opt-in world_model_rope_legacy for checkpoints trained before #4835 by @ravediamond in https://github.com/huggingface/lerobot/pull/5098
* fix(eo1): give the slow Qwen2.5-VL image processor CPU images by @shoumikhin in https://github.com/huggingface/lerobot/pull/5146
* Bump transformers version to 5.22 by @molbap in https://github.com/huggingface/lerobot/pull/5220
* fix(eval): collect predicted latents through PEFT wrapped model by @HaomingSong in https://github.com/huggingface/lerobot/pull/5092
* fix(configs): honor --policy.pretrained_revision in lerobot-train and lerobot-eval by @HaomingSong in https://github.com/huggingface/lerobot/pull/5197
* feat(train): add accelerate's InitProcessGroupKwargs in the accelerator config by @HaomingSong in https://github.com/huggingface/lerobot/pull/5206
* perf(datasets): stream-copy videos when deleting episodes by @nepyope in https://github.com/huggingface/lerobot/pull/4498
* feat(g05): add OpenGalaxea G0.5 policy integration  by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4445
* fix(datasets): reject duplicate episode indices in split_dataset by @creativityventures in https://github.com/huggingface/lerobot/pull/4985
* fix(fineart): spatial targets to use normalized annotations by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5224
* chore(dependencies): bump torch packages ceiling by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5210
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5175
* feat(policies): add Cosmos3 by @HaomingSong in https://github.com/huggingface/lerobot/pull/5134
* chore(dependecies): bump datasets by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5232
* feat(fastwam): add relative actions and per-sample loss reduction for RA-BC by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4657
* fix(xvla): apply the LIBERO env processors to LIBERO only and check the action conversion by @HaomingSong in https://github.com/huggingface/lerobot/pull/5084
* feat(robot): yam robot arm with motorbridge by @s1lent4gnt in https://github.com/huggingface/lerobot/pull/4855
* feat(sim): one simulator core for batched envs and sim robots, in-process or served by @Maximellerbach in https://github.com/huggingface/lerobot/pull/4888
* fix(dependencies): pillow bump by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5263
* feat(sim): NVIDIA RoboLab benchmark on Isaac Lab by @Maximellerbach in https://github.com/huggingface/lerobot/pull/5194
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5238
* test(yam): stamp fake CAN frames when received to fix flaky feedback tests by @CarolinePascal in https://github.com/huggingface/lerobot/pull/5265
* chore(dependencies): update uv.lock by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5267
* chore(dependencies): Bump lerobot to 0.7.0 by @imstevenpmwork in https://github.com/huggingface/lerobot/pull/5268

## New Contributors
* @aHiroakiIshikawa made their first contribution in https://github.com/huggingface/lerobot/pull/3804
* @alejodosr made their first contribution in https://github.com/huggingface/lerobot/pull/4323
* @walle250ai made their first contribution in https://github.com/huggingface/lerobot/pull/3423
* @ravediamond made their first contribution in https://github.com/huggingface/lerobot/pull/4381
* @darthjaja6 made their first contribution in https://github.com/huggingface/lerobot/pull/4491
* @VihaanAgarwal made their first contribution in https://github.com/huggingface/lerobot/pull/4001
* @tandede made their first contribution in https://github.com/huggingface/lerobot/pull/4488
* @POPOXR made their first contribution in https://github.com/huggingface/lerobot/pull/4508
* @AyushExel made their first contribution in https://github.com/huggingface/lerobot/pull/4363
* @Rick0525 made their first contribution in https://github.com/huggingface/lerobot/pull/4314
* @0o8o0-blip made their first contribution in https://github.com/huggingface/lerobot/pull/3613
* @A-lost-unicorn made their first contribution in https://github.com/huggingface/lerobot/pull/4461
* @sawhney17 made their first contribution in https://github.com/huggingface/lerobot/pull/4410
* @ethanvillalovoz made their first contribution in https://github.com/huggingface/lerobot/pull/4418
* @jt-z made their first contribution in https://github.com/huggingface/lerobot/pull/4494
* @kkipngenokoech made their first contribution in https://github.com/huggingface/lerobot/pull/4480
* @algattik made their first contribution in https://github.com/huggingface/lerobot/pull/4506
* @timothyanderson096-ocdealcheck made their first contribution in https://github.com/huggingface/lerobot/pull/4527
* @philippguevorguian made their first contribution in https://github.com/huggingface/lerobot/pull/4585
* @Rahillasne made their first contribution in https://github.com/huggingface/lerobot/pull/4628
* @Nemo-1024 made their first contribution in https://github.com/huggingface/lerobot/pull/3999
* @cetiennec made their first contribution in https://github.com/huggingface/lerobot/pull/4667
* @ASchwad made their first contribution in https://github.com/huggingface/lerobot/pull/4739
* @pratikgx made their first contribution in https://github.com/huggingface/lerobot/pull/4787
* @Hadrien-Cornier made their first contribution in https://github.com/huggingface/lerobot/pull/4871
* @li-lizhe made their first contribution in https://github.com/huggingface/lerobot/pull/4677
* @Jingyi-Z made their first contribution in https://github.com/huggingface/lerobot/pull/4606
* @molbap made their first contribution in https://github.com/huggingface/lerobot/pull/4675
* @davidwei made their first contribution in https://github.com/huggingface/lerobot/pull/4664
* @varun-projects made their first contribution in https://github.com/huggingface/lerobot/pull/4910
* @iamlakshya made their first contribution in https://github.com/huggingface/lerobot/pull/4899
* @brnikita made their first contribution in https://github.com/huggingface/lerobot/pull/5017
* @aroraanushri made their first contribution in https://github.com/huggingface/lerobot/pull/4839
* @Samuel-Hills made their first contribution in https://github.com/huggingface/lerobot/pull/4761
* @TinyGeek made their first contribution in https://github.com/huggingface/lerobot/pull/5019
* @horizonbymuneeb made their first contribution in https://github.com/huggingface/lerobot/pull/4852
* @BrutalCaeser made their first contribution in https://github.com/huggingface/lerobot/pull/4997
* @LinCanNerd made their first contribution in https://github.com/huggingface/lerobot/pull/4935
* @JonnyFaeth made their first contribution in https://github.com/huggingface/lerobot/pull/4856
* @dipeshbabu made their first contribution in https://github.com/huggingface/lerobot/pull/4706
* @AaravMehta-07 made their first contribution in https://github.com/huggingface/lerobot/pull/4949
* @MohammadHijjawi97 made their first contribution in https://github.com/huggingface/lerobot/pull/4796
* @SashaMIT made their first contribution in https://github.com/huggingface/lerobot/pull/4810
* @Hashim1999164 made their first contribution in https://github.com/huggingface/lerobot/pull/4674
* @krmayn made their first contribution in https://github.com/huggingface/lerobot/pull/4292
* @JFan5 made their first contribution in https://github.com/huggingface/lerobot/pull/4860
* @Treemann made their first contribution in https://github.com/huggingface/lerobot/pull/4470
* @DanMo661 made their first contribution in https://github.com/huggingface/lerobot/pull/4648
* @Afloat16 made their first contribution in https://github.com/huggingface/lerobot/pull/4835
* @C00kieMonsta made their first contribution in https://github.com/huggingface/lerobot/pull/5121
* @ZainnQureshii made their first contribution in https://github.com/huggingface/lerobot/pull/5089
* @Aaronhuang-778 made their first contribution in https://github.com/huggingface/lerobot/pull/5008
* @sarankumar1325 made their first contribution in https://github.com/huggingface/lerobot/pull/5157
* @Priyakarna13 made their first contribution in https://github.com/huggingface/lerobot/pull/5112
* @Wauplin made their first contribution in https://github.com/huggingface/lerobot/pull/5201
* @creativityventures made their first contribution in https://github.com/huggingface/lerobot/pull/4985

**Full Changelog**: https://github.com/huggingface/lerobot/compare/v0.6.1...v0.7.0

===== DOCUMENT 2: release blog (<main> text extracted, links inlined) =====

Back to Articles

#

		LeRobot v0.7.0: From Terabytes to Prompting Robots

 Community Article
Published
					November 5, 2026

  Upvote
25
-

-

-

-

-

-

- +19

Steven Palma
imstevenpmwork

Follow

 lerobot

Pepijn Kooijmans
pepijn223

Follow

 lerobot

Caroline Pascal
CarolinePascal

Follow

 lerobot

Khalil Meftah
lilkm

Follow

 lerobot

Maxime Ellerbach
maximellerbach

Follow

 lerobot

HaomingSong
HaomingSong

Follow

 lerobot

Nikodem Bartnik
nikodembartnik

Follow

 lerobot

Pablo Montalvo
Molbap

Follow

 lerobot

Martino Russi
nepyope

Follow

 lerobot

Etienne Chassaing
cetiennec

Follow

 lerobot

Nicolas Rabault
Nico-robot

Follow

 lerobot

Lysandre
lysandre

Follow

 lerobot

- TL;DR
- Table of contents
- Language in the loop: talk to your robot
- Interactive rollouts
- External VLM planner
- FineART: subtasks at scale
- Training with language annotations
- Datasets: train on terabytes without downloading them
- Disk-less streaming
- LanceDB: object storage at local-disk speed
- Augment on the GPU
- Training at scale: built for world action models
- FSDP2, HSDP and distributed checkpoints
- Recipes from large-model training
- Trackio: experiment tracking, the Hugging Face way
- World action models: imagine, then act
- Cosmos 3
- FLUX 3 Action
- LaWAM
- Long-WAM
- VLAs: the model zoo keeps growing
- G0.5
- LingBot-VLA 2.0
- DM0.5
- Wall-OSS-0.5
- Remote inference: big models, light robots
- Simulation and evaluation
- Hardware: more arms, more humanoids
- YAM
- reBot B601
- Unitree G1: SONIC and the 23-DoF variant
- Codebase: typed, shared, easier to extend
- Community & ecosystem
- 300 TB of open Physical AI data
- Final thoughts

Every robot policy starts as terabytes of demonstrations and ends as a robot following instructions. LeRobot v0.7.0 works on both ends of that road. The Hub now holds almost 300 TB of open Physical AI data in LeRobot format, with some of the largest datasets released in just the past few months. You can now train on these datasets directly from the Hub, a Storage Bucket or LanceDB, without downloading the datasets first. The training stack has been rebuilt for multi-billion-parameter world action models.

Once the robot is running, you can interact with its policy in real time. Without stopping the robot, you can alter its course, ask the model what it currently sees, or assign it a new goal to figure out autonomously. In between, v0.7.0 brings world action models from [NVIDIA](https://huggingface.co/nvidia), [Black Forest Labs](https://huggingface.co/black-forest-labs) and [RLinf](https://huggingface.co/RLinf), new VLAs, and remote inference that allows running big models on a GPU server while keeping the robot’s compute requirements low.

##

		TL;DR

LeRobot v0.7.0 puts language in the loop: interactive rollouts let you switch subtasks, ask questions and autosteer a running robot, using text-generating policies (FineART-VLA, Wall-OSS-0.5) or an external VLM planner. It adds four world action models (Cosmos 3, Long-WAM, FLUX 3 Action, LaWAM), four new VLAs (G0.5, LingBot-VLA 2.0, DM0.5, Wall-OSS-0.5), and a training stack built for them: FSDP2, HSDP, distributed checkpoints, support for FP16, EMA and Trackio. Policies can now run on a remote GPU with lerobot-policy-server, the Unitree G1 gets NVIDIA's SONIC whole-body controller, datasets stream from the Hub, Storage Buckets or LanceDB without downloading, and every simulator runs on one core, locally or served.

##

		Table of contents

- LeRobot v0.7.0: From Terabytes to Prompting Robots

- TL;DR

- Table of contents

- Language in the loop: talk to your robot

- Interactive rollouts

- External VLM planner

- FineART: subtasks at scale

- Training with language annotations

- Datasets: train on terabytes without downloading them

- Disk-less streaming

- LanceDB: object storage at local-disk speed

- Augment on the GPU

- Training at scale: built for world action models

- FSDP2, HSDP and distributed checkpoints

- Recipes from large-model training

- Trackio: experiment tracking, the Hugging Face way

- World action models: imagine, then act

- Cosmos 3

- FLUX 3 Action

- LaWAM

- Long-WAM

- VLAs: the model zoo keeps growing

- G0.5

- LingBot-VLA 2.0

- DM0.5

- Wall-OSS-0.5

- Remote inference: big models, light robots

- Simulation and evaluation

- Hardware: more arms, more humanoids

- YAM

- reBot B601

- Unitree G1: SONIC and the 23-DoF variant

- Codebase: typed, shared, easier to extend

- Community & ecosystem

- 300 TB of open Physical AI data

- Final thoughts

##

		Language in the loop: talk to your robot

v0.6.0 taught LeRobot datasets to store language annotations. v0.7.0 puts them to work end to end: policies learn to read and write language, and you can talk to the policies while they work.

###

		Interactive rollouts

Add --interactive=true to lerobot-rollout, and the robot connection, policy weights and processors stay loaded between instructions. You drive the session from your terminal while the robot moves:

/start
/subtask pick up the red cube
/vqa how many cubes are left on the table?
/autosteer clear the table
/stop

/subtask changes the instruction while the robot runs,
/vqa asks the policy what the robot sees,
/autosteer gives the policy a goal so it selects its own subtasks until you take back control.
You can record episodes while all of this happens. /vqa and /autosteer need a policy that generates text, such as FineART-VLA or Wall-OSS-0.5, or an external planner. See the [interactive sessions docs](https://huggingface.co/docs/lerobot/v0.7.0/inference#interactive-sessions).

###

		External VLM planner

No text-generating policy? Point LeRobot at any VLM behind an OpenAI-compatible API, served locally with transformers serve, [Llama](https://llama.app/) or vLLM, or hosted through Inference Providers. The planner answers /vqa and drives /autosteer while the robot keeps acting, turning vague requests like "tidy up" into precise instructions the VLA understands, in the spirit of [steerable policies](https://steerable-policies.github.io/). See the [external planner docs](https://huggingface.co/docs/lerobot/v0.7.0/inference#external-planner).

###

		FineART: subtasks at scale

[FineART](https://huggingface.co/datasets/lerobot/FineART), from [Scale AI](https://huggingface.co/ScaleAI) and Hugging Face, shows what this looks like at scale: 40k+ bimanual episodes (1,718 hours) with 533k+ subtask annotations, 1.9 TB in LeRobot format. FineART-VLA, trained on it, extends π0.5 with a language head: a high level system interprets the goal and predicts its next subtask in words (System 2), then a flow-matching action expert carries it out (System 1). Fine-tune [lerobot/FineART-VLA-subtask-midtrained](https://huggingface.co/lerobot/FineART-VLA-subtask-midtrained) on your own annotated data; the [documentation](https://huggingface.co/docs/lerobot/v0.7.0/fineart_vla) and the [paper](https://arxiv.org/abs/2609.36416) have the details.

###

		Training with language annotations

Any policy can learn this way. YAML recipes turn lerobot-annotate labels (subtasks, plans, memory, VQA, speech) into chat-style training targets. The recipe is now included in the policy configuration, so training and inference render language the same way. Four recipes come built in, EO-1 and Wall-X gained text supervision, and lerobot-annotate now runs on HF Jobs with a single flag. See the [language and recipes](https://huggingface.co/docs/lerobot/v0.7.0/language_and_recipes) and [annotation pipeline](https://huggingface.co/docs/lerobot/v0.7.0/annotation_pipeline) docs.

##

		Datasets: train on terabytes without downloading them

The largest robot datasets no longer fit on a training node's disk. With v0.7.0, you can train directly from the Hub, via a [Storage Bucket](https://huggingface.co/docs/hub/storage-buckets) or Datasets.

###

		Disk-less streaming

For standard LeRobot datasets, --dataset.streaming=true now uses a new reader that fetches only the video byte ranges the training needs, from the Hub or a Storage Bucket. Every frame is visited exactly once per epoch, and runs resume deterministically. The reader supports DataLoader workers, with 2.1–2.5x more samples per second when using four workers. See [training with dataset streaming](https://huggingface.co/docs/lerobot/v0.7.0/training_dataset_streaming).

###

		LanceDB: object storage at local-disk speed

Built with the [LanceDB](https://huggingface.co/lancedb) team, LeRobot now reads datasets stored as Lance tables, with the original MP4s kept as blobs so nothing is re-encoded. Frames are read in place, so you can start training immediately, with a true global shuffle and at local-disk speed. You use the same LeRobotDataset:

from lerobot.datasets import LeRobotDataset

dataset = LeRobotDataset("lance-format/pusht-lance")

Convert an existing dataset with lerobot-lance-convert and browse it in lerobot-dataset-viz. See the [LanceDB section of the dataset docs](https://huggingface.co/docs/lerobot/v0.7.0/lerobot-dataset-v3#lancedb-dataset-backend) and LanceDB's [own guide](https://docs.lancedb.com/training/lerobot).

###

		Augment on the GPU

You can now train faster by moving image augmentation to the GPU. Set --dataset.image_transforms.backend=gpu: ACT trains 2.8x faster on an H100 and 3.3x faster on an A100. Eight new robotics-oriented augmentations come with it, from motion blur and random shadows to JPEG compression and color-temperature jitter. See [running transforms on the GPU](https://huggingface.co/docs/lerobot/v0.7.0/lerobot-dataset-v3#running-transforms-on-the-gpu).

##

		Training at scale: built for world action models

World action models often have a large number of parameters (5-20B), with many video tokens per sample. With standard data parallelism, these models exceed the available memory. So we rebuilt the training stack for them.

###

		FSDP2, HSDP and distributed checkpoints

Forget about the old FSDP1 path, it is now replaced by a parallel-training framework with all the bells and whistles: FSDP2 and HSDP sharding, gradient accumulation, and Torch Distributed Checkpoints (DCP) that resume on multiple GPUs. On an 8×H200 node with a 6B FastWAM, DCP saves checkpoints 3x faster, and resuming peaks go from 143 GB to 42 GB per GPU. See the [multi-GPU training docs](https://huggingface.co/docs/lerobot/v0.7.0/multi_gpu_training).

###

		Recipes from large-model training

- Precision, simplified. FP16 mixed precision with loss scaling now works on every topology, TF32 is configurable, and every policy uses the same dtype setting.

- EMA of the policy weights, with warmup, constant and power decays, sharded training included. EMA weights are saved next to the live ones.

- The warmup-stable-decay schedule and opt-in fused Adam/AdamW.

See the [hardware accelerators docs](https://huggingface.co/docs/lerobot/v0.7.0/torch_accelerators).

###

		Trackio: experiment tracking, the Hugging Face way

LeRobot now supports [Trackio](https://huggingface.co/docs/trackio), Hugging Face's open-source experiment tracker. You can monitor local runs without signing up or logging in. You only need to log in to sync to a Hugging Face Space. It also records each run's launch command and console output, including tracebacks. Trackio replaces Weights & Biases entirely; the [installation docs](https://huggingface.co/docs/lerobot/v0.7.0/installation) include a migration table.

##

		World action models: imagine, then act

v0.6.0 brought the first three world action models to LeRobot. The field has moved fast since: v0.7.0 adds four more, from NVIDIA, Black Forest Labs and RLinf.

###

		Cosmos 3

Cosmos 3 brings world foundation models to robot learning. From camera views and a language instruction, it predicts future video frames and the next action chunk together. It comes in two sizes, Cosmos 3 Nano (16.5B parameters) and Cosmos 3 Edge (4.6B), which reach 97.90% and 97.95% average success on LIBERO. You can fine-tune either one on any LeRobot dataset, in full with FSDP2 or with LoRA, starting from the [Cosmos 3 collection](https://huggingface.co/collections/lerobot/cosmos3): [lerobot/Cosmos3-Nano](https://huggingface.co/lerobot/Cosmos3-Nano) or [lerobot/Cosmos3-Edge](https://huggingface.co/lerobot/Cosmos3-Edge). Read the [Cosmos 3 documentation](https://huggingface.co/docs/lerobot/v0.7.0/cosmos3) and the [tech report](https://arxiv.org/abs/2606.02800).

###

		FLUX 3 Action

Black Forest Labs, the team behind FLUX, brings its generative models to robotics. In FLUX 3 Action, a frozen video VAE and text encoder feed a diffusion transformer that predicts video latents and action chunks together; at inference, only the actions come out. The [FLUX 3 Action collection](https://huggingface.co/collections/black-forest-labs/flux-3-action) brings together three checkpoints ([base](https://huggingface.co/black-forest-labs/flux-3-action-base), [SO-101](https://huggingface.co/black-forest-labs/flux-3-action-so101) and [DROID](https://huggingface.co/black-forest-labs/flux-3-action-droid)), and LeRobot supports inference and LoRA fine-tuning for new tasks. To train a new embodiment, use Black Forest Labs' [flux-action](https://github.com/black-forest-labs/flux-action) repository. Details in the [FLUX 3 Action documentation](https://huggingface.co/docs/lerobot/v0.7.0/flux3).

###

		LaWAM

LaWAM, from the RLinf team, learns dynamics in latent space: a Qwen3-VL backbone, a latent action and world model, and a flow-matching action head. Original LaWAM checkpoints load directly, and the LIBERO fine-tune scores 98.5% (1,970 of 2,000 episodes). See the [LaWAM documentation](https://huggingface.co/docs/lerobot/v0.7.0/lawam), the [project page](https://rlinf.github.io/LaWAM/) and the [paper](https://arxiv.org/abs/2606.15768).

###

		Long-WAM

Long-WAM, from NVIDIA's LongLive team, is built for long context. Autoregressive video pretraining teaches the model how the past affects the future before executing an action. It runs in two modes: Inverse-Dynamics Model imagines future latents and conditions the actions on them, without decoding a single RGB frame, while video and actions are co-denoised jointly. Both land around 99% average success on LIBERO (99.00% for IDM, 98.45% for COD, over 2,000 episodes each). Check out the [documentation](https://huggingface.co/docs/lerobot/v0.7.0/longwam), the [project page](https://nvlabs.github.io/LongLive/Long-WAM/) and the [paper](https://arxiv.org/abs/2610.10528).

##

		VLAs: the model zoo keeps growing

###

		G0.5

G0.5 from [OpenGalaxea](https://huggingface.co/OpenGalaxea) is a Qwen3.5-2B VLA that thinks out loud: it writes its chain of thought (the current subtask, optionally bounding boxes) and its actions in one stream. Run it as a fast System 1, or let it reason as System 2. It plugs straight into interactive rollouts, so /subtask and /autosteer just work. The [G0.5 collection](https://huggingface.co/collections/lerobot/g05) brings together four converted checkpoints covering the base model, LIBERO, RoboTwin 2.0 and SO-101, and fine-tuning works on robots G0.5 was never trained on. See the [G0.5 documentation](https://huggingface.co/docs/lerobot/v0.7.0/g05).

G0.5's code and weights are released under the non-commercial G0.5 Community License, not Apache-2.0.

###

		LingBot-VLA 2.0

LingBot-VLA 2.0 from [Robbyant](https://huggingface.co/robbyant) pairs a Qwen3-VL-4B backbone with a sparse mixture-of-experts action expert (32 experts, top-4 routing) and acts in a 55-dimensional action space shared across embodiments. Upstream, it reports 93.5% success on RoboTwin 2.0 (clean), against 82.7% for π0.5. In LeRobot, CUDA graphs and torch.compile bring an action chunk from about 756 ms down to about 120 ms (bf16, RTX PRO 6000). Start from [lerobot/lingbot_vla_v2_base](https://huggingface.co/lerobot/lingbot_vla_v2_base), browse the base and RoboTwin checkpoints in the [LingBot-VLA 2.0 collection](https://huggingface.co/collections/lerobot/lingbot-vla-v2), and read the [documentation](https://huggingface.co/docs/lerobot/v0.7.0/lingbot_vla_v2) and the [paper](https://arxiv.org/abs/2607.06403).

###

		DM0.5

DM0.5 from [Dexmal](https://huggingface.co/Dexmal) combines a Gemma3-4B VLM with a 680M-parameter flow-matching action expert. It is ported from [OpenDM](https://github.com/dexmal/OpenDM) onto standard LeRobot datasets, processors and training, with [lerobot/dm05_base](https://huggingface.co/lerobot/dm05_base) ready for fine-tuning and [lerobot/dm05_libero](https://huggingface.co/lerobot/dm05_libero) scoring 197/200 on a LIBERO reproduction check. See the [DM0.5 documentation](https://huggingface.co/docs/lerobot/v0.7.0/dm05).

###

		Wall-OSS-0.5

Wall-OSS-0.5 from [X Square Robot](https://huggingface.co/x-square-robot) is a 4B VLA (Qwen2.5-VL plus a flow-matching action expert), now supported officially in transformers. Its vision-language expert also generates text, so once fine-tuned on your robot, it can answer /vqa questions and plan its own subtasks in an interactive rollout. Start from the [lerobot/wall-oss-0.5](https://huggingface.co/lerobot/wall-oss-0.5) base checkpoint; see the [Wall-OSS-0.5 documentation](https://huggingface.co/docs/lerobot/v0.7.0/wall_oss_05).

##

		Remote inference: big models, light robots

The computer connected to your robot no longer needs enough memory to load the policy. With lerobot-policy-server, you can keep a laptop or single-board computer beside the robot and run the model on a GPU workstation across the lab. Cameras, motors, teleoperation and recording stay local; observations and instructions go to the server, and chunks of upcoming actions come back.

The robot can follow buffered actions while the server computes the next chunk. This overlap effectively hides inference latency and lets you adjust replanning frequencies without retraining the policy. Because the robot continues to move during this computation, the client aligns incoming chunks with the remaining trajectory. It discards expired steps and blends overlapping targets for smooth transitions. Compatible checkpoints can also use real-time chunking (RTC) to condition these new predictions directly on the remaining actions.

You can also run interactive sessions and record episodes remotely, using the same rollout workflow as for local inference. Transport uses [Zenoh](https://zenoh.io), with TLS and access-control configurations provided. The [remote inference docs](https://huggingface.co/docs/lerobot/v0.7.0/remote_inference) cover setup, supported policies and robots, and tuning for your network and inference latency.

Remote inference replaces the lerobot.async_inference module and the lerobot[async] extra, which are removed in v0.7.0. Install the remote extra instead.

##

		Simulation and evaluation

Every benchmark used to install its own simulator into the same environment as LeRobot, with conflicting dependency versions (robosuite, MuJoCo, NumPy 1.x, ...). v0.7.0 runs every simulator through one vector-env core, which is used in two ways. As an env, it batches episodes for lerobot-eval and training-time evaluation. As a sim robot, you can run rollouts, record and teleoperate in simulation exactly as you do on hardware. You no longer need a physical robot to test and improve your workflow. Either way, the simulator runs in-process or in its own Docker image behind the new lerobot-env-server, and pointing at an endpoint is the only switch.

The first benchmark built on the new core is NVIDIA's [RoboLab](https://github.com/NVlabs/RoboLab): 120 tabletop tasks for the DROID Franka setup on Isaac Lab. See the [simulation docs](https://huggingface.co/docs/lerobot/v0.7.0/simulation).

Results also come with error bars now. lerobot-eval reports success counts and a 95% Wilson confidence interval at every level (task, suite and overall), so ten lucky episodes no longer look like a solved benchmark:

Success rate 90.0% (9/10 episodes, 95% Wilson interval 59.6% to 98.2%)

##

		Hardware: more arms, more humanoids

###

		YAM

You can now control one I2RT YAM arm or combine two arms for a bimanual setup in LeRobot. A gravity feed-forward term, computed from the arm's inertial model, compensates for the arm's own weight. See the [YAM documentation](https://huggingface.co/docs/lerobot/v0.7.0/yam).

###

		reBot B601

The [reBot B601](https://huggingface.co/docs/lerobot/v0.7.0/rebot_b601) from [Seeed Studio](https://huggingface.co/Seeed-Studio) is a 6-DoF arm that pairs with the reBot Arm 102 leader. It now runs on RobStride motors as well as Damiao, selected with a single motor_family setting, and bimanual setups can even mix the two.

###

		Unitree G1: SONIC and the 23-DoF variant

[SONIC](https://nvlabs.github.io/GEAR-SONIC/) is NVIDIA's whole-body controller for humanoids, and LeRobot now runs the decoder half of its deploy stack on the Unitree G1. Instead of 29 joint targets, a policy outputs a 64-dimensional motion token each tick, and an onboard decoder turns it into 50 Hz joint targets for the whole body. It also works with remote inference: the policy runs on a GPU machine while the G1's Jetson runs the decoder. Try it in [simulation](https://huggingface.co/nepyope/sonic_walk) policy, then follow the hardware-validated recipe in the [Unitree G1 docs](https://huggingface.co/docs/lerobot/v0.7.0/unitree_g1).

The 23-DoF G1 also joins the lineup, sharing the G1-29 driver with a single embodiment setting. GR00T and Holosoma locomotion are supported on this variant.

##

		Codebase: typed, shared, easier to extend

- PyTorch 2.15 available, with one CUDA 13 build from PyPI for both uv sync and pip install.

- Fully typed. One mypy ruleset now covers the whole codebase, and the typing pass fixed real bugs along the way.

- See what your policy predicts. Policies return a typed prediction alongside their actions. You can view these predictions live in the available visualizers.

- Rollouts that report and extend. lerobot-rollout logs control rate, inference latency and memory as it runs, and you can bring your own rollout strategy, in-tree or as a pip-installable package.

- Docs. Machine-translated docs (including Chinese, Korean and Spanish), an API reference, and new pages listing third-party hardware and integrations.

##

		Community & ecosystem

- On 8 October we hosted the first-ever LeRobot LIVE on our Discord, where the community met the engineers behind LeRobot, heard about new features and asked their questions. Stay tuned for the next one happening in December!

- Both our Discord server and X account passed 20,000 members, and the GitHub repository is closing in on 30,000 stars.

- [LeLab](https://github.com/huggingface/leLab) got several exciting upgrades.

- LeRobot datasets in JavaScript. With the new [@huggingface/lerobot](https://www.npmjs.com/package/@huggingface/lerobot) package, you can read LeRobot datasets directly from the Hub in your browser or in Node. It uses ranged requests, so you do not need to download the whole dataset.

###

		300 TB of open Physical AI data

The Hugging Face Hub now hosts almost 300 TB of open Physical AI data in LeRobot format, and some of the biggest additions arrived in the past few months, from real robots, handheld grippers, human video, simulation and live deployments. Many go beyond RGB, with tactile sensing, depth, joint torques or dense language annotations. Here are some in order of release:

 | Dataset
 | By
 | Description
 | Embodiment
 | Hours
 | Size

 | [HIW-500](https://huggingface.co/datasets/BitRobot/HIW-500-LeRobot)
 | [BitRobot](https://huggingface.co/BitRobot)
 | Whole-body teleoperation in 12 real homes, with 148k+ subtask annotations, 11 household tasks
 | Unitree G1 humanoid
 | ~378
 | 2.1 TB

 | [WANDA](https://huggingface.co/datasets/LeCAR-Lab/Wanda)
 | [LeCAR Lab (CMU)](https://huggingface.co/LeCAR-Lab)
 | Synthetic demos generated from one real demo per task, 5 long-horizon household tasks
 | Dual-arm mobile robot
 | ~248
 | 0.27 TB

 | [AXIS Franka v2](https://huggingface.co/datasets/axisrobotics/Franka-Datasets-v2)
 | [AXIS Robotics](https://huggingface.co/axisrobotics)
 | Simulation, collected by browser teleoperation, 1,000+ tasks
 | Single-arm Franka
 | ~3,300
 | 11.0 TB

 | [OpenNeoData](https://huggingface.co/datasets/NeoteAIEmbodied/OpenNeoData)
 | [NeoteAI](https://huggingface.co/NeoteAIEmbodied)
 | Teleoperation and handheld capture with visuotactile sensing, 257 tasks
 | 5 robot platforms + handheld grippers
 | 5,000+
 | 9.1 TB

 | [HiFi-UMI-2K](https://huggingface.co/datasets/simple-world-lab/HiFi-UMI-2K)
 | [Simple World Lab](https://huggingface.co/simple-world-lab)
 | Robot-free capture with six synchronized camera views
 | Handheld UMI grippers, bimanual
 | 2,000
 | 16.0 TB

 | [EgoSuite-Open100K](https://huggingface.co/collections/LightwheelAI/egosuite-open100k)
 | [LightWheel](https://huggingface.co/LightwheelAI)
 | Egocentric human video with 3D hand and body pose, 15,000+ tasks and scenes
 | Human
 | 100,000
 | 13+ TB

 | [EgoSteer-RealWorld](https://huggingface.co/datasets/EgoSteer/EgoSteer-RealWorld)
 | [EgoSteer](https://huggingface.co/EgoSteer)
 | Glove teleoperation recorded in RGB-D, 193 tabletop tasks
 | Bimanual dexterous hands
 | 192
 | 3.2 TB

 | [RW-RL-HIL](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset)
 | [BodenAI](https://huggingface.co/BodenAI)
 | Policy deployments with human takeovers flagged, 9 household chores
 | Dual-arm robot
 | 82
 | 0.19 TB

 | [SharpaDex v1.0](https://huggingface.co/datasets/Sharpa-Robotics/SharpaDex-v1.0)
 | [Sharpa Robotics](https://huggingface.co/Sharpa-Robotics)
 | Teleoperation with tactile and force sensing, 59 tasks
 | Bimanual 22-DoF dexterous hands
 | 300
 | 7.7 TB

 | [RoboQuest](https://huggingface.co/datasets/declare-lab/RoboQuest)
 | [DeCLaRe Lab](https://huggingface.co/declare-lab)
 | Simulation, 10 explore-then-act kitchen tasks
 | Mobile manipulator
 | 366
 | 0.34 TB

 | [FineART](https://huggingface.co/datasets/lerobot/FineART)
 | [Scale AI](https://huggingface.co/ScaleAI)
 | Teleoperation with dense human-written subtask labels, 151 tasks
 | Bimanual robot
 | 1,718
 | 1.9 TB

 | [Lattice 4D](https://huggingface.co/datasets/latticecx/Lattice_4D_Dataset)
 | [Lattice](https://huggingface.co/latticecx)
 | Volumetric capture from four RGB-D cameras with per-frame 3D reconstruction, body and hand fits, 2 tasks
 | Human
 | 0.14
 | 1.7 TB

##

		Final thoughts

Beyond these headline features, v0.7.0 includes hundreds of bug fixes, documentation improvements and quality-of-life upgrades across the codebase, from more accurate dataset statistics to a much faster CI.

We want to extend a huge thank you to everyone in the community. This release includes work from academia, industry and hobbyist teams who chose LeRobot as the home for their models, datasets, robots and benchmarks. Every PR and bug report pushes open-source robotics forward.

Stay tuned for more to come 🤗 Get started [here](https://github.com/huggingface/lerobot)!
– The LeRobot team (and MicroDuck) ❤️

##  Models mentioned in this article 10

#### black-forest-labs/flux-3-action-base

 Robotics •  Updated 10 days ago  •  570  •  174

#### black-forest-labs/flux-3-action-droid

 Robotics •  7B • Updated 10 days ago  •  1.25k  •  50

#### black-forest-labs/flux-3-action-so101

 Robotics •  7B • Updated 10 days ago  •  799  •  67

#### lerobot/Cosmos3-Edge

 Robotics •  5B • Updated 26 days ago  •  472  •  5

#### lerobot/Cosmos3-Nano

 Robotics •  16B • Updated 26 days ago  •  299  •  5

#### lerobot/FineART-VLA-subtask-midtrained

 Robotics •  4B • Updated Oct 23  •  698  •  12

#### lerobot/dm05_base

 Robotics •  5B • Updated Sep 24  •  682

#### lerobot/dm05_libero

 Robotics •  5B • Updated Sep 24  •  260

#### lerobot/lingbot_vla_v2_base

 Robotics •  6B • Updated Oct 22  •  802  •  3

#### lerobot/wall-oss-0.5

 Robotics •  4B • Updated Oct 22  •  1.3k  •  2

##  Datasets mentioned in this article 10

#### BitRobot/HIW-500-LeRobot

 Unitree G1 • Updated Jul 17 •  23.7k episodes •  76.7k  •  26

#### BodenAI/RW-RL-HIL-Dataset

 Viewer • Updated Sep 17 •  10k •  19k  •  3

#### EgoSteer/EgoSteer-RealWorld

 egosteer_realman_bimanual • Updated Oct 6 •  54.5k episodes •  67.1k  •  8

#### LeCAR-Lab/Wanda

 Viewer • Updated Jul 20 •  50.9k •  17.2k  •  3

#### NeoteAIEmbodied/OpenNeoData

 Updated 6 days ago  •  35.2k  •  42

#### Sharpa-Robotics/SharpaDex-v1.0

 Viewer • Updated 18 days ago •  186k •  502k  •  65

#### axisrobotics/Franka-Datasets-v2

 Updated 28 days ago  •  1.56M  •  3

#### declare-lab/RoboQuest

 Viewer • Updated Oct 8 •  26.4M •  21.6k  •  3

#### lerobot/FineART

 ALOHA • Updated 23 days ago •  40.5k episodes •  934k  •  46

#### simple-world-lab/HiFi-UMI-2K

 Viewer • Updated Jul 29 •  192M •  69.5k  •  71

##  Collections mentioned in this article 5

#### EgoSuite-Open100K

 Collection
The largest fully-annotated open egocentric human dataset. 100,000 hours across 15,000+ tasks and scenes. • 3 items • Updated Aug 19 •  91

#### FLUX 3 Action

 Collection
Open weights 7B world action model: base and shared encoders, SO-101 and DROID policies. Code: https://github.com/black-forest-labs/flux-action • 3 items • Updated Oct 2 •  48

#### Cosmos3

 Collection
Cosmos3-Nano and Cosmos3-Edge base checkpoints converted to LeRobot format. • 8 items • Updated 26 days ago •  5

#### G05

 Collection
 4 items • Updated Sep 24

#### Lingbot VLA v2

 Collection
 2 items • Updated Oct 9 •  1

### Community

EditPreview

Upload images, audio, and videos by dragging in the text input, pasting, or clicking here.
Tap or paste here to upload images

 Comment
· Sign up or log in to comment

  Upvote
25
-

-

-

-

-

-

-

-

-

-

-

-

- +13

##  Models mentioned in this article 10

#### black-forest-labs/flux-3-action-base

 Robotics •  Updated 10 days ago  •  570  •  174

#### black-forest-labs/flux-3-action-droid

 Robotics •  7B • Updated 10 days ago  •  1.25k  •  50

#### black-forest-labs/flux-3-action-so101

 Robotics •  7B • Updated 10 days ago  •  799  •  67

#### lerobot/Cosmos3-Edge

 Robotics •  5B • Updated 26 days ago  •  472  •  5

#### lerobot/Cosmos3-Nano

 Robotics •  16B • Updated 26 days ago  •  299  •  5

#### lerobot/FineART-VLA-subtask-midtrained

 Robotics •  4B • Updated Oct 23  •  698  •  12

#### lerobot/dm05_base

 Robotics •  5B • Updated Sep 24  •  682

#### lerobot/dm05_libero

 Robotics •  5B • Updated Sep 24  •  260

#### lerobot/lingbot_vla_v2_base

 Robotics •  6B • Updated Oct 22  •  802  •  3

#### lerobot/wall-oss-0.5

 Robotics •  4B • Updated Oct 22  •  1.3k  •  2

##  Datasets mentioned in this article 10

#### BitRobot/HIW-500-LeRobot

 Unitree G1 • Updated Jul 17 •  23.7k episodes •  76.7k  •  26

#### BodenAI/RW-RL-HIL-Dataset

 Viewer • Updated Sep 17 •  10k •  19k  •  3

#### EgoSteer/EgoSteer-RealWorld

 egosteer_realman_bimanual • Updated Oct 6 •  54.5k episodes •  67.1k  •  8

#### LeCAR-Lab/Wanda

 Viewer • Updated Jul 20 •  50.9k •  17.2k  •  3

#### NeoteAIEmbodied/OpenNeoData

 Updated 6 days ago  •  35.2k  •  42

#### Sharpa-Robotics/SharpaDex-v1.0

 Viewer • Updated 18 days ago •  186k •  502k  •  65

#### axisrobotics/Franka-Datasets-v2

 Updated 28 days ago  •  1.56M  •  3

#### declare-lab/RoboQuest

 Viewer • Updated Oct 8 •  26.4M •  21.6k  •  3

#### lerobot/FineART

 ALOHA • Updated 23 days ago •  40.5k episodes •  934k  •  46

#### simple-world-lab/HiFi-UMI-2K

 Viewer • Updated Jul 29 •  192M •  69.5k  •  71

##  Collections mentioned in this article 5

#### EgoSuite-Open100K

 Collection
The largest fully-annotated open egocentric human dataset. 100,000 hours across 15,000+ tasks and scenes. • 3 items • Updated Aug 19 •  91

#### FLUX 3 Action

 Collection
Open weights 7B world action model: base and shared encoders, SO-101 and DROID policies. Code: https://github.com/black-forest-labs/flux-action • 3 items • Updated Oct 2 •  48

#### Cosmos3

 Collection
Cosmos3-Nano and Cosmos3-Edge base checkpoints converted to LeRobot format. • 8 items • Updated 26 days ago •  5

#### G05

 Collection
 4 items • Updated Sep 24

#### Lingbot VLA v2

 Collection
 2 items • Updated Oct 9 •  1
