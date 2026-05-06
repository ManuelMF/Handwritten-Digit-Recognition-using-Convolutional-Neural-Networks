# Handwritten-Digit-Recognition-using-Convolutional-Neural-Networks

This project implements a Convolutional Neural Network to classify handwritten digits from the MNIST dataset. The focus is on comparing a baseline CNN architecture against a deeper model to evaluate performance improvements in feature extraction and classification accuracy.

# Dataset
The MNIST dataset consists of 70,000 grayscale images of handwritten digits (0-9) in a 28x28 pixel format.

Training set: 60,000 images.

Test set: 10,000 images.

# Model Evolution
I developed two distinct architectures to analyze the impact of depth in spatial feature learning:

# 1. Baseline CNN
Convolutional Layer: 32 filters (3x3 kernel).

Pooling: MaxPooling (2x2).

Dense Layer: 100 units (ReLU).

Output: Softmax (10 classes).

# 2. Deep CNN (Optimized)
Layer 1: 32 filters for basic pattern recognition + MaxPooling.

Layer 2: 64 filters to capture complex pattern combinations + MaxPooling.

Dense Layer: 100 units (ReLU).

Regularization: Implementation of EarlyStopping (monitoring validation loss) to prevent overfitting and ensure the model restores the best weights.

# Technical Stack
Framework: TensorFlow / Keras

Preprocessing: Grayscale normalization and input reshaping.

Optimization: Adam optimizer and Sparse Categorical Crossentropy loss.

# Results
The integration of a second convolutional layer and dynamic callbacks resulted in a significant increase in validation accuracy and better generalization on the test set.
