# FloodMapper contributor workspace

## Dataset

Use the [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping) linked by FloodMapper. See the [original Zenodo record](https://zenodo.org/records/12748983) for dataset details and usage terms. Keep imagery, labels, model weights, and generated outputs outside the repository.

## Approach

1. Pair image tiles with their masks using the dataset's identifiers. Check dimensions, georeferencing and label encoding before converting the masks to binary arrays.
2. Hold out complete source scenes or regions for validation. Neighboring or overlapping tiles should stay in the same split.
3. Compare a simple water-index baseline, where compatible bands are available, with a supervised segmentation baseline. Inspect false positives around permanent water and shadows.
4. Report flooded-class intersection over union and Dice alongside the count of valid evaluated pixels. Preserve the source georeferencing when exporting prediction maps.

Open the notebook and run its cells with a Python 3 kernel. The starter exercises the mask metrics with synthetic examples only. It defines both-empty scores as 1 and skips examples with no valid pixels.
