---
title: "Latent Collaboration in Multi-Agent Systems (LatentMAS; Zou et al., Princeton / Stanford / UIUC, ICML 2026 Spotlight)"
type: source
url: https://arxiv.org/abs/2511.20639
fetch_url: https://arxiv.org/pdf/2511.20639v4
local_path: raw/latentmas_2511.20639v4.pdf
sha256: 6ad933628641500c914f9fc88ddddaae592c8ca67dc56c96c38f966b27fd1402
author: "Jiaru Zou, Ruizhong Qiu, Gaotang Li, Xiyuan Yang, Katherine Tieu, Pan Lu, Ke Shen, Hanghang Tong, Yejin Choi, Jingrui He, James Zou, Mengdi Wang, Ling Yang"
affiliations: Princeton University; Stanford University; UIUC
venue: "ICML 2026 (PMLR 306), Spotlight per the arXiv comment"
published: 2025-11-25
ingested: 2026-12-13
license: "CC BY 4.0 (v1 2025-11-25, v2 2025-12-08, v3 2026-06-01, v4 2026-08-03)"
format: "35-page PDF (v4): 9 pages of body, appendices A–K (alignment derivation, proofs, setups, Llama results, ablations, debug-mode probe study, case studies, prompts). Read in full except the prompt templates (App. K), which were skimmed. Figures 5–8 are embedding plots and curves; numbers below come from Tables 1–8 and the prose. Code: github.com/Gen-Verse/LatentMAS."
tags: [latentmas, latent-reasoning, latent-communication, multi-agent-llm, kv-cache, working-memory, training-free, qwen3, llama3, aime, gpqa, medqa, monitorability, neuralese, primary-source]
---

# LatentMAS: latent collaboration in multi-agent systems (Zou et al.)

## Summary

**LatentMAS** is a training-free way for LLM agents in a pipeline to **think and hand off without writing text**. Each agent runs *m* "latent steps". It feeds its last-layer hidden state back as the next input after a fixed linear **input–output alignment** `W_a = (W_outᵀW_out + λI)⁻¹W_outᵀW_in / β`, computed once from the model's own embedding matrices (§3.1, App. A). It then passes its **entire layer-wise KV cache** (input plus latent thoughts) to the next agent, which prepends it to its own cache. This is the "latent working memory" (§3.2). Only the last agent decodes text. Across **9 benchmarks**, two pipeline shapes (sequential planner→critic→refiner→solver; hierarchical math/science/code experts→summarizer) and five backbones (Qwen3 4B/8B/14B, Llama 3.2-3B, 3.1-8B), it reports roughly TextMAS-level or better accuracy with **70.8–83.7% fewer output tokens** and **about 4× faster end-to-end inference** (§4.1).

## Key claims

### Headline numbers

- **Versus a single model**: accuracy up "by an average of 14.6% and 13.3% under the sequential and hierarchical settings"; versus text-based MAS, "gains of 2.8% and 4.6%" (§4.1). **Speed**: 4× and 4.3× faster than sequential and hierarchical TextMAS on average, and 2.6–7× faster than TextMAS served with vLLM (§4.2). **Tokens**: 70.8% and 83.7% fewer than TextMAS on average; 59.4–87.9% across runs (§4.2).
- Selected rows (Tables 1–2, mean of three runs; accuracy %):

| Task (setting) | Model | Single | TextMAS | LatentMAS | Tokens TextMAS → Latent |
|---|---|---:|---:|---:|---|
| GSM8K (seq.) | Qwen3-14B | 83.7 | 93.8 | 95.2 | 3324 → 644 |
| MBPP+ (seq.) | Qwen3-8B | 64.8 | 69.5 | 74.6 | 3695 → 1164 |
| HumanEval+ (seq.) | Qwen3-14B | 76.8 | 81.1 | 86.5 | 5934 → 2042 |
| ARC-E (seq.) | Qwen3-8B | 95.6 | **99.1** | 98.8 | 2085 → 490 |
| GSM8K (seq.) | Qwen3-4B | 82.4 | **89.8** | 88.2 | 3172 → 607 |
| AIME24 (seq.) | Qwen3-8B | 50.0 | 53.3 | 56.7 | 38,596 → 8,953 |
| AIME24 (hier.) | Qwen3-14B | 63.3 | 70.0 | 73.3 | 29,025 → 10,230 |
| GPQA-Diamond (hier.) | Qwen3-8B | 39.9 | 43.0 | 46.9 | 22,450 → 3,395 |

