# Applied Statistics: PCA Preprocessing & MANOVA Analysis

## Project Overview
This repository contains a statistical analysis project focused on **high-dimensional data**. The core objective is to investigate significant differences between multiple groups across various response variables after reducing noise and dimensionality.

---

## Key Methodology
The analysis follows a robust statistical pipeline:

* **Principal Component Analysis (PCA)**: Used as a preprocessing step to reduce the dimensionality of the dataset while retaining the maximum possible variance. This helps in addressing **multicollinearity** before proceeding to inferential statistics.
* **Multivariate Analysis of Variance (MANOVA)**: Applied to evaluate whether there are statistically significant differences between groups across multiple dependent variables simultaneously (using the principal components identified).

---

## Analysis Workflow
1.  **Data Cleaning**: Handling missing values and scaling the features.
2.  **PCA Execution**: Determining the number of principal components to retain based on eigenvalues and scree plots.
3.  **MANOVA Testing**: Checking Multivariate Normality and Homogeneity of Covariance Matrices before running the MANOVA test.
4.  **Result Interpretation**: Analyzing Pillai's Trace or Wilks' Lambda to conclude statistical significance.

---

## Author
**Quynh Pham (Quinn)**
*MSc Data Science student at University of Essex*
