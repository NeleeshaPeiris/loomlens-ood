# LoomLens — Module 3: Unsupervised OOD Discovery (DINOv2 + PatchCore)

**Project:** LoomLens (CM2900 Industry-Based AI Software Project — University of Moratuwa × Zone24×7)  
**Owner:** Peiris M.R.R.A.N. (`245527C`) — Unsupervised Discovery & Active Learning Lead

## Overview
This repository contains the core prototype for **Module 3 (REQ-4.1)**: an unsupervised Out-of-Distribution (OOD) anomaly discovery agent using **DINOv2** patch embeddings and a **PatchCore** memory bank.

- **Current Milestone:** Memory bank built on 1 selected defect (`hole`), with nearest-neighbor L2 distance scoring, heatmap visualization, and threshold (`tau_ood`) classification.
- **Next Milestones:** Expand memory bank to include defect-free (`good`) fabric and all known defect classes, integrate Grounded SAM 2 auto-labeling, and connect to the LoomLens Stage 1/2 HITL active learning loop.

## Repository Structure
```text
loomlens-ood-module3/
├── module3_patchcore_dinov2.ipynb   # Main Colab notebook (DINOv2 + PatchCore)
├── .gitignore                       # Ignores venv, caches, datasets, and .pt weights
└── README.md
