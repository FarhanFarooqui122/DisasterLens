# FloodMapper — Subham-531

## Goal
Segment flooded areas in STURM-Flood satellite tiles (Sentinel-1 SAR + Sentinel-2 optical) with water masks.

## Dataset
STURM-Flood — Kaggle: https://www.kaggle.com/datasets/rogeriobf/sturm-flood
Original: https://zenodo.org/records/12748983
No dataset files are committed to this repo.

## Planned approach
1. EDA: tile/mask shapes, band ranges, water-pixel class balance, sample visualisations.
2. Preprocessing: Sentinel-1 to dB + clipping, per-band normalisation fit on train only; Sentinel-2 NDWI/MNDWI channels.
3. Split by flood event/region before augmentation to avoid leakage.
4. Baselines: Otsu on VV, NDWI > 0.
5. Model: U-Net segmentation, BCE + Dice loss, flips/rotations augmentation.
6. Evaluation: IoU, F1, precision, recall for water class; failure-case plots.

## How to run
Open `flood_mapping.ipynb`, download STURM-Flood from links above, set the data path in the notebook, run cells top to bottom. Seed fixed to 42.

## Files
- `flood_mapping.ipynb` — starter EDA notebook
- `README.md` — this approach note
