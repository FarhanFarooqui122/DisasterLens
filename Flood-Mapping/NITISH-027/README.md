# FloodMapper Workspace — NITISH-027

Individual contributor workspace for **DisasterLens — FloodMapper**, satellite-based flood detection and mapping.

## Dataset Source

This workspace uses the **STURM-Flood** dataset: Sentinel-1 SAR and Sentinel-2 optical imagery paired with Copernicus EMS flood-water segmentation masks.

- Zenodo: https://zenodo.org/records/12748983 (DOI 10.5281/zenodo.12748983)
- Repository: https://github.com/STURM-WEO/STURM-Flood

Raw data and model weights stay local and are not committed here.

## Planned Approach

1. **Preprocessing.** Load local tiles and masks, drop invalid pixels, normalise the SAR backscatter and optical bands, and make reproducible train / validation / test splits.
2. **Exploratory analysis.** Check tile sizes, channel counts, and the flood versus non-flood pixel balance, then look at a few image and mask pairs side by side.
3. **Baseline.** Start with a pixel-level Random Forest on spectral and backscatter features plus NDWI, as an interpretable reference point before trying a U-Net style segmentation model.
4. **Evaluation.** Report per-class IoU and F1 on the held-out split, since accuracy alone hides how badly the rare flood class is predicted.

## Notebook

`flood_mapper_eda.ipynb` is the first pass: it confirms the data layout, counts the tiles, and leaves space for the observations I fill in after running it locally.
