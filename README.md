# Data-Mining-Association-Rules-and-Classification
Data Mining assignments implementing Apriori, FP-Growth, Decision Tree, Rule-Based Classification, and Naive Bayes using grocery and bank marketing datasets.
# Data Mining Assignments

This repository contains three Data Mining assignments completed using
Python and Jupyter Notebook.

The work covers association-rule mining, market-basket analysis,
classification, model evaluation, rule extraction, and algorithm
comparison.

## Student Information

- **Student:** Namra Noor
- **Roll Number:** 231980046
- **Course:** Data Mining
- **University:** GIFT University

## Assignments

| Assignment | Topic | Algorithms |
|---|---|---|
| Assignment 01 | Association Rule Mining | Apriori |
| Assignment 02 | Association Rule Mining and Comparison | FP-Growth and Apriori |
| Assignment 03 | Bank Marketing Classification | Decision Tree, Rule-Based Classifier and Gaussian Naive Bayes |

## Assignment 01 — Apriori

Assignment 01 applies the Apriori algorithm to the Groceries dataset.

The work includes:

- Transaction-basket creation
- Frequent-itemset generation
- Association-rule generation
- Support, confidence and lift analysis
- Market-basket pattern interpretation

Location:

`Assignment01_Apriori/`

## Assignment 02 — FP-Growth

Assignment 02 applies the FP-Growth algorithm and compares it with
Apriori.

The work includes:

- FP-Growth frequent-pattern generation
- Association-rule generation
- Apriori and FP-Growth comparison
- KULC evaluation
- Imbalanced Ratio evaluation
- Performance and rule-quality analysis

Location:

`Assignment02_FPGrowth/`

## Assignment 03 — Bank Marketing Classification

Assignment 03 analyzes the Bank Marketing dataset to predict whether a
customer will subscribe to a term deposit.

The following classifiers are implemented:

- Decision Tree Classifier
- Rule-Based Classifier extracted from the Decision Tree
- Gaussian Naive Bayes

Evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices
- Classification reports
- Decision-tree visualization
- Explicit IF-THEN rule extraction

Location:

`Assignment03_Classification/`

## Datasets

### Groceries Dataset

The groceries dataset contains customer and purchased-item information
for market-basket analysis.

File:

`Data/Groceries_dataset.csv`

### Bank Marketing Dataset

The Assignment 3 notebook uses the Bank Marketing dataset.

The current notebook was developed on Kaggle and expects:

`/kaggle/input/bank-marketing/bank-additional-full.csv`

The dataset is not included in this repository. Attach the dataset on
Kaggle or place it locally according to the instructions in
`Data/README.md`.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Data-Mining-Assignments.git
cd Data-Mining-Assignments
