# Evaluating the Robustness of Machine Learning Models Under Missing and Noisy Data Conditions in Biomedical Classification

## Overview

This independent research project investigates how missing data and measurement noise affect the performance and reliability of machine learning models in biomedical classification.

Using the Wisconsin Breast Cancer Diagnostic Dataset, three machine learning algorithms—Logistic Regression, Random Forest, and Support Vector Machine (SVM)—were evaluated under baseline, missing data, and noisy data conditions.

## Research Question

How do varying levels of missing data and measurement noise affect the predictive performance and reliability of Logistic Regression, Random Forest, and Support Vector Machine models in biomedical classification?

## Dataset

- **Dataset:** Wisconsin Breast Cancer Diagnostic Dataset
- **Source:** UCI Machine Learning Repository
- **Observations:** 569
- **Features:** 30
- **Task:** Binary classification

[Access the dataset](https://doi.org/10.24432/C5DW2B)

## Methodology

Three machine learning models were evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

Experiments were conducted under three conditions:

1. **Baseline:** Models evaluated using the original dataset.
2. **Missing Data:** Performance evaluated with 5%, 10%, 20%, and 30% missing data.
3. **Measurement Noise:** Performance evaluated under noise levels of 0%, 5%, 10%, 20%, and 30%.

Performance was assessed using accuracy, precision, sensitivity, specificity, F1-score, and ROC-AUC.

## Key Findings

### Baseline Performance
- Random Forest and SVM achieved the highest baseline accuracy at 97.37%.
- Logistic Regression achieved 96.49% accuracy.
- All three models achieved 92.86% sensitivity.

### Missing Data
- Logistic Regression maintained the highest accuracy across all missing data levels.
- At 30% missing data, accuracy declined to 95.79% for Logistic Regression, 94.65% for Random Forest, and 93.77% for SVM.
- Logistic Regression maintained a ROC-AUC of 0.9927 at the highest missing data level.

### Measurement Noise
- All three models maintained relatively stable accuracy as measurement noise increased.
- ROC-AUC remained above 0.993 across the tested noise levels.

Overall, the findings suggest that model robustness depends on the type of data disruption, with Logistic Regression showing stronger performance under missing data conditions.

## Tools & Technologies

- Python
- Google Colab
- Scikit-learn
- Pandas
- NumPy
- Matplotlib

## Repository Contents

- [Research Notebook](biomedical_ml_robustness.ipynb) — Experimental code, model evaluation, analysis, and results.
- [Open Notebook in Google Colab](https://colab.research.google.com/drive/1QD97lpjktDR_XPZTCdtkWASsNb9t3v8t?usp=sharing) — View and run the notebook in Google Colab.
- [Research Paper](research_paper.pdf) — Complete research paper documenting the study.

## Reproducibility

The Jupyter notebook contains the code used to conduct the experiments and evaluate the machine learning models.

The dataset is publicly available through the UCI Machine Learning Repository.

## Limitations

This study uses a single publicly available dataset and evaluates models under simulated missing data and measurement noise conditions. The results should not be interpreted as evidence of clinical performance or readiness for medical use.

## Author

Anjannaa Jagdish Ramkumar
