# FloodMapper — STURM-Flood Dataset Exploration (`parvarh26`)

## Contributor
- **Name:** Parv Arhatia
- **GitHub:** `@parvarh26`
- **College:** Chandigarh University (B.Tech CSE, 2nd Year)

## Dataset Acquisition & Structure
Explored the **STURM-Flood** dataset ([Zenodo Record 12748983](https://zenodo.org/records/12748983)) locally without committing large dataset files to Git:
- `Sentinel1/`: `21,602` dual-band `S1/` GeoTIFF patches + `21,602` `Floodmaps/` ground-truth masks + `Sentinel1_metadata.csv`
- `Sentinel2/`: `2,675` 9-band `S2/` GeoTIFF patches + `2,675` `Floodmaps/` ground-truth masks + `Sentinel2_metadata.csv`

## Metadata & Rasterio Findings
1. **Event & Geographic Coverage:**
   - **Sentinel-1 (`21,602` patches):** Spans `47` Copernicus EMS events across `27` countries (`Riverine flood`: `15,487`, `Flash flood`: `5,709`, `Coastal flood`: `349`, `Ice jam flood`: `57`), led by Australia (`3,450`), Ireland (`3,028`), and Iran (`2,396`).
   - **Sentinel-2 (`2,675` patches):** Spans `29` EMS events across `19` countries (`Flash flood`: `1,697`, `Riverine flood`: `807`, `Coastal flood`: `171`), led by Togo (`623`), Mexico (`461`), and Spain (`397`).
2. **Imagery Specifications (6 GeoTIFF Pairs Inspected with `rasterio`):**
   - **Sentinel-1 (`S1`):** `(2, 128, 128)` `float32`, `nodata=0.0`, UTM projections (`EPSG:32631`, `32632`); after explicitly excluding `0.0` NoData values and `NaN`, observed valid values span from `-0.1452` to `1.0671`.
   - **Sentinel-2 (`S2`):** `(9, 128, 128)` `float64`, UTM projections (`EPSG:32630`, `32635`), observed `nodata` values of either `None` (`EMSR279`, `EMSR292`) or `nan` (`EMSR326`), valid values from `-0.7198` to `4.5258`.
3. **Mask Characteristics & Modeling Implications:**
   - Masks are `128x128` arrays stored as `uint8` (S1) or `int32` (S2) with `nodata=99.0`.
   - Valid semantic class counts exclude NoData (`99` / `msk.nodata`), which is tracked separately (`0` NoData pixels in the 6 inspected tiles); observed valid classes extend beyond binary `{0, 1}` (`{0, 1, 2, 5}` — `EMSR260` has `{0: 12631, 2: 3656, 5: 97}`, `EMSR279` has `{0: 13675, 1: 912, 2: 1797}`, and `EMSR261` has `{0: 16165, 1: 219}`).
   - Explicit NoData filtering (`0.0` for S1, `NaN` for S2, `99` for masks), label remapping, and imbalance-aware segmentation losses (e.g., Dice + Focal loss) are essential in subsequent modeling tasks.

## Notebook Visualizations
See [`flood_mapping.ipynb`](flood_mapping.ipynb) for executable code and embedded outputs covering country/event distributions, `rasterio` metadata audit tables, Sentinel-1 dual-band VV/VH + mask plots, and Sentinel-2 band composite + mask visualizations.
