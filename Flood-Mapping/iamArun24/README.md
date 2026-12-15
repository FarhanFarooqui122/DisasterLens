# FloodMapper – iamArun24

Individual workspace for the FloodMapper module of DisasterLens.

## Objective

Detect and map flooded regions from satellite imagery using machine learning.

## Proposed Approach

1. **Data Collection** – Download the dataset locally from the source below (no data is committed to this repo).
2. **Preprocessing** – Resize/normalize images, clean and align image–mask pairs, split into train/validation/test sets.
3. **Baseline Models** – Classify flood vs. non-flood using classical ML (Random Forest, SVM) on extracted features.
4. **Segmentation** – Train a U-Net to produce pixel-level flood masks.
5. **Evaluation** – Compare models using Accuracy, Precision, Recall, F1-score, and IoU / Dice for segmentation.
6. **Visualization** – Overlay predicted flood masks on the original imagery to generate flood maps.

## Dataset

- **Source:** [Zenodo – Flood Dataset](https://zenodo.org/records/12748983)
- The dataset is not uploaded here. Refer to the original source for details, licensing, and usage terms.

## Structure

```
iamArun24/
├── floodmapper.ipynb
└── README.md
```

## Notes

- No large datasets or model weights are committed to this repository.
