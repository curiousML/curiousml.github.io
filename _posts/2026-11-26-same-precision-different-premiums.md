---
title: "Same precision, different premiums"
date: 2026-11-26
lede: >-
  Does the same risk class mean the same risk, whatever the group? With two
  classes the question has a standard answer. With three or more, the standard
  answer checks the wrong thing, and the premium is where it shows.
categories: ["Trustworthy AI"]
image: /images/covers/predictive-parity-seminar.jpg
image_alt: "François HU presenting the alternating algorithm for full predictive parity at the ISFA actuarial seminar"
image_caption: "Presenting the work at the 16th Actuarial and Financial Science seminar, ISFA, 20 November 2026."
tags: [Fairness, Insurance, "Multi-class classification"]
glyph: "≡"
math: true
---

<!--
  Adapted from my LinkedIn post of 26 November 2026 and from the talk I gave at
  the 16th Actuarial and Financial Science seminar at ISFA on 20 November 2026.
  Joint work with Agathe Fernandes Machado (UQAM). Paper under review; the
  preprint link goes here once it is out.
-->

Does the same risk score mean the same need for care? In 2019, Obermeyer and
co-authors looked at a risk algorithm widely used in US hospitals and found
that it did not
([Science, 2019](https://doi.org/10.1126/science.aax2342)). The tool gave each
patient a score, and a high score meant extra care. But the score predicted
future *costs*, used as a stand-in for health need, and less money is spent on
Black patients for the same illnesses. So at the same score, Black patients
were sicker than White patients. Correcting the disparity would have raised the
share of Black patients flagged for extra care from 17.7% to 46.5%.

What followed is the part I find most instructive. The same day the study came
out, New York regulators asked the company to prove the tool did not
discriminate, or stop using it. Two months later, US senators wrote to
regulators and to five large insurers about how they check their algorithms for
bias. In May 2024 a federal rule told hospitals and insurers not to let such
tools discriminate. A modelling choice became a legal issue within days.

The property that failed has a name: **predictive parity**, or sufficiency.
Same score, same outcome, whatever the group. This post is about what that
property means once a model predicts more than two classes, which is exactly
what an insurer does when it sorts policyholders into risk classes.

## Three fairness criteria, and where this one sits

Write $$Y$$ for the true class, $$\hat Y$$ for the predicted class and
$$S$$ for the group. The three classical criteria are:

- **Independence** (demographic parity): the same mix of predicted classes in
  every group.
- **Separation** (equalised odds): the same true class gives the same chance of
  each predicted class.
- **Sufficiency** (predictive parity): the same predicted class gives the same
  mix of true classes.

Sufficiency is the natural one for pricing. Everyone in a predicted class pays
the same premium, so what matters is who actually ends up in that class. If
group A costs 400 a year on average and group B costs 600, and they are half
and half in the class, the premium is 500, and A pays 100 too much every year
to cover B.

## Two classes versus three

With two classes, predictive parity means equal positive predictive values and
equal false omission rates across groups. With $$K \geq 3$$ classes there are
two ways to extend it, and they are not the same.

**Class-wise predictive parity** asks that each predicted class be equally
*precise* in every group: the share of true "low risk" among those predicted
"low risk" is the same for A and B. That is the diagonal of the matrix of true
class given predicted class.

**Full predictive parity** asks for the whole row: not only how often a
predicted class is right, but also what its errors are made of.

The difference is easy to see on a small example. Take the predicted class
*low risk*, with annual costs of 100, 500 and 2,000 for the true classes low,
medium and high.

| | true low | true medium | true high | pure premium |
|---|---|---|---|---|
| Group A, predicted *low* | 80% | 20% | 0% | 0.8 × 100 + 0.2 × 500 = **180** |
| Group B, predicted *low* | 80% | 0% | 20% | 0.8 × 100 + 0.2 × 2,000 = **480** |

Both groups have 80% precision, so class-wise parity holds. Yet the pure
premium of the same class is 180 for one group and 480 for the other. The 20%
of errors are medium risks in one group and high risks in the other. Class-wise
parity sees *how often* a predicted class is wrong, not *what its errors
cost*.

Full predictive parity closes that gap, and for any cost vector. Equal rows are
exactly what you need for equal pure premiums whatever the tariff, so one check
of the predicted classes covers every pricing scheme built on them, even if the
costs change later. We also bound the premium gap by the spread of the costs
times the violation of full parity, up to a factor $$K/2$$.

## How much does it matter on real data?

On the US census survey (California, 2018), predicting the three largest
occupation groups with sex as the sensitive attribute, enforcing class-wise
parity halves the gap in precisions but leaves the gap on the full rows almost
intact: about 0.10 against 0.11 for the base model. Enforcing full parity
brings it down to 0.037. On synthetic data with five classes, the picture is
the same: class-wise parity fixes the diagonal and leaves off-diagonal gaps of
up to six points, while full parity keeps every cell small.

## What the paper does

Full predictive parity is harder to enforce than demographic parity or
equalised odds. Those two are linear constraints, so the usual Lagrangian
gives the optimal rule (we showed this for multi-class demographic parity in
[JMLR, 2024](https://arxiv.org/abs/2109.13642)). Predictive parity is a
*ratio* constraint, the problem is not convex, and the Lagrangian alone can
miss the optimum.

The paper answers three questions:

1. **What does the optimal fair classifier look like?** Once you fix the target
   mix of true classes for each predicted class, the problem becomes linear
   again. The optimal rule is then a linear correction of each group's scores,
   followed by picking the class of smallest cost. You can read the correction
   as a price: an individual who would pull a class away from its target mix
   pays a little to enter it.
2. **What can we guarantee from $$n$$ observations?** The fairness we measure
   on the data is optimistic, because the rule was chosen on the same data. We
   bound the true violation for all rules at once. The noise shrinks like
   $$1/\sqrt{n}$$ and grows when the smallest cell (one predicted class in one
   group) gets small, and a matching lower bound shows no method does better.
   In practice: a small predicted class has too few policies to tell whether it
   is fair, so merge it or wait for data.
3. **How do we compute it when $$K$$ is large?** The target mixes are unknown,
   and searching them on a grid is out of reach beyond three classes. We
   alternate between reassigning individuals with the target fixed and moving
   the target towards both groups, with a penalty that tightens until the
   groups meet. It handles ten classes in about forty seconds.

Across a binary benchmark, synthetic data and two census tasks, the method
gives the smallest gap between groups on every data set, for an accuracy cost
of 0.4 to 5.6 points.

## The take-away for actuaries

If you price on predicted risk classes, check the composition of each class,
not just its precision. Two groups can be classified equally well and still pay
for each other. Full predictive parity is the version of the criterion that
lines up with premiums, and it is now something you can enforce with
guarantees.

*Thanks to ISFA for the invitation, and to Agathe Fernandes Machado for the
work behind this. The preprint is coming soon; I will link it here.*
