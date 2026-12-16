# Flood Mapping Approach - <your-github-username>

## Overview
This folder contains my working FloodMapper baseline: a Sentinel-1 SAR change-detection pipeline that maps flood extent for the **August 2019 Kolhapur / Sangli floods** (Maharashtra, India). It compares a pre-flood radar composite with a flood-period composite, then removes false positives from permanent water bodies and steep terrain using JRC Global Surface Water and NASADEM slope data.

Unlike a planning scaffold, the notebook is a runnable end-to-end pipeline that produces a flood mask and an estimate of flooded area.

## Contents
```text
<your-github-username>/
├── notebooks/
│   └── FloodMapper_S1_ChangeDetection.ipynb
└── README.md
```

## Workflow
1. **Define area & time windows:** AOI bounding box around Kolhapur/Sangli, a pre-flood window (1-25 Jul 2019) and a flood window (3-15 Aug 2019). All set in the config cell.
2. **Load data via API:** Sentinel-1 RTC, JRC Global Surface Water and NASADEM are streamed from the Microsoft Planetary Computer STAC API. Nothing is downloaded into the repo.
3. **Preprocess:** Convert backscatter to dB, build median composites over each window, apply a 3x3 median speckle filter, and align everything to a common 30 m UTM grid.
4. **Detect flood change:** Compute the VV dB difference (flood minus pre-flood), choose a threshold automatically with Otsu's method, and require pixels to also be dark in the flood image.
5. **Mask false positives:** Remove permanent water (JRC occurrence >= 50%) and steep terrain (slope > 5 degrees).
6. **Summarise & visualise:** Report flooded area in km² and save a 6-panel figure (pre/post VV, difference, masks, final flood map).

## Results
<!-- Fill in after running the notebook. -->
| Metric | Value |
| --- | --- |
| Otsu threshold (dB) | _TBD_ |
| Estimated flooded area (km²) | _TBD_ |
| Share of AOI flooded (%) | _TBD_ |

No ground-truth validation has been done yet, so the area is an estimate rather than a verified figure.

## How to Run
1. Install dependencies: `pip install pystac-client planetary-computer odc-stac rioxarray xarray numpy scipy scikit-image matplotlib`
2. Open `notebooks/FloodMapper_S1_ChangeDetection.ipynb` in Jupyter or Colab.
3. Adjust the `config` cell (bbox, dates, thresholds) if you want a different event.
4. Run all cells top to bottom.

If no scenes are found, widen the date windows: Sentinel-1 coverage over some regions is sparse.

## Known Limitations
- Threshold-based, so results are sensitive to date windows and the Otsu threshold.
- Flooding in urban or vegetated areas can be missed because double-bounce raises backscatter.
- Median composites can blur short-lived flooding.

## Planned Next Steps
- Train Random Forest and U-Net models on [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11) and compare against this baseline using IoU, F1, precision and recall.
- Add VH and Sentinel-2 water indices (NDWI/MNDWI) as features.
- Validate against a reference flood extent (e.g. Copernicus EMS or UNOSAT).
- Export the flood mask as GeoTIFF/GeoJSON.

## Repository Hygiene
No raw satellite rasters, large datasets, outputs, or trained model weight files (`.h5`, `.pt`, `.pth`, `.ckpt`, `.bin`, `.safetensors`) are committed here. The local `local_data_ignored/` folder is excluded from Git.
