# FloodMapper - GhostisLive

Workspace for DisasterLens / FloodMapper (Issue #2). Looked at the STURM-Flood data (local/Colab run), no training.

## Dataset

STURM-Flood (Sentinel-1 SAR + Sentinel-2 optical + Copernicus EMS flood masks).  
Source: https://zenodo.org/records/12748983 (DOI 10.5281/zenodo.12748983)

No data committed.

## Key findings

- Layout/counts match: `Sentinel1/S1`, `Sentinel1/Floodmaps`, `Sentinel2/S2`, `Sentinel2/Floodmaps` + metadata CSVs; 21,602 S1 image/mask pairs and 2,675 S2 pairs (0 missing/orphan masks).
- Metadata: S1 21,602 rows (27 countries), S2 2,675 rows (19 countries); includes event, country, tile ID, EPSG, date.
- S1 samples: 128x128, 2 bands (VV/VH), float32, EPSG:32632, nodata 0.0, values ~ -0.15 to 1.08, no NaNs.
- S2 samples: 128x128, 9 bands, float64, EPSG:32630, nodata NaN, values ~ -0.46 to 5.15, no NaNs.
- Masks are 128x128 single-band multiclass labels (S1 uint8, S2 int32). Observed classes: S1 `[0,1,2,4,5]`, S2 `[0,1,2,3,4,5]` (sample); `99` is NoData (excluded from statistics), not a flooded pixel.
- Random 100-mask sample (seed 42), NoData/invalid excluded: S1 retained 1,638,400 valid pixels — flood-only (class 1) 18.69%, all water-related (classes 1–5) 27.83%, other water-related (classes 2–5) 9.14%. S2 retained 1,638,400 valid pixels — flood-only 26.16%, all water-related 29.83%, other water-related 3.67%. (Per-class counts/ratios reported by `mask_stats()`; non-zero is not treated as flooded.)
- S2 RGB verified against official STURM-Flood `utils/visualization.py` (`np.dstack((img[2], img[1], img[0]))`): 0-based indices `[2,1,0]` (B4/B3/B2) — no change needed.
- Exploration only; representative samples; no model training. Class definitions follow STURM-Flood paper (https://doi.org/10.1080/20964471.2025.2458714).

## How to run

Run `flood_mapping.ipynb` on a local extract at `data/STURM-Flood/Dataset/` (needs `rasterio`, `numpy`, `pandas`, `matplotlib`).
