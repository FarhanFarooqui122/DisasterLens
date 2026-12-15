# FloodMapper Workspace - sauravkrsingh19

## Planned Approach
1. **Data check & preprocessing:** Inspect satellite image dimensions, color channels, masks, and class balance locally before training.
2. **Baseline classification:** Start with a simple CNN / transfer-learning baseline to separate flood and non-flood scenes.
3. **Segmentation experiments:** Move to a U-Net style model to map flooded regions and compare IoU / Dice / F1 metrics.
4. **Visualization:** Plot predictions alongside ground truth masks to inspect false positives (shadows, dark water bodies).

## Dataset Source
Using the dataset documented in  (Kaggle satellite imagery dataset for flood mapping).

No raw datasets or model weights are committed to this repository.
