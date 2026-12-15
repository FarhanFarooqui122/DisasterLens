# FloodMapper Workspace — nikhil-majhi

## Objective

Build and evaluate machine learning and deep learning pipelines for flood detection and segmentation from satellite imagery as part of the **DisasterLens — FloodMapper** module.

## Dataset

No datasets or model weights are stored in this repository. Data is sourced externally from the links documented in `Flood-Mapping/README.md`:

- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source:** [Zenodo – Flood Dataset](https://zenodo.org/records/12748983)

## Planned Approach

1. **Exploratory Data Analysis (EDA)**
   - Inspect image dimensions, band statistics, and mask distributions (flooded vs. non-flooded pixel ratios).
   - Visualize sample satellite tiles alongside their ground-truth flood masks.
2. **Preprocessing & Feature Engineering**
   - Normalize spectral/SAR bands and handle missing or corrupted pixels.
   - Derive water-sensitive indices (e.g., NDWI / MNDWI where applicable) and apply spatial augmentations (flips, rotations).
   - Use event-aware train/validation/test splits to prevent data leakage across overlapping tiles.
3. **Baseline Modeling**
   - Establish fast, interpretable baselines (e.g., threshold-based indices and pixel-wise Random Forest / SVM).
4. **Deep Learning Segmentation**
   - Train a U-Net-based segmentation model with a combined Binary Cross-Entropy + Dice loss to handle class imbalance.
5. **Evaluation & Visualization**
   - Evaluate using IoU (Jaccard Index), F1-score, Precision, and Recall on the flood class.
   - Plot predicted flood masks against ground truth and inspect false positives/negatives.

## Files

- `flood_mapper.ipynb` — Starter Jupyter notebook for data exploration, preprocessing, baseline modeling, and U-Net experimentation.
- `README.md` — Overview of the planned approach and dataset references.
