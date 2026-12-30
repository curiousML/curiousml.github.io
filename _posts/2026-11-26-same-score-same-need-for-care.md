---
title: "Does the same risk score mean the same need for care?"
date: 2026-11-26
lede: >-
  A health risk score used in US hospitals gave Black and White patients the
  same score when Black patients were sicker. The property it failed has a
  name, predictive parity, and it gets harder once a score has more than two
  levels.
categories: ["Trustworthy AI"]
image: /images/covers/predictive-parity-seminar.jpg
image_alt: "François HU presenting at the ISFA actuarial seminar, in front of a slide on predictive parity"
image_caption: "Presenting the work at the 16th Actuarial and Financial Science seminar, ISFA, 20 November 2026."
tags: [Fairness, Health, "Multi-class classification"]
glyph: "≡"
---

<!--
  Adapted from my LinkedIn post of 26 November 2026, about my talk at the 16th
  Actuarial and Financial Science seminar at ISFA on 20 November 2026.
  Joint work with Agathe Fernandes Machado (UQAM). The preprint link goes here
  once it is out.
-->

Does the same risk score mean the same need for care?

In 2019, Obermeyer and co-authors studied a risk algorithm widely used in US
healthcare
([Science, 2019](https://doi.org/10.1126/science.aax2342)). The tool gives each
patient a score, and patients with a high score are flagged for an extra care
programme. The authors found that at the same score, Black patients were
considerably sicker than White patients.

## How a score can be accurate and still unfair

The algorithm was not badly built. It predicted what it was asked to predict:
future healthcare *costs*, used as a stand-in for health *need*. The trouble is
that less money is spent on Black patients for the same illnesses, because of
unequal access to care. A score that predicts cost well therefore
underestimates the need of Black patients. Fair for costs, unfair for health:
what you predict matters as much as how well you predict it.

The size of the effect is striking. Removing the disparity would raise the
share of Black patients flagged for extra care from 17.7% to 46.5%.

It did not stay an academic finding. The same day the study came out, New York
regulators asked the company to show that its tool did not discriminate, or
stop using it, and the question soon reached US senators and federal rules on
healthcare algorithms. A modelling choice became a legal issue within days.

## What predictive parity measures

This is exactly what **predictive parity** measures. A score satisfies it when
the same score means the same outcome, whatever the group: two patients with
the same score should have, on average, the same health need, whether they are
Black or White. The Obermeyer algorithm failed this test.

Predictive parity is one of three classical fairness criteria, next to
demographic parity (the same distribution of scores in every group) and
equalised odds (the same chance of being flagged for people with the same true
need). For a score used to allocate care, it is the natural one to ask for: a
clinician acting on a score needs it to mean the same thing for every patient.

## When the score has more than two levels

Most of the literature treats a yes-or-no decision: flagged or not. Real
scores often sort people into several tiers, for instance low, medium and high
priority for care. Predictive parity then becomes subtler.

The obvious extension asks that each tier be equally *precise* in every group:
the same share of truly low-need patients among those placed in the low tier.
That is not enough. Suppose that in both groups, 80% of the patients placed in
the low tier really are low-need. In one group, the remaining 20% are
medium-need patients; in the other, they are high-need patients who should
have been prioritised. Precision is identical, but the mistakes are not, and
they fall harder on one group. Full predictive parity asks for the whole
picture: in each tier, the same mix of true needs in every group, errors
included.

## The talk

That is the subject of the work I presented at the 16th Actuarial and
Financial Science seminar at ISFA, with Agathe Fernandes Machado from UQAM. We
extend predictive parity to multi-class classification, propose a method to
enforce it on top of an existing model, and give theoretical guarantees on how
well it holds when it is estimated from a finite sample.

The same question arises far beyond healthcare. Any score that sorts people
into classes, from risk tiers in insurance to credit grades, should mean the
same thing for everyone it is applied to.

*Thanks to ISFA for the invitation to the seminar, and to Agathe Fernandes
Machado for the work behind this talk. The paper will be shared as a preprint
soon; I will link it here.*
