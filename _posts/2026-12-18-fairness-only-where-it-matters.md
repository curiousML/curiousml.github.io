---
title: "Fairness only where it matters"
date: 2026-12-18
lede: >-
  Most audits care about a few cutoffs, not the whole score distribution. Our
  AAAI 2027 paper enforces fairness at those cutoffs only, and leaves the rest
  of the model alone.
categories: ["Trustworthy AI"]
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
the same: for instance, the same share of each group above the approval
threshold, or in the top quartile. Between cutoffs, the model is left as it
is.

The family of constraints runs from light to full. With a single cutoff, you
ask for parity at one decision boundary. As you add cutoffs, you constrain
more of the distribution, and with enough of them you recover full
distributional parity. You choose the point on that scale that matches how the
score is used.

## Three results

**The optimal correction has a closed form.** For a given set of cutoffs, we
characterise the best fair predictor exactly, so there is no black-box
optimisation to tune.

**A simple post-processing step learns it.** The correction is applied on top
of any trained model, and it is estimated from *unlabeled* data: you need the
model's scores and the group, not the outcomes. That matters in practice,
where unlabeled data is plentiful and labels are slow or expensive. We give
finite-sample guarantees for the estimated correction.

**Only scores near the cutoffs move.** Individuals far from every threshold
keep their score. Across three real datasets and three learners, the method
reaches the targeted fairness of full parity with a fraction of the
distortion.

## Why I like this direction

Fairness work often frames the choice as all or nothing: either a model
satisfies the criterion everywhere, or it does not satisfy it. Localising the
constraint makes the choice explicit and proportionate. It forces the question
that should come first anyway: which decisions does this score feed, and where
does a gap between groups actually change an outcome? Once that is written
down, the fairness constraint follows it, and the rest of the model keeps its
accuracy.

*Joint work with Arthur Charpentier, Christophe Denis, Romuald Elie and
Mohamed Hebiri, to appear at AAAI 2027. A preprint is
[on arXiv](https://arxiv.org/abs/2603.25224).*
