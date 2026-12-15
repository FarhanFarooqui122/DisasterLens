# FloodMapper Workspace: iampranshusethi

My workspace for **DisasterLens: FloodMapper**, detecting flood water in satellite images.

## Dataset Source

**STURM-Flood**: Sentinel-1 (SAR) and Sentinel-2 (optical) image tiles with flood-water masks from Copernicus EMS activations.

- Zenodo: https://zenodo.org/records/12748983
- Kaggle mirror: https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping

The data stays on my machine. Nothing from the dataset or any model weights is committed here.

## Approach I Intend to Follow

1. **Understand the data.** Check how the tiles are organised, how many Sentinel-1 and Sentinel-2 tiles there are, their size, band count, data type and value ranges, and what values the masks use.
2. **Look at it.** Plot a few image and mask pairs side by side: Sentinel-1 VV/VH as greyscale, Sentinel-2 as an RGB composite, mask as an overlay.
3. **Check class balance.** Measure what share of pixels are flood vs. non-flood, because flood pixels are usually the minority and that affects both training and evaluation.
4. **Simple features first.** Water indices such as NDWI from the Sentinel-2 green and NIR bands, and low SAR backscatter for Sentinel-1, as a baseline signal before any model.
5. **Baseline model.** A pixel-wise Random Forest on band values and indices, then a U-Net style segmentation model to compare against.
6. **Evaluate fairly.** Split by tile, not by pixel, so neighbouring pixels from one image don't leak between train and test. Report IoU and F1 for the flood class rather than plain accuracy.

## Files

- `flood_mapper_workspace.ipynb`: starting notebook that points at the local dataset folder, lists what is there, and reads one sample tile.
