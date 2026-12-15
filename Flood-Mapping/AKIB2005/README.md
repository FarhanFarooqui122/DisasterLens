# FloodMapper Workspace — AKIB2005

Individual contributor workspace for **DisasterLens — FloodMapper**, focused on satellite-based flood detection and mapping.

## Dataset Source

This workspace uses the **STURM-Flood** dataset (Sentinel-1 SAR and Sentinel-2 optical satellite imagery paired with Copernicus EMS flood-water segmentation masks):

- **Original Dataset (Zenodo):** [STURM-Flood on Zenodo](https://zenodo.org/records/12748983) (DOI: `10.5281/zenodo.12748983` / `10.5281/zenodo.12748982`)
- **Official Repository:** [STURM-WEO/STURM-Flood](https://github.com/STURM-WEO/STURM-Flood)
- **Reference Paper:** Notarangelo, N., Wirion, C., & van Winsen, F. (2025). *STURM-Flood: a curated dataset for deep learning-based flood extent mapping leveraging Sentinel-1 and Sentinel-2 imagery*. *Big Earth Data* (DOI: `10.1080/20964471.2025.2458714`)
- **Kaggle Mirror (via `Flood-Mapping/README.md`):** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)

Raw dataset files and trained model weights will be kept local during experimentation and will not be committed to this repository.

## Planned Approach

1. **Preprocessing:** Load local imagery tiles and reference masks, handle missing or invalid pixel values, normalize bands/backscatter channels, and create reproducible train/validation/test splits.
2. **Exploratory Data Analysis (EDA):** Inspect tile dimensions, channel distributions, flood vs. non-flood pixel balance, and sample imagery paired with ground-truth masks.
3. **Random Forest Baseline:** Train a pixel-level Random Forest classifier on extracted spectral/backscatter features (and water indices such as NDWI where applicable) as an interpretable baseline before exploring deep segmentation models (such as U-Net).
4. **Evaluation Metrics:** Assess model performance using Precision, Recall, F1-score, and Intersection over Union (IoU).
5. **Flood-Map Visualization:** Visualize satellite inputs, ground-truth masks, and predicted flood extent maps side by side to review spatial accuracy and false positives.

## Workspace Structure

```text
Flood-Mapping/AKIB2005/
├── flood_mapping.ipynb   # Starter notebook outlining the planned workflow
└── README.md             # Approach and dataset documentation
```

## Status

Initial workspace setup only. Dataset download, exploratory analysis, model training, and evaluation have not been run yet.
