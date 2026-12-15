# FloodMapper — IntellectDaksh Workspace

## Approach Overview

This workspace implements a binary semantic segmentation baseline for **FloodMapper** using satellite imagery and paired water masks.

### Pipeline
1. **Preprocessing & Augmentation:** Resize tiles to `256x256`, normalize RGB channels, and apply random flips/rotations to handle orientation variance in aerial/satellite captures.
2. **Model Architecture:** Lightweight **U-Net** encoder–decoder with skip connections to preserve sharp flood boundary details.
3. **Loss Function:** Combined **BCEWithLogitsLoss + Soft Dice Loss** to counter class imbalance between flooded pixels and background terrain.
4. **Evaluation Metrics:** Intersection-over-Union (**IoU / Jaccard**), **Dice / F1 Score**, and pixel-wise precision/recall on a held-out validation split.

## Files
- `flood_segmentation_baseline.ipynb`: End-to-end dataset loader, U-Net model definition, hybrid loss, training step, and IoU/Dice evaluation utilities.
