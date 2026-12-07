---
title: "MeMo: Memory as a Model (Quek, Lee, Leong, Verma et al., 2026)"
type: source
url: https://arxiv.org/abs/2605.15156
local_path: raw/memo-memory-as-a-model_2605.15156v2.pdf
sha256: cc920588c0f2049e9fb02b8e5073a8ef9814f401db216e5ad91e65e3744d0e9f
author: Ryan Wei Heng Quek, Sanghyuk Lee, Alfred Wei Lun Leong, Arun Verma (equal contribution), Alok Prakash, Nancy F. Chen, Bryan Kian Hsiang Low, Daniela Rus, Armando Solar-Lezama
published: 2026-05-14
ingested: 2026-12-06
venue: "arXiv (cs.CL), v2 of 2026-05-20"
format: "paper, 29 pp (10 main + appendices). Affiliations: NUS, A*STAR, University of Tokyo, Liquid AI, MIT CSAIL, AI Singapore, Singapore-MIT Alliance for Research and Technology."
tags: [memo, agent-memory, parametric-memory, llm, retrieval-augmented-generation, continual-learning, model-merging, catastrophic-forgetting, qwen, liquid-ai, knowledge-integration]
---

## Summary

A way to give a frozen LLM new knowledge without retrieval and without touching its weights: **train a second, smaller model on the corpus and let the first one interrogate it.** A *generator* LLM turns the corpus into a large set of question-answer pairs the authors call reflections. A *memory* model is fine-tuned on those pairs, with no documents in its context, so the knowledge ends up in its weights. At inference an *executive* model, which can be a closed API, answers a user's question by putting sub-questions to the memory model over several turns. There is no index, and lookup cost does not grow with the corpus.

It is a language-model paper with no robotics in it. It is filed here because it is a concrete design for **agent memory**, and because its continual-update result is an honest negative.

