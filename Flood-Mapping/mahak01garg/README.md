# FloodMapper Workspace — mahak01garg

Individual contributor workspace for DisasterLens — FloodMapper, focused on satellite-based flood detection and mapping.

## Dataset Source

This workspace will use the STURM-Flood dataset, which contains Sentinel-1 SAR imagery, Sentinel-2 optical imagery, and reference flood masks.

- **Original Dataset:** [STURM-Flood on Zenodo](https://zenodo.org/records/12748983)
- **Official Repository:** [STURM-WEO/STURM-Flood](https://github.com/STURM-WEO/STURM-Flood)
- **Reference Paper:** Notarangelo et al. (2025), *STURM-Flood: a curated dataset for deep learning-based flood extent mapping leveraging Sentinel-1 and Sentinel-2 imagery.*

Raw dataset files and model weights will remain local and will not be committed to GitHub.

## Planned Approach

1. **Preprocessing:** Load satellite imagery and reference masks, inspect invalid values, and prepare the data.
2. **Exploratory Data Analysis:** Examine image dimensions, bands, pixel distributions, and sample flood masks.
3. **Baseline Model:** Explore a Random Forest classifier as an initial approach to flood mapping.
4. **Evaluation:** Study Precision, Recall, F1-score, and Intersection over Union (IoU).
5. **Visualization:** Compare satellite imagery, reference masks, and predicted flood maps.

## Workspace Structure

```text
Flood-Mapping/mahak01garg/
├── flood_mapping.ipynb
└── README.md
