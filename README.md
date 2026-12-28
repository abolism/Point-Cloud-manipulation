# JawSentence-Former: 3D Dental Point Cloud Localization & Prediction

**Author:** Abolfazl Eshagh Abianeh  
**Affiliation:** M.Sc. Computer Science / AI, University of Stuttgart · B.Sc. Computer Engineering, Sharif University of Technology  
**Links:** [Portfolio](https://abolism.github.io) · [GitHub](https://github.com/abolism) · [Email](mailto:eshagh.abolfazl@gmail.com)

---

## Executive Summary

**JawSentence-Former** is a 3D deep learning framework for dental point-cloud localization and orthodontic prediction, developed as my B.Sc. thesis at Sharif University of Technology.

By modeling dental arch geometry directly in 3D point-cloud space with sequence-aware attention, the framework reduces **mean 3D localization error (ADD) from 1.487 mm to 0.857 mm**—a **42% relative improvement** over the baseline.

| Metric | Baseline | JawSentence-Former | Improvement |
| :--- | :---: | :---: | :---: |
| **Mean 3D Localization Error (ADD)** | 1.487 mm | **0.857 mm** | **-42.4%** |

---

## Problem Statement

Accurate 3D localization and alignment of teeth from intraoral scans is critical for automated digital orthodontics and treatment planning. Standard point-cloud pipelines often struggle with:
* Fine-grained geometric similarity between adjacent teeth.
* Capturing global arch-level spatial dependencies alongside local surface geometry.
* Maintaining sub-millimeter localization precision across diverse patient anatomies.

---

## Key Contributions

* **3D Point-Cloud Representation:** Designed an end-to-end deep learning pipeline operating directly on 3D dental point clouds without lossy voxelization.
* **Sequence-Aware Geometric Modeling:** Leveraged transformer-based attention across ordered dental structures to jointly reason over local tooth geometry and global arch context.
* **Rigorous 3D Evaluation:** Benchmarked localization accuracy using the Average Distance of Model Points (**ADD**) metric, verifying a **42% error reduction** ($1.487\text{ mm} \rightarrow 0.857\text{ mm}$).

---

## Technical Stack

* **Core:** Python, PyTorch
* **3D Processing:** Point-Cloud Pipelines, Geometric Deep Learning, Transformer Architectures
* **Evaluation:** Quantitative 3D Localization Metrics (ADD)

---

## Repository Structure

```text
JawSentence-Former/
├── configs/          # Training and evaluation configurations
├── data/             # Point-cloud preprocessing and dataloaders
├── models/           # JawSentence-Former architecture modules
├── eval/             # ADD metric computation and benchmarking scripts
└── README.md
```

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/abolism/[REPO_NAME].git
cd [REPO_NAME]

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run evaluation
python eval/evaluate_add.py --config configs/default.yaml
```

*(Note: Replace `[REPO_NAME]` and script paths with your exact repository paths before pushing.)*

---

## Contact

For research inquiries, collaboration, or technical questions:  
**Abolfazl Eshagh Abianeh** — [eshagh.abolfazl@gmail.com](mailto:eshagh.abolfazl@gmail.com)
