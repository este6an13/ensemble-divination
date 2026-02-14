# 🗳️ Ensemble Divination — Borda & Approval Voting for Multiclass Classification

> *Eight models deliberate; the final verdict emerges from collective judgment.*

## Overview

This project explores alternative aggregation mechanisms for multiclass ensemble classification.

An ensemble of **eight heterogeneous classifiers** is trained on a synthetic three-class dataset. Instead of relying solely on traditional ensemble voting schemes, the project implements and compares **social-choice-inspired voting procedures**:

* Soft voting
* Hard voting
* Borda count
* Approval voting

The objective is to analyze how different aggregation rules affect predictive performance.

---

## Individual Classifiers

The ensemble consists of:

* Logistic Regression
* Decision Tree
* Support Vector Machine (probability enabled)
* Random Forest
* K-Nearest Neighbors
* Naïve Bayes
* Gradient Boosting
* Multi-Layer Perceptron

All models were implemented and trained using **scikit-learn**.

---

## Voting Mechanisms

### 🔹 Soft Voting

Selects the class with the highest **sum of predicted probabilities** across classifiers.

### 🔹 Hard Voting

Selects the class that appears most frequently as the **top prediction**.

### 🔹 Borda Count

Each classifier provides a **ranking of class probabilities**.
Classes receive points based on their rank position, and the class with the highest cumulative score wins.

### 🔹 Approval Voting

Each classifier “approves” classes whose predicted probability exceeds a threshold (default: 0.3).
The class with the most approvals is selected.

---

## Experimental Setup

* Dataset: Synthetic 3-class dataset (`make_classification`)
* Samples: 1000
* Train/Test split: 80/20
* Evaluation metric: Accuracy

---

## Results

| Method          | Accuracy |
| --------------- | -------- |
| Soft Voting     | 0.880    |
| Approval Voting | 0.860    |
| Hard Voting     | 0.850    |
| Borda Count     | 0.835    |

---

## Insights

* **Soft voting** performed best, benefiting from full probability aggregation.
* **Approval voting** outperformed hard voting, suggesting that threshold-based partial agreement preserves useful uncertainty.
* **Borda count**, relying purely on ordinal ranking, lost performance due to reduced probabilistic granularity.

This study highlights how ensemble performance depends not only on model diversity, but also on the **decision rule used to aggregate predictions**.

---

## Tools

Python · scikit-learn · NumPy
