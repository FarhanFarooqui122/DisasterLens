# FloodMapper

Flood extent mapping for **DisasterLens**, using satellite tiles and water masks.

## What this does

Starter workspace for the first FloodMapper experiments: load a GeoTIFF tile and its flood mask, then print basic stats. Built to grow into classification and segmentation models (Random Forest, U-Net) on [STURM-Flood](https://doi.org/10.5281/zenodo.12748983).

## Quick start

```bash
pip install numpy rasterio
# place matching tile/mask pairs in data/images and data/masks
python starter.py
```

## Layout

```text
FloodMapper/
├── README.md
├── starter.py
└── data/
    ├── images/   # Sentinel-1 or Sentinel-2 tiles (.tif)
    └── masks/    # binary water masks (.tif)
```

## Data

Use [STURM-Flood](https://zenodo.org/records/12748983) (CC BY 4.0) or any 128×128 flood tile + mask pair. Cite the dataset if you publish results.

## Contributing

Keep notebooks and experiments under your contributor folder. Document runs, metrics, and assumptions so others can reproduce them.

**One disaster at a time. One model at a time.**
