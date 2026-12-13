---
title: "Training Large Language Models to Reason in a Continuous Latent Space (Coconut; Hao et al., Meta FAIR / UC San Diego, COLM 2025)"
type: source
url: https://arxiv.org/abs/2412.06769
fetch_url: https://arxiv.org/pdf/2412.06769v4
local_path: raw/coconut_2412.06769v4.pdf
sha256: 27db5069d4361a607f02133ab4da4d9dae601bfbff0677191b3ba7febe2f987c
author: "Shibo Hao, Sainbayar Sukhbaatar, DiJia Su, Xian Li, Zhiting Hu, Jason Weston, Yuandong Tian"
affiliations: FAIR at Meta; UC San Diego (first author's work done at Meta)
venue: COLM 2025 (arXiv comment "Accepted to COLM 2025")
published: 2024-12-09
ingested: 2026-12-13
license: "arXiv non-exclusive distribution licence 1.0 (v1 2024-12-09, v2 2024-12-11, v3 2025-11-03, v4 2026-08-23; the PDF says 'Last updated: August 25, 2026')"
format: "18-page PDF (v4): 11 pages of body, references, appendices A–C. Read in full. Figures 3, 6–8 are charts whose values are not given in the text; the numbers below come from Tables 1–5 and the prose."
tags: [coconut, latent-reasoning, continuous-thought, chain-of-thought, implicit-cot, breadth-first-search, prosqa, prontoqa, gsm8k, gpt-2, llama, meta-fair, monitorability, neuralese, primary-source]
---

# Coconut: reasoning in a continuous latent space (Hao et al.)

## Summary

**Coconut** ("Chain of Continuous Thought") swaps written reasoning for a loop over hidden states. Between `<bot>` and `<eot>` markers, the model's **last hidden state is fed back as the next input embedding** instead of being decoded to a token (§3). Training uses a multi-stage curriculum taken from iCoT. Stage 0 is ordinary CoT; at stage *k* the first *k* language reasoning steps are replaced by *k×c* continuous thoughts, and loss is masked on the question and the latent positions (§3, Fig. 2). On GPT-2, Coconut matches or beats language CoT on two synthetic logic tasks while generating far fewer tokens. On GSM8k it trails CoT (34.1% vs 42.9%) but beats every no-language baseline except iCoT's reported number (Table 1). Probing shows that a continuous thought can hold **several candidate next steps at once**, and the authors read the latent process as something like **breadth-first search**: an implicit value over frontier nodes, not a greedy commitment (§4.3–4.4).

## Key claims

### Results (Table 1, GPT-2 base, greedy decoding; mean ± s.d.)

| Method | GSM8k acc. | tokens | ProntoQA acc. | tokens | ProsQA acc. | tokens |
|---|---:|---:|---:|---:|---:|---:|
| CoT | **42.9 ±0.2** | 25.0 | 98.8 ±0.8 | 92.5 | 77.5 ±1.9 | 49.4 |
| No-CoT | 16.5 ±0.5 | 2.2 | 93.8 ±0.7 | 3.0 | 76.7 ±1.0 | 8.2 |
| iCoT | 30.0* | 2.2 | 99.8 ±0.3 | 3.0 | **98.2 ±0.3** | 8.2 |
| Pause token | 16.4 ±1.8 | 2.2 | 77.7 ±21.0 | 3.0 | 75.9 ±0.7 | 8.2 |
| **Coconut** | 34.1 ±1.5 | 8.2 | 99.8 ±0.2 | 9.0 | 97.0 ±0.3 | 14.2 |
| – w/o curriculum | 14.4 ±0.8 | 8.2 | 52.4 ±0.4 | 9.0 | 76.1 ±0.2 | 14.2 |
| – w/o thought | 21.6 ±0.5 | 2.3 | 99.9 ±0.1 | 3.0 | 95.5 ±1.1 | 8.2 |
| – pause as thought | 24.1 ±0.7 | 2.2 | 100.0 ±0.1 | 3.0 | 96.6 ±0.8 | 8.2 |

\* iCoT's GSM8k figure is taken from Deng et al. (2024), not re-run.

- **The curriculum is what makes it work.** Without it, Coconut is "not… any better than no-CoT" (§5.3; 14.4% on GSM8k). The authors say a better way to learn latent reasoning "without the supervision from language reasoning chains" is still needed (§5.3). In this method, written CoT is the teacher.
- **It loses to CoT on math and wins on search-heavy logic.** On ProsQA (the authors' new DAG path-finding set: mean 23 nodes, 36 edges, shortest path 3.8; Tables 2–3), CoT "frequently hallucinates non-existent edges"; accuracy rises as more steps are done in latent mode (Fig. 3, §4.2). But **iCoT, which uses no continuous thoughts, scores higher on ProsQA (98.2) and equal on ProntoQA**, and "w/o thought" and "pause as thought" come within 1.5 points. The authors read this as "the model's computational capacity may not be the bottleneck in these tasks" (§5.3).
- **Thoughts per step help on GSM8k**: c = 0 → 1 → 2 improves "steadily" (Fig. 8). c = 3 caused loss spikes and instability (App. C.1).
- **Latency** (A100, batch 1, s per case; Table 4): Coconut 0.09 / 0.11 / 0.15 vs CoT 0.26 / 0.85 / 0.47 on GSM8k / ProntoQA / ProsQA.
- **Larger models** (App. C.2, Table 5, c = 1): Llama 3.2-3B no-CoT 26.0 → Coconut 31.7; Llama 3-8B 42.2 → 43.6. **No CoT baseline is reported for the Llama runs**, so this shows a gain over answering directly, not over written reasoning. The authors suspect language-heavy pre-training makes the switch harder and say that beating CoT across the board "likely requires… latent space pre-training".

### Mechanism evidence (§4.3–4.4, Figs. 5–7, 9)

- With the model forced back into language after *k* latent steps, the probability it gives each candidate next node acts as an "implicit value function". In the worked example, the top node at step 1 ("lempus", 0.33) is not followed; at step 2 a grandchild via another branch gets 0.87. The authors call this BFS-like (Fig. 5).
- Across the test set, the first thought keeps visible diversity among the top-3 candidates and the second narrows (Fig. 6). Nodes nearer the leaves are valued more accurately (Fig. 7). That is their explanation of why delaying commitment helps.
- On GSM8k, decoding the first continuous thought often yields **intermediate values of the calculation** (Fig. 9). Some content can be read back out, at least for the first thought.
- A related theory line by overlapping authors (Zhu et al. 2025a, b) argues continuous CoT can hold several reasoning paths "in superposition" (§2). Not ingested.

## Caveats

- **Toy scale.** Main results are GPT-2 on two synthetic logic sets and GSM8k with a synthetic training set. The only larger-model evidence has no CoT comparison.
- **Single seeds?** Table 1 gives ± values, but the paper does not say how many runs. The best checkpoint is chosen on validation accuracy (§5.1).
- **When to stop thinking**: inference pads latent thoughts to a fixed length. A learned stop classifier "work[s] comparably well" but is not reported separately (§3).
- **The BFS reading comes from one probing method.** It forces the model to decode a node name after *k* thoughts. That shows what the model would *say* next, not necessarily what the thought *contains*.

## Why it matters here

- **For monitoring, this is the "neuralese" case.** [Microsoft's December 2026 policy paper](microsoft-ai-safety-cant-wait.md) wants models not to reason in forms "hidden from or unintelligible to humans" (p. 21). Coconut is the canonical research method that does exactly that, and its motivation is that language is a poor reasoning medium (§1). The paper's own evidence cuts both ways for oversight. Continuous thoughts can be partly decoded (Fig. 9) and probed (Fig. 5). But the BFS-like behaviour means a single thought does not map to one readable step. See [chain of thought](../concepts/learning/chain-of-thought.md) and [latent reasoning and communication](../concepts/learning/latent-reasoning-and-communication.md).
- **For robotics, the link is indirect.** Nothing here is embodied. The closest wiki analogue is [adaptive depth reasoning](../concepts/learning/adaptive-depth-reasoning.md): reasoning-augmented VLAs that spend fewer or no decoded tokens on intermediate representations to save latency. Coconut's 3–8× fewer tokens and the Table 4 wall-clock gains are the language-only version of that trade.

## Entities mentioned

- [Meta FAIR](../entities/meta-fair.md) — authors' lab (with UC San Diego)
- GPT-2; Llama 3.2-3B, Llama 3-8B; datasets GSM8k, ProntoQA, ProsQA (introduced here). No wiki pages.

## Concepts touched

- [Latent reasoning and communication](../concepts/learning/latent-reasoning-and-communication.md) — the hub page created with this ingest
- [Chain of thought](../concepts/learning/chain-of-thought.md)
- [Adaptive depth reasoning](../concepts/learning/adaptive-depth-reasoning.md)

## Open questions

- Does Coconut-style training beat written CoT at scale with latent pre-training? The authors point to recurrent-depth models, Large Concept Models and energy-based transformers (App. C.2). None is ingested.
- Does a model trained this way keep a decodable trace beyond the first thought? Fig. 9 shows only the first one.
- What does training *against* a latent-thought probe do? This is the latent analogue of the CoT-pressure result on [chain of thought](../concepts/learning/chain-of-thought.md), where penalising visible reward hacking pushed it out of the trace.
