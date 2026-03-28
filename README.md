# Customer-Segmentation-Clustering-Analysis

## Overview

- This project applies unsupervised machine learning techniques to segment customers based on demographic and behavioral features, including Age, Income, Spending Score and Gender.

- The goal is to identify meaningful customer groups and derive business insights for targeted strategies.

## Objectives
1. Perform customer segmentation using clustering algorithms
2. Identify characteristics of each customer group
3. Provide actionable business insights

## Dataset
- 200 customers

Features:
- Gender
- Age
- Annual Income
- Spending Score

## Workflow
1. Exploratory Data Analysis (EDA)
- Distribution analysis (Age, Income, Spending)
- Gender balance
- Pairwise relationships (Income vs Spending)
- Outlier detection

2. Data Preprocessing
- Feature scaling (StandardScaler)
- Justification: clustering is distance-based → scaling is required

3. Models Used
- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

4. Finding Optimal Number of Clusters (k)
- Elbow Method
- Silhouette Score

5. Evaluation
- Silhouette Score
- Cluster separation and compactness

6. Cluster Interpretation
Analysis of each cluster based on:
- Age
- Income
- Spending behavior

## Key Insights
- Identified distinct customer groups based on spending patterns
- High-income, high-spending customers represent premium targets
- Low-spending groups may require engagement strategies
- Different clusters require different marketing approaches

## Tools & Libraries
1. Python
2. Pandas
3. NumPy
4. Scikit-learn
5. Matplotlib
6. Seaborn

### How to Run
1. pip install -r requirements.txt
2. jupyter notebook