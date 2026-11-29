---
title: "LeRobot docs v0.7.0: Remote Inference (plus the W&B to Trackio migration table)"
type: source
url: https://huggingface.co/docs/lerobot/v0.7.0/remote_inference
install_url: https://huggingface.co/docs/lerobot/v0.7.0/installation
local_path: raw/2026-11-29-lerobot-v0-7-0-remote-inference-and-installation-docs.txt
sha256: d3c12312018acd502df130b197c14555c73bd3c6a15e67b4f1f888d026bcb484
capture: bundle
author: Hugging Face LeRobot team
published: 2026-11-05
ingested: 2026-11-29
venue: LeRobot documentation, version-pinned to v0.7.0
format: "two docs pages (remote inference ~4,300 words with navigation; installation ~1,800), text extracted and bundled. `published` is the v0.7.0 release date."
tags: [lerobot, remote-inference, policy-server, zenoh, deployment, real-time-chunking, trackio, so-101, docs, primary-source]
---

# LeRobot v0.7.0 docs: Remote Inference

## Summary

The reference for the path that replaces LeRobot's removed `async_inference` module ([v0.7.0 release](lerobot-v0-7-0-release.md)). A **policy server** runs the checkpoint on a GPU; the robot computer keeps cameras, motors, teleoperation and recording, and keeps executing buffered actions while the next chunk is computed. The page matters to this wiki for what it restricts: **which robots and policies are admitted**, and that an unauthenticated TCP endpoint is the default.

## Key claims

### Commands
- Install on both machines: `uv sync --locked --extra remote --extra core_scripts --extra feetech` (hardware extras on the client, the policy's extra on the server).
- Server: `lerobot-policy-server --config_path=server.yaml`, with `model.repo_or_path`, `model.device`, and a declared robot type, feature schema, action semantics and `execution.action_fps`.
- Client: `lerobot-rollout --inference.type=remote --inference.endpoint=tcp/<host>:7447 --inference.deployment=<name> --inference.semantics=<name> …` plus the usual robot arguments. **Do not pass `--policy.path`** to the client; it loads no weights.
- Zenoh versions supported: `>=1.9.0,<1.11.0`.

### What is admitted
- **Policies.** A checkpoint can be served when it predicts an action chunk from a single current observation. *"ACT needs temporal ensembling disabled."*
- **Validated on real robots through this path: ACT, SmolVLA, XVLA, EVO1 and LaWAM.** Other policies are *"supported at the contract level but have not been validated on hardware"*; history-dependent policies need additional integration.
- **Robots.** The driver must declare **position-hold support**, because the client refreshes the last target while it waits.
  - Declared: SO, OMX, Koch, HopeJr, Rebot and YAM followers.
  - Depends on configuration: OpenArm, Reachy2 and **bimanual wrappers**.
  - Unitree G1: only with the SONIC controller.
  - ***"mobile bases do not."***
- *"Unsupported robot or policy contracts are rejected at admission, before any motion."*
- *"Successful synchronous inference or warmup alone does not prove remote task quality or language/RTC support."*

### How the motion is continued
- Three client settings: `refill_seconds` (how early to request the next plan; default 0.5 s of remaining playback), `chunk_merge` (how the new plan is spliced in) and blending (smoothing the seam).
- The stated trade-off is freshness against continuity.
- **Local RTC** (`--inference.type=rtc`) is the other asynchronous option: inference in a background thread of the rollout process on the same machine, no server.
- Server `--execution.n_action_steps` shortens the executed slice without editing the checkpoint.

### Networking and security
- Binding a specific interface *"limits exposure but does not authenticate peers."* *"Bare TCP and session IDs do not authenticate peers."*
- Maintained Zenoh configurations (`router.json5`, `server.json5`, `robot.json5`) provide TLS, mutual certificate verification, disabled discovery and role-based ACLs. A private CA and separate certificates are needed.
- A router *"adds latency and a failure point."*

### Migration from the old stack
- `lerobot.rollout.inference` is removed in favour of `lerobot.inference` and `lerobot.remote_inference`. There is no `hold_mode` option.

### W&B to Trackio (installation page)
| W&B | Trackio |
|---|---|
| `--wandb.enable=true` | `--trackio.enable=true` |
| `--wandb.project=<p>` | `--trackio.project=<p>` |
| `--wandb.entity=<team>` | `--trackio.space_id=<user-or-org>/<space>` for hosted logging |
| `--wandb.mode=offline` | omit `space_id` |
| `--wandb.mode=disabled` | `--trackio.enable=false` |
| `--wandb.disable_artifact=true` | already the default |

## Entities mentioned

- [LeRobot](../entities/lerobot.md)
- [SO-ARM101](../entities/so-arm101.md) — the worked example.
- [SmolVLA](../entities/smolvla.md), [ACT](../entities/act.md) — among the five hardware-validated policies.

## Concepts touched

- [Robot security](../concepts/robotics/robot-security.md) — an unauthenticated control-plane endpoint by default, with a documented TLS/ACL setup.

## Open questions

- GR00T, π0 and π0.5 are not in the hardware-validated list. Their status is in a policy support table that was not captured in readable form.
- Third-party robot drivers (anything outside the listed followers) have to declare position-hold themselves. Whether any given community driver does was not checked.
- The old stack's threshold-`g` queue and observation-similarity filter are not mentioned. Whether an equivalent of the similarity filter exists was not established.
