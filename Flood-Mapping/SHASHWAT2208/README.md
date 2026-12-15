# FloodMapper: Satellite Image Exploration

## Overview

This project explores the STURM-Flood dataset for satellite-based flood mapping. It examines Sentinel-1 and Sentinel-2 imagery, their corresponding flood masks, dataset metadata, and the organization of training, validation, and testing splits.

The objective is to understand the dataset structure, inspect sample satellite images, and verify the availability and spatial alignment of image-mask pairs.

## Dataset

The exploration uses the STURM-Flood dataset.

- [Kaggle dataset](https://www.kaggle.com/datasets/minhgt/sturm-flood)
- [Original Zenodo record](https://zenodo.org/records/12748983)

The dataset contains two satellite data sources:

- **Sentinel-1 (S1):** SAR imagery.
- **Sentinel-2 (S2):** Multispectral optical imagery.

Both contain image tiles and corresponding flood masks.

## Repository Contents

- `flood_mapping.ipynb` — Notebook containing dataset exploration, visualizations, metadata inspection, and verification checks.

## Work Performed

### 1. Dataset Exploration

Inspected the dataset directory structure and examined the metadata files for both sensors.

### 2. Sentinel-1 and Sentinel-2 Sample Inspection

Selected sample images and their corresponding masks from the training splits.

| Property | Sentinel-1 | Sentinel-2 |
|---|---|---|
| Image dimensions | 128 × 128 | 128 × 128 |
| Number of bands | 2 | 9 |
| Data type | float32 | float64 |
| CRS | EPSG:32632 | EPSG:32630 |
| NoData value | 0.0 | None |

The notebook also visualizes sample image bands and their corresponding masks.

### 3. Mask Inspection

The inspected sample masks contained the following pixel values:

**Sentinel-1**
- 0: 12,631 pixels
- 2: 3,656 pixels
- 5: 97 pixels

**Sentinel-2**
- 0: 13,675 pixels
- 1: 912 pixels
- 2: 1,797 pixels

The numerical mask values are reported as observed. Their semantic class meanings are not assigned in this exploration.

### 4. Image-Mask Alignment

Checked the dimensions, coordinate reference systems (CRS), and affine transformations of the selected image-mask pairs.

All three checks passed for both Sentinel-1 and Sentinel-2.

### 5. Dataset Split Analysis

Inspected the CSV metadata for the training, validation, and testing splits.

| Sensor | Training | Validation | Testing | Total |
|---|---:|---:|---:|---:|
| Sentinel-1 | 17,282 | 2,160 | 2,160 | 21,602 |
| Sentinel-2 | 2,141 | 267 | 267 | 2,675 |

No missing values were found in the inspected CSV metadata.

### 6. Duplicate Tile Check

Compared tile IDs across the training, validation, and testing splits.

No overlapping tile IDs were found between any pair of splits for either sensor.

### 7. Split Manifest Inspection

Inspected the split manifests for both sensors.

Each manifest contains the following eight columns:

- `sensor`
- `split`
- `tile_id`
- `event_id`
- `image`
- `mask`
- `zip_image`
- `zip_mask`

The manifests contain 21,602 records for Sentinel-1 and 2,675 records for Sentinel-2.

### 8. Image and Mask File Verification

Checked whether the image and mask paths listed in the manifests point to existing files.

| Sensor | Total Records | Existing Images | Existing Masks | Missing Files |
|---|---:|---:|---:|---:|
| Sentinel-1 | 21,602 | 21,602 | 21,602 | 0 |
| Sentinel-2 | 2,675 | 2,675 | 2,675 | 0 |

All referenced image and mask files were successfully located.

## Key Observations

- Both sensors contain separate training, validation, and testing splits.
- The inspected sample images and masks have matching spatial dimensions, CRS, and affine transformations.
- No duplicate tile IDs were found across the dataset splits.
- No missing values were found in the inspected CSV metadata.
- All image and mask paths listed in the split manifests were verified successfully.

## Tools and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Rasterio
- pathlib
- KaggleHub (for dataset
