# JawSentence-Former: Post-Orthodontic 3D Teeth Point Cloud Prediction

**Author:** Abolfazl Eshagh Abianeh  
**Affiliation:** B.Sc. Thesis, Image Processing Lab, Sharif University of Technology (supervised by Prof. Shohreh Kasaei) · Current M.Sc. Computer Science (AI), University of Stuttgart  
**Status:** Unpublished novel research (manuscript in preparation)  
**Links:** [Website](https://abolism.github.io/) · [Selected Projects](https://abolism.github.io/projects.html) · [GitHub](https://github.com/abolism) · [Google Scholar](https://scholar.google.com/citations?view_op=list_works&hl=en&user=0tYk4XoAAAAJ)

## Overview
Accurate prediction of final 3D tooth positions and geometry after orthodontic treatment is slow and heavily expert-dependent in commercial CAD tools, while many prior learning-based approaches focus primarily on rigid transformation estimation.

This thesis introduces **JawSentence-Former**, a novel Transformer-based deep learning framework developed to predict post-orthodontic 3D dental outcomes directly from pre-treatment scans.

> **Unpublished Research & IP Notice:** Because the core modeling formulation and architecture are novel and currently being prepared for publication, detailed design choices, representation methods, and model implementation code are withheld from public release until publication. High-level problem framing and verified benchmark results are shared here; technical details can be discussed privately during interviews.

## Verified Benchmark Result
Evaluated on the **Orthodontic Dataset** (Lei et al., 2023; 1,060 usable pre/post 3D scan pairs — standard split: 742 train / 106 validation / 212 test):

| Method | Mean Localization Error — ADD (mm) ↓ | Relative Improvement |
|---|---|---|
| Prior Diffusion Baseline (TADPM, Lei et al., 2023) | 1.487 mm | — |
| **JawSentence-Former (Ours)** | **0.857 mm** | **42.4% lower error** |

*Metric note:* **ADD (Average Distance of Model Points)** measures the mean 3D Euclidean distance between predicted and ground-truth tooth point clouds (lower is better). Evaluated alongside PA-ADD, Chamfer Distance, and dental-arch Fréchet Distance.

## High-Level Stack
Python · PyTorch · Transformers · 3D Point-Cloud Deep Learning · Open3D · Trimesh · NumPy · SciPy

*Data notice: Raw clinical dental scans are subject to dataset and patient privacy restrictions and are not redistributed in this repository.*
