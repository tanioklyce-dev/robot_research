---
title: "Universal Neuralese: Cross-Family KV-Cache Communication for Multi-Agent LLM Swarms (Bandyopadhyay, Dec 2026)"
type: source
url: https://arxiv.org/abs/2612.08683
fetch_url: https://arxiv.org/pdf/2612.08683v1
local_path: raw/universal-neuralese_2612.08683v1.pdf
sha256: ede920cf15c967ff7d5e6ac96d027bc9ffbd3d236c769fc65d16fadcbc903c7e
author: Ayan Bandyopadhyay
affiliations: finic.ai (single author)
venue: arXiv preprint (cs.AI); no venue stated
published: 2026-12-05
ingested: 2026-12-13
license: "CC BY 4.0 (v1 2026-12-05, the only version)"
format: "18-page PDF: 14 pages of body plus references; 3 figures, 7 tables. Read in full. All numbers below are from the tables and prose. Code: github.com/Ayan-Bandyopadhyay/neuralese-swarms."
tags: [universal-neuralese, neuralese, kv-cache, latent-communication, multi-agent-llm, cross-family, procrustes, platonic-representation, words-before-kv, routing, qwen2-5, smollm2, tinyllama, olmo, monitorability, primary-source]
---

# Universal Neuralese: cross-family KV-cache messages (Bandyopadhyay)

## Summary

The question: can worker LLMs from **different model families** send a coordinator a message straight into its **KV cache**, with no text? The setup is all frozen models at 1–1.7 B (Table 1). The receiver/coordinator is Qwen2.5-1.5B-Instruct. Senders are SmolLM2-1.7B (anchor), TinyLlama-1.1B and OLMo-2-1B. Each document is average-pooled to **K = 64 slots per layer** and turned into receiver keys and values by one **18.49 M-parameter translator**, trained for about 17 minutes on unlabeled code-description and WikiText continuation pairs. Keys are rotated with the receiver's own RoPE to their cache positions (§2.1). New senders are attached **without any gradient training**: one closed-form **orthogonal Procrustes rotation per layer** maps them into the anchor's hidden space, fitted on 4,000 unlabeled texts in about 65 s (§2.2). The paper calls the shared space "Universal Neuralese". The result is mixed, and the paper says so. KV messages nearly match 128-token English summaries for **routing** (which of 8 files answers a prompt) at **16.6–19.4× lower latency**. They lose badly on **retrieval, code generation and math**. A hybrid that puts **16 copied high-surprisal words before the cache** ("Words-Before-KV", WBK) beats English on the hard routing task, but the copied words do most of that work.

## Key claims

### Routing (MBPP-8, n = 257, 8-way, chance 12.5%; Table 2, 95% bootstrap CIs)

| Sender → Qwen2.5 | Method | Standard | Identifier-stripped |
|---|---|---:|---:|
| SmolLM2 (anchor) | Eng-128 | 96.89 [94.6, 98.8] | 77.43 [72.4, 82.5] |
| | KV, K = 64 | 94.55 [91.4, 97.3] | 69.26 [63.8, 75.1] |
| OLMo-2-1B | Eng-128 | 94.55 | 63.81 |
| | Procrustes, 0 training | 92.61 | 63.42 |
| TinyLlama-1.1B | Eng-128 | 95.72 | 64.20 |
| | Procrustes, 0 training | 89.88 | 55.64 |
| Mixed 3-sender swarm | Eng-128 | 94.16 [91.1, 96.9] | **69.65** [63.8, 75.1] |
| | Procrustes swarm | 93.39 [90.3, 96.5] | 59.53 [53.3, 65.8] |
| Controls | Shuffled KV / verbatim | 11.67 / 98.83 | 11.67 / 92.61 |

- **A rigid rotation transfers task signal across families** for coarse routing (Standard). With identifiers stripped, rotated senders trail English. Two to three minutes of MLP distillation recovers 3.1 (OLMo-2) to 9.0 (TinyLlama) points (§4.1). Rotation beats ridge regression for OLMo-2 even though ridge aligns hidden states more closely (cosine 0.792 vs 0.646). For TinyLlama the order reverses (§4.1).
- **Latency** (protocol-matched, one A100, warm 8-worker batches): pure KV 172.6 ms vs Eng-128 2,865.4 ms on Standard (16.6×), 166.7 vs 3,231.0 ms on Stripped (19.4×). WBK 211.2 / 203.2 ms (13.6× / 15.9×) (§4.5). **Payload goes the other way**: 1.75 MiB per K = 64 cache in bf16 vs about 358 B for an English summary, "about 5,100× smaller". Network transfer was not measured (§6).
- **The scoring protocol carries the routing result.** The coordinator scores each candidate's message separately by prompt likelihood. With all caches in one multiple-choice prompt, accuracy is near chance (12.84% / 14.40%) (§3).

### Where it fails (Tables 3–5, 7)

