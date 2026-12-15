# FloodMapper Workspace — Ashfin Prem (`@ashfinashfi`)

## Overview
Individual contributor workspace for **DisasterLens — FloodMapper**, focusing on flood-water segmentation from multi-spectral and SAR satellite imagery.

## Dataset Source
- **Primary Dataset:** **STURM-Flood** (Sentinel-1 SAR and Sentinel-2 optical satellite imagery with pixel-level flood-water segmentation masks).
- Raw satellite imagery and trained model weights are excluded from version control and loaded locally during experiments.

## Planned Approach
1. **Exploratory Data Analysis & Preprocessing:** Inspect Sentinel-1 (VV/VH backscatter) and Sentinel-2 optical bands, normalize channels, and check flood-mask class balance.
2. **Classical ML Baselines:** Benchmark Random Forest and Support Vector Machine (SVM) classifiers on spectral/backscatter features and water indices (such as NDWI).
3. **Deep Learning Segmentation:** Train and evaluate a U-Net architecture in PyTorch using Dice / BCE loss and compare IoU and F1 scores against classical baselines.

## Workspace Structure
```text
Flood-Mapping/ashfinashfi/
├── flood_mapper.ipynb   # Starter notebook for EDA, baseline models, and U-Net experiments
└── README.md            # Approach and dataset documentation
