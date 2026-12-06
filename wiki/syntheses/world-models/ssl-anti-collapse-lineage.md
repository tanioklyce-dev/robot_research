---
title: "The anti-collapse lineage — five answers to one question, 2018–2026"
type: synthesis
created: 2026-09-03
updated: 2026-12-05
tags: [anti-collapse, self-supervised, contrastive-learning, byol, dino, mae, sigreg, jepa, lineage, evaluation]
---

Synthesized on ingesting the four most-referenced SSL primaries this wiki had never read — [CPC](../../sources/cpc-paper.md) (2018), [BYOL](../../sources/byol-paper.md) (2020), [DINO](../../sources/dino-paper.md) (2021), [MAE](../../sources/mae-paper.md) (2021) — against the [SIGReg](../../concepts/world-models/sigreg.md) line the wiki already covers in depth.

**The wiki's [anti-collapse ladder](../../concepts/world-models/jepa.md#common-training-challenges) starts in 2024 and treats everything before it as one rung labelled "EMA target encoder + stop-gradient."** Reading the primaries shows that rung is three different mechanisms that happen to share an EMA, and that the field's own history contains a control condition the current argument keeps forgetting.

> [!warning] Revised 2026-09-03 after ingesting [A Cookbook of Self-Supervised Learning](../../sources/ssl-cookbook.md)
> The Cookbook is the field map written by **[Balestriero](../../entities/randall-balestriero.md) (first author) and [LeCun](../../entities/yann-lecun.md)**, three years before LeJEPA. It was read as a check on this page, and it changed two things here.
>
> **1. It sorts the field on a different axis, and the two cuts disagree.** Its four families — Deep Metric Learning, **Self-Distillation**, Canonical Correlation Analysis, Masked Image Modeling — sort by *mechanism of the training signal*; this page sorts by *anti-collapse device*. The visible disagreements: **MoCo is self-distillation there** (its contribution is the momentum encoder, even though its loss is InfoNCE) and **SwAV is CCA**, not clustering. Neither cut is wrong; a reader should know they cross-cut.
>
> **2. It resolves the SimSiam question this page raised — and the answer strengthens the point rather than undoing it.** §3.4.1: EMA *"is not necessary … as long as the predictor is updated more often or has larger learning rate compared to the backbone,"* while BYOL's own τ=0 row genuinely collapses. **Both results stand. What is load-bearing is asymmetry between the branches, not the moving average specifically** — and the field kept the EMA for five years after establishing it was one of several ways to get that asymmetry. See "the field already ran the experiment" below, which this sharpens.

## The question, and the five answers

If you train an encoder to make two views agree, the trivial optimum is a constant. Everything below is a device for making that optimum unreachable.

| Year | Method | Device | Cost of the device |
|---|---|---|---|
| 2018 | [CPC](../../sources/cpc-paper.md) → SimCLR, MoCo | **Negative pairs** | Batch size / memory bank; augmentation sensitivity; semantic false negatives |
| 2020 | [BYOL](../../sources/byol-paper.md) | **Asymmetric predictor + EMA target, jointly** | No loss is being descended; guarantee is empirical |
| 2020 | [SimSiam](../../sources/simsiam-paper.md) | **Stop-gradient** — and nothing else | Explicitly declines to explain why it works |
| 2020 | [SimCLR](../../sources/simclr-paper.md) | negative pairs, made simple | augmentation design; a colour-histogram shortcut if you get it wrong |
| 2021 | [DINO](../../sources/dino-paper.md) | **Centering + sharpening of an EMA teacher** | Two temperatures; total failure without momentum |
| 2021 | [MAE](../../sources/mae-paper.md) | **None — the target is the input** | Slow convergence of linearly accessible quality |
| 2025 | [SIGReg](../../concepts/world-models/sigreg.md) | **One distributional term, with a theorem** | Does not deliver OOD robustness |
| 2026 | [SMWM](../../entities/smwm.md) | **Inverse dynamics** | Bounded by the richness of the action space |

## Three things the primaries settle that the wiki had wrong or vague

### 0. The mechanism is *asymmetry*, and stop-gradient is the irreducible part

Ingesting [SimSiam](../../sources/simsiam-paper.md) collapses several rungs into one statement. Take a plain weight-sharing Siamese network with a predictor on one branch:

| | Linear top-1 |
|---|---:|
| with stop-gradient | **67.7** |
| without stop-gradient | **0.1** |

And **nothing else** in the setup is doing collapse prevention: batch size is flat from 128 to 2048; removing all BN gives a poor-but-uncollapsed 34.6; cross-entropy instead of cosine works; removing symmetrization works. *"It is mainly the stop-gradient operation that plays an essential role."*

The EMA is then a *substitutable* source of asymmetry, and the wiki now has this from three directions: [BYOL's own Tables 21–22](../../sources/byol-paper.md) (hard-copy target + **10× predictor learning rate → 66.6–66.9** vs 72.5 with EMA), [the Cookbook](../../sources/ssl-cookbook.md) §3.4.1 (the same rule stated generally, plus stronger student-side augmentation as a third option), and SimSiam itself (constant predictor learning rate, batch 256, plain SGD).

**So the honest ladder has one fewer rung than it looked.** Negatives, EMA-plus-predictor, centering-plus-sharpening and stop-gradient-with-a-fast-predictor are four ways to break symmetry between the branches. Reconstruction avoids needing to.

**A fifth source, added 2026-09-07: augmentation asymmetry.** [LeVJEPA](../../sources/levjepa-paper.md) has no EMA, no stop-gradient and no predictor, and still has a target — *"as the global view is the only view that remains **photometrically unaltered** and covers the largest spatial extent, it constitutes the prediction target **by construction of the views alone**."* The teacher is not a slower copy of the student; it is the same encoder shown the least-corrupted view. Asymmetry can live in the **data pipeline** rather than in the architecture or the optimizer, which is a cheaper place to put it than any rung above.

SimSiam also supplies the best account of *what the predictor is for*: under an EM reading where the network alternates between parameters `θ` and per-image representations `η_x`, the **stop-gradient is a derivation** (η is constant while solving for θ) and the **predictor approximates an expectation over augmentations** that single-sample training drops. Tested: replacing the predictor with a moving-average `η` gets **55.0% with no predictor at all**, where removing it otherwise gives 0.1.

### 1. "EMA + stop-gradient" is not one mechanism

[BYOL's Table 5b](../../sources/byol-paper.md) is decisive. Without negatives, **the predictor alone gives 0.2% and the EMA target alone gives 0.3%**; together they give 72.5%. And [DINO's Table 7](../../sources/dino-paper.md) shows the *same* predictor, added to *its* EMA setup, changes nothing (71.8 vs 72.8) — while removing DINO's momentum drops it to **0.1%**.

So: BYOL needs predictor **and** EMA; DINO needs EMA **and** centering/sharpening, and does not want a predictor. Same family, incompatible internals. **A ladder rung that reads "EMA target encoder + stop-gradient" is describing at least two methods, one of which scores 0.3% under the other's ablation.**

### 2. The field already ran the "do you really need the EMA" experiment, and buried the answer

DINO's teacher ablation: student copy **0.1**, previous iteration **0.1**, **previous epoch 66.6**, momentum **72.8**. A one-epoch-stale teacher — no EMA, no momentum hyperparameter, no second set of weights to keep warm — lands in MoCo-v2/BYOL territory. The authors write that *"there is a space to investigate alternatives for the teacher."*

Nobody took it. The field scaled the EMA instead, and five years later [SIGReg](../../concepts/world-models/sigreg.md) removed it wholesale on theoretical grounds. **The cheap empirical middle was never explored**, and it is still cheap: a stale-teacher ablation on a modern JEPA is a few GPU-days.

### 3. Reconstruction is the control condition, and it is stronger than the wiki's framing of it

[MAE](../../sources/mae-paper.md) needs no anti-collapse term because a constant output cannot reconstruct the input. That is usually stated as a footnote; it should be stated as the baseline every other row is paying for. What it buys:

- **No augmentation design.** MAE reaches 84.0 fine-tuned with **no augmentation at all**, because random masking regenerates the signal each iteration. Every joint-embedding method must *specify the invariance by hand* — which is exactly the problem that turns out to be hard in a new domain ([financial time-series augmentations](../../concepts/economics/financial-time-series-augmentations.md), where the obvious choice provably cannot learn the target).
- **Architecture robustness**, for the same reason [Balestriero concedes about Dreamer](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md): reconstruction *"will produce good reconstructed pixels, training probably will not diverge."*
- **Transfer wins at scale**: COCO 53.3 AP<sup>box</sup> and ADE20K 53.6 mIoU with a ViT-L, beating supervised pretraining and every SSL contemporary at matched size.

## The prehistory, and one cross-cut on how MAE is filed

Added 2026-09-07 on ingesting **[Dawid & LeCun's Les Houches lecture notes](../../sources/dawid-lecun-lvebm-lecture-notes.md)**, which is the design document behind the JEPA line and puts this page's table in a longer frame.

**The table above starts in 2018. The problem and the fix are from 1982–83.**

| Year | Model | Anti-collapse device | What it cost |
|---|---|---|---|
| 1982 | **Hopfield network** | **none** — the loss *is* the energy, updated Hebbially | **spurious minima**: energy wells the data never dug |
| 1983 | **Boltzmann machine** | **contrastive term**, MCMC-sampled (positive/negative phases) | sampling cost, which is what killed it |

Both are explicitly spin-glass constructions, and the Boltzmann machine introduces hidden units — the first latent variables in the lineage. **Hopfield's spurious minima are the same class of failure this page tracks**: a landscape that acquires structure the data did not put there, or loses the structure the data did. Forty years later the devices are cheaper and the framing is unchanged.

**The spin glass reappears in 2015 as a model of the training loss itself** — [Choromanska et al.](../../sources/choromanska2015-loss-surfaces-multilayer-networks.md) map a ReLU network's loss to a spherical spin-glass Hamiltonian and show that, for large networks, almost every reachable critical point is a good one. That result presupposes a global minimum worth reaching. Here the global minimum is collapse, which is why this page's ladder exists and why the 2015 picture cannot be imported unmodified; see [loss-landscape geometry](../../concepts/learning/loss-landscape-geometry.md) for the argument and the one cheap measurement that would settle it.

**And the framing generalizes point 3 of this page.** Reconstruction does not need an anti-collapse device — but the notes state *why* in a form that covers every row at once:

> **Every model that can be multimodal, i.e., have multiple predictions for a single input, is susceptible to collapse.**

Deterministic regression is immune to collapse *and* incapable of multimodal prediction; those are the same fact. So the ladder is not a list of engineering fixes for an awkward objective — **it is the bill for wanting a model that can hold more than one answer.**

> [!warning] The notes file denoising and masked autoencoders as **contrastive** EBMs
> §5.3, flatly: *"Denoising autoencoder is a type of a contrastive EBM"* — the corruption **is** the negative-sample generator, and masked AEs are named as a special case. This page files [MAE](../../sources/mae-paper.md) under *"none — the target is the input."*
>
> Both are right about different things and the distinction is worth keeping. **This page means: no explicit anti-collapse term appears in the loss.** **The notes mean: in energy terms the loss still has the push-down-here / pull-up-there form**, with corrupted inputs playing the role negatives play elsewhere. The second reading also predicts MAE's known weakness — the notes give the geometric failure case, a point equidistant between two branches of a spiral that cannot be denoised because the target is genuinely bimodal, *"due to the folded structure of the data."*
>
> The practical upshot for the ladder: reconstruction is a control condition for **collapse**, not for **multimodality**. It buys freedom from designing the invariance and pays in a failure mode of its own.

**One more reclassification, upward.** The notes derive that **maximum likelihood is a contrastive method** — the negative log-likelihood splits into "push the data's energy down" plus "pull everything's energy up", the second term's gradient approximated by Monte Carlo samples. So autoregressive training belongs on this page's axis too, as the row with the most expensive negatives. See [energy-based models](../../concepts/learning/energy-based-models.md).

## The live disagreement, and why it is not resolvable from what the wiki holds

[Balestriero's Day 3 argument](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md) against reconstruction has two parts: reconstruction loss carries **no information about representation quality** (identical train and test MSE, ~20 points of downstream accuracy apart, under linear *and nonlinear* probes), and MSE gradients follow the pixel covariance's **top eigenvectors**, so the low-frequency half is learned first.

[MAE's authors reject the metric](../../sources/mae-paper.md), five years earlier: *"linear probing and fine-tuning results are largely uncorrelated."* Tuning **one** transformer block takes ViT-L from 73.5 → 81.0, and MAE beats MoCo v3 at every partial-fine-tuning depth **despite MoCo v3's higher linear probe**.

> [!warning] Neither party has run the other's experiment, and the wiki should stop implying otherwise
> Balestriero's claim covers nonlinear probes explicitly, which would defeat MAE's rebuttal **if it transfers from his small constructed setting to ViT-L pretraining**. Nothing establishes that it does. MAE's rebuttal rests on partial fine-tuning, a protocol **no JEPA paper in this wiki reports**.
>
> What both sides agree on: MAE's linear probing is still climbing at 1600 epochs while contrastive methods saturate at 300. **Slow convergence of linearly accessible quality is a fact.** Whether it is a defect or an artifact of the probe is the open question.
>
> One unremarked corroboration for the spectral story, from MAE's own ablations: **PCA coefficients degrade** as a reconstruction target while **per-patch normalization** (local contrast, i.e. high frequency) **improves** results — *"the high-frequency components are useful in our method."* If the spectral argument is right, that is a prediction it makes.

## What this changes about the SIGReg case

Nothing about the theorems — and something about the pitch.

**SIGReg's practical selling point is insensitivity**: train stably in a new domain, on a new architecture, without a hyperparameter search. That is a real claim and the [Day 3 tutorial](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md) backs it with 50 architectures out of the box. **But it is the same claim BYOL made in 2020**, by a different route and with measurements to match (−9.1 points under augmentation removal against SimCLR's −22.2; flat from batch 4096 to 256). And the [MarketOne](../../entities/marketone.md) bake-off — the wiki's only head-to-head on a genuinely new domain — finds **BYOL and LeJEPA together on the efficient frontier**, with BYOL ranking ~4th on everything: the exact signature of a generalist.

So the honest summary of the 2018→2026 arc is not *heuristics were replaced by theory*. It is:

- **Provability improved decisively.** BYOL's non-collapse is a hypothesis its authors label as such; DINO's is a stability argument; SIGReg's is a theorem with a uniqueness converse.
- **Robustness improved much less than the rhetoric implies**, and the one thing nobody's anti-collapse term delivers is **out-of-distribution robustness** — [stable-worldmodel](../../sources/stable-worldmodel-paper.md) measures SIGReg-trained LeWM falling 50.8% → 6–26% under mild visual shift.

## What the Cookbook adds that this page had no room for

Three things that belong to the same argument and now live on their own pages:

- **[Dimensional collapse](../../concepts/learning/representation-evaluation.md)** — the failure mode *between* "collapsed" and "fine": rank-deficient embeddings, information duplicated across dimensions. It happens **after the projector and not before it**, at different severities for DINO, SimCLR and VICReg. Every method on the ladder above can pass its own anti-collapse check and still be quietly using a fraction of its dimensions.
- **[RankMe](../../concepts/learning/representation-evaluation.md)** — effective rank (entropy of the singular-value spectrum) as **label-free model selection**, recovering essentially all of a labelled ImageNet oracle's hyperparameter-selection quality. This is the standing "how do you know Z is good" question, answered in 2022.
- **The projector is worth ~20 points of ImageNet top-1** and is *not* an anti-collapse device. It absorbs augmentation noise (an oracle filtering bad views is worth **+6.3** points without it and **+0.6** with it) and is best understood as transfer-learning layer-cutting — *Guillotine Regularization*.

And one limitation that should temper the whole ladder for robotics: SSL methods carry a **hidden uniform prior**. They learn whatever is most discriminative *within a mini-batch*, which is class identity only when the data is balanced. **On imbalanced data it becomes low-level information instead** — and robot demonstration data is severely imbalanced.

## Experiments this makes cheap and obvious

1. **The stale-teacher ablation on a modern JEPA.** DINO says previous-epoch teacher = 66.6 vs momentum 72.8. Does the gap hold at LeWM scale, and does the memory saving matter on a single GPU?
2. **Partial fine-tuning of a JEPA encoder.** MAE's strongest defence uses a protocol the JEPA literature does not report. Tune `k` blocks of [LeJEPA](../../sources/lejepa-paper.md) and [V-JEPA 2](../../entities/v-jepa-2.md) features and see whether the ordering survives.
3. **Monitor a JEPA run for hidden instability.** [MoCo v3](../../sources/moco-v3-paper.md) shows ViT SSL loses **1–3% to instability without diverging**, that the loss curve hides it, and that **seed variance (0.1–0.3%) does not reveal it**. [LeJEPA](../../sources/lejepa-paper.md)'s central claim is *stability*, evidenced by loss curves and 50+ architectures landing within a small delta — which is exactly the evidence MoCo v3 says is insufficient. A k-NN or [RankMe](../../concepts/learning/representation-evaluation.md) monitor over a LeJEPA run tests the claim on its own axis. **And the free win: freezing the patch-projection layer at random init gave +0.8 to SimCLR, +1.3 to BYOL and +1.7 to MoCo v3, costs nothing, and is not mentioned anywhere in this wiki's JEPA material.**
4. **Reproduce Balestriero's two-autoencoder construction at MAE scale.** The claim that the ~20-point gap holds under nonlinear probes is the crux, and it has been demonstrated only where it was constructed.
5. **Run the MAE augmentation ablation on a JEPA.** MAE gets 84.0 with no augmentation. A joint-embedding method gets a constant. That asymmetry is the strongest practical argument for reconstruction and the wiki has never quantified it on the other side.
6. **Compute RankMe on a world-model latent.** If effective rank tracks planning success the way it tracks ImageNet accuracy, it is a label-free, decoder-free, planner-free model-selection signal for exactly the setting where labelled evaluation is a [real-robot rollout](../../concepts/robotics/robot-policy-evaluation.md). It would also test the [LeJEPA repo's unverified "94% Spearman" claim](../../sources/lejepa-github.md) against an independent metric.
7. **Check the uniform prior on robot data.** SSL degrades on imbalanced datasets because the most discriminative in-batch feature stops being the semantic one. Demonstration data is mostly approach and idle. Nobody in this wiki has looked.

## What replaces the class count?

A reframing worth having before the family tree, from [Balestriero on a podcast](../../sources/information-bottleneck-ep11-jepa-balestriero.md) a month before LeJEPA. Collapse is not an SSL-specific pathology — it is a **continuum that supervised learning sits on too**:

> When you reconstruct, **you cannot collapse because you need to keep all the information to reconstruct all the pixels.** Similarly, when you do supervised learning, you cannot collapse because you need to **at least discriminate the classes**… In supervised learning **the number of classes is sort of a way to control the collapse** of the embedding. That's why if you do supervised learning on ImageNet-10 versus ImageNet-1k, the ImageNet-1k one will generalize much more zero-shot — **finer-grain classes, less collapsed features.**

So a decoder anchors the representation by forcing it to retain everything, and labels anchor it by forcing it to separate *k* things. **Joint-embedding removes both anchors, and every device on this page is a substitute for a knob that used to come free with the dataset.** That is a tidier statement of what the four families are *for* than "they prevent collapse," and it predicts the thing the page already observes — that the devices differ mainly in *how much* structure they impose, not in whether they work.

## The axis the family tree does not have

This page sorts SSL by **anti-collapse device**; the [Cookbook](../../sources/ssl-cookbook.md) sorts by **mechanism of the training signal**. Neither says *when to reconstruct and when to predict in latent space* — the split that sits above both taxonomies.

[Van Assel et al. (NeurIPS 2025)](../../sources/joint-embedding-vs-reconstruction-paper.md) supply it: **the magnitude of the irrelevant features in the input**. Low → reconstruction (it needs less tailored augmentation, because the important components already carry the variance). High → joint-embedding (a *strictly weaker* alignment requirement, because it never has to reproduce the noise as an output). Closed-form for linear models; validated on ImageNet-C, where **MAE loses 25.1% across corruption severities against DINO's 10.5%.**

Two things it adds to this page directly:

- **The four anti-collapse devices are all inside the joint-embedding branch.** Negatives, EMA+predictor, centering+sharpening, stop-gradient+fast-predictor are ways to make latent prediction not collapse — a problem reconstruction does not have, because the decoder anchors the representation. This page's whole subject is the price of the branch the theory says you should take **when the noise is large**.
- **Augmentation alignment is a formal requirement, and scale does not fix it.** Which is the theoretical form of the augmentation-sensitivity cost this page records empirically.

## A sixth axis: what the anti-collapse choice does to latent *geometry* (2026-12-05)
The family tree above sorts methods by *how* they avoid collapse. [Ren et al.](../../sources/content-geometry-tradeoff-paper.md) argue that for world models the choice also decides the **shape** of the latent. With a stop-gradient target, the target's variance is fixed per update, so noise directions are unpenalised and paths come out jagged. Without SG, unexplained variance is penalised and paths come out smooth (their linear Thm 2.1). Distribution-matching regularisers (VICReg, SIGReg) sit between, because they were designed for i.i.d. views. Their SVReg, a sliced one-sided variance floor trained without SG, is a new leaf: VICReg's one-sidedness with SIGReg's slicing. It is also a data point for §0. Asymmetry (stop-gradient) is the irreducible part for *collapse*, but for *planning* it carries a geometric cost, and a gated-residual copy path becomes a trivial solution under SG (Cube 80.4 → 51.4).

## Related
- [The abstraction tax](abstraction-tax.md) — what the devices on this page are *for*, and the price they charge in-distribution.


- [JEPA](../../concepts/world-models/jepa.md) — the ladder this extends downward in time.
- [SIGReg](../../concepts/world-models/sigreg.md) · [identifiability](../../concepts/world-models/identifiability.md) — the provability end.
- [Contrastive learning and InfoNCE](../../concepts/learning/contrastive-learning.md) — the mechanism this lineage starts from.
- [Spectral theory of SSL](../../concepts/learning/spectral-theory-of-ssl.md) — the frame in which all of these are one objective over different graphs.
- [Representation evaluation](../../concepts/learning/representation-evaluation.md) — k-NN / linear / MLP / fine-tuning, RankMe, dimensional collapse.
- [Generative-video vs JEPA world models](generative-video-vs-jepa-world-models.md) — the same reconstruct-or-not question, one level up.

## Sources
- [Content–Geometry Tradeoff](../../sources/content-geometry-tradeoff-paper.md) — SVReg; SG vs regulariser as a geometry choice.

- [CPC](../../sources/cpc-paper.md) · [BYOL](../../sources/byol-paper.md) · [DINO](../../sources/dino-paper.md) · [MAE](../../sources/mae-paper.md) — the first four primaries.
- [SimCLR](../../sources/simclr-paper.md) · [SimSiam](../../sources/simsiam-paper.md) · [MoCo v3](../../sources/moco-v3-paper.md) — the second tier, ingested 2026-09-03; SimSiam isolates stop-gradient, SimCLR supplies the colour-histogram shortcut and the projector measurement, MoCo v3 supplies hidden instability.
- [A Cookbook of Self-Supervised Learning](../../sources/ssl-cookbook.md) — the field's own taxonomy, by this line's own authors; the check that revised this page.
- [LeJEPA](../../sources/lejepa-paper.md) · [stable-worldmodel](../../sources/stable-worldmodel-paper.md) · [SMWM](../../sources/sensorimotor-world-models-paper.md) — the modern end.
- [Third World Modeling Workshop — Day 3](../../sources/chicago-booth-world-modeling-workshop-2026-day3.md) — Balestriero's case against reconstruction, stated by its author.

## LeCun's live version of the reconstruction claim (2026-09-07)

In the [debate with Xing](../../sources/lecun-xing-jepa-glp-debate-2026.md) [137:44–139:45] LeCun states the strongest form: MAE at Meta *"basically failed"*; *"none of those techniques ever produced competitive representations for images. Like, none. Absolutely none … It's not Yann's intuition. It's hard data."* Read against §3 above: this is true of **linear-probe** quality and not of **fine-tuned** quality, which is why this page files reconstruction as the control condition rather than the failure. Xing's reply is the biologist's — *"all data are good data"* — plus a bet that reconstruction hardware is improving faster than the argument against it. The [Van Assel theorem](../../sources/joint-embedding-vs-reconstruction-paper.md) remains the precise statement of what LeCun is right about.