- **HotpotQA-10Doc retrieval** (n = 200, Hit@1): KV 43.0–48.0% vs **English 85.50%**, verbatim 91.50%, shuffled 24.50% (Table 4). Copying the first 24 words (Lead-24, 87.00%) beats English, and adding the cache does not help (§4.5).
- **Code generation from the cache alone** (MBPP pass@1, n = 100): 5/100 vs English 28/100, raw spec 53/100. Fusing two workers' caches gives 6/100 (Table 5). Generated code gets the topic right and the logic wrong (Listing 1).
- **With copied words** (Table 7): on full MBPP generation WBK raises pass@1 from 12.06% to 24.12%, but a **cache from the wrong task gives 21.79%**. "Most of the lift comes from having some code-task cache present" (§4.5). On HumanEval and GSM8K the KV channel adds nothing significant. Residual fine-tuning lowered validation loss but **made downstream results worse** (MBPP generation 24.12% → 12.06%) (§4.5).

### Words-Before-KV (§2.3, §4.5, Table 6)

- 16 highest-surprisal words, kept in order, placed *before* a value-scaled (v = 0.5) cache. Stripped routing: 85.60 / 84.44 / 83.66% for SmolLM2 / TinyLlama / OLMo-2. Copied words alone give 81.32 / 79.77 / 78.60%. The KV gains are +4.28 / +4.67 / +5.06 points (p = 0.090 / 0.088 / 0.060), and **none is significant on its own**. v = 0.5 was picked on this split.
- **Out-of-sample check** with v fixed in advance, on 717 MBPP problems not used before: WBK 82.85% vs copied words 69.74% (+13.11, exact McNemar p < 10⁻⁶) (§4.5).
- **Paired against English** (SmolLM2, stripped): Eng-128 77.04%, pure KV 70.82%, copied words 81.32% (+4.28, p = 0.215), WBK 85.60% (+8.56, p = 0.0062). Only WBK is significant (§4.5). The copied words alone already beat English, which is why the paper says "every latent communication method should be compared against a baseline of a few copied words" (§1).

## Caveats (mostly stated by the author)

- **Scale**: 1–1.7 B models only. One receiver. The rotation needs senders of identical hidden width (all 2048) (§6).
- **Two English baselines in play**: the abstract's "85.60% vs 77.04%" uses a re-generated paired Eng-128 (77.04%). Table 2's unpaired Eng-128 for the same sender is 77.43%. On Standard the two runs give 96.89% and 97.67% (§4.5). The paper discloses this. Quote the paired figure for the WBK claim.
- **Confounds named by the author**: slot count and training budget rose together (§4.2). No ablation of RoPE alignment. Mixed swarms were not timed separately (§6). The single-author preprint has no peer review yet.
- **Consistent with a negative literature**: it cites LatentCommBench, which reports that "none of the latent methods it tests beats its text or single-model baselines" on average, and a causal audit (Cheng et al.) showing that a cache's effect "need not come from it being the matching cache" (§5). Neither is ingested.

## Why it matters here

- **It puts a number on the "neuralese" trade.** The title uses the word [Microsoft's policy paper](microsoft-ai-safety-cant-wait.md) applies to communication "hidden from or unintelligible to humans" (p. 21). Here the latent channel **buys latency (16–19×) and costs readability**, and on most tasks it also costs accuracy, while a few copied words, which a human can read, carry most of the useful signal. At this scale the result argues *against* opaque inter-agent channels on capability grounds, not only on safety grounds.
- **Contrast with LatentMAS.** [LatentMAS](latentmas-latent-collaboration-paper.md) reports latent hand-offs beating text, but between copies of the *same* model, with full uncompressed caches and no copied-words baseline. Universal Neuralese crosses families, compresses to 64 slots, and adds the cheap baseline, and most of the advantage goes away. The two papers do not contradict each other; they test different things. Together they suggest the latent-channel benefit depends on shared weights and an uncompressed cache.
- **Robotics**: no embodied experiments. The setting, several small models feeding one coordinator, is the shape of an on-robot multi-model stack on edge compute. The 1.75 MiB-per-message payload is the relevant cost there, more than the decode time.

## Entities mentioned

- [Qwen](../entities/qwen.md) (Qwen2.5-1.5B receiver) · [OLMo](../entities/olmo.md) (OLMo-2-0425-1B sender) · SmolLM2-1.7B (Hugging Face; no page) · TinyLlama-1.1B (no page)
- Prior methods cited, none with pages: Cache-to-Cache (C2C), Plato's Key, Platonic Representation Hypothesis, Swarm Telepathy, KVPort, HeteroFold, LatentCommBench, HyLaT

## Concepts touched

- [Latent reasoning and communication](../concepts/learning/latent-reasoning-and-communication.md)
- [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md)
- [Chain of thought](../concepts/learning/chain-of-thought.md) — monitorability
- [Per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md) — KV as an inter-model interface

## Open questions

- Do the routing results hold at 7–70 B, where the Platonic Representation Hypothesis predicts closer cross-family alignment (§6)?
- Per-token caches instead of 64 pooled slots: does retrieval recover, and at what payload?
- Does a cheap readable baseline (copied words, Lead-N) also close most of the gap in [LatentMAS](latentmas-latent-collaboration-paper.md)'s same-model setting?
