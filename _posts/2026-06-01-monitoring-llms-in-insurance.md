---
title: "Who watches the LLM once it is in production?"
date: 2026-06-01
lede: >-
  Building a system on a large language model has become almost routine. The
  hard part has moved to what happens after deployment: evaluation, security
  and monitoring. Notes from our session at the 25th Congrès des Actuaires.
categories: ["NLP & LLMs"]
tags: [LLMs, RAG, MLOps, Insurance]
glyph: "◉"
image: /images/covers/congres-actuaires-2026-llm.jpg
image_alt: >-
  The four speakers on stage in front of a full room, below a slide titled
  "Versioning et monitoring avec MLflow".
image_caption: "Our session at the 25th Congrès des Actuaires."
---

<!--
  Adapted from my LinkedIn post of 1 June 2026 about our session at the 25th
  Congrès des Actuaires. The recording is published by the Institut des
  actuaires on YouTube.
-->

LLMs, RAG, agents, MCP: everyone talks about them. But once such a system is in
production, who actually watches it?

That was the question behind our session at the 25th Congrès des Actuaires,
*Surveiller, évaluer et sécuriser les LLM dans le secteur de l'assurance*
(monitoring, evaluating and securing LLMs in insurance), which I gave with
Bertille Tierny, Niels Lubbers and Anthony Lam. The Institut des actuaires has
published the recording; it is in French.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5rem 0">
  <iframe src="https://www.youtube-nocookie.com/embed/Uwhy_7x0jYc" title="Surveiller, évaluer et sécuriser les LLM dans le secteur de l'assurance" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
</div>

*If the video does not load, watch it
[on YouTube](https://www.youtube.com/watch?v=Uwhy_7x0jYc).*

## The basics first

We started by laying down the vocabulary, because the words are used loosely:

- **an LLM** predicts text, one token at a time, from what it learned during
  training;
- **RAG** (retrieval-augmented generation) lets it answer from your own
  documents, retrieved at question time, rather than from memory alone;
- **fine-tuning** adapts the model itself to a task or a style;
- **an agent** goes further: it plans, calls tools and acts in several steps;
- **MCP** (Model Context Protocol) standardises how a model connects to those
  tools and data sources.

## The difficulty has moved

The main message from the speakers' experience is that building an LLM system
has become almost a formality. Frameworks, hosted models and tutorials make a
working prototype a matter of days. The real difficulty comes after
deployment, and it falls into three parts.

**Evaluation beyond "it works".** A demo that answers ten questions well proves
little. Classical NLP metrics, built to compare a text with a reference, reach
their limits when there are many acceptable answers. Using an LLM as a judge is
promising and scales well, but the judge has biases of its own: it may prefer
longer answers, answers in its own style, or the first option it is shown. A
judge needs to be evaluated too.

**Security and compliance.** Data protection comes first: what goes into the
prompt, what is logged, what could leak. Then adversarial attacks, such as
prompt injection hidden in a document the system retrieves. And content
moderation, so that what reaches a policyholder is appropriate.

**Continuous monitoring.** A model can drift months after release: the
documents change, the questions change, the provider updates the model behind
the API. Detecting that drift takes the habits actuaries already have for
their own models: monitoring indicators over time, and versioning everything,
from the prompts to the retrieval index and the model itself.

## Why actuaries should care

None of this is exotic for the profession. Validating a model, documenting it,
watching it after it goes live and being able to explain a past decision are
what actuaries do with pricing and reserving models. LLM systems need the same
discipline, with new failure modes. The profession is well placed to bring it.

*Many thanks to Bertille Tierny, Niels Lubbers and Anthony Lam for preparing
and giving this session together, and to the Institut des actuaires for the
Congrès and for publishing the recording.*
