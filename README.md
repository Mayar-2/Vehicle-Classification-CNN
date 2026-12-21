# Vehicle Image Classification Using Deep Learning

## Project Overview

A Deep Learning and Computer Vision project designed to classify vehicle images into three categories: Airplane, Ship, and Truck using a custom Convolutional Neural Network (CNN) implemented in PyTorch.

## Key Features

- Image preprocessing and RGB conversion
- Channel-wise standardization
- Custom CNN architecture
- Batch Normalization and Pooling Layers
- Hyperparameter tuning across 27 configurations
- Dropout and regularization analysis
- Convolutional filter optimization experiments
- Activation function comparison (ReLU vs. Tanh)
- Early stopping and overfitting analysis
- Feature map visualization
- Model evaluation and reproducibility

## Dataset

- Training images: 624
- Validation images: 149
- Testing images: 150
- Image dimensions: 32 x 32 x 3
- Classes: Airplane, Ship, Truck

## CNN Architecture

Input Image
→ Conv2D (8 filters) + BatchNorm + ReLU
→ Conv2D (16 filters) + BatchNorm + ReLU
→ Max Pooling
→ Conv2D (32 filters) + BatchNorm + ReLU
→ Average Pooling
→ Flatten
→ Fully Connected (64 neurons)
→ Output Layer (3 classes)

## Optimal Hyperparameters

| Hyperparameter | Value |
|---|---|
| Epochs | 40 |
| Batch Size | 16 |
| Learning Rate | 0.002 |
| Optimizer | Adam |
| Loss Function | Cross-Entropy Loss |

## Optimized Baseline Results

| Metric | Result |
|---|---|
| Training Accuracy | 100% |
| Validation Accuracy | 77.85% |
| Test Accuracy | 77.33% |

The highest observed test accuracy across the architectural experiments was 78.67%.

Model selection was based on validation accuracy, while the test set was used for performance reporting.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pillow
- Google Colab
- GitHub

## How to Run

1. Open CNN_Practice.ipynb.
2. Click Open in Colab.
3. Enable GPU acceleration.
4. Mount Google Drive.
5. Provide the Vehicles dataset and update the dataset paths.
6. Execute the required notebook cells.

The dataset must contain train, dev, and test directories, each containing the three vehicle classes.

## Skills Demonstrated

Deep Learning, Computer Vision, Neural Network Design, Data Preprocessing, Hyperparameter Optimization, Experimental Analysis, and Model Evaluation.

## Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Mayar-2/Vehicle-Classification-CNN/blob/main/CNN_Practice.ipynb)

