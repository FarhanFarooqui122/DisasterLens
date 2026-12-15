# FloodMapper Workspace — Suddokusnake

Individual contributor workspace for **DisasterLens — FloodMapper**, satellite-based flood detection and mapping.

## Dataset Source

This workspace uses the **STURM-Flood** dataset: Sentinel-1 SAR (VV/VH backscatter) and Sentinel-2 optical imagery paired with Copernicus EMS flood-water segmentation masks.

- Zenodo: https://zenodo.org/records/12748983 (DOI `10.5281/zenodo.12748983`)
- Repository: https://github.com/STURM-WEO/STURM-Flood

Raw GeoTIFF data and trained model weights stay local and are not committed here.

## Planned Approach

1. **Preprocessing.** Load local Sentinel-1 and Sentinel-2 GeoTIFF tiles and ground-truth masks, mask out invalid/cloudy pixels, normalize backscatter and optical bands, and create reproducible train / validation / test splits.
2. **Exploratory analysis.** Inspect tile dimensions, band counts, data types, and flood vs. non-flood pixel class balance, then visualize sample SAR/optical tiles alongside their binary flood masks.
3. **Baseline.** Train pixel-level **Random Forest** and **SVM** classifiers on spectral and backscatter features plus **NDWI** and **MNDWI** water indices as an interpretable reference before moving to a **U-Net** segmentation architecture.
4. **Evaluation.** Report per-class **IoU (Jaccard Index)** and **Dice / F1 score** on the held-out split, since overall pixel accuracy masks poor recall on the minority flood class.

## Notebook

`flood_mapping.ipynb` sets up band normalization, NDWI/MNDWI water-index computation, and Random Forest / SVM baseline evaluation scaffolds ready to run on local tiles.
