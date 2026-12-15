# FloodMapper Workspace — prashant2007-wq

Individual contributor workspace for **DisasterLens — FloodMapper**, focused on satellite imagery-based flood detection and segmentation.

## Dataset Source

Experiments in this workspace use the FloodMapper satellite imagery dataset:

- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source (Zenodo):** [Zenodo – Flood Dataset](https://zenodo.org/records/12748983)

> **Note:** Raw datasets and trained model weights are kept locally during experimentation and are not committed to this repository.

## Intended Approach

1. **Exploratory Data Analysis (EDA):** Inspect image/tile dimensions, band or channel distributions, flood vs. non-flood pixel class balance, and sample imagery alongside ground-truth flood masks.
2. **Preprocessing & Feature Engineering:** Handle invalid/missing pixels, normalize input channels, apply reproducible train/validation/test splits, and compute water-related indices (e.g., NDWI where multispectral bands are available) or data augmentations.
3. **Baseline Models:** Start with classical machine learning baselines (such as Random Forest / SVM) for pixel-level flood classification, then transition to deep learning segmentation architectures (such as U-Net).
4. **Evaluation:** Measure performance using Intersection over Union (IoU / Jaccard), Dice / F1-score, Precision, and Recall, accounting for class imbalance.
5. **Visualization:** Plot satellite inputs, ground-truth masks, and predicted flood maps side by side to inspect spatial accuracy and error cases.

## Workspace Structure

```text
Flood-Mapping/prashant2007-wq/
├── flood_mapping.ipynb   # Starter notebook for EDA, modeling, and evaluation
└── README.md             # Approach and dataset documentation
```
