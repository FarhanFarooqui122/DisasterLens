# FloodMapper — Individual Contributor Workspace (`parvarh26`)

## Contributor
- **Name:** Parv Arhatia
- **GitHub:** `@parvarh26`
- **College:** Chandigarh University (B.Tech CSE, 2nd Year)

## Objective & Approach
This workspace holds my experiments and notebooks for **DisasterLens — FloodMapper**, focusing on flood extent detection and segmentation from Sentinel-1/Sentinel-2 satellite imagery.

1. **Dataset Acquisition & EDA:** Inspect imagery dimensions, spectral/backscatter bands, nodata/NaN values, and flood vs. non-flood pixel class balance locally (large datasets excluded from Git).
2. **Baseline Modeling:** Extract spectral/backscatter features (including water indices like NDWI) and train classical ML baselines (`RandomForestClassifier` / `SVM`) before advancing to deep segmentation (`U-Net`).
3. **Evaluation:** Compare models using Precision, Recall, F1-score, and Intersection over Union (IoU), and inspect visual overlay error cases.

## Dataset Sources
- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source (Zenodo):** [STURM-Flood Dataset](https://zenodo.org/records/12748983)
