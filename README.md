# Crop Image Classification

Unsupervised classification of Sentinel-2 satellite imagery to group crop regions using image processing and K-Means clustering.

## Overview

This project analyses satellite crop images using digital image-processing techniques. The images are enhanced, edges are detected, and colour-based features are clustered to identify different crop regions.

## Approach

The images were processed using bilateral filtering and CLAHE enhancement. Canny and Sobel edge detection were then applied to extract structural information. Finally, K-Means clustering was used on colour features to group similar crop regions.

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Workflow

1. Load the satellite crop images.
2. Apply image preprocessing.
3. Enhance contrast using CLAHE.
4. Detect edges using Canny and Sobel operators.
5. Extract colour-based features.
6. Apply K-Means clustering.
7. Visualise the classification results.

## Dataset

The project uses Sentinel-2 satellite crop imagery.

The required image files must be uploaded to Google Colab before running the notebook.

## Results

The project generates:

- Original satellite image
- Preprocessed image
- CLAHE-enhanced image
- Canny edge-detected image
- Sobel edge-detected image
- K-Means clustered image
- Final visual comparison

## How to Run

1. Open the notebook in Google Colab.
2. Upload the required `.tif` image files.
3. Run the notebook cells sequentially.
4. View the generated preprocessing and clustering results.

## Repository Structure

```text
crop-image-classification/
│
├── maulshree_dip.ipynb
├── README.md
└── outputs/
