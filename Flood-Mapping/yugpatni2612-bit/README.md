# FloodMapper Workspace — @yugpatni2612-bit

## Overview
This directory contains my individual contributor workspace for the FloodMapper module in `opencodeiiita/DisasterLens`.

## Proposed Approach
1. **Data Preprocessing & Normalization:** Load satellite/aerial flood imagery and corresponding binary water masks, normalize spectral bands (RGB/NIR/SWIR or SAR backscatter), and apply patch tiling with data augmentation (flips and rotations).
2. **Model Architecture:** Train a U-Net / ResNet-encoder segmentation model optimized with a combined Binary Cross-Entropy and Dice loss to handle class imbalance between flooded and non-flooded pixels.
3. **Evaluation & Post-Processing:** Evaluate segmentation quality using Intersection over Union (IoU) and F1-score on a held-out validation split, and generate clean flood-extent overlay masks.

## Dataset Source
- **Primary Dataset:** Sen1Floods11 (Bonafilia et al., CVPRW 2020 — Sentinel-1 SAR & Sentinel-2 multispectral flood imagery with hand-labeled water masks) and/or repository-provided benchmark datasets referenced in `DisasterLens`.
- *(Note: Raw datasets and large model weight files are excluded from this repository in accordance with contribution guidelines.)*
