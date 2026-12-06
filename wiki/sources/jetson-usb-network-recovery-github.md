---
title: "jetson-usb-network-recovery (NVIDIA-AI-IOT GitHub)"
type: source
url: https://github.com/NVIDIA-AI-IOT/jetson-usb-network-recovery
fetch_url: https://raw.githubusercontent.com/NVIDIA-AI-IOT/jetson-usb-network-recovery/main/README.md
capture: bundle
local_path: raw/2026-12-01-jetson-usb-network-recovery-readme.md
sha256: e7ab3a1b883dd93d5865baa82f7f4ea12adca4ee1fd2911b6305507220ebaf6f
author: NVIDIA (NVIDIA-AI-IOT)
published: 2026-09-17
ingested: 2026-12-01
license: Apache-2.0
format: "GitHub repository, read at fae97df (2026-10-23); bundle of README.md and docs/validation.md; tool version 0.1.1"
tags: [nvidia, jetson, jetson-orin-nano, jetpack-7-2, l4t-r39-2-1, usb-networking, ncm, rndis, systemd, workaround, macos, known-issue]
---

# jetson-usb-network-recovery

## Summary

This is NVIDIA's guarded workaround for a **USB device-mode networking defect in L4T R39.2.1** on the [Jetson Orin Nano](../entities/jetson-orin-nano.md) Developer Kit. With the defect, a Mac sees "Linux for Tegra" over USB but never gets an IPv4 address, so there's no SSH. The [Jetson AI Lab tutorial](jetson-ai-lab-ai-assisted-development.md) sends readers here.

It is a single-file, standard-library Python tool that runs on the Mac over the USB **serial console**. It diagnoses the fault first, then optionally repairs it for the current boot or installs a systemd drop-in that re-applies the fix after every boot.

The repository is careful about how little is proven. It calls itself a *"narrowly scoped **prototype**"* and *"a scoped workaround, not a replacement for a Jetson Linux update."* It has been validated on **one device**.

## Key claims

**The defect (README, *Scope*)**
- Affected: Jetson Orin Nano Developer Kit on **L4T R39.2.1**, with `nvidia-l4t-usb-service` **39.2.1-20260806224157**.
- Root cause: *"Both the RNDIS and ECM/NCM setup branches hardcode `ifname="usb0"`."* RNDIS really does use `usb0`, but **NCM uses a different interface** (`usb1` on the tested device). That interface is left administratively DOWN and outside the `l4tbr0` bridge. macOS uses NCM, so the Mac gets no address. Windows uses RNDIS, which matches the hardcoded name, so Windows hosts plausibly aren't affected. The README implies this but doesn't state it, and lists *"Windows RNDIS still works after repair"* as an unchecked regression test.
- The tool checks the device, the package version, the script pattern, USB function mapping, service and interface state, and bridge membership. It **refuses to repair anything outside this scope**. An NCM interface that is already UP and in `l4tbr0` is treated as healthy.

**Modes**
- `--diagnose` makes no changes. Login goes over the serial console with a hidden password prompt.
- `--repair` is runtime-only. After a separate confirmation and sudo, it puts the *actual* NCM interface into `l4tbr0` and brings it up, without assuming the name `usb1`. The fix **does not survive a reboot or USB gadget recreation**.
- `--install` is persistent. It adds `/usr/local/lib/jetson-usb-network-recovery/recovery.py` and a drop-in at `/etc/systemd/system/nv-l4t-usb-device-mode.service.d/90-jetson-usb-network-recovery.conf`, which runs a guarded `ExecStartPost` after NVIDIA's USB setup.
  - The helper rechecks the package version and script on every boot. If an update changes the version or fixes the script, the workaround switches itself off.
  - It refuses to install alongside other USB-service drop-ins, and it never restarts the USB service or reboots.
- `--uninstall` removes only its own unmodified files.
- **The host side is macOS only.** *"The host CLI intentionally refuses physical operation on non-macOS hosts."*

**What is verified (docs/validation.md, 2026-09-16)**
- One user-operated test: a MacBook Air on macOS 26.6.2 (as reported by the user) and an **Orin Nano Engineering Reference Developer Kit Super**, using tool version 0.1.1.
- Diagnose, repair, install, and a full reboot followed by diagnose all succeeded. After the reboot the Mac had a USB IPv4 address and an SSH banner was reachable, without any repeat repair.
- The reachability check reads an SSH **banner** on port 22. It *"does not perform an SSH login,"* and it doesn't capture a DHCP trace.
- Forty automated Linux tests run against simulated targets and pseudo-terminals, *"not real repair operations."*
- **Still unvalidated:** a separate cable-reconnect test, Windows RNDIS after the repair, wrong-password handling, repeat repair on a healthy device, uninstall followed by reboot, refusal on fixed or unsupported systems, and other Mac or Python versions.
- *"The successful reboot test is not proof of all acceptance criteria, a vendor fix, or production readiness."*

**A side issue found during validation:** the USB network uses a shared IP, so a re-flashed or different Jetson at the same address triggers an *"obsolete `known_hosts` entry"* warning. That's a host-key record problem, not a fault in the tool.

## Entities mentioned
- [Jetson Orin Nano](../entities/jetson-orin-nano.md)
- [JetPack](../entities/jetpack.md) — L4T R39.2.1 is a JetPack 7.2.x Jetson Linux release.

## Concepts touched
- None beyond device bring-up. This is an operational known-issue primary.

## Open questions
- **Which JetPack release ships R39.2.1?** The wiki carries JetPack 7.2.1 as primary-confirmed but undated (see the [JetPack page](../entities/jetpack.md)). The package string here dates the USB-service build to **2026-08-06**. That is consistent with the secondary-reported 2026-08-12 release of 7.2.1, but it's evidence, not confirmation.
- **Are Orin NX and AGX Orin affected?** The faulty script belongs to the shared L4T USB service, but only the Orin Nano dev kit is in scope or tested.
- **Will a Jetson Linux update fix the script?** The helper is built to switch itself off when that happens. Nothing here says when.
