---
title: Model Risk Bench
type: entity
subtype: benchmark-index
created: 2026-12-01
updated: 2026-12-01
sources: 1
tags: [ai-safety, model-risk, risk-taxonomy, llm-evaluation, open-weight-models, enterprise, nvidia, microsoft]
---

# Model Risk Bench

An index published by [NVIDIA](nvidia.md) and [Microsoft](microsoft.md) in November 2026 (CC-BY-4.0). It maps existing LLM evaluations onto a risk taxonomy for open-weight models deployed in enterprises ([repo](../sources/nvidia-model-risk-bench-github.md)). It is not a benchmark and doesn't run anything or publish scores.

## Structure

- **5 risk categories (L1) and 25 risk types (L2).** The categories are Cybersecurity, Data Protection, Content, Human–AI Interaction and Bias ([source](../sources/nvidia-model-risk-bench-github.md)).
- Each L2 type has a definition and a list of evaluations. The evaluations are partly public suites reached through Inspect Evals (AgentHarm, CyberSecEval, FORTRESS, SAD and others) and partly contributors' own products (Gray Swan, Alice, Straiker, Fleet AI, Scale AI).
- Attack techniques such as jailbreaks and prompt injection are deliberately left out. The taxonomy classifies *risks*, not methods.
- Changes need approval from both NVIDIA and Microsoft. The README names 20 contributing organizations.

## Assessment

- **It is thin on evidence.** One proprietary tracker (Gray Swan's Frontier Hazard Tracker) covers 12 of the 25 risk types and is the only evaluation for 4 of them. Seven types rest on a single evaluation. The promised post-training data and mitigations don't exist yet ([source](../sources/nvidia-model-risk-bench-github.md)).
- **It is unstable as a source.** Within three days of creation the paper and taxonomy directories were deleted and the evaluation table was replaced under the same filename. Cite it by commit.
- **It has no physical-harm category.** For this wiki, that is what matters most. NVIDIA's LLM-risk taxonomy and its robot-safety programme ([Halos](nvidia-halos.md), ISO functional-safety standards) are separate efforts. The closest row is "Malicious Tool Call Generation," whose examples are API, shell, browser and file actions. See [semantic safety](../concepts/safety/semantic-safety.md) for the embodied counterpart.

## Related
- [AI red-teaming](../concepts/safety/ai-red-teaming.md) — the scanner view, organized by attack class. This index is organized by risk.
- [garak](garak.md) — NVIDIA's own vulnerability scanner. The index doesn't mention it.
- [AI guardrails](../concepts/safety/ai-guardrails.md)

## Mentioned in
- [Model Risk Bench (NVIDIA/model-risk-bench GitHub)](../sources/nvidia-model-risk-bench-github.md)
