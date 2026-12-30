---
title: "Is a GLM artificial intelligence?"
date: 2026-11-30
lede: >-
  Notes from a round table on AI and ethics in Lyon. The law says what a fair
  model should achieve, but not how to measure it, and the obvious fixes do
  not always do what you expect.
categories: ["Trustworthy AI"]
image: /images/covers/ai-ethics-round-table.jpg
image_alt: "Three panellists seated at the round table on AI and ethics, with a slide on the definition of ethics projected behind them"
image_caption: "The round table on AI and ethics, Université Claude Bernard Lyon 1, 24 November 2026."
tags: [Fairness, Regulation, Insurance, "AI Act"]
glyph: "§"
---

<!--
  Adapted from my LinkedIn post of 30 November 2026 about the round table on AI
  and ethics held at Université Claude Bernard Lyon 1 on 24 November 2026,
  and from the notes I prepared for it. A modeller's reading, not legal advice.
-->

On 24 November I took part, as an expert, in a round table on AI and ethics at
Université Claude Bernard Lyon 1, moderated by Arnaud Descours. One question
from the floor stayed with me, because it looks naive and is not: is a
generalised linear model artificial intelligence?

It matters because pricing in life and health insurance is listed as high risk
in the European AI Act. If a GLM tariff counts as an AI system, it inherits
the heaviest obligations of the regulation. The text does not exclude it
explicitly, and as far as I know the question is still open. What is not open
is that a GLM which escapes the AI Act does not escape discrimination law. So
the more useful question is the one behind it: what does it mean for a pricing
model to be fair?

## Segmenting is not discriminating

The actuary's job is to charge each person for their risk: a higher price for
a higher risk is the work, not a defect. The lawyer's word, discrimination, is
narrower: a difference in treatment that is *not justified*. The real question
is therefore not whether prices vary, but according to what, and how far.

I find it helpful to reduce the vocabulary to three words. A **group**: people
who share a protected characteristic, such as sex, age or ethnic origin. A
**gap**: a difference in treatment between groups, in price or in the chance
of being accepted. A **proxy**: an apparently neutral variable that partly
reveals the group, such as the car, the occupation or the address. A fair model
is then one where we have measured the gap, understood where it comes from, and
decided whether it is justified.

## The law sets goals, not a measure

Reading the texts as a modeller, I find at least four different ideas of
fairness:

1. **A principle: do not look at the attribute.** The EU gender directive, since
   the Test-Achats ruling took effect on 21 December 2012, forbids sex from
   changing an individual's premium, even when it predicts risk. The technical
   name is *fairness through unawareness*.
2. **An outcome: look at who is affected.** The US doctrine of disparate impact
   asks whether a neutral rule excludes a group in practice, with the
   four-fifths rule of thumb on acceptance rates. This is close to *demographic
   parity*.
3. **A price: tie the difference to risk.** US insurance law on unfair
   discrimination asks that a price difference reflect a difference in expected
   cost. This is *calibration*.
4. **A person: keep a recourse.** The GDPR gives the right to an explanation, to
   contest, and to talk to a human. No number measures it.

All four are legitimate, and they can pull in opposite directions. There are
several fairness criteria, and the right one depends on the use. A number opens
the discussion; it does not settle it.

## Removing the variable does not remove the proxies

The most common answer to "is the model fair?" is "we do not use the sensitive
variable". It answers the first idea above and none of the others. Without the
attribute, the model partly reconstructs it from the other variables, which is
exactly what a proxy is.

It can even make the gap larger. A gap between women and men comes from two
forces: sex itself, and the other variables (car, occupation, income). When
both disadvantage the same group, removing sex shrinks the gap. When sex was
acting as a counterweight, removing it lets the other variables speak alone,
and the gap grows. On motor insurance data (motorcycles, Sweden, 1994 to 1998),
we found that without sex, women's premium rises from 55% to 86% of men's,
while their claim frequency is 66% of men's. The sex ban achieves its principle
by construction; it does not guarantee that everyone pays for their own risk.
That is a choice of solidarity, and it is better made knowingly.

"Remove the variable" is only one of four ways to handle it. You can also keep
it, build the model with it and average it out at pricing time, or correct the
prices towards equality between groups. Each leaves a different part of the
gap in place.

## Transparency falls as models get more complex

The last point of the discussion was transparency. A GLM can be read
coefficient by coefficient. A gradient-boosted model needs explanation tools.
A model reached through an API, built by someone else on data you have not
seen, is the hardest case: the insurer remains responsible for a decision whose
mechanism it does not control. The direction of regulation is clear, on both
sides of the Atlantic: being able to say what role the model played in a
decision, which version and which data were used, and to let a human
re-examine it. In practice, you need to be able to replay a decision.

## What I would keep from the evening

- Whether a GLM is AI is an open question. Whether it can discriminate is not.
- The texts say what to check, not from what gap a difference stops being
  justified. That threshold is a choice, and it should be made explicitly.
- Dropping the sensitive variable is a method, not a guarantee. Measure the gap
  before and after.

*Many thanks to the organisers and to the other speakers for a lively
discussion, and to Arnaud Descours for the moderation.*
