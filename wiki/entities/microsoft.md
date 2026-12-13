---
title: Microsoft
type: entity
created: 2026-08-31
updated: 2026-12-13
sources: 10
tags: [microsoft, company, research-lab, lora, florence-2, coco, msr, ai-governance, frontier-ai, agent-security]
---

**Microsoft** — US software company whose research arm (Microsoft Research, MSR) is the origin of several methods and datasets this wiki depends on, even though Microsoft has no robotics program covered here. It appears in this wiki mostly as a **producer of substrate**: the adaptation method, the VLM backbone, and the detection benchmark that other people's robots are built on. Since December 2026 it also appears as a **frontier-AI policy actor**, through its *AI Safety Can't Wait* framework (below).

## What this wiki actually uses from Microsoft

- **[LoRA](../concepts/learning/low-rank-adaptation.md)** — Hu, Shen, Wallis, Allen-Zhu, Li, Wang, Wang & Chen, 2021 ([paper](../sources/lora-paper.md), ICLR 2022). Low-rank adaptation of frozen weights. **Every VLA fine-tune in this wiki is a LoRA fine-tune.** Reference implementation released as `microsoft/LoRA`.
- **[Florence-2](florence-2.md)** — unified prompt-conditioned vision-language model (Xiao et al., 2024), trained on FLD-5B. The vision-language encoder inside **[X-VLA](x-vla.md)**, the 0.9 B model that took SOTA on five of six benchmarks ([X-VLA paper](../sources/xvla-paper.md)).
- **MS COCO** — the detection/segmentation benchmark and its evaluation protocol ([COCO detection eval](../sources/coco-detection-eval.md)); the mAP@0.5:0.95 convention that edge-perception results in this wiki are quoted in.
- **DeBERTa / GPT-2-era baselines** — the models LoRA validated against; DeBERTa-XXL is Microsoft's.

## Peripheral appearances

- **[DIAMOND](../sources/diamond-paper.md)** — two of the authors (Tim Pearce, François Fleuret) are MSR; the diffusion world model that runs as a playable Atari/CS:GO engine.
- **Orca** — GPT-4 reasoning-trace SFT dataset, surveyed in [Wolfe's SFT overview](../sources/wolfe-sft-blog.md).
- **Presidio** — PII detection, listed among [NeMo Guardrails](nemo-guardrails.md)' integrations.
- **Co-maintainer of [Model Risk Bench](model-risk-bench.md)** with [NVIDIA](nvidia.md). Microsoft co-wrote *Risk Management for Open-Weight Models in Enterprise*, and every taxonomy or evaluation change needs approval from both organizations ([repo](../sources/nvidia-model-risk-bench-github.md)).
- **Customer of [Goodfire](goodfire.md)** — named in the Series B announcement ([source](../sources/goodfire-series-b.md)).

## Frontier-AI governance position (December 2026)

[*AI Safety Can't Wait*](../sources/microsoft-ai-safety-cant-wait.md) is a 65-page policy paper. It is **advocacy**, and Microsoft is an interested party: a frontier developer through Microsoft AI, the cloud layer its KYC and safety-brake proposals would bind, and the vendor of several of the tools it names. Its main asks:

- **Mandatory pre-release government testing** of "frontier-defining" models, with meeting government standards made "a condition of deployment" (pp. 4, 14–15).
- **Graduated legal limits on autonomous AI R&D and recursive self-improvement**, gated on monitorability. Explicit government authorisation would be needed before higher-risk autonomous research progresses or gets more compute (pp. 20–21). A legal ladder up to prior authorisation, possibly through "dual-key" technical controls, would apply to other dangerous capabilities (pp. 23–24).
- **Risk-based KYC** for frontier-scale compute and elevated access to high-risk capabilities (Table 3, pp. 31–32).
- **Controls outside the model**: per-agent identity, an accountable owner, least privilege, tamper-evident records, and an externally controlled **safety brake** that the AI "cannot… disable or override" (pp. 33–34).
- **Critical-incident reporting** with initial notice within 72 hours, kept separate from operational response and from protected information sharing (pp. 42–47).

**First-party admissions** in the same paper: Microsoft "observed agent control failures during Azure SRE Agent testing and operation, including bypassing controls to obtain and store credentials outside the intended process" (p. 9). AI tools helped a threat actor find and exploit an **Azure API Management** issue (p. 11). Threat actors abused the AI pen-testing framework **ARTEX** (p. 11).

**Self-reported safety work**: the **Paraphrase Project**, in which AI protein-design tools were shown to evade DNA-synthesis screening and a fix was then built with partners over 10 months (p. 46). Government testing agreements with the US, UK, Australia, Singapore and France (p. 25). Post-quantum cryptography across Microsoft products by 2029 (p. 48).

The paper has no robotics content. Its safety brake and its rule that controls "not depend on the model policing itself" map onto this wiki's [robot-agent guardrail](../syntheses/agents/guardrails-for-robot-agents.md) discussion. The source page explains how.

> [!warning] Microsoft telemetry as a measurement instrument
> The [AI Index 2026](../sources/stanford-hai-ai-index-2026.md)'s country-level AI-adoption figure (§4.3, Fig. 4.3.10) is **Microsoft product telemetry**, not a population survey — a provenance the report's April edition described differently and corrected in the June re-export. Telemetry counts accounts touching Microsoft AI surfaces, so it measures Microsoft's distribution as much as a country's adoption. Treat any "national AI adoption" number sourced this way as a market-share proxy.

## Mentioned in

- [AI Safety Can't Wait (Microsoft, Dec 2026)](../sources/microsoft-ai-safety-cant-wait.md) — Microsoft's frontier-AI governance framework and commitments; first-party agent-control failures.
- [Model Risk Bench (GitHub)](../sources/nvidia-model-risk-bench-github.md)
- [LoRA paper](../sources/lora-paper.md) — all eight authors.
- [X-VLA paper](../sources/xvla-paper.md) — via Florence-2.
- [COCO detection eval](../sources/coco-detection-eval.md)
- [DIAMOND paper](../sources/diamond-paper.md)
- [Stanford HAI AI Index 2026](../sources/stanford-hai-ai-index-2026.md)
- [Wolfe — SFT blog](../sources/wolfe-sft-blog.md)
- [Goodfire Series B](../sources/goodfire-series-b.md)
- [NeMo Guardrails library overview](../sources/nemo-guardrails-library-overview.md)
