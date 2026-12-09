# AI-Driven Company Bankruptcy Prediction Using Public Financial Statements

**MSc Artificial Intelligence Dissertation — Liverpool John Moores University (December 2026)**

## 1. Project Overview

This repository contains the research implementation and supporting files for the dissertation:

**“An AI-Driven Framework for Company Bankruptcy Prediction Using Public Financial Statements as Proxy Indicators.”**

The study examines how financial indicators drawn from public financial statements can contribute to company bankruptcy prediction. It evaluates alternative machine-learning models, investigates class-imbalance treatments, analyses the contribution of financial indicators at individual and category levels, and assesses whether a compact set of indicators can retain predictive performance.

The research uses the Taiwanese Bankruptcy Prediction dataset and focuses on predictive evaluation and interpretation within the available dataset and validation framework.

## 2. Research Objectives

The study addresses the following areas:

- Prepare and assess the financial dataset, including the identification of constant and duplicate predictors.
- Organise financial indicators into a structured six-category taxonomy.
- Examine differences in financial indicators between bankrupt and non-bankrupt observations.
- Compare alternative machine-learning algorithms and class-imbalance treatments.
- Evaluate model selection and performance using nested cross-validation.
- Assess individual and category-level financial indicator importance.
- Compare a compact feature set with the full predictor set.

## 3. Dataset

The research uses the **Taiwanese Bankruptcy Prediction dataset**, obtained from the UCI Machine Learning Repository.

- Total observations: 6,819
- Original financial indicators: 95
- Bankrupt observations: 220 (approximately 3.23%)
- Non-bankrupt observations: 6,599

Following data-quality assessment, one constant predictor and one variable from each of two pairs of exact duplicate predictors were excluded, leaving **92 predictors for modelling**.

The dataset contains cross-sectional observations. It does not provide company identifiers or chronological company-level financial histories.

**Original dataset:**  
https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction

## 4. Financial Indicator Taxonomy

The financial indicators were organised into six primary categories:

1. Profitability
2. Operating Efficiency
3. Cash Generation
4. Leverage and Solvency
5. Growth and Business Performance
6. Liquidity

The taxonomy provides a structured basis for examining financial indicators at both individual and category levels. These categories are analytical groupings and should not be interpreted as entirely independent financial dimensions.

## 5. Methodology

The research implementation covers:

- Initial dataset inspection and data-quality assessment.
- Preprocessing and removal of redundant predictors.
- Exploratory data analysis and statistical comparisons.
- Comparative modelling using:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- Class-imbalance treatments using class weighting and the Synthetic Minority Over-sampling Technique (SMOTE).
- Nested cross-validation using five outer folds and four inner folds.
- Model evaluation using Average Precision, ROC-AUC, precision, recall and F1-score.
- Threshold selection and confusion-matrix analysis.
- Individual indicator permutation importance and grouped category-level permutation importance.
- Comparison of a compact 20-indicator model against the full 92-indicator model.

Average Precision was prioritised for model selection because of the substantial class imbalance in the dataset.

## 6. Key Findings

The nested validation procedure selected **Random Forest with class weighting in all five outer folds**.

The principal results for the selected model were:

| Evaluation measure | Mean result |
|---|---:|
| Average Precision | 0.398 |
| ROC-AUC | 0.935 |
| Precision | 0.350 |
| Recall | 0.523 |
| F1-score | 0.419 |

Grouped permutation importance identified **Leverage and Solvency**, **Profitability**, and **Liquidity** as the leading financial indicator categories in the selected Random Forest.

The compact model, using 20 indicators, achieved mean Average Precision of 0.431 compared with 0.398 for the full 92-indicator model. However, the full model recorded higher recall and F1-score at the selected thresholds. The results therefore indicate a trade-off rather than an across-the-board improvement from feature reduction.

These findings are specific to the dataset, modelling choices and validation design used in this study.

## 7. Repository Contents

| File | Description |
|---|---|
| `Final_Thesis_Upgrad_Implementation.ipynb` | Jupyter Notebook containing the research implementation, analysis and model evaluation. |
| `Financial_Indicator_Taxonomy.xlsx` | Supporting classification of the financial indicators into six primary categories. |
| `Taiwanese Bankruptcy Dataset.csv` | Dataset used in the empirical analysis. |
| `README.md` | Project overview, methodology, findings and repository guide. |

## 8. Running the Notebook

1. Clone or download this repository.
2. Ensure Python and Jupyter Notebook are installed.
3. Install the Python libraries required by the notebook.
4. Keep the notebook, CSV dataset and Excel taxonomy file in the same directory.
5. Open `Final_Thesis_Upgrad_Implementation.ipynb` in Jupyter Notebook.
6. Execute the notebook cells sequentially, from the beginning.

The notebook uses relative file paths for the dataset and taxonomy workbook. The supporting files should therefore remain in the same directory as the notebook.

## 9. Research Limitations

The findings are subject to several limitations:

- The analysis uses a single Taiwanese dataset, limiting the extent to which results can be generalised across countries, industries and periods.
- The cross-sectional dataset does not support longitudinal company-level analysis.
- The relatively small number of bankrupt observations creates challenges associated with class imbalance.
- Nested cross-validation provides internal validation but does not replace independent external validation.
- Correlated predictors and the absence of an explicit economic cost function constrain the interpretation and operational application of model outputs.

The results should therefore be interpreted as empirical evidence within the selected dataset and validation framework, rather than as validation of a deployable bankruptcy early-warning system.
