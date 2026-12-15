# 🌊 FloodMapper Workspace — yugkartik007

Contribution to [DisasterLens Issue #1](https://github.com/opencodeiiita/DisasterLens/issues/1):
an individual contributor workspace for the FloodMapper module.

## Approach

A classical-ML baseline for flood-water segmentation on the **STURM-Flood**
dataset, comparing **Random Forest** and **SVM** pixel classifiers:

1. **Load & inspect** Sentinel-2 optical tiles (128×128) and their water masks.
2. **EDA** — class balance of flood/water pixels, per-band intensity
   distributions, and spectral signatures of water vs. non-water pixels.
3. **Feature engineering** — per-pixel band reflectances plus hand-crafted
   spectral indices that are well established for water detection:
   - **NDWI** (Normalized Difference Water Index): `(G - NIR) / (G + NIR)`
   - **MNDWI** (Modified NDWI, uses SWIR): `(G - SWIR) / (G + SWIR)`
   - Band ratios and local texture (variance) features.
4. **Leakage-free split** — the dataset spans 60 global flood events, so the
   train/test split is done **by tile (and by event where the event id is
   derivable)**, never by random pixel mixing, to avoid spatial autocorrelation
   leakage.
5. **Models**
   - `RandomForestClassifier` — robust, fast, gives feature importances.
   - `SVC` (RBF kernel) — strong non-parametric baseline on a pixel subsample.
6. **Evaluation** — IoU (Jaccard), F1, precision/recall for the water class,
   plus per-tile qualitative flood maps (prediction vs. ground truth).

## Dataset

| | |
|---|---|
| **Name** | STURM-Flood |
| **Source** | [Zenodo — DOI 10.5281/zenodo.12748982](https://doi.org/10.5281/zenodo.12748982) |
| **Code & docs** | [github.com/STURM-WEO/STURM-Flood](https://github.com/STURM-WEO/STURM-Flood) |
| **Contents** | 21,602 Sentinel-1 + 2,675 Sentinel-2 tiles with CEMS ground-truth water masks |
| **Tile size** | 128 × 128 px @ 10 m resolution |
| **Coverage** | 60 global flood events |

The full archive (~4 GB) is **not** stored in this repository. The notebook
downloads/reads the dataset from a local path (`DATA_DIR`), which is expected
to be populated manually or via the Zenodo record above.

## Files

```text
Flood-Mapping/yugkartik007/
├── flood_mapping_rf_svm.ipynb   # EDA → features → RF/SVM → evaluation
└── README.md                    # this file
```

## Reproducing

```bash
pip install numpy scipy scikit-learn matplotlib pillow
jupyter lab flood_mapping_rf_svm.ipynb
```

Set `DATA_DIR` in the first cell to the extracted STURM-Flood dataset location.
Everything runs on CPU; only a subsample of tiles/pixels is used by default so
the notebook completes quickly.
