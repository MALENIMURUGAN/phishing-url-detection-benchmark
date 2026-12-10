# Leakage-Aware Benchmarking and Statistical Validation of Machine Learning Models for Phishing URL Detection

## Project Overview

This repository presents a research-oriented machine learning study focused on phishing URL detection using lexical and host-based URL features.

The project investigates the performance of different machine learning algorithms and examines their generalization capabilities, evaluation reliability, and potential deployment considerations.

The objective is to study how machine learning techniques can help distinguish phishing URLs from legitimate URLs without loading the actual webpage.

## Research Objectives

- Analyze lexical and host-related characteristics of URLs.
- Explore feature engineering techniques for phishing URL detection.
- Evaluate multiple machine learning classification algorithms.
- Compare model performance using standard evaluation metrics.
- Examine data leakage and generalization challenges.
- Discuss considerations for practical deployment.

## Machine Learning Algorithms

The research considers the following algorithms:

1. Logistic Regression
2. Random Forest
3. XGBoost

## Dataset Information

The study uses a publicly available Kaggle dataset titled **Phishing Site URLs**.

- Dataset size: 507,100 URLs
- Features: 31
- Feature categories: Lexical, domain-structure and top-level-domain indicators.

Refer to the `dataset/README.md` file for more information.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

## Research Focus

A major focus of this study is leakage-aware evaluation. It examines how URLs sharing the same host across training and testing datasets can affect the interpretation of model performance.

The research also discusses generalization limitations and considerations for evaluating models on previously unseen hosts.

## Repository Structure

```text
phishing-url-detection-benchmark/
│
├── README.md
├── dataset/
│   └── README.md
└── docs/
    └── README.md
```

## Current Repository Status

This repository currently serves as a research project overview and documentation space.

Source code, experimental notebooks, datasets, and the full research manuscript are not included in this public-facing repository at this stage.

## Future Scope

- Further validation using host-disjoint datasets.
- Evaluation using external datasets.
- Investigation of temporal generalization.
- Model optimization and deployment evaluation.
- Exploration of improved phishing detection techniques.

## Note

This repository is intended for academic and research documentation. Any future release of source code, research manuscripts, or additional materials will depend on the necessary permissions and project decisions.
