# Epileptic Seizure Detection using XGBoost

A university machine-learning project for classifying EEG segments as seizure or non-seizure using engineered signal features and XGBoost.

## Project overview

The project uses the UCI Bonn Epileptic Seizure Recognition dataset (accessed through a Kaggle mirror). The original five labels are converted into a binary target:

- `1`: seizure
- `0`: non-seizure

Each EEG segment contains 178 samples. The notebook extracts 24 features covering time-domain statistics, non-linear signal descriptors, Hjorth parameters, and frequency-domain information.

## Models

The project compares four classifiers using a stratified train/test split and cross-validation:

- XGBoost (main model)
- Decision Tree
- Logistic Regression
- K-Nearest Neighbors (KNN)

The notebook includes feature engineering, class-imbalance handling, hyperparameter tuning, model evaluation, confusion matrices, ROC curves, learning curves, and feature-importance analysis.

## Reported results

According to the accompanying project report, the tuned XGBoost model achieved the following results on the held-out test set:

| Metric | Score |
|---|---:|
| Accuracy | 98.42% |
| Precision | 96.08% |
| Recall | 95.65% |
| F1-score | 95.86% |
| ROC-AUC | 0.9921 |

These are the results reported for this project’s experimental setup. They should not be interpreted as clinical validation or evidence of performance on new patients.

## Repository structure

```text
Epileptic-Seizure-Detection-XGBoost/
├── notebooks/
│   └── Epileptic_Seizure_Detection_XGBoost.ipynb
├── data/
│   └── engineered_features.csv
├── report/
│   └── Project_Report.pdf
└── README.md
```

## Dataset

The raw dataset is the UCI Bonn Epileptic Seizure Recognition dataset, accessed in the notebook through its Kaggle mirror.

The notebook currently expects the raw dataset at:

```text
/kaggle/input/epileptic-seizure-recognition/Epileptic Seizure Recognition.csv
```

If running outside Kaggle, download the dataset from the source used by the project and update the `pd.read_csv(...)` path in the notebook.

The included `data/engineered_features.csv` contains the processed 24-feature dataset and binary target. It can be used for the modelling stages without repeating feature extraction, provided the notebook is adjusted to load this file.

## Environment

The notebook uses Python and common machine-learning/data-science libraries, including:

- pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- scikit-learn
- XGBoost

Install the main dependencies with:

```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn xgboost
```

## How to run

1. Download or mount the raw EEG dataset.
2. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
3. Update the dataset path if you are not using the original Kaggle environment.
4. Run the notebook cells from top to bottom.

## Limitations

This is an academic project using the Bonn dataset and a random stratified split. The report notes that subject-independent evaluation and external validation on other EEG datasets are still needed. The model is an educational prototype, not a medical diagnostic tool.

## Project information

**Course:** CEAI 321 — Introduction to Machine Learning  
**Project:** Early Detection of Epileptic Seizures from EEG Signals using XGBoost  
**Term:** Spring 2026  
**Type:** University Team Project
