# Food Image Classification with CNN

This project focuses on building a convolutional neural network (CNN) using TensorFlow and Keras to classify images from a subset of the Food-101 dataset. The goal is to provide a lightweight and reproducible pipeline suitable for limited hardware resources.

# Objective

The primary objective is to train a model that can accurately classify food images into multiple categories. This project uses a curated subset of five food classes to ensure efficient training and testing on standard consumer-grade machines.

# Dataset

The Food-101 dataset contains 101 food categories with 1000 images per class. For this project, only five classes are selected with 50 training and 25 testing images per class to reduce training time.

Dataset path:
`/home/the_ascends/Desktop/ML_PRODIGY_5/data/food-101/food-101/images/`

# Features

- Subset of Food-101 with 5 classes
- Preprocessing includes resizing, normalization, and one-hot encoding
- Lightweight CNN architecture built using Keras Sequential API
- Optimized for low-end or older GPU hardware
- Training and validation accuracy plotted over epochs
- Final test accuracy evaluation

# Model Architecture

- Input: RGB image resized to 128x128
- Conv2D → ReLU → MaxPooling
- Conv2D → ReLU → MaxPooling
- Flatten → Dense → Dropout
- Output: Dense with softmax activation

# Dependencies

Ensure the following packages are installed. You can install them via `pip install -r requirements.txt`.

# Usage

1. Clone the repository
2. Prepare the dataset under the specified directory structure
3. Run the main script (`food_classifier.py`) using Jupyter or directly via terminal
4. Training graphs and accuracy metrics will be saved automatically

# Project Structure

- `food_classifier.py`: main training and evaluation script
- `dataset/`: contains organized food images
- `plots/`: stores training curves
- `model.h5`: saved trained model

# Notes

This project is intentionally kept minimal for educational purposeshow model works and also my internship task may not reflect the performance of large-scale food classification systems. For production, consider using deeper architectures or transfer learning.

