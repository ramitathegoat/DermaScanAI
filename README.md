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

## Model Training & Experimental Results

The project uses **EfficientNetB0 with ImageNet pretrained weights** for seven-class skin lesion classification on the HAM10000 dataset.

### Dataset Split

A stratified, lesion-grouped split was implemented to prevent images belonging to the same lesion from appearing across different subsets.

| Subset | Images | Percentage |
|---|---:|---:|
| Training | 8,013 | 80.01% |
| Validation | 1,010 | 10.08% |
| Testing | 992 | 9.91% |
| **Total** | **10,015** | **100%** |

### Training Experiments

Two training phases were conducted:

- **Phase 1 – Transfer Learning:** Frozen EfficientNetB0 backbone with a custom classification head.
- **Phase 2 – Fine-Tuning:** Upper 30 backbone layers unfrozen, with Batch Normalization layers kept frozen and a learning rate of 0.00001.

### Validation Results

| Metric | Phase 1 | Phase 2 |
|---|---:|---:|
| Accuracy | 66.53% | 66.44% |
| Macro Precision | 0.4739 | 0.5263 |
| Macro Recall | 0.5948 | 0.6312 |
| Macro F1-score | 0.4300 | **0.5094** |
| Weighted F1-score | 0.6914 | 0.6979 |

Phase 2 improved macro F1-score while maintaining comparable overall accuracy. This indicates better balanced classification performance across the seven classes, although performance on certain minority classes remains limited.

### Current Progress

- [x] HAM10000 dataset preparation and preprocessing
- [x] Lesion-grouped train/validation/test split
- [x] EfficientNetB0 transfer learning
- [x] Fine-tuning experiments
- [x] Phase-wise and class-wise validation comparisons
- [ ] Confusion matrix and error analysis
- [ ] Grad-CAM visual explanations
- [ ] Final evaluation on the independent test set
- [ ] Application development

*Note: These are validation results, not final test results. This project is intended for educational and research purposes and is not a clinically validated diagnostic tool.*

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
