---
layout: about
title: about
permalink: /
subtitle: Mathematical physicist working on AI safety and alignment &middot; London

profile:
  align: right
  image: kyle-wright.jpg
  image_circular: false

selected_papers: true # lists papers marked selected={true} in _bibliography/papers.bib
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false
latest_posts:
  enabled: false
---

## AI Safety and Alignment

The idea of 'superintelligent' AI has, until recently, seemed firmly in the realm of science fiction. However, models are now being used to tackle longstanding mathematical problems, produce formally verified proofs, and identify weaknesses in areas such as lattice-based cryptography. Recent examples include AI-assisted proofs relating to the Riemann hypothesis [1] and finite-time blow-up solutions to the Navier–Stokes equations [2, 3], and the discovery of weaknesses in post-quantum cryptographic systems [4]. These developments are exciting, but they also raise a concern that I find increasingly difficult to ignore: our ability to produce results may be advancing faster than our ability to understand and verify them.

A formally verified proof can establish that a result is correct without necessarily giving us a human-understandable account of why it is true. The recent Lean formalisation of the Riemann hypothesis is a striking example: although the proof has been formally verified, understanding the mathematical ideas behind it remains a substantial challenge [1]. I am uneasy with the apparent willingness to accept machine-verified results without human understanding. As AI systems become more capable and less transparent, how can we retain meaningful oversight and control of their behaviour? How can we trust their outputs when the data, training processes and internal workings are increasingly inaccessible to anyone outside a handful of frontier labs?

My concerns are not restricted to frontier models working on research-level projects. I see AI being incorporated into all aspects of society, from the legal system and healthcare to hiring and the handling of personal information. The 'black box' nature of these models can make it easier for individuals and organisations to shift accountability for their decisions onto an AI system. This is particularly concerning given the evidence that models can inherit biases from their training data [5] and fail to generalise when applied to data or environments that differ from those on which they were trained [6].

These problems have increasingly occupied my thoughts, and I feel compelled to find a way to apply my background in mathematical physics to make a positive contribution as AI becomes increasingly integrated into our world.

## My Background

I have a PhD in Theoretical Physics from the Australian National University and subsequently held a postdoctoral position at NYU Abu Dhabi. My academic research focused on the mathematical structures underlying string theory, particularly generalised geometry, higher gauge theory, and T-duality. Much of my work involved exploring what constitutes the appropriate mathematical description of a physical system. For example, the notion of equivalence for strings is different from that for point particles, and this leads to different notions of geometry and symmetry. I particularly enjoyed investigating these differences and the unexpected mathematical structures that emerge when we reconsider some of the assumptions underlying familiar physical theories.

After academia, I moved into industry, where I worked on applied modelling and infrastructure investment. As an environmental consultant, I used meteorological and atmospheric dispersion models to assess the impact of emissions from proposed industrial developments. I later joined New Zealand's electricity grid operator, where I worked on economic modelling and cost-benefit analysis for major infrastructure investments. These roles gave me experience using quantitative methods to address practical problems, evaluate competing options and inform decisions involving significant financial and societal consequences.

## Research Interests

I am interested in how mathematical ideas can help us understand increasingly capable AI systems and establish meaningful guarantees about their behaviour. In particular, I see three areas where I would like to apply my background in mathematical physics.

**Mathematical structure and representations.** To understand what AI systems are doing, we need ways of describing how they represent information, store internal state and construct models of the world. I am interested in whether these representations and the computations performed on them have an underlying algebraic or geometric structure. An important question is that of equivalence, which can arise in several different forms: when do different representations encode the same information, when do different implementations perform the same computation, and when can two systems be considered equivalent in terms of their observable behaviour? Understanding these distinctions is important for identifying which properties of a system are intrinsic and which depend on how we choose to describe it.

**Compositional systems.** Understanding general AI systems, including generative and agentic systems, requires more than understanding individual models. We need frameworks for identifying their components, describing the interactions between them, and understanding the feedback loops that arise as they operate. I am particularly interested in whether category-theoretic constructions can provide a principled mathematical language for describing and reasoning about such systems. Ultimately, this should help us understand how properties of individual components relate to the behaviour of the larger system.

**Reliability, control and alignment.** Making progress on AI safety requires more than empirical observations about system behaviour. We need precise mathematical descriptions and results that allow us to establish meaningful guarantees about the reliability and behaviour of AI systems, and whether they act in accordance with our intentions. This includes understanding how those guarantees are affected by interactions between components, changes in the environment and adaptation over time.

## References

[1] Alpöge, L. (2026). _The Riemann Hypothesis_ (announcement of an AI-assisted proof and its Lean formalisation). [Announcement](https://alpo.ge/remark.pdf). See also Michael Rubinstein's [resource page](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) for Lean verification and subsequent expository work.

[2] OpenAI (2026). _On the Navier–Stokes Millennium Prize Problem_. [https://openai.com/index/navier-stokes-solution/](https://openai.com/index/navier-stokes-solution/)

[3] Bastounis, A., Circelli, F. and Hansen, A. C. (2026). _Navier–Stokes lost in translation: Why Lean verification of AI autoformalisation does not guarantee correct natural language proofs_. [arXiv:2610.08144](https://arxiv.org/abs/2610.08144).

[4] Anthropic (2026). _Discovering cryptographic weaknesses with Claude_. [https://www.anthropic.com/research/discovering-cryptographic-weaknesses](https://www.anthropic.com/research/discovering-cryptographic-weaknesses).

[5] Centre for Data Ethics and Innovation (2020). _Review into bias in algorithmic decision-making_. [https://www.gov.uk/government/publications/cdei-publishes-review-into-bias-in-algorithmic-decision-making/main-report-cdei-review-into-bias-in-algorithmic-decision-making](https://www.gov.uk/government/publications/cdei-publishes-review-into-bias-in-algorithmic-decision-making/main-report-cdei-review-into-bias-in-algorithmic-decision-making).

[6] Tamang, L., Bouadjenek, M. R., Dazeley, R. and Aryal, S. (2025). _Handling Out-of-Distribution Data: A Survey_. IEEE Transactions on Knowledge and Data Engineering, 37(10), 5948–5966. [https://doi.org/10.1109/TKDE.2025.3592614](https://doi.org/10.1109/TKDE.2025.3592614).
