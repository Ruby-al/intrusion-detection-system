# Intrusion Detection System Performance using Machine Learning

## Overview

This project implements a Machine Learning--based anomaly detection
system for Intrusion Detection using the **CSE‑CIC‑IDS2018** dataset.\
It evaluates the impact of class imbalance and the effectiveness of
**SMOTE (Synthetic Minority Oversampling Technique)** on multiple
classifiers.

## Features

-   Data preprocessing and cleaning\
-   Label encoding and normalization\
-   Handling class imbalance using SMOTE\
-   Training and comparison of ML models (KNN, Random Forest, etc.)\
-   Evaluation using Precision, Recall, and F1‑Score

## Requirements

-   Python 3.x\
-   scikit-learn\
-   imbalanced-learn\
-   pandas, numpy

## Workflow

1.  Load IDS dataset\
2.  Remove irrelevant features (Timestamp, Flow rates)\
3.  Encode attack labels\
4.  Apply SMOTE to balance classes\
5.  Train models on original vs SMOTE data\
6.  Compare performance metrics

## Usage

Open `IDSPerformance.ipynb` in Jupyter Notebook and run all cells
sequentially.

## Results

The notebook demonstrates that SMOTE-balanced data significantly
improves detection of minority attack classes without degrading overall
accuracy.

## Author

Project created for academic and research purposes.
