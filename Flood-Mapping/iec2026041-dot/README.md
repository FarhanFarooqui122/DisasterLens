# FloodMapper – Individual Contributor Workspace

## Contributor
- **GitHub Username:** iec2026041-dot

## Project Overview
This workspace is dedicated to exploring and developing a basic implementation of FloodMapper, a project focused on flood mapping using satellite imagery.

The initial work focuses on understanding water indices and experimenting with basic water detection techniques.

## Dataset Sources

The following datasets are identified as potential sources for this project:

1. **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
2. **Zenodo:** [Flood Dataset](https://zenodo.org/records/12748983)

**Current status:** The actual datasets have not yet been downloaded or inspected. Dataset structure, available bands, labels, metadata, licensing, and usage conditions still need to be verified.

## Current Implementation

The notebook `flood_mapping.ipynb` currently contains:

- Python library imports and basic setup.
- Satellite band normalization demonstration.
- NDWI (Normalized Difference Water Index) calculation.
- MNDWI (Modified Normalized Difference Water Index) calculation.
- Synthetic satellite-like data generation.
- Basic threshold-based water detection.
- Visualization of synthetic bands, indices, and detected water regions.
- IoU calculation using an artificially generated reference mask.

## Important Note About Experiments

All experiments currently performed in the notebook use **synthetic data** generated for demonstration purposes.

No real satellite dataset has been processed, and no real-world flood detection performance has been evaluated.

The threshold-based method is a basic demonstration and is not a complete flood mapping solution.

## Future Work

- Download and inspect the actual dataset.
- Understand its image format, spectral bands, labels, and metadata.
- Preprocess the real satellite imagery.
- Develop and evaluate a baseline flood detection approach.
- Compare predictions with available ground-truth labels.
- Document evaluation results, limitations, and possible improvements.

## Current Status

<badge>Exploratory stage</badge>

The individual workspace and initial synthetic experiments have been created. Real dataset integration and model development are pending.