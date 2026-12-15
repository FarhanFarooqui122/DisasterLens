# FloodMapper workspace: VyomVyas4765

**Contributor:** Vyom Vyas ([VyomVyas4765](https://github.com/VyomVyas4765))

This is my workspace for the FloodMapper module of DisasterLens. For now it holds my plan and a
starter notebook. I haven't downloaded the data or trained any model yet, so there are no results
here.

## Dataset source

I'm going to use the **STURM-Flood** dataset, the one linked in the [module README](../README.md):

- **Original source (Zenodo):** https://zenodo.org/records/12748983
- **Kaggle copy:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)

According to the Zenodo record, it has 21,602 Sentinel-1 tiles and 2,675 Sentinel-2 tiles, each
128 x 128 pixels at 10 m resolution, with water masks for 60 flood events around the world. The
ground truth comes from the Copernicus Emergency Management Service, and the data is released under
CC BY 4.0.

The download (`Dataset.zip`) is about 4 GB, so I'll keep it on my machine outside this repo. No data
or model weights will be committed.

## Approach

### 1. Get to know the data
- Load a few Sentinel-1 and Sentinel-2 tiles with their masks and plot them side by side.
- Check which bands each tile has, their value ranges, and any nodata pixels.
- Count water vs. non-water pixels per tile and per event. I expect far fewer water pixels, so
  class imbalance will matter later.
- Check whether the masks mark only flood water or permanent water (rivers, lakes) as well.

### 2. Split without leakage
Tiles from the same flood event come from the same area and date, so they look alike. If I split
tiles at random, the test set would hold near-copies of training tiles and the scores would look
better than they really are. So I'll split train / validation / test **by flood event**, keeping
every event in exactly one split (scikit-learn's `GroupShuffleSplit` with the event as the group).
Normalisation statistics will be computed on the training tiles only.

### 3. Preprocessing
- Sentinel-1: convert backscatter to dB if it isn't already, clip extreme values and standardise
  each band.
- Sentinel-2: add NDWI, `(Green - NIR) / (Green + NIR)`, as an extra feature since it highlights
  water.

### 4. Baselines: Random Forest and SVM
- Treat each pixel as a sample, with its band values (and NDWI for Sentinel-2) as features.
- Train a Random Forest and an SVM with scikit-learn. There are far too many pixels for an SVM, so
  I'll train both on a balanced random sample of pixels from the training events.
- These give me a reference score that the U-Net has to beat.

### 5. U-Net
- Train a small U-Net on the 128 x 128 tiles, starting with Sentinel-1, since there are many more
  Sentinel-1 tiles and radar sees through clouds.
- Use Binary Cross-Entropy + Dice loss for the class imbalance, and flips and 90 degree rotations
  for augmentation.
- If time allows, try Sentinel-1 and Sentinel-2 together where both are available.

### 6. Evaluation
- Report IoU, F1, precision and recall for the water class on the held-out test events. I won't
  rely on plain pixel accuracy, because a model that predicts "no water" everywhere would already
  score high.
- Compare all models on the same test events.
- Plot the image, ground-truth mask and prediction together, and look at where each model goes
  wrong.

## Files

- `flood_mapping.ipynb`: the plan in short, a setup cell (imports and dataset path), and small
  helpers for the event-wise split and the metrics.
- `README.md`: this file.
