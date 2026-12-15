# FloodMapper — Individual Contributor Workspace

## Overview

This folder is my individual workspace for the FloodMapper project. The notebook provides a starting point for understanding the dataset structure and preparing a reproducible flood-mapping exploration workflow.

## Dataset sources

- [Satellite Imagery Dataset for Flood Mapping — Kaggle](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- [STURM-Flood dataset — Zenodo](https://zenodo.org/records/12748983)

Please check the dataset pages for download instructions, citation details, and current license terms.

## Planned approach

1. Download a dataset from one of the documented sources and keep it outside this repository.
2. Inspect the extracted folder structure and identify image and corresponding mask/label files.
3. Check image formats, dimensions, and available channels.
4. Visualize representative samples to understand the imagery and labels.
5. Document observations and any preprocessing decisions before attempting later modelling work.

The notebook currently provides reusable starter code for locating common image files and displaying sample images. It does not assume a fixed dataset layout or claim results that have not been measured.

## Run the notebook

1. Install Python 3 and Jupyter Notebook, or use the Jupyter extension in VS Code.
2. Install dependencies:

   `pip install pillow matplotlib`

3. Open `flood_mapping_exploration.ipynb`.
4. Set `DATA_ROOT` to the folder containing your locally extracted dataset.
5. Run the cells from top to bottom.

## Repository data policy

- Do not commit downloaded datasets, large generated files, or model weights.
- Keep dataset files on your local machine.
- Add only source code, notebooks, and concise documentation to this contributor folder.
