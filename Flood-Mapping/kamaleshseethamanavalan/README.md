# FloodMapper - kamaleshseethamanavalan

## My Approach

1. **Load & Prepare Images:** Load satellite images and binary flood masks, check image dimensions, and normalise pixel values.
2. **Convert to Tabular Features from Pixels:** Flatten the image pixels into feature rows (using color/band intensities) with their mask labels (`0` = dry, `1` = flooded).
3. **Train a Baseline Classifier:** Train a pixel classifier using `scikit-learn` (Logistic Regression and Random Forest) to classify each pixel as flood or non-flood.
4. **Evaluate & Visualise:** Calculate accuracy and F1-score on validation images. Then reshape the predicted pixel labels back to 2D mask to compare side-by-side with ground truth.

## Dataset Sources

- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source:** [Zenodo - Flood Dataset](https://zenodo.org/records/12748983)