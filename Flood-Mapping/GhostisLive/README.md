# FloodMapper - GhostisLive

Workspace for DisasterLens / FloodMapper (Issue #2). Looked at the STURM-Flood data (local/Colab run), no training.

## Dataset

STURM-Flood (Sentinel-1 SAR + Sentinel-2 optical + Copernicus EMS flood masks).  
Source: https://zenodo.org/records/12748983 (DOI 10.5281/zenodo.12748983)

No data committed.

## Key findings

- Layout matches expected structure: `Sentinel1/S1`, `Sentinel1/Floodmaps`, `Sentinel2/S2`, `Sentinel2/Floodmaps`, plus metadata CSVs.
- Counts: 21602 S1 images/masks, 2675 S2 images/masks.
- Metadata: S1 (21602 rows, 27 countries), S2 (2675 rows, 19 countries); includes event/country/tile/EPSG/date fields.
- S1 tiles (sample): 128x128, 2 bands (VV/VH), float32, EPSG:32632, nodata 0.0, no NaNs. Values seen around ~ -0.15 to 1.08.
- S2 tiles (sample): 128x128, 9 bands, float64, EPSG:32630, nodata NaN, no NaNs. Values seen around ~ -0.46 to 5.15.
- Masks: same 128x128 size, 1 band. S1 masks uint8 (nodata 99), S2 masks int32 (nodata 99). No NaNs in sampled masks.
- Mask values are not just 0/1: S1 sample uniques `[0,1,2,4,5]`, S2 `[0,1,2,3,4,5]`. Class meaning needs to be checked from STURM-Flood docs before training.
- Rough flood-pixel ratio (counting value > 0, 100-mask sample): S1 mean 0.166 (min 0.011, max 0.866); S2 mean 0.263 (min 0.010, max 1.0). Rough only because mask classes aren’t mapped yet.

## How to run

Run `flood_mapping.ipynb` on a local extract at `data/STURM-Flood/Dataset/` (needs `rasterio`, `numpy`, `pandas`, `matplotlib`).
