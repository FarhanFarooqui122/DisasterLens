# FloodMapper Workspace — vadithyaprashanth

## Overview
This workspace contains exploratory data analysis, preprocessing pipelines, and segmentation experiments for identifying flooded regions from Sentinel-1/2 satellite imagery.

## Dataset Source
- **Primary Dataset:** [STURM-Flood](https://github.com/opencodeiiita/DisasterLens) / [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11) (Sentinel-1 SAR & Sentinel-2 multispectral flood imagery with water masks).
- *Note: Raw imagery tiles are stored locally and excluded from version control.*

## Planned Modeling Approach
1. **EDA & Preprocessing:** Inspect band distributions, handle missing/cloudy pixels, and compute water indices (NDWI / MNDWI).
2. **Leakage-Free Splitting:** Split data geographically/by flood event to prevent spatial data leakage.
3. **Baseline Models:** Train classical pixel-wise classifiers (**Random Forest**, **SVM**) on spectral/backscatter features.
4. **Deep Learning Segmentation:** Train a **U-Net** architecture for spatial flood mask segmentation and evaluate using IoU (Jaccard Index) and F1-Score.