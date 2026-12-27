
# OPV Molecule Stability: Machine Learning & Molecular Classification

Predicting the stability of organic photovoltaic (OPV) molecules using molecular descriptors, supervised machine learning, and model optimization.

## Overview

Organic photovoltaic solar cells are affordable and flexible but degrade faster than traditional silicon panels, limiting their practical applications.

This project uses SMILES strings to predict low, medium, or high molecular stability, helping researchers screen candidates before costly laboratory testing. Three classification models are developed and evaluated using molecular feature engineering, feature selection, and hyperparameter optimization.

## Research Question

**How accurately can molecular structure predict the stability of organic photovoltaic materials, and which machine learning approach performs best on unseen molecules?**

## Key Findings

- **Gradient Boosting achieved the highest public Kaggle macro F1 of 0.837**, followed by Logistic Regression at 0.833.
- **Logistic Regression performed best in overall validation**, achieving a macro F1 of 0.791 and an accuracy of 79.2%.
- **Gradient Boosting performed best on laboratory molecules**, achieving a macro F1 of 0.825 on the validation subset most similar to the Kaggle test data.
- **Feature selection improved initial performance across all three models**, reducing 217 molecular descriptors to 30.
- **Charge, polarity, and bonding properties emerged as important predictors**, while molecular size alone did not clearly distinguish stability classes.
- **Tree-based models demonstrated greater overfitting** than Logistic Regression, highlighting the challenges of modeling small scientific datasets.

## Data Sources

The project uses three datasets from the [Kaggle competition](https://www.kaggle.com/competitions/opv-molecule-stability-2026-q4/data).

| Dataset | Records | Description |
| --- | ---: | --- |
| `HOPV_stability.csv` | 350 | Molecular structures and stability labels |
| `lab_measurements.db` | 232 | Molecular structures, stability labels, and HOMO/LUMO measurements |
| `classification_sample_submission.csv` | 200 | Unlabeled test molecules |

The combined training dataset contained 582 records. After removing unlabeled records and duplicate molecules, 530 labeled molecules remained for model development.

SMILES strings were the shared input across all datasets. HOMO and LUMO energy measurements were explored during exploratory data analysis but excluded from modeling because they were unavailable in the test dataset.

## Methodology

| Step | Approach |
| --- | --- |
| Data integration | Combined CSV and SQLite datasets using pandas and SQL |
| Data preprocessing | Removed duplicates and unlabeled records, applied median imputation, and encoded stability classes |
| Molecular featurization | Converted SMILES strings into 217 numerical descriptors using RDKit |
| Exploratory analysis | Examined class imbalance, descriptor distributions, correlations, and differences across data sources |
| Feature selection | Applied variance thresholding, correlation filtering, Random Forest feature importance analysis, and recursive feature elimination |
| Model development | Trained Logistic Regression, Random Forest, and Gradient Boosting using an 80/20 stratified split |
| Model optimization | Applied GridSearchCV and RandomizedSearchCV with five-fold stratified cross-validation |
| Evaluation | Compared accuracy, macro precision, macro recall, and macro F1 |

## Feature Engineering

The original 217 molecular descriptors were reduced to 30, eliminating constant and redundant features while retaining predictive molecular characteristics.

| Stage | Features Retained |
| --- | ---: |
| RDKit molecular descriptors | 217 |
| Variance thresholding | 175 |
| Correlation filtering (absolute correlation > 0.95) | 129 |
| Recursive Feature Elimination (RFE) | 30 |

Random Forest feature importance identified `VSA_EState7`, `SlogP_VSA5`, `NHOHCount`, and `PEOE_VSA1` as important descriptors related to molecular charge, polarity, and bonding characteristics.

Balanced class and sample weights were applied to address class imbalance. Logistic Regression also used standardized features and L2 regularization.

## Model Performance

### Local Validation

| Model | All 217 Features | Selected 30 Features | Best Tuned F1 | Best Tuned Lab F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.741 | 0.774 | **0.791** | 0.801 |
| Random Forest | 0.697 | 0.717 | 0.714 | 0.781 |
| Gradient Boosting | 0.718 | 0.733 | 0.725 | **0.825** |

Macro F1 was selected as the primary evaluation metric because it gives equal weight to all three stability classes. The best overall and laboratory-subset scores may come from different hyperparameter configurations.

### Kaggle Public Leaderboard

| Submitted Model | Macro F1 |
| --- | ---: |
| Gradient Boosting | **0.837** |
| Logistic Regression | 0.833 |

Logistic Regression and Gradient Boosting were selected for final submission based on their respective strengths in overall and laboratory-subset validation.

## Technologies Used

- **Languages:** Python, SQL (SQLite)
- **Data processing:** pandas, NumPy
- **Cheminformatics:** RDKit
- **Machine learning:** scikit-learn, SciPy
- **Data visualization:** Matplotlib, Seaborn

## How to Run

1. Download the three input datasets from the Kaggle competition data page and place them in the project working directory.

2. Install the required Python packages:

   ```bash
   pip install rdkit==2025.9.3 pandas numpy matplotlib seaborn scikit-learn scipy
   ```

3. Open the project notebook and run the cells sequentially.

4. The final submission cells generate:

   - `final_submission_lr.csv`
   - `final_submission_gb.csv`

Both files contain predicted stability classifications for all 200 test molecules.

## Limitations & Future Work

- The small, imbalanced training dataset and differences between molecular data sources may limit generalization.
- Random Forest and Gradient Boosting demonstrated overfitting despite hyperparameter optimization.
- Preprocessing and feature selection should be incorporated into cross-validation pipelines in future iterations to prevent data leakage.
- Synthetic stability labels may not accurately reflect experimental outcomes.
- Future improvements could include model ensembles, stronger tree regularization, and predicted HOMO/LUMO energy levels as additional features.

## Conclusion

This project demonstrates how molecular feature engineering and supervised machine learning can support materials discovery in renewable energy. The results highlight the importance of feature selection, model optimization, and source-specific evaluation when developing predictive models for scientific applications.

The models are intended to complement laboratory testing rather than replace it.
