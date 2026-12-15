# FloodMapper Workspace — Sanjai Gopal (`Sanjai-Gopal`)

## Approach
This workspace will explore flood water segmentation on Sentinel-1/2 satellite imagery using the **STURM-Flood** dataset:
1. **Exploratory Data Analysis & Preprocessing:** Inspect band distributions, cloud/water masks, and leakage-free train/val/test splits.
2. **Baseline Models:** Train classical ML baselines (Random Forest, SVM) on spectral/SAR features (e.g., NDWI, VV/VH backscatter).
3. **Deep Learning Segmentation:** Implement and evaluate a U-Net model with IoU, Dice, and pixel accuracy metrics.

## Dataset Source
- **STURM-Flood** (Sentinel-1 / Sentinel-2 flood segmentation dataset, as documented in the main `DisasterLens` repository).
- No large datasets or model weights are committed in this workspace.
