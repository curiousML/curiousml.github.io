---
title: "Fairness only where it matters"
date: 2026-12-18
lede: >-
  Most audits care about a few cutoffs, not the whole score distribution. Our
  AAAI 2027 paper enforces fairness at those cutoffs only, and leaves the rest
  of the model alone.
categories: ["Trustworthy AI"]
cover: /images/covers/fair-quantile.png
tags: [Fairness, Regression, "Optimal transport"]
glyph: "⌖"
---

<!--
  Adapted from my LinkedIn post of 18 December 2026.
  Paper: "Localized Distributional Fairness for Regression", AAAI 2027,
  with Arthur Charpentier, Christophe Denis, Romuald Elie and Mohamed Hebiri.
  Preprint: https://arxiv.org/abs/2603.25224
-->

Fairness constraints do not have to reshape the whole model.

Think about how a score is actually used. A credit score matters at the
approval threshold. A risk score in insurance matters at the boundary of a
surcharge, or for who lands in the top quartile and gets a closer review. Most
audits and most policies care about a handful of such cutoffs. Very few care
whether two people deep inside the same band got 412 or 415.

Yet the standard fairness constraint for regression ignores this. Full
**demographic parity** asks that the whole distribution of scores be the same
in every group. That is a strong requirement, and meeting it moves almost every
prediction.

## What full parity costs

The optimal way to reach full demographic parity is well understood: transport
each group's score distribution towards a common one, their Wasserstein
barycenter. I have written about this construction before, for
[several sensitive attributes at once]({{ '/blog/fairness-for-more-than-one-attribute/' | relative_url }})
and in the [EquiPy package]({{ '/blog/equipy-package/' | relative_url }}). It
is elegant, and it is total: every individual's score is rewritten, including
the many whose position relative to any decision threshold never changes.

That has a price. Each move is a departure from the best prediction, so the
model loses accuracy everywhere to fix a problem that, for the decision at
hand, only exists in a few places. It also makes the correction harder to
explain: "your score changed because the distributions had to match" is a
difficult sentence to defend to someone who was nowhere near the cutoff.

## Enforce it at the cutoffs instead

The paper proposes to enforce fairness **only where it matters**: at a set of
quantiles or cutoffs chosen in advance. At each cutoff, the groups must look
the same: the share of each group below the cutoff is pinned to the same
level, say 25% below the first cutoff, 50% below the second and 75% below the
third. Between cutoffs, the model is left as it is.

The family of constraints runs from light to full. With a single cutoff, you
ask for parity at one decision boundary. As you add cutoffs, you constrain
more of the distribution, and with enough of them you recover full
distributional parity. You choose the point on that scale that matches how the
score is used.

The animation below shows the difference on simulated scores for two groups,
with cutoffs at the 25%, 50% and 75% quantiles. The bottom panel shows, for
each group, the share of people below each score. Full parity forces the two
curves to coincide everywhere and changes almost every score. The localized
correction only makes them meet at the three cutoffs: about a quarter of the
scores move, the ones close to a cutoff, and the distortion is far smaller.

![Animation comparing full demographic parity with the localized correction on simulated scores for two groups, with cutoffs at the 25%, 50% and 75% quantiles]({{ '/images/animations/fair-quantile.gif' | relative_url }})

## Three results

**The optimal correction is characterised exactly.** Under squared loss, for a
given set of cutoffs, the best fair predictor comes out of a convex dual
problem with a small number of dual variables, attached to the cutoffs. There
is no black-box optimisation to tune, and we also quantify the cost of working
on a finite grid of output values.

**A simple post-processing step learns it.** The correction sits on top of any
trained model. The base model is trained on labeled data as usual; the dual
variables are then estimated on a separate *unlabeled* sample, because they
only need the model's scores and the group, not the outcomes. That matters in
practice, where unlabeled data is plentiful and labels are slow or expensive.
We prove finite-sample bounds on both the constraint violation and the excess
risk.

**Only scores near the cutoffs move.** Individuals far from every threshold
keep their score. On three real datasets (LAW, ACSIncome for Texas, and
CRIME), with linear and tree-based learners, the localized correction matches
the fairness of full distribution matching at markedly lower cost in accuracy
and in distortion.

## Why I like this direction

Fairness work often frames the choice as all or nothing: either a model
satisfies the criterion everywhere, or it does not satisfy it. Localising the
constraint makes the choice explicit and proportionate. It forces the question
that should come first anyway: which decisions does this score feed, and where
does a gap between groups actually change an outcome? Once that is written
down, the fairness constraint follows it, and the rest of the model keeps its
accuracy.

*Joint work with Arthur Charpentier, Christophe Denis, Romuald Elie and
Mohamed Hebiri, to appear at AAAI 2027. A preprint version is
[on arXiv](https://arxiv.org/abs/2603.25224), under the title "Fair regression
under localized demographic parity constraints".*
