# Machine Learning Prediction of Mortality in Acute Leukemia (AML)

## Overview
This repository contains a machine learning pipeline to predict mortality outcomes (Early Death, Overall Survival, and Complete Remission) in Acute Myeloid Leukemia (AML) patients using real-world clinical and genomic data.

**Tech Stack**: Python, Scikit-Learn, XGBoost, Lifelines

## Methodology
*   **Data Cohort**: Processed and analyzed real-world clinical and genomic data from 207 AML patients (Roswell Park Cancer Center, 2006–2025).
*   **Feature Engineering**: Engineered core predictive features from patient demographics (Age, Sex, Race), White Blood Cell (WBC) count, ECOG performance status, bone marrow blasts, cytogenetic risk, co-mutations (e.g., FLT3-ITD, DNMT3A, NPM1, TET2, IDH1/2), and Measurable Residual Disease (MRD) status.
*   **Model Selection**: Trained and compared multiple machine learning models including L1-penalized Logistic Regression, Gradient Boosting, and XGBoost.
*   **Validation Strategy**: Implemented nested stratified cross-validation. The best model per clinical endpoint was selected based on the highest mean Area Under the Receiver Operating Characteristic curve (AUROC).

## Key Results
*   **Early Death Prediction**: Achieved strong predictive performance for early death (≤ 1 year) with an AUROC of up to 0.88 in initial studies (0.81 in strict nested-CV evaluations).
*   **Overall Survival (OS)**: Maintained robust AUROC scores of 0.74–0.79 for overall survival across multiple timepoints (1-yr, 3-yr, and 5-yr OS).
*   **Feature Importance**: Across multiple models and endpoints, the analysis consistently identified **Age**, **WBC at diagnosis**, **ECOG performance status**, and **DNMT3A/FLT3-ITD co-mutations** as the top predictive features for mortality.

## Repository Structure
```text
├── README.md
├── aml_mortality_prediction.ipynb     # Main Jupyter Notebook with ML pipeline
├── data/
│   └── data_dictionary.md             # Data schema (raw data is kept private)
└── results/
    └── figures/                       # Output ROC curves, calibration plots, etc.
```

## How to Run
1. Ensure you have the required dependencies installed (e.g., `scikit-learn`, `xgboost`, `pandas`, `numpy`, `matplotlib`, `lifelines`).
2. Place your formatted clinical dataset in the `data/` directory (see `data_dictionary.md` for schema details).
3. Run all cells in `aml_mortality_prediction.ipynb` to generate missing data imputations, run the nested-CV loops, and output the ROC/calibration figures.

## Data Privacy
This repository does not contain raw Protected Health Information (PHI). All patient data from Roswell Park Cancer Center used in this study is kept strictly local and secure.
