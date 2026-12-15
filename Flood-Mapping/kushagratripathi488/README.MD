
# FloodMapper

## Objective
FloodMapper aims to identify and segment flooded regions from satellite imagery using machine learning and image-processing techniques.

## Dataset
This project uses the **STURM-Flood dataset**, which contains satellite imagery and flood-related reference data.

- Dataset: https://doi.org/10.5281/zenodo.12748983

## Proposed Workflow
1. Explore the dataset and understand its image and mask structure.
2. Visualize satellite images and their corresponding flood masks.
3. Preprocess the imagery for analysis.
4. Explore flood segmentation using Random Forest, SVM and U-Net.
5. Evaluate segmentation results using metrics such as Precision, Recall, F1-score and IoU.

## Tools
- Python
- Jupyter Notebook
- NumPy
- Matplotlib
- OpenCV
- Scikit-learn
- TensorFlow or PyTorch

## Workspace Structure

```text
kushagratripathi488-stack/
├── README.md
└── flood_mapping.ipynb
```

## References
- STURM-Flood Dataset: https://doi.org/10.5281/zenodo.12748983
- Sentinel-1 and Sentinel-2 satellite imagery documentation
