# FloodMapper — PRAVIN-952006

## Objective
Build a reproducible satellite-imagery flood detection and pixel-level segmentation pipeline for **DisasterLens / FloodMapper**, grounded in empirical exploration of the **STURM-Flood** dataset before model development.

## Dataset Exploration Summary (STURM-Flood)

### 1. Archive & Metadata Inventory
Inspected the full STURM-Flood archive structure (`48,556` files total: `48,554` GeoTIFFs + `2` metadata CSVs) and 24 representative matched image/mask GeoTIFF pairs (`12` Sentinel-1 + `12` Sentinel-2) using `rasterio`, `numpy`, `pandas`, and `matplotlib`:

| Property | Sentinel-1 (SAR) | Sentinel-2 (Optical) |
| :--- | :--- | :--- |
| **Total Matched Tile Pairs** | `21,602` (`S1` + `Floodmaps`) | `2,675` (`S2` + `Floodmaps`) |
| **Coverage** | `47` EMS events · `50` AOIs · `27` countries | `29` EMS events · `18` AOIs · `19` countries |
| **Top Countries (by tiles)** | Australia (`3,450`), Ireland (`3,028`), Iran (`2,396`), Germany (`2,280`) | Diverse global EMS flood events |
| **Tile Dimensions & Resolution** | `128 × 128` px @ `10.0 m` | `128 × 128` px @ `10.0 m` |
| **Bands** | `2` (`VV`, `VH`) | `9` (`B02, B03, B04, B05, B06, B07, B08, B11, B12`) |
| **Image / Mask Dtype** | `float32` / `uint8` | `float64` / `int32` |
| **Image / Mask Nodata** | `0.0` / `99.0` | `None` / `99.0` |
| **CRS** | `19` local UTM zones (`EPSG:326xx` / `327xx`) | `16` local UTM zones (`EPSG:326xx` / `327xx`) |
| **Median `|Sat − Floodmap|` Gap** | `59.58` hours | `26.44` hours |
| **Sampled Value Range** | `VV: [-0.140, 0.941]` · `VH: [-0.466, 0.762]` | `[-0.675, 6.195]` across 9 bands (`0` NaNs) |

### 2. Key Findings & Observations
- **8:1 Sensor Imbalance:** Sentinel-1 has ~8× more tiles than Sentinel-2 (`21,602` vs. `2,675`) due to cloud cover during flood events, making SAR the primary all-weather modeling backbone.
- **100% Spatial Alignment:** Every inspected image/mask pair (`12/12` S1 and `12/12` S2) matched exactly on shape (`128 × 128`), affine transform, and UTM CRS.
- **Pre-Normalized Inputs & Missing Band Headers:** GeoTIFF band descriptions are `None`, and pixel values are already normalized (including small negative values), so preprocessing pipelines must **not** apply raw-dB `10*log10` or `/10000` reflectance scaling again.
- **Dtype & Metadata Schema Drift:** Sentinel-2 images are stored as `float64` with `int32` masks (vs. S1 `float32`/`uint8`), and metadata uses `sentinel_timestamp` in S2 vs. `sentinel_date` in S1. Casting S2 to `float32` halves memory footprint cleanly.
- **Multi-Class Masks & Class Imbalance:** Masks use integer codes `{0, 1, 2, 3, 5}` (with `nodata = 99.0`) rather than strictly binary `{0, 1}`. Across our 24 sampled tiles, background (`Class 0`) dominates (`85.62%` in S1; `75.97%` in S2), while `Class 1` accounts for `11.10%` (S1) / `17.56%` (S2) and `Class 2` accounts for `2.57%` (S1) / `3.23%` (S2). Explicit class remapping + Dice/Focal loss will be essential.
- **Leakage-Free Splits:** Tiles share Copernicus EMS activation codes (`ems_code`) and AOIs (`aoi_code`), so train/val/test splits must group strictly by `ems_code`.

## Workspace Contents
- `flood_mapping.ipynb` — Executed Jupyter notebook with full metadata analysis, `rasterio` GeoTIFF inspection tables, per-band distributions, mask class imbalance plots, Sentinel-1 (`VV`, `VH`, `VV−VH`, mask, overlay) visualizations, and Sentinel-2 (`RGB`, False-Color NIR, `NDWI`, mask, overlay) visualizations.
- `README.md` — Summary of dataset structure, empirical findings, and preprocessing takeaways.
