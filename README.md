# Crop Image Classification

Unsupervised analysis of Sentinel-2 satellite imagery to group crop regions.

## Approach
The images are preprocessed with bilateral filtering and CLAHE, checked with Canny and Sobel edge detection, and clustered with K-means on colour features.

## Tools
Python, OpenCV, Scikit-learn, Google Colab
