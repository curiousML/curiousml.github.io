---
title: "Governing generative AI: a practical guide for actuaries"
date: 2026-10-06
lede: >-
  A new report for the Society of Actuaries Research Institute on governance,
  ethics and validation for GenAI in insurance. Its main lesson: technical
  performance is the easy part.
categories: ["NLP & LLMs", "Trustworthy AI"]
cover: /images/covers/soa-genai-governance.jpg
tags: [LLMs, Governance, Insurance, "AI Act"]
glyph: "☰"
---

<!--
  Adapted from my LinkedIn post of 6 October 2026.
  Report page: https://www.soa.org/resources/research-reports/2026/model-gov-ethics-for-gen-ai/
-->

The Society of Actuaries Research Institute has published
[*Model Governance/Ethics for GenAI Models – Practical Guide and Educational Handbook*](https://www.soa.org/resources/research-reports/2026/model-gov-ethics-for-gen-ai/),
which I wrote with Alexandre Boumezoued, Clara Sikorski and Bertille Tierny.
It was sponsored by the SOA's Actuarial Innovation and Technology Strategic
Research Program, and the full report is
[free to download](https://www.soa.org/globalassets/assets/files/resources/research-report/2026/model-gov-ethics-for-gen-ai.pdf).

## Why a guide now

Generative AI is already at work across insurance: underwriting, claims,
customer service, actuarial modelling, reporting, pricing support, compliance.
It reduces effort and opens up unstructured information, but it also raises
questions the profession has to answer. The report starts from five of them:

1. **Roles are shifting.** Actuaries move from producing analyses to
   supervising, validating and governing AI-enabled workflows.
2. **LLMs are opaque.** An actuary must justify methods, assumptions and
   results to executives, regulators, boards and policyholders. A model that
   maps inputs to outputs through billions of weights makes that harder.
3. **Validation has to evolve.** Classical statistical tests do not tell you
   whether a summary is faithful, an extraction complete or an explanation
   correct.
4. **There are new risks.** Prompt injection, data leakage, adversarial attacks,
   hallucinations, jailbreaking, bias amplification.
5. **Production is a process, not a date.** A system stays reliable only with
   monitoring, version control, incident response and retraining as data,
   language, customers and regulation change.

## Human-led or agent-led

A thread running through the report is the changing shape of human-AI
collaboration. In **human-led** workflows, agents act as assistants: they
retrieve information, run calculations, draft analyses, and the actuary stays
the main actor. In **agent-led** workflows, the system executes the process
while humans supervise, handle exceptions and assure quality. Whether a human
should be in the loop, on the loop or out of it depends on the complexity of
the task, the sensitivity of the data and the stakes.

## Two documents in one

**The practical guide** maps the ethical, regulatory, supervisory and
standards landscape relevant to GenAI in insurance: fairness, transparency,
accountability, privacy, traceability, explainability, security and
documentation requirements. It then turns these principles into a **governance
checklist along the AI lifecycle**, from planning and design to development,
deployment and monitoring. The checklist helps structure the decisions that
tend to be made implicitly: business purpose, data sources, which regulations
apply, governance artefacts, human oversight, third-party management, security
architecture, validation, monitoring and escalation.

**The educational handbook** gives actuaries the technical literacy to work
with data scientists, AI engineers and security, legal, compliance and privacy
teams. It explains what LLMs and multimodal models can and cannot do, and how
they are specialised for actuarial tasks: prompting, retrieval-augmented
generation, fine-tuning, agents and system-level reasoning. It covers
GenAI-specific validation and safety: hallucinations, prompt sensitivity,
robustness, leakage, adversarial attacks, bias, drift and how to mitigate
them. Appendices go into RAG evaluation, parameter-efficient fine-tuning, LLM
as a judge and explainability.

**Three case studies** apply the checklist end to end: actuarial reporting, a
customer chatbot and an underwriting agent. They span different levels of
automation, data sensitivity and oversight, which is the point: the same
framework has to work for a reporting assistant and for an agent that touches
underwriting decisions.

## The lesson

The main takeaway, for me, is that successful GenAI adoption takes much more
than technical performance. It takes governance, validation, security and
ethics, and above all collaboration between business, technical, legal,
compliance and risk teams. Actuaries, who already validate, document and
monitor models for a living, are well placed to hold that together.

*Many thanks to my co-authors, to the SOA Research Institute, and to the
members of the project oversight group for their careful reviews.*