> [!note] Relevance to this wiki
> Indirect. It bears on [LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) (where an agent's long-term memory lives) and on [continual learning](../concepts/learning/continual-learning.md) (adding knowledge without forgetting). Nothing here is tested on an embodied agent.

## Key claims

### Method (§4)
- **Reflection pipeline, five steps (Alg. 1):** extract direct and inferred facts per chunk; consolidate related pairs into multi-fact pairs; verify each pair is answerable without its source and rewrite or drop it; generate **entity-surfacing** pairs, where the question describes an entity and the answer names it (aimed at the reversal curse); synthesise **cross-document** pairs within topical groups.
- **Training:** supervised fine-tuning on question → answer only, never conditioned on source text, so the model cannot learn to copy from context.
- **Three-stage query protocol:** *grounding* (the executive splits the query into atomic sub-questions, each answered independently), *entity identification* (iterative narrowing to one entity), *answer seeking and synthesis*. Each stage has its own prompts and turn budget.
- The executive is treated as a black box: no weights, gradients or logits.

### Setup (§5)
- Generator Qwen2.5-32B-Instruct. Memory model Qwen2.5-14B-Instruct in the headline results. Executive either Qwen2.5-32B-Instruct or Gemini-3-Flash.
- Benchmarks: BrowseComp-Plus (300 questions, 3,541 documents), NarrativeQA (293 questions, 105 long documents), MuSiQue (1,000 questions, 5,296 documents).
- Accuracy is binary, **judged by another LLM** (Gemini-2.5-Flash-Lite). Three runs for the Qwen executive, **one run** for Gemini.
- **Results are reported at the best training epoch**, selected on the evaluation itself.

### Results (Table 2, accuracy %)
| Method | BrowseComp-Plus (Qwen / Gemini) | NarrativeQA | MuSiQue |
|---|---|---|---|
| Perfect retrieval (upper bound) | 79.67 / 88.33 | 51.42 / 60.41 | 62.83 / 73.00 |
| NV-Embed-V2 (dense retrieval) | 50.67 / 57.00 | 20.59 / 26.62 | 37.47 / 46.60 |
| HippoRAG2 (graph retrieval) | **56.11** / 66.33 | 21.39 / 23.21 | 42.17 / 57.00 |
| Cartridges (trained KV cache) | 0.00 / n/a | 3.75 / n/a | 8.57 / n/a |
| **MeMo** | 54.22 / **66.67** | **26.85 / 53.58** | **48.30 / 60.20** |

- MeMo wins clearly on NarrativeQA, where the documents are book-length. It **loses to graph retrieval on BrowseComp-Plus** with the Qwen executive, which the authors attribute to that benchmark rewarding direct access to raw documents.
- **The executive matters more than the memory.** Swapping Qwen-32B for Gemini-3-Flash, with the same memory model, adds 12 to 27 points.
- **Distractors (Table 3):** doubling the corpus with irrelevant documents costs the retrieval baselines 5 to 6 points and MeMo under 2.
- **Memory size (Table 4):** a 1.5B memory model gives 44.11 / 24.00 / 42.90 against 54.22 / 26.85 / 48.30 for 14B under the Qwen executive. Under Gemini the gap nearly closes on two of three benchmarks (59.70 vs 60.20 on MuSiQue).
- **Memory family (Table 5):** Qwen2.5-1.5B, Gemma3-1B and LFM2.5-1.2B land within a few points of each other.

### Continual updates by model merging (§4.3, §5.5): a negative result
- Idea: train one memory model per corpus from a shared base and merge the task vectors, so adding a corpus does not mean retraining on everything.
- Result on NarrativeQA split in two: the best of 14 merge configurations (TIES at density 0.3) scores **15.81% against 26.85% for retraining on the union** (34.47% vs 53.58% under Gemini). The worst (SLERP) scores 7.85%.
- **Merging loses 11 to 19 points to save a third of the compute.** The authors note it still beats the retrieval baselines on this benchmark.

### Cost
- **About 24 hours on 8 × H100 per half of NarrativeQA**, roughly 640,000 reflection pairs each; about 48 hours for the whole 105-document corpus (Table 6).
- The generation step is also expensive: cross-document synthesis scales quadratically (App. C).
- Stated limits (App. B): an upfront training cost per corpus, and a fixed-size memory model that *"sufficiently large or information-dense corpora will exceed."* The capacity limit was not reached or measured.

## What it means for an agent that has to remember

- **It is a batch method.** Memory is built offline from a finished corpus at datacentre cost. An agent that learns a fact at 10:00 cannot query it at 10:01. The one mechanism offered for incremental updates loses most of the benefit.
- **The table in the paper claiming "no catastrophic forgetting" refers to the executive**, whose weights never change. Forgetting in the *memory* model under sequential updates is exactly what the merging experiment measures, and it is large.
- **Its real advantage over retrieval is cross-document synthesis and distractor robustness**, on corpora that fit in the memory model. Its real disadvantage is that the memory cannot cite a source or be edited to remove one fact.
- A 1 to 2B memory model is small enough to run on an edge device, and with a strong executive it costs little accuracy. Training it is not an edge workload.

## Entities mentioned

[Liquid AI](../entities/liquid-ai.md) (an author affiliation; LFM2.5-1.2B is one of the memory models) · [Qwen](../entities/qwen.md)

## Concepts touched

[LLM-agent architecture](../concepts/agents/llm-agent-architecture.md) · [Continual learning](../concepts/learning/continual-learning.md) · [Local-model harness design](../concepts/agents/local-model-harness-design.md)

## Open questions

- Accuracy is LLM-judged, single-run for one executive, and reported at the best epoch. How much of the margin over retrieval survives a held-out checkpoint choice?
- What is the capacity of a memory model in documents or tokens? The paper hypothesises a limit and does not find it.
- No comparison with simply giving the executive a retrieval tool *and* a memory model, which is what an agent would do.
- Nothing on deleting or correcting a fact once it is in the weights.
