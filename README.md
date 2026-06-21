# CIFAR-10 Image Classification: ANN vs. CNN 🖼️🤖

[![Deep Learning](https://img.shields.io/badge/Model-ANN%20vs%20CNN-orange.svg)](#)
[![Dataset](https://img.shields.io/badge/Dataset-CIFAR--10-blue.svg)](#)
[![Framework](https://img.shields.io/badge/Framework-TensorFlow%20%2F%20Keras-brightgreen.svg)](#)

Welcome to the **CIFAR-10 Image Classification** project repository. This project implements, evaluates, and compares three distinct neural network architectures (Baseline ANN, Original CNN, and an Improved/Regularized CNN) for classifying images from the CIFAR-10 dataset.

---

## 📂 Repository Structure

```
image_classification_cnn/
├── docs/
│   └── Tutorial_3_updated.pdf                  # Complete project report and documentation
├── notebooks/
│   └── image_classification_cnn.ipynb          # Jupyter Notebook containing python source code
├── images/                                     # Exported diagrams and model evaluation plots
│   ├── cifar10_sample_images.png
│   ├── baseline_ann_confusion_matrix.png
│   ├── training_curves_comparison.png
│   ├── confusion_matrix_comparison.png
│   └── model_accuracy_loss_comparison.png
└── README.md                                   # Project guide and visual showcase (This file)
```

---

## 📖 Project Overview

Image classification is a foundational task in computer vision. In this project, we train classifiers on the **CIFAR-10 dataset**, which contains 60,000 32x32 color images distributed across 10 classes (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck).

We compare the effectiveness of spatial-agnostic models (ANN) with spatial-aware models (CNN), diagnosing overfitting issues and introducing regularization to achieve high generalization accuracy.

### CIFAR-10 Dataset Sample
Below is a sample of images representing each of the 10 classes in the dataset:

![CIFAR-10 Sample Images](images/cifar10_sample_images.png)

---

## 👥 Project Team & Course Details

Developed for the **Tutorial AI Algorithm (SECP3843-01)** course under the guidance of **Dr. Aryati Binti Bakri** at Universiti Teknologi Malaysia (UTM).

### Group Members
1. **Pravinraj A/L Sivabathi** (Matric: `A23CS0171`)
2. **Dheshieghan A/L Saravana Moorthy** (Matric: `A23CS0072`)

---

## 🏗️ Model Architectures

### 1. Baseline ANN (Artificial Neural Network)
* **Design**: Flattens the 32x32x3 image pixels into a single 3072-dimensional vector, followed by two Dense layers (3000 and 1000 hidden units) and a Softmax output layer.
* **Limitations**: Completely ignores spatial relationships (locality and local features), leading to poor performance and high parameter size.
* **Accuracy**: **~43.99%**

### 2. Original CNN (Convolutional Neural Network)
* **Design**: Uses two convolutional layers (32 and 64 filters) with ReLU activation, followed by MaxPooling layers, a Flatten layer, a small Dense head (64 neurons), and a Softmax classifier.
* **Limitations**: Lacks regularization, resulting in severe **overfitting** (training accuracy rises to ~80% while validation accuracy stagnates at ~68%).
* **Accuracy**: **~68.58%**

### 3. Improved CNN (Regularized & Deeper CNN)
* **Design**: Introduces three convolutional blocks with consecutive `Conv2D` layers (padding='same') to capture deeper abstract features.
* **Regularization**: Applies **Batch Normalization** after each convolutional layer to stabilize gradients and **Dropout** layers (0.3–0.4 rate) to prevent overfitting.
* **Data Augmentation**: Employs an `ImageDataGenerator` to perform random horizontal flips, zooms (±10%), rotations (±10°), and shifts during training.
* **Classifier Head**: Expanded to a Dense layer of 256 neurons.
* **Accuracy**: **~80.83%**

---

## 📈 Performance & Evaluation Comparison

### 1. Accuracy and Loss Comparison
The transition from a basic ANN to a spatial-aware CNN, and subsequently applying regularization/augmentation, yields clear performance improvements:

![Model Accuracy and Loss Comparison Bar Chart](images/model_accuracy_loss_comparison.png)

### 2. Training and Validation Curves
* **ANN / Original CNN**: Widening gaps between training and validation metrics indicated severe overfitting.
* **Improved CNN**: The training and validation curves track closely together throughout the epochs, indicating that the model successfully learned generalizable features.

![Training Curves Comparison](images/training_curves_comparison.png)

### 3. Confusion Matrix Performance
* The baseline ANN confusion matrix displays high confusion rates, especially among similar animal classes (e.g., cat vs. dog) and vehicle classes (e.g., automobile vs. truck).
* The Improved CNN confusion matrix shows clean, high-intensity diagonals with minimal off-diagonal misclassifications:

| Baseline ANN Confusion Matrix | CNN vs. Improved CNN Confusion Matrix |
|:---:|:---:|
| ![ANN Confusion Matrix](images/baseline_ann_confusion_matrix.png) | ![Confusion Matrix Comparison](images/confusion_matrix_comparison.png) |

---

## 🛠️ Summary of Implementation Steps (Python)

All code is fully documented in the Jupyter Notebook: [`notebooks/image_classification_cnn.ipynb`](file:///c:/Users/USER/.gemini/antigravity/scratch/image_classification_cnn/notebooks/image_classification_cnn.ipynb).

1. **Preprocessing**: Normalizes pixel integers in `[0, 255]` to floats in `[0.0, 1.0]` by dividing by `255.0` to speed up gradient descent convergence.
2. **Baseline Training**: Builds and trains the fully connected ANN using SGD optimizer over 5 epochs.
3. **CNN Development**: Builds and trains the baseline CNN using the Adam optimizer over 10 epochs.
4. **Enhancements**: Implements data augmentation hooks, inserts BatchNormalization and Dropout layers, and fits the model using the augmented flow over 20 epochs.
5. **Model Evaluation**: Generates metrics via `classification_report` and plots confusion heatmaps using `seaborn`.


---

## 💭 Course Reflection
Building this CNN image classifier helped bridge the gap between theoretical deep learning and practical model deployment. Working with TensorFlow and tuning hyperparameters taught me the importance of data augmentation and early stopping to prevent overfitting.
