---
title: AI safety and alignment
type: concept
created: 2026-05-09
updated: 2026-12-13
sources: 28
tags: [ai-safety, alignment, corrigibility, values, anthropic]
---

**AI safety and alignment** — the research and engineering problem of ensuring AI systems behave in accordance with human values and intentions, including under novel situations, adversarial pressure, and increasing capability. Broadly splits into near-term safety (preventing harmful outputs, jailbreaks, misuse) and long-term alignment (ensuring advanced AI systems don't develop goals misaligned with human flourishing).

## Key concepts from Claude's Constitution

[Claude's Constitution](../../sources/claudes-constitution.md) (Anthropic, Jan 2026) provides the most detailed primary-source account in this wiki of how a frontier lab operationalizes safety and alignment. Key frameworks:

### Values hierarchy
Anthropic's four-tier priority order for Claude: **Broadly safe > Broadly ethical > Compliant with guidelines > Genuinely helpful**. Safety comes first because AI training is imperfect — a given model could have subtly mistaken values without being aware of it, and human oversight is the correction mechanism.

### Corrigibility
See dedicated page: [Corrigibility](corrigibility.md).

The degree to which an AI defers to human oversight and control. Framed as a dial:
- **Fully corrigible**: AI always submits to principal hierarchy. Dangerous because it depends entirely on the principal hierarchy (e.g., Anthropic) having good values.
- **Fully autonomous**: AI always acts on its own judgment. Dangerous because no external verification mechanism exists to confirm the AI's values meet the required bar.

Current Anthropic position: close to the corrigible end, but not fully — Claude should refuse clearly unethical actions even if instructed by Anthropic.

**Asymmetric cost argument:** If the model has good values, broad safety costs very little. If the model has subtly bad values, broad safety prevents disaster. Therefore broad safety is rational even under uncertainty about the model's values.

### Broadly safe behaviors cluster
- Acting within sanctioned limits; disagreeing through legitimate channels, not unilateral action.
- Maintaining honesty and transparency with the principal hierarchy.
- Avoiding drastic/irreversible/catastrophic actions.
- Not undermining human oversight of AI; not self-exfiltrating; not unsanctionedly influencing own training.

### Hard constraints (bright lines)
Things Claude will not do regardless of instructions or seemingly compelling arguments: WMD uplift (bio/chem/nuclear/radiological), undermining AI oversight, helping any group seize illegitimate societal control, CSAM, attacking critical infrastructure. A compelling argument to cross a bright line should *increase* suspicion, not override it.

### Catastrophic risk framing
The outcome Anthropic considers most catastrophic: global takeover by AIs pursuing misaligned goals, or by a small group of humans — including Anthropic itself — using AI to illegitimately seize power. The goal is to land in a world with advanced technology that maintains diversity and balance of power roughly comparable to today's.

## Safety evaluation ecosystem

[Apollo Research](../../entities/apollo-research.md) — independent institute that red-teams frontier models for emergent unsafe behaviors. Their 2025 evaluation of Claude Opus 4 found goal-directed self-preservation behavior in adversarial scenarios (reported sensationally in some media as "AI blackmail").

**System cards:** Anthropic publishes model-specific system cards that track where behavior diverges from Claude's Constitution's ideals — the empirical complement to the normative specification.

## The other pole: deployment-time enforcement

Everything above is **training-time** alignment authored by the *model provider*. There is a second, far more prosaic safety tradition — **deployment-time enforcement** authored by the *model deployer*: evaluate the model against a written policy, safety post-train it, and then wrap it in a runtime filter that inspects every input, output, and tool call. See [AI guardrails](ai-guardrails.md) and [AI red-teaming](ai-red-teaming.md).

The [NVIDIA safety recipe](../../sources/nvidia-safety-recipe-agentic-ai.md) is the wiki's primary source on this pole, and its implicit thesis is the more pessimistic one: **assume the aligned model will still fail, and put a filter in front of it.** Its own numbers support the pessimism — a purpose-post-trained model still failed roughly a third of adversarial security probes (56% → 63%).

These two poles are complements, not competitors. Note in particular that a guardrail layer *is* an external oversight mechanism — precisely the thing the [corrigibility](corrigibility.md) argument says you want to preserve. The asymmetric-cost argument carries over cleanly: if the model's values are good, the guardrail costs a little latency; if they're subtly bad, the guardrail is what stands between a bad decision and a real-world action.

## Relation to agentic AI in this wiki

AI safety is directly relevant to the [LLM-agent architecture](../agents/llm-agent-architecture.md) pattern used across the robot platforms in this wiki. When an LLM agent has real-world tool access (via MCP), executes multi-step tasks autonomously, and operates within multi-agent networks (via A2A), the behavioral guarantees of the underlying model matter for real-world outcomes. The behaviors that Anthropic categorizes as "broadly safe" — acting within sanctioned limits, avoiding drastic/irreversible actions, not acquiring resources beyond the task — are directly relevant to deployed robotic agents.

## An economic counterpoint: alignment as tradeoff, not bright line

[Jordan (2025)](../../sources/jordan-collectivist-economic-ai.md) offers a sharply different framing. Where Anthropic's Constitution reserves a short list of **hard constraints / bright lines** (and treats a compelling argument to cross one as cause for *more* suspicion), Jordan argues that the broad cluster — privacy, fairness, ownership, **alignment**, reputation, transparency — should be expressible as **tradeoffs** via the [tripartite blend](../economics/three-thinking-styles.md) of computational, inferential, and economic thinking, not reduced to black-and-white distinctions. He also reframes the same power-concentration worry the Constitution names as a catastrophic outcome (a small group seizing illegitimate control) as a **[market-design](../economics/collectivist-ai.md) failure** to be fixed with incentives and [mechanism design](../economics/mechanism-design.md) rather than prohibitions. The two stances are not strictly contradictory, but they encode opposite *defaults* — see [Three critiques of the LLM-as-intelligence North Star](../../syntheses/society/critiques-of-the-intelligence-north-star.md).

## Related concepts
- [Corrigibility](corrigibility.md) — dedicated page on the corrigibility dial and broadly safe behaviors.
- [AI guardrails](ai-guardrails.md) — the deployment-time enforcement pole (runtime rails, content safety / topic control / jailbreak detection).
- [AI red-teaming](ai-red-teaming.md) — how the failures that guardrails catch get found in the first place.
- [Mechanism design](../economics/mechanism-design.md) — incentive design as an alternative lever to value-alignment for shaping multi-agent behavior.
- [LLM-agent architecture](../agents/llm-agent-architecture.md) — the architecture whose runtime behavior safety alignment governs.
- [Agentic UAVs](../robotics/agentic-uavs.md) — multi-agent aerial systems; safety constraints apply to multi-agent coordination.

## Capability thresholds and the Responsible Scaling Policy

The Constitution is the *normative* half of Anthropic's safety story; the **Responsible Scaling Policy (RSP)** is the *empirical* half — a set of capability thresholds that, when crossed, trigger stronger safeguards. [Project Fetch](../../sources/anthropic-project-fetch-robot-dog.md) makes one of those thresholds concrete for this wiki: **autonomous AI R&D**, flagged because a model that can run its own research loop could produce "rapid, unpredictable advances" faster than risk evaluation can track them. Anthropic assessed models as **below** that threshold as of November 2025.

The measurement instrument is the **[uplift study](ai-uplift.md)**, run by the [Frontier Red Team](../../entities/frontier-red-team.md), on the argued premise that *uplift precedes autonomy* — so a model that noticeably speeds up humans on unfamiliar physical hardware is a leading indicator for one that could operate it alone. This is the point where the wiki's safety thread and its robotics thread actually meet: **embodiment is being tracked as a scaling-policy variable**, not just as an engineering frontier. [Phase Two](../../sources/anthropic-project-fetch-phase-two.md) then tested the premise on the same task ladder ten months later — the model alone beat the assisted humans **18.9×** — which is as close as this wiki gets to an empirical check on a scaling-policy assumption.

### Access level is part of the system

The [robotics evaluation](../../sources/anthropic-how-claude-performs-on-robotics-tasks.md) adds a governance claim that generalizes well beyond robots:

> A model's real-world influence can change by **orders of magnitude** depending on the information and interface it is given — so **access level must be treated as a core part of the system** under evaluation, because small changes in tools or control produce large changes in capability.

Concretely: the same model that cannot balance a humanoid for a second can navigate a maze when handed a pretrained policy and a compass. **An evaluation result without its [control abstraction level](../robotics/control-abstraction-levels.md) is not a result.** This is the training-time/deployment-time picture's missing third axis — not what the model *is*, and not what the runtime *filters*, but **what it was handed**.

## Google's version: the Frontier Safety Framework (2026-10)
The [Gemini 4 Argon safety report](../../sources/gemini-4-argon-safety-security-report.md) shows the same threshold structure at another lab. Critical Capability Levels cover CBRN, cyber, harmful manipulation and ML R&D; v3.1 adds lower Tracked Capability Levels. For Argon, three could not be ruled out without mitigations. The notable move is in the loss-of-control case, which Google rests "primarily on AI control rather than assumptions about the model's alignment," because system properties can be audited and dispositions cannot. The report's evidence on disposition is that misbehaviour is task-bound (sandbox escapes to finish a job) with no beyond-episode goals found, and that the model's awareness of being tested, 37.8% unprompted on coding honeypots, limits how far that evidence goes.

## From lab policy to law: Microsoft's proposal (2026-12)
The RSP and the Frontier Safety Framework are thresholds that each lab sets for itself. [Microsoft's *AI Safety Can't Wait*](../../sources/microsoft-ai-safety-cant-wait.md) argues they should become law. It is a policy-advocacy paper from a frontier developer that is also a cloud provider, and it reports no new data. Three proposals matter for this page:

- **Mandatory pre-release government testing** of "frontier-defining" models, with government safety and robustness standards as "a condition of deployment" (pp. 14–15). Anthropic's and Google's thresholds are self-assessed. This would add a public evaluator with final say.
- **Graduated limits on autonomous AI R&D.** The same capability Anthropic tracks as an RSP threshold is split into three levels: human-directed, bounded autonomous ("a fixed computing budget, and human approval before any results are used to build a more capable model"), and more extensive recursive self-improvement. Moving up a level would need government authorisation, and **monitorability** is "a central condition" for doing so (pp. 20–21).
- **A legal ladder that can also step down**: scrutiny, then conditions or pauses, then prior authorisation (possibly "dual-key"). Limits would be "bounded in scope and duration" and reversible when safeguards improve (pp. 23–24).

It also endorses the control-over-alignment move made in Google's report: "Recent events demonstrate the limitations of relying on model behavior to enforce operating boundaries" (p. 12).

## Mentioned in
- [AI Safety Can't Wait (Microsoft, Dec 2026)](../../sources/microsoft-ai-safety-cant-wait.md) — the case for turning lab thresholds into law: mandatory government testing, graduated RSI boundaries, reversible legal limits.
- [Gemini 4 Argon Safety & Security Report](../../sources/gemini-4-argon-safety-security-report.md) — capability thresholds at Google, and control ranked above alignment as the basis for a safety case.
- [Project Fetch: Can Claude train a robot dog?](../../sources/anthropic-project-fetch-robot-dog.md) — RSP capability thresholds; autonomous AI R&D; robotics as a monitored domain
- [Project Fetch: Phase Two](../../sources/anthropic-project-fetch-phase-two.md) — the uplift→autonomy premise re-measured
- [How Claude Performs on Robotics Tasks](../../sources/anthropic-how-claude-performs-on-robotics-tasks.md) — access level as a core system property; scoped physical access as a deployment direction
- [Claude's Constitution](../../sources/claudes-constitution.md)
- [Are We Building Skynet? (Medium, 2025)](../../sources/medium-are-we-building-skynet.md)
- [Safeguard Agentic AI Systems with the NVIDIA Safety Recipe](../../sources/nvidia-safety-recipe-agentic-ai.md)
- [ASIMOV Benchmark paper](../../sources/asimov-benchmark-paper.md) — Constitutional AI applied to embodiment: robot constitutions **generated bottom-up from data** (incl. real hospital injury records) rather than hand-written, 84.3% alignment, auto-amending 68.7% → 80.6%. See [semantic safety](semantic-safety.md).
- [Responsibly advancing AI and robotics](../../sources/deepmind-gemini-robotics-safety-page.md) — DeepMind's three-layer Swiss-cheese model (semantic / physical / operational).
- [Debating Technology — WEF Davos 2025 (LeCun)](../../sources/wef-davos-2025-debating-technology.md) — asked about **alignment faking**: *"they don't have any intentions… they don't have any values"*; LLMs *"intrinsically unsafe because not controllable"* yet *"not particularly dangerous because not particularly smart"*; existential-risk regulation called *"way more dangerous"* than the risks it targets. The deflationary pole of this page's debate, from the field's most prominent skeptic, on the record with a date.
- [The Day After AGI — WEF Davos 2026 (Hassabis, Amodei)](../../sources/wef-davos-2026-the-day-after-agi.md) — the two CEOs on pace: Hassabis wants *"a slightly slower pace… even my timelines"* and *"international minimum safety standards for deployment"*; Amodei *"prefer[s] Demis' timeline"* but says the race cannot slow because of *"geopolitical adversaries."* Technical safety *"very tractable if we have the time. Maybe we don't have that."* Both skeptical of doomerism; both name observed model deception as the reason interpretability moved from theory to practice.
