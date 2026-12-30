---
title: "ISFA at the European Congress of Actuaries: diagnosing bias in black-box models"
date: 2026-06-24
lede: >-
  Two ISFA talks at ECA 2026 in Paris, one on extreme risks and one on AI.
  Mine asked a simple question: once a model has been made fair, can you still
  say why it decides what it decides?
categories: ["Trustworthy AI"]
image: /images/covers/eca-2026-bias-diagnostics.jpg
image_alt: "Slide contrasting a standard linear model, a fairness-constrained model that loses interpretability, and a fair model whose coefficients stay readable"
image_caption: "When fairness turns linear models into black boxes: the starting point of the talk."
tags: [Fairness, Interpretability, Insurance, GLM]
glyph: "◐"
---

<!--
  Adapted from ISFA's LinkedIn post of 24 June 2026 about the European Congress
  of Actuaries (ECA 2026, Paris, 18 and 19 June 2026), which I reshared, and
  from the slides of my talk "Bias diagnostics for Black-Box AI Systems", given
  with Bertille Tierny.
-->

On 18 and 19 June, ISFA was at the
[European Congress of Actuaries 2026](https://www.eca2026.org) in Paris,
organised by the Actuarial Association of Europe with the Institut des
actuaires. Two talks gave a fair picture of the actuarial research done at the
institute. Maud Thomas, professor at Université Claude Bernard Lyon 1,
presented non-parametric simulation of multivariate extreme events for risk
management, using the spectral bootstrap. I spoke about AI explainability: can
a "black box" actuarial model be relied on while the regulation around it keeps
moving?

This post is about the second talk, which I gave with Bertille Tierny under the
title *Bias diagnostics for black-box AI systems*.

## When fairness turns a linear model into a black box

A linear model is the actuary's comfort zone. Each coefficient says how a
feature moves the prediction, so the model is easy to audit and easy to
justify. It is also unprotected: nothing stops it from treating groups
differently, directly or through proxies.

The usual fairness corrections fix the outcome and break the explanation. After
the correction, the gap between groups is smaller, which helps with
regulators, but the coefficients no longer describe what the model does. Worse,
the correction can hide which features still drive the remaining unfairness. We
wanted both at once: a fair model whose coefficients still mean something, and
a readout of where the bias came from.

## Four channels of bias

The talk used a hiring score as a running example, with a coding-skill feature
that is neutral, a penalty for gaps in the CV that falls unevenly on women, and
an explicit bonus for men. On such a model, the gap between groups splits
exactly into four channels:

- **Direct**: the explicit effect of the sensitive variable.
- **Indirect**: the groups differ in their average profiles, so neutral-looking
  features act as proxies.
- **Interaction**: direct and indirect effects can add up or cancel out.
- **Structural**: the groups have a different spread of scores, for instance
  because a feature is less reliable for one of them.

In the Gaussian linear setting, the distance between the two groups' score
distributions reduces to their first two moments, which is what makes the
split exact.

## A fair linear model that stays readable

The correction we proposed is a post-processing of the linear model, with a
dial that goes from the original model to full demographic parity. It works in
two moves, and each move is visible in the coefficients.

First, the explicit gender term disappears and the intercept shifts to the
fair population mean: the *average* score is now the same for both groups. The
spreads can still differ, because of the structural bias.

![Slide showing the coefficients of the hiring score being rescaled per group: the penalty for CV gaps is dampened for women and kept for men]({{ '/images/eca2026/coefficient-scaling.jpg' | relative_url }})

Second, and this is the core of the method, the coefficients are rescaled per
group. In the example, the penalty for gaps in the CV is dampened for women,
where that signal is unreliable, and kept for men, where it is reliable. The
model reaches strong demographic parity and you can still read, feature by
feature, what changed and why.

On three real datasets (CRIME, LAW and the GOSSIS medical data), the method gave
the lowest unfairness of the approaches we compared, with an error unchanged on
LAW and GOSSIS and a small increase on CRIME.

## Beyond linear models

Two extensions matter for actuaries.

**GLMs.** Pricing models rarely stop at a linear score: they pass it through a
link. On the score scale the decomposition is still exact. On the prediction
scale, a first-order expansion through the inverse link keeps the four channels
and adds two curvature terms: the bend of the link mixes the mean gap with the
spread, and it enlarges the gap when group means are far apart. This covers
the logistic link for claim occurrence, the log link for claim frequency and
the Tweedie family for the pure premium.

**Black boxes.** For a gradient-boosted model or a neural network, a local
linear surrogate (LIME) gives coefficients around each point, and the same
four-channel split applies to them. We tried it on the US Medical Expenditure
Panel Survey, predicting total healthcare costs with LightGBM. The result is a
local diagnostic: it shows where, in the space of profiles, the sensitive
variable and its proxies drive the differences between groups.

## What to take away

In one sentence: we measure how unfair a model is, and break that number down
to show *why* the gap is there. The same method covers linear models, GLMs and
black boxes. It is a fast, practical check, a useful guide rather than a
perfect proof of fairness.

*Thanks to the ECA 2026 organisers, to ISFA, and to Bertille Tierny for
preparing and giving this talk with me.*
