# Breast Cancer Classification | ML Model Comparison

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A tabular supervised learning experiment comparing four classifiers on the Breast Cancer Wisconsin diagnostic dataset. The committed implementation is the disease-prediction notebook; the older README also mentioned handwriting OCR, but its code is not included here.

## Experiment design

- Load the scikit-learn dataset; explore feature distributions, correlations and class balance.
- Stratified 80/20 train/test split and training-fitted StandardScaler.
- Logistic Regression, SVM, Random Forest and XGBoost.
- Compare accuracy, precision, recall, F1 and confusion matrices.

## Recorded test results

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 98.25% | 98.61% | 98.61% | 98.61% |
| SVM | 98.25% | 98.61% | 98.61% | 98.61% |
| Random Forest | 95.61% | 95.89% | 97.22% | 96.55% |
| XGBoost | 95.61% | 94.67% | 98.61% | 96.60% |

## Reproduce the experiment

1. Clone this repository and open [`disease-prediction.ipynb`](disease-prediction.ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
   ```
3. No external CSV is needed; the dataset is built into scikit-learn.
4. Run the notebook from top to bottom.

## Interpretation and limitations

The dataset encodes benign as 1 and malignant as 0, so default binary precision/recall in this notebook refers to benign, not malignant sensitivity. Evaluate class-specific malignant recall before making medical claims. This is educational and not a clinical diagnostic tool.
