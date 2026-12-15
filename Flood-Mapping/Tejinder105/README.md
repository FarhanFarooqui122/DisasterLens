# Flood Mapping Approach

## Planned approach

I plan to explore flood detection from satellite imagery using the following workflow:

1. Inspect the image classes and check for class imbalance.
2. Preprocess and normalize the imagery, then create reproducible training and validation splits.
3. Establish a baseline image-classification model for flooded versus non-flooded scenes.
4. Evaluate the model with accuracy, precision, recall, F1 score, and a confusion matrix.
5. Visualize representative predictions and investigate how the approach could be extended to pixel-level flood segmentation.

## Dataset source

The experiments will use the [Satellite Imagery Dataset for Flood Mapping on Kaggle](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping), whose original dataset is available on [Zenodo](https://zenodo.org/records/12748983).

Large datasets and model weights will not be committed to this repository.
