# UpStartInterns – ML Task 03
## Feature Engineering and Hyperparameter Tuning

### Project Overview
This project explores feature engineering and hyperparameter tuning using Logistic Regression to improve breast cancer classification performance.

The objective is to evaluate how engineered features and optimized model parameters affect classification results.

### Dataset
- Dataset: Breast Cancer Wisconsin Dataset
- Source: Scikit-learn
- Total records: 569
- Original features: 30
- Target classes:
  - 0 – Malignant
  - 1 – Benign

### Feature Engineering
Two additional features were created:

1. **Mean Shape Irregularity:** Measures the irregularity of the average tumour shape using perimeter and area.
2. **Worst-to-Mean Area Ratio:** Compares the worst tumour area measurement with the mean area.

The feature count increased from 30 to 32.

### Models and Techniques
- Logistic Regression
- StandardScaler
- Feature Engineering
- Stratified 5-Fold Cross-Validation
- GridSearchCV
- Nested Cross-Validation
- L1 and L2 Regularization

### Model Comparison Results

| Metric | Baseline | Engineered | Tuned |
|---|---:|---:|---:|
| Accuracy | 97.37% | 97.19% | 97.37% |
| Precision | 98.63% | 97.60% | 97.76% |
| Recall | 94.36% | 94.83% | 95.30% |
| F1-score | 96.33% | 96.14% | 96.40% |

### Conclusion
Feature engineering alone did not improve the overall F1-score. However, hyperparameter tuning produced a small improvement, increasing the F1-score from 96.33% to 96.40%.

The tuned model also achieved a recall of 95.30%.
This project provided practical experience with feature engineering, cross-validation, regularization, and hyperparameter optimization.

### How to Run

1. Clone the repository:

   `git clone https://github.com/Gouthamdheekonda/UpStartInterns-ML-Task03.git`

2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open the notebook:

   `notebooks/feature_engineering_and_tuning.ipynb`

4. Run all cells in Jupyter Notebook.

### Repository Structure

```text
UpStartInterns_ML_Task03/
│
├── notebooks/
│   └── feature_engineering_and_tuning.ipynb
│
├── README.md
└── requirements.txt
```