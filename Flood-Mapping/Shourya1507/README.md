# FloodMapper — Shourya1507

## Goal
Detect and segment flooded areas in satellite tiles from the STURM-Flood dataset (Sentinel-1 SAR and Sentinel-2 optical, 128×128 tiles at 10 m, with water masks).

## Planned approach

### 1. Data exploration
- Load Sentinel-1 (VV, VH) and Sentinel-2 tiles with their water masks.
- Check class balance (water vs. non-water pixels) and value ranges per band.
- Visualise sample tiles side by side with their masks.

### 2. Preprocessing
- Sentinel-1: convert backscatter to dB, clip outliers, normalise per band.
- Sentinel-2: use bands relevant to water (Green, NIR, SWIR) and compute NDWI / MNDWI as extra channels.
- Split train / validation / test **by flood event**, not randomly, so the model is tested on unseen floods.

### 3. Baselines
- Sentinel-1: Otsu thresholding on VV backscatter (water appears dark in SAR).
- Sentinel-2: NDWI > 0 threshold.
- These give a reference score for the deep learning model to beat.

### 4. Deep learning model
- U-Net for pixel-wise flood segmentation (start with Sentinel-1, since it works through clouds).
- Loss: Binary Cross-Entropy + Dice, to handle class imbalance.
- Augmentation: flips and 90° rotations.

### 5. Evaluation
- Metrics: IoU and F1 for the water class, plus precision and recall.
- Visualise predicted vs. ground-truth masks and look at failure cases (shadows, urban areas, permanent water).

## Files
- `flood_mapping.ipynb` — notebook for the steps above.
- No datasets or model weights are committed; data is loaded from the Kaggle / Zenodo links in the module README.

## Dataset source
- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source:** [Zenodo – Flood Dataset](https://zenodo.org/records/12748983)

---

**PR Requirements**: Every Pull Request MUST begin with the following format as its first line:

Issue : #<Issue_Number>

Example:

Issue : #1

This is mandatory for contribution evaluation and points allocation. PRs that do not follow this format must be corrected before evaluation.