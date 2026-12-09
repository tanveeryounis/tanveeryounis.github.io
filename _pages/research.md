---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
description: Geometry, neural rendering, and generative models for 3D perception from limited observations.
---

My research addresses a central question in computer vision and computer graphics: how can reliable 3D representations be recovered from incomplete visual observations? I investigate the interplay between geometric evidence, explicit scene representations, and learned generative priors.

## Geometry-Aware 3D Reconstruction

Sparse and widely separated viewpoints provide insufficient constraints for conventional 3D reconstruction. I investigate how the reliability of multiview observations can guide scene optimization and reduce geometric ambiguity.

In **EGSplat**, primitive-level multiview evidence regulates geometric refinement and topology adaptation in Gaussian Splatting. This allows the optimization to respond to the geometric support available in different regions of a scene.

[arXiv](https://arxiv.org/abs/2612.05541) · [Project](https://tanveeryounis.github.io/EGSplat/)

## Generative AI for 3D Scene Completion

Unobserved regions remain difficult to reconstruct even when the visible geometry is accurate. My work explores how pretrained generative models can provide complementary visual information while maintaining consistency with the reconstructed scene.

In **SplatFusion**, scene-consistent temporal guidance integrates video diffusion priors into sparse-view 3D scene completion without retraining the diffusion model.

[Paper](https://doi.org/10.1109/3DV69130.2026.00179) · [Project](https://tanveeryounis.github.io/splatfusion/)

## Single-Image 3D Perception and Neural Rendering

Recovering 3D structure from a single unposed image requires resolving geometric scale and camera ambiguity while reasoning about unobserved surfaces.

In **E3D-NVS**, explicit point cloud reconstruction, focal-length estimation, and image refinement support calibration-free novel view synthesis from a single image.

[Paper](https://doi.org/10.1016/j.cag.2026.104640) · [Project repository](https://github.com/tanveeryounis/E3D-NVS)

## Future Research Directions

I am interested in extending geometry-aware 3D perception and generative modeling toward spatial intelligence and world models. Potential directions include scalable reconstruction and scene understanding, geometry-aware generation, and the integration of 3D representations with robotic perception and embodied AI. These directions also have potential applications in digital twins and immersive technologies.
