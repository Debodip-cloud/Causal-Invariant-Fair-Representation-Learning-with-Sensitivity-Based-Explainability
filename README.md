CFX-FINAL: Fair and Explainable Credit Risk Prediction
Overview

This project presents CFX-FINAL, a unified framework for fair, explainable, and causally interpretable credit risk prediction using machine learning and deep learning models.

The framework combines:

Fairness analysis
Causal inference
Explainable AI (XAI)
Sensitivity analysis
Neural and classical machine learning models

The goal of this project is not only to achieve high prediction accuracy, but also to understand:

why models make decisions,
whether predictions are fair across groups,
and which features causally influence credit risk.
Datasets

This project uses two benchmark credit scoring datasets:

1. Give Me Some Credit Dataset

Features include:

Monthly income
Debt ratio
Late payments
Credit lines
Real estate loans
2. German Credit Dataset

Features include:

Age
Sex
Job
Housing
Savings accounts
Checking accounts
Credit amount
Loan duration
Models Used
Classical Machine Learning Models
Logistic Regression
Linear Discriminant Analysis (LDA)
Quadratic Discriminant Analysis (QDA)
Random Forest
XGBoost
Neural Models
Multi-Layer Perceptron (MLP)
FT-Transformer
Main Components
1. Fairness Evaluation

We evaluate fairness using:

Demographic Parity (DP)

This measures whether different groups receive predictions at similar rates.

2. CISM (Causal Influence Sensitivity Mapping)

CISM measures how much each feature affects model predictions by shuffling features and observing prediction changes.

This helps identify:

dominant causal variables,
and structurally important features.
3. Causal SHAP

Causal SHAP extends standard SHAP explainability by measuring feature importance under interventions.

This helps distinguish:

causal influence,
from simple correlation.
4. Fairness SHAP

Fairness SHAP compares SHAP explanations across groups.

This helps detect:

hidden subgroup bias,
and explanation-level fairness differences.
5. Causal Influence Graph

The framework generates causal graphs showing relationships between features.

Key findings:

MonthlyIncome became the dominant causal hub in the Credit dataset.
Job became the dominant causal hub in the German Credit dataset.
Key Findings
Credit Dataset
Best accuracy: ~84%
MLP and FT-Transformer achieved highest performance
MonthlyIncome was the main causal factor
Fairness differences across groups were very small
German Dataset
Best accuracy: ~73%
Job status became the dominant structural factor
Some classical models showed fairness gaps
Fairness SHAP revealed hidden subgroup differences
Why This Project Matters

Many AI systems focus only on prediction accuracy.

This project shows that:

accuracy alone is not enough,
fairness and explainability are also critical.

The framework helps build:

transparent,
fair,
and trustworthy
AI systems for financial decision-making.
Novel Contributions

This project introduces a unified framework combining:

fairness analysis,
causal reasoning,
SHAP explainability,
sensitivity mapping,
and structural graph interpretation.

The work also shows that:

a model can appear fair globally,
while still behaving differently internally across groups.
Technologies Used
Python
PyTorch
Scikit-learn
XGBoost
SHAP
NetworkX
NumPy
Pandas
Matplotlib
