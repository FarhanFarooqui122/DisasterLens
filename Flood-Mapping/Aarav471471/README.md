# Flood Mapping Approach - Aarav471471

## Overview
This folder sets up my initial workspace for FloodMapper. The goal is to map flood extent reliably by comparing pre-flood and during-flood conditions, combining radar or optical satellite imagery with terrain elevation data so low-lying water isn't confused with permanent water bodies or shadows.

## Planned Workflow
1. **Define Area & Time Window:** Pick a flood event region and compare baseline (pre-flood) vs. event (flood/post-flood) dates.
2. **Preprocess Imagery:** Align spatial resolution and coordinate reference systems, clip to the target region, apply speckle filtering or cloud/shadow masking as needed, and bring in elevation data (DEM) to filter out steep terrain false positives.
3. **Extract Water & Flood Change:** Compute water indices or backscatter/thresholding (and test baseline segmentation/classification models later) to separate permanent water from newly flooded areas.
4. **Evaluate & Visualize:** Inspect flood masks, check obvious false positives, and summarize affected area.

## Dataset Sources
- **Satellite & Terrain Data:** Planning to use publicly available satellite imagery such as Sentinel-1 SAR (useful through cloud cover), Sentinel-2 optical imagery, and digital elevation model (DEM) data (such as SRTM or NASADEM) accessed via open platforms or APIs rather than stored as raw files in this repo.
- **Repository Hygiene:** No raw satellite rasters, large datasets, or trained model weight files (`.h5`, `.pt`, `.pth`, `.ckpt`, `.bin`, `.safetensors`) are committed here.
