# FloodMapper — Aaryan Panchal

## Overview

This project explores Sentinel-1 satellite imagery for flood mapping using Python, Rasterio and data visualisation techniques.

## Dataset

Dataset: Satellite Imagery Dataset for Flood Mapping.

Source: [Kaggle](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)

Original source: [Zenodo](https://zenodo.org/records/12748983)

## Implementation

The notebook includes:

- GeoTIFF image loading using Rasterio.
- Satellite image and flood-map inspection.
- Image dimensions and band statistics.
- Flood-map class distribution analysis.
- Metadata exploration.
- Visualisation using Matplotlib.

## Sample Dataset Findings

- Event: EMSR260
- Location: Viadana, Italy
- Event type: Riverine flood
- Image dimensions: 128 × 128
- Number of satellite bands: 2
- Coordinate reference system: EPSG:32632

### Mask Class Distribution

| Class | Percentage |
|---|---:|
| 0 | 77.09% |
| 2 | 22.31% |
| 5 | 0.59% |

The semantic meaning of these classes has not yet been independently verified.

## Files

- `flood_mapping.ipynb` — Dataset exploration and visualisation notebook.
- `README.md` — Project documentation.

Large datasets and model weights are not included in this repository.