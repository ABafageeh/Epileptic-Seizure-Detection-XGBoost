# Epileptic Seizure Detection using XGBoost

A university team machine-learning project that classifies one-second EEG segments as seizure or non-seizure using engineered signal features. The main model is **XGBoost**, compared with Decision Tree, Logistic Regression, and K-Nearest Neighbors (KNN).

> **Academic prototype only.** This project is not a medical device and must not be used to diagnose, monitor, or make treatment decisions.

## Project workflow

```mermaid
flowchart TD
    A["Bonn EEG dataset<br/>11,500 segments"] --> B["Data cleaning and binary labels"]
    B --> C["Feature engineering<br/>24 features per segment"]
    C --> D["Stratified 80/20 train-test split"]
    D --> E["Model training and 5-fold CV tuning"]
    E --> F1["XGBoost"]
    E --> F2["Decision Tree"]
    E --> F3["Logistic Regression"]
    E --> F4["KNN"]
    F1 --> G["Held-out test evaluation"]
    F2 --> G
    F3 --> G
    F4 --> G
    G --> H["Metrics, ROC curves,<br/>confusion matrices and feature importance"]
```

## Dataset

The project uses the **UCI Bonn Epileptic Seizure Recognition dataset**, accessed through a Kaggle-hosted copy.

- 11,500 EEG segments.
- 178 numerical samples per segment.
- Each segment represents one second of single-channel EEG sampled at 178 Hz.
- The original five labels are converted into a binary target: class 1 is seizure; classes 2–5 are non-seizure.
- The resulting data contains 2,300 seizure segments and 9,200 non-seizure segments (approximately 1:4).

The raw dataset is not included in this repository. The notebook's original input path points to a Kaggle environment:

```text
/kaggle/input/epileptic-seizure-recognition/Epileptic Seizure Recognition.csv
```

If you run the notebook locally or in another environment, download the dataset from the [Kaggle dataset page](https://www.kaggle.com/datasets/harunshimsl/epileptic-seizure-recognition) and update the `pd.read_csv(...)` path.

## Feature engineering

The notebook extracts **24 features** from each 178-sample EEG segment:

| Feature group | Examples |
|---|---|
| Time-domain statistics | Mean, standard deviation, variance, minimum, maximum, median, interquartile range, skewness, kurtosis, RMS, mean absolute amplitude |
| Non-linear / signal descriptors | Line length, zero crossings |
| Hjorth parameters | Activity, mobility, complexity |
| Frequency-domain features | Relative delta, theta, alpha, beta and gamma band power, spectral centroid, peak frequency |

The processed feature table is included at `data/engineered_features.csv`.

### Class distribution

![Class distribution after binary relabeling](assets/class_distribution.png)

## Models compared

| Model | Role |
|---|---|
| XGBoost | Main model; hyperparameter tuning with Optuna |
| Decision Tree | Tree-based baseline |
| Logistic Regression | Linear baseline with feature scaling |
| K-Nearest Neighbors (KNN) | Distance-based baseline with feature scaling |

All four models use the same stratified 80/20 train-test split. The project applies stratified 5-fold cross-validation during tuning. XGBoost handles class imbalance with `scale_pos_weight`; the baseline models use class weighting where applicable.

## Reported test results

The following values are taken from the submitted project report's held-out test comparison (2,300 segments).

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| **XGBoost (tuned)** | **98.42%** | **96.08%** | **95.65%** | **95.86%** | **0.9921** |
| KNN (k = 5) | 94.82% | 87.31% | 90.50% | 88.88% | 0.9560 |
| Decision Tree | 93.74% | 85.68% | 86.52% | 86.10% | 0.9152 |
| Logistic Regression | 78.53% | 58.37% | 72.18% | 64.55% | 0.8830 |

These are results from this project's specific dataset split and experimental setup. They are not evidence of clinical performance or generalisation to unseen patients.

### Confusion matrices

![Confusion matrices for the four evaluated models](assets/confusion_matrices.png)

### ROC curves

![ROC curves comparing the four models](assets/roc_curves.png)

### Learning curves

![Learning curves for the evaluated models](assets/learning_curves.png)

### Model metric comparison

![Comparison of test metrics across the four models](assets/model_comparison.png)

### XGBoost feature importance

![Top XGBoost feature importances](assets/xgboost_feature_importance.png)

## Repository structure

```text
Epileptic-Seizure-Detection-XGBoost/
├── assets/
│   ├── class_distribution.png
│   ├── confusion_matrices.png
│   ├── learning_curves.png
│   ├── model_comparison.png
│   ├── roc_curves.png
│   └── xgboost_feature_importance.png
├── data/
│   └── engineered_features.csv
├── notebooks/
│   └── Epileptic_Seizure_Detection_XGBoost.ipynb
├── report/
│   └── Project_Report.pdf
└── README.md
```

## Environment and libraries

The notebook uses Python and the following libraries:

- pandas and NumPy
- SciPy
- Matplotlib and Seaborn
- scikit-learn
- XGBoost
- Optuna

Install the main dependencies:

```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn xgboost optuna
```

## How to run

1. Download or mount the raw EEG dataset.
2. Open `notebooks/Epileptic_Seizure_Detection_XGBoost.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Update the dataset path in the data-loading cell for your environment.
4. Install any missing libraries.
5. Run the notebook cells in order.

The notebook contains the data preparation, feature extraction, model training, tuning, evaluation, and plotting steps.

## Limitations

- The evaluation uses a random stratified train-test split, not a subject-independent split.
- External validation on other EEG datasets and unseen patients is still needed.
- The Bonn dataset is relatively small and does not represent every clinical recording condition.
- High scores on this dataset do not establish clinical usefulness or diagnostic reliability.

## Project information

- **Course:** CEAI 321 — Introduction to Machine Learning
- **Project title:** Early Detection of Epileptic Seizures from EEG Signals using XGBoost: A Comparative Study with Classical Machine Learning Baselines
- **Term:** Spring 2026
- **Type:** University Team Project

### Team

- Abdulwadod Badogiash
- Abdullah Bafageeh
- Fahad Alharthi
- Majed Alansari

See `report/Project_Report.pdf` for the full methodology, discussion, and references.
