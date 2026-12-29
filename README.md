# Fundus-Image-Classification-Cnn-Transfer-Learning
Implementation and evaluation of CNN and transfer learning models for four-class fundus image classification.

This repository contains the source code and documentation for a research study evaluating the performance of *Convolutional Neural Networks* (CNNs) and *Transfer Learning* approaches for fundus image classification.

## Research Overview

This study aims to compare the performance of four models in classifying fundus images into four categories:

1. Cataract
2. Diabetic Retinopathy
3. Glaucoma
4. Normal

The models implemented in this study are:

- CNN Scratch
- VGG16
- ResNet50
- EfficientNetB0

The study also includes additional experiments involving Contrast Limited Adaptive Histogram Equalization (CLAHE), model performance evaluation, classification error analysis, and Grad-CAM visualization.

## Dataset

The dataset used in this study is [Eye Diseases Classification](https://www.kaggle.com/datasets/gunavenkatdoddi/eye-diseases-classification), obtained from Kaggle.

The dataset consists of fundus images categorized into four eye condition classes.

## Repository Structure

```text
fundus-image-classification/
├── notebooks/
│   └── Klasifikasi Penyakit Mata pada Citra Fundus.ipynb
├── .gitignore
└── README.md
```

## Technologies and Libraries

This study uses Python and Google Colab, along with supporting libraries for image processing, deep learning model development, and classification performance evaluation.

## How to Run

1. Download or open the notebook provided in this repository.
2. Open the notebook using Google Colab.
3. Prepare the dataset according to the source provided above.
4. Run the code cells sequentially to reproduce the analysis.

## Repository Purpose

This repository is provided as supplementary material for the research study to promote transparency and enable readers to explore the analytical procedures and implementation used in the study.
