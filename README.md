# AD3164-CIE-2-Activity-2-Logistic-Regression

# Breast Cancer Classification using Logistic Regression

## Overview
Classify tumor samples as Malignant or Benign using Logistic Regression.

## Dataset
**Breast Cancer Wisconsin (Diagnostic) dataset (Kaggle: uciml/breast-cancer-wisconsin-data)**

The dataset is downloaded in the notebook with `kagglehub`. You do not need to manually upload the CSV when running in a compatible Google Colab or Python environment with KaggleHub access.

## Workflow
- Loads the Breast Cancer Wisconsin dataset using KaggleHub.
- Inspects dataset shape, data types, missing values, and descriptive statistics.
- Removes the id and Unnamed: 32 columns.
- Uses the diagnosis column as the target and the remaining features as inputs.
- Encodes diagnosis labels and splits data using stratification.
- Applies StandardScaler to the training and test features.
- Trains a scikit-learn Logistic Regression classifier.
- Evaluates the classifier using accuracy, confusion matrix, precision, recall, and F1-score.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Jupyter Notebook / Google Colab

## How to Run
1. Open `Logistic_Regression_Model.ipynb` in Google Colab or Jupyter Notebook.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook cells from top to bottom.
4. If KaggleHub asks for authentication, configure your Kaggle API credentials according to KaggleHub's documentation.

## Model Inputs and Evaluation
- **Target:** diagnosis (Malignant / Benign)
- **Evaluation:** Accuracy, confusion matrix, precision, recall, F1-score
- **Example:** Malignant or Benign classification

```

## Notes
- Results shown in the notebook are based on its current dataset and train/test split. Your results may vary if the dataset or code changes.
- This repository is intended for learning and educational demonstration.
