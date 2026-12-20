# DermaScan AI

An AI-powered skin lesion classification project using deep learning, computer vision, and transfer learning.

## Overview

DermaScan AI aims to classify dermoscopic skin lesion images into seven diagnostic categories using a pretrained EfficientNetB0 model.

The project uses the HAM10000 dataset and TensorFlow/Keras to develop a multiclass image classification pipeline.

## Dataset

**HAM10000 (Human Against Machine with 10,000 training images)**

- Total images: 10,015
- Number of classes: 7
- Image type: Dermoscopic images

### Classification Categories

| Label | Category |
|---|---|
| AKIEC | Actinic keratoses and intraepithelial carcinoma |
| BCC | Basal cell carcinoma |
| BKL | Benign keratosis-like lesions |
| DF | Dermatofibroma |
| MEL | Melanoma |
| NV | Melanocytic nevi |
| VASC | Vascular lesions |

**Dataset:** [HAM10000 – Kaggle](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)

## Model Architecture

- Architecture: EfficientNetB0
- Pretrained weights: ImageNet
- Approach: Transfer Learning
- Input image size: 224 × 224 × 3
- Output: 7-class softmax classification
- Framework: TensorFlow / Keras

## Current Progress

- [x] Dataset acquisition and verification
- [x] Class distribution analysis
- [x] Lesion-level training, validation and testing split
- [x] Image preprocessing pipeline
- [x] Class weight calculation
- [x] Phase 1: Transfer learning
- [ ] Phase 2: Fine-tuning
- [ ] Model evaluation and performance metrics
- [ ] Confusion matrix and classification report
- [ ] Grad-CAM explainability
- [ ] Application development

## Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Repository Structure

```text
DermaScan-AI/
├── notebooks/
│   └── SkinCancer_EfficientNetB0.ipynb
├── models/
├── data/
├── results/
├── README.md
├── requirements.txt
└── .gitignore
```

## Disclaimer

This project is developed for educational and research purposes only. It is not a clinically validated diagnostic system and must not be used as a substitute for professional medical advice or diagnosis.

---

**Project Status:** Under active development.
