# Explainable Skin Lesion Classification using CNN and Transfer Learning

**Author: Md Abdullah Al Noman**

## Project Overview

This project focuses on **skin lesion classification using deep learning** with an emphasis on **model interpretability**. A custom Convolutional Neural Network (CNN) is developed as a baseline model and compared with a **transfer learning model (EfficientNet-B0)**.

The system classifies dermoscopic images into **7 skin lesion categories** and uses **Explainable AI (Grad-CAM)** to visualize model decisions.

---

## Objectives

- Build a CNN-based skin lesion classification model
- Apply transfer learning using EfficientNet-B0
- Handle class imbalance in medical image dataset
- Evaluate model performance using standard metrics
- Provide explainability using Grad-CAM visualizations
- Compare CNN vs Transfer Learning performance

---

## Dataset Information

**Dataset Name:** HAM10000 (Human Against Machine with 10000 training images)

**Source:**  
https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

### Dataset Details:

- Total images: ~10,015 dermoscopic images
- Number of classes: 7

### Classes:

- akiec → Actinic Keratoses
- bcc → Basal Cell Carcinoma
- bkl → Benign Keratosis
- df → Dermatofibroma
- mel → Melanoma
- nv → Melanocytic Nevi
- vasc → Vascular Lesions

---

## Methodology

### 1. Data Preprocessing

- Image resizing to 224×224
- Normalization using ImageNet statistics
- Label encoding
- Stratified train/validation/test split

### 2. Data Augmentation

- Horizontal and vertical flipping
- Random rotation
- General augmentation to reduce overfitting

### 3. Models Used

#### Custom CNN

- 4 convolutional blocks
- Batch normalization
- Max pooling
- Fully connected classifier

#### Transfer Learning Model

- EfficientNet-B0 pretrained on ImageNet
- Fine-tuned on HAM10000 dataset

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

---

## Expected Outputs

The project generates the following visual outputs:

- Training vs Validation Accuracy Curve
- Training vs Validation Loss Curve
- Confusion Matrix
- Classification Report
- Grad-CAM Heatmaps (Explainability)
- Model Comparison Table (CNN vs EfficientNet)

---

## Explainability (Grad-CAM)

Grad-CAM is used to highlight **important regions in skin lesion images** that influenced the model’s prediction. This helps improve trust in medical AI systems.

---

## ▶How to Run the Code

This project is implemented in a single Jupyter Notebook (`notebook.ipynb`) and is designed to run on **Kaggle Notebook** due to GPU requirements.

---

### 1. Open the Notebook

Open the file:

- skin-lesion-classification.ipynb
