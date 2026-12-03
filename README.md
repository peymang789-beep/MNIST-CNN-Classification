# MNIST Handwritten Digit Classification using CNN

A deep learning project for classifying handwritten digits (0–9) using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

## Project Overview

The goal of this project is to recognize handwritten digits from grayscale images using a CNN architecture.

The project starts with a Fully Connected Neural Network as a baseline model and then builds a CNN to compare their performance and understand the advantages of convolutional layers in image classification.

## Dataset

- **Dataset:** MNIST
- **Training images:** 60,000
- **Test images:** 10,000
- **Image size:** 28 × 28 pixels
- **Color channels:** 1 (Grayscale)
- **Classes:** 10 (digits 0–9)

## Technologies & Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn

## CNN Architecture

The CNN model consists of:

1. Conv2D (32 filters, 3×3 kernel, ReLU)
2. MaxPooling2D (2×2)
3. Conv2D (64 filters, 3×3 kernel, ReLU)
4. MaxPooling2D (2×2)
5. Flatten
6. Dense (128 neurons, ReLU)
7. Dropout (0.3)
8. Dense (10 neurons, Softmax)

## Model Training

- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Batch Size:** 32
- **Epochs:** 5
- **Validation Split:** 10%

## Results

The CNN achieved approximately **99.04% test accuracy**.

The model was also evaluated using:
- Confusion Matrix
- Classification Report
- Misclassified Image Visualization

The CNN outperformed the Fully Connected baseline in validation accuracy and showed better generalization during training.

## Project Structure

```text
MNIST-CNN-Classification/
│
├── MNIST_CNN_Classification.ipynb
└── README.md
```

## Key Learnings

Through this project, I explored:

- Image preprocessing and normalization
- The fundamentals of convolutional neural networks
- Convolution filters and feature maps
- Pooling operations
- Model training and validation
- Overfitting and generalization
- Model evaluation and error analysis

## Future Improvements

- Experimenting with different CNN architectures
- Hyperparameter tuning
- Applying data augmentation
- Exploring the CIFAR-10 dataset

---
## Visual Results

### Training Performance of baseline
![Training History 1](loss_accuracy_baseline.png)

### training performance if cnn
![Training History 2](loss_accuracy_cnn.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Misclassified Images
![Misclassified Images](misclassified_images.png)
**Author:** [peyman]
