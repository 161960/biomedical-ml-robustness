# Evaluating the Robustness of Machine Learning Models Under Missing and Noisy Data Conditions in Biomedical Classification

## Overview

This project investigates how missing data and measurement noise affect the performance and reliability of machine learning models in biomedical classification.

Using the Wisconsin Breast Cancer Diagnostic Dataset, three machine learning algorithms—Logistic Regression, Random Forest, and Support Vector Machine (SVM)—were evaluated under baseline, missing data, and noisy data conditions.

The goal was to understand how data quality influences model performance and how different algorithms respond to imperfect biomedical datasets.

## Research Question

How do varying levels of missing data and measurement noise affect the predictive performance and reliability of Logistic Regression, Random Forest, and Support Vector Machine models in biomedical classification?

## Dataset

- **Dataset:** Wisconsin Breast Cancer Diagnostic Dataset
- **Source:** UCI Machine Learning Repository
- **Task:** Binary classification
- **Features:** Computed characteristics of cell nuclei from digitized breast mass images.

## Methodology

Three machine learning models were evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

The experiments examined model performance under:

1. Baseline conditions using the original dataset.
2. Missing data conditions at varying levels.
3. Measurement noise conditions at varying levels.

Performance was evaluated using classification metrics including accuracy, precision, and sensitivity.

## Key Findings

The experiments demonstrated that model performance varied depending on data quality and the type of data disruption introduced.

The results highlight the importance of evaluating machine learning models under imperfect data conditions rather than relying exclusively on baseline performance.

## Tools & Technologies

- Python
- Google Colab
- Scikit-learn
- Pandas
- NumPy
- Matplotlib

## Repository Contents

- `biomedical_ml_robustness.ipynb` — Jupyter notebook containing the experimental code, analysis, and results.
- `research_paper.pdf` — Full research paper documenting the study.

## Reproducibility

The notebook provides the code used to conduct the experiments and evaluate the machine learning models.

The dataset is publicly available through the UCI Machine Learning Repository.

## Author

Anjannaa Jagdish Ramkumar
