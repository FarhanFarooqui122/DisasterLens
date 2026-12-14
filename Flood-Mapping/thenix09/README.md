# Flood Mapping

## Objective

To identify and map flood-affected areas using satellite imagery and machine learning.

## Proposed Approach

* Collect satellite images of flood-affected regions.
* Preprocess the images and prepare the dataset.
* Train a U-Net segmentation model to identify flooded areas.
* Evaluate the model using IoU and Dice Score.
* Visualize the predicted flood regions.

## Dataset Source

I plan to use the STURM-Flood dataset specified by the DisasterLens project, which uses Sentinel-1 and Sentinel-2 satellite imagery for flood mapping.

Project reference: https://github.com/opencodeiiita/DisasterLens

## Tools and Technologies

* Python
* Jupyter Notebook
* NumPy
* Matplotlib
* PyTorch

## Contributor

GitHub: thenix09



\## Dataset Exploration



\### Dataset: STURM-Flood



The dataset was downloaded locally and explored using Python and Jupyter Notebook. Representative images were accessed directly from the ZIP archive to avoid unnecessary extraction.



\### Dataset Statistics



| Category | Count |

|---|---:|

| Sentinel-1 images | 21,602 |

| Sentinel-2 images | 2,675 |

| Sentinel-1 flood masks | 21,602 |

| Sentinel-2 flood masks | 2,675 |

| Total matched pairs | 24,277 |

| Total TIFF files | 48,554 |



\### Image Properties



\- Sample image dimensions: 128 × 128 pixels.

\- Sentinel-1: 2 bands, float32.

\- Sentinel-2: 9 bands, float64.

\- Both sample flood masks contain a single band.

\- Mask NoData value: 99.



\### Key Findings



\- Satellite images and their corresponding masks were matched using filenames.

\- Different satellite bands show different levels of contrast.

\- The selected Sentinel-1 mask contains classes 0, 2 and 5.

\- The selected Sentinel-2 mask contains classes 0, 1 and 2.

\- Class 0 occupies 77.09% and 83.47% of the respective sample masks, showing class imbalance in these samples.



\### Libraries Used



\- NumPy

\- Rasterio

\- Matplotlib

\- Zipfile

\- Pathlib



\### How to Run



1\. Download the STURM-Flood dataset from the link provided in the main Flood-Mapping README.

2\. Place archive.zip on your Desktop or update zip\_path in the notebook.

3\. Open flood\_mapping.ipynb in Jupyter Notebook.

4\. Run all cells.



\### Conclusion



The dataset structure, image properties, pixel values and flood masks were explored successfully. Satellite bands and corresponding masks were visualized to understand the data before model development.



No model training was performed, and the dataset is not included in the repository.

