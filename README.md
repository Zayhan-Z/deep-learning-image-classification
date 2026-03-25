# Deep Learning Image Classification (Cats vs Dogs)

## Overview
This project implements deep learning models for binary image classification using Python and TensorFlow/Keras.

The aim was to classify images of cats and dogs and compare the performance of:
- a custom Convolutional Neural Network (CNN)
- VGG16 transfer learning
- MobileNetV2 transfer learning

## Dataset
The dataset was split into:
- training set
- validation set
- test set

Images were resized to 160 x 160 and processed using image generators.

## Methods Used
- Image preprocessing and rescaling
- Data augmentation
- Custom CNN built from scratch
- Transfer learning with VGG16
- Transfer learning with MobileNetV2
- Early stopping
- Batch normalisation
- Dropout regularisation

## Results
- Custom CNN test accuracy: 73.3%
- VGG16 test accuracy: 90.7%

This showed a clear improvement when using transfer learning compared with a CNN built from scratch.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## Key Learning Outcomes
- Building and training CNN models
- Applying feature extraction with pretrained models
- Using regularisation to reduce overfitting
- Comparing model performance using validation and test data

## How to Run
1. Open the notebook in Google Colab
2. Mount Google Drive
3. Load the dataset
4. Run the notebook cells in order
