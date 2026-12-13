---
title: Latent reasoning and communication ("neuralese")
type: concept
created: 2026-12-13
updated: 2026-12-13
sources: 4
tags: [latent-reasoning, latent-communication, neuralese, continuous-thought, kv-cache, multi-agent-llm, chain-of-thought, monitorability, coconut, latentmas]
---

# Latent reasoning and communication ("neuralese")

**Latent reasoning** means a language model carries intermediate reasoning in continuous hidden states rather than decoded tokens. **Latent communication** means models pass those states, or their KV caches, to each other instead of text. Safety writing calls both **"neuralese"**: reasoning or messages "hidden from or unintelligible to humans" ([Microsoft, *AI Safety Can't Wait*](../../sources/microsoft-ai-safety-cant-wait.md), p. 21).

## Key references

| | What travels | Training | Same model? | Best evidence |
|---|---|---|---|---|
| [Coconut](../../sources/coconut-continuous-latent-reasoning-paper.md) (Meta FAIR, 2024; COLM 2025) | last hidden state fed back as next input, within one model | multi-stage curriculum from written CoT | n/a | GPT-2: 97.0% ProsQA vs CoT 77.5%; GSM8k 34.1% vs CoT 42.9% (Table 1) |
| [LatentMAS](../../sources/latentmas-latent-collaboration-paper.md) (Princeton/Stanford/UIUC, ICML 2026) | latent thoughts + full per-layer KV cache, agent to agent | none (fixed linear alignment) | **yes**, one model under role prompts | 70.8–83.7% fewer tokens, about 4× faster; +2.8 / +4.6 points over text MAS on average, no CIs |
| [Universal Neuralese](../../sources/universal-neuralese-kv-cache-swarms-paper.md) (Dec 2026) | 64 pooled KV slots, cross-family, into a frozen receiver | one 18.5 M translator; new senders by Procrustes rotation | **no**, four families | routing ≈ English at 16.6–19.4× lower latency; retrieval 43–48% vs English 85.5% |

## Current state

**Speed is the consistent result; accuracy depends on the setting.** All three papers cut decoded tokens and wall-clock time by large factors. Accuracy gains appear on search-heavy synthetic logic (Coconut) and between copies of one model passing full caches (LatentMAS). They largely vanish when the message is compressed and crosses model families (Universal Neuralese), where **16 copied words beat the pure latent channel**. That paper's recommended control, "every latent communication method should be compared against a baseline of a few copied words", is not run in the other two.

**Written CoT is still the teacher.** Coconut without its language-CoT curriculum is no better than no reasoning at all (14.4% GSM8k). LatentMAS avoids training entirely. Universal Neuralese found that 800 steps of extra training *hurt* downstream results.

## The monitoring problem

These methods are the technical form of what [chain-of-thought monitoring](chain-of-thought.md) depends on not happening. The [Gemini 4 Argon](../../sources/gemini-4-argon-safety-security-report.md) and [GPT-6 Astra](../../sources/openai-gpt-6-astra-launch.md) reports already see monitorability fall as models do more without writing. Latent methods remove the written trace by design. Microsoft's proposal makes monitorability "a central condition" for more autonomous AI R&D ([source](../../sources/microsoft-ai-safety-cant-wait.md), p. 21).

What the three papers offer toward oversight:
- **Coconut**: the first continuous thought can be decoded into plausible intermediate values (Fig. 9), and forced decoding exposes a value-like distribution over next steps (Fig. 5). The BFS-like superposition means one thought does not equal one readable step.
- **LatentMAS**: a "debug mode" that writes a *parallel* text response. It predicts final correctness (77/80 and 18/20, Table 8) but is not a decoding of the message actually passed.
- **Universal Neuralese**: the hybrid that works best keeps a human-readable part (copied words) in the message.

> [!note] A tension between this research line and the policy line, not a contradiction
> The capability papers treat language as a bottleneck to remove. The safety and policy sources treat it as the audit channel to keep. At the scales tested (≤ 14 B), Universal Neuralese's evidence is that keeping a readable channel costs little and often helps, which eases the tension for now. Whether that holds at frontier scale is open.

## Robotics relevance

- **Multi-model robot stacks.** Planner/critic/verifier splits ([LLM-agent architecture](../agents/llm-agent-architecture.md)) are the pattern LatentMAS speeds up. On edge hardware the trade changes: the KV payload (1.75 MiB per 64-slot message at 1.5 B; full caches are larger) costs memory and bandwidth, while the saved decode time is what the [control-rate budget](../../syntheses/platforms/control-rate-ladder.md) cares about.
- **Inside VLAs the latent hand-off is already standard.** [Per-layer KV conditioning](per-layer-kv-conditioning.md) feeds a VLM's per-layer keys and values to an action expert, which is latent communication between two networks, trained end to end. [Adaptive depth reasoning](adaptive-depth-reasoning.md) is the latency-motivated cousin of Coconut for embodied reasoning tokens.
- **For a home robot, an unreadable inter-agent message is an unauditable one.** The [robot-agent guardrail](../../syntheses/agents/guardrails-for-robot-agents.md) argument for logging every tool call assumes the planner's intent passes through text or a typed call somewhere. A latent hand-off between planner and verifier would leave that layer with nothing to read.

## Related concepts

- [Chain of thought](chain-of-thought.md) · [Adaptive depth reasoning](adaptive-depth-reasoning.md) · [Per-layer KV conditioning](per-layer-kv-conditioning.md)
- [LLM-agent architecture](../agents/llm-agent-architecture.md) · [Mechanistic interpretability](../safety/mechanistic-interpretability.md) — reading latent content back out
- [AI safety and alignment](../safety/ai-safety-alignment.md)

## Mentioned in

- [Coconut (Hao et al.)](../../sources/coconut-continuous-latent-reasoning-paper.md)
- [LatentMAS (Zou et al.)](../../sources/latentmas-latent-collaboration-paper.md)
- [Universal Neuralese (Bandyopadhyay)](../../sources/universal-neuralese-kv-cache-swarms-paper.md)
- [AI Safety Can't Wait (Microsoft)](../../sources/microsoft-ai-safety-cant-wait.md) — the policy use of "neuralese"
