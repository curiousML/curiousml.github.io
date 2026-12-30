---
title: "Data, models and fairness: tackling bias in pricing models"
date: 2026-03-17
lede: >-
  A workshop at the Journées IARD 2026 of the Institut des actuaires, on a
  question every pricing team now meets: where does bias come from in a tariff,
  and what can you do about it?
categories: ["Trustworthy AI"]
tags: [Fairness, Insurance, Pricing]
glyph: "⚖"
image: /images/covers/iard-2026-workshop.jpg
image_alt: >-
  François Hu presenting next to Eliott Pradat, in front of a slide on equal
  opportunity titled "Autre métrique : Égalité des Chances".
image_caption: "Presenting with Eliott Pradat at the Journées IARD 2026 of the Institut des actuaires."
---

At the Journées IARD 2026 of the Institut des actuaires, I co-led a workshop
with Eliott Pradat titled *Données, modèles et équité : comment aborder les
biais dans les modèles de tarification ?* (data, models and fairness: how to
approach bias in pricing models). Thanks to everyone who came, and to the
Institut des actuaires for organising the event.

## Three places bias can enter

The title names the three places to look, and I find it a useful checklist.

**The data.** A portfolio records the past: who was insured, at what price,
which claims were reported and paid. If the past was uneven, a model trained
on it learns the unevenness. Sensitive variables are often absent, which does
not mean the information is: postcode, vehicle, occupation or channel can
carry part of it.

**The model.** Even with clean data, a flexible model will use any variable
that predicts the target, proxies included. Removing the sensitive variable
does not remove its proxies, and it can even make the gap between groups
larger when that variable was acting as a counterweight.

**The fairness criterion.** "Fair" has several precise meanings: the same
price at the same risk, the same distribution of prices across groups, the
same accuracy for everyone. They are not compatible in general, and which one
applies depends on the use and on the law. Choosing it is a decision, and it is
better made explicitly than by default.

In the workshop we did not stop at demographic parity. The slide in the photo
above looks at equal opportunity: the base model ranks at-risk individuals
correctly noticeably more often for men than for women, and the correction
rebalances these rates of correct predictions between the two groups. The same
methodology extends to predictive parity.

## Going further

I have since written about several of these points in more detail on this
blog:

- correcting a model for [several sensitive attributes at once]({{ '/blog/fairness-for-more-than-one-attribute/' | relative_url }}),
  and the [EquiPy package]({{ '/blog/equipy-package/' | relative_url }}) that
  implements it;
- [what the law asks of a pricing model]({{ '/blog/is-a-glm-artificial-intelligence/' | relative_url }}),
  and why dropping the sensitive variable is not a guarantee;
- [diagnosing where a gap comes from]({{ '/blog/eca-2026-bias-diagnostics/' | relative_url }}),
  channel by channel, in linear models, GLMs and black boxes;
- [why the same risk score should mean the same thing for everyone]({{ '/blog/same-score-same-need-for-care/' | relative_url }}).
