---
layout: page
title: On the geometry of activation plateaus and feature-specific error correction
description: Mathematical investigations into activation plateau geometry, feature representations and the identifiability of feature-specific error correction
img: assets/img/projects/activation-plateau-geometry-card.png
importance: 1
---

The observation of activation plateaus in large language models raises interesting questions about the relationship between the geometry of feature representations and the geometry of a model's response to perturbations. Can we exploit this relationship to identify features represented within a model, and to what extent can we infer properties of the underlying computation from the response geometry?

**The main observation:** even complete knowledge of the scalar response to activation perturbations is not, in general, sufficient to distinguish preferential suppression of individual feature perturbations from common scaling.

**Research notes:** [On the Geometry of Activation Plateaus and Feature-Specific Error Correction]({{ '/assets/pdf/activation-plateau-geometry.pdf' | relative_url }}) (9 December 2026).

**Status:** Work in progress. The present notes are primarily theoretical; I intend to follow up with empirical investigations.

## Background

This work was motivated by Ferreira da Silva and Heimersheim's paper, [_Evidence for feature-specific error correction in LLMs_](https://arxiv.org/abs/2606.24964). The authors investigate whether language models are more sensitive to perturbations along feature directions than along mixed directions, as one might expect if models performing computation in superposition correct interference noise whilst preserving feature signal.

I was interested in whether the geometry of activation plateaus could be used to identify feature representations. In trying to understand the methodology, I became interested in a more fundamental question: what information about the underlying computation is actually contained in the geometry of its response to perturbations?

## Principal results

In the accompanying notes, I examine the assumptions underlying the superellipse fitting methodology and develop a more general mathematical framework for describing response geometries using spherical harmonics.

- **Limitations of superellipse fitting.** A rotated quadratic response geometry can exhibit an expansion of the plateau boundary along mixed directions similar to that associated with a superellipse exponent greater than two.
- **Harmonic description of response geometry.** Centred ellipsoidal boundaries are characterised by zeroth- and second-degree harmonics of the inverse squared radius, subject to positivity and continuity. The harmonic decomposition allows us to investigate symmetries and departures from quadratic geometry without imposing a particular boundary ansatz.
- **Information retained by plateau boundaries.** The family of first-crossing plateau boundaries over all thresholds determines the running maximum of the scalar response along each perturbation direction, rather than necessarily determining the response itself.
- **Non-identifiability from scalar responses.** I give an explicit counterexample and a general result showing that identical scalar responses can arise from computations that suppress individual feature perturbations differently.
- **Feature-resolved observables.** I distinguish feature-specific suppression from functional error correction and develop feature response ratios and correction regions for investigating these properties.

## Recovering feature representations

{% include figure.liquid loading="eager" path="assets/img/projects/activation-plateau-geometry.png" class="img-fluid rounded z-depth-1" zoomable=true %}

<div class="caption">
  Response landscapes for a toy computation with six feature directions along the icosahedral axes. Black lines indicate feature directions and orange markers indicate numerically identified local maxima. As the perturbation radius increases, the maxima move away from the feature directions and their number decreases. The response magnitude is rescaled separately in each panel.
</div>

Even in a simple setting where the feature directions are known, the extrema of the scalar response landscape need not coincide with them. This example illustrates why recovering feature representations from response geometry is a nontrivial inverse problem.

## Why this matters

In mechanistic interpretability, we would like to use measurements of a model's response to interventions to infer properties of its internal computation. However, different computational mechanisms can produce identical observations. Understanding the assumptions under which these mechanisms are distinguishable is important if we want to draw reliable conclusions about how models represent and process information.

## Future work

I intend to investigate the dependence of response geometry on perturbation magnitude, response threshold and anchor, and compare scalar and feature-resolved responses in models where the feature representations are known. I would also like to understand under what assumptions the harmonic structure of the response can be used to recover the underlying feature representations.
