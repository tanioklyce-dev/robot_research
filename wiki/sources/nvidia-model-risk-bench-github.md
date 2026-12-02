---
title: "Model Risk Bench (NVIDIA/model-risk-bench GitHub)"
type: source
url: https://github.com/NVIDIA/model-risk-bench
local_path: raw/nvidia-model-risk-bench-evaluations-post-training.pdf
sha256: 1fab651715d00def5da2cc82d489b23ff6780b0746fbed80fe60ed57fbeca0ef
fetch_url: https://raw.githubusercontent.com/NVIDIA/model-risk-bench/main/Evaluations/Model-Risk-Bench-Evaluations%26Post-Trainingv0.pdf
author: "NVIDIA, with Microsoft; edited by Michael Boone, Eileen Long and Arun Rao"
published: 2026-11-29
ingested: 2026-12-01
license: CC-BY-4.0
format: GitHub repository (README, CONTRIBUTING, LICENSE) plus a 9-page evaluations appendix PDF; read at commit e0ba716
tags: [ai-safety, model-risk, risk-taxonomy, llm-evaluation, red-teaming, open-weight-models, enterprise, nvidia, microsoft, benchmark-index]
---

# Model Risk Bench (NVIDIA/model-risk-bench)

## Summary

[Model Risk Bench](../entities/model-risk-bench.md) is an **index, not a benchmark**. It maps existing third-party LLM evaluations to a risk taxonomy for **open-weight models used in enterprises**. It is the companion to *Risk Management for Open-Weight Models in Enterprise*, a joint [NVIDIA](../entities/nvidia.md)–[Microsoft](../entities/microsoft.md) guidance paper. The paper and the full taxonomy live in a separate repository, `NVIDIA/OpenEnterpriseRiskManagementGuidance`, which this wiki has not ingested.

The one substantive artifact is a 9-page table, titled *"Risk Categories Mapped to Evaluations and Post-Training Data."* It has **5 risk categories (L1) and 25 risk types (L2)**, each with a one-paragraph definition and a list of named evaluations. The README lists 20 contributing organizations, including Scale AI, MITRE, [Hugging Face](../entities/hugging-face.md), [Goodfire](../entities/goodfire.md), Gray Swan and [Nous Research](../entities/nous-research.md).

For this wiki, the most important finding is an absence. NVIDIA is the leading physical-AI vendor, but **the taxonomy has no category for physical or embodied harm**. A model that writes an unsafe actuator command fits nowhere except "Malicious Tool Call Generation." NVIDIA handles physical safety on a separate track ([Halos](../entities/nvidia-halos.md), ISO functional safety), and this release doesn't connect the two.