- **Where text wins**: LatentMAS is below TextMAS in 8 of the 48 Qwen accuracy cells in Tables 1–3, all by 0.2–1.6 points. Examples: GSM8K Qwen3-4B (sequential −1.6, hierarchical −1.0), GSM8K Qwen3-8B hierarchical −0.9, ARC-C Qwen3-4B hierarchical −0.8. Five more cells are ties. On Llama it is lower once (MedQA 3B hierarchical, −0.3) (Tables 1, 3, 4).
- **Both halves matter** (Table 7, Qwen3-8B): latent reasoning + text hand-off 85.5 / 66.4 / 65.9 on GSM8K / MBPP+ / MedQA; text reasoning + latent hand-off 90.1 / 68.0 / 71.2; full LatentMAS 93.8 / 74.6 / 75.3. The text hand-off in the first ablation uses only "the last 128 decoded tokens" (App. E.3), which may handicap it.
- **Alignment matters**: W_a adds 2.3–5.3 points on three tasks (Fig. 7). Latent steps help up to about 40–80 on Qwen3-14B, then plateau or decline (Fig. 8).

### Theory (§3, App. B)

- **Theorem 3.1 (expressiveness)**: under a ternary Linear Representation Hypothesis, *m* latent steps need at least Ω(d_h·m / log|V|) text tokens to express losslessly. The paper turns this into "235.7 / 377.1 / 471.4 times more efficient" for Qwen3-4B/8B/14B (Remark 3.2). This is a counting bound under a strong assumption, not a measurement.
- **Theorem 3.3 ("lossless" transfer)**: receiving the predecessor's KV cache gives the same outputs as re-feeding its outputs. The proof (App. B.2) is the standard KV-cache equivalence for the **same model on the same inputs**. "Lossless" here means "no worse than recomputation", not that latent thoughts preserve everything text would.

## Caveats

- **Homogeneous agents only.** All agents must "share the same shape of transformer layers". Heterogeneous agents would need "a trainable adapter" (App. G). In every experiment the "agents" are **one model under different role prompts**, so the KV hand-off is between copies of the same weights. [Universal Neuralese](universal-neuralese-kv-cache-swarms-paper.md) is the cross-family follow-up, and it finds a much harder problem.
- **Small benchmarks, small gaps.** AIME24/25 have 30 problems each, so 3.3 points is one problem. Many accuracy gains are within a point. No confidence intervals or significance tests are reported; results are "the mean performance over three independent runs" after "hyperparameter tuning" (§4).
- **Abstract vs body wording.** The abstract says "up to 14.6% higher accuracy"; §4.1 says 14.6% is the *average* gain over the single model (sequential). Over TextMAS, the comparison that isolates the latent channel, the average gain is 2.8%.
- **Where the token savings come from**: partly from the final agent writing less (29.1% shorter final decodes on average, Table 5), not only from removing inter-agent text.

## Monitoring and debugging

The authors add a **"debug mode"**: each agent *also* writes a parallel text response from the same context, which serves "as a probe for the latent thoughts" (App. F). On 100 GSM8K cases with Qwen3-14B (80 correct, 20 wrong final answers), hand-annotated debug text was correct in 77/80 of the correct cases and wrong in 18/20 of the wrong ones (Table 8). The authors call it "a reliable probe".

> [!note] What the debug probe is and is not
> The debug text is a **separate generation** from the same inputs. It is not a decoding of the latent thoughts that were actually passed on. Its agreement with the final answer (Table 8) shows it predicts outcomes. It does not show it faithfully reports what the latent channel carried. That is the same gap the [chain-of-thought monitorability](../concepts/learning/chain-of-thought.md) work worries about for written reasoning. Here it is wider, because the passed message is never text. This matters for the "neuralese" concern in [Microsoft's policy paper](microsoft-ai-safety-cant-wait.md) (p. 21).

## Why it matters here

- **Multi-agent planner stacks**: several robot-agent designs in this wiki use multiple LLM roles: Gemini 4 Argon's "2-agent verification swarm" for Spot, planner/critic splits in [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md). LatentMAS's 4× speed-up applies to exactly that pattern, at the cost of every inter-agent message becoming unreadable.
- **The same mechanism inside a VLA**: passing a model's per-layer KV cache to another network is what [per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md) does between MolmoAct2's VLM and its action expert. LatentMAS does it between agents without training; MolmoAct2 trains learned projections.

## Entities mentioned

- [Qwen](../entities/qwen.md) (Qwen3 4B/8B/14B backbones) · Llama 3 (3.2-3B, 3.1-8B; no page)
- Princeton, Stanford, UIUC (no pages); [Coconut](coconut-continuous-latent-reasoning-paper.md) cited as the latent-reasoning precursor

## Concepts touched

- [Latent reasoning and communication](../concepts/learning/latent-reasoning-and-communication.md)
- [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) — multi-agent hand-off
- [Chain of thought](../concepts/learning/chain-of-thought.md) — monitorability
- [Per-layer KV conditioning](../concepts/learning/per-layer-kv-conditioning.md)

## Open questions

- Do the gains over TextMAS survive significance testing on larger evaluation sets? None is reported.
- How does LatentMAS compare with a **cheap text baseline**? [Universal Neuralese](universal-neuralese-kv-cache-swarms-paper.md) finds that 16 copied words beat its pure KV channel. LatentMAS's text baselines are full CoT hand-offs, not compressed ones.
- Can the passed latent working memory itself be decoded for audit, rather than probed with a parallel text generation?
