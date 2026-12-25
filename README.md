# breast-cancer-histopathology-classification
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Deep learning framework for breast cancer histopathological image classification using EfficientNetB3, FPN, Multi-Scale Attention, and CBAM on the BreaKHis dataset. Achieved up to 86.13% test accuracy with patient-wise stratified splitting and ROC-AUC exceeding 0.92.
- Project overview
- Research objective
- Dataset information
- Proposed model architecture
- Methodology
- Experimental results
- Installation and execution instructions
- Technologies used
- Author information

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Parshav8129/breast-cancer-histopathology-classification/blob/main/notebooks/breast_cancer_classification.ipynb)

## Experimental Results

| Magnification | Accuracy | F1-Score |
|---------------|----------|----------|
| 40x           | 88.18%   | 90.30%   |
| 100x          | 86.25%   | 89.35%   |
| 200x          | 86.78%   | 88.99%   |
| 400x          | 82.97%   | 85.47%   |

The proposed architecture achieved up to 86.13%
test accuracy using patient-wise stratified splitting,
with ROC-AUC exceeding 0.92.

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Parshav8129/breast-cancer-histopathology-classification.git

cd breast-cancer-histopathology-classification
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

1. Download the BreaKHis dataset.
2. Open the notebook in Google Colab.
3. Enable GPU acceleration.
4. Update the dataset path.
5. Run the preprocessing cells.
6. Train the proposed model.
7. Evaluate the model performance.
