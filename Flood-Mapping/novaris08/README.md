# FloodMapper – Flood Mapping Workspace

## 1. Introduction

This workspace is created as part of the FloodMapper project under DisasterLens.

The objective is to explore satellite imagery and develop techniques for detecting and mapping flood-affected regions using remote sensing and machine learning.

## 2. Proposed Approach

My proposed approach consists of the following steps:

### Step 1: Dataset Collection and Exploration
- Explore publicly available flood-related satellite imagery.
- Understand the structure, metadata, and annotations of the dataset.
- Identify satellite images and their corresponding flood masks.

### Step 2: Data Preprocessing
- Load and inspect satellite images.
- Handle missing or invalid pixel values.
- Normalize image bands where required.
- Prepare input images and corresponding segmentation masks.

### Step 3: Exploratory Data Analysis
- Visualize satellite images.
- Examine flood and non-flood regions.
- Analyze the distribution of flood-affected pixels.
- Compare satellite imagery with ground-truth masks.

### Step 4: Flood Detection and Segmentation
Initially, I plan to experiment with the following approaches:

- Random Forest for baseline flood classification.
- Support Vector Machine (SVM) for pixel-level classification.
- U-Net for semantic segmentation of flood-affected regions.

### Step 5: Model Evaluation
The models will be evaluated using the following metrics:

- Precision
- Recall
- F1-score
- Intersection over Union (IoU)

### Step 6: Visualization
Visualize the original satellite images, ground-truth flood masks, and predicted flood regions to understand the performance of the models.

## 3. Dataset Source

The initial dataset exploration will focus on the **STURM-Flood Dataset**.

- Dataset: https://doi.org/10.5281/zenodo.12748983
- GitHub Repository: https://github.com/STURM-WEO/STURM-Flood
- Satellite Data: Sentinel-1 and Sentinel-2
- Ground Truth: Flood extent annotations and reference masks.

The dataset will be downloaded separately for experimentation. Large datasets and trained model weights will not be uploaded to this repository.

## 4. Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Rasterio
- Scikit-learn
- TensorFlow / Keras

## 5. Expected Outcome

The expected outcome is to develop an experimental workflow for identifying flood-affected regions from satellite imagery and visualizing the resulting flood extent maps.

## 6. Current Status

Initial contributor workspace setup. Dataset exploration, preprocessing, model development, and evaluation will be added progressively.

---

# STURM-Flood Dataset Exploration

## 1. Objective

Explore the STURM-Flood dataset to understand its directory structure, satellite imagery, flood masks, geospatial metadata, and pixel-value distributions.

No model training or prediction was performed. This contribution focuses on dataset acquisition and exploratory analysis.

## 2. Dataset Source

- **Dataset:** [STURM-Flood](https://doi.org/10.5281/zenodo.12748983)
- **Repository:** [STURM-WEO/STURM-Flood](https://github.com/STURM-WEO/STURM-Flood)
- **Research Paper:** [STURM-Flood: A curated dataset for deep learning-based flood extent mapping](https://doi.org/10.1080/20964471.2025.2458714)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The dataset contains Sentinel-1 and Sentinel-2 satellite imagery with corresponding water masks, covering 60 flood events.

## 3. Dataset Structure

The extracted dataset contains the following directories:

```text
Dataset/
├── Sentinel1/
│   ├── Floodmaps/
│   └── S1/
└── Sentinel2/
    ├── Floodmaps/
    └── S2/
```

- `Sentinel1/S1`: Sentinel-1 satellite imagery.
- `Sentinel1/Floodmaps`: Corresponding Sentinel-1 flood masks.
- `Sentinel2/S2`: Sentinel-2 satellite imagery.
- `Sentinel2/Floodmaps`: Corresponding Sentinel-2 flood masks.

A total of **48,554 TIFF files** were found during recursive file discovery.

## 4. Sample Metadata Exploration

One representative TIFF file from each directory was inspected using Rasterio.

| Category | Dimensions | Bands | Data Type | CRS |
|---|---:|---:|---|---|
| Sentinel1/S1 | 128 × 128 | 2 | float32 | EPSG:32632 |
| Sentinel1/Floodmaps | 128 × 128 | 1 | uint8 | EPSG:32632 |
| Sentinel2/S2 | 128 × 128 | 9 | float64 | EPSG:32630 |
| Sentinel2/Floodmaps | 128 × 128 | 1 | int32 | EPSG:32630 |

The inspected image and mask filenames correspond within each sensor's directory pair.

## 5. Flood Mask Analysis

The following unique pixel values and counts were observed in the representative samples.

### Sentinel-1 Flood Mask

| Pixel Value | Pixel Count |
|---:|---:|
| 0 | 12,631 |
| 2 | 3,656 |
| 5 | 97 |

### Sentinel-2 Flood Mask

| Pixel Value | Pixel Count |
|---:|---:|
| 0 | 13,675 |
| 1 | 912 |
| 2 | 1,797 |

The samples contain multiple mask classes rather than a simple binary representation.

The class definitions are documented in the original STURM-Flood research paper. Not all classes occur in every sample.

## 6. Visual Exploration

The notebook includes visualizations of:

- Sentinel-1 Band 1 and Band 2.
- Sentinel-1 flood mask.
- Sentinel-2 individual spectral bands.
- Sentinel-2 flood mask.

These visualizations help inspect the satellite imagery and understand how the associated masks represent different geographic features.

## 7. Key Observations

1. The dataset contains two types of satellite imagery: Sentinel-1 and Sentinel-2.
2. Sentinel-1 sample imagery contains 2 bands, while Sentinel-2 sample imagery contains 9 bands.
3. Each inspected sample has dimensions of 128 × 128 pixels.
4. The flood masks contain multiple pixel classes.
5. The imagery and corresponding masks are stored in GeoTIFF format with coordinate reference system information.
6. Rasterio and NumPy are useful for reading and analyzing the geospatial data.

## 8. Tools and Libraries

- Python
- Jupyter Notebook
- Rasterio
- NumPy
- Matplotlib
- pathlib
- os

## 9. Deliverables

- `STURM_Flood_Exploration.ipynb` — notebook containing dataset inspection, metadata analysis, pixel-value analysis, and visualizations.
- `README.md` — documentation of the dataset structure and exploration findings.

**Note:** The original dataset files are not included in this repository because of their large size. They can be downloaded from the official Zenodo source.

**Contributor:** novaris08  
**Project:** DisasterLens – FloodMapper