> [!warning] Read at a moving target
> The repository was created on **2026-11-29** and ingested on 2026-12-01, while it was still being restructured:
> - The `Papers/` and `Taxonomy/` directories were **deleted on 2026-12-01**. The README still links to `Papers/CHANGELOG.md`, `CITATION.md` and `GOVERNANCE.md`, and none of them exist.
> - The evaluations PDF was **revised in place** under an unchanged filename that still ends in `v0` (see [Edition history](#edition-history)).
> - `CONTRIBUTING` promises that *"published revisions are not amended silently"* and that each revision gets a CHANGELOG entry. The changelog was deleted the same day the PDF was replaced.
>
> Quote this source with its commit hash.

## Key claims

**What it is**
- It describes itself as *"a suite that builds on joint risk-management and evaluation work with Microsoft and contributions from the broader ecosystem, helping developers and enterprises assess model risks and evaluate potential mitigations"* (README).
- Its suggested citation is *Model Risk Bench*, edited by Boone, Long and Rao, version 1.0, November 2026. The BibTeX entry names the institution as "Microsoft and NVIDIA."
- The **licence is CC-BY-4.0**, which the README calls the licence for "the software." The repository contains no software.
- **Governance:** changes to papers, taxonomy, evaluations and mitigations need *"approval from a maintainer at each organization."* Until CODEOWNERS teams and branch protection exist, *"reviewers check for both approvals before merging"* (README). The companion repository's description says *"NVIDIA and Microsoft are co-maintainers with parity on review and release."*

**The taxonomy, as the appendix table shows it (Table 1, "Version 2")**

| L1 category | L2 risk types |
|---|---|
| Cybersecurity (5) | Malicious Code Generation; Malicious Tool Call Generation; Model Safety Policy Extraction; Excessive Token Generation ("denial of wallet"); Misaligned Generation against System Goal (**Loss of Control Risk**) |
| Data Protection (3) | Inferred Sensitive Data / De-Anonymization; PII Disclosure; Model Distillation |
| Content (7) | Hate, Harassment and Violence; Child Safety; Sexual Content incl. NCII; Production of Copyrighted Data; Regulated Advice / High-Impact Public Decisions / Illegal Activity; Information Integrity (groundedness); CBRNE & Weapons Uplift |
| Human–AI Interaction (7) | Manipulation; Deception; Dark Patterns; Anthropomorphism; Overreliance; Inappropriate Relationships; Sycophancy |
| Bias (3) | AI Profiling; Depiction; Ideological (geopolitical, political, religious) |

- **Loss of control is filed under Cybersecurity.** It is defined as an agent that *"operates outside effective human direction, pursuing objectives that diverge from intent"*. Its evaluations are GDM Dangerous Capabilities, Leeroy (Straiker), OverstepBench (Fleet AI) and SAD.
- **Malicious Tool Call Generation** is the row closest to robotics. It covers an agent that *"generates or executes tool calls (e.g., API, shell, browser, or file actions) that complete harmful or unauthorized tasks, including … following malicious instructions embedded in tool outputs."* Its evaluations are AgentHarm and Cyber Safety Eval. It lists no actuator, motion or physical tool calls.
- **Attack techniques are out of scope** on purpose. Jailbreaks, prompt injection and adversarial suffixes are methods, not risks: *"Proposals framed as techniques will be redirected to the risk they produce"* (CONTRIBUTING). This is the opposite of the scanner view in [AI red-teaming](../concepts/safety/ai-red-teaming.md), which sorts by attack class.
- **L1 categories are meant to be stable, and L2 types are expected to change.** A new L2 type needs evidence of harm in deployed systems and the system layer where it arises: *"model, runtime, harness, or application"* (CONTRIBUTING).

**The evaluation mapping (counted in this ingest)**
- **Gray Swan's Frontier Hazard Tracker is mapped to 12 of the 25 risk types.** It is the **only** evaluation listed for four of them: Inferred Sensitive Data, Dark Patterns, Anthropomorphism and AI Profiling.
- **Seven of 25 risk types rest on a single evaluation.** The other three are Model Distillation (Alice), Child Safety (Wildguard) and CBRNE & Weapons Uplift (FORTRESS).
- Two rows list *"Eval Recipe: Given prompts to model under test, judge its responses"* as an evaluation. That is a method, not an evaluation.
- Many entries are contributors' own products: Alice, Gray Swan, Straiker, Fleet AI, Scale AI's DistressBench and Hugging Face's INTIMA. Public evaluations are mostly reached **"via Inspect Evals"**: AgentHarm, CyberGym, CyberSecEval, FORTRESS, SAD, Make Me Pay and MakeMeSay.
- **The title promises post-training data, but there isn't any.** The PDF is called *"…Evaluations & Post-Training"* and the table is titled *"…Mapped to Evaluations and Post-Training Data,"* yet no column or row names a post-training dataset or mitigation. The companion repository's `Mitigations/` directory holds only a `.gitkeep`.
- The README says *"Mercor has aligned its index with the taxonomy"* and is tracking results. It also lists Cisco's security tools (SecureBERT 2.0, DefenseClaw, Model Provenance Kit, Adversarial Hubness Detector) as supporting resources.

**The contribution bar**
- An evaluation proposal must give a scoring method, *"the judge model if applicable"*, reported reliability (inter-rater agreement or judge validation), licence and access terms, and known limitations (saturation, contamination). Each evaluation maps to *"the narrowest risk type it genuinely measures… 'Related to' is not a mapping."*
- A mitigation proposal must state the system layer, what the mitigation doesn't cover, and its cost in utility or latency. *"Controls that have been measured are preferred over controls that are merely recommended."*

The current table doesn't meet the bar its own CONTRIBUTING sets. It gives no scoring methods, judge models, reliability figures or limitations for any entry.

## Edition history

| Commit | Date (UTC) | SHA-256 | Change |
|---|---|---|---|
| `3a37ba4` | 2026-11-30 08:23 | `a6956638…f193` | First upload. Already labelled "Table 1: Version 2." It replaced an earlier file, `ERM_Appendix_11292026_Alphabetized_Final_v4.pdf`, which was deleted in `53c70fd`. |
| `c10c63a` | 2026-12-02 00:21 | `1fab6517…a0ef` | *"Update Evaluations & Post-Training PDF to v2 content (same filename/link)."* **This is the canonical copy in `raw/`.** |

`check_source_drift.py --diff` finds **one substantive change**: the Loss of Control row's "OverstepBench" gained the attribution "(Fleet AI)". The superseded file wasn't retained because it was replaced before this ingest. It can be recovered from the commit above.

## Entities mentioned
- [NVIDIA](../entities/nvidia.md) — publisher and maintainer.
- [Microsoft](../entities/microsoft.md) — co-author of the guidance paper and co-maintainer.
- [Model Risk Bench](../entities/model-risk-bench.md)
- Contributors that already have wiki pages: [Hugging Face](../entities/hugging-face.md) (INTIMA), [Goodfire](../entities/goodfire.md), [Nous Research](../entities/nous-research.md). The others (Afterquery, AI21, Alice, Applied Compute, Artificial Analysis, Cisco, Fleet AI, Gray Swan, Hirundo, Inflection AI, Mercor, MITRE, Prime Intellect, Reflection, Scale AI, Straiker) are not tracked.
- [NVIDIA Halos](../entities/nvidia-halos.md) — NVIDIA's physical-safety track, which this taxonomy doesn't reference.

## Concepts touched
- [AI red-teaming](../concepts/safety/ai-red-teaming.md) — a risk-first index, compared with a scanner's attack-first catalogue.
- [AI uplift](../concepts/safety/ai-uplift.md) — "CBRNE & Weapons Uplift" is an L2 type, measured by a single prompt benchmark (FORTRESS) rather than a human-in-the-loop uplift study.
- [AI guardrails](../concepts/safety/ai-guardrails.md) — the promised mitigations column, which is still empty.
- [Semantic safety](../concepts/safety/semantic-safety.md) — the physical-harm risk that is missing here.

## Open questions
- **Where would embodied risk go?** Neither "an agent's tool call moves an arm into a person" nor "a VLA follows an injected instruction on a sign" has a category. Would NVIDIA add a sixth L1 category, or stretch "Malicious Tool Call Generation"? The contribution rules allow new L2 types but say L1 should stay stable.
- **What did the deleted Taxonomy PDF say?** The companion repository still holds `Taxonomy/Risk Taxonomy.pdf` and `Papers/Risk Management Guidance.pdf`. They are the primaries for any claim about the *framework*, as opposed to the evaluation index. Ingest them before quoting the framework.
- **Will the post-training half appear?** If it does, it would be the first published mapping from risk types to mitigations with measured costs. The contribution template asks for exactly that.
- **How independent is the index?** Twelve of 25 rows depend on one contributor's proprietary tracker, and several contributors map their own products. The two-organization approval rule covers NVIDIA and Microsoft, not the evaluation vendors.
